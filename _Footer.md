hybriMoE+MTP执行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20  --max-model-len 3096 \
--speculative-config '{"method": "qwen3_5_mtp", "num_speculative_tokens": 1, "enforce_eager": true, "disable_padded_drafter_batch": false}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 240, "enable_cpu_experts": false, "prefetch_size": 0, "profile_phases": true}}'

基线eager模式命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20 --max-model-len 3096 --trust-remote-code \
--enforce-eager
实际系统并发数	TTFT	TPOT(ms)	OTT	 总时间Duration字段（ms）
19.32	235306	1263.7	10.5	2296902.8
18.3	526359	1757.6	5.9	    4025811.5

ais_bench --mode perf --models vllm_api_stream_chat --custom-dataset-data-type qa --custom-dataset-path /home-host/z00925877/nvc-26B-dataset/en_2k.jsonl --num-prompt 60 --debug

(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195] EngineCore failed to start.
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     super().__init__(
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     self.model_executor = executor_class(vllm_config)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 109, in __init__
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     self._init_executor()
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 62, in _init_executor
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     self.driver_worker.init_worker(all_kwargs=[kwargs])
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/worker/worker_base.py", line 313, in init_worker
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     self.worker = worker_class(**kwargs)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/worker.py", line 118, in __init__
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     register_ascend_customop(vllm_config)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/utils.py", line 817, in register_ascend_customop
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     from vllm_ascend._310p.hybrimoe.fused_moe import AscendHybriMoEFusedMoE310
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/patch/worker/patch_weight_utils.py", line 80, in patched_import
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     module = original_import(name, globals, locals, fromlist, level)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py", line 35, in <module>
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     from .experts_selector import select_experts
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/patch/worker/patch_weight_utils.py", line 80, in patched_import
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]     module = original_import(name, globals, locals, fromlist, level)
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=48610) ERROR 09-02 13:42:49 [core.py:1195] ModuleNotFoundError: No module named 'vllm_ascend._310p.hybrimoe.experts_selector'




