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


(EngineCore pid=14803) INFO 09-07 11:08:52 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.838ms, decode.d2h_sync=0.050ms, decode.gmm1_launch=0.924ms, decode.miss_handling=0.351ms, decode.prefetch=0.000ms, decode.total=2.168ms, stream.d2h_sync=20.115ms, stream.sched=0.384ms, stream.total=59.234ms, stream.wave_host=2.154ms, stream.wave_npu=56.691ms, xfer.mirror_event=0.892ms, xfer.nz_cast=0.140ms, xfer.scales=0.087ms, xfer.slot_copy=0.380ms, xfer.staging_h2d=0.129ms, xfer.victim=0.197ms | expert cache hit rate: 0.973
(APIServer pid=14786) INFO 09-07 11:08:55 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 2.4 tokens/s, Running: 6 reqs, Waiting: 14 reqs, GPU KV cache usage: 85.7%, Prefix cache hit rate: 0.0%
(APIServer pid=14786) INFO 09-07 11:08:55 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 1.20 tokens/s, Drafted throughput: 1.20 tokens/s, Accepted: 12 tokens, Drafted: 12 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=14786) INFO 09-07 11:09:05 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 2.4 tokens/s, Running: 6 reqs, Waiting: 14 reqs, GPU KV cache usage: 85.7%, Prefix cache hit rate: 0.0%
(APIServer pid=14786) INFO 09-07 11:09:05 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 1.20 tokens/s, Drafted throughput: 1.20 tokens/s, Accepted: 12 tokens, Drafted: 12 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=14786) INFO 09-07 11:09:15 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 2.4 tokens/s, Running: 6 reqs, Waiting: 14 reqs, GPU KV cache usage: 85.7%, Prefix cache hit rate: 0.0%
(APIServer pid=14786) INFO 09-07 11:09:15 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 1.20 tokens/s, Drafted throughput: 1.20 tokens/s, Accepted: 12 tokens, Drafted: 12 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=14786) INFO:     127.0.0.1:34878 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=14786) INFO 09-07 11:09:25 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.1 tokens/s, Running: 6 reqs, Waiting: 13 reqs, GPU KV cache usage: 84.1%, Prefix cache hit rate: 0.0%
(APIServer pid=14786) INFO 09-07 11:09:25 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.60 tokens/s, Drafted throughput: 0.60 tokens/s, Accepted: 6 tokens, Drafted: 6 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=14803) INFO 09-07 11:09:34 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.634ms, decode.d2h_sync=0.040ms, decode.gmm1_launch=0.711ms, decode.miss_handling=0.230ms, decode.prefetch=0.000ms, decode.total=1.618ms, stream.d2h_sync=26.272ms, stream.sched=0.596ms, stream.total=109.180ms, stream.wave_host=3.351ms, stream.wave_npu=105.224ms, xfer.mirror_event=1.618ms, xfer.nz_cast=0.233ms, xfer.scales=0.155ms, xfer.slot_copy=0.764ms, xfer.staging_h2d=0.228ms, xfer.victim=0.338ms | expert cache hit rate: 0.973
(APIServer pid=14786) INFO:     127.0.0.1:34880 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=14786) INFO 09-07 11:09:35 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.0 tokens/s, Running: 6 reqs, Waiting: 12 reqs, GPU KV cache usage: 82.5%, Prefix cache hit rate: 0.0%
(APIServer pid=14786) INFO 09-07 11:09:35 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.50 tokens/s, Drafted throughput: 0.50 tokens/s, Accepted: 5 tokens, Drafted: 5 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%