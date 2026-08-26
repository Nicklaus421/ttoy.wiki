vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 127.0.0.1 --port 8090 --served-model-name Qwen3-5 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 16, "npu_cache_slots_per_layer": 64}}'

(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195] EngineCore failed to start.
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     super().__init__(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 132, in __init__
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     kv_cache_config = self._initialize_kv_caches(vllm_config)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 257, in _initialize_kv_caches
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 147, in determine_available_memory
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self.collective_rpc("determine_available_memory")
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 92, in collective_rpc
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/serial_utils.py", line 510, in run_method
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 79, in determine_available_memory
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     self.model_runner.profile_run()
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3694, in profile_run
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     super().profile_run()
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/worker/gpu_model_runner.py", line 6228, in profile_run
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                                         ^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 639, in _dummy_run
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return super()._dummy_run(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3632, in _dummy_run
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     outputs = self._model_forward(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]               ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 701, in _model_forward
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     hidden_states = run_model()
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                     ^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 661, in forward
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     hidden_states = self.language_model.model(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/compilation/decorators.py", line 507, in __call__
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self.forward(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 528, in forward
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     hidden_states, residual = layer(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                               ^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 444, in forward
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     hidden_states = self.mlp(hidden_states)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                     ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 194, in forward
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     final_hidden_states = self.experts(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                           ^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/layer.py", line 1324, in forward
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self.runner.forward(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/runner/moe_runner.py", line 637, in forward
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     result = self._forward_entry(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/_ops.py", line 1209, in __call__
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self._op(*args, **kwargs)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/runner/moe_runner.py", line 134, in _moe_forward_shared
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return layer.runner._forward_impl(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe_0_23_0.py", line 134, in _forward_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     return self.forward_impl(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]            ^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe_0_23_0.py", line 122, in forward_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     result = layer.shared_forward_impl(hidden_states, router_logits)
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/fused_moe/fused_moe.py", line 359, in shared_forward_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     routed_out = AscendFusedMoE310.forward_impl(
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/fused_moe/fused_moe.py", line 344, in forward_impl
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]     hidden_states=fused_experts_results.routed_out,
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3392) ERROR 08-26 03:24:46 [core.py:1195] AttributeError: 'Tensor' object has no attribute 'routed_out'

