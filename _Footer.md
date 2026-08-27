INFO 08-26 13:52:32 [__init__.py:44] Available plugins for group vllm.platform_plugins:
INFO 08-26 13:52:32 [__init__.py:46] - ascend -> vllm_ascend:register
INFO 08-26 13:52:32 [__init__.py:49] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 08-26 13:52:33 [__init__.py:238] Platform plugin ascend is activated
INFO 08-26 13:52:33 [platform.py:62] Breakable cudagraph is force disabled on Ascend because DeepSeek V4 PIECEWISE cudagraph is not supported yet.
INFO 08-26 13:52:40 [importing.py:81] Triton not installed or not compatible; certain GPU-related functions will not be available.
2026-08-26 13:52:43,503 - 13811 - ServiceProfiler - INFO - VLLM_USE_V1 not set, auto-detected via vLLM 0.23.0+empty: default 1
INFO 08-26 13:52:44 [__init__.py:115] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
INFO 08-26 13:52:44 [__init__.py:115] Registered model loader `<class 'vllm_ascend.model_loader.rfork.rfork_loader.RForkModelLoader'>` with load format `rfork`
(APIServer pid=13811) INFO 08-26 13:52:44 [api_utils.py:339] 
(APIServer pid=13811) INFO 08-26 13:52:44 [api_utils.py:339]        █     █     █▄   ▄█
(APIServer pid=13811) INFO 08-26 13:52:44 [api_utils.py:339]  ▄▄ ▄█ █     █     █ ▀▄▀ █  version 0.23.0
(APIServer pid=13811) INFO 08-26 13:52:44 [api_utils.py:339]   █▄█▀ █     █     █     █  model   /home-host/models/Qwen3.6-35B-A3B-w8a8/
(APIServer pid=13811) INFO 08-26 13:52:44 [api_utils.py:339]    ▀▀  ▀▀▀▀▀ ▀▀▀▀▀ ▀     ▀
(APIServer pid=13811) INFO 08-26 13:52:44 [api_utils.py:339] 
(APIServer pid=13811) INFO 08-26 13:52:44 [api_utils.py:273] non-default args: {'model_tag': '/home-host/models/Qwen3.6-35B-A3B-w8a8/', 'host': '0.0.0.0', 'port': 8090, 'model': '/home-host/models/Qwen3.6-35B-A3B-w8a8/', 'dtype': 'float16', 'max_model_len': 3096, 'quantization': 'ascend', 'served_model_name': ['Qwen3-5'], 'gpu_memory_utilization': 0.96, 'language_model_only': True, 'max_num_seqs': 18, 'additional_config': {'hybrimoe_config': {'enabled': True, 'npu_cache_slots_per_layer': 128, 'enable_cpu_experts': False, 'prefetch_interval': 2, 'profile_phases': True}}}
(APIServer pid=13811) INFO 08-26 13:52:44 [model.py:611] Resolved architecture: Qwen3_5MoeForConditionalGeneration
(APIServer pid=13811) WARNING 08-26 13:52:44 [model.py:2083] Casting torch.bfloat16 to torch.float16.
(APIServer pid=13811) INFO 08-26 13:52:44 [model.py:1745] Using max model len 3096
(APIServer pid=13811) `Qwen2VLImageProcessorFast` is deprecated. The `Fast` suffix for image processors has been removed; use `Qwen2VLImageProcessor` instead.
(APIServer pid=13811) INFO 08-26 13:52:44 [patch_mamba_config_310.py:80] Setting attention block size to 1152 tokens to ensure that attention page size is >= mamba page size.
(APIServer pid=13811) INFO 08-26 13:52:44 [patch_mamba_config_310.py:95] Padding mamba page size by 9.92% to ensure that mamba page size and attention page size are exactly equal.
(APIServer pid=13811) INFO 08-26 13:52:44 [vllm.py:999] Asynchronous scheduling is enabled.
(APIServer pid=13811) INFO 08-26 13:52:44 [kernel.py:270] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'])
(APIServer pid=13811) WARNING 08-26 13:52:44 [vllm.py:1758] Truncating max_cudagraph_capture_size to 16
(APIServer pid=13811) WARNING 08-26 13:52:44 [platform.py:1076] GPU-specific parameter is not supported on Ascend. parameter=disable_cascade_attn, value=True, action: resetting to False.
(APIServer pid=13811) INFO 08-26 13:52:44 [platform.py:1286] The timeout interval of the HCCL operator is 1836s. Timeout in seconds for execute_model RPC calls in multiprocessing must be greater than 1836s, Set VLLM_EXECUTE_MODEL_TIMEOUT_SECONDS=3000
(APIServer pid=13811) WARNING 08-26 13:52:44 [ascend_config.py:654] npugraph_ex is not supported on Ascend 310P. Disabling it.
(APIServer pid=13811) INFO 08-26 13:52:44 [ascend_config.py:903] Dynamic EPLB is False
(APIServer pid=13811) INFO 08-26 13:52:44 [ascend_config.py:904] The number of redundant experts is 0
(APIServer pid=13811) INFO 08-26 13:52:44 [platform.py:528] HybriMoE is enabled: forcing eager mode because the hybrid CPU-NPU MoE forward contains host synchronization that cannot be graph-captured.
(APIServer pid=13811) INFO 08-26 13:52:44 [platform.py:537] Compilation disabled, using eager mode by default
(APIServer pid=13811) INFO 08-26 13:52:44 [platform.py:799] Set PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
(APIServer pid=13811) INFO 08-26 13:52:44 [compilation.py:321] Enabled custom fusions: norm_quant, act_quant
(APIServer pid=13811) INFO 08-26 13:52:47 [registry.py:134] All limits of multimodal modalities supported by the model are set to 0, running in text-only mode.
[W826 13:52:53.874088220 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
INFO 08-26 13:52:59 [__init__.py:44] Available plugins for group vllm.platform_plugins:
INFO 08-26 13:52:59 [__init__.py:46] - ascend -> vllm_ascend:register
INFO 08-26 13:52:59 [__init__.py:49] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 08-26 13:52:59 [__init__.py:238] Platform plugin ascend is activated
INFO 08-26 13:52:59 [platform.py:62] Breakable cudagraph is force disabled on Ascend because DeepSeek V4 PIECEWISE cudagraph is not supported yet.
INFO 08-26 13:53:07 [importing.py:81] Triton not installed or not compatible; certain GPU-related functions will not be available.
(EngineCore pid=13828) 2026-08-26 13:53:11,189 - 13828 - ServiceProfiler - INFO - VLLM_USE_V1 not set, auto-detected via vLLM 0.23.0+empty: default 1
(EngineCore pid=13828) INFO 08-26 13:53:11 [__init__.py:115] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(EngineCore pid=13828) INFO 08-26 13:53:11 [__init__.py:115] Registered model loader `<class 'vllm_ascend.model_loader.rfork.rfork_loader.RForkModelLoader'>` with load format `rfork`
(EngineCore pid=13828) INFO 08-26 13:53:11 [core.py:113] Initializing a V1 LLM engine (v0.23.0) with config: model='/home-host/models/Qwen3.6-35B-A3B-w8a8/', speculative_config=None, tokenizer='/home-host/models/Qwen3.6-35B-A3B-w8a8/', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.float16, max_seq_len=3096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, decode_context_parallel_size=1, dcp_comm_backend=ag_rs, disable_custom_all_reduce=True, quantization=ascend, quantization_config=None, enforce_eager=True, enable_return_routed_experts=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False), seed=0, served_model_name=Qwen3-5, enable_prefix_caching=False, enable_chunked_prefill=True, pooler_config=None, compilation_config={'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'ir_enable_torch_wrap': False, 'splitting_ops': [], 'compile_mm_encoder': False, 'cudagraph_mm_encoder': False, 'encoder_cudagraph_token_budgets': [], 'encoder_cudagraph_max_vision_items_per_batch': 0, 'encoder_cudagraph_max_frames_per_batch': None, 'compile_sizes': [], 'compile_ranges_endpoints': [2048], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'size_asserts': False, 'alignment_asserts': False, 'scalar_asserts': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False, 'fuse_rope_kvcache_cat_mla': False, 'fuse_act_padding': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': False}, 'local_cache_dir': None, 'fast_moe_cold_start': True, 'static_all_moe_layers': []}, kernel_config=KernelConfig(ir_op_priority=IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native']), enable_flashinfer_autotune=True, moe_backend='auto', linear_backend='auto')
(EngineCore pid=13828) `Qwen2VLImageProcessorFast` is deprecated. The `Fast` suffix for image processors has been removed; use `Qwen2VLImageProcessor` instead.
(EngineCore pid=13828) INFO 08-26 13:53:14 [registry.py:134] All limits of multimodal modalities supported by the model are set to 0, running in text-only mode.
(EngineCore pid=13828) INFO 08-26 13:53:14 [ascend_config.py:903] Dynamic EPLB is False
(EngineCore pid=13828) INFO 08-26 13:53:14 [ascend_config.py:904] The number of redundant experts is 0
[W826 13:53:20.142066440 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
(EngineCore pid=13828) INFO 08-26 13:53:27 [parallel_state.py:1568] world_size=1 rank=0 local_rank=0 distributed_init_method=tcp://135.30.72.115:50557 backend=hccl
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
(EngineCore pid=13828) INFO 08-26 13:53:27 [parallel_state.py:1903] rank 0 in world size 1 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank 0, EPLB rank N/A
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[rank0]:[W826 13:53:27.192258800 NPUCachingAllocator.cpp:202] Warning: The current CANN and HDK(driver) versions require processing for 32 padding size, with memory allocation. (function operator())
(EngineCore pid=13828) INFO 08-26 13:53:28 [model_runner_310p.py:102] Weight layout uses FRACTAL_NZ.
(EngineCore pid=13828) INFO 08-26 13:53:28 [worker_310p.py:40] Using NPUWorker310 and NPUModelRunner310.
(EngineCore pid=13828) INFO 08-26 13:53:28 [model_runner_v1.py:3718] Starting to load model /home-host/models/Qwen3.6-35B-A3B-w8a8/...
(EngineCore pid=13828) INFO 08-26 13:53:29 [modelslim_config.py:543] Applied hf_to_vllm_mapper to quant_description keys
(EngineCore pid=13828) INFO 08-26 13:53:29 [interface.py:301] Using default backend AttentionBackendEnum.TORCH_SDPA for vit attention
(EngineCore pid=13828) INFO 08-26 13:53:29 [mm_encoder_attention.py:372] Using AttentionBackendEnum.TORCH_SDPA for MMEncoderAttention.
(EngineCore pid=13828) INFO 08-26 13:53:29 [qwen_gdn_linear_attn.py:228] Using Triton/FLA GDN prefill kernel (requested=auto, head_k_dim=128).
(EngineCore pid=13828) INFO 08-26 13:53:29 [modelslim_config.py:73] Using vLLM Ascend ModelSlim quantization.
(EngineCore pid=13828) INFO 08-26 13:53:39 [weight_utils.py:922] Filesystem type for checkpoints: EXT4. Checkpoint size: 37.04 GiB. Available RAM: 873.57 GiB.
(EngineCore pid=13828) INFO 08-26 13:53:39 [weight_utils.py:945] Auto-prefetch is disabled because the filesystem (EXT4) is not a recognized network FS (NFS/Lustre). If you want to force prefetching, start vLLM with --safetensors-load-strategy=prefetch.
Loading safetensors checkpoint shards:   0% Completed | 0/10 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  10% Completed | 1/10 [00:03<00:34,  3.87s/it]
Loading safetensors checkpoint shards:  20% Completed | 2/10 [00:09<00:37,  4.71s/it]
Loading safetensors checkpoint shards:  30% Completed | 3/10 [00:14<00:35,  5.12s/it]
Loading safetensors checkpoint shards:  40% Completed | 4/10 [00:20<00:31,  5.28s/it]
Loading safetensors checkpoint shards:  50% Completed | 5/10 [00:25<00:26,  5.37s/it]
Loading safetensors checkpoint shards:  60% Completed | 6/10 [00:30<00:21,  5.29s/it]
Loading safetensors checkpoint shards:  70% Completed | 7/10 [00:36<00:15,  5.22s/it]
Loading safetensors checkpoint shards:  80% Completed | 8/10 [00:41<00:10,  5.15s/it]
Loading safetensors checkpoint shards:  90% Completed | 9/10 [00:42<00:04,  4.15s/it]
Loading safetensors checkpoint shards: 100% Completed | 10/10 [00:46<00:00,  4.06s/it]
Loading safetensors checkpoint shards: 100% Completed | 10/10 [00:46<00:00,  4.69s/it]
(EngineCore pid=13828) 
(EngineCore pid=13828) INFO 08-26 13:54:26 [default_loader.py:397] Loading weights took 46.95 seconds
(EngineCore pid=13828) INFO 08-26 13:54:29 [fused_moe.py:181] HybriMoE layer language_model.model.layers.0.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:31 [fused_moe.py:181] HybriMoE layer language_model.model.layers.1.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:33 [fused_moe.py:181] HybriMoE layer language_model.model.layers.2.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:39 [fused_moe.py:181] HybriMoE layer language_model.model.layers.3.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:44 [fused_moe.py:181] HybriMoE layer language_model.model.layers.4.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:47 [fused_moe.py:181] HybriMoE layer language_model.model.layers.5.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:49 [fused_moe.py:181] HybriMoE layer language_model.model.layers.6.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:52 [fused_moe.py:181] HybriMoE layer language_model.model.layers.7.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:54 [fused_moe.py:181] HybriMoE layer language_model.model.layers.8.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:56 [fused_moe.py:181] HybriMoE layer language_model.model.layers.9.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:54:58 [fused_moe.py:181] HybriMoE layer language_model.model.layers.10.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:00 [fused_moe.py:181] HybriMoE layer language_model.model.layers.11.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:02 [fused_moe.py:181] HybriMoE layer language_model.model.layers.12.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:05 [fused_moe.py:181] HybriMoE layer language_model.model.layers.13.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:07 [fused_moe.py:181] HybriMoE layer language_model.model.layers.14.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:09 [fused_moe.py:181] HybriMoE layer language_model.model.layers.15.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:11 [fused_moe.py:181] HybriMoE layer language_model.model.layers.16.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:13 [fused_moe.py:181] HybriMoE layer language_model.model.layers.17.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:15 [fused_moe.py:181] HybriMoE layer language_model.model.layers.18.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:17 [fused_moe.py:181] HybriMoE layer language_model.model.layers.19.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:19 [fused_moe.py:181] HybriMoE layer language_model.model.layers.20.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:21 [fused_moe.py:181] HybriMoE layer language_model.model.layers.21.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:23 [fused_moe.py:181] HybriMoE layer language_model.model.layers.22.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:26 [fused_moe.py:181] HybriMoE layer language_model.model.layers.23.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:28 [fused_moe.py:181] HybriMoE layer language_model.model.layers.24.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:30 [fused_moe.py:181] HybriMoE layer language_model.model.layers.25.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:32 [fused_moe.py:181] HybriMoE layer language_model.model.layers.26.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:34 [fused_moe.py:181] HybriMoE layer language_model.model.layers.27.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:36 [fused_moe.py:181] HybriMoE layer language_model.model.layers.28.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:38 [fused_moe.py:181] HybriMoE layer language_model.model.layers.29.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:40 [fused_moe.py:181] HybriMoE layer language_model.model.layers.30.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:42 [fused_moe.py:181] HybriMoE layer language_model.model.layers.31.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:44 [fused_moe.py:181] HybriMoE layer language_model.model.layers.32.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:47 [fused_moe.py:181] HybriMoE layer language_model.model.layers.33.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:49 [fused_moe.py:181] HybriMoE layer language_model.model.layers.34.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:51 [fused_moe.py:181] HybriMoE layer language_model.model.layers.35.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:55:55 [fused_moe.py:181] HybriMoE layer language_model.model.layers.36.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:56:00 [fused_moe.py:181] HybriMoE layer language_model.model.layers.37.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:56:04 [fused_moe.py:181] HybriMoE layer language_model.model.layers.38.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:56:06 [fused_moe.py:181] HybriMoE layer language_model.model.layers.39.mlp.experts: 256 experts, 128 NPU cache slots
(EngineCore pid=13828) INFO 08-26 13:56:09 [model_runner_v1.py:3794] Loading model weights took 21.5017 GB
(EngineCore pid=13828) INFO 08-26 13:56:09 [model_runner_v1.py:3821] Model runner load_model total time: 160.93 seconds
(EngineCore pid=13828) INFO 08-26 13:56:11 [runtime.py:117] HybriMoE cost model: {"cpu_coef": 1.3192808971955226, "cpu_startup": 0.057448274814165735, "npu_coef": 0.0005859357843934212, "npu_per_expert": 0.31412489275350547, "move_const": 0.8776094764471054}
(EngineCore pid=13828) INFO 08-26 13:56:11 [cpu_worker.py:137] HybriMoE CPU expert executor: 16 workers x 6 threads, hidden=2048, max_tokens=32
(EngineCore pid=13828) INFO 08-26 13:56:11 [runtime.py:133] HybriMoE initialized: 40 MoE layers, 256 experts/layer, 128 NPU slots/layer (NPU expert cache total: 15.06 GiB)
(EngineCore pid=13828) /vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py:566: UserWarning: index_reduce() is in beta and the API may change at any time. (Triggered internally at /pytorch/aten/src/ATen/native/TensorAdvancedIndexing.cpp:1512.)
(EngineCore pid=13828)   aggregated.index_reduce_(0, ids, scores, "amax", include_self=False)
(EngineCore pid=13828) INFO 08-26 13:56:16 [worker_310p.py:118] Available KV cache memory: 9.07 GiB (halved for workspace)
(EngineCore pid=13828) INFO 08-26 13:56:16 [kv_cache_utils.py:1744] GPU KV cache size: 212,592 tokens
(EngineCore pid=13828) INFO 08-26 13:56:16 [kv_cache_utils.py:1745] Maximum concurrency for 3,096 tokens per request: 68.67x
(EngineCore pid=13828) INFO 08-26 13:56:16 [worker.py:771] Free memory on device (41.9/43.18 GiB) on startup. Desired GPU memory utilization is (0.96, 41.45 GiB). Actual usage: 21.5 GiB for weights, 0.49 GiB for peak activation, 0.05 GiB for non-torch memory, 0.0 GiB for NPU graph memory. Replace gpu_memory_utilization with `--kv-cache-memory=20681414184` (19.26 GiB) to fit into requested memory, or `--kv-cache-memory=21165537792` (19.71 GiB) to fully utilize NPU free memory. Current KV cache memory: 9.07 GiB.
(EngineCore pid=13828) INFO 08-26 13:56:16 [worker_310p.py:127] Skip warm-up atb ops for 310P device.
(EngineCore pid=13828) INFO 08-26 13:56:28 [cpu_binding.py:542] [cpu_bind_mode] mode=topo_affinity rank=0 visible_npus=[5]
(EngineCore pid=13828) WARNING 08-26 13:56:28 [worker.py:783] Bind cpus failed in rank0: CPUs available in 'Cpus_allowed_list' conflict with NUMA affinity. Skip binding cpu.
(EngineCore pid=13828) INFO 08-26 13:56:28 [core.py:313] init engine (profile, create kv cache, warmup model) took 17.19 s
(EngineCore pid=13828) INFO 08-26 13:56:28 [vllm.py:999] Asynchronous scheduling is enabled.
(EngineCore pid=13828) WARNING 08-26 13:56:28 [vllm.py:1055] Enforce eager set, disabling torch.compile and CUDAGraphs. This is equivalent to setting -cc.mode=none -cc.cudagraph_mode=none
(EngineCore pid=13828) WARNING 08-26 13:56:28 [vllm.py:1097] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore pid=13828) INFO 08-26 13:56:28 [kernel.py:270] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'])
(EngineCore pid=13828) INFO 08-26 13:56:28 [vllm.py:1273] Cudagraph is disabled under eager mode
(EngineCore pid=13828) INFO 08-26 13:56:28 [platform.py:1286] The timeout interval of the HCCL operator is 1836s. Timeout in seconds for execute_model RPC calls in multiprocessing must be greater than 1836s, Set VLLM_EXECUTE_MODEL_TIMEOUT_SECONDS=3000
(EngineCore pid=13828) INFO 08-26 13:56:28 [platform.py:528] HybriMoE is enabled: forcing eager mode because the hybrid CPU-NPU MoE forward contains host synchronization that cannot be graph-captured.
(EngineCore pid=13828) INFO 08-26 13:56:28 [platform.py:537] Compilation disabled, using eager mode by default
(EngineCore pid=13828) INFO 08-26 13:56:28 [platform.py:799] Set PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
(EngineCore pid=13828) INFO 08-26 13:56:28 [compilation.py:321] Enabled custom fusions: norm_quant, act_quant
(APIServer pid=13811) INFO 08-26 13:56:29 [api_server.py:579] Supported tasks: ['generate']
(APIServer pid=13811) WARNING 08-26 13:56:29 [model.py:1502] Default vLLM sampling parameters have been overridden by the model's `generation_config.json`: `{'temperature': 0.6, 'top_k': 20, 'top_p': 0.95}`. If this is not intended, please relaunch vLLM instance with `--generation-config vllm`.
(APIServer pid=13811) INFO 08-26 13:56:31 [hf.py:548] Detected the chat template content format to be 'openai'. You can set `--chat-template-content-format` to override this.
(APIServer pid=13811) INFO 08-26 13:56:31 [api_server.py:583] Starting vLLM server on http://0.0.0.0:8090
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:37] Available routes are:
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /openapi.json, Methods: HEAD, GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /docs, Methods: HEAD, GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /docs/oauth2-redirect, Methods: HEAD, GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /redoc, Methods: HEAD, GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /load, Methods: GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /version, Methods: GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /health, Methods: GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /metrics, Methods: GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /tokenize, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /detokenize, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/models, Methods: GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /ping, Methods: GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /ping, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /invocations, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/chat/completions, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/chat/completions/batch, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/responses, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/responses/{response_id}, Methods: GET
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/responses/{response_id}/cancel, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/completions, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/messages, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/messages/count_tokens, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /generative_scoring, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /inference/v1/generate, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /scale_elastic_ep, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /is_scaling_elastic_ep, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/chat/completions/render, Methods: POST
(APIServer pid=13811) INFO 08-26 13:56:31 [launcher.py:46] Route: /v1/completions/render, Methods: POST
(APIServer pid=13811) INFO:     Started server process [13811]
(APIServer pid=13811) INFO:     Waiting for application startup.
(APIServer pid=13811) INFO:     Application startup complete.
.(EngineCore pid=13828) WARNING 08-26 13:59:11 [sampler.py:55] [sample/sampler] Triton not available, falling back to vLLM default penalty implementation. Penalty performance may be degraded on NPU. 
(EngineCore pid=13828) INFO 08-26 13:59:14 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=8.499ms, decode.npu_launch=0.574ms, decode.prefetch=0.539ms, decode.sched=0.318ms, decode.total=14.618ms, decode.transfer_remap=4.681ms, stream.d2h_sync=6.453ms, stream.prefetch=0.186ms, stream.sched=0.132ms, stream.total=1.303ms, stream.wave_host=0.808ms, stream.wave_npu=0.176ms
(EngineCore pid=13828) INFO 08-26 13:59:19 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.302ms, decode.npu_launch=0.608ms, decode.prefetch=0.527ms, decode.sched=0.345ms, decode.total=14.422ms, decode.transfer_remap=1.631ms
(APIServer pid=13811) INFO 08-26 13:59:21 [loggers.py:271] Engine 000: Avg prompt throughput: 1.2 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 13:59:23 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.727ms, decode.npu_launch=0.633ms, decode.prefetch=0.533ms, decode.sched=0.355ms, decode.total=14.514ms, decode.transfer_remap=2.257ms
(EngineCore pid=13828) INFO 08-26 13:59:28 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.764ms, decode.npu_launch=0.589ms, decode.prefetch=0.507ms, decode.sched=0.342ms, decode.total=13.612ms, decode.transfer_remap=1.401ms
(APIServer pid=13811) INFO 08-26 13:59:31 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 13:59:33 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.734ms, decode.npu_launch=0.596ms, decode.prefetch=0.516ms, decode.sched=0.349ms, decode.total=14.057ms, decode.transfer_remap=1.853ms
(EngineCore pid=13828) INFO 08-26 13:59:37 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.569ms, decode.npu_launch=0.604ms, decode.prefetch=0.546ms, decode.sched=0.352ms, decode.total=13.813ms, decode.transfer_remap=1.733ms
(APIServer pid=13811) INFO 08-26 13:59:41 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 13:59:42 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.934ms, decode.npu_launch=0.600ms, decode.prefetch=0.517ms, decode.sched=0.450ms, decode.total=14.006ms, decode.transfer_remap=1.496ms
(APIServer pid=13811) INFO:     127.0.0.1:46804 - "POST /v1/completions HTTP/1.1" 200 OK
(EngineCore pid=13828) INFO 08-26 13:59:47 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.995ms, decode.npu_launch=0.563ms, decode.prefetch=0.524ms, decode.sched=0.325ms, decode.total=14.286ms, decode.transfer_remap=1.870ms
(APIServer pid=13811) INFO 08-26 13:59:51 [loggers.py:271] Engine 000: Avg prompt throughput: 1.2 tokens/s, Avg generation throughput: 1.3 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 13:59:52 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.453ms, decode.npu_launch=0.532ms, decode.prefetch=0.520ms, decode.sched=0.299ms, decode.total=13.129ms, decode.transfer_remap=1.318ms
(EngineCore pid=13828) INFO 08-26 13:59:56 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.517ms, decode.npu_launch=0.489ms, decode.prefetch=0.463ms, decode.sched=0.240ms, decode.total=13.521ms, decode.transfer_remap=0.804ms
(EngineCore pid=13828) INFO 08-26 14:00:01 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=11.906ms, decode.npu_launch=0.497ms, decode.prefetch=0.482ms, decode.sched=0.253ms, decode.total=14.021ms, decode.transfer_remap=0.876ms
(APIServer pid=13811) INFO 08-26 14:00:01 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:00:05 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=10.930ms, decode.npu_launch=0.504ms, decode.prefetch=0.493ms, decode.sched=0.273ms, decode.total=12.923ms, decode.transfer_remap=0.715ms
(EngineCore pid=13828) INFO 08-26 14:00:09 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=11.231ms, decode.npu_launch=0.503ms, decode.prefetch=0.493ms, decode.sched=0.252ms, decode.total=13.936ms, decode.transfer_remap=1.449ms
(APIServer pid=13811) INFO 08-26 14:00:11 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.5 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:00:14 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=11.120ms, decode.npu_launch=0.515ms, decode.prefetch=0.507ms, decode.sched=0.257ms, decode.total=13.410ms, decode.transfer_remap=1.003ms
(EngineCore pid=13828) INFO 08-26 14:00:18 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.212ms, decode.npu_launch=0.522ms, decode.prefetch=0.498ms, decode.sched=0.275ms, decode.total=13.558ms, decode.transfer_remap=1.043ms
(APIServer pid=13811) INFO 08-26 14:00:21 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(APIServer pid=13811) INFO:     127.0.0.1:50086 - "POST /v1/completions HTTP/1.1" 200 OK
(EngineCore pid=13828) INFO 08-26 14:00:24 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.196ms, decode.npu_launch=0.541ms, decode.prefetch=0.547ms, decode.sched=0.306ms, decode.total=13.609ms, decode.transfer_remap=2.010ms
(EngineCore pid=13828) INFO 08-26 14:00:28 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.129ms, decode.npu_launch=0.505ms, decode.prefetch=0.492ms, decode.sched=0.260ms, decode.total=13.786ms, decode.transfer_remap=1.393ms
(APIServer pid=13811) INFO 08-26 14:00:31 [loggers.py:271] Engine 000: Avg prompt throughput: 1.2 tokens/s, Avg generation throughput: 1.3 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:00:33 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.197ms, decode.npu_launch=0.505ms, decode.prefetch=0.497ms, decode.sched=0.249ms, decode.total=13.757ms, decode.transfer_remap=1.301ms
(EngineCore pid=13828) INFO 08-26 14:00:37 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=11.213ms, decode.npu_launch=0.508ms, decode.prefetch=0.495ms, decode.sched=0.258ms, decode.total=13.674ms, decode.transfer_remap=1.192ms
(APIServer pid=13811) INFO 08-26 14:00:41 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:00:41 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=10.927ms, decode.npu_launch=0.509ms, decode.prefetch=0.490ms, decode.sched=0.266ms, decode.total=13.167ms, decode.transfer_remap=0.967ms
(EngineCore pid=13828) INFO 08-26 14:00:46 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=11.164ms, decode.npu_launch=0.523ms, decode.prefetch=0.499ms, decode.sched=0.283ms, decode.total=13.465ms, decode.transfer_remap=0.988ms
(EngineCore pid=13828) INFO 08-26 14:00:50 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=11.459ms, decode.npu_launch=0.505ms, decode.prefetch=0.488ms, decode.sched=0.269ms, decode.total=13.685ms, decode.transfer_remap=0.956ms
(APIServer pid=13811) INFO:     127.0.0.1:53690 - "POST /v1/completions HTTP/1.1" 200 OK
(APIServer pid=13811) INFO 08-26 14:00:51 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.5 tokens/s, Running: 0 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:00:56 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=10.287ms, decode.npu_launch=0.533ms, decode.prefetch=0.547ms, decode.sched=0.290ms, decode.total=13.751ms, decode.transfer_remap=2.086ms
(EngineCore pid=13828) INFO 08-26 14:01:00 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=10.874ms, decode.npu_launch=0.493ms, decode.prefetch=0.488ms, decode.sched=0.241ms, decode.total=13.104ms, decode.transfer_remap=1.000ms
(APIServer pid=13811) INFO 08-26 14:01:01 [loggers.py:271] Engine 000: Avg prompt throughput: 1.2 tokens/s, Avg generation throughput: 1.2 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:01:04 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=11.198ms, decode.npu_launch=0.510ms, decode.prefetch=0.504ms, decode.sched=0.251ms, decode.total=13.547ms, decode.transfer_remap=1.076ms
(EngineCore pid=13828) INFO 08-26 14:01:09 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.216ms, decode.npu_launch=0.510ms, decode.prefetch=0.505ms, decode.sched=0.249ms, decode.total=13.330ms, decode.transfer_remap=0.841ms
(APIServer pid=13811) INFO 08-26 14:01:11 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.5 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:01:13 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=11.053ms, decode.npu_launch=0.496ms, decode.prefetch=0.490ms, decode.sched=0.245ms, decode.total=13.319ms, decode.transfer_remap=1.028ms
(EngineCore pid=13828) INFO 08-26 14:01:17 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.949ms, decode.npu_launch=0.507ms, decode.prefetch=0.497ms, decode.sched=0.248ms, decode.total=13.448ms, decode.transfer_remap=1.239ms
(APIServer pid=13811) INFO 08-26 14:01:21 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:01:22 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.811ms, decode.npu_launch=0.499ms, decode.prefetch=0.494ms, decode.sched=0.252ms, decode.total=14.093ms, decode.transfer_remap=1.031ms
(EngineCore pid=13828) INFO 08-26 14:01:26 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.956ms, decode.npu_launch=0.499ms, decode.prefetch=0.493ms, decode.sched=0.242ms, decode.total=13.638ms, decode.transfer_remap=1.439ms
(APIServer pid=13811) INFO:     127.0.0.1:48442 - "POST /v1/completions HTTP/1.1" 200 OK
(APIServer pid=13811) INFO 08-26 14:01:31 [loggers.py:271] Engine 000: Avg prompt throughput: 1.2 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:01:32 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.169ms, decode.npu_launch=0.509ms, decode.prefetch=0.541ms, decode.sched=0.273ms, decode.total=12.742ms, decode.transfer_remap=1.242ms
(EngineCore pid=13828) INFO 08-26 14:01:36 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.117ms, decode.npu_launch=0.588ms, decode.prefetch=0.514ms, decode.sched=0.256ms, decode.total=13.725ms, decode.transfer_remap=1.241ms
(EngineCore pid=13828) INFO 08-26 14:01:40 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.000ms, decode.d2h_sync=10.853ms, decode.npu_launch=0.501ms, decode.prefetch=0.492ms, decode.sched=0.243ms, decode.total=13.191ms, decode.transfer_remap=1.094ms
(APIServer pid=13811) INFO 08-26 14:01:41 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.4 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:01:45 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=10.925ms, decode.npu_launch=0.505ms, decode.prefetch=0.498ms, decode.sched=0.252ms, decode.total=13.266ms, decode.transfer_remap=1.078ms
(EngineCore pid=13828) INFO 08-26 14:01:49 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.158ms, decode.npu_launch=0.506ms, decode.prefetch=0.494ms, decode.sched=0.253ms, decode.total=13.427ms, decode.transfer_remap=1.008ms
(APIServer pid=13811) INFO 08-26 14:01:51 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.5 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 1.0%, Prefix cache hit rate: 0.0%
(EngineCore pid=13828) INFO 08-26 14:01:54 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_submit=0.001ms, decode.cpu_wait_combine=0.001ms, decode.d2h_sync=11.167ms, decode.npu_launch=0.513ms, decode.prefetch=0.505ms, decode.sched=0.258ms, decode.total=13.466ms, decode.transfer_remap=1.014ms
(APIServer pid=13811) INFO:     127.0.0.1:51840 - "POST /v1/completions HTTP/1.1" 200 OK





我采用如下指令拉起hybirdMoE:
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 8}}'
然后采用如下指令拉起基线：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 127.0.0.1 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096
发现2者性能差异如下：
基线： 单卡310p 显存 41441MB，吞吐 5 tokens/s，prompt测试50 token输出时延为2490 ms。
hybirdMoE: 单卡310p显存40998，吞吐 1 token/s，prompt测试50 token输出时延为24237 ms.
目前发现：hybirdMoE显存可以降低443MB,  但是推理性能与基线相差近10倍。这不是一个量级，请你彻底分析推理瓶颈和并全面代码，使得推理性能获得加速，改进推理性能。
