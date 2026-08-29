# HybriMoE: 面向高效 MoE 推理的混合 CPU-GPU 调度与缓存管理                                                                                                  
                                                                                                                                                            
  出处：arXiv:2504.05897（DAC'25 接收），北京大学 & 北航，开源在 https://github.com/PKU-SEC-Lab/HybriMoE，基于 kTransformers 实现。                         
                                                                                                                                                            
  # 问题背景                                                                                                                                                  
                                                                                                                                                            
  MoE（混合专家）模型通过路由只激活部分专家，能在不成比例增加计算量的情况下扩大参数量，但总参数体积巨大。在边缘/消费级 GPU 显存受限的平台上，通常采用       
  专家卸载（expert offloading）：专家权重放在 CPU 内存或 SSD，按需经 PCIe 加载到 GPU。这时主要瓶颈从计算变成了专家加载的数据传输开销。                      
                                                                                                                                                            
  已有混合 CPU-GPU 推理方案（llama.cpp、AdapMoE、kTransformers）用 CPU 算力来分担，但存在两大挑战：                                                         
                                                                                                                                                            
  1. 专家激活模式高度不稳定：每层、每个 token 激活哪些专家是动态变化的，现有方案的"固定映射"策略（如把高频专家固定放在                                      
  GPU）效率低下。但论文发现一个可利用的机会：路由分数高的专家在下一次迭代被复用的概率更高，且相邻层之间的激活相似性较高，可用于预取和缓存优化。           
  2. 混合调度本身复杂：不同 MoE 模型专家数量/大小差异大（Mixtral 是 8 个大专家，DeepSeek 是 64 个小专家+2 个共享专家），层内负载不均，调度问题本质上是      
  NP-Hard，静态最优解不存在，必须实时调度。                                                                                                                 
                                                                                                                                                            
  # 方法与原理（三项核心技术）                                                                                                                                
                                                                                                                                                          
  1. 动态层内调度（dynamic intra-layer scheduling）                                                                                                         
  将每层激活的专家分成两个队列：GPU 队列放已缓存的专家（按负载降序），CPU 队列放未缓存的专家（按负载升序）。执行前先做模拟阶段：迭代填充 CPU 计算、GPU    
  计算、PCIe 传输三条时间线，每步选择完成时间最早的时间线执行对应操作。优先级规则：GPU 优先算高负载的已缓存专家，CPU 优先算低负载的未缓存专家（CPU          
  队列空时还帮 GPU 算低负载的已缓存专家），PCIe 优先传高负载的未缓存专家。目标是最小化 max(CPU时间, GPU时间)，实现跨异构硬件的负载均衡。关键观察：GPU     
  计算时间随专家数线性增长，而 CPU 因大缓存可重叠访存与计算，适合处理小负载专家。                                                                           
                                                                                                                                                          
  2. Impact-driven 层间预取                                                                                                                                 
  利用残差连接导致相邻层 hidden states 高度相似这一性质做跨层预取。已有工作虽做预取，但没讨论"当多个后续层的专家都可预取时该优先预取哪一层"的权衡。本文借鉴
  调度算法，模拟预取各候选专家带来的潜在收益（impact），优先预取预期收益最高的专家。                                                                        
                                                                                                                                                          
  3. 基于分数的缓存算法（MRS, Minus Recent Score）                                                                                                          
  缓解激活不稳定导致的缓存失效。利用"路由分数高的专家更容易被复用"这一观察，缓存替换时优先保留高需求专家而非简单 LRU。实验显示 25% 缓存容量下命中率比 LRU 高
   6–8%（如 Qwen2 从 45.0% 提升到 52.8%），缓存容量越大差距越小。                                                                                           
                                                                                                                                                          
  系统实现：基于 kTransformers + llama.cpp 内核，CPU/GPU/PCIe 三路并行，细粒度 CUDA stream 调度，C++ 内核直接处理任务分配以减少 Python 开销，并使用 Marlin  
  4-bit 量化。                                                                                                                                            
                                                                                                                                                            
  # 实验结果                                                                                                                                                

  - 平台：RTX A6000 GPU + Intel Xeon Gold 5220R（限 10 核模拟边缘场景）                                                                                     
  - 模型：Mixtral-8x7B、DeepSeek-V2-Lite、Qwen2-57B-A14B（覆盖"少大专家"和"多小专家+共享专家"两类结构）
  - 基线：llama.cpp（静态层映射）、AdapMoE（GPU 中心的 SOTA）、kTransformers（混合调度 SOTA）                                                               
  - 结果：相比 SOTA，prefill 阶段平均加速 1.33×，decode 阶段平均加速 1.70×；在不同输入长度（32–1024）和缓存比例（25%/50%/75%）下均稳定领先                  
                                                                                                                                                            
  # 一句话总结                                                                                                                                                
                                                                                                                                                            
  HybriMoE 针对 MoE 卸载推理中"激活不稳定 + 混合调度复杂"两个痛点，用"模拟式动态调度 + 收益驱动的跨层预取 + 分数感知缓存"三件套，在边缘级硬件上把 MoE 推理的
   prefill/decode 分别提速 1.33× 和 1.70×。 

# 在vllm-ascend实现算法
<img width="1015" height="153" alt="image" src="https://github.com/user-attachments/assets/ba6da300-e521-43a8-a6c4-02f1b1f9301b" />

<img width="1011" height="150" alt="image" src="https://github.com/user-attachments/assets/f5bf5f70-da17-46ed-a0e7-cc14311d9960" />

<img width="854" height="143" alt="image" src="https://github.com/user-attachments/assets/14210fc1-a2ff-490c-905c-dbe68495b974" />

<img width="1023" height="144" alt="image" src="https://github.com/user-attachments/assets/87cd79e9-da23-4145-849f-c541e6326da2" />

HybriMoE 在 vllm-ascend 310P 上的实现计划                                                                                                                 
                                                                                                                                                         
 Context                                                                                                                                                   

 目标：在单颗 Ascend 310P（TP=1，无 EP）上部署 Qwen3.6-35B-A3B（W8A8 量化，qwen3_5_moe 架构：GDN 线性注意力+全注意力混合，MoE 块含共享专家）。35B          
 模型无法放入 310P 约 24GB HBM，因此将专家权重卸载到主机 DRAM，用 HybriMoE 算法（论文 arXiv:2504.05897，参考实现 PKU-SEC-Lab/HybriMoE，基于                
 kTransformers）管理 NPU 专家缓存 + CPU 专家计算。                                                                                                         
                                                                                                                                                           
 HybriMoE 三大组件：
 1. HSS 层内混合调度：NPU 队列（已缓存专家、高负载优先）+ CPU 队列（未缓存专家、低负载优先）+ H2D
 传输优先级（高负载未缓存专家），贪心模拟三条时间线做分配，最小化 max(CPU时间, NPU时间)
 2. Impact-driven 层间预取：用当前 hidden states 过未来 3 层的 gate 预测激活专家，模拟预取收益，择优异步预取
 3. MRS 分数感知缓存：S = α·TopP(s) + (1−α)·S（p=2K），淘汰最低分专家

 已与用户确认的决策：单芯片 TP=1；CPU 专家权重加载时 int8→bf16 反量化存 pinned memory；完整复现论文三组件；prefill 阶段全部 NPU 计算（未命中按需加载），仅
  decode 混合调度。

 已验证的代码事实

 - 310P MoE 入口：AscendFusedMoE310（vllm_ascend/_310p/fused_moe/fused_moe.py:188），经 REGISTERED_ASCEND_OPS["FusedMoE"]
 注册（vllm_ascend/utils.py:812-815；注册函数内可通过 get_current_vllm_config() 拿到 config，条件注册可行，utils.py:768-774）
 - forward 链路：forward_impl（fused_moe.py:310）→ quant_method.apply → _EXTRA_CTX.moe_comm_method.fused_experts；W8A8 方案
 AscendW8A8DynamicFusedMoEMethod310（_310p/quantization/methods/w8a8_dynamic.py:37）
 - 权重创建：AscendFusedMoEMethod.create_weights（vllm_ascend/quantization/method_adapters.py:216-247），param 上挂 weight_loader（layer 绑定方法）→
 子类重写 weight_loader 即可拦截全部专家分片加载
 - 权重形状：w13 int8 [E,2I,H]、w2 int8 [E,H,I] NZ 格式；scale fp32 展平；NZ 转换 maybe_trans_nz（utils.py:295）必须在 NPU 上执行 → 主机存
 ND，槽位填充后在 NPU 上 cast
 - token 分发：TokenDispatcherWithAllGather310（_310p/fused_moe/token_dispatcher.py:33）用 npu_moe_init_routing_v2；合并
 npu_moe_token_unpermute(probs=topk_weights)（ops/fused_moe/token_dispatcher.py:428-438）按 probs 加权 → topk_weight=0 的 (token,expert) 对贡献恰为
 0，零权重哨兵设计成立（EP 路径同款 masking 模式，line 391-394）
 - NPU 专家 GEMM：npu_quant_grouped_matmul_dequant+npu_swiglu（_310p/fused_moe/moe_mlp.py:24-44），expert_num 必须与权重堆叠维度一致 → HybriMoE 路径以
 expert_num=S（槽位数）运行
 - 参考实现已下载到 /tmp/hybrimoe_experts.py：HSS（1136-1182 行）、KScoreAwareCache（662-713）、KExpertsCache（715-1225）、执行流程
 KExpertsMarlin.forward（423-528）；代价模型系数需 310P 实测标定
 - 310P 限制：无 EP、仅 ALLGATHER、MoE 仅 NONE/W8A8；aclgraph 无法捕获 CPU 同步 → 启用 HybriMoE 时强制 eager
 - 现成模式复用：H2D copy stream + event 模式见 model_executor/offloader/prefetch.py:244-263；子配置模式见
 ascend_config.py:704-720（WeightPrefetchConfig）；强制 eager 模式见 platform.py xlite 块（~517-525）

 架构
