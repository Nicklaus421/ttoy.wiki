Traceback (most recent call last):
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/tasks/openicl_eval.py", line 521, in <module>
    raise e
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/tasks/openicl_eval.py", line 518, in <module>
    evaluator.run()
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/tasks/openicl_eval.py", line 98, in run
    self._score()
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/tasks/openicl_eval.py", line 115, in _score
    test_set = build_dataset_from_cfg(self.dataset_cfg).test
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/utils/config/build.py", line 120, in build_dataset_from_cfg
    return LOAD_DATASET.build(dataset_cfg)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.12.13/lib/python3.12/site-packages/mmengine/registry/registry.py", line 570, in build
    return self.build_func(cfg, *args, **kwargs, registry=self)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.12.13/lib/python3.12/site-packages/mmengine/registry/build_functions.py", line 121, in build_from_cfg
    obj = obj_cls(**args)  # type: ignore
          ^^^^^^^^^^^^^^^
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/datasets/base.py", line 35, in __init__
    self.dataset = self.load(**kwargs)
                   ^^^^^^^^^^^^^^^^^^^
TypeError: LongBenchhotpotqaDataset.load() missing 1 required positional argument: 'name'
[ERROR] 2026-09-11-08:36:22 (PID:16475, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception