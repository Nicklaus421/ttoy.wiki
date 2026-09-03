hybriMoE+MTP执行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20  --max-model-len 3096 \
--speculative-config '{"method": "qwen3_5_mtp", "num_speculative_tokens": 1, "enforce_eager": true, "disable_padded_drafter_batch": false}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 240, "enable_cpu_experts": false, "prefetch_size": 0, "profile_phases": true}}'

基线eager模式命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20 --max-model-len 3096 --trust-remote-code \
--enforce-eager
实际系统并发数	TTFT	TPOT(ms)	OTT	 总时间Duration字段（ms）
19.32	235306	1263.7	10.5	2296902.8
18.3	526359	1757.6	5.9	    4025811.5

ais_bench --mode perf --models vllm_api_stream_chat --custom-dataset-data-type qa --custom-dataset-path /home-host/z00925877/nvc-26B-dataset/en_2k.jsonl --num-prompt 60 --debug

(APIServer pid=47434) INFO 09-02 12:40:19 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.2 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 98.4%, Prefix cache hit rate: 0.0%
(APIServer pid=47434) INFO 09-02 12:40:19 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.60 tokens/s, Drafted throughput: 0.60 tokens/s, Accepted: 6 tokens, Drafted: 6 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=47434) INFO 09-02 12:40:29 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 2.4 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 98.4%, Prefix cache hit rate: 0.0%
(APIServer pid=47434) INFO 09-02 12:40:29 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 1.20 tokens/s, Drafted throughput: 1.20 tokens/s, Accepted: 12 tokens, Drafted: 12 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(EngineCore pid=47451) INFO 09-02 12:40:29 [runtime.py:64] HybriMoE phase timings (avg over 256 layer calls): decode.cpu_wait_combine=0.000ms, decode.d2h_sync=0.033ms, decode.gmm1_launch=0.819ms, decode.miss_handling=15.930ms, decode.prefetch=0.000ms, decode.total=16.786ms, stream.d2h_sync=20.330ms, stream.sched=0.315ms, stream.total=62.895ms, stream.wave_host=61.279ms, stream.wave_npu=1.295ms | expert cache hit rate: 0.980
(APIServer pid=47434) INFO 09-02 12:40:39 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 2.4 tokens/s, Running: 7 reqs, Waiting: 13 reqs, GPU KV cache usage: 98.4%, Prefix cache hit rate: 0.0%
(APIServer pid=47434) INFO 09-02 12:40:39 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 1.20 tokens/s, Drafted throughput: 1.20 tokens/s, Accepted: 12 tokens, Drafted: 12 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%
(APIServer pid=47434) INFO 09-02 12:40:49 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 1.2 tokens/s, Running: 6 reqs, Waiting: 14 reqs, GPU KV cache usage: 85.5%, Prefix cache hit rate: 0.0%
(APIServer pid=47434) INFO 09-02 12:40:49 [metrics.py:101] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.60 tokens/s, Drafted throughput: 0.60 tokens/s, Accepted: 6 tokens, Drafted: 6 tokens, Per-position acceptance rate: 1.000, Avg Draft acceptance rate: 100.0%



