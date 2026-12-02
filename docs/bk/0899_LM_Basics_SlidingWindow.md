-----

| Title     | LM Basics SlidingWindow                               |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:22Z`                                |
| Updated @ | `2026-12-02T10:18:22Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/899) |

-----

# 滑动窗口注意力

全注意力的计算与 KV Cache 随序列长度 $T$ 增长（计算 $O(T^2)$）。**滑动窗口注意力（Sliding Window
Attention, SWA）** 让每个 token **只关注最近 $W$ 个 token**，把复杂度降到 $O(TW)$，KV
Cache 固定为 $W$。属于 [LM RoadMap](0858_LM_RoadMap.md)，复杂度分析见
[注意力复杂度分析](0900_LM_Basics_AttentionComplexity.md)。

## 机制

位置 $i$ 只能关注 $\[i-W+1,\\ i\]$ 范围内的 token：

$$ M\_{ij}=\\begin{cases}0 & i-W\< j\\le i\\ -\\infty &
\\text{否则}\\end{cases} $$

其中：$M$ 是加到注意力分数上的掩码；$W$ 是窗口大小；$j\\le i$ 保证因果；窗口外的 token 不可见。

``` mermaid
flowchart LR
    subgraph L1[第 1 层：每个 token 看前 W 个]
      a1["token 100"] --- a2["token 96-100"]
    end
    subgraph L2[第 2 层：看到上一层的窗口，感受野扩大]
      b1["token 100"] --- b2["间接覆盖 92-100"]
    end
    subgraph LN[第 N 层：感受野 ≈ N × W]
      c1["token 100"] --- c2["间接覆盖约 N·W 范围"]
    end
```

图中：虽然每层只看局部窗口，但**多层叠加后感受野按层数增长**——第 $N$ 层的 token 通过信息逐层传递，间接"看到"约
$N\\times W$ 之前的内容（有衰减）。

## 优势

  - **计算线性**：$O(T\\cdot W)$；
  - **KV Cache 固定**：只需保留最近 $W$ 个 token 的 KV，用\*\*环形缓冲（rolling
    buffer）\*\*实现，长序列显存不增长；
  - **长度外推友好**：训练短、推理长时，窗口内的位置关系一致；
  - 实现：FlashAttention 提供 `window_size` 参数。

## 局限与对策

  - **窗口外信息丢失**：需要长距离依赖时（检索远处内容）会失败，在 "大海捞针" 类测试中表现差；
  - **对策 1 - 混合层**：部分层用**全局注意力**、其余层用 SWA，交替排布（Gemma 2/3：局部:全局 ≈ 5:1 或
    1:1；Mistral 早期全层 SWA；Cohere Command R；Phi-3 部分）；
  - **对策 2 - Attention Sink**：保留**最初几个 token**（"注意力汇"）+
    滑动窗口，StreamingLLM 用它让模型处理无限长流式输入而不崩溃：

<!-- end list -->

``` mermaid
flowchart LR
    S["保留开头 4 个 token<br/>(Attention Sink)"] --- W["滑动窗口：最近 W 个 token"]
    X["中间被丢弃的 token"] -.不可见.- S
```

图中：模型会把大量注意力分配给开头几个 token（即使语义无关），把它们丢掉会导致分布崩溃；因此保留 sink +
近窗口即可稳定生成，但**不会真正记住被丢弃的内容**。

  - **对策 3 - 稀疏模式组合**：滑动窗口 + 全局 token + 随机块（Longformer、BigBird），见
    [稀疏注意力](1021_LM_Compress_SparseAttention.md)；
  - **对策 4 - 配合检索 / 摘要记忆**：窗口外的信息通过 RAG 或压缩进入窗口，见
    [上下文窗口与记忆](0875_LM_Intro_ContextWindow.md)。

## 使用模型

| 模型                    | 做法                              |
| --------------------- | ------------------------------- |
| Mistral 7B            | 每层 SWA（$W=4096$），32 层感受野 ≈ 131K |
| Gemma 2 / 3           | 局部 SWA 层与全局层交替                  |
| Longformer / BigBird  | 滑动窗口 + 全局 token（编码器长文档）         |
| Phi-3-small、Command R | 部分采用                            |
| StreamingLLM          | 推理时对任意模型套用 sink + 窗口            |

表中两列：模型、做法。

## 与其他长上下文技术比较

| 技术                | 计算       | KV Cache   | 能否检索远处信息                                             |
| ----------------- | -------- | ---------- | ---------------------------------------------------- |
| 全注意力              | $O(T^2)$ | $O(T)$     | 能                                                    |
| **滑动窗口**          | $O(TW)$  | $O(W)$（固定） | 只能间接、衰减                                              |
| GQA / MLA         | $O(T^2)$ | 更小         | 能                                                    |
| KV 压缩 / 驱逐（H2O 等） | 降低       | 降低         | 部分                                                   |
| 线性注意力 / SSM       | $O(T)$   | 固定状态       | 压缩式记忆，见 [线性注意力](1160_LM_Frontier_LinearAttention.md) |

表中四列：技术、计算、KV Cache、能否检索远处信息。

## 推理实现要点

  - 用**环形缓冲**存 KV：新 token 覆盖最旧位置，注意位置编码使用绝对位置（RoPE）而不是缓冲下标；
  - **Prefill** 时用分块计算窗口掩码，避免构造 $T\\times T$ 大矩阵；
  - 混合层模型的 KV Cache 分层管理（局部层固定大小，全局层增长），推理框架需支持，见 [KV Cache
    卸载与分层](0995_LM_Infer_KVOffload.md)。

## Reference

  - [Longformer: The Long-Document
    Transformer](https://arxiv.org/abs/2004.05150)
  - [Mistral 7B](https://arxiv.org/abs/2310.06825)
  - [Efficient Streaming Language Models with Attention
    Sinks](https://arxiv.org/abs/2309.17453)
  - [Gemma 2](https://arxiv.org/abs/2408.00118)
