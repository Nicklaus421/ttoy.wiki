hybriMoE+MTP执行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 \
--host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 \
--max_num_seqs 20  --max-model-len 3096 --trust-remote-code \
--speculative-config '{"method": "mtp", "num_speculative_tokens": 1}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 224, "enable_cpu_experts": true, "decode_token_threshold": 64, "prefetch_size": 0, "profile_phases": true}}' \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'


vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --host 0.0.0.0 --port 8090 \
--served-model-name Qwen3-5 --trust-remote-code --max_num_seqs 20 --max-model-len 3096 \
--gpu_memory_utilization 0.96 --mamba-ssm-cache-dtype float16 --dtype float16 --language-model-only  \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'


(EngineCore pid=13630) INFO 09-07 08:43:45 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.509ms, decode.d2h_sync=0.047ms, decode.gmm1_launch=0.837ms, decode.miss_handling=0.236ms, decode.prefetch=0.000ms, decode.total=1.633ms, stream.d2h_sync=18.791ms, stream.sched=0.378ms, stream.total=110.436ms, stream.wave_host=108.757ms, stream.wave_npu=1.296ms, xfer.mirror_event=107.398ms, xfer.nz_cast=0.159ms, xfer.scales=0.146ms, xfer.slot_copy=0.655ms, xfer.staging_h2d=0.190ms, xfer.victim=0.267ms | expert cache hit rate: 0.959
(APIServer pid=13613) INFO 09-07 08:43:54 [loggers.py:271] Engine 000: Avg prompt throughput: 209.1 tokens/s, Avg generation throughput: 0.1 tokens/s, Running: 3 reqs, Waiting: 17 reqs, GPU KV cache usage: 38.1%, Prefix cache hit rate: 0.0%
(APIServer pid=13613) INFO 09-07 08:44:04 [loggers.py:271] Engine 000: Avg prompt throughput: 204.0 tokens/s, Avg generation throughput: 0.3 tokens/s, Running: 4 reqs, Waiting: 16 reqs, GPU KV cache usage: 50.8%, Prefix cache hit rate: 0.0%
(APIServer pid=13613) INFO 09-07 08:44:04 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.02 tokens/s, Drafted throughput: 0.02 tokens/s, Accepted: 1 tokens, Drafted: 1 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=13613) INFO 09-07 08:44:14 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 4 reqs, Waiting: 16 reqs, GPU KV cache usage: 50.8%, Prefix cache hit rate: 0.0%
(APIServer pid=13613) INFO 09-07 08:44:24 [loggers.py:271] Engine 000: Avg prompt throughput: 213.7 tokens/s, Avg generation throughput: 0.5 tokens/s, Running: 6 reqs, Waiting: 14 reqs, GPU KV cache usage: 74.6%, Prefix cache hit rate: 0.0%
(APIServer pid=13613) INFO 09-07 08:44:24 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.10 tokens/s, Drafted throughput: 0.10 tokens/s, Accepted: 2 tokens, Drafted: 2 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=13613) INFO 09-07 08:44:34 [loggers.py:271] Engine 000: Avg prompt throughput: 382.4 tokens/s, Avg generation throughput: 0.8 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 87.3%, Prefix cache hit rate: 0.0%
(APIServer pid=13613) INFO 09-07 08:44:34 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.30 tokens/s, Drafted throughput: 0.30 tokens/s, Accepted: 3 tokens, Drafted: 3 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=13630) INFO 09-07 08:44:43 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.283ms, decode.d2h_sync=0.029ms, decode.gmm1_launch=0.529ms, decode.miss_handling=0.186ms, decode.prefetch=0.000ms, decode.total=1.029ms, stream.d2h_sync=28.940ms, stream.sched=0.556ms, stream.total=169.494ms, stream.wave_host=166.860ms, stream.wave_npu=2.069ms, xfer.mirror_event=164.762ms, xfer.nz_cast=0.234ms, xfer.scales=0.224ms, xfer.slot_copy=0.993ms, xfer.staging_h2d=0.269ms, xfer.victim=0.397ms | expert cache hit rate: 0.956