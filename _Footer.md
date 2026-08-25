(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195] EngineCore failed to start.
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     super().__init__(
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 132, in __init__
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     kv_cache_config = self._initialize_kv_caches(vllm_config)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 257, in _initialize_kv_caches
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 147, in determine_available_memory
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return self.collective_rpc("determine_available_memory")
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 92, in collective_rpc
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/serial_utils.py", line 510, in run_method
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 79, in determine_available_memory
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     self.model_runner.profile_run()
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3694, in profile_run
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     super().profile_run()
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/worker/gpu_model_runner.py", line 6216, in profile_run
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     dummy_encoder_outputs = self.model.embed_multimodal(
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_vl.py", line 2690, in embed_multimodal
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     image_embeddings = self._process_image_input(multimodal_input)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_vl.py", line 2107, in _process_image_input
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     image_embeds = self.visual(pixel_values, grid_thw=grid_thw)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_vl.py", line 816, in forward
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     hidden_states = blk(
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                     ^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_vl.py", line 455, in forward
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     x = x + self.attn(
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]             ^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen2_5_vl.py", line 444, in forward
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     context_layer = self.attn(
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                     ^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/custom_op.py", line 136, in forward
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     return self._forward_method(*args, **kwargs)
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/ops/mm_encoder_attention.py", line 113, in forward_oot
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]     seq_lens_cpu = torch.diff(cu_seqlens).to("cpu")
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195] torch.OutOfMemoryError: The Inner error is reported as above. The process exits for this inner error, and the current working operator name is SelfAttentionOperation.
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195] Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195] Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195] [ERROR] 2026-08-25-10:44:40 (PID:4143, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195] [PID: 4143] 2026-08-25-10:42:34.963.597 Invalid_Argument(EH0012): aclrtAllocatorGetByStream failed. Parameter stream is invalid. Reason: The stream is not registered with any allocator.
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195] TraceBack (most recent call last):
(EngineCore pid=4143) ERROR 08-25 10:44:40 [core.py:1195]         Failed to allocate memory requested by APP module.