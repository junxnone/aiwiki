-----

| Title     | LM Basics BERT                                        |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:01Z`                                |
| Updated @ | `2026-12-02T13:20:40Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/893) |

-----

# Encoder-only BERT

**BERT**（Bidirectional Encoder Representations from Transformers，Google
2018）是 Encoder-only 的代表：用 Transformer
编码器做**双向**语言理解，通过**掩码语言模型（MLM）**预训练，再微调到各类理解任务。虽然生成式大模型成为主流，BERT
系列仍是**Embedding、重排序、分类、抽取**的主力。属于 [LM RoadMap](0858_LM_RoadMap.md)，结构对比见
[Encoder 与 Decoder 架构](0887_LM_Basics_EncoderDecoder.md)。

## 结构

  - 仅使用 Transformer **Encoder**，**双向**自注意力（无因果掩码）；
  - 输入 = Token Embedding + Segment Embedding + Position Embedding；
  - 特殊 token：`[CLS]`（句子级表示）、`[SEP]`（分隔）、`[MASK]`；
  - 规模：BERT-Base（12 层，768 维，12 头，约 1.1 亿参数）、BERT-Large（24 层，1024 维，16
    头，3.4 亿）。

## 预训练任务

### 1\. 掩码语言模型（MLM）

随机选 **15%** 的 token：其中 80% 替换为 `[MASK]`，10% 替换为随机词，10%
保持不变；模型根据**双向上下文**预测原词：

$$ \\mathcal{L}*{\\text{MLM}} = -\\sum*{i\\in \\mathcal{M}} \\log
p\_\\theta(x\_i \\mid \\mathbf{x}\_{\\setminus\\mathcal{M}}) $$

其中：$\\mathcal{M}$ 是被遮蔽位置集合；$\\mathbf{x}\_{\\setminus\\mathcal{M}}$
是遮蔽后的输入。**只在被遮蔽位置计算损失**，所以每个样本的有效监督信号约
15%，比自回归效率低，但能利用双向上下文。80/10/10
的混合是为了缓解预训练（有 `[MASK]`）与微调（无 `[MASK]`）的不一致。

### 2\. 下一句预测（NSP）

判断句子 B 是否是 A 的后续。后续研究（RoBERTa）发现 NSP 作用有限，**去掉后效果更好**。

## 微调与使用

``` mermaid
flowchart LR
    A["句子分类 / 回归<br/>用 [CLS] 向量 + 线性层"]
    B["序列标注 NER<br/>每个 token 向量 + 分类层"]
    C["句对任务 NLI / 匹配<br/>[CLS] A [SEP] B"]
    D["抽取式问答<br/>预测答案起止位置"]
    E["Embedding / 检索<br/>Sentence-BERT 池化"]
```

图中：同一个预训练编码器，在上面接不同的"头"即可适配多种任务。

``` python
from transformers import AutoTokenizer, AutoModel
tok = AutoTokenizer.from_pretrained("bert-base-chinese"); m = AutoModel.from_pretrained("bert-base-chinese")
x = tok("大模型很有趣", return_tensors="pt")
h = m(**x).last_hidden_state              # (1, 序列长度, 768)，每个 token 的上下文表示
cls = h[:, 0]                             # [CLS] 向量，可作句子表示（直接用效果一般，建议用 Sentence-BERT 类模型）
```

## BERT 家族

| 模型                                 | 改进                                                                   |
| ---------------------------------- | -------------------------------------------------------------------- |
| **RoBERTa**                        | 更大数据、更长训练、动态掩码、去掉 NSP                                                |
| **ALBERT**                         | 参数共享与因式分解 Embedding，减小模型                                             |
| **DistilBERT / TinyBERT**          | 蒸馏压缩，见 [知识蒸馏](0207_MO_KD.md)                                         |
| **ELECTRA**                        | 判别式预训练（替换 token 检测），样本效率更高                                           |
| **DeBERTa**                        | 解耦注意力（内容与位置分开），效果强                                                   |
| **ModernBERT**                     | 2024，用 RoPE、GeGLU、FlashAttention、8K 上下文现代化 BERT                      |
| **中文**：BERT-wwm、MacBERT、ERNIE      | 全词掩码等中文优化                                                            |
| **Sentence-BERT / BGE / GTE / E5** | 以 BERT 类编码器训练的句向量，见 [Embedding 模型选型](1078_LM_RAG_EmbeddingModels.md) |

表中两列：模型、改进。

## 在大模型时代的位置

  - **仍然最合适**：文本分类、NER、关系抽取、句向量检索、重排序（Cross-Encoder）——**小而快、成本低、延迟毫秒级**；
  - **被 LLM 替代的**：开放域生成、复杂零样本任务；
  - **局限**：不能自然生成文本；输入长度通常 512（ModernBERT 扩展到 8K）；
  - 在 [RAG](0461_LM_RAG.md) 中，Embedding 与 Reranker 多基于 Encoder 架构，见
    [检索与重排序](1075_LM_RAG_Rerank.md)。

## Reference

  - [BERT: Pre-training of Deep Bidirectional
    Transformers](https://arxiv.org/abs/1810.04805)
  - [RoBERTa](https://arxiv.org/abs/1907.11692)
  - [ModernBERT](https://arxiv.org/abs/2412.13663)