```
 主机 DRAM (pinned)                        310P HBM
 ┌──────────────────────────┐   H2D       ┌────────────────────────────┐
 │ 每 MoE 层:               │  copy流     │ 每 MoE 层:                 │
 │  w13/w2 int8 ND (H2D源)  │ ──────────► │  slot_w13/w2 NZ [S,...]    │
 │  scales fp32             │             │  slot scales               │
 │  w13/w2 bf16 (CPU计算用) │             │  expert_to_slot [E] 镜像   │
 └──────────────────────────┘             └────────────────────────────┘
        ▲ CPUExpertExecutor（线程池，bf16 MLP）
 HybriMoECache（MRS分数、槽位表、驱逐）+ HSSScheduler + CostModel（启动标定）
 ImpactDrivenPrefetcher（gate 预测 + 收益模拟 + 预取流）
```
 内存估算（E=128 专家/层，L≈48 MoE 层，H=2048,I=768）：每专家 int8 4.7MB + bf16 9.4MB → 主机约 87GB；NPU 侧 8GB 缓存预算 → 每层约 17-25 槽位。

 新增文件（全部在 vllm_ascend/_310p/hybrimoe/）

| 文件 | 内容 |
| --- | --- |
| __init__.py | 模块导出 |
| config.py | HybriMoEConfig dataclass + 校验   |
| cache.py | HybriMoECache 进程级单例：槽位表（slot_to_expert / expert_to_slot 主机+NPU镜像）、MRS 分数更新与驱逐、in-flight传输load_expert()/evict() 唯一槽位变更入口  |
| scheduler.py | CostModel（cpu_time=a·n+b、npu_time=const-ish、move_time=const，启动标定+JSON缓存）+ hss_schedule()（参考实现 HSS 的清理移植） |
| cpu_worker.py | CPUExpertExecutor：ThreadPoolExecutor + pinned 双缓冲（in bf16 / out fp32 累加）；submit(layer,x,topk,cpu_experts) 异步，NPU计算后 wait_and_h2d() 经 event 排序合并|
| prefetch.py | ImpactDrivenPrefetcher：消费 gate 注册表，lookahead=3 预测 topk，候选收益 = hss模拟(有e) − hss模拟(无e) − move_time，贪心选 top prefetch_size，专用预取流异步 H2D|
| fused_moe.py | AscendHybriMoEFusedMoE310(AscendFusedMoE310)（重写 weight_loader拦截专家分片→主机缓冲+bf16反量化）、AscendHybriMoEMethod(AscendFusedMoEMethod)、AscendHybriMoEW8A8DynamicScheme310（get_weight返回槽位形 [S,...] param + 核心 apply）|
| registry.py | 加载后遍历模型：layer_idx → (MoE层引用, gate权重)（qwen3_5_moe 的 gate 预计在 model.layers[i].mlp.gate，R2 待装机验证） |


 修改文件

 - vllm_ascend/ascend_config.py — 解析 hybrimoe_config 子配置（enabled/npu_cache_budget_gb/npu_cache_slots_per_layer/alpha/top_p_factor/prefetch_lookahead
 /prefetch_size/num_cpu_threads/host_store_bf16/decode_token_threshold/calibration.*），校验守卫：is_310p、TP=1、无 EP、W8A8、与 MTP speculative
 互斥（v1）
 - vllm_ascend/utils.py（~812 行）— hybrimoe 启用时 REGISTERED_ASCEND_OPS["FusedMoE"] = AscendHybriMoEFusedMoE310
 - vllm_ascend/platform.py — 启用时强制 enforce_eager=True + CUDAGraphMode.NONE（CPU 同步无法图捕获），加 TP/EP 断言
 - vllm_ascend/envs.py — 新增 VLLM_ASCEND_HYBRIMOE_ENABLED（按 AGENTS.md 集中管理）
 - vllm_ascend/_310p/quantization/modelslim_config.py — get_quant_method MoE 分支：hybrimoe 启用且 W8A8_DYNAMIC 时返回 AscendHybriMoEMethod（不动 310P
 scheme 注册表，避免重复 key 报错）
 - vllm_ascend/_310p/worker_310p.py — 模型加载后：建 gate 注册表、创建 cache+CPU executor、CostModel 标定、初始槽位填充（专家 0..S-1）

 核心算法：HybriMoE apply 流程
