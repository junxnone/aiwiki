-----

| Title     | LM Frontier LinearAttention                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:27Z`                                 |
| Updated @ | `2026-12-02T12:52:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1171) |

-----

# 线性注意力

标准注意力的计算与 KV Cache 都随序列长度 $n$ 增长（时间 $O(n^2)$）。**线性注意力**把 softmax
注意力改写为**核函数特征映射**的形式，利用**矩阵乘法结合律**把复杂度降到
$O(n)$，并能写成**递归（RNN）形式**，推理每步 $O(1)$。属于 [LM
RoadMap](0858_LM_RoadMap.md)，与 SSM 的关系见 [Mamba
与状态空间模型](1169_LM_Frontier_Mamba.md)。

## 核心推导

标准（因果）注意力：

$$ o\_t=\\sum\_{i\\le t}\\frac{\\exp(q\_t^\\top k\_i/\\sqrt
d)}{\\sum\_{j\\le t}\\exp(q\_t^\\top k\_j/\\sqrt d)},v\_i $$

用特征映射 $\\phi(\\cdot)$ 近似 softmax 核 $\\exp(q^\\top
k)\\approx\\phi(q)^\\top\\phi(k)$：

$$ o\_t=\\frac{\\phi(q\_t)^\\top\\sum\_{i\\le
t}\\phi(k\_i),v\_i^\\top}{\\phi(q\_t)^\\top\\sum\_{i\\le t}\\phi(k\_i)}
$$

其中：$q\_t,k\_i,v\_i$ 是查询 / 键 / 值向量；$\\phi$ 是逐元素非负映射（如
$\\text{elu}(x)+1$）。由于求和项与 $t$ 无关，可维护**递归状态**：

$$ S\_t=S\_{t-1}+\\phi(k\_t),v\_t^\\top\\
\\in\\mathbb{R}^{d\_\\phi\\times d\_v},\\qquad o\_t=\\phi(q\_t)^\\top
S\_t\\ /\\ \\big(\\phi(q\_t)^\\top z\_t\\big),\\quad
z\_t=z\_{t-1}+\\phi(k\_t) $$

其中：$S\_t$ 是矩阵状态（"快速权重 / 联想记忆"）；每步 $O(d\_\\phi d\_v)$
与长度无关。**训练时**可按块并行（chunkwise
parallel：块内用矩阵乘，块间传递状态）。

## 为什么"线性"没有赢过 softmax

  - **状态大小固定**（$d\_\\phi\\times d\_v$）：无限长历史要压进有限记忆，**精确检索能力弱**（同 SSM
    的瓶颈）；
  - **softmax 的"尖锐聚焦"性质**（低熵注意力，能"挑出"特定
    token）难以被简单核近似；纯线性注意力注意力分布更平，表现为"模糊记忆"；
  - \*\*早期线性注意力（Performer、Linear Transformer）\*\*在语言建模上明显落后。

## 改进路线：从"累加"到"门控 + 增量规则"

``` mermaid
flowchart LR
    A["Linear Attention：S_t = S_{t-1} + k v^T（只累加，记忆会饱和）"] --> B["+ 衰减 / 遗忘门：RetNet、RWKV、GLA、Mamba-2、HGRN、Lightning Attention"]
    B --> C["+ 增量规则（Delta rule）：先擦后写，S_t = S_{t-1}(I − β k k^T) + β v k^T（DeltaNet、Gated DeltaNet）"]
    C --> D["+ 测试时学习 / 深度记忆：Titans、TTT、Atlas"]
```

图中：线性注意力的演进——引入衰减 / 门控缓解记忆饱和，引入增量规则提升"覆盖旧记忆"的精确度，再到把记忆做成可在测试时学习的网络。

