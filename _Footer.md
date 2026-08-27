运行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 8}}'

(APIServer pid=10102) INFO 08-26 09:32:13 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.8 tokens/s, Running: 0 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=10119) INFO 08-26 09:32:15 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.592ms, decode.cpu_wait_combine=0.577ms, decode.d2h_sync=5.269ms, decode.npu_launch=1.471ms, decode.prefetch=2.219ms, decode.sched=0.299ms, decode.total=13.150ms, decode.transfer_remap=2.713ms
(EngineCore pid=10119) INFO 08-26 09:32:19 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.329ms, decode.cpu_wait_combine=0.596ms, decode.d2h_sync=5.018ms, decode.npu_launch=1.029ms, decode.prefetch=1.662ms, decode.sched=0.338ms, decode.total=11.002ms, decode.transfer_remap=2.019ms
(EngineCore pid=10119) INFO 08-26 09:32:23 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.315ms, decode.cpu_wait_combine=0.385ms, decode.d2h_sync=4.759ms, decode.npu_launch=0.861ms, decode.prefetch=1.496ms, decode.sched=0.297ms, decode.total=9.792ms, decode.transfer_remap=1.669ms
(APIServer pid=10102) INFO 08-26 09:32:23 [loggers.py:271] Engine 000: Avg prompt throughput: 1.2 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.7%, Prefix cache hit rate: 0.0%
(EngineCore pid=10119) INFO 08-26 09:32:26 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.309ms, decode.cpu_wait_combine=0.384ms, decode.d2h_sync=4.454ms, decode.npu_launch=0.848ms, decode.prefetch=1.463ms, decode.sched=0.290ms, decode.total=9.190ms, decode.transfer_remap=1.432ms
(EngineCore pid=10119) INFO 08-26 09:32:29 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.298ms, decode.cpu_wait_combine=0.380ms, decode.d2h_sync=4.548ms, decode.npu_launch=0.821ms, decode.prefetch=1.412ms, decode.sched=0.286ms, decode.total=8.894ms, decode.transfer_remap=1.141ms
(EngineCore pid=10119) INFO 08-26 09:32:33 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.317ms, decode.cpu_wait_combine=0.443ms, decode.d2h_sync=4.180ms, decode.npu_launch=0.887ms, decode.prefetch=1.490ms, decode.sched=0.327ms, decode.total=8.880ms, decode.transfer_remap=1.227ms
(APIServer pid=10102) INFO 08-26 09:32:33 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.9 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.7%, Prefix cache hit rate: 0.0%
(APIServer pid=10102) INFO:     127.0.0.1:33274 - "POST /v1/completions HTTP/1.1" 200 OK
(EngineCore pid=10119) INFO 08-26 09:32:37 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.554ms, decode.cpu_wait_combine=0.475ms, decode.d2h_sync=3.979ms, decode.npu_launch=1.441ms, decode.prefetch=1.946ms, decode.sched=0.316ms, decode.total=11.346ms, decode.transfer_remap=2.625ms
(EngineCore pid=10119) INFO 08-26 09:32:41 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.314ms, decode.cpu_wait_combine=0.380ms, decode.d2h_sync=4.441ms, decode.npu_launch=0.900ms, decode.prefetch=1.486ms, decode.sched=0.314ms, decode.total=8.881ms, decode.transfer_remap=1.037ms
(APIServer pid=10102) INFO 08-26 09:32:43 [loggers.py:271] Engine 000: Avg prompt throughput: 1.2 tokens/s, Avg generation throughput: 1.6 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.7%, Prefix cache hit rate: 0.0%
(EngineCore pid=10119) INFO 08-26 09:32:44 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.286ms, decode.cpu_wait_combine=0.403ms, decode.d2h_sync=4.838ms, decode.npu_launch=0.842ms, decode.prefetch=1.402ms, decode.sched=0.278ms, decode.total=8.994ms, decode.transfer_remap=0.937ms
(EngineCore pid=10119) INFO 08-26 09:32:47 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.305ms, decode.cpu_wait_combine=0.425ms, decode.d2h_sync=4.471ms, decode.npu_launch=0.904ms, decode.prefetch=1.506ms, decode.sched=0.313ms, decode.total=8.839ms, decode.transfer_remap=0.905ms
(EngineCore pid=10119) INFO 08-26 09:32:51 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.308ms, decode.cpu_wait_combine=0.368ms, decode.d2h_sync=6.676ms, decode.npu_launch=0.897ms, decode.prefetch=1.451ms, decode.sched=0.326ms, decode.total=11.055ms, decode.transfer_remap=1.019ms
(APIServer pid=10102) INFO 08-26 09:32:53 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.8 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.7%, Prefix cache hit rate: 0.0%


我采用如下指令拉起hybirdMoE:
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 8}}'
然后采用如下指令拉起基线：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 127.0.0.1 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096
发现2者性能差异如下：
基线： 单卡310p 显存 41441MB，吞吐 5 tokens/s，prompt测试50 token输出时延为2490 ms。
hybirdMoE: 单卡310p显存40998，吞吐 1 token/s，prompt测试50 token输出时延为24237 ms.
目前发现：hybirdMoE显存可以降低443MB,  但是推理性能与基线相差近10倍。这不是一个量级，请你彻底分析推理瓶颈和并全面代码，使得推理性能获得加速，改进推理性能。

先说"显存只降 443MB"的误解

  两个进程都设了 gpu_memory_utilization=0.96——KV cache 会自动吃满剩余空间，所以 npu-smi 读数都会贴近 41GB。HybriMoE 的真实收益是"同样显存下 KV
  容量更大/上下文更长/并发更高"，不是读数下降。要看真实差异：去掉该参数或对比加载完成时刻的 KV block 数量。