VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=fixed_interval

(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368] EngineCore encountered a fatal error.
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368] Traceback (most recent call last):
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1352, in run_engine_core
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     engine_core.run_busy_loop()
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm/vllm/v1/fault_tolerance/engine_core_sentinel.py", line 179, in run_with_fault_tolerance
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     busy_loop_func(self)
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1411, in run_busy_loop
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     self._process_engine_step()
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1464, in _process_engine_step
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     outputs, model_executed = self.step_fn()
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]                               ^^^^^^^^^^^^^^
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 658, in step_with_batch_queue
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     scheduler_output = self.scheduler.schedule(self._should_throttle_prefills())
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm-ascend/vllm_ascend/patch/platform/patch_balance_schedule.py", line 165, in schedule
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     return super().schedule(throttle_prefills)
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm/vllm/v1/core/sched/scheduler.py", line 925, in schedule
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     ) = self._get_local_prefix_cache_hit(request)
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm/vllm/v1/core/sched/scheduler.py", line 536, in _get_local_prefix_cache_hit
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     self.kv_cache_manager.get_computed_blocks(request)
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/vllm-workspace/vllm/vllm/v1/core/kv_cache_manager.py", line 297, in get_computed_blocks
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     self.coordinator.find_longest_cache_hit(
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]   File "/workspace/vllm-ascend-sparsepc-plugin-main/src/vllm_ascend_sparse_pc/patch.py", line 244, in find_longest_cache_hit
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]     for idx, (spec, group_ids, manager_cls) in enumerate(
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=10312) ERROR 11-13 01:47:47 [core.py:1368] ValueError: too many values to unpack (expected 3)