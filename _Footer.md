运行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 8}}'

日志输出：
HybriMoE cost model: {"cpu_coef": 1.3117858386054766, "cpu_startup": 0.23657950240306036, "npu_coef": 0.0019609836525604375, "npu_per_expert": 0.42750028374253723, "move_const": 0.8514989167451859}

HybriMoE CPU expert executor: 16 workers x 6 threads, hidden=2048, max_tokens=32

HybriMoE initialized: 40 MoE layers, 256 experts/layer, 68 NPU slots/layerNPU expert cache total: 8.00 GiB