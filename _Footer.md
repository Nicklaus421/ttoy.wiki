vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8099 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18 --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 192, "enable_cpu_experts": false, "graph_mode": "piecewise", "prefetch_size": 0, "profile_phases": true}}'

实验结果明确：piecewise 在 310P 上是负优化，回退到 eager。数据解读：

  为什么 piecewise 反而更差                                                                                                                                       
   
  ┌───────────────┬─────────────────┬───────────┐                                                                                                                 
  │     指标      │ eager（预取关） │ piecewise │                                                                                                               
  ├───────────────┼─────────────────┼───────────┤
  │ miss_handling │ ~1ms            │ 7~37ms/层 │
  ├───────────────┼─────────────────┼───────────┤
  │ hit rate      │ 0.989           │ 0.935     │
  ├───────────────┼─────────────────┼───────────┤                                                                                                                 
  │ 吞吐          │ 3.4~4.0         │ 1.6       │
  ├───────────────┼─────────────────┼───────────┤                                                                                                                 
  │ 平均时延      │ ~11000ms        │ 33740ms   │                                                                                                               
  └───────────────┴─────────────────┴───────────┘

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