vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 192, "enable_cpu_experts": false, "prefetch_interval": 1, "prefetch_size": 4, "profile_phases": true}}'

(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195] EngineCore failed to start.
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     super().__init__(
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     self.model_executor = executor_class(vllm_config)
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 109, in __init__
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     self._init_executor()
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 63, in _init_executor
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     self.driver_worker.init_device()
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/worker/worker_base.py", line 325, in init_device
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     self.worker.init_device()  # type: ignore
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 34, in init_device
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     self.device = self._init_device()
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 151, in _init_device
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195]     raise ValueError(
(EngineCore pid=21300) ERROR 08-26 19:53:50 [core.py:1195] ValueError: Free memory on device (41.38/43.18 GiB) on startup is less than desired GPU memory utilization (0.96, 41.45 GiB). Decrease GPU memory utilization or reduce GPU memory used by other processes.