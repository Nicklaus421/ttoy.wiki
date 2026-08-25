(EngineCore pid=1658) INFO 08-25 08:13:54 [model_runner_v1.py:3821] Model runner load_model total time: 210.42 seconds
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195] EngineCore failed to start.
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     super().__init__(
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     self.model_executor = executor_class(vllm_config)
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 109, in __init__
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     self._init_executor()
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 68, in _init_executor
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     self.driver_worker.load_model()
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/worker.py", line 692, in load_model
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     self.model_runner.load_model()
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 117, in load_model
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     HybriMoERuntime.get().initialize_post_load(self.model)
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/runtime.py", line 94, in initialize_post_load
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     self.cost_model = self._calibrate(hidden_size, intermediate_size)
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/runtime.py", line 162, in _calibrate
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     return calibrate_cost_model(
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/scheduler.py", line 271, in calibrate_cost_model
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]     with _WallClock() as clock:
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195]          ^^^^^^^^^^^^
(EngineCore pid=1658) ERROR 08-25 08:13:54 [core.py:1195] TypeError: '_WallClock' object does not support the context manager protocol (missed __exit__ method)