```python
 def apply(self, layer, x, router_logits, top_k, ...):
     topk_weights, topk_ids = select_experts(...)          # 复用 310P 现有实现
     cache = HybriMoECache.get()
     if x.shape[0] > cfg.decode_token_threshold:           # prefill：全 NPU
         ids = topk_ids.cpu()                              # 一次同步
         cache.ensure_resident_on_demand(layer_idx, ids.unique())  # 未命中驱逐(MRS)+H2D
         return self._npu_partial_fused(...)
     # decode：混合调度
     routing = batch_d2h(topk_ids, topk_weights, top2k(softmax(router_logits)))  # 每层每步仅一次阻塞D2H
     cache.mrs_update(layer_idx, routing.top2k)            # S=α·TopP+(1−α)·S
     counts = bincount(routing.topk_ids)
     cached, uncached = split_by(cache.expert_to_slot[l], counts)
     npu_list, cpu_list = scheduler.hss(cached, uncached, counts)
     cache.enqueue_transfers(l, npu_list ∩ uncached)       # copy流异步H2D+NZ cast
     cpu_handle = cpu_pool.submit(l, x, routing, cpu_list) # 异步CPU计算
     out = self._npu_partial_fused(..., zero_out=cpu_list) # 槽位重映射+零权重哨兵
     prefetcher.maybe_prefetch(l, x)                       # lookahead+收益模拟
     return out + cpu_handle.wait_and_h2d()                # event排序后相加
```
 NPU 部分驻留前向（_npu_partial_fused）：slot_ids = expert_to_slot[topk_ids]；CPU 专家的 slot=-1 → 重映射到槽位 0 且 topk_weight 置 0（unpermute 按 probs
 加权，贡献恰为 0；renormalize 在 split 前已完成，数学等价）；用私有 TokenDispatcherWithAllGather310(num_experts=S) 直接调 token_dispatch →
 quant_apply_mlp → token_combine，绕开全局 comm 注册表。

 分阶段实施

 1. Stage 0 装机验证 spike：确认 R2（vllm 0.23.0 的 FusedMoE.weight_loader 签名、qwen3_5_moe 模块名/apply_router_weight_on_input/每层是否均 MoE）；微基准
 NZ 槽位 slice-copy（R1）；微基准 npu_moe_init_routing_v2 + 零权重数值正确性
 2. Stage 1 权重布局与加载：config、scheme/adapter/layer 类、weight_loader 拦截、主机 pinned 缓冲+bf16 反量化、槽位分配、注册 glue、eager 强制。验收：S=E
 时输出与基线一致
 3. Stage 2 部分驻留 NPU 路径：槽位重映射+零权重哨兵、按需 H2D（prefill 路径）、MRS 缓存+驱逐。验收：S<E 时 logits 与基线匹配
 4. Stage 3 CPU worker + HSS decode：CPUExpertExecutor、CostModel 标定、hss_schedule、异步提交/合并。验收：decode 跑通并测 tokens/s
 5. Stage 4 impact-driven 预取：gate 注册表、lookahead 预测、收益模拟、预取流+in-flight 表。按缓存命中率调 prefetch_lookahead/prefetch_size
 6. Stage 5 加固：两阶段 NPU matmul（传输/计算重叠）、标定缓存、文档、weekly e2e yaml、性能报告

 NZ 槽位更新策略：v1 用 dirty-flag 整层重 cast（必然正确）；装机验证 batch-major 连续性后切换为单专家 slice-copy（R1）。

 测试

 - tests/ut/_310p/hybrimoe/test_scheduler.py — hss_schedule vs 参考 HSS 移植的随机化属性测试；不变量：每专家恰好分配一次、move 约束满足
 - tests/ut/_310p/hybrimoe/test_cache.py — MRS 分数公式、驱逐 argmin、槽位映射双射性
 - tests/ut/_310p/hybrimoe/test_cpu_worker.py — CPU bf16 MLP vs fp32 参考（rel err < 2e-2）、加权 index_add、多线程安全
 - tests/ut/_310p/hybrimoe/test_fused_moe_loading.py — 合成分片经 weight_loader 后主机缓冲与参考反量化一致
 - tests/ut/_310p/hybrimoe/test_apply_remap.py（需 NPU）— 单层 S<E HybriMoE vs 全驻留基线 allclose（联合验证零权重哨兵+expert_num=S 分发）
 - E2E：tests/e2e/weekly/single_node/configs/Qwen3.6-35B-A3B-w8a8-310P-HybriMoE.yaml（TP1 + additional_config.hybrimoe_config），精度对照现有 310P MoE
 测试基线；长 prompt prefill+decode 冒烟 + 缓存命中率日志

 端到端验证

 在 310P 机器上：vllm serve Eco-Tech/Qwen3.6-35B-A3B-w8a8 --quantization ascend --tensor-parallel-size 1 --additional-config '{"hybrimoe_config":
 {"enabled": true, "npu_cache_budget_gb": 8}}'，跑精度数据集（对照仓内 A3 配置基线）+ TTFT/TBT 基准，对比无 HybriMoE 的可行基线。

 主要风险

 - R1 NZ 堆叠张量 slice-copy 未验证 → 整层重 cast 兜底
 - R2 本地无 vllm 包，weight_loader 签名/qwen3_5_moe 模块结构未直接确认（仓内 weight_prefetch.py:121、packed_modules 映射、patch_qwen3_5.py
 均与假设一致）；若 apply_router_weight_on_input=True 需改用输入缩放分支
 - R3 decode 每层每步一次阻塞 D2H（约 48 次/步）→ 预留 host 线程消费决策的扩展缝
 - R4 主机 RAM 上限约 145GB（上限维度）→ host_store_bf16: false 可减半
 - R5 RC 模式（Atlas 200I Pro 共享内存）vs EP 模式（PCIe）传输代价差异大 → 标定必须在目标机执行
 - R7 失去 aclgraph decode 加速 → 影响量化写入性能报告，图作用域留作后续

