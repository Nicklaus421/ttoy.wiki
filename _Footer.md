vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 192, "enable_cpu_experts": false, "prefetch_interval": 1, "prefetch_size": 4, "profile_phases": true}}'

==========================================
  模型推理时延测试
  模型: Qwen3-5
  总请求: 20 (预热: 5)
  并发: 1
==========================================
预热中...
..... 完成

开始测试...
进度: [#                   ] 1/20hybrimoe-test-latency.sh: line 64: {"id":"cmpl-8c9dfd471a1f65c7","object":"text_completion","created":1787774678,"model":"Qwen3-5","choices":[{"index":0,"text":"\n\n<think>\n\n</think>\n\n晨光微露，微风轻拂，万物苏醒。在这静谧时刻，心怀希望，步履坚定，迎接崭新的一天，书写属于自己的精彩篇章。","logprobs":null,"finish_reason":"stop","stop_reason":248044,"token_ids":null,"prompt_logprobs":null,"prompt_token_ids":null,"routed_experts":null}],"service_tier":null,"system_fingerprint":"vllm-0.23.0-53e7e3c3","usage":{"prompt_tokens":12,"total_tokens":48,"completion_tokens":36,"prompt_tokens_details":null},"kv_transfer_params":null}
11426: syntax error: operand expected (error token is "{"id":"cmpl-8c9dfd471a1f65c7","object":"text_completion","created":1787774678,"model":"Qwen3-5","choices":[{"index":0,"text":"\n\n<think>\n\n</think>\n\n晨光微露，微风轻拂，万物苏醒。在这静谧时刻，心怀希望，步履坚定，迎接崭新的一天，书写属于自己的精彩篇章。","logprobs":null,"finish_reason":"stop","stop_reason":248044,"token_ids":null,"prompt_logprobs":null,"prompt_token_ids":null,"routed_experts":null}],"service_tier":null,"system_fingerprint":"vllm-0.23.0-53e7e3c3","usage":{"prompt_tokens":12,"total_tokens":48,"completion_tokens":36,"prompt_tokens_details":null},"kv_transfer_params":null}
11426")


==========================================
测试结果
==========================================
总请求数: 20
平均时延: 0 ms
最小时延: 999999 ms
最大时延: 0 ms
P50:  ms
P90:  ms
P99:  ms
==========================================