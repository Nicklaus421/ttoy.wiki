vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 192, "enable_cpu_experts": false, "prefetch_interval": 1, "prefetch_size": 4, "profile_phases": true}}'