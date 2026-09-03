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

 python3 -c "                                                                                                                                                    
  import json,glob                                                                                                                                              
  for f in glob.glob('/home-host/models/Qwen3.6-35B-A3B-w8a8/*quant*.json'):
      d=json.load(open(f))                                                                                                                                        
      ks=[k for k in (d.get('quant_description',d)) if 'mtp' in k]
      print(f, len(ks), ks[:5])                                                                                                                                   
  "  

