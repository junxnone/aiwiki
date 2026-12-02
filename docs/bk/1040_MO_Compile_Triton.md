-----

| Title     | MO Compile Triton                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:44Z`                                 |
| Updated @ | `2026-12-02T11:24:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1040) |

-----

# 算子融合与 Triton

LLM 中大量算子（RMSNorm、RoPE、SwiGLU、残差加、交叉熵、采样）是**访存受限**的。**算子融合**把它们合并成一个
kernel，一次读写显存完成多步计算。**Triton** 是用 Python 写高性能 GPU kernel 的语言 / 编译器，是 LLM
自定义融合的首选工具。属于 [LM RoadMap](0858_LM_RoadMap.md)，自动编译见 [编译优化
torch.compile](1039_MO_Compile_TorchCompile.md)。

## 融合的收益

以 `y = x + silu(a) * b` 为例，未融合时：计算 `silu(a)`（读 $a$ 写临时 1）→ 乘 $b$（读临时
1、$b$，写临时 2）→ 加 $x$（读临时 2、$x$，写 $y$），共多次往返显存。融合后只**读 $a,b,x$、写 $y$**
一次：

$$ \\text{访存元素数}:\\ 8n\\ (\\text{未融合：}2+3+3)\\ \\longrightarrow\\ 4n\\
(\\text{融合：读},a,b,x\\ \\text{写},y) $$

