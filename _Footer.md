vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --host 0.0.0.0 --port 8090 \
--served-model-name Qwen3-5 --trust-remote-code --max_num_seqs 20 --max-model-len 3096 \
--gpu_memory_utilization 0.96 --mamba-ssm-cache-dtype float16 --dtype float16 --language-model-only  \
--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[14,16,18,20]}'

vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 20  --max-model-len 3096 \
--speculative-config '{"method": "qwen3_5_mtp", "num_speculative_tokens": 1, "enforce_eager": true, "disable_padded_drafter_batch": false}' \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 208, "enable_cpu_experts": false, "prefetch_size": 0, "profile_phases": true}}'

ais_bench --mode perf --models vllm_api_stream_chat --custom-dataset-data-type qa --custom-dataset-path /home-host/z00925877/nvc-26B-dataset/en_2k.jsonl --num-prompt 60 --debug

最大并发数    实际系统并发数	TTFT	TPOT(ms)	OTT	总时间Duration字段（ms）
20           18.4439	      29043	343.4	       44.428	 540200.2888
20           18.2957	     710443.5	2558.5	       4.2271	 5677653.548