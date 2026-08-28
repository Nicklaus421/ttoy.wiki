vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 192, "enable_cpu_experts": false, "prefetch_interval": 1, "prefetch_size": 4, "profile_phases": true}}'

(APIServer pid=27583) Traceback (most recent call last):
(APIServer pid=27583)   File "/usr/local/python3.12.13/bin/vllm", line 6, in <module>
(APIServer pid=27583)     sys.exit(main())
(APIServer pid=27583)              ^^^^^^
(APIServer pid=27583)   File "/vllm-workspace/vllm/vllm/entrypoints/cli/main.py", line 95, in main
(APIServer pid=27583)     args.dispatch_function(args)
(APIServer pid=27583)   File "/vllm-workspace/vllm/vllm/entrypoints/cli/serve.py", line 148, in cmd
(APIServer pid=27583)     uvloop.run(run_server(args))
(APIServer pid=27583)   File "/usr/local/python3.12.13/lib/python3.12/site-packages/uvloop/__init__.py", line 96, in run
(APIServer pid=27583)     return __asyncio.run(
(APIServer pid=27583)            ^^^^^^^^^^^^^^
(APIServer pid=27583)   File "/usr/local/python3.12.13/lib/python3.12/asyncio/runners.py", line 195, in run
(APIServer pid=27583)     return runner.run(main)
(APIServer pid=27583)            ^^^^^^^^^^^^^^^^
(APIServer pid=27583)   File "/usr/local/python3.12.13/lib/python3.12/asyncio/runners.py", line 118, in run
(APIServer pid=27583)     return self._loop.run_until_complete(task)
(APIServer pid=27583)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=27583)   File "uvloop/loop.pyx", line 1518, in uvloop.loop.Loop.run_until_complete
(APIServer pid=27583)   File "/usr/local/python3.12.13/lib/python3.12/site-packages/uvloop/__init__.py", line 48, in wrapper
(APIServer pid=27583)     return await main
(APIServer pid=27583)            ^^^^^^^^^^
(APIServer pid=27583)   File "/vllm-workspace/vllm/vllm/entrypoints/openai/api_server.py", line 665, in run_server
(APIServer pid=27583)     await run_server_worker(listen_address, sock, args, **uvicorn_kwargs)
(APIServer pid=27583)   File "/vllm-workspace/vllm/vllm/entrypoints/openai/api_server.py", line 679, in run_server_worker
(APIServer pid=27583)     async with build_async_engine_client(
(APIServer pid=27583)                ^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=27583)   File "/usr/local/python3.12.13/lib/python3.12/contextlib.py", line 210, in __aenter__
(APIServer pid=27583)     return await anext(self.gen)
(APIServer pid=27583)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=27583)   File "/vllm-workspace/vllm/vllm/entrypoints/openai/api_server.py", line 99, in build_async_engine_client
(APIServer pid=27583)     async with build_async_engine_client_from_engine_args(
(APIServer pid=27583)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=27583)   File "/usr/local/python3.12.13/lib/python3.12/contextlib.py", line 210, in __aenter__
(APIServer pid=27583)     return await anext(self.gen)
(APIServer pid=27583)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=27583)   File "/vllm-workspace/vllm/vllm/entrypoints/openai/api_server.py", line 123, in build_async_engine_client_from_engine_args
(APIServer pid=27583)     vllm_config = engine_args.create_engine_config(usage_context=usage_context)
(APIServer pid=27583)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=27583)   File "/vllm-workspace/vllm/vllm/engine/arg_utils.py", line 2229, in create_engine_config
(APIServer pid=27583)     config = VllmConfig(
(APIServer pid=27583)              ^^^^^^^^^^^
(APIServer pid=27583)   File "/usr/local/python3.12.13/lib/python3.12/site-packages/pydantic/_internal/_dataclasses.py", line 121, in __init__
(APIServer pid=27583)     s.__pydantic_validator__.validate_python(ArgsKwargs(args, kwargs), self_instance=s)
(APIServer pid=27583)   File "/vllm-workspace/vllm/vllm/config/vllm.py", line 1335, in __post_init__
(APIServer pid=27583)     current_platform.check_and_update_config(self)
(APIServer pid=27583)   File "/vllm-workspace/vllm-ascend/vllm_ascend/platform.py", line 528, in check_and_update_config
(APIServer pid=27583)     if ascend_config.hybrimoe_config.graph_mode == "piecewise":
(APIServer pid=27583)        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=27583) AttributeError: 'HybriMoEConfig' object has no attribute 'graph_mode'
(APIServer pid=27583) [ERROR] 2026-08-27-13:58:36 (PID:27583, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception