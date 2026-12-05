-----

| Title     | ML Tasks TimeSeries Deep RoPE                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:48:56Z`                                 |
| Updated @ | `2026-12-05T04:48:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1469) |

-----

# RoPE 与相对位置编码

时序 Transformer 需要位置信息，但时序里重要的常常是**相对距离**（"间隔 24
步"）而不是绝对序号。**相对位置编码**直接把"两个位置的差"引入注意力，**RoPE（旋转位置编码）**通过对
query/key 做**位置相关的旋转**，使点积只依赖相对位置，且可以外推到更长的序列。它已是大语言模型的主流选择，也被时序基础模型采用（如
Moirai 的 RoPE，Kairos 的实例自适应 RoPE，见
[Kairos](1492_ML_Tasks_TimeSeries_Foundation_Kairos.md)）。

## RoPE 的形式

把向量按两维一组，对位置 $m$ 的向量做旋转：

$$ R\_{m}=\\begin{pmatrix}\\cos m\\theta&-\\sin m\\theta\\ \\sin
m\\theta&\\cos m\\theta\\end{pmatrix},\\qquad \\langle R\_mq,\\
R\_nk\\rangle=q^{\\top}R\_{n-m},k $$

其中：

  - $m,n$：query 与 key 的位置；$\\theta$：每一组维度的旋转频率，不同组使用
    $\\theta\_i=10000^{-2i/d}$ 一类的几何级数
  - 点积只依赖 $n-m$（相对位置），因此注意力天然具有**相对性**
  - 低频维度对应长程、高频维度对应短程，类似多周期的表示

## 位置编码对比

| 方式               | 编码对象       | 外推到更长序列  | 时序中的用法                                                         |
| ---------------- | ---------- | -------- | -------------------------------------------------------------- |
| 绝对正弦 / 可学习       | 绝对位置       | 差        | 早期 Informer 等，见 [位置编码](0213_ML_Attention_PE.md)                |
| 相对偏置（T5 / ALiBi） | 距离         | 较好       | 可作为注意力偏置                                                       |
| RoPE             | 相对位置（旋转）   | 好（可配合插值） | Moirai 等基础模型                                                   |
| 时间嵌入             | **真实日历时间** | —        | 与上面叠加，见 [时间嵌入](1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding.md) |

## 在时序里的特殊点

1.  **采样间隔不一致**时，按"步数"的相对位置会失真，需要用**时间戳**而非序号定义位置。
2.  多变量展平后，需要同时区分**时间位置**与**变量位置**，见
    [变量位置编码](1470_ML_Tasks_TimeSeries_Deep_VariablePE.md)。
3.  为了外推更长上下文，常配合位置插值或频率缩放，见
    [FlashAttention](1468_ML_Tasks_TimeSeries_Deep_FlashAttention.md)
    的长序列配套。

## Reference

  - Su et al., *RoFormer: Enhanced Transformer with Rotary Position
    Embedding*, 2021
  - Press et al., *Train Short, Test Long: Attention with Linear Biases
    (ALiBi)*, ICLR 2022
  - Woo et al., *Unified Training of Universal Time Series Forecasting
    Transformers (Moirai)*, ICML 2024
