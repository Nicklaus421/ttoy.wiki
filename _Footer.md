(Worker_TP3 pid=59879) WARNING 11-17 04:00:39 [patch.py:652] Sparse PC debug: capture req=chatcmpl-bd39cd75c585acf5-846b2702 skip=none nct=32836 num_tokens=32838
(Worker_TP2 pid=59878) WARNING 11-17 04:00:39 [patch.py:652] Sparse PC debug: capture req=chatcmpl-bd39cd75c585acf5-846b2702 skip=none nct=32836 num_tokens=32838
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055] WorkerProc hit an exception.
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055] Traceback (most recent call last):
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/vllm-workspace/vllm/vllm/v1/executor/multiproc_executor.py", line 1047, in _execute_worker_rpc
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     output = func(*args, **kwargs)
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/usr/local/python3.12.16/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     return func(*args, **kwargs)
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/worker.py", line 846, in sample_tokens
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     output = self.model_runner.sample_tokens(grammar_output)
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/usr/local/python3.12.16/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     return func(*args, **kwargs)
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2950, in sample_tokens
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     self._update_states_after_model_execute(sampler_output.sampled_token_ids, scheduler_output)
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/workspace/vllm-ascend-sparsepc-plugin-main/src/vllm_ascend_sparse_pc/patch.py", line 744, in patched_update_after
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     self._maybe_capture_sparse_checkpoints()
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/workspace/vllm-ascend-sparsepc-plugin-main/src/vllm_ascend_sparse_pc/patch.py", line 669, in _maybe_capture_sparse_checkpoints
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     recurrent, conv = capture_checkpoint_state(
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]                       ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/workspace/vllm-ascend-sparsepc-plugin-main/src/vllm_ascend_sparse_pc/runner.py", line 99, in capture_checkpoint_state
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     conv[layer_idx] = _view_from_spec(
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]                       ^^^^^^^^^^^^^^^^
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]   File "/workspace/vllm-ascend-sparsepc-plugin-main/src/vllm_ascend_sparse_pc/runner.py", line 74, in _view_from_spec
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]     flat_state = state.view(-1)
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055]                  ^^^^^^^^^^^^^^
(Worker_TP3 pid=59879) ERROR 11-17 04:00:39 [multiproc_executor.py:1055] RuntimeError: view size is not compatible with input tensor's size and stride (at least one dimension spans across two contiguous subspaces). Use .reshape(...) instead.