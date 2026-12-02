-----

| Title     | LM Compress SparseAttention                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:18Z`                                 |
| Updated @ | `2026-12-02T11:24:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1032) |

-----

# 稀疏注意力

标准注意力是 $O(n^2)$：每个 token 都要看所有前面的 token。**稀疏注意力**让每个 token
只关注一部分位置，把复杂度降到 $O(n,w)$ 或 $O(n\\sqrt n)$
等，对长上下文尤其重要。属于 [LM RoadMap](0858_LM_RoadMap.md)，相关见
[长上下文推理](1012_LM_Infer_LongContext.md)。

## 稀疏模式

``` mermaid
flowchart LR
    A["稀疏模式"] --> B["局部窗口 / 滑动窗口：只看最近 w 个 token"]
    A --> C["全局 token：少数位置对所有 token 可见（如 [CLS]、sink）"]
    A --> D["跨步 / 膨胀（dilated）：每隔 k 个位置取一个"]
    A --> E["块稀疏：以块为单位选择"]
    A --> F["内容相关（动态）：按 Q·K 相似度选取 Top-k / 路由聚类"]
```

图中：静态模式按位置预先规定；动态模式依据内容在运行时选择。

| 模式            | 复杂度            | 代表                                                          |
| ------------- | -------------- | ----------------------------------------------------------- |
| 滑动窗口（窗口 $w$）  | $O(nw)$        | Longformer、Mistral 7B（4096 窗口）                              |
| 窗口 + 全局 token | $O(nw+ng)$     | Longformer、BigBird                                          |
| 窗口 + sink（流式） | $O(nw)$        | StreamingLLM                                                |
| 跨步 / 固定模式     | $O(n\\sqrt n)$ | Sparse Transformer                                          |
| 随机 + 窗口 + 全局  | $O(n)$         | BigBird                                                     |
| **内容相关块选择**   | $O(n\\cdot k)$ | Reformer（LSH）、Routing Transformer、**NSA、MoBA、DeepSeek DSA** |
| 交替稀疏 / 全注意力层  | 混合             | Gemma 2/3（5:1 局部:全局）、GPT-OSS、LLaMA 4（iRoPE）                 |

表中三列：模式、复杂度、代表。

## 滑动窗口的感受野

$L$ 层、窗口 $w$ 的堆叠使信息可传播到的距离约为：

$$ \\text{有效感受野}\\approx L\\times w $$

其中：每层只能看 $w$ 个位置，但上一层的输出已含其窗口内信息，逐层累积，$L$ 层后理论上能间接看到 $L\\cdot w$
之外（实际信息会衰减）。例如 Mistral 7B：$32\\times4096=131$K
理论范围。混合少量**全局注意力层**可显著改善长程检索。

## 动态稀疏：学习 / 计算哪些 KV 重要

新一代方法让**稀疏模式可训练**并配套高效 kernel：

  - **NSA（Native Sparse
    Attention，DeepSeek）**：三路并行——**压缩**（块级摘要）、**选择**（Top-k
    重要块）、**滑动窗口**，门控融合；原生训练，kernel 硬件对齐，训练和推理均加速；
  - **MoBA（Moonshot）**：把 KV 分块，每个查询用门控选择 Top-k 个块，类似 MoE 路由；可与全注意力无缝切换；
  - **DeepSeek Sparse Attention（DSA）**：用轻量的"闪电索引器"为每个 query 选取 Top-k 个
    token，主注意力只在这些 token 上计算（V3.2）；
  - **推理期稀疏（不重新训练）**：**MInference**（Prefill 的动态稀疏模式）、**Quest**（Decode
    时按页选 KV）、**H2O / SnapKV**（KV 逐出，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)）。

## 收益与代价

| 维度      | 说明                                                                                                           |
| ------- | ------------------------------------------------------------------------------------------------------------ |
| 计算      | Prefill 注意力 FLOPs 从 $O(n^2)$ 降为 $O(nk)$，长序列显著（1M 上下文数倍加速）                                                    |
| 显存 / KV | 滑动窗口可以**丢弃窗口外的 KV**（固定大小缓存）；动态选择类仍需保存全部 KV，但减少读取                                                             |
| 质量      | 窗口过小丢失长程依赖；需要全局 / sink / 检索机制补偿；**对"大海捞针"类任务需谨慎评估**，见 [长上下文评测](1148_LM_Eval_LongContext.md)                  |
| 工程      | 需要定制 kernel（块稀疏 FlashAttention 变体），与 [FlashAttention](0999_LM_Infer_FlashAttention.md)、PagedAttention 的兼容要验证 |
| 训练      | 稀疏模式最好**训练时就使用**，事后强加会掉点                                                                                     |

表中两列：维度、说明。

## 实用选择

1.  **模型结构层面**：选择采用"局部 + 少量全局层"混合的模型（Gemma 3、GPT-OSS），KV 与计算天然减少；
2.  **已有全注意力模型 + 长输入**：用 MInference / Quest 等推理期稀疏加速，并做回归评测；
3.  **流式场景**：StreamingLLM（窗口 + sink），但不保证召回中间内容；
4.  **需要精确召回**：保留全注意力或用 RAG，见 [RAG 与微调的取舍](1084_LM_RAG_VsFineTuning.md)；
5.  与
    [线性注意力](1171_LM_Frontier_LinearAttention.md)、[Mamba](1169_LM_Frontier_Mamba.md)
    等亚二次架构对照理解。

## 评估要点

  - 与全注意力基线比较：PPL、RULER / NIAH、LongBench、下游任务；
  - 看不同位置（开头 / 中间 / 结尾）的召回；
  - 实测加速（真实 kernel）而非 FLOPs 理论值；
  - 注意稀疏化对**推理类长输出**的影响。

## Reference

  - [Longformer](https://arxiv.org/abs/2004.05150)
  - [BigBird](https://arxiv.org/abs/2007.14062)
  - [Native Sparse Attention](https://arxiv.org/abs/2502.11089)
  - [MoBA](https://arxiv.org/abs/2502.13189)
  - [MInference](https://arxiv.org/abs/2407.02490)
  - [StreamingLLM](https://arxiv.org/abs/2309.17453)
