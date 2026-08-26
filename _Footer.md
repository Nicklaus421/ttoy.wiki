运行命令：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 8}}'

日志输出：
HybriMoE cost model: {"cpu_coef": 1.3117858386054766, "cpu_startup": 0.23657950240306036, "npu_coef": 0.0019609836525604375, "npu_per_expert": 0.42750028374253723, "move_const": 0.8514989167451859}

HybriMoE CPU expert executor: 16 workers x 6 threads, hidden=2048, max_tokens=32

HybriMoE initialized: 40 MoE layers, 256 experts/layer, 68 NPU slots/layerNPU expert cache total: 8.00 GiB

我采用如下指令拉起hybirdMoE:
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_budget_gb": 8}}'
然后采用如下指令拉起基线：
vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 127.0.0.1 --port 8090 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096
发现2者性能差异如下：
基线： 单卡310p 显存 41441MB，吞吐 5 tokens/s，prompt测试50 token输出时延为2490 ms。
hybirdMoE: 单卡310p显存40998，吞吐 1 token/s，prompt测试50 token输出时延为24237 ms.
目前发现：hybirdMoE显存可以降低443MB,  但是推理性能与基线相差近10倍。这不是一个量级，请你彻底分析推理瓶颈和并全面代码，使得推理性能获得加速，改进推理性能。

先说"显存只降 443MB"的误解

  两个进程都设了 gpu_memory_utilization=0.96——KV cache 会自动吃满剩余空间，所以 npu-smi 读数都会贴近 41GB。HybriMoE 的真实收益是"同样显存下 KV
  容量更大/上下文更长/并发更高"，不是读数下降。要看真实差异：去掉该参数或对比加载完成时刻的 KV block 数量。