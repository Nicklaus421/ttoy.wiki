hybriMoE+MTP执行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 \
--host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 \
--max_num_seqs 20  --max-model-len 3096 --trust-remote-code \
--speculative-config '{"method": "qwen3_5_mtp", "num_speculative_tokens": 1, "enforce_eager": true, "disable_padded_drafter_batch": false}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 224, "enable_cpu_experts": false, "decode_token_threshold": 64, "prefetch_size": 0, "profile_phases": true}}' \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'


vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --host 0.0.0.0 --port 8090 \
--served-model-name Qwen3-5 --trust-remote-code --max_num_seqs 20 --max-model-len 3096 \
--gpu_memory_utilization 0.96 --mamba-ssm-cache-dtype float16 --dtype float16 --language-model-only  \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'

(APIServer pid=7978) INFO 09-06 12:18:32 [model.py:611] Resolved architecture: Qwen3_5MoeForConditionalGeneration
(APIServer pid=7978) WARNING 09-06 12:18:32 [model.py:2083] Casting torch.bfloat16 to torch.float16.
(APIServer pid=7978) INFO 09-06 12:18:32 [model.py:1745] Using max model len 3096
(APIServer pid=7978) WARNING 09-06 12:18:32 [speculative.py:551] method `qwen3_5_mtp` is deprecated and replaced with mtp.
(APIServer pid=7978) INFO 09-06 12:18:32 [model.py:611] Resolved architecture: Qwen3_5MoeMTP
(APIServer pid=7978) WARNING 09-06 12:18:32 [model.py:2083] Casting torch.bfloat16 to torch.float16.
(APIServer pid=7978) INFO 09-06 12:18:32 [model.py:1745] Using max model len 262144
(APIServer pid=7978) INFO 09-06 12:18:32 [speculative.py:885] Overriding draft model max model len from 262144 to 3096
(APIServer pid=7978) `Qwen2VLImageProcessorFast` is deprecated. The `Fast` suffix for image processors has been removed; use `Qwen2VLImageProcessor` instead.
(APIServer pid=7978) INFO 09-06 12:18:32 [patch_mamba_config_310.py:80] Setting attention block size to 1152 tokens to ensure that attention page size is >= mamba page size.
(APIServer pid=7978) INFO 09-06 12:18:32 [patch_mamba_config_310.py:95] Padding mamba page size by 9.09% to ensure that mamba page size and attention page size are exactly equal.
(APIServer pid=7978) INFO 09-06 12:18:32 [vllm.py:999] Asynchronous scheduling is enabled.
(APIServer pid=7978) INFO 09-06 12:18:32 [kernel.py:270] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'])
(APIServer pid=7978) WARNING 09-06 12:18:32 [vllm.py:1597] max_num_scheduled_tokens is set to 2048 based on the speculative decoding settings. This may lead to suboptimal performance. Consider increasing max_num_batched_tokens to accommodate the additional draft token slots, or decrease num_speculative_tokens or max_num_seqs.
(APIServer pid=7978) WARNING 09-06 12:18:32 [platform.py:1170] GPU-specific parameter is not supported on Ascend. parameter=disable_cascade_attn, value=True, action: resetting to False.
(APIServer pid=7978) WARNING 09-06 12:18:32 [platform.py:1228] Speculative quantization is set but Ascend automatically uses the main model's quantization method. parameter=quantization, action: resetting to None. 
(APIServer pid=7978) INFO 09-06 12:18:32 [platform.py:1380] The timeout interval of the HCCL operator is 1836s. Timeout in seconds for execute_model RPC calls in multiprocessing must be greater than 1836s, Set VLLM_EXECUTE_MODEL_TIMEOUT_SECONDS=3000
(APIServer pid=7978) WARNING 09-06 12:18:32 [ascend_config.py:654] npugraph_ex is not supported on Ascend 310P. Disabling it.
(APIServer pid=7978) INFO 09-06 12:18:32 [ascend_config.py:903] Dynamic EPLB is False
(APIServer pid=7978) INFO 09-06 12:18:32 [ascend_config.py:904] The number of redundant experts is 0
(APIServer pid=7978) INFO 09-06 12:18:32 [platform.py:577] HybriMoE is enabled: realizing requested FULL_DECODE_ONLY as FULL_AND_PIECEWISE with the MoE forward split out to eager.
(APIServer pid=7978) WARNING 09-06 12:18:32 [platform.py:270] cudagraph_capture_sizes [14, 16, 18, 20] (token counts!) do not cover the full decode range (max_num_seqs=20 x query_len=2 = 40 tokens); decode batches larger than 20 tokens (10 requests) run eagerly. Pass larger sizes (e.g. up to 40) only if the graph memory does not starve the KV cache.
(EngineCore pid=7995) WARNING 09-06 12:19:14 [__init__.py:204] min_p and logit_bias parameters won't work with speculative decoding.
(EngineCore pid=7995) WARNING 09-06 12:19:14 [utils.py:1204] The max_cudagraph_capture_size (20) is smaller than the potential max tokens required for decode (40). This may lead to suboptimal performance. Consider adjustingmax_cudagraph_capture_size or scheduler_config (max_num_batched_tokens or max_num_seqs)to ensure max_cudagraph_capture_size can accommodate the decode workload. For more details, see the issue #8240(https://github.com/vllm-project/vllm-ascend/issues/8240).
(EngineCore pid=7995) WARNING 09-06 12:19:14 [__init__.py:204] min_p and logit_bias parameters won't work with speculative decoding.
(EngineCore pid=7995) WARNING 09-06 12:21:58 [vllm.py:1023] Disabling cascade attention (not yet compatible with async speculative decoding).
(EngineCore pid=7995) INFO 09-06 12:21:58 [kernel.py:270] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'])
(EngineCore pid=7995) WARNING 09-06 12:21:58 [vllm.py:1597] max_num_scheduled_tokens is set to 2048 based on the speculative decoding settings. This may lead to suboptimal performance. Consider increasing max_num_batched_tokens to accommodate the additional draft token slots, or decrease num_speculative_tokens or max_num_seqs.
(EngineCore pid=7995) WARNING 09-06 12:21:58 [platform.py:1170] GPU-specific parameter is not supported on Ascend. parameter=disable_cascade_attn, value=True, action: resetting to False.
(EngineCore pid=7995) WARNING 09-06 12:23:00 [decorators.py:713] unable to save AOT compiled function to /root/.cache/vllm/torch_compile_cache/torch_aot_compile/6481d723a8e5e20fea66d027f00969055460a24160ecd2178dc3dea22739fdc5/rank_0_0/model: cannot pickle 'module' object
(EngineCore pid=7995) /vllm-workspace/vllm-ascend/vllm_ascend/_310p/hybrimoe/fused_moe.py:702: UserWarning: index_reduce() is in beta and the API may change at any time. (Triggered internally at /pytorch/aten/src/ATen/native/TensorAdvancedIndexing.cpp:1512.)
(EngineCore pid=7995)   aggregated.index_reduce_(0, ids, scores, "amax", include_self=False)
(EngineCore pid=7995) WARNING 09-06 12:23:00 [cache.py:235] HybriMoE: batched DMA (swap_blocks_batch) unavailable; falling back to per-tensor copies.
(EngineCore pid=7995) WARNING 09-06 12:23:00 [cache.py:460] HybriMoE: torch._foreach_copy_ unsupported for nz_slot_weights; using per-tensor copies.
.(EngineCore pid=7995) INFO 09-06 12:23:03 [monitor.py:81] Initial profiling/warmup run took 3.07 s
(EngineCore pid=7995) INFO 09-06 12:23:05 [worker_310p.py:118] Available KV cache memory: 1.56 GiB (halved for workspace)
(EngineCore pid=7995) WARNING 09-06 12:23:05 [kv_cache_utils.py:1174] Add 3 padding layers, may waste at most 10.00% KV cache memory
(EngineCore pid=7995) INFO 09-06 12:23:05 [kv_cache_utils.py:1744] GPU KV cache size: 22,016 tokens
(EngineCore pid=7995) INFO 09-06 12:23:05 [kv_cache_utils.py:1745] Maximum concurrency for 3,096 tokens per request: 7.11x
(EngineCore pid=7995) INFO 09-06 12:23:05 [worker.py:771] Free memory on device (41.91/43.18 GiB) on startup. Desired GPU memory utilization is (0.96, 41.45 GiB). Actual usage: 36.29 GiB for weights, 0.71 GiB for peak activation, 0.06 GiB for non-torch memory, 0.0 GiB for NPU graph memory. Replace gpu_memory_utilization with `--kv-cache-memory=4555088936` (4.24 GiB) to fit into requested memory, or `--kv-cache-memory=5042432000` (4.7 GiB) to fully utilize NPU free memory. Current KV cache memory: 1.56 GiB.
(EngineCore pid=7995) INFO 09-06 12:23:05 [worker_310p.py:127] Skip warm-up atb ops for 310P device.
(EngineCore pid=7995) INFO 09-06 12:23:17 [cpu_binding.py:542] [cpu_bind_mode] mode=topo_affinity rank=0 visible_npus=[5]
(EngineCore pid=7995) WARNING 09-06 12:23:17 [worker.py:783] Bind cpus failed in rank0: CPUs available in 'Cpus_allowed_list' conflict with NUMA affinity. Skip binding cpu.
(EngineCore pid=7995) INFO 09-06 12:23:17 [core.py:313] init engine (profile, create kv cache, warmup model) took 61.37 s
(EngineCore pid=7995) WARNING 09-06 12:23:18 [vllm.py:1055] Enforce eager set, disabling torch.compile and CUDAGraphs. This is equivalent to setting -cc.mode=none -cc.cudagraph_mode=none
(EngineCore pid=7995) WARNING 09-06 12:23:18 [vllm.py:1097] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore pid=7995) INFO 09-06 12:23:18 [kernel.py:270] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'])
(EngineCore pid=7995) INFO 09-06 12:23:18 [vllm.py:1273] Cudagraph is disabled under eager mode
(EngineCore pid=7995) WARNING 09-06 12:23:18 [platform.py:1170] GPU-specific parameter is not supported on Ascend. parameter=disable_cascade_attn, value=True, action: resetting to False.
(EngineCore pid=7995) INFO 09-06 12:23:18 [ascend_config.py:903] Dynamic EPLB is False
(EngineCore pid=7995) INFO 09-06 12:23:18 [ascend_config.py:904] The number of redundant experts is 0
(EngineCore pid=7995) INFO 09-06 12:23:18 [platform.py:594] HybriMoE is enabled: forcing eager mode because the hybrid CPU-NPU MoE forward contains host synchronization that cannot be graph-captured. To enable graph mode with HybriMoE, pass --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY"}'.
(EngineCore pid=7995) INFO 09-06 12:23:18 [platform.py:605] Compilation disabled, using eager mode by default
(EngineCore pid=7995) INFO 09-06 12:23:18 [platform.py:893] Set PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
(APIServer pid=7978) INFO 09-06 12:23:18 [api_server.py:579] Supported tasks: ['generate']
(APIServer pid=7978) WARNING 09-06 12:23:18 [model.py:1502] Default vLLM sampling parameters have been overridden by the model's `generation_config.json`: `{'temperature': 0.6, 'top_k': 20, 'top_p': 0.95}`. If this is not intended, please relaunch vLLM instance with `--generation-config vllm`.



(EngineCore pid=7995) INFO 09-06 12:39:55 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.076ms, decode.gmm1_launch=1.721ms, decode.miss_compact=0.493ms, decode.miss_enqueue=14.424ms, decode.miss_handling=15.269ms, decode.miss_select=0.080ms, decode.prefetch=0.001ms, decode.total=17.072ms | expert cache hit rate: 0.982
(EngineCore pid=7995) INFO 09-06 12:40:00 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.071ms, decode.gmm1_launch=1.622ms, decode.miss_compact=0.401ms, decode.miss_enqueue=10.897ms, decode.miss_handling=11.632ms, decode.miss_select=0.065ms, decode.prefetch=0.001ms, decode.total=13.330ms | expert cache hit rate: 0.982
(APIServer pid=7978) INFO 09-06 12:40:01 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 16.8 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 90.5%, Prefix cache hit rate: 0.0%
(APIServer pid=7978) INFO 09-06 12:40:01 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 8.40 tokens/s, Drafted throughput: 8.40 tokens/s, Accepted: 84 tokens, Drafted: 84 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=7995) INFO 09-06 12:40:06 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.062ms, decode.gmm1_launch=1.470ms, decode.miss_compact=0.503ms, decode.miss_enqueue=15.228ms, decode.miss_handling=16.065ms, decode.miss_select=0.081ms, decode.prefetch=0.001ms, decode.total=17.602ms | expert cache hit rate: 0.982
(APIServer pid=7978) INFO 09-06 12:40:11 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 15.4 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 90.5%, Prefix cache hit rate: 0.0%
(APIServer pid=7978) INFO 09-06 12:40:11 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 7.70 tokens/s, Drafted throughput: 7.70 tokens/s, Accepted: 77 tokens, Drafted: 77 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=7995) INFO 09-06 12:40:11 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.076ms, decode.gmm1_launch=1.724ms, decode.miss_compact=0.446ms, decode.miss_enqueue=11.933ms, decode.miss_handling=12.711ms, decode.miss_select=0.067ms, decode.prefetch=0.001ms, decode.total=14.517ms | expert cache hit rate: 0.982
(EngineCore pid=7995) INFO 09-06 12:40:18 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.069ms, decode.gmm1_launch=1.550ms, decode.miss_compact=0.492ms, decode.miss_enqueue=17.085ms, decode.miss_handling=17.911ms, decode.miss_select=0.076ms, decode.prefetch=0.001ms, decode.total=19.536ms | expert cache hit rate: 0.982
(APIServer pid=7978) INFO 09-06 12:40:21 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 15.4 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 90.5%, Prefix cache hit rate: 0.0%
(APIServer pid=7978) INFO 09-06 12:40:21 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 7.70 tokens/s, Drafted throughput: 7.70 tokens/s, Accepted: 77 tokens, Drafted: 77 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=7995) INFO 09-06 12:40:23 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.063ms, decode.gmm1_launch=1.541ms, decode.miss_compact=0.406ms, decode.miss_enqueue=12.807ms, decode.miss_handling=13.539ms, decode.miss_select=0.064ms, decode.prefetch=0.001ms, decode.total=15.149ms | expert cache hit rate: 0.982
(EngineCore pid=7995) INFO 09-06 12:40:29 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.061ms, decode.gmm1_launch=1.518ms, decode.miss_compact=0.405ms, decode.miss_enqueue=13.352ms, decode.miss_handling=14.085ms, decode.miss_select=0.068ms, decode.prefetch=0.001ms, decode.total=15.670ms | expert cache hit rate: 0.982
(APIServer pid=7978) INFO 09-06 12:40:31 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 16.8 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 93.7%, Prefix cache hit rate: 0.0%
(APIServer pid=7978) INFO 09-06 12:40:31 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 8.40 tokens/s, Drafted throughput: 8.40 tokens/s, Accepted: 84 tokens, Drafted: 84 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=7995) INFO 09-06 12:40:34 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.062ms, decode.gmm1_launch=1.536ms, decode.miss_compact=0.394ms, decode.miss_enqueue=12.379ms, decode.miss_handling=13.112ms, decode.miss_select=0.066ms, decode.prefetch=0.001ms, decode.total=14.716ms | expert cache hit rate: 0.982
(EngineCore pid=7995) INFO 09-06 12:40:39 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.062ms, decode.gmm1_launch=1.539ms, decode.miss_compact=0.383ms, decode.miss_enqueue=11.301ms, decode.miss_handling=12.008ms, decode.miss_select=0.063ms, decode.prefetch=0.001ms, decode.total=13.615ms | expert cache hit rate: 0.983
(APIServer pid=7978) INFO 09-06 12:40:41 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 18.2 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 93.7%, Prefix cache hit rate: 0.0%
(APIServer pid=7978) INFO 09-06 12:40:41 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 9.10 tokens/s, Drafted throughput: 9.10 tokens/s, Accepted: 91 tokens, Drafted: 91 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=7995) INFO 09-06 12:40:44 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.000ms, decode.d2h_sync=0.060ms, decode.gmm1_launch=1.496ms, decode.miss_compact=0.402ms, decode.miss_enqueue=10.984ms, decode.miss_handling=11.689ms, decode.miss_select=0.063ms, decode.prefetch=0.001ms, decode.total=13.250ms | expert cache hit rate: 0.983
(EngineCore pid=7995) INFO 09-06 12:40:49 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.063ms, decode.gmm1_launch=1.513ms, decode.miss_compact=0.467ms, decode.miss_enqueue=15.211ms, decode.miss_handling=15.999ms, decode.miss_select=0.074ms, decode.prefetch=0.001ms, decode.total=17.580ms | expert cache hit rate: 0.983
(APIServer pid=7978) INFO 09-06 12:40:51 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 15.4 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 93.7%, Prefix cache hit rate: 0.0%
(APIServer pid=7978) INFO 09-06 12:40:51 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 7.70 tokens/s, Drafted throughput: 7.70 tokens/s, Accepted: 77 tokens, Drafted: 77 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=7995) INFO 09-06 12:40:55 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.079ms, decode.gmm1_launch=1.710ms, decode.miss_compact=0.513ms, decode.miss_enqueue=12.413ms, decode.miss_handling=13.266ms, decode.miss_select=0.077ms, decode.prefetch=0.001ms, decode.total=15.060ms | expert cache hit rate: 0.983
(EngineCore pid=7995) INFO 09-06 12:41:00 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.068ms, decode.gmm1_launch=1.589ms, decode.miss_compact=0.434ms, decode.miss_enqueue=13.562ms, decode.miss_handling=14.322ms, decode.miss_select=0.073ms, decode.prefetch=0.001ms, decode.total=15.985ms | expert cache hit rate: 0.983
(APIServer pid=7978) INFO 09-06 12:41:01 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 16.8 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 93.7%, Prefix cache hit rate: 0.0%
(APIServer pid=7978) INFO 09-06 12:41:01 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 8.40 tokens/s, Drafted throughput: 8.40 tokens/s, Accepted: 84 tokens, Drafted: 84 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%



