VLLM_ASCEND_SPARSE_PREFIX_CACHE_BUDGET_GB=16
VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_CHECKPOINT_INTERVAL=3584
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=fixed_interval
VLLM_ASCEND_SPARSE_PREFIX_CACHE_WARMUP_REQUESTS=32
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STEP_ALIGN=3584
VLLM_ASCEND_SPARSE_PREFIX_CACHE_DEBUG=1

(Worker_TP1 pid=68635) WARNING 11-17 10:13:00 [patch.py:633] Sparse PC restore MISS: req=chatcmpl-899d0c6303ba5128-ba1f36e1 C=32841 — no checkpoint in the buffer (misses so far: 444050). The recompute will run from an invalid initial state; expect degraded output for this request. Raise VLLM_ASCEND_SPARSE_PREFIX_CACHE_BUDGET_GB and/or set VLLM_ASCEND_SPARSE_PREFIX_CACHE_STEP_ALIGN to the prefill chunk size.
(Worker_TP2 pid=68636) WARNING 11-17 10:13:00 [patch.py:633] Sparse PC restore MISS: req=chatcmpl-899d0c6303ba5128-ba1f36e1 C=32841 — no checkpoint in the buffer (misses so far: 444050). The recompute will run from an invalid initial state; expect degraded output for this request. Raise VLLM_ASCEND_SPARSE_PREFIX_CACHE_BUDGET_GB and/or set VLLM_ASCEND_SPARSE_PREFIX_CACHE_STEP_ALIGN to the prefill chunk size.
(Worker_TP3 pid=68637) WARNING 11-17 10:13:00 [patch.py:633] Sparse PC restore MISS: req=chatcmpl-899d0c6303ba5128-ba1f36e1 C=32841 — no checkpoint in the buffer (misses so far: 444050). The recompute will run from an invalid initial state; expect degraded output for this request. Raise VLLM_ASCEND_SPARSE_PREFIX_CACHE_BUDGET_GB and/or set VLLM_ASCEND_SPARSE_PREFIX_CACHE_STEP_ALIGN to the prefill chunk size.
(APIServer pid=68589) INFO 11-17 10:13:03 [loggers.py:315] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 182.5 tokens/s, Running: 0 reqs, Waiting: 0 reqs, NPU KV cache usage: 0.0%, Prefix cache hit rate: 36.7%