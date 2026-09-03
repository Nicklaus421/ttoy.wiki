hybriMoE+MTP执行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20  --max-model-len 3096 \
--speculative-config '{"method": "qwen3_5_mtp", "num_speculative_tokens": 1, "enforce_eager": true, "disable_padded_drafter_batch": false}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 240, "enable_cpu_experts": false,"decode_token_threshold": 64,  "prefetch_size": 0, "profile_phases": true}}'

vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8099 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20  --max-model-len 3096 --trust-remote-code \
--speculative-config '{"method": "qwen3_5_mtp", "num_speculative_tokens": 1, "enforce_eager": true, "disable_padded_drafter_batch": false}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 224, "enable_cpu_experts": false, "decode_token_threshold": 64, "prefetch_size": 0, "profile_phases": true}}' \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'


基线eager模式命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20 --max-model-len 3096 --trust-remote-code \
--enforce-eager


ais_bench --mode perf --models vllm_api_stream_chat --custom-dataset-data-type qa --custom-dataset-path /home-host/z00925877/nvc-26B-dataset/en_2k.jsonl --num-prompt 60 --debug

Traceback (most recent call last):
  File "/usr/local/python3.12.13/bin/vllm", line 6, in <module>
    sys.exit(main())
             ^^^^^^
  File "/vllm-workspace/vllm/vllm/entrypoints/cli/main.py", line 88, in main
    cmd.subparser_init(subparsers).set_defaults(dispatch_function=cmd.cmd)
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/entrypoints/cli/serve.py", line 164, in subparser_init
    serve_parser = make_arg_parser(serve_parser)
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/entrypoints/openai/cli_args.py", line 382, in make_arg_parser
    parser = AsyncEngineArgs.add_cli_args(parser)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/engine/arg_utils.py", line 2597, in add_cli_args
    current_platform.pre_register_and_update(parser)
  File "/vllm-workspace/vllm-ascend/vllm_ascend/platform.py", line 202, in pre_register_and_update
    from vllm_ascend._310p.quantization import AscendModelSlimConfig310  # noqa: F401
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/quantization/__init__.py", line 18, in <module>
    from vllm_ascend._310p.quantization.modelslim_config import AscendModelSlimConfig310
  File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/quantization/modelslim_config.py", line 36, in <module>
    from vllm_ascend.quantization.modelslim_config import (
  File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/modelslim_config.py", line 36, in <module>
    from vllm_ascend.quantization.modelslim_config import (
ImportError: cannot import name 'AscendModelSlimConfig' from partially initialized module 'vllm_ascend.quantization.modelslim_config' (most likely due to a circular import) (/vllm-workspace/vllm-ascend/vllm_ascend/quantization/modelslim_config.py)
