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