其中：$n$ 是张量元素数；未融合的三步分别访存 2、3、3 个 $n$ 元素（读 / 写合计），融合后只剩读 3 个、写 1
个。访存量约降低一半，对访存受限的逐元素算子几乎等比例地转化为加速，见 [Roofline
与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## LLM 中的典型融合

| 融合对象                | 内容                             | 例子                                                                 |
| ------------------- | ------------------------------ | ------------------------------------------------------------------ |
| **RMSNorm（+ 残差）**   | 求平方均值、归一化、缩放、加残差一次完成           | Liger Kernel、vLLM `fused_add_rms_norm`                             |
| **RoPE**            | 旋转位置编码与 QK 投影后处理               | `fused_rope`                                                       |
| **SwiGLU / GeGLU**  | `silu(gate) * up`              | 融合激活                                                               |
| **注意力**             | $QK^\\top$、softmax、$\\times V$ | FlashAttention，见 [FlashAttention](0999_LM_Infer_FlashAttention.md) |
| **交叉熵 + logits**    | 分块计算 loss，不物化 $\[B,T,V\]$ 大张量  | Liger fused linear cross-entropy（训练省显存 60%）                        |
| **GEMM + epilogue** | 矩阵乘后接 bias / 激活 / 量化 / 反量化     | cuBLASLt epilogue、CUTLASS                                          |
| **量化反量化融合**         | W4A16 的反量化与 GEMM 融合            | Marlin、Triton dequant-GEMM                                         |
| **采样**              | softmax、Top-k / Top-p、采样       | FlashInfer sampling                                                |
| **MoE**             | 路由、排序、分组 GEMM                  | Fused MoE（Triton / CUTLASS Grouped GEMM）                           |

表中三列：融合对象、内容、例子。

## Triton 简介

Triton
以\*\*块（block）\*\*为编程单位：你描述一个"程序实例"如何处理一块数据，编译器负责内存合并、共享内存、向量化与调度，比手写
CUDA 简单得多，性能常达到手写的 80%–100%。

``` python
import torch, triton, triton.language as tl

@triton.jit
def fused_silu_mul_kernel(a_ptr, b_ptr, out_ptr, n, BLOCK: tl.constexpr):
    pid = tl.program_id(0)                                  # 当前程序实例编号
    offs = pid * BLOCK + tl.arange(0, BLOCK)                # 本块处理的元素下标
    mask = offs < n                                         # 越界保护
    a = tl.load(a_ptr + offs, mask=mask).to(tl.float32)     # 一次读入 a、b
    b = tl.load(b_ptr + offs, mask=mask).to(tl.float32)
    y = a * tl.sigmoid(a) * b                               # silu(a) * b，寄存器内完成
    tl.store(out_ptr + offs, y.to(tl.bfloat16), mask=mask)  # 一次写出

def fused_silu_mul(a, b):
    out = torch.empty_like(a); n = a.numel()
    fused_silu_mul_kernel[(triton.cdiv(n, 1024),)](a, b, out, n, BLOCK=1024)
    return out
```

关键概念：`program_id`（块索引）、`tl.arange`（块内偏移）、`tl.load/store`（带 mask
的向量化访存）、`tl.dot`（Tensor Core 矩阵乘）、`constexpr`
编译期常量、`@triton.autotune`（自动搜索块大小 / `num_warps` /
`num_stages`）。

## 开发与调优流程

1.  **先 profile 找热点**：用 `torch.profiler` / Nsight 找出占时间且访存受限的算子，见 [GPU
    利用率分析](0998_LM_Infer_GPUUtilization.md)；
2.  **参考已有实现**：Liger-Kernel、FlashInfer、vLLM / SGLang 内置 Triton
    kernel、`unsloth` kernel，再自行定制；
3.  **正确性**：与 PyTorch
    参考实现逐元素比较（`torch.testing.assert_close`），覆盖不同形状、dtype、边界；
4.  **性能**：用 `triton.testing.do_bench` /
    `perf_report`，目标是接近**带宽上限**（访存受限）或
    **Tensor Core 峰值**（GEMM）；
5.  **autotune**：搜索 `BLOCK_*`、`num_warps`、`num_stages`；
6.  **集成**：用 `torch.library.custom_op` 注册，使其可被 `torch.compile` 捕获；
7.  **反向（训练）**：需要手写反向 kernel 或使用 `autograd.Function`。

## 与其他方案对比

| 方案                               | 难度     | 性能上限   | 说明                                 |
| -------------------------------- | ------ | ------ | ---------------------------------- |
| `torch.compile`（Inductor 自动融合）   | **最低** | 良好     | 逐元素 / 归约融合很好；注意力 / GEMM 模板有限       |
| **Triton**                       | 中      | 很高     | 灵活，易迭代，跨 NVIDIA / AMD / Intel      |
| **CUTLASS / CuTe（C++）**          | 高      | **最高** | 极致 GEMM / 注意力（FlashAttention-3 使用） |
| 手写 CUDA                          | 最高     | 最高     | 完全控制                               |
| **ThunderKittens、TileLang、Mojo** | 中      | 高      | 新兴 tile 级 DSL                      |

表中四列：方案、难度、性能上限、说明。

## 实践建议

  - **先靠框架**：`torch.compile`、FlashAttention、Liger-Kernel
    已覆盖大部分收益，再考虑自定义；
  - 只为**确认的热点**写 kernel，避免过度工程；
  - 注意**数值**：融合改变累加顺序、需用 FP32 累加（如 softmax / 归一化统计量）；
  - **跨硬件**：Triton 支持 AMD / Intel XPU，但最优配置因硬件而异；
  - 维护成本：随 PyTorch / Triton / 硬件升级需要回归测试；
  - 训练场景可直接 `pip install liger-kernel`，一行替换 HF 模型中的 RMSNorm / RoPE /
    SwiGLU / 交叉熵：

<!-- end list -->

``` python
from liger_kernel.transformers import apply_liger_kernel_to_llama
apply_liger_kernel_to_llama()           # 在加载 LLaMA 模型前调用，融合 kernel 自动生效
```

## Reference

  - [Triton
    官方教程](https://triton-lang.org/main/getting-started/tutorials/index.html)
  - [Triton
    论文](https://www.eecs.harvard.edu/~htk/publication/2019-mapl-tillet-kung-cox.pdf)
  - [Liger Kernel](https://github.com/linkedin/Liger-Kernel)
  - [FlashInfer](https://github.com/flashinfer-ai/flashinfer)
  - [CUTLASS](https://github.com/NVIDIA/cutlass)
  - [GPU MODE 资源](https://github.com/gpu-mode/resource-stream)
