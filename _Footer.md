VLLM_ASCEND_SPARSE_PREFIX_CACHE_NUM_CHECKPOINTS=16
VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=hist_exp_decay
VLLM_ASCEND_SPARSE_PREFIX_CACHE_WARMUP_REQUESTS=200

(APIServer pid=7225) INFO 11-02 06:35:40 [loggers.py:271] Engine 000: Avg prompt throughput: 6663.1 tokens/s, Avg generation throughput: 16.2 tokens/s, Running: 11 reqs, Waiting: 21 reqs, GPU KV cache usage: 50.6%, Prefix cache hit rate: 1.0%
(EngineCore pid=7255) INFO 11-02 06:35:41 [patch_kv_cache_coordinator.py:260] Sparse prefix cache: warmup complete (100 observations, 2 non-empty bins, max overlap depth 31488 tokens).
(APIServer pid=7225) INFO 11-02 06:35:50 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 2.0 tokens/s, Running: 11 reqs, Waiting: 21 reqs, GPU KV cache usage: 51.6%, Prefix cache hit rate: 1.0%
(APIServer pid=7225) INFO 11-02 06:36:00 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 11 reqs, Waiting: 21 reqs, GPU KV cache usage: 51.6%, Prefix cache hit rate: 1.0%
(EngineCore pid=7255) INFO 11-02 06:36:19 [patch_kv_cache_coordinator.py:284] Sparse prefix cache: solved DP placement after 100 observations (16 checkpoints: [1968, 3936, 5904, 7872, 9840, 11808, 13776, 15744, 17712, 19680, 21648, 23616, 25584, 27552, 29520, 31488]).
(APIServer pid=7225) INFO 11-02 06:36:20 [loggers.py:271] Engine 000: Avg prompt throughput: 3401.1 tokens/s, Avg generation throughput: 3.1 tokens/s, Running: 12 reqs, Waiting: 20 reqs, GPU KV cache usage: 53.5%, Prefix cache hit rate: 0.9%
(APIServer pid=7225) INFO 11-02 06:36:30 [loggers.py:271] Engine 000: Avg prompt throughput: 6970.2 tokens/s, Avg generation throughput: 20.9 tokens/s, Running: 14 reqs, Waiting: 18 reqs, GPU KV cache usage: 63.2%, Prefix cache hit rate: 0.8%
(APIServer pid=7225) INFO 11-02 06:43:00 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 338.0 tokens/s, Running: 21 reqs, Waiting: 11 reqs, GPU KV cache usage: 98.7%, Prefix cache hit rate: 0.0%

