hybriMoE+MTP执行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 \
--host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 \
--max_num_seqs 20  --max-model-len 3096 --trust-remote-code \
--speculative-config '{"method": "qwen3_5_mtp", "num_speculative_tokens": 1, "enforce_eager": true, "disable_padded_drafter_batch": false}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 224, "enable_cpu_experts": false, "decode_token_threshold": 64, "prefetch_size": 2, "profile_phases": false}}' \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'


vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --host 0.0.0.0 --port 8090 \
--served-model-name Qwen3-5 --trust-remote-code --max_num_seqs 20 --max-model-len 3096 \
--gpu_memory_utilization 0.96 --mamba-ssm-cache-dtype float16 --dtype float16 --language-model-only  \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'



(APIServer pid=3862) INFO 09-03 14:33:16 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 6 reqs, Waiting: 14 reqs, GPU KV cache usage: 84.1%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:33:26 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 2.4 tokens/s, Running: 6 reqs, Waiting: 14 reqs, GPU KV cache usage: 84.1%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:33:26 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.60 tokens/s, Drafted throughput: 0.60 tokens/s, Accepted: 12 tokens, Drafted: 12 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=3862) INFO 09-03 14:33:36 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.2 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 96.8%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:33:36 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.60 tokens/s, Drafted throughput: 0.60 tokens/s, Accepted: 6 tokens, Drafted: 6 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=3862) INFO 09-03 14:33:46 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.2 tokens/s, Running: 6 reqs, Waiting: 14 reqs, GPU KV cache usage: 84.1%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:33:46 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.60 tokens/s, Drafted throughput: 0.60 tokens/s, Accepted: 6 tokens, Drafted: 6 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=3862) INFO:     127.0.0.1:52450 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=3862) INFO 09-03 14:33:56 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.2 tokens/s, Running: 6 reqs, Waiting: 13 reqs, GPU KV cache usage: 82.5%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:33:56 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.60 tokens/s, Drafted throughput: 0.60 tokens/s, Accepted: 6 tokens, Drafted: 6 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=3862) INFO 09-03 14:34:06 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 6 reqs, Waiting: 13 reqs, GPU KV cache usage: 82.5%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:34:16 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.0 tokens/s, Running: 7 reqs, Waiting: 12 reqs, GPU KV cache usage: 95.2%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:34:16 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.25 tokens/s, Drafted throughput: 0.25 tokens/s, Accepted: 5 tokens, Drafted: 5 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=3862) INFO:     127.0.0.1:52452 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=3862) INFO 09-03 14:34:26 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.1 tokens/s, Running: 6 reqs, Waiting: 13 reqs, GPU KV cache usage: 81.0%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:34:26 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.50 tokens/s, Drafted throughput: 0.50 tokens/s, Accepted: 5 tokens, Drafted: 5 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=3862) INFO:     127.0.0.1:52454 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=3862) INFO 09-03 14:34:36 [loggers.py:271] Engine 000: Avg prompt throughput: 203.6 tokens/s, Avg generation throughput: 1.0 tokens/s, Running: 6 reqs, Waiting: 12 reqs, GPU KV cache usage: 79.4%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:34:36 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.50 tokens/s, Drafted throughput: 0.50 tokens/s, Accepted: 5 tokens, Drafted: 5 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=3862) INFO 09-03 14:34:46 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 6 reqs, Waiting: 12 reqs, GPU KV cache usage: 79.4%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO:     127.0.0.1:52456 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=3862) INFO:     127.0.0.1:52458 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=3862) INFO 09-03 14:34:56 [loggers.py:271] Engine 000: Avg prompt throughput: 191.8 tokens/s, Avg generation throughput: 1.0 tokens/s, Running: 5 reqs, Waiting: 12 reqs, GPU KV cache usage: 65.1%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:34:56 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.25 tokens/s, Drafted throughput: 0.25 tokens/s, Accepted: 5 tokens, Drafted: 5 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=3862) INFO 09-03 14:35:06 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.8 tokens/s, Running: 7 reqs, Waiting: 11 reqs, GPU KV cache usage: 88.9%, Prefix cache hit rate: 0.0%
(APIServer pid=3862) INFO 09-03 14:35:06 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.40 tokens/s, Drafted throughput: 0.40 tokens/s, Accepted: 4 tokens, Drafted: 4 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%


