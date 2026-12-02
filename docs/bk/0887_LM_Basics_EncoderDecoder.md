-----

| Title     | LM Basics EncoderDecoder                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:17:31Z`                                |
| Updated @ | `2026-12-02T13:20:26Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/887) |

-----

# Encoder 与 Decoder 架构

Transformer 原论文是 **Encoder-Decoder**
结构；后来演化出三种主流形态：**Encoder-only**（BERT）、**Decoder-only**（GPT）、**Encoder-Decoder**（T5）。理解它们的差别，是理解为什么今天的大模型几乎都用
Decoder-only 的关键。属于 [LM RoadMap](0858_LM_RoadMap.md)，基础见
[Transformer](0229_ML_Transformer.md)。

## 三种结构

``` mermaid
flowchart LR
    subgraph E[Encoder-only]
      E1["输入文本"] --> E2["双向自注意力<br/>每个 token 看全部上下文"] --> E3["上下文表示<br/>分类 / 抽取 / 检索"]
    end
    subgraph D[Decoder-only]
      D1["已生成文本"] --> D2["因果自注意力<br/>只看左侧 token"] --> D3["预测下一个 token"]
    end
    subgraph ED[Encoder-Decoder]
      X1["输入"] --> X2["Encoder 双向"] --> X3["交叉注意力"]
      X4["已生成输出"] --> X5["Decoder 因果"] --> X3 --> X6["下一个输出 token"]
    end
```

图中：Encoder-only 用**双向**注意力，适合"理解"；Decoder-only
用**因果（单向）**注意力，适合"生成"；Encoder-Decoder
用编码器理解输入，解码器通过**交叉注意力**读取编码结果后生成。

## 注意力掩码的区别

三种结构的差别本质上是**注意力掩码**：

  - **双向（全可见）掩码**：位置 $i$ 可以关注所有位置 $j$；
  - **因果掩码**：位置 $i$ 只能关注 $j \\le i$：

$$ \\text{Attn}(Q,K,V) =
\\text{softmax}\!\\left(\\frac{QK^\\top}{\\sqrt{d\_k}} +
M\\right)V,\\qquad M\_{ij}=\\begin{cases}0 & j\\le i\\ -\\infty &
j\>i\\end{cases} $$

其中：$Q,K,V$ 是查询、键、值矩阵；$d\_k$ 是键向量维度；$M$ 是掩码矩阵，把"未来"位置的分数设为
$-\\infty$，softmax 后权重为 0，保证生成时不会"偷看"后面的 token，见
[SDPA](0499_ML_Attention_SDPA.md)。

## 对比

| 维度       | Encoder-only         | Decoder-only                                       | Encoder-Decoder        |
| -------- | -------------------- | -------------------------------------------------- | ---------------------- |
| 代表       | BERT、RoBERTa、DeBERTa | GPT、LLaMA、Qwen、DeepSeek                            | T5、BART、原始 Transformer |
| 预训练目标    | 掩码语言建模（MLM）          | 自回归（预测下一个 token）                                   | 去噪 / Span 预测 / 序列到序列   |
| 擅长       | 分类、NER、句向量、检索        | **通用生成、对话、推理**                                     | 翻译、摘要等输入输出分离的任务        |
| 生成能力     | 不能直接生成               | 原生                                                 | 有                      |
| KV Cache | 不需要                  | **需要**，见 [Infer KVCache](0838_LM_Infer_KVCache.md) | 解码器侧需要                 |
| 上下文学习    | 弱                    | 强                                                  | 中                      |
| 训练效率     | 每个 token 都是监督信号      | 每个 token 都是监督信号（高效）                                | 编码输入端不直接受损失            |

表中四列：维度、三种结构。

## 为什么大模型主流是 Decoder-only

1.  **目标统一**：下一 token 预测可以统一所有任务（任务写进提示），无需区分输入输出；
2.  **训练高效**：每个位置都有监督信号，数据利用率高；
3.  **规模化友好**：结构简单、并行化好，Scaling Law 在其上表现稳定；
4.  **上下文学习涌现**：自回归模型更擅长少样本推理；
5.  **推理工程成熟**：KV Cache、批处理、投机解码等优化围绕它展开，见 [LM Infer](0819_LM_Infer.md)；
6.  研究（如 "What language model architecture..."）显示在大规模下 Decoder-only
    零样本能力最强。

仍有价值的场景：**Encoder-only 用于 Embedding / 重排序 / 分类**（见 [Embedding
模型选型](1078_LM_RAG_EmbeddingModels.md)）；**Encoder-Decoder 用于翻译 /
语音识别（Whisper）**。

## Prefix LM（前缀语言模型）

介于两者之间：**前缀部分双向可见，后续生成部分因果**（如 GLM、UL2）。可用于需要对输入做充分理解再生成的任务。

## Reference

  - [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
  - [What Language Model Architecture and Pretraining Objective Work
    Best for Zero-Shot
    Generalization?](https://arxiv.org/abs/2204.05832)
  - [BERT](https://arxiv.org/abs/1810.04805) /
    [T5](https://arxiv.org/abs/1910.10683)
