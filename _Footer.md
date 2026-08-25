(EngineCore pid=3198) INFO 08-25 09:53:57 [model_runner_v1.py:3821] Model runner load_model total time: 190.98 seconds
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195] EngineCore failed to start.
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     super().__init__(
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     self.model_executor = executor_class(vllm_config)
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 109, in __init__
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     self._init_executor()
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 68, in _init_executor
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     self.driver_worker.load_model()
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/worker.py", line 692, in load_model
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     self.model_runner.load_model()
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 117, in load_model
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     HybriMoERuntime.get().initialize_post_load(self.model)
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/runtime.py", line 94, in initialize_post_load
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     self.cost_model = self._calibrate(hidden_size, intermediate_size)
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/runtime.py", line 171, in _calibrate
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     return calibrate_cost_model(
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/scheduler.py", line 286, in calibrate_cost_model
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     npu_mlp_fn(n)
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/runtime.py", line 135, in npu_mlp_fn
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]     x = torch.randn(token_num, hidden_size, dtype=torch.bfloat16, device="npu")
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195]         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195] RuntimeError: normal_:../third_party/op-plugin/op_plugin/ops/opapi/NormalKernelNpuOpApi.cpp:55 NPU function error: call aclnnInplaceNormal failed, error code is 161002
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195] [ERROR] 2026-08-25-09:54:02 (PID:3198, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195] [PID: 3198] 2026-08-25-09:54:02.316.617 AclNN_Parameter_Error(EZ1001): Self dtype DT_BF16 not support in current soc version.
(EngineCore pid=3198) ERROR 08-25 09:54:02 [core.py:1195] 