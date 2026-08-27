import time

import torch
import torch_npu  # noqa: F401

ACL_FORMAT_FRACTAL_NZ = 29
H, I = 2048, 512  # 与本模型一致: hidden=2048, moe_intermediate=512
TOPK = 8
ITERS = 50


def bench(fn, iters=ITERS):
    fn()  # warmup
    torch.npu.synchronize()
    t0 = time.perf_counter()
    for _ in range(iters):
        fn()
    torch.npu.synchronize()
    return (time.perf_counter() - t0) / iters * 1000.0


def main():
    torch.npu.set_device(0)
    print(f"dims: H={H} I={I} top_k={TOPK}")
    print(f"{'S':>4} | {'GMM-ND':>8} | {'GMM-NZ':>8} | {'routing':>8} | (ms/op)")
    for s in [8, 34, 68, 128, 256]:
        w13 = torch.randint(-8, 8, (s, 2 * I, H), dtype=torch.int8).npu()
        w2 = torch.randint(-8, 8, (s, H, I), dtype=torch.int8).npu()
        w13_nz = torch_npu.npu_format_cast(w13, ACL_FORMAT_FRACTAL_NZ)
        w2_nz = torch_npu.npu_format_cast(w2, ACL_FORMAT_FRACTAL_NZ)
        s13 = torch.rand(s, 2 * I, dtype=torch.float32).npu()
        s2 = torch.rand(s, H, dtype=torch.float32).npu()
        x = torch.randn(1, H, dtype=torch.float16).npu()
        # 全部 token 落在专家 0（decode 典型稀疏分布）
        gl = torch.tensor([1] + [0] * (s - 1), dtype=torch.int64).cumsum(0).npu()

        def gmm_nd():
            h = torch_npu.npu_quant_grouped_matmul_dequant(
                x=x, quantized_weight=w13, weight_scale=s13, group_list=gl, quant_mode="pertoken"
            )
            h = torch_npu.npu_swiglu(h)
            torch_npu.npu_quant_grouped_matmul_dequant(
                x=h, quantized_weight=w2, weight_scale=s2, group_list=gl, quant_mode="pertoken"
            )

        def gmm_nz():
            h = torch_npu.npu_quant_grouped_matmul_dequant(
                x=x, quantized_weight=w13_nz, weight_scale=s13, group_list=gl, quant_mode="pertoken"
            )
            h = torch_npu.npu_swiglu(h)
            torch_npu.npu_quant_grouped_matmul_dequant(
                x=h, quantized_weight=w2_nz, weight_scale=s2, group_list=gl, quant_mode="pertoken"
            )

        ids = torch.zeros(1, TOPK, dtype=torch.int32).npu()

        def routing():
            torch_npu.npu_moe_init_routing_v2(
                x, ids, active_num=TOPK, expert_num=s, drop_pad_mode=0,
                active_expert_range=[0, s], quant_mode=-1, row_idx_type=0,
            )

        t_nd = bench(gmm_nd)
        t_nz = bench(gmm_nz)
        t_rt = bench(routing)
        print(f"{s:>4} | {t_nd:8.3f} | {t_nz:8.3f} | {t_rt:8.3f}")
        del w13, w2, w13_nz, w2_nz
        torch.npu.empty_cache()

    # H2D 传输基准: 单专家 (w13+w2 int8)
    print("\nH2D per-expert transfer (3.2MB int8):")
    w13_h = torch.randint(-8, 8, (2 * I, H), dtype=torch.int8)
    w2_h = torch.randint(-8, 8, (H, I), dtype=torch.int8)
    w13_d = torch.empty_like(w13_h, device="npu")
    w2_d = torch.empty_like(w2_h, device="npu")
    for label, src13, src2 in [
        ("pageable", w13_h, w2_h),
        ("pinned  ", w13_h.pin_memory(), w2_h.pin_memory()),
    ]:
        t = bench(lambda: (w13_d.copy_(src13, non_blocking=True), w2_d.copy_(src2, non_blocking=True), torch.npu.synchronize()))
        print(f"  {label}: {t:.3f} ms/expert -> {3.2 / t:.1f} GB/s")

    # NZ cast 成本（单专家）
    t = bench(lambda: torch_npu.npu_format_cast(w13_h.npu(), ACL_FORMAT_FRACTAL_NZ), iters=20)
    print(f"  NZ cast (incl H2D): {t:.3f} ms/expert")


if __name__ == "__main__":
    main()