| 方法                                            | 状态更新（简化）                                                                                                               | 特点                                                           |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Linear Transformer / Performer**            | $S\_t=S\_{t-1}+\\phi(k\_t)v\_t^\\top$                                                                                  | 最早；无遗忘，效果较差                                                  |
| **RetNet**                                    | $S\_t=\\gamma S\_{t-1}+k\_tv\_t^\\top$（固定衰减 $\\gamma$）                                                                 | 并行 / 递归 / 分块三种形式，见 [RWKV 与 RetNet](1173_LM_Frontier_RWKV.md) |
| **GLA（Gated Linear Attention）、HGRN2、Mamba-2** | $S\_t=G\_t\\odot S\_{t-1}+k\_tv\_t^\\top$（数据相关门控 $G\_t$）                                                               | 门控遗忘，**Mamba-2 的 SSD 与 GLA 同属此类**                            |
| **Lightning Attention（MiniMax）**              | IO 感知的线性注意力 kernel                                                                                                     | 用于 MiniMax-01 / M1 的 456B 模型                                 |
| **DeltaNet**                                  | $S\_t=S\_{t-1}\\big(I-\\beta\_tk\_tk\_t^\\top\\big)+\\beta\_tv\_tk\_t^\\top$（**增量学习规则**：把键 $k\_t$ 对应的旧值**替换**为 $v\_t$） | **更强的联想回忆**，在"选择性复制 / 检索"上显著优于纯累加                            |
| **Gated DeltaNet**                            | Delta 规则 + 遗忘门 $\\alpha\_t$                                                                                            | **Qwen3-Next**（3:1 比例与全注意力混合）、Kimi Linear（KDA）采用             |
| **Titans / TTT（Test-Time Training）**          | 记忆是一个小网络 / 线性模型，**在推理时用梯度更新**（"惊讶度"驱动）                                                                                 | 更大容量的长期记忆，研究前沿                                               |
| **xLSTM（mLSTM）**                              | 矩阵记忆 + 指数门控                                                                                                            | LSTM 的现代化，线性复杂度                                              |
| **RWKV-6/7（Finch/Goose）**                     | 数据相关衰减 + 广义 Delta 规则                                                                                                   | 见 [RWKV 与 RetNet](1173_LM_Frontier_RWKV.md)                  |

表中三列：方法、状态更新（简化）、特点。

增量（Delta）规则的直觉：把状态 $S$ 当作键值联想记忆。写入 $(k\_t,v\_t)$ 前，先读出当前对 $k\_t$ 的预测
$S\_{t-1}k\_t$，**只写入预测误差**
$\\beta\_t(v\_t-S\_{t-1}k\_t)k\_t^\\top$——等价于在线最小二乘一步梯度下降
$S\_t=S\_{t-1}-\\beta\_t\\nabla\_S\\tfrac12\\lVert
Sk\_t-v\_t\\rVert^2$，可精确**覆盖**旧关联而不是无限累加。

## 与 SSM 的统一视角

**Mamba-2 的 SSD** 指出：带结构化掩码的线性注意力 = 某类 SSM，二者可共用高效的**分块矩阵乘**算法，见 [Mamba
与状态空间模型](1169_LM_Frontier_Mamba.md)。统一表述（线性递归 / 快速权重）：

$$ S\_t=\\underbrace{A\_t}*{\\text{遗忘}}\\odot
S*{t-1}+\\underbrace{\\text{write}(k\_t,v\_t,S\_{t-1})}\_{\\text{写入（累加 /
Delta）}},\\qquad o\_t=S\_t,q\_t $$

其中：$A\_t$ 是（可数据相关的）衰减 / 门控；write 决定写入方式；读出用 $q\_t$ 查询。这一框架下
RetNet、GLA、Mamba-2、DeltaNet、RWKV-7、xLSTM、Titans 只是 $A\_t$ 与 write
取不同形式。

## 混合与稀疏：实际落地方式

纯线性 / 递归模型在**精确长上下文检索**上不如全注意力，所以最新的大模型多采用**混合**：

  - **MiniMax-M1 / MiniMax-01**：约每 8 层 1 层 softmax 注意力，其余为 Lightning
    Attention（线性），MoE，百万 token 上下文；
  - **Qwen3-Next（80B-A3B）**：**Gated DeltaNet : Gated Attention = 3:1** +
    高稀疏 MoE，推理吞吐在长上下文显著提升；
  - **Kimi Linear**：Kimi Delta Attention（改进的 Gated DeltaNet）+ MLA 混合，KV
    缓存减少 75%，解码吞吐最高 6×（长上下文）；
  - **Jamba / Nemotron-H / Zamba**（Mamba 混合），见 [混合架构
    Jamba](1177_LM_Frontier_HybridArchitecture.md)；
  - **DeepSeek-V3.2 稀疏注意力（DSA）**则选择**保留 softmax 但稀疏化**（Top-k 选择），见
    [稀疏注意力](1032_LM_Compress_SparseAttention.md)——同属"亚二次"路线的不同分支；
  - **滑动窗口 + 全局层**（Gemma 3 的 5:1 局部:全局、gpt-oss）。

## 蒸馏 / 转换已有 Transformer

用少量训练把预训练 Transformer 的 softmax 注意力**换成线性注意力**，避免从头预训练：**LoLCATs**（注意力转移
+ LoRA 修复）、**Mamba-in-the-Llama / Llamba**、**SUPRA /
Liger**（门控递归改造）、**DiJiang**——可显著降低长序列推理成本，但需要评估检索类与长上下文能力的损失，见
[长上下文评测](1148_LM_Eval_LongContext.md)、[蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)。

## 工程实现

  - **算子**：`flash-linear-attention（fla）` 库提供 GLA / DeltaNet / RetNet /
    RWKV / Mamba2 等 Triton kernel；**分块并行**（chunkwise）是训练 / Prefill
    的关键，递归形式用于 Decode，见 [算子融合与
    Triton](1040_MO_Compile_Triton.md)；
  - **推理状态缓存**：每层固定大小状态（与长度无关），**批量大时显存占用远低于 KV Cache**，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)；
  - **前缀缓存**：状态无法"截取子前缀"，只能在检查点保存；
  - **数值稳定性**：长递归累加需 FP32 状态 / 归一化，见 [混合精度 FP16
    BF16](0916_LM_Basics_MixedPrecision.md)；
  - 生态：vLLM / SGLang 逐步支持混合模型（Qwen3-Next、MiniMax、Kimi Linear）。

## 评估关注点

  - **常规语言建模与下游**：线性模型常**困惑度尚可**但在 **MMLU / 复杂推理 / ICL** 上落后同规模
    Transformer；
  - **合成检索任务**：MQAR（多查询联想回忆）、选择性复制、大海捞针、RULER——**检验记忆容量与精确性**，见
    [长上下文评测](1148_LM_Eval_LongContext.md)；
  - **吞吐 / 延迟 / 显存 vs 长度**曲线；
  - **长度外推**；
  - **缩放律**（线性模型的 loss 随算力下降斜率，需大规模验证）。

## 小结

| 选项                          | 优点                   | 缺点           | 适用                                                  |
| --------------------------- | -------------------- | ------------ | --------------------------------------------------- |
| **全注意力（GQA / MLA）**         | 能力最强、生态成熟            | 长序列昂贵        | 通用                                                  |
| **稀疏注意力**                   | 保留 softmax 检索能力，降低计算 | 实现复杂，KV 容量仍大 | 长上下文，见 [稀疏注意力](1032_LM_Compress_SparseAttention.md) |
| **线性注意力 / SSM（纯）**          | 恒定内存、线性时间            | 精确检索弱        | 流式 / 边缘 / 超长                                        |
| **混合（线性 : 全注意力 ≈ 3–7 : 1）** | 兼顾效率与能力              | 架构与工程复杂      | **当前最佳实践**                                          |

表中四列：选项、优点、缺点、适用。

## Reference

  - [Transformers are RNNs: Fast Autoregressive Transformers with Linear
    Attention](https://arxiv.org/abs/2006.16236)
  - [Gated Linear Attention Transformers with Hardware-Efficient
    Training](https://arxiv.org/abs/2312.06635)
  - [Parallelizing Linear Transformers with the Delta Rule over Sequence
    Length](https://arxiv.org/abs/2406.06484)
  - [Gated Delta Networks](https://arxiv.org/abs/2412.06464)
  - [MiniMax-01: Scaling Foundation Models with Lightning
    Attention](https://arxiv.org/abs/2501.08313)
  - [Kimi Linear](https://arxiv.org/abs/2510.26692)
  - [Titans: Learning to Memorize at Test
    Time](https://arxiv.org/abs/2501.00663)
  - [flash-linear-attention](https://github.com/fla-org/flash-linear-attention)
