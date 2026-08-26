vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 127.0.0.1 --port 8090 --served-model-name Qwen3-5 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 16}}'
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195] EngineCore failed to start.
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     super().__init__(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.model_executor = executor_class(vllm_config)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 109, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self._init_executor()
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 68, in _init_executor
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.driver_worker.load_model()
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/worker.py", line 692, in load_model
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.model_runner.load_model()
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 113, in load_model
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     super().load_model()
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3734, in load_model
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.model: nn.Module = get_model(vllm_config=self.vllm_config)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/model_loader/__init__.py", line 143, in get_model
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     return loader.load_model(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]            ^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     model = initialize_model(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]             ^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/model_loader/utils.py", line 61, in initialize_model
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     model = model_class(vllm_config=vllm_config, prefix=prefix)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 800, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.language_model = Qwen3_5MoeForCausalLM(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 535, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     super().__init__(vllm_config=vllm_config, prefix=prefix)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 469, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.model = Qwen3_5Model(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                  ^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/compilation/decorators.py", line 383, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     old_init(self, *args, **kwargs)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 236, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.start_layer, self.end_layer, self.layers = make_layers(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                                                     ^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/utils.py", line 658, in make_layers
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     + get_offloader().wrap_modules(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/offloader/base.py", line 104, in wrap_modules
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     return list(modules_generator)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/utils.py", line 659, in <genexpr>
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     layer_fn(prefix=f"{prefix}.{idx}") for idx in range(start_layer, end_layer)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 230, in get_layer
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     return Qwen3_5DecoderLayer(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 158, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.mlp = Qwen3NextSparseMoeBlock(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                ^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 158, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.experts = FusedMoE(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                    ^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py", line 468, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     super().__init__(*args, **kwargs)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/fused_moe/fused_moe.py", line 192, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     super().__init__(*args, **kwargs)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/layer.py", line 416, in __init__
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     self.quant_method.create_weights(layer=self, **moe_quant_params)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/method_adapters.py", line 225, in create_weights
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     weight_param = self.quant_method.get_weight(
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py", line 98, in get_weight
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     num_slots = self._num_slots(num_experts, intermediate_size_per_partition, hidden_sizes)
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py", line 122, in _num_slots
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195]     raise RuntimeError("HybriMoE: could not determine the number of MoE layers from the model config")
(EngineCore pid=2305) ERROR 08-26 02:04:14 [core.py:1195] RuntimeError: HybriMoE: could not determine the number of MoE layers from the model config