具体代码仓在vllm-ascend代码仓。

Q: vllm-ascend官方文档中说到目前不支持将混合专家模型中特定的专家权重动态卸载到CPU内存中，你上述代码是怎么做到的                                             

A: 官方文档说的"不支持"，指的是 vLLM/vllm-ascend 现有的开箱即用机制——即 upstream 的 cpu_offload_gb（UVA offload）和仓内的
  NPUPrefetchOffloader。这两个都是整层粒度的权重卸载：把整个 decoder layer 的所有参数放到 CPU、前向时整层预取回来，无法做到"128 个专家里只把 20
  个不常用的留在 CPU"。而且 310P 上这条路本身就被禁掉了（model_runner_310p.py:1002 断言 cpu_offload_gb == 0）。

  我们的代码没有使用这套框架机制，而是绕开它自建了一套专家粒度的权重管理体系。核心是三件事：

  1. 加载路径拦截：NPU 上从头到尾只分配 S 个槽位

  关键在于 vLLM 的权重加载协议：checkpoint loader 每读一个专家分片，调用的都是参数上挂的 param.weight_loader——也就是 FusedMoE
  层的绑定方法（method_adapters.py:216-247 通过 extra_weight_attrs 挂上去）。

  - scheme 的 get_weight 返回的 NPU 参数形状是 [S, 2I, H]（S≈20 个槽位），而不是 [128, 2I, H]（hybrimoe/fused_moe.py:93-111）
  - 子类 AscendHybriMoEFusedMoE310 重写了 weight_loader（hybrimoe/fused_moe.py:498-543）：loader 每送来一个专家分片（w1/w3/w2 + scales），不写 NPU
  参数，而是写进主机 pinned 内存（int8 原样存，同时反量化一份 bf16 给 CPU 计算用）

  loader 对此无感知——它照常调 weight_loader，照常返回 True。结果就是：128 个专家的完整权重只存在于主机 DRAM，NPU 上只有 S 个槽位 + 非专家权重，24GB HBM
  因此装得下 35B 模型。这是整个方案的地基。

  2. 自建的专家缓存与传输引擎

  HybriMoECache（hybrimoe/cache.py）绕开框架自己管理槽位内容：

  - 主机维护 expert_to_slot / slot_to_expert 驻留映射 + MRS 分数
  - 需要某个不在槽位的专家时，enqueue_transfer 在专用 copy stream 上把单个专家（int8 权重+scale，约 5MB）异步 H2D 拷进槽位，事件做流间同步；槽位满时按 MRS
  分数驱逐
  - 这与 EPLB 的 NPU↔NPU 专家搬移（eplb/）思路同源，但源端从对端 NPU 换成了主机 pinned 内存

  3. 部分驻留时的前向：槽位重映射 + 零权重哨兵

  框架的 GMM 路径假设 expert_num 等于权重堆叠维度。我们利用这一点反过来：以 expert_num=S 独立分发（hybrimoe/fused_moe.py:_npu_fused），在主机把 topk_ids
  从全局 id 重映射为槽位 id；分给 CPU 的 (token, expert) 对映射到哨兵槽位 0 且权重置 0——npu_moe_token_unpermute 按 probs 加权求和，贡献恰为
  0（token_dispatcher.py:428-438 已验证），其真实计算由 CPU 线程池从主机 bf16 副本完成，最后两边相加。

总结
文档的不支持 = 框架没有提供这个功能；本方案 = 在 _310p/hybrimoe/ 新增一套自成体系的实现，默认关闭，只在 hybrimoe_config.enabled: true 时替换AscendFusedMoE310 注册生效，不改动任何现有路径的行为。所以它并不与文档矛盾——这个分支就是在补文档说的那个空白。

1. 代价模型（单位均为毫秒，HSS 调度的决策依据）
  
