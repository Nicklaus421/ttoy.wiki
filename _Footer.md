VLLM_ASCEND_SPARSE_PREFIX_CACHE_NUM_CHECKPOINTS=128
VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=hist_exp_decay
(Worker_TP3 pid=32226) INFO 11-03 04:02:22 [model_runner_v1.py:845] Sparse prefix cache enabled (interval=256 tokens).
(APIServer pid=32166) INFO 11-03 04:03:00 [loggers.py:271] Engine 000: Avg prompt throughput: 3502.7 tokens/s, Avg generation throughput: 18.7 tokens/s, Running: 15 reqs, Waiting: 17 reqs, GPU KV cache usage: 12.9%, Prefix cache hit rate: 6.1%
(APIServer pid=32166) INFO 11-03 04:03:10 [loggers.py:271] Engine 000: Avg prompt throughput: 6504.2 tokens/s, Avg generation throughput: 169.9 tokens/s, Running: 32 reqs, Waiting: 0 reqs, GPU KV cache usage: 25.5%, Prefix cache hit rate: 9.0%
(APIServer pid=32166) INFO 11-03 04:03:20 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 681.2 tokens/s, Running: 32 reqs, Waiting: 0 reqs, GPU KV cache usage: 26.2%, Prefix cache hit rate: 9.0%
(APIServer pid=32166) INFO 11-03 04:05:20 [loggers.py:271] Engine 000: Avg prompt throughput: 4291.2 tokens/s, Avg generation throughput: 321.9 tokens/s, Running: 32 reqs, Waiting: 0 reqs, GPU KV cache usage: 25.8%, Prefix cache hit rate: 11.5%
(APIServer pid=32166) INFO 11-03 04:05:30 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 668.4 tokens/s, Running: 32 reqs, Waiting: 0 reqs, GPU KV cache usage: 26.4%, Prefix cache hit rate: 11.5%
(APIServer pid=32166) INFO 11-03 04:06:20 [loggers.py:271] Engine 000: Avg prompt throughput: 2249.1 tokens/s, Avg generation throughput: 355.7 tokens/s, Running: 24 reqs, Waiting: 0 reqs, GPU KV cache usage: 20.2%, Prefix cache hit rate: 15.1%
(APIServer pid=32166) INFO 11-03 04:06:30 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 527.8 tokens/s, Running: 24 reqs, Waiting: 0 reqs, GPU KV cache usage: 21.0%, Prefix cache hit rate: 15.1%