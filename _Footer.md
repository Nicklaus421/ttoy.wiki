vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8099 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18 --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 192, "enable_cpu_experts": false, "graph_mode": "piecewise", "prefetch_size": 0, "profile_phases": true}}'

实验结果明确：piecewise 在 310P 上是负优化，回退到 eager。数据解读：

  为什么 piecewise 反而更差                                                                                                                                       
   
                                                                                                            
|     指标      | eager（预取关） | piecewise |                                                                                                               
| --- | --- | --- |
 |  miss_handling |  ~1ms            |  7~37ms/层 | 
 |  hit rate      | 0.989           |  0.935     |                                                                                                                   |  吞吐          |  3.4~4.0         |  1.6       |                                                                                                                  | 平均时延      |  ~11000ms        |  33740ms   | 

  机理：图加速后 NPU 被图回放背靠背塞满（这正是图加速的意义——消除算子间隙），但按需 miss 的 H2D 传输要走 copy stream DMA，DMA 和图回放抢 NPU 前端/带宽，每个 miss 
  传输的墙钟时间从 ~0.8ms 膨胀到 ~10-30ms。hit rate 也因时序变化掉了一点（0.989→0.935），miss 变多 × 每个 miss 更贵 × 还在关键路径上（GMM2
  要等传输）——三重放大。我们之前测的传输带宽 4GB/s 本来就是"NPU 半空闲"时测的，图把它变成了"NPU 满载"下的最差值。                                                 
                                                                                                                                                                
  也就是说：HybriMoE                                                                                                                                              
  的按需传输模型与图加速在这个平台上结构性冲突——图让计算变快，但恰好扼杀了混合推理赖以生存的传输窗口。这是有价值的负结果，不用再往这个方向投了。
                                                                                                                                                                  
  回到最优配置                                                                                                                                                    
   
  --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 208, "enable_cpu_experts": false, "prefetch_size": 0, "profile_phases": 
  true}}'                                                                                                                                                       

  （graph_mode 默认就是 eager，不写或显式 "eager" 即可；槽位顺手提到 208。）                                                                                      
   
  阶段性结论（诚实版）                                                                                                                                            
                                                                                                                                                                
  经过完整分解，单芯片单并发下：                                                                                                                                  
   
  基线(图):  2490ms   基线(eager): 7056ms   HybriMoE(最优): ~11000ms                                                                                              
                                                                                                                                                                
  - vs eager 基线，HybriMoE 只差 ~1.6×，这部分就是 MoE apply 的 ~2.2ms/层 固有成本（同步+启动+miss 处理）——已接近该平台地板；
  - vs 图加速基线差 ~4.5×，但实验证明了图加速与混合传输模型在本平台不兼容；
  - 这 ~4200ms/请求 的剩余差距再往下抠，单项都只剩 0.2-0.5ms 量级，投入产出比已经很低。
                                                                                                                                                                  
  我的建议是在此收尾单并发的调优——如果业务目标是吞吐，用并发压测（MoE 主机开销被 batch 摊薄，并发 8+ 时与基线差距会大幅收窄）；如果必须用单并发，208              
  槽+预取关+eager 就是当前最优点。

直接回答：FULL_DECODE_ONLY 与 HybriMoE 的混合推理在架构上不兼容——这不是"还能不能调"的问题，而是模式本身的约束与算法前提冲突。                                   
                                                                                                                                                                  
  为什么不兼容                                                                                                                                                    
                                                                                                                                                                  
  FULL_DECODE_ONLY 要求整个 decode 前向被捕获成一张图并回放。HybriMoE 每层 MoE 前向里有三类东西天然无法进图：                                                     
                                                                                                                                                                  
  1. 数据依赖的分支：本层激活的专家是否命中缓存，只有运行时才知道——图里没有 if；                                                                                  
  2. 主机同步与 python 决策（路由 D2H、驱逐、重映射）——图只记录设备算子；
  3. H2D 传输/CPU 线程——跨设备、跨线程的工作无法捕获。                                                                                                            
                                                                                                                                                                
  就算把"零权重哨兵 + device remap"放进图（这部分本来就可以），miss 的处理（传输、GMM2/CPU                                                                        
  补算）必须在图外做，而残差加和发生在图内部——图中间无法注入任何计算。唯一图内可行的"混合"方案是把 miss 丢弃，那是错误输出。                                    

  piecewise 实验（MoE 切出图外、其余进图）已经是这个矛盾的最优折中——实测证明图回放会把 DMA 传输窗口挤没，导致 miss 处理膨胀 10 倍。FULL_DECODE_ONLY 比 piecewise  
  更彻底，矛盾只会更大。
                                                                                                                                                                  
  三个自洽的选项                                                                                                                                                


|           方案            |     性能     |                                                      代价 | 
|---|---|---|
|  A. 基线（全驻留 + FULL_DECODE_ONLY）|  5 t/s /2490ms |  专家全量 ~32GB 在 NPU，KV 空间最小——如果模型放得下，这就是最优点，HybriMoE 没有存在意义  | 
| B. HybriMo + Eeager（当前最优）│ 3.4~4 t/s /~11000ms │ 专家缓存可压到 1/4~1/2 → KV 容量翻倍级增长（更长上下文/更高并发）|    
| C. 研究项：步边界缓存管理 + piecewise |  未知  | 把所有专家搬运挪到步与步之间（前向内零传输），miss 只走 CPU（不与 DMA争图回放窗口）——理论上可能兼得图加速与卸载，但等于重新设计缓存时序，且有实测过的 contention 风险，工作量数天起  |
  
我的建议

  - 如果 FULL_DECODE_ONLY 是硬要求：用方案 A（基线）。你的 43GB 变体卡恰好装得下全量模型，基线就是这个硬件点上的理论最优，不要再花时间；
  - HybriMoE 的正确定位是内存受限场景（比如 24GB 的 310P 卡装不下 35B 时，它就是唯一解；或需要超长上下文/大 KV 时，用速度换容量）；
  - 如果你的真实目标是"既要图加速、又要专家缓存可控"，那是方案 C，我可以按"步边界缓存刷新 + miss 只走 CPU + piecewise                                             
  图"来设计实现——但要明确它是研究性质，可能需要 1-2 轮实测迭代才能判断成败。