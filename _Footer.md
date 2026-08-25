(EngineCore pid=2730) INFO 08-25 09:44:25 [model_runner_v1.py:3821] Model runner load_model total time: 187.80 seconds
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195] EngineCore failed to start.
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     super().__init__(
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     self.model_executor = executor_class(vllm_config)
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 109, in __init__
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     self._init_executor()
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 68, in _init_executor
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     self.driver_worker.load_model()
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/worker.py", line 692, in load_model
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     self.model_runner.load_model()
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 117, in load_model
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     HybriMoERuntime.get().initialize_post_load(self.model)
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/runtime.py", line 94, in initialize_post_load
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     self.cost_model = self._calibrate(hidden_size, intermediate_size)
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/runtime.py", line 117, in _calibrate
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195]     from vllm_ascend._310p.hybrimoe.scheduler import _CALIBRATION_TOKEN_POINTS
(EngineCore pid=2730) ERROR 08-25 09:44:25 [core.py:1195] ImportError: cannot import name '_CALIBRATION_TOKEN_POINTS' from 'vllm_ascend._310p.hybrimoe.scheduler' (/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/scheduler.py)