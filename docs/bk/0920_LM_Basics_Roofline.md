-----

| Title     | LM Basics Roofline                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:27:13Z`                                |
| Updated @ | `2026-12-02T10:27:13Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/920) |

-----

# HBM 带宽与 Roofline

一段计算的速度到底受**算力**限制还是**显存带宽**限制？**Roofline 模型**用一张图回答这个问题，是分析大模型训练 /
推理性能的基本工具。属于 [LM RoadMap](0858_LM_RoadMap.md)，前置见 [GPU
显存与算力基础](0917_LM_Basics_GPUBasics.md)，应用见 [Roofline
与访存瓶颈](0985_LM_Infer_MemoryBound.md)。

## HBM 简介

**HBM**（High Bandwidth Memory，高带宽内存）把多层 DRAM 芯片**3D 堆叠**，通过超宽接口（数千位）与
GPU 封装在同一基板上，带宽远高于传统 GDDR：

| 类型             | 典型带宽         | 代表              |
| -------------- | ------------ | --------------- |
| GDDR6 / GDDR6X | 0.5–1 TB/s   | RTX 3090 / 4090 |
| HBM2e          | 1.6–2.0 TB/s | A100            |
| HBM3           | 约 3.35 TB/s  | H100            |
| HBM3e          | 4.8–8 TB/s   | H200、B200       |
| DDR5（双通道）      | 约 0.08 TB/s  | 普通 PC / 服务器 CPU |

表中三列：类型、典型带宽、代表。HBM 贵、容量增长受工艺限制，所以**显存带宽与容量常是大模型推理的第一瓶颈**。

## Roofline 模型

**算术强度**（Arithmetic Intensity，AI）：每从显存读写 1 字节所做的浮点运算数：

$$ I=\\frac{\\text{FLOPs}}{\\text{Bytes moved}}\\quad(\\text{FLOP/Byte})
$$

其中：分子是该操作的总运算量；分母是它与显存交换的总字节数。可达性能：

$$ P=\\min\\big(P\_{\\text{peak}},\\ I\\times B\_{\\text{mem}}\\big) $$

其中：$P\_{\\text{peak}}$ 是峰值算力（FLOPS）；$B\_{\\text{mem}}$
是显存带宽（B/s）；$I\\times B\_{\\text{mem}}$
是"带宽屋顶"。两条线的交点称**脊点（ridge point）**：

$$ I\_{\\text{ridge}}=\\frac{P\_{\\text{peak}}}{B\_{\\text{mem}}} $$

其中：以 H100 为例，$990\\ \\text{TFLOPS}/3.35\\ \\text{TB/s}\\approx 295$
FLOP/Byte。

``` mermaid
flowchart LR
    A["算术强度 I 低于脊点<br/>带宽受限 memory-bound<br/>性能 = I × 带宽"] --> R(("脊点 ≈ 295 FLOP/B (H100 BF16)")) --> B["算术强度 I 高于脊点<br/>算力受限 compute-bound<br/>性能 = 峰值算力"]
```

图中：横轴是算术强度，左侧斜线部分性能随 $I$ 线性提升（带宽受限），右侧水平线是算力天花板。**要优化先判断自己在脊点的哪一侧**。

## 大模型各阶段的位置

**矩阵乘 $C\_{m\\times n}=A\_{m\\times k}B\_{k\\times n}$**，FP16 / BF16（2
字节）：

$$ \\text{FLOPs}=2mnk,\\qquad \\text{Bytes}\\approx 2(mk+kn+mn)\\
\\Rightarrow\\ I\\approx\\frac{mnk}{mk+kn+mn} $$

其中：$m$ 是 token 数（批 × 序列）；$k,n$ 是权重的两个维度。当 $m$ 远小于 $k,n$ 时 $I\\approx m$：

| 阶段                        | 有效 $m$     | 算术强度       | 状态                            |
| ------------------------- | ---------- | ---------- | ----------------------------- |
| **Prefill / 训练**          | 成千上万 token | 数百–数千      | **算力受限**（接近峰值）                |
| **Decode，批大小 1**          | 1          | 约 1 FLOP/B | **严重带宽受限**，利用率 \< 1%          |
| **Decode，批大小 $B$**        | $B$        | 约 $B$      | 批越大越接近脊点；需要 $B\\sim$ 数百才能吃满算力 |
| 逐元素算子（RMSNorm、激活、softmax） | —          | 小于 1       | 带宽受限，需要融合                     |
| 注意力（Decode，对 KV Cache）    | 1          | 约 1        | 带宽受限，与 KV 大小成正比               |

表中四列：阶段、有效 $m$、算术强度、状态。

## Decode 速度上界

Decode 每步要读取全部权重（外加 KV Cache），所以：

$$ \\text{tokens/s}\\le
\\frac{B\_{\\text{mem}}}{M\_{\\text{weights}}+M\_{KV}}\\times
B\_{\\text{batch}} $$

其中：$B\_{\\text{mem}}$ 是显存带宽；$M\_{\\text{weights}}$ 是权重字节；$M\_{KV}$
是每步读取的 KV 字节；$B\_{\\text{batch}}$
是批大小（权重读一次服务整批）。例：H100（3.35
TB/s）单请求跑 8B BF16（16 GB）：$\\le 3350/16\\approx 210$
tokens/s；INT4（4 GB）：$\\le 840$ tokens/s。**这就是量化让 Decode 变快的真正原因**，见
[量化](0312_MO_Quantization.md)。

## 提升性能的方向

| 位置   | 策略                                                                                                                        |
| ---- | ------------------------------------------------------------------------------------------------------------------------- |
| 带宽受限 | 减少数据量：**量化权重 / KV**、GQA/MLA 缩小 KV；**提高批大小**（连续批处理）摊薄权重读取；**算子融合**减少中间结果往返 HBM；FlashAttention 分块留在 SRAM；投机解码用一次读取验证多 token |
| 算力受限 | 使用 Tensor Core 低精度（FP8）、提高 MFU、减少冗余计算（Prefill 前缀缓存）                                                                       |
| 均衡   | 批大小调到接近脊点；Prefill 与 Decode 分离部署，见 [Prefill Decode 分离](0992_LM_Infer_Disaggregation.md)                                    |

表中两列：位置、策略。

## 实测与分析

``` bash
ncu --set full ./app                          # Nsight Compute：看 DRAM 吞吐 / SM 利用率 / Roofline 图
nsys profile python infer.py                  # Nsight Systems：时间线
nvidia-smi dmon -s u                          # 简单看 sm / mem 利用
```

``` python
# 估算：测显存带宽（复制 1GB 数据）
import torch, time
x = torch.empty(1 << 28, dtype=torch.float32, device="cuda")      # 1 GB
y = torch.empty_like(x)
torch.cuda.synchronize(); t = time.time()
for _ in range(20): y.copy_(x)
torch.cuda.synchronize(); dt = (time.time() - t) / 20
print(f"{2 * x.numel() * 4 / dt / 1e9:.0f} GB/s")                  # 读 + 写，对比规格表带宽
```

## 常见误区

1.  "GPU 利用率 100% 就是跑满"：`nvidia-smi` 的 util 只表示有 kernel 在运行；
2.  "换更强算力卡 Decode 就更快"：Decode 看**带宽**，H100 与 H200 算力相同但 H200 带宽高
    43%，Decode 提升明显；
3.  "增大批大小总是更好"：达到脊点后受算力限制，再增大只增加延迟，且 KV Cache 占用增长；
4.  忽略 **CPU 与启动开销**：小模型小批量时瓶颈在 kernel 启动，用 CUDA Graph。

## Reference

  - [Roofline: An Insightful Visual Performance
    Model](https://people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf)
  - [Making Deep Learning Go Brrrr From First
    Principles](https://horace.io/brrr_intro.html)
  - [LLM Inference Performance
    Engineering](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices)
  - [FlashAttention](https://arxiv.org/abs/2205.14135)