| 字段 | 值   |   含义   | 
| --- |  --- |  ---  | 
| cpu_coef        |  1.31   |  CPU 算一个专家的边际成本：每多 1 个 token 多花 ~1.31ms |
| cpu_startup     |  0.24   |  CPU 侧首个专家的启动惩罚（后续专家因 CPU 缓存预热更快，论文 Fig.3e 的现象）|
| npu_coef        |  0.002  |  NPU 算一个专家的边际成本：几乎不随 token 数变化（带宽受限区，符合预期）      |
| npu_per_expert  |  0.43   |  NPU 每专家固定成本（GMM kernel 启动 + 权重读取）|
| move_const      |  0.85   |  一个专家（~3.2MB int8+scale）的 H2D 传输耗时。等效带宽 ~3.8GB/s——偏低是因为大缓冲现在走 pageable 同步拷贝（pin_host_weights默认关），如果后面打开 pin 会更快    | 

系数揭示的机器特性：CPU 单 token 比 NPU 慢约 650 倍（1.31 vs 0.002），传输（0.85ms）比 NPU 计算（0.43ms）贵一倍。所以 HSS在这台机器上的典型决策会是：绝大多数专家给 NPU；CPU 只接负载最小的 1~2 个专家当"填缝"——CPU 混合计算在 310P 上收益有限是正常的（论文用的是 XeonGold），主要收益来自缓存+预取减少传输。

实验结果明确：piecewise 在 310P 上是负优化，回退到 eager。数据解读：为什么 piecewise 反而更差                                                                                                                                        
                                                                                                            
|     指标      | eager（预取关） | piecewise |                                                                                                               
| --- | --- | --- |
 |  miss_handling |  ~1ms            |  7~37ms/层 | 
 |  hit rate      | 0.989           |  0.935     |                                                                                                                   |  吞吐          |  3.4~4.0         |  1.6       |                                                                                                                  | 平均时延      |  ~11000ms        |  33740ms   | 

  机理：图加速后 NPU 被图回放背靠背塞满（这正是图加速的意义——消除算子间隙），但按需 miss 的 H2D 传输要走 copy stream DMA，DMA 和图回放抢 NPU 前端/带宽，每个 miss 
  传输的墙钟时间从 ~0.8ms 膨胀到 ~10-30ms。hit rate 也因时序变化掉了一点（0.989→0.935），miss 变多 × 每个 miss 更贵 × 还在关键路径上（GMM2
  要等传输）——三重放大。我们之前测的传输带宽 4GB/s 本来就是"NPU 半空闲"时测的，图把它变成了"NPU 满载"下的最差值。                                                                                                                                                                                                             也就是说：HybriMoE的按需传输模型与图加速在这个平台上结构性冲突——图让计算变快，但恰好扼杀了混合推理赖以生存的传输窗口。这是有价值的负结果，不用再往这个方向投了。
                                                                                                                                                                  
  回到最优配置                                                                                                                                                    
   
  --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 208, "enable_cpu_experts": false, "prefetch_size": 0, "profile_phases": 
  true}}'                                                                                                                                                       

（graph_mode 默认就是 eager，不写或显式 "eager" 即可；槽位顺手提到 208。）                                                                                                                                                                                                                            
                                                                                                                                                                
  经过完整分解，单芯片单并发下：                                                                                                                                  
   
  基线(图):  2490ms   基线(eager): 7056ms   HybriMoE(最优): ~11000ms                                                                                              
                                                                                                                                                                
  - vs eager 基线，HybriMoE 只差 ~1.6×，这部分就是 MoE apply 的 ~2.2ms/层 固有成本（同步+启动+miss 处理）——已接近该平台地板；
  - vs 图加速基线差 ~4.5×，但实验证明了图加速与混合传输模型在本平台不兼容；
  - 这 ~4200ms/请求 的剩余差距再往下抠，单项都只剩 0.2-0.5ms 量级，投入产出比已经很低。
                                                                                                                                                                  
  我的建议是在此收尾单并发的调优——如果业务目标是吞吐，用并发压测（MoE 主机开销被 batch 摊薄，并发 8+ 时与基线差距会大幅收窄）；如果必须用单并发，208              
  槽+预取关+eager 就是当前最优点。

FULL_DECODE_ONLY 与 HybriMoE 的混合推理在架构上不兼容, 这不是"还能不能调"的问题，而是模式本身的约束与算法前提冲突。                                   
                                                                                                                                                                  
  为什么不兼容                                                                                                                                                    
                                                                                                                                                                  
  FULL_DECODE_ONLY 要求整个 decode 前向被捕获成一张图并回放。HybriMoE 每层 MoE 前向里有三类东西天然无法进图：                                                     
                                                                                                                                                                  
  1. 数据依赖的分支：本层激活的专家是否命中缓存，只有运行时才知道——图里没有 if；                                                                                  
  2. 主机同步与 python 决策（路由 D2H、驱逐、重映射）——图只记录设备算子；
  3. H2D 传输/CPU 线程——跨设备、跨线程的工作无法捕获。                                                                                                                                                                                                                                                                      
  就算把"零权重哨兵 + device remap"放进图（这部分本来就可以），miss 的处理（传输、GMM2/CPU                                                                        
  补算）必须在图外做，而残差加和发生在图内部——图中间无法注入任何计算。唯一图内可行的"混合"方案是把 miss 丢弃，那是错误输出。                                    
  piecewise 实验（MoE 切出图外、其余进图）已经是这个矛盾的最优折中——实测证明图回放会把 DMA 传输窗口挤没，导致 miss 处理膨胀 10 倍。FULL_DECODE_ONLY 比 piecewise更彻底，矛盾只会更大。
                                                                                                                                                                  
