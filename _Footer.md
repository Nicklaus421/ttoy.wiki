VLLM_ASCEND_SPARSE_PREFIX_CACHE_BUDGET_GB=4.0
VLLM_ASCEND_SPARSE_PREFIX_CACHE_NUM_CHECKPOINTS=32
VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=hist_exp_decay
VLLM_ASCEND_SPARSE_PREFIX_CACHE_WARMUP_REQUESTS=200

(APIServer pid=282901) INFO 11-01 08:13:02 [loggers.py:271] Engine 000: Avg prompt throughput: 6787.0 tokens/s, Avg generation throughput: 29.8 tokens/s, Running: 20 reqs, Waiting: 12 reqs, GPU KV cache usage: 91.4%, Prefix cache hit rate: 0.5%
(EngineCore pid=282931) INFO 11-01 08:13:12 [patch_kv_cache_coordinator.py:260] Sparse prefix cache: warmup complete (200 observations, 2 non-empty bins, max overlap depth 31488 tokens).
(APIServer pid=282901) INFO 11-01 08:13:12 [loggers.py:271] Engine 000: Avg prompt throughput: 9878.1 tokens/s, Avg generation throughput: 35.2 tokens/s, Running: 21 reqs, Waiting: 11 reqs, GPU KV cache usage: 99.2%, Prefix cache hit rate: 0.5%
(APIServer pid=282901) INFO 11-01 08:13:22 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 21 reqs, Waiting: 11 reqs, GPU KV cache usage: 99.2%, Prefix cache hit rate: 0.5%
(EngineCore pid=282931) INFO 11-01 08:14:33 [patch_kv_cache_coordinator.py:284] Sparse prefix cache: solved DP placement after 200 observations (32 checkpoints: [976, 1952, 2928, 3920, 4912, 5888, 6880, 7856, 8848, 9824, 10800, 11776, 12768, 13760, 14736, 15712, 16688, 17664, 18640, 19632, 20624, 21600, 22592, 23584, 24576, 25568, 26560, 27552, 28528, 29520, 30496, 31488]).
(APIServer pid=282901) INFO 11-01 08:14:42 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 199.3 tokens/s, Running: 21 reqs, Waiting: 11 reqs, GPU KV cache usage: 99.4%, Prefix cache hit rate: 0.3%
(APIServer pid=282901) INFO 11-01 08:14:52 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 104.0 tokens/s, Running: 21 reqs, Waiting: 11 reqs, GPU KV cache usage: 99.4%, Prefix cache hit rate: 0.3%
(APIServer pid=282901) INFO 11-01 08:23:52 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 360.0 tokens/s, Running: 20 reqs, Waiting: 12 reqs, GPU KV cache usage: 95.7%, Prefix cache hit rate: 0.0%
(APIServer pid=282901) INFO 11-01 08:24:02 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 357.9 tokens/s, Running: 20 reqs, Waiting: 12 reqs, GPU KV cache usage: 95.9%, Prefix cache hit rate: 0.0%
