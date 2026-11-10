VLLM_ASCEND_SPARSE_PREFIX_CACHE_NUM_CHECKPOINTS=64
VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=hist_exp_decay
VLLM_ASCEND_SPARSE_PREFIX_CACHE_WARMUP_REQUESTS=13
(APIServer pid=78021) WARNING 11-10 09:09:41 [envs.py:2088] Unknown vLLM environment variable detected: VLLM_ASCEND_SPARSE_PREFIX_CACHE_NUM_CHECKPOINTS
(APIServer pid=78021) WARNING 11-10 09:09:41 [envs.py:2088] Unknown vLLM environment variable detected: VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED
(APIServer pid=78021) WARNING 11-10 09:09:41 [envs.py:2088] Unknown vLLM environment variable detected: VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY
(APIServer pid=78021) WARNING 11-10 09:09:41 [envs.py:2088] Unknown vLLM environment variable detected: VLLM_ASCEND_SPARSE_PREFIX_CACHE_WARMUP_REQUESTS

(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321] Compiling model again due to a load failure from /root/.cache/vllm/torch_compile_cache/torch_aot_compile/b21d73b6ec1e272d384219a1c77e701c39af075661f3fb12fe1cec489d1318bc/rank_2_0/model, reason: While executing %triton_kernel_wrapper_mutation : [num_users=0] = call_function[target=torch.ops.higher_order.triton_kernel_wrapper_mutation](args = (), kwargs = {kernel_idx: 0, constant_args_idx: 0, grid: [(%floordiv, 1, 1)], tma_descriptor_metadata: {}, kwargs: {X: %reshape_3, Y: %empty_like_1, W: %contiguous_2, Z: %reshape_4, Rstd: %empty, M: %mul}})
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321] Original traceback:
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen3_next.py", line 528, in forward
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     hidden_states, residual = layer(
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/vllm-workspace/vllm-ascend/vllm_ascend/patch/worker/patch_qwen3_5.py", line 115, in forward
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     self.linear_attn(
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/gdn.py", line 141, in forward
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     core_attn_out = self.norm(core_attn_out, z)
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/vllm-workspace/vllm/vllm/model_executor/custom_op.py", line 136, in forward
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     return self._forward_method(*args, **kwargs)
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/layernorm.py", line 201, in forward_oot
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     return LayerNormFn.apply(x, self.weight, self.bias, z, self.eps, self.group_size, self.norm_before_gate, True)
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/layernorm.py", line 143, in forward
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     y, mean, rstd = layer_norm_fwd_npu(
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/vllm-workspace/vllm-ascend/vllm_ascend/ops/triton/layernorm_gated.py", line 148, in layer_norm_fwd_npu
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     _layer_norm_fwd_1pass_kernel_npu[grid](
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/triton/runtime/jit.py", line 333, in <lambda>
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     return lambda *args, **kwargs: self.run(grid=grid, warmup=False, *args, **kwargs)
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/triton/runtime/autotuner.py", line 386, in run
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     return self.fn.run(*args, **kwargs)
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]   File "/usr/local/python3.12.13/lib/python3.12/site-packages/triton/runtime/autotuner.py", line 386, in run
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321]     return self.fn.run(*args, **kwargs)
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321] 
(Worker_TP2 pid=78102) WARNING 11-10 09:11:32 [decorators.py:321] Use tlparse to see full graph. (https://github.com/pytorch/tlparse?tab=readme-ov-file#tlparse-parse-structured-pt2-logs)
(Worker_TP3 pid=78103) WARNING 11-10 09:11:32 [decorators.py:321] Compiling model again due to a load failure from /root/.cache/vllm/torch_compile_cache/torch_aot_compile/b21d73b6ec1e272d384219a1c77e701c39af075661f3fb12fe1cec489d1318bc/rank_3_0/model, reason: While executing %triton_kernel_wrapper_mutation : [num_users=0] = call_function[target=torch.ops.higher_order.triton_kernel_wrapper_mutation](args = (), kwargs = {kernel_idx: 0, constant_args_idx: 0, grid: [(%floordiv, 1, 1)], tma_descriptor_metadata: {}, kwargs: {X: %reshape_3, Y: %empty_like_1, W: %contiguous_2, Z: %reshape_4, Rstd: %empty, M: %mul}})