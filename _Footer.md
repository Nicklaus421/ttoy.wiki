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

(EngineCore pid=46299) INFO 09-02 09:37:24 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.000ms, decode.d2h_sync=0.062ms, decode.gmm1_launch=1.299ms, decode.miss_handling=0.943ms, decode.prefetch=0.001ms, decode.total=2.310ms | expert cache hit rate: 0.997
(EngineCore pid=46299) INFO 09-02 09:37:26 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.000ms, decode.d2h_sync=0.065ms, decode.gmm1_launch=1.355ms, decode.miss_handling=0.533ms, decode.prefetch=0.001ms, decode.total=1.958ms | expert cache hit rate: 0.997
(EngineCore pid=46299) INFO 09-02 09:37:28 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.000ms, decode.d2h_sync=0.067ms, decode.gmm1_launch=1.363ms, decode.miss_handling=0.981ms, decode.prefetch=0.001ms, decode.total=2.416ms | expert cache hit rate: 0.997
(EngineCore pid=46299) INFO 09-02 09:37:30 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.000ms, decode.d2h_sync=0.065ms, decode.gmm1_launch=1.322ms, decode.miss_handling=1.042ms, decode.prefetch=0.001ms, decode.total=2.434ms | expert cache hit rate: 0.997
(EngineCore pid=46299) INFO 09-02 09:37:32 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.001ms, decode.d2h_sync=0.064ms, decode.gmm1_launch=1.301ms, decode.miss_handling=1.530ms, decode.prefetch=0.001ms, decode.total=2.901ms | expert cache hit rate: 0.997
(APIServer pid=46282) INFO 09-02 09:37:32 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 12.8 tokens/s, Running: 2 reqs, Waiting: 18 reqs, GPU KV cache usage: 73.9%, Prefix cache hit rate: 0.0%
(APIServer pid=46282) INFO 09-02 09:37:32 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 6.40 tokens/s, Drafted throughput: 6.40 tokens/s, Accepted: 64 tokens, Drafted: 64 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%