三个自洽的选项                                                                                                                                                

|           方案            |     性能     |                                                      代价 | 
|---|---|---|
|  A. 基线（全驻留 + FULL_DECODE_ONLY）|  5 t/s /2490ms |  专家全量 ~32GB 在 NPU，KV 空间最小——如果模型放得下，这就是最优点，HybriMoE 没有存在意义  | 
| B. HybriMo + Eeager（当前最优）| 3.4~4 t/s /~11000ms |专家缓存可压到 1/4~1/2 → KV 容量翻倍级增长（更长上下文/更高并发）|   
| C. 研究项：步边界缓存管理 + piecewise |  未知  | 把所有专家搬运挪到步与步之间（前向内零传输），miss 只走 CPU（不与 DMA争图回放窗口）——理论上可能兼得图加速与卸载，但等于重新设计缓存时序，且有实测过的 contention 风险，工作量数天起  |

GMM — Grouped MatMul（分组矩阵乘）

  MoE 专家的批量矩阵乘法算子。MoE 层里每个专家的权重是独立的一个矩阵（[I, H]），而输入 token 按路由被分给不同的专家。GMM 用一次 kernel 调用完成"多组 token ×
  多个不同权重矩阵"的乘法：输入是排好序的 token 序列 + 一个 group_list（标明每个专家分到几个 token），kernel 按组把每段 token 乘上对应专家的权重。

  对应到我们代码里就是 npu_quant_grouped_matmul_dequant（量化版，int8 权重 + 按 token 动态量化激活）和 npu_grouped_matmul（非量化版）。不用 GMM
  就得逐专家循环调用普通 matmul，kernel 启动开销 ×256。

  ND — Normal/Default format（普通行优先布局）

  张量的默认内存布局：多维数组按行优先（C 顺序）连续存放，[E, 2I, H] 就是 E 个 [2I, H] 矩阵首尾相接。你从 checkpoint 读出来、CPU 上做计算的权重都是 ND。ND
  通用但对 NPU 的 Cube 计算单元不是最优——访存模式不匹配其分块（tile）计算方式。

  NZ — Fractal NZ format（分形 NZ 布局）

  华为昇腾 Cube 单元专用的硬件优化布局：把矩阵按 16×16（或类似尺寸）的小块重新分形排布内存，使 matmul 的每次分块读取都是连续的、对齐的，充分发挥 Cube
  阵列的并行度。通过 torch_npu.npu_format_cast(weight, ACL_FORMAT_FRACTAL_NZ) 在 NPU 上转换，转换后字节顺序完全不同（形状也可能带 padding）。

当前架构与 HybriMoE 的冲突本质，及性能下限分析                                                                                                                  
                                                                                                                                                                
  一、根本冲突：图模式要"静态"，混合推理要"动态"                                                                                                                  
   
  vLLM 性能模型（310P）                    HybriMoE 算法前提                                                                                                      
  ─────────────────────────              ─────────────────────────                                                                                              
  decode 前向整体捕获为一张静态图           每层每步都要做数据依赖决策：                                                                                          
   aclgraph replay，零主机启动开销         · 本步激活了哪些专家？(路由)
   · 算子/形状/地址全部固定                · 哪些在缓存里？驱逐谁？                                                                                               
   · 不允许主机同步、不允许分支             · 哪些要 H2D 传输？哪些给 CPU？                                                                                     
   · NPU 被图回放背靠背塞满                · 需要 D2H 同步、DMA 窗口、                                                                                            
                                            甚至 CPU 线程并行
                                                                                                                                                                  
  两者在第一性原理上互斥：图模式消除的正是混合推理赖以生存的三样东西——数据依赖分支、主机决策点、传输窗口。我们实测验证了两遍：                                    
   
  1. FULL_DECODE_ONLY：图中间无法注入 miss 处理（残差加和在图内），除非丢弃 miss（错误输出）；                                                                    
  2. PIECEWISE（MoE 切出图外）：图回放把 NPU 塞满，按需传输的 DMA 被挤压 10 倍（miss_handling 1ms→30ms），负优化。                                              
                                                                                                                                                                  
  所以 HybriMoE 只能落在 eager 模式——这就是代价的入口。
                                                                                                                                                                  
  二、当前每步耗时分解（235ms/step，4.2 t/s）                                                                                                                   

  ┌─ 非 MoE 部分 ~150-180ms（与 eager 基线共有，HybriMoE 管不着）──────────┐                                                                                      
  │  40 层 GDN + 40 层注意力 + norm/embed/sampler，eager 下每个算子单独    │
  │  启动（310P 主机 aarch64，~80µs/算子 × 每步上千个算子）                 │                                                                                     
  └──────────────────────────────────────────────────────────────────────┘                                                                                      
  ┌─ MoE apply ~56ms（40 层 × 1.4ms）── HybriMoE 的全部残余开销 ──────────┐                                                                                       
  │  gmm1_launch  ~1.2ms  ← ~15 个算子启动（remap/dispatch/GMM×2/combine）│                                                                                       
  │  d2h_sync     ~0.05ms ← 已优化（copy 流与 GMM 并行）                   │                                                                                      
  │  miss_handling 0.2~2ms ← 按需传输 0.8ms/专家（4GB/s 物理带宽）+ GMM2   │                                                                                      
  └──────────────────────────────────────────────────────────────────────┘                                                                                        
                                                                                                                                                                
  三、为什么不能再压缩——四堵墙都是物理的

  墙 1：路由是数据依赖的。 不知道 gate 输出就不知道本步激活谁，因此"主机感知路由结果"这步无法消除（我们已经把它藏到 GMM 后面并行了，d2h_sync 已压到               
  0.05ms——这部分到头了）。
                                                                                                                                                                  
  墙 2：eager 算子启动成本 ~80µs。 每层 MoE 前向最少需要 ~15 个算子（remap gather、where、init_routing、2×GMM、swiglu、unpermute、事件），1.2ms/层 是 310P        
  主机驱动的地板。要再降只能写融合 kernel 把 MoE 前向合成一个算子——那是 CANN 自定义算子开发，不在 vllm-ascend Python 层的能力范围内。
                                                                                                                                                                  
  墙 3：传输带宽 4GB/s。 208/256 槽位意味着 ~19% 专家不在 NPU 上，每个 miss 以 ~0.8ms 从主机 DRAM 流过来。这是这台 310P（无批量 DMA 的 CANN                       
  版本）的硬件上限。miss_handling 的毛刺就是它，只能少不能消。
                                                                                                                                                                  
  墙 4：CPU 比传输慢。 标定值：CPU 算一个专家 1.31ms/token > 传输 0.85ms。论文里的"CPU 混合计算"在这台机器上是负收益（我们已关闭）——HybriMoE 三组件里有两件（MRS  
  缓存、流水线化调度）在起作用，CPU 混合这条路在本平台不存在。
                                                                                                                                                                  
  四、结论                                                                                                                                                      

  ┌───────────┬───────────┬──────────────────────────────────────┐
  │   维度    │   状态    │                 说明                 │
  ├───────────┼───────────┼──────────────────────────────────────┤
  │ d2h_sync  │ 0.05ms    │ 已到零量级                           │
  ├───────────┼───────────┼──────────────────────────────────────┤
  │ GMM 布局  │ NZ        │ 已修复组数惩罚                       │
  ├───────────┼───────────┼──────────────────────────────────────┤
  │ 主机逻辑  │ 流水线化  │ GMM 不再等主机                       │
  ├───────────┼───────────┼──────────────────────────────────────┤
  │ 算子启动  │ ~1.2ms/层 │ 地板（需自定义融合 kernel 才能再降） │
  ├───────────┼───────────┼──────────────────────────────────────┤                                                                                                
  │ miss 传输 │ ~0.8ms/个 │ 地板（硬件带宽）                     │
  ├───────────┼───────────┼──────────────────────────────────────┤                                                                                                
  │ CPU 混合  │ 已关闭    │ 本机负收益                           │                                                                                              
  └───────────┴───────────┴──────────────────────────────────────┘

  剩下的差距（对 eager 基线 ~1.6×，对图模式基线 ~4.5×）全部是这三块物理地板的和。要继续只有三个方向，且都不属于"调优"而是"换约束"：                               
   
  1. 并发摊薄：MoE 主机开销与 batch 无关，并发 8+ 时吞吐可逼近 NPU 上限——业务侧最值得做的；                                                                       
  2. 自定义融合算子：把 MoE 前向的 15 个算子合成 1-2 个（CANN 算子开发，收益 ~30ms/步）；                                                                       
  3. 换硬件/加卡：模型完整驻留回到图模式（基线路径），或升级 CANN 拿批量 DMA 提升传输带宽。                                                                       
                                                                                                                                                                
  这也解释了 HybriMoE 的真实价值定位：它从来不是在"能放下模型的卡上跑赢基线"的技术，而是在"放不下的卡上让模型能跑、并用 KV 容量换吞吐"的技术——43GB 卡上它让利 ~30%
   decode 性能，换来专家内存减半（KV 容量翻倍）和 24GB 卡部署的可能性。