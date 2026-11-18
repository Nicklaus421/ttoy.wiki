VLLM_ASCEND_SPARSE_PREFIX_CACHE_BUDGET_GB=16
VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_CHECKPOINT_INTERVAL=256
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=fixed_interval
VLLM_ASCEND_SPARSE_PREFIX_CACHE_WARMUP_REQUESTS=32
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STEP_ALIGN=256
VLLM_ASCEND_SPARSE_PREFIX_CACHE_DEBUG=1

Chunked prefill is enabled with max_num_batched_tokens=4096
Mamba cache mode is set to 'align' for Qwen3_5ForConditionalGeneration by default when prefix caching is enabled

(Worker_TP0 pid=72772) WARNING 11-18 03:03:18 [patch.py:977] Sparse PC debug: prepare_inputs hook fired #1 (pid=72772, enabled=False) before restore.
(Worker_TP0 pid=72772) INFO 11-18 03:03:18 [patch.py:549] Sparse prefix cache enabled (interval=256 tokens, mamba_block_size=512, position_align=512, capture_mode=step_end, budget=16.00 GiB, debug).
(Worker_TP0 pid=72772) WARNING 11-18 03:03:18 [patch.py:592] Sparse PC debug: init active in this process (pid=72772, is_hybrid=True, interval=256, mamba_block_size=512, position_align=512, capture_mode=step_end, prefill_chunk=0, n_kv_groups=4, groups=['FullAttentionSpec', 'MambaSpec', 'MambaSpec', 'MambaSpec']).
(Worker_TP2 pid=72774) WARNING 11-18 03:03:18 [patch.py:977] Sparse PC debug: prepare_inputs hook fired #1 (pid=72774, enabled=False) before restore.
(Worker_TP1 pid=72773) WARNING 11-18 03:03:18 [patch.py:977] Sparse PC debug: prepare_inputs hook fired #1 (pid=72773, enabled=False) before restore.
(Worker_TP2 pid=72774) INFO 11-18 03:03:18 [patch.py:549] Sparse prefix cache enabled (interval=256 tokens, mamba_block_size=512, position_align=512, capture_mode=step_end, budget=16.00 GiB, debug).
(Worker_TP2 pid=72774) WARNING 11-18 03:03:18 [patch.py:592] Sparse PC debug: init active in this process (pid=72774, is_hybrid=True, interval=256, mamba_block_size=512, position_align=512, capture_mode=step_end, prefill_chunk=0, n_kv_groups=4, groups=['FullAttentionSpec', 'MambaSpec', 'MambaSpec', 'MambaSpec']).
(Worker_TP1 pid=72773) INFO 11-18 03:03:18 [patch.py:549] Sparse prefix cache enabled (interval=256 tokens, mamba_block_size=512, position_align=512, capture_mode=step_end, budget=16.00 GiB, debug).
(Worker_TP1 pid=72773) WARNING 11-18 03:03:18 [patch.py:592] Sparse PC debug: init active in this process (pid=72773, is_hybrid=True, interval=256, mamba_block_size=512, position_align=512, capture_mode=step_end, prefill_chunk=0, n_kv_groups=4, groups=['FullAttentionSpec', 'MambaSpec', 'MambaSpec', 'MambaSpec']).
(Worker_TP3 pid=72775) WARNING 11-18 03:03:18 [patch.py:977] Sparse PC debug: prepare_inputs hook fired #1 (pid=72775, enabled=False) before restore.
(Worker_TP3 pid=72775) INFO 11-18 03:03:18 [patch.py:549] Sparse prefix cache enabled (interval=256 tokens, mamba_block_size=512, position_align=512, capture_mode=step_end, budget=16.00 GiB, debug).
(Worker_TP3 pid=72775) WARNING 11-18 03:03:18 [patch.py:592] Sparse PC debug: init active in this process (pid=72775, is_hybrid=True, interval=256, mamba_block_size=512, position_align=512, capture_mode=step_end, prefill_chunk=0, n_kv_groups=4, groups=['FullAttentionSpec', 'MambaSpec', 'MambaSpec', 'MambaSpec']).
(Worker_TP2 pid=72774) WARNING 11-18 03:03:18 [patch.py:977] Sparse PC debug: prepare_inputs hook fired #2 (pid=72774, enabled=True) before restore.
(Worker_TP3 pid=72775) WARNING 11-18 03:03:18 [patch.py:945] Sparse PC debug: capture hook fired #1 (pid=72775, n_reqs=1, enabled=True) before capture.
(Worker_TP3 pid=72775) WARNING 11-18 03:03:18 [patch.py:759] Sparse PC debug: capture call #1 n_reqs=1 mamba_layers=48 kv_caches_empty=False
(Worker_TP0 pid=72772) WARNING 11-18 03:03:19 [patch.py:913] Sparse PC capture: req=chatcmpl-88e250c2527adf19-adee3511 pos=8192 src_idx=15 block=20 norm=844.183 buffer={'type': 'CheckpointBuffer', 'n_entries': 2, 'budget_bytes': 17179869184, 'used_bytes': 39223296, 'n_evictions': 0}
(Worker_TP3 pid=72775) WARNING 11-18 03:03:19 [patch.py:913] Sparse PC capture: req=chatcmpl-88e250c2527adf19-adee3511 pos=8192 src_idx=15 block=20 norm=821.287 buffer={'type': 'CheckpointBuffer', 'n_entries': 2, 'budget_bytes': 17179869184, 'used_bytes': 39223296, 'n_evictions': 0}

(Worker_TP3 pid=72775) WARNING 11-18 03:15:39 [patch.py:690] Sparse PC restore MISS: req=chatcmpl-bc7897c2884bf62d-98abc8c8 C=32256 — no checkpoint in the buffer (real misses so far: 151). The recompute will run from an invalid initial state; expect degraded output for this request. Raise VLLM_ASCEND_SPARSE_PREFIX_CACHE_BUDGET_GB and/or set VLLM_ASCEND_SPARSE_PREFIX_CACHE_STEP_ALIGN to the prefill chunk size.
(Worker_TP1 pid=72773) WARNING 11-18 03:15:39 [patch.py:690] Sparse PC restore MISS: req=chatcmpl-bc7897c2884bf62d-98abc8c8 C=32256 — no checkpoint in the buffer (real misses so far: 151). The recompute will run from an invalid initial state; expect degraded output for this request. Raise VLLM_ASCEND_SPARSE_PREFIX_CACHE_BUDGET_GB and/or set VLLM_ASCEND_SPARSE_PREFIX_CACHE_STEP_ALIGN to the prefill chunk size.
