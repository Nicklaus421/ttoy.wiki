(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195] EngineCore failed to start.
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     super().__init__(
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     self.model_executor = executor_class(vllm_config)
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 109, in __init__
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     self._init_executor()
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 63, in _init_executor
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     self.driver_worker.init_device()
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/worker/worker_base.py", line 325, in init_device
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     self.worker.init_device()  # type: ignore
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 34, in init_device
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     self.device = self._init_device()
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 151, in _init_device
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195]     raise ValueError(
(EngineCore pid=2596) ERROR 08-25 09:05:18 [core.py:1195] ValueError: Free memory on device (1.48/43.18 GiB) on startup is less than desired GPU memory utilization (0.92, 39.72 GiB). Decrease GPU memory utilization or reduce GPU memory used by other processes.