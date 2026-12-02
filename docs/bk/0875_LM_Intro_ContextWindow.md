-----

| Title     | LM Intro ContextWindow                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:11:58Z`                                |
| Updated @ | `2026-12-02T13:19:49Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/875) |

-----

# 上下文窗口与记忆

**上下文窗口**（Context Window）是模型**一次能处理的最大 token 数**（输入 +
输出）。它是大模型唯一的"工作记忆"：窗口外的内容模型看不到。属于 [LM
RoadMap](0858_LM_RoadMap.md)，训练与推理侧的长上下文技术见 [Train
LongContext](0829_LM_Train_LongContext.md)、[长上下文推理](1012_LM_Infer_LongContext.md)。

## 窗口大小的演进

| 模型                                  | 窗口           |
| ----------------------------------- | ------------ |
| GPT-3（2020）                         | 2K           |
| GPT-3.5 / LLaMA-2                   | 4K           |
| GPT-4 / LLaMA-3                     | 8K–128K      |
| Claude / Gemini / Qwen / DeepSeek 等 | 128K–1M，部分更长 |

窗口越大不等于利用越好：研究发现模型对**开头和结尾**的信息利用更好，**中间**容易被忽视（"Lost in the Middle"）。

## 窗口里装什么

``` mermaid
flowchart LR
    A[系统提示] --> W["上下文窗口 N tokens"]
    B[历史对话] --> W
    C[检索文档 RAG] --> W
    D[工具结果] --> W
    E[用户当前输入] --> W
    W --> F[模型生成输出（也占窗口）]
```

图中：系统提示、历史、检索内容、工具结果与用户输入共享同一个窗口，输出也要占位，所以必须**预算分配**。

预算公式：

$$ T\_{\\text{system}} + T\_{\\text{history}} + T\_{\\text{retrieved}} +
T\_{\\text{user}} + T\_{\\text{output}} \\le N $$

其中：各 $T$ 分别是各部分的 token 数；$N$ 是模型的上下文窗口上限；超出时会被截断或报错。

## 窗口大的代价

  - **计算**：注意力复杂度与长度的平方相关，见
    [注意力复杂度分析](0900_LM_Basics_AttentionComplexity.md)；
  - **显存**：KV Cache 随长度与并发线性增长，见 [KV
    的内存占用计算](0901_LM_Basics_KVMemory.md)；
  - **延迟与成本**：预填充时间与输入 token 费用上升；
  - **质量**：过长上下文可能带来噪声干扰。

## "记忆"如何实现

LLM 本身**无状态**（每次请求独立），"记忆"靠系统设计：

| 记忆类型      | 做法                                                         |
| --------- | ---------------------------------------------------------- |
| **短期记忆**  | 把历史对话放进窗口；太长时截断 / 滑动窗口 / 摘要                                |
| **摘要记忆**  | 定期把旧对话压缩成摘要，见 [上下文压缩](1013_LM_Infer_ContextCompression.md) |
| **检索记忆**  | 把历史与知识存向量库，需要时检索再放入窗口，见 [向量数据库](1074_LM_RAG_VectorDB.md)   |
| **结构化记忆** | 存用户画像、偏好、事实（键值 / 图），见 [Agent 记忆](1088_LM_Agent_Memory.md)  |
| **长期记忆**  | 跨会话保存与更新，见 [长期记忆与个性化](1096_LM_Agent_LongTermMemory.md)     |
| **参数记忆**  | 微调把知识写进权重，见 [LM FT](0410_LM_FT.md)                         |

表中两列：记忆类型、做法。

## 实践建议

1.  **精简系统提示**，固定前缀便于缓存，见 [商业模式与 API 计费](0870_LM_Intro_APIPricing.md)；
2.  重要指令放在**开头或末尾**；
3.  RAG 只放**最相关的少量片段**，而不是整本文档，见 [检索与重排序](1075_LM_RAG_Rerank.md)；
4.  长对话做**摘要 + 最近几轮原文**；
5.  监控 token 用量与截断，设置 `max_tokens`；
6.  长文档任务评估"在长度 X 下是否仍然准确"，见 [长上下文评测](1148_LM_Eval_LongContext.md)。

## Reference

  - [Lost in the Middle](https://arxiv.org/abs/2307.03172)
  - [RULER: What's the Real Context Size of Your Long-Context Language
    Models?](https://arxiv.org/abs/2404.06654)
