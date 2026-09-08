hybriMoE+MTP执行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 \
--host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 \
--max_num_seqs 20  --max-model-len 3096 --trust-remote-code \
--speculative-config '{"method": "mtp", "num_speculative_tokens": 1}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 224, "enable_cpu_experts": true, "decode_token_threshold": 64, "prefetch_size": 0, "profile_phases": true}}' \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'



1. prefill chunk 阻塞 decode：2048 token 的 chunk ≈ 61层 × 40ms ≈ 2.4s，期间 decode 停顿（所以 generation 只有 7-12 tok/s 而非理论值 ~40）。可试 max_num_batched_tokens 降到    
  1024——单次 chunk 停顿减半、decode 交织更平滑（传输总量只多 ~10%，因为 chunk 间缓存是保留的）。
  2. KV cache 硬顶：22,016 tokens = 3096 长度下 7 并发，压测 18 并发必然排队。在 slots=224 不可动的前提下，只剩两个旋钮：max-model-len 调小（如 2048 → 并发                       
  ~10.7），或压测并发降到 ≤7 匹配实际容量。另外注意到启动日志 Available KV cache memory: 1.56 GiB (halved for workspace) —— 310P worker 把可用显存对半分给 workspace，如果这个    
  halving 是 worker_310p.py 里可调的逻辑，值得看一眼是否能调比例（这是混合 mamba 模型的状态缓存需求，改动需谨慎）。
                                                                                                                                                                                  
  代码侧可继续的方向（优先级排序）                          

  1. decode.gmm1_launch 1.5-1.8ms/层：每层 ~61 次发射累计 ~100ms/前向，是 decode 剩下的最大项。可做 MoE 发射路径瘦身（合并 remap 的几个小算子、减少 event 记录次数），收益约      
  0.5ms/层；
  2. prefill 尾部专家分流 CPU（按 token 数阈值）：粗算收益接近打平（省 ~12% 传输量 vs 弱 CPU 算力），暂不建议做；                                                                 
  3. 若后续 CANN 升级使 swap_blocks_batch 可用，传输效率会有阶跃式提升，届时 prefill 地板直接下降。
                                                                                                                                                                                  
  建议下一步：slots 调回 224 + max_num_batched_tokens: 1024（如可配）+ 压测并发 ≤7，得到的指标就是这套硬件上 hybrimoe 图模式的真实水位。如果你确认 gmm1_launch                    
  的瘦身值得做，我可以继续改。