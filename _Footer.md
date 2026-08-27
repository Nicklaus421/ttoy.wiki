vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 192, "enable_cpu_experts": false, "prefetch_interval": 1, "prefetch_size": 4, "profile_phases": true}}'

(APIServer pid=22368) INFO 08-26 20:31:59 [api_utils.py:273] non-default args: {'model_tag': '/home-host/models/Qwen3.6-35B-A3B-w8a8/', 'host': '0.0.0.0', 'port': 8090, 'model': '/home-host/models/Qwen3.6-35B-A3B-w8a8/', 'dtype': 'float16', 'max_model_len': 3096, 'quantization': 'ascend', 'enforce_eager': True, 'served_model_name': ['Qwen3-5'], 'gpu_memory_utilization': 0.96, 'language_model_only': True, 'max_num_seqs': 18, 'speculative_config': {'method': 'qwen3_5_mtp', 'num_speculative_tokens': 1, 'enforce_eager': True, 'disable_padded_drafter_batch': False}, 'additional_config': {'hybrimoe_config': {'enabled': True, 'npu_cache_slots_per_layer': 192, 'enable_cpu_experts': False, 'prefetch_interval': 1, 'prefetch_size': 4, 'profile_phases': True}}}
(APIServer pid=22368) INFO 08-26 20:31:59 [model.py:611] Resolved architecture: Qwen3_5MoeForConditionalGeneration
(APIServer pid=22368) WARNING 08-26 20:31:59 [model.py:2083] Casting torch.bfloat16 to torch.float16.
(APIServer pid=22368) INFO 08-26 20:31:59 [model.py:1745] Using max model len 3096
(APIServer pid=22368) WARNING 08-26 20:31:59 [speculative.py:551] method `qwen3_5_mtp` is deprecated and replaced with mtp.
(APIServer pid=22368) INFO 08-26 20:32:19 [model.py:611] Resolved architecture: Qwen3_5MoeMTP
(APIServer pid=22368) WARNING 08-26 20:32:19 [model.py:2083] Casting torch.bfloat16 to torch.float16.
(APIServer pid=22368) INFO 08-26 20:32:19 [model.py:1745] Using max model len 262144
(APIServer pid=22368) INFO 08-26 20:32:19 [speculative.py:885] Overriding draft model max model len from 262144 to 3096
(APIServer pid=22368) `Qwen2VLImageProcessorFast` is deprecated. The `Fast` suffix for image processors has been removed; use `Qwen2VLImageProcessor` instead.
(APIServer pid=22368) INFO 08-26 20:32:19 [patch_mamba_config_310.py:80] Setting attention block size to 1152 tokens to ensure that attention page size is >= mamba page size.
(APIServer pid=22368) INFO 08-26 20:32:19 [patch_mamba_config_310.py:95] Padding mamba page size by 9.09% to ensure that mamba page size and attention page size are exactly equal.
(APIServer pid=22368) INFO 08-26 20:32:20 [vllm.py:999] Asynchronous scheduling is enabled.
(APIServer pid=22368) WARNING 08-26 20:32:20 [vllm.py:1055] Enforce eager set, disabling torch.compile and CUDAGraphs. This is equivalent to setting -cc.mode=none -cc.cudagraph_mode=none
(APIServer pid=22368) WARNING 08-26 20:32:20 [vllm.py:1097] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(APIServer pid=22368) INFO 08-26 20:32:20 [kernel.py:270] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'])
(APIServer pid=22368) WARNING 08-26 20:32:20 [vllm.py:1597] max_num_scheduled_tokens is set to 2048 based on the speculative decoding settings. This may lead to suboptimal performance. Consider increasing max_num_batched_tokens to accommodate the additional draft token slots, or decrease num_speculative_tokens or max_num_seqs.
(APIServer pid=22368) INFO 08-26 20:32:20 [vllm.py:1273] Cudagraph is disabled under eager mode
(APIServer pid=22368) WARNING 08-26 20:32:20 [platform.py:1076] GPU-specific parameter is not supported on Ascend. parameter=disable_cascade_attn, value=True, action: resetting to False.
(APIServer pid=22368) WARNING 08-26 20:32:20 [platform.py:1134] Speculative quantization is set but Ascend automatically uses the main model's quantization method. parameter=quantization, action: resetting to None. 
(APIServer pid=22368) INFO 08-26 20:32:20 [platform.py:1286] The timeout interval of the HCCL operator is 1836s. Timeout in seconds for execute_model RPC calls in multiprocessing must be greater than 1836s, Set VLLM_EXECUTE_MODEL_TIMEOUT_SECONDS=3000
(APIServer pid=22368) WARNING 08-26 20:32:20 [ascend_config.py:654] npugraph_ex is not supported on Ascend 310P. Disabling it.
(APIServer pid=22368) INFO 08-26 20:32:20 [ascend_config.py:903] Dynamic EPLB is False
(APIServer pid=22368) INFO 08-26 20:32:20 [ascend_config.py:904] The number of redundant experts is 0
(APIServer pid=22368) Traceback (most recent call last):
(APIServer pid=22368)   File "/usr/local/python3.12.13/bin/vllm", line 6, in <module>
(APIServer pid=22368)     sys.exit(main())
(APIServer pid=22368)              ^^^^^^
(APIServer pid=22368)   File "/vllm-workspace/vllm/vllm/entrypoints/cli/main.py", line 95, in main
(APIServer pid=22368)     args.dispatch_function(args)
(APIServer pid=22368)   File "/vllm-workspace/vllm/vllm/entrypoints/cli/serve.py", line 148, in cmd
(APIServer pid=22368)     uvloop.run(run_server(args))
(APIServer pid=22368)   File "/usr/local/python3.12.13/lib/python3.12/site-packages/uvloop/__init__.py", line 96, in run
(APIServer pid=22368)     return __asyncio.run(
(APIServer pid=22368)            ^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/usr/local/python3.12.13/lib/python3.12/asyncio/runners.py", line 195, in run
(APIServer pid=22368)     return runner.run(main)
(APIServer pid=22368)            ^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/usr/local/python3.12.13/lib/python3.12/asyncio/runners.py", line 118, in run
(APIServer pid=22368)     return self._loop.run_until_complete(task)
(APIServer pid=22368)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "uvloop/loop.pyx", line 1518, in uvloop.loop.Loop.run_until_complete
(APIServer pid=22368)   File "/usr/local/python3.12.13/lib/python3.12/site-packages/uvloop/__init__.py", line 48, in wrapper
(APIServer pid=22368)     return await main
(APIServer pid=22368)            ^^^^^^^^^^
(APIServer pid=22368)   File "/vllm-workspace/vllm/vllm/entrypoints/openai/api_server.py", line 665, in run_server
(APIServer pid=22368)     await run_server_worker(listen_address, sock, args, **uvicorn_kwargs)
(APIServer pid=22368)   File "/vllm-workspace/vllm/vllm/entrypoints/openai/api_server.py", line 679, in run_server_worker
(APIServer pid=22368)     async with build_async_engine_client(
(APIServer pid=22368)                ^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/usr/local/python3.12.13/lib/python3.12/contextlib.py", line 210, in __aenter__
(APIServer pid=22368)     return await anext(self.gen)
(APIServer pid=22368)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/vllm-workspace/vllm/vllm/entrypoints/openai/api_server.py", line 99, in build_async_engine_client
(APIServer pid=22368)     async with build_async_engine_client_from_engine_args(
(APIServer pid=22368)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/usr/local/python3.12.13/lib/python3.12/contextlib.py", line 210, in __aenter__
(APIServer pid=22368)     return await anext(self.gen)
(APIServer pid=22368)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/vllm-workspace/vllm/vllm/entrypoints/openai/api_server.py", line 123, in build_async_engine_client_from_engine_args
(APIServer pid=22368)     vllm_config = engine_args.create_engine_config(usage_context=usage_context)
(APIServer pid=22368)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/vllm-workspace/vllm/vllm/engine/arg_utils.py", line 2229, in create_engine_config
(APIServer pid=22368)     config = VllmConfig(
(APIServer pid=22368)              ^^^^^^^^^^^
(APIServer pid=22368)   File "/usr/local/python3.12.13/lib/python3.12/site-packages/pydantic/_internal/_dataclasses.py", line 121, in __init__
(APIServer pid=22368)     s.__pydantic_validator__.validate_python(ArgsKwargs(args, kwargs), self_instance=s)
(APIServer pid=22368)   File "/vllm-workspace/vllm/vllm/config/vllm.py", line 1335, in __post_init__
(APIServer pid=22368)     current_platform.check_and_update_config(self)
(APIServer pid=22368)   File "/vllm-workspace/vllm-ascend/vllm_ascend/platform.py", line 475, in check_and_update_config
(APIServer pid=22368)     ascend_config = init_ascend_config(vllm_config)
(APIServer pid=22368)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/vllm-workspace/vllm-ascend/vllm_ascend/ascend_config.py", line 934, in init_ascend_config
(APIServer pid=22368)     new_config = AscendConfig(vllm_config)
(APIServer pid=22368)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=22368)   File "/vllm-workspace/vllm-ascend/vllm_ascend/ascend_config.py", line 63, in __init__
(APIServer pid=22368)     self.hybrimoe_config.validate_against_vllm_config(vllm_config)
(APIServer pid=22368)   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/config.py", line 132, in validate_against_vllm_config
(APIServer pid=22368)     raise RuntimeError("HybriMoE is not compatible with speculative decoding yet.")
(APIServer pid=22368) RuntimeError: HybriMoE is not compatible with speculative decoding yet.
(APIServer pid=22368) [ERROR] 2026-08-26-20:32:20 (PID:22368, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
