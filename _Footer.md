hybriMoE+MTP执行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 \
--speculative-config '{"method": "qwen3_5_mtp", "num_speculative_tokens": 1, "enforce_eager": true, "disable_padded_drafter_batch": false}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 256, "enable_cpu_experts": false, "prefetch_size": 0, "profile_phases": true}}'

基线eager模式命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20 --max-model-len 3096 --trust-remote-code \
--enforce-eager
实际系统并发数	TTFT	TPOT(ms)	OTT	 总时间Duration字段（ms）
19.32	235306	1263.7	10.5	2296902.8
18.3	526359	1757.6	5.9	    4025811.5

ais_bench --mode perf --models vllm_api_stream_chat --custom-dataset-data-type qa --custom-dataset-path /home-host/z00925877/nvc-26B-dataset/en_2k.jsonl --num-prompt 60 --debug

(APIServer pid=43843) INFO 09-02 07:58:00 [model.py:611] Resolved architecture: Qwen3_5MoeForConditionalGeneration
(APIServer pid=43843) WARNING 09-02 07:58:00 [model.py:2083] Casting torch.bfloat16 to torch.float16.
(APIServer pid=43843) INFO 09-02 07:58:00 [model.py:1745] Using max model len 3096
(APIServer pid=43843) WARNING 09-02 07:58:00 [speculative.py:551] method `qwen3_5_mtp` is deprecated and replaced with mtp.
(APIServer pid=43843) INFO 09-02 07:58:00 [model.py:611] Resolved architecture: Qwen3_5MoeMTP
(APIServer pid=43843) WARNING 09-02 07:58:00 [model.py:2083] Casting torch.bfloat16 to torch.float16.
(APIServer pid=43843) INFO 09-02 07:58:00 [model.py:1745] Using max model len 262144
(APIServer pid=43843) INFO 09-02 07:58:00 [speculative.py:885] Overriding draft model max model len from 262144 to 3096
(APIServer pid=43843) `Qwen2VLImageProcessorFast` is deprecated. The `Fast` suffix for image processors has been removed; use `Qwen2VLImageProcessor` instead.
(APIServer pid=43843) INFO 09-02 07:58:00 [patch_mamba_config_310.py:80] Setting attention block size to 1152 tokens to ensure that attention page size is >= mamba page size.
(APIServer pid=43843) INFO 09-02 07:58:00 [patch_mamba_config_310.py:95] Padding mamba page size by 9.09% to ensure that mamba page size and attention page size are exactly equal.
(APIServer pid=43843) INFO 09-02 07:58:00 [vllm.py:999] Asynchronous scheduling is enabled.
(APIServer pid=43843) INFO 09-02 07:58:00 [kernel.py:270] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'])
(APIServer pid=43843) WARNING 09-02 07:58:00 [vllm.py:1597] max_num_scheduled_tokens is set to 2048 based on the speculative decoding settings. This may lead to suboptimal performance. Consider increasing max_num_batched_tokens to accommodate the additional draft token slots, or decrease num_speculative_tokens or max_num_seqs.
(APIServer pid=43843) WARNING 09-02 07:58:00 [platform.py:1092] GPU-specific parameter is not supported on Ascend. parameter=disable_cascade_attn, value=True, action: resetting to False.
(APIServer pid=43843) WARNING 09-02 07:58:00 [platform.py:1150] Speculative quantization is set but Ascend automatically uses the main model's quantization method. parameter=quantization, action: resetting to None. 
(APIServer pid=43843) INFO 09-02 07:58:00 [platform.py:1302] The timeout interval of the HCCL operator is 1836s. Timeout in seconds for execute_model RPC calls in multiprocessing must be greater than 1836s, Set VLLM_EXECUTE_MODEL_TIMEOUT_SECONDS=3000
(APIServer pid=43843) WARNING 09-02 07:58:00 [ascend_config.py:654] npugraph_ex is not supported on Ascend 310P. Disabling it.
(APIServer pid=43843) INFO 09-02 07:58:00 [ascend_config.py:903] Dynamic EPLB is False
(APIServer pid=43843) INFO 09-02 07:58:00 [ascend_config.py:904] The number of redundant experts is 0
(APIServer pid=43843) INFO 09-02 07:58:00 [platform.py:535] HybriMoE is enabled: forcing eager mode because the hybrid CPU-NPU MoE forward contains host synchronization that cannot be graph-captured.
(APIServer pid=43843) INFO 09-02 07:58:00 [platform.py:544] Compilation disabled, using eager mode by default
(APIServer pid=43843) INFO 09-02 07:58:00 [platform.py:815] Set PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
(APIServer pid=43843) INFO 09-02 07:58:00 [compilation.py:321] Enabled custom fusions: norm_quant, act_quant
(APIServer pid=43843) INFO 09-02 07:58:03 [registry.py:134] All limits of multimodal modalities supported by the model are set to 0, running in text-only mode.
[W902 07:58:09.670559180 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
INFO 09-02 07:58:14 [__init__.py:44] Available plugins for group vllm.platform_plugins:
INFO 09-02 07:58:14 [__init__.py:46] - ascend -> vllm_ascend:register
INFO 09-02 07:58:14 [__init__.py:49] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 09-02 07:58:14 [__init__.py:238] Platform plugin ascend is activated
INFO 09-02 07:58:14 [platform.py:62] Breakable cudagraph is force disabled on Ascend because DeepSeek V4 PIECEWISE cudagraph is not supported yet.
INFO 09-02 07:58:22 [importing.py:81] Triton not installed or not compatible; certain GPU-related functions will not be available.
(EngineCore pid=43860) 2026-09-02 07:58:25,844 - 43860 - ServiceProfiler - INFO - VLLM_USE_V1 not set, auto-detected via vLLM 0.23.0+empty: default 1
(EngineCore pid=43860) INFO 09-02 07:58:25 [__init__.py:115] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(EngineCore pid=43860) INFO 09-02 07:58:25 [__init__.py:115] Registered model loader `<class 'vllm_ascend.model_loader.rfork.rfork_loader.RForkModelLoader'>` with load format `rfork`
(EngineCore pid=43860) INFO 09-02 07:58:25 [core.py:113] Initializing a V1 LLM engine (v0.23.0) with config: model='/home-host/models/Qwen3.6-35B-A3B-w8a8/', speculative_config=SpeculativeConfig(method='mtp', model='/home-host/models/Qwen3.6-35B-A3B-w8a8/', num_spec_tokens=1), tokenizer='/home-host/models/Qwen3.6-35B-A3B-w8a8/', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.float16, max_seq_len=3096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, decode_context_parallel_size=1, dcp_comm_backend=ag_rs, disable_custom_all_reduce=True, quantization=ascend, quantization_config=None, enforce_eager=True, enable_return_routed_experts=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False), seed=0, served_model_name=Qwen3-5, enable_prefix_caching=False, enable_chunked_prefill=True, pooler_config=None, compilation_config={'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'ir_enable_torch_wrap': False, 'splitting_ops': [], 'compile_mm_encoder': False, 'cudagraph_mm_encoder': False, 'encoder_cudagraph_token_budgets': [], 'encoder_cudagraph_max_vision_items_per_batch': 0, 'encoder_cudagraph_max_frames_per_batch': None, 'compile_sizes': [], 'compile_ranges_endpoints': [2048], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'size_asserts': False, 'alignment_asserts': False, 'scalar_asserts': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False, 'fuse_rope_kvcache_cat_mla': False, 'fuse_act_padding': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': False}, 'local_cache_dir': None, 'fast_moe_cold_start': False, 'static_all_moe_layers': []}, kernel_config=KernelConfig(ir_op_priority=IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native']), enable_flashinfer_autotune=True, moe_backend='auto', linear_backend='auto')
(EngineCore pid=43860) `Qwen2VLImageProcessorFast` is deprecated. The `Fast` suffix for image processors has been removed; use `Qwen2VLImageProcessor` instead.
(EngineCore pid=43860) INFO 09-02 07:58:28 [registry.py:134] All limits of multimodal modalities supported by the model are set to 0, running in text-only mode.
(EngineCore pid=43860) INFO 09-02 07:58:29 [ascend_config.py:903] Dynamic EPLB is False
(EngineCore pid=43860) INFO 09-02 07:58:29 [ascend_config.py:904] The number of redundant experts is 0
[W902 07:58:35.741640380 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
(EngineCore pid=43860) INFO 09-02 07:58:41 [parallel_state.py:1568] world_size=1 rank=0 local_rank=0 distributed_init_method=tcp://135.30.72.115:44769 backend=hccl
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
(EngineCore pid=43860) INFO 09-02 07:58:41 [parallel_state.py:1903] rank 0 in world size 1 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank 0, EPLB rank N/A
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[rank0]:[W902 07:58:41.060612360 NPUCachingAllocator.cpp:202] Warning: The current CANN and HDK(driver) versions require processing for 32 padding size, with memory allocation. (function operator())
(EngineCore pid=43860) WARNING 09-02 07:58:42 [__init__.py:204] min_p and logit_bias parameters won't work with speculative decoding.
(EngineCore pid=43860) WARNING 09-02 07:58:42 [__init__.py:204] min_p and logit_bias parameters won't work with speculative decoding.
(EngineCore pid=43860) INFO 09-02 07:58:42 [model_runner_310p.py:102] Weight layout uses FRACTAL_NZ.
(EngineCore pid=43860) INFO 09-02 07:58:42 [worker_310p.py:40] Using NPUWorker310 and NPUModelRunner310.
(EngineCore pid=43860) INFO 09-02 07:58:42 [model_runner_v1.py:3718] Starting to load model /home-host/models/Qwen3.6-35B-A3B-w8a8/...
(EngineCore pid=43860) INFO 09-02 07:58:42 [modelslim_config.py:543] Applied hf_to_vllm_mapper to quant_description keys
(EngineCore pid=43860) INFO 09-02 07:58:42 [interface.py:301] Using default backend AttentionBackendEnum.TORCH_SDPA for vit attention
(EngineCore pid=43860) INFO 09-02 07:58:42 [mm_encoder_attention.py:372] Using AttentionBackendEnum.TORCH_SDPA for MMEncoderAttention.
(EngineCore pid=43860) INFO 09-02 07:58:43 [qwen_gdn_linear_attn.py:228] Using Triton/FLA GDN prefill kernel (requested=auto, head_k_dim=128).
(EngineCore pid=43860) INFO 09-02 07:58:43 [modelslim_config.py:73] Using vLLM Ascend ModelSlim quantization.
(EngineCore pid=43860) INFO 09-02 07:58:51 [weight_utils.py:922] Filesystem type for checkpoints: EXT4. Checkpoint size: 37.04 GiB. Available RAM: 868.87 GiB.
(EngineCore pid=43860) INFO 09-02 07:58:51 [weight_utils.py:945] Auto-prefetch is disabled because the filesystem (EXT4) is not a recognized network FS (NFS/Lustre). If you want to force prefetching, start vLLM with --safetensors-load-strategy=prefetch.
Loading safetensors checkpoint shards:   0% Completed | 0/10 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  10% Completed | 1/10 [00:03<00:33,  3.76s/it]
Loading safetensors checkpoint shards:  20% Completed | 2/10 [00:08<00:35,  4.44s/it]
Loading safetensors checkpoint shards:  30% Completed | 3/10 [00:13<00:32,  4.64s/it]
Loading safetensors checkpoint shards:  40% Completed | 4/10 [00:18<00:27,  4.64s/it]
Loading safetensors checkpoint shards:  50% Completed | 5/10 [00:23<00:23,  4.70s/it]
Loading safetensors checkpoint shards:  60% Completed | 6/10 [00:27<00:18,  4.67s/it]
Loading safetensors checkpoint shards:  70% Completed | 7/10 [00:32<00:13,  4.65s/it]
Loading safetensors checkpoint shards:  80% Completed | 8/10 [00:36<00:09,  4.65s/it]
Loading safetensors checkpoint shards:  90% Completed | 9/10 [00:38<00:03,  3.79s/it]
Loading safetensors checkpoint shards: 100% Completed | 10/10 [00:42<00:00,  3.65s/it]
Loading safetensors checkpoint shards: 100% Completed | 10/10 [00:42<00:00,  4.21s/it]
(EngineCore pid=43860) 
(EngineCore pid=43860) INFO 09-02 07:59:33 [default_loader.py:397] Loading weights took 42.19 seconds
(EngineCore pid=43860) INFO 09-02 07:59:36 [fused_moe.py:205] HybriMoE layer language_model.model.layers.0.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:36 [fused_moe.py:205] HybriMoE layer language_model.model.layers.1.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:36 [fused_moe.py:205] HybriMoE layer language_model.model.layers.2.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:36 [fused_moe.py:205] HybriMoE layer language_model.model.layers.3.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:36 [fused_moe.py:205] HybriMoE layer language_model.model.layers.4.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:36 [fused_moe.py:205] HybriMoE layer language_model.model.layers.5.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:36 [fused_moe.py:205] HybriMoE layer language_model.model.layers.6.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:36 [fused_moe.py:205] HybriMoE layer language_model.model.layers.7.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.8.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.9.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.10.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.11.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.12.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.13.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.14.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.15.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.16.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.17.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.18.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.19.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:37 [fused_moe.py:205] HybriMoE layer language_model.model.layers.20.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.21.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.22.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.23.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.24.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.25.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.26.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.27.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.28.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.29.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.30.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.31.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:38 [fused_moe.py:205] HybriMoE layer language_model.model.layers.32.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:39 [fused_moe.py:205] HybriMoE layer language_model.model.layers.33.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:39 [fused_moe.py:205] HybriMoE layer language_model.model.layers.34.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:39 [fused_moe.py:205] HybriMoE layer language_model.model.layers.35.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:39 [fused_moe.py:205] HybriMoE layer language_model.model.layers.36.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:39 [fused_moe.py:205] HybriMoE layer language_model.model.layers.37.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:39 [fused_moe.py:205] HybriMoE layer language_model.model.layers.38.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:39 [fused_moe.py:205] HybriMoE layer language_model.model.layers.39.mlp.experts: 256 experts, 256 NPU cache slots
(EngineCore pid=43860) INFO 09-02 07:59:39 [model_runner_v1.py:3743] Loading drafter model...
(EngineCore pid=43860) INFO 09-02 07:59:39 [vllm.py:999] Asynchronous scheduling is enabled.
(EngineCore pid=43860) WARNING 09-02 07:59:39 [vllm.py:1023] Disabling cascade attention (not yet compatible with async speculative decoding).
(EngineCore pid=43860) WARNING 09-02 07:59:39 [vllm.py:1055] Enforce eager set, disabling torch.compile and CUDAGraphs. This is equivalent to setting -cc.mode=none -cc.cudagraph_mode=none
(EngineCore pid=43860) WARNING 09-02 07:59:39 [vllm.py:1097] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore pid=43860) INFO 09-02 07:59:39 [kernel.py:270] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'])
(EngineCore pid=43860) WARNING 09-02 07:59:39 [vllm.py:1597] max_num_scheduled_tokens is set to 2048 based on the speculative decoding settings. This may lead to suboptimal performance. Consider increasing max_num_batched_tokens to accommodate the additional draft token slots, or decrease num_speculative_tokens or max_num_seqs.
(EngineCore pid=43860) INFO 09-02 07:59:39 [vllm.py:1273] Cudagraph is disabled under eager mode
(EngineCore pid=43860) WARNING 09-02 07:59:39 [platform.py:1092] GPU-specific parameter is not supported on Ascend. parameter=disable_cascade_attn, value=True, action: resetting to False.
(EngineCore pid=43860) INFO 09-02 07:59:39 [platform.py:1302] The timeout interval of the HCCL operator is 1836s. Timeout in seconds for execute_model RPC calls in multiprocessing must be greater than 1836s, Set VLLM_EXECUTE_MODEL_TIMEOUT_SECONDS=3000
(EngineCore pid=43860) INFO 09-02 07:59:39 [ascend_config.py:903] Dynamic EPLB is False
(EngineCore pid=43860) INFO 09-02 07:59:39 [ascend_config.py:904] The number of redundant experts is 0
(EngineCore pid=43860) INFO 09-02 07:59:39 [platform.py:535] HybriMoE is enabled: forcing eager mode because the hybrid CPU-NPU MoE forward contains host synchronization that cannot be graph-captured.
(EngineCore pid=43860) INFO 09-02 07:59:39 [platform.py:544] Compilation disabled, using eager mode by default
(EngineCore pid=43860) INFO 09-02 07:59:39 [platform.py:815] Set PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
(EngineCore pid=43860) INFO 09-02 07:59:39 [compilation.py:321] Enabled custom fusions: norm_quant, act_quant
(EngineCore pid=43860) INFO 09-02 07:59:39 [llm_base_proposer.py:305] [spec_decode/base] Loading draft model: method=mtp, load_format=None, model=/home-host/models/Qwen3.6-35B-A3B-w8a8/
(EngineCore pid=43860) INFO 09-02 07:59:39 [weight_utils.py:922] Filesystem type for checkpoints: EXT4. Checkpoint size: 37.04 GiB. Available RAM: 866.45 GiB.
Loading safetensors checkpoint shards:   0% Completed | 0/10 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  10% Completed | 1/10 [00:00<00:04,  1.88it/s]
Loading safetensors checkpoint shards:  20% Completed | 2/10 [00:01<00:04,  1.65it/s]
Loading safetensors checkpoint shards:  30% Completed | 3/10 [00:01<00:04,  1.58it/s]
Loading safetensors checkpoint shards:  40% Completed | 4/10 [00:02<00:03,  1.54it/s]
Loading safetensors checkpoint shards:  50% Completed | 5/10 [00:03<00:03,  1.52it/s]
Loading safetensors checkpoint shards:  60% Completed | 6/10 [00:03<00:02,  1.52it/s]
Loading safetensors checkpoint shards:  70% Completed | 7/10 [00:04<00:01,  1.52it/s]
Loading safetensors checkpoint shards:  80% Completed | 8/10 [00:05<00:01,  1.51it/s]
Loading safetensors checkpoint shards:  90% Completed | 9/10 [00:07<00:01,  1.14s/it]
Loading safetensors checkpoint shards: 100% Completed | 10/10 [00:10<00:00,  1.71s/it]
Loading safetensors checkpoint shards: 100% Completed | 10/10 [00:10<00:00,  1.04s/it]
(EngineCore pid=43860) 
(EngineCore pid=43860) INFO 09-02 07:59:50 [default_loader.py:397] Loading weights took 10.43 seconds
E0902 07:59:50.487279 43860 ../torch_npu/csrc/core/npu/NPUCachingAllocator.cpp:1332] NPU out of memory. Tried to allocate 1.00 GiB (NPU 0; 43.18 GiB total capacity; 41.03 GiB already allocated; 41.03 GiB current active; 706.31 MiB free; 41.17 GiB reserved in total by PyTorch).If reserved memory is >> allocated memory try setting max_split_size_mb to avoid fragmentation.
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195] EngineCore failed to start.
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195] Traceback (most recent call last):
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1164, in run_engine_core
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 930, in __init__
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     super().__init__(
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     self.model_executor = executor_class(vllm_config)
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 109, in __init__
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     self._init_executor()
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 68, in _init_executor
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     self.driver_worker.load_model()
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/worker.py", line 692, in load_model
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     self.model_runner.load_model()
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 113, in load_model
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     super().load_model()
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3747, in load_model
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     self.drafter.load_model(self.model)
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/spec_decode/llm_base_proposer.py", line 325, in load_model
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     self.model = self._get_model()
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]                  ^^^^^^^^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/spec_decode/llm_base_proposer.py", line 312, in _get_model
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     model = get_model(
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]             ^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/model_loader/__init__.py", line 143, in get_model
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     return loader.load_model(
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]            ^^^^^^^^^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     return func(*args, **kwargs)
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm/vllm/model_executor/model_loader/base_loader.py", line 80, in load_model
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     process_weights_after_loading(model, model_config, target_device)
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/patch/worker/patch_process_weights_after_loading.py", line 36, in ascend_process_weights_after_loading
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     quant_method.process_weights_after_loading(module)
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/fused_moe/fused_moe.py", line 70, in process_weights_after_loading
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]     w13_data = self._maybe_pad_weight(layer.w13_weight.data).transpose(1, 2).contiguous()
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=43860) ERROR 09-02 07:59:51 [core.py:1195] torch.OutOfMemoryError: NPU out of memory. Tried to allocate 1.00 GiB (NPU 0; 43.18 GiB total capacity; 41.03 GiB already allocated; 41.03 GiB current active; 706.31 MiB free; 41.17 GiB reserved in total by PyTorch).If reserved memory is >> allocated memory try setting max_split_size_mb to avoid fragmentation.

