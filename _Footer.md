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
  File "/vllm-workspace/vllm-ascend/vllm_ascend/platform.py", line 200, in pre_register_and_update
    from vllm_ascend.quantization import AscendCompressedTensorsConfig, AscendFp8Config, AscendModelSlimConfig  # noqa: F401
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/__init__.py", line 40, in __getattr__
    from .compressed_tensors_config import AscendCompressedTensorsConfig
  File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/compressed_tensors_config.py", line 37, in <module>
    from .methods import AscendLinearScheme, AscendMoEScheme
  File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/methods/__init__.py", line 36, in <module>
    from .fp8 import AscendW4A8MXFPDSDynamicFusedMoEMethod, AscendW8A8MXFP8DSDynamicLinearMethod
  File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/methods/fp8.py", line 26, in <module>
    from .w4a8_mxfp4 import AscendW4A8MXFPDynamicFusedMoEMethod
  File "/vllm-workspace/vllm-ascend/vllm_ascend/quantization/methods/w4a8_mxfp4.py", line 33, in <module>
    from vllm_ascend.ops.fused_moe.experts_selector import select_experts
  File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 25, in <module>
    from vllm_ascend.device.device_op import DeviceOperator
  File "/vllm-workspace/vllm-ascend/vllm_ascend/device/device_op.py", line 32, in <module>
    from vllm_ascend.ops.triton.fla.chunk_scaled_dot_kkt import chunk_scaled_dot_kkt_fwd_kernel
  File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/__init__.py", line 21, in <module>
    import vllm_ascend.ops.fused_moe.fused_moe  # noqa
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 41, in <module>
    from vllm_ascend.ops.fused_moe.experts_selector import select_experts, zero_experts_compute
ImportError: cannot import name 'select_experts' from partially initialized module 'vllm_ascend.ops.fused_moe.experts_selector' (most likely due to a circular import) (/vllm-workspace/vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py)
[ERROR] 2026-11-06-09:06:26 (PID:14810, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
