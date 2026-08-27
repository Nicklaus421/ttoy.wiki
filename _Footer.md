(EngineCore pid=18362) WARNING 08-26 15:34:38 [cache.py:220] HybriMoE: batched DMA (swap_blocks_batch) unavailable; falling back to per-tensor copies.
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195] EngineCore failed to start.
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     super().__init__(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 132, in __init__
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     kv_cache_config = self._initialize_kv_caches(vllm_config)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 257, in _initialize_kv_caches
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 147, in determine_available_memory
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self.collective_rpc("determine_available_memory")
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 92, in collective_rpc
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/serial_utils.py", line 510, in run_method
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 79, in determine_available_memory
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     self.model_runner.profile_run()
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3694, in profile_run
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     super().profile_run()
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/worker/gpu_model_runner.py", line 6228, in profile_run
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                                         ^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 639, in _dummy_run
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return super()._dummy_run(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3632, in _dummy_run
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     outputs = self._model_forward(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]               ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 701, in _model_forward
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     hidden_states = run_model()
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                     ^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 661, in forward
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     hidden_states = self.language_model.model(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/compilation/decorators.py", line 507, in __call__
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self.forward(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 528, in forward
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     hidden_states, residual = layer(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                               ^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 444, in forward
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     hidden_states = self.mlp(hidden_states)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                     ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 194, in forward
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     final_hidden_states = self.experts(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                           ^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self._call_impl(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return forward_call(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/layer.py", line 1324, in forward
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self.runner.forward(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/runner/moe_runner.py", line 637, in forward
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     result = self._forward_entry(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/_ops.py", line 1209, in __call__
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self._op(*args, **kwargs)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/runner/moe_runner.py", line 134, in _moe_forward_shared
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return layer.runner._forward_impl(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe_0_23_0.py", line 134, in _forward_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self.forward_impl(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe_0_23_0.py", line 122, in forward_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     result = layer.shared_forward_impl(hidden_states, router_logits)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/fused_moe/fused_moe.py", line 359, in shared_forward_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     routed_out = AscendFusedMoE310.forward_impl(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/fused_moe/fused_moe.py", line 325, in forward_impl
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     fused_experts_results: FusedExpertsResult = self.quant_method.apply(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]                                                 ^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/method_adapters.py", line 274, in apply
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     return self.quant_method.apply(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py", line 260, in apply
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     out = self._streaming_forward(runtime, state, layer, x, topk_ids, topk_weights, router_logits, scoring_func)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py", line 346, in _streaming_forward
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     cache.enqueue_transfers(state, to_load, protected, cache.copy_stream)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/cache.py", line 339, in enqueue_transfers
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     self._copy_experts_to_slots(state, assignments, stream, prefetch=False)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/cache.py", line 387, in _copy_experts_to_slots
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     self._foreach_copy(
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/cache.py", line 426, in _foreach_copy
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195]     torch._foreach_copy_(dsts, srcs, non_blocking=True)
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195] RuntimeError: Current operator _foreach_copy_ do not support internal format. 
(EngineCore pid=18362) ERROR 08-26 15:34:38 [core.py:1195] [ERROR] 2026-08-26-15:34:38 (PID:18362, Device:0, RankID:-1) ERR00007 PTA feature not supported
