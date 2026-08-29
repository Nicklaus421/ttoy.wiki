vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 --dtype float16 --host 0.0.0.0 --port 8099 --served-model-name Qwen3-5 --language-model-only --gpu_memory_utilization 0.96 --max_num_seqs 18 --max-model-len 3096 --additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 208, "enable_cpu_experts": false,  "prefetch_size": 0, "profile_phases": true}}'
<img width="1138" height="588" alt="image" src="https://github.com/user-attachments/assets/ddc48c54-128d-4fad-8880-0b20a347776b" />

第1次请求时延：10927
第2次请求时延：8908
第3次请求时延：11700
第4次请求时延：10356
第5次请求时延：11413
第6次请求时延：10011
第7次请求时延：9679
第8次请求时延：12005
第9次请求时延：8668
第10次请求时延：10850
第11次请求时延：12271
第12次请求时延：9085
第13次请求时延：8733
第14次请求时延：12217
第15次请求时延：11031
第16次请求时延：8407
第17次请求时延：11421
第18次请求时延：10015
第19次请求时延：8713
第20次请求时延：8896