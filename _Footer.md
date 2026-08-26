vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 127.0.0.1 --port 8090 --served-model-name Qwen3-5 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 16}}'

free -g
               total        used        free      shared  buff/cache   available
Mem:            1005         102         154           2         756         902
Swap:              7           4           3

(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195] EngineCore failed to start.
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     super().__init__(
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 132, in __init__
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     kv_cache_config = self._initialize_kv_caches(vllm_config)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 257, in _initialize_kv_caches
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 147, in determine_available_memory
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return self.collective_rpc("determine_available_memory")
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 92, in collective_rpc
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/serial_utils.py", line 510, in run_method
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 79, in determine_available_memory
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     self.model_runner.profile_run()
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3694, in profile_run
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     super().profile_run()
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/worker/gpu_model_runner.py", line 6216, in profile_run
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     dummy_encoder_outputs = self.model.embed_multimodal(
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_vl.py", line 2690, in embed_multimodal
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     image_embeddings = self._process_image_input(multimodal_input)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_vl.py", line 2107, in _process_image_input
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     image_embeds = self.visual(pixel_values, grid_thw=grid_thw)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_vl.py", line 816, in forward
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     hidden_states = blk(
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]                     ^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_vl.py", line 455, in forward
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     x = x + self.attn(
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]             ^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen2_5_vl.py", line 444, in forward
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     context_layer = self.attn(
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]                     ^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/custom_op.py", line 136, in forward
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return self._forward_method(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/ops/mm_encoder_attention.py", line 131, in forward_oot
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     torch_npu._npu_flash_attention_unpad_v2(
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/_ops.py", line 1209, in __call__
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]     return self._op(*args, **kwargs)
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195] torch.OutOfMemoryError: NPU out of memory. NPUWorkspaceAllocator tried to allocate 1024.00 MiB(NPU 0; 43.18 GiB total capacity; 1.38 GiB free). If you want to reduce memory usage, take a try to set the environment variable TASK_QUEUE_ENABLE=1.
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195] 
(EngineCore pid=1736) ERROR 08-26 01:49:41 [core.py:1195] [ERROR] 2026-08-26-01:49:41 (PID:1736, Device:0, RankID:-1) ERR00006 PTA memory error