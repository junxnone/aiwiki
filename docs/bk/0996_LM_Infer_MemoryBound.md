-----

| Title     | LM Infer MemoryBound                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:08:27Z`                                |
| Updated @ | `2026-12-02T11:08:27Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/996) |

-----

# Roofline 与访存瓶颈

要判断一个算子或一个推理阶段"到底受算力还是带宽限制"，最直观的工具是 **Roofline 模型**。它解释了为什么 LLM 的 Decode
慢、为什么要量化和批处理。属于 [LM RoadMap](0858_LM_RoadMap.md)，阶段特性见 [Prefill 与
Decode](0993_LM_Infer_PrefillDecode.md)。

## 算术强度

$$ I=\\frac{\\text{FLOPs}}{\\text{访问的内存字节数}}\\quad\[\\text{FLOP/Byte}\]
$$

其中：$I$ 是**算术强度**——每搬运 1 字节数据能做多少次浮点运算。硬件有两个上限：峰值算力
$P\_{\\text{peak}}$（FLOP/s）与显存带宽 $\\text{BW}$（Byte/s）。可达性能：

$$ P=\\min\\big(P\_{\\text{peak}},\\ I\\cdot \\text{BW}\\big) $$

其中：当 $I\\cdot\\text{BW}\<P\_{\\text{peak}}$ 时受**带宽限制（memory-bound）**，当
$I$ 足够大时受**算力限制（compute-bound）**。两者交点称**脊点（ridge point）**：

$$ I^{\*}=\\frac{P\_{\\text{peak}}}{\\text{BW}} $$

其中：$I^{\*}$ 是脊点强度，算术强度高于它的算子才能吃满算力。

``` mermaid
flowchart LR
    A["算术强度 I 低"] --> B["带宽受限区：性能 = I × BW（斜线）"]
    C["算术强度 I 高（≥ I*）"] --> D["算力受限区：性能 = P_peak（平顶）"]
```

图中：Roofline 由一条斜线（带宽屋顶）和一条水平线（算力屋顶）组成，算子落在哪一段就受哪个资源限制。

## 常见 GPU 的脊点

| GPU       | BF16 稠密算力             | 显存带宽      | 脊点 $I^{\*}$（FLOP/Byte） |
| --------- | --------------------- | --------- | ---------------------- |
| A100 80GB | 312 TFLOPS            | 2.0 TB/s  | 约 156                  |
| H100 SXM  | 989 TFLOPS            | 3.35 TB/s | 约 295                  |
| H200      | 989 TFLOPS            | 4.8 TB/s  | 约 206                  |
| B200      | 约 2250 TFLOPS         | 约 8 TB/s  | 约 280                  |
| RTX 4090  | 约 165 TFLOPS（BF16 稠密） | 1.0 TB/s  | 约 165                  |

表中四列：GPU、BF16 稠密算力、显存带宽、脊点。数字为量级参考。

## LLM 算子的算术强度

### Decode 阶段的线性层（矩阵 × 向量）

权重 $W\\in\\mathbb{R}^{d\\times d}$，输入批大小为 $B$。FLOPs $=2Bd^2$，读权重字节
$=2d^2$（BF16）：

$$ I\\approx\\frac{2Bd^2}{2d^2}=B\\ \\ \[\\text{FLOP/Byte}\] $$

其中：忽略激活的读写；$B=1$ 时 $I\\approx1$，远低于脊点 \~300，**严重受带宽限制**；要吃满 H100 需批
$B\\gtrsim300$。**这就是 Decode 需要大批、需要量化（减少字节）的原因。**

### Prefill 阶段

处理 $n$ 个 token 等价于 $B=n$：$I\\approx n$，提示长度几百以上即进入算力受限区。

### 注意力（Decode）

读整个 KV Cache（每 token $\\sim 2,n\_{\\text{kv}}d\_h$ 字节 / 层），每个 KV 元素只做约 2
次运算 → $I\\approx 1$（MHA）～ $G$（GQA，$G$ 为分组倍数），**始终受带宽限制**；因此 **GQA / MLA
/ KV 量化**对长上下文 Decode 至关重要，见 [KV Cache
压缩](1028_MO_Quantization_LLM_KVCompression.md)。

## 对优化的指导

| 方向                            | 作用于 Roofline 的哪里                                               |
| ----------------------------- | -------------------------------------------------------------- |
| **批处理 / Continuous Batching** | 提高 $I$（摊薄权重读取），沿斜线上移，见 [批处理与吞吐](0997_LM_Infer_Batching.md)     |
| **权重量化（INT4 / FP8）**          | 减少字节，等效提高 $I$ 并降低读取时间                                          |
| **KV 量化 / GQA / MLA**         | 降低注意力阶段访存                                                      |
| **算子融合 / FlashAttention**     | 减少中间结果往返显存，见 [FlashAttention](0999_LM_Infer_FlashAttention.md) |
| **投机解码**                      | 一次读权重验证多个 token，提高有效 $I$                                       |
| **更高带宽硬件（HBM3e）**             | 抬高带宽屋顶斜率                                                       |
| **更多 Tensor Core 算力**         | 只对 compute-bound（Prefill）有益                                    |

表中两列：方向、作用于 Roofline 的哪里。

## 如何实际测量

  - **Nsight Compute** 的 Roofline 图直接显示 kernel 位置；
  - `dram__throughput` 与 `sm__throughput` 的占比判断主要瓶颈；
  - 估算理论上限：TPOT 下限 ≈ 权重字节 ÷ 带宽，与实测对比，差距即优化空间，见 [GPU
    利用率分析](0998_LM_Infer_GPUUtilization.md)。

## Reference

  - [Roofline: An Insightful Visual Performance
    Model](https://people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf)
  - [LLM Inference Unveiled: Survey and Roofline Model
    Insights](https://arxiv.org/abs/2402.16363)
  - [Making Deep Learning Go Brrrr From First
    Principles](https://horace.io/brrr_intro.html)
  - [Transformer Inference
    Arithmetic](https://kipp.ly/transformer-inference-arithmetic/)
