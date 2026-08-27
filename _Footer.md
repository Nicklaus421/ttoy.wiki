(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197] EngineCore encountered a fatal error.
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197] Traceback (most recent call last):
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1188, in run_engine_core
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     engine_core.run_busy_loop()
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1229, in run_busy_loop
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     self._process_engine_step()
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1268, in _process_engine_step
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     outputs, model_executed = self.step_fn()
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                               ^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 514, in step_with_batch_queue
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     exec_future = self.model_executor.execute_model(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 118, in execute_model
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     output.result()
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/concurrent/futures/_base.py", line 449, in result
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self.__get_result()
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     raise self._exception
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 96, in collective_rpc
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/v1/serial_utils.py", line 510, in run_method
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return func(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/v1/worker/worker_base.py", line 345, in execute_model
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self.worker.execute_model(scheduler_output)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/worker.py", line 647, in execute_model
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     output = self.model_runner.execute_model(scheduler_output, intermediate_tensors)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return func(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2320, in execute_model
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     hidden_states = self._model_forward(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                     ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 701, in _model_forward
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     hidden_states = run_model()
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                     ^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self._call_impl(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return forward_call(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_5.py", line 661, in forward
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     hidden_states = self.language_model.model(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/compilation/decorators.py", line 507, in __call__
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self.forward(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 528, in forward
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     hidden_states, residual = layer(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                               ^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self._call_impl(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return forward_call(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 444, in forward
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     hidden_states = self.mlp(hidden_states)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                     ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self._call_impl(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return forward_call(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 194, in forward
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     final_hidden_states = self.experts(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                           ^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self._call_impl(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return forward_call(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/layer.py", line 1324, in forward
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self.runner.forward(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/runner/moe_runner.py", line 637, in forward
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     result = self._forward_entry(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]              ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/torch/_ops.py", line 1209, in __call__
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self._op(*args, **kwargs)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm/vllm/model_executor/layers/fused_moe/runner/moe_runner.py", line 134, in _moe_forward_shared
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return layer.runner._forward_impl(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe_0_23_0.py", line 134, in _forward_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self.forward_impl(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe_0_23_0.py", line 122, in forward_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     result = layer.shared_forward_impl(hidden_states, router_logits)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/fused_moe/fused_moe.py", line 359, in shared_forward_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     routed_out = AscendFusedMoE310.forward_impl(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/fused_moe/fused_moe.py", line 325, in forward_impl
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     fused_experts_results: FusedExpertsResult = self.quant_method.apply(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]                                                 ^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/method_adapters.py", line 274, in apply
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     return self.quant_method.apply(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]            ^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py", line 247, in apply
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     out = self._decode_forward(
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]           ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py", line 479, in _decode_forward
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     cache.enqueue_transfer(state, to_move, protected, cache.copy_stream)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/cache.py", line 175, in enqueue_transfer
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]     pending = state.in_flight.get(expert)
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10955) ERROR 08-26 11:04:47 [core.py:1197] TypeError: unhashable type: 'list'
(APIServer pid=10938) ERROR 08-26 11:04:47 [async_llm.py:704] AsyncLLM output_handler failed.
(APIServer pid=10938) ERROR 08-26 11:04:47 [async_llm.py:704] Traceback (most recent call last):
(APIServer pid=10938) ERROR 08-26 11:04:47 [async_llm.py:704]   File "/vllm-workspace/vllm/vllm/v1/engine/async_llm.py", line 660, in output_handler
(APIServer pid=10938) ERROR 08-26 11:04:47 [async_llm.py:704]     outputs = await engine_core.get_output_async()
(APIServer pid=10938) ERROR 08-26 11:04:47 [async_llm.py:704]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=10938) ERROR 08-26 11:04:47 [async_llm.py:704]   File "/vllm-workspace/vllm/vllm/v1/engine/core_client.py", line 1046, in get_output_async
(APIServer pid=10938) ERROR 08-26 11:04:47 [async_llm.py:704]     raise self._format_exception(outputs) from None
(APIServer pid=10938) ERROR 08-26 11:04:47 [async_llm.py:704] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.




我采用如下指令拉起hybirdMoE:
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 8}}'
然后采用如下指令拉起基线：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 127.0.0.1 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096
发现2者性能差异如下：
基线： 单卡310p 显存 41441MB，吞吐 5 tokens/s，prompt测试50 token输出时延为2490 ms。
hybirdMoE: 单卡310p显存40998，吞吐 1 token/s，prompt测试50 token输出时延为24237 ms.
目前发现：hybirdMoE显存可以降低443MB,  但是推理性能与基线相差近10倍。这不是一个量级，请你彻底分析推理瓶颈和并全面代码，使得推理性能获得加速，改进推理性能。
