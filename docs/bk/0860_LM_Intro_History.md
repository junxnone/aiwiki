-----

| Title     | LM Intro History                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:05:30Z`                                |
| Updated @ | `2026-12-02T10:05:30Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/860) |

-----

# 大模型发展简史

大语言模型（LLM）不是突然出现的：它是**语言模型 → 词向量 → 序列模型 → Transformer → 预训练大模型 →
对齐与应用**这条线上多年积累的结果。本文属于 [LM
RoadMap](0858_LM_RoadMap.md)，按时间线梳理关键节点，帮助建立全局认识；Transformer
本身的演进见 [Transformer Timeline](0664_ML_Transformer_Timeline.md)。

## 时间线

| 年份          | 事件                                |
| ----------- | --------------------------------- |
| 1950s–2000s | 统计语言模型（n-gram）                    |
| 2013        | Word2Vec 词向量                      |
| 2014–2016   | Seq2Seq 与 Attention，RNN / LSTM 时代 |
| 2017        | Transformer                       |
| 2018        | GPT-1 与 BERT：预训练加微调               |
| 2019        | GPT-2 与 T5                        |
| 2020        | GPT-3 与 Scaling Law：少样本上下文学习      |
| 2022        | InstructGPT 与 ChatGPT：RLHF 对齐     |
| 2023        | GPT-4、LLaMA：开源浪潮、多模态              |
| 2024        | 长上下文、MoE、小模型、推理模型出现               |
| 2025        | 推理模型与 Agent、测试时计算                 |

表中两列：年份、事件。

## 阶段回顾

1.  **统计语言模型（n-gram）**：用前 $n-1$ 个词估计下一个词的概率，受数据稀疏和上下文长度限制；
2.  **神经语言模型与词向量**：Bengio 的神经语言模型（2003）、Word2Vec / GloVe 把词映射为稠密向量，见
    [Embedding](0617_ML_Op_Embedding.md)；
3.  **RNN / LSTM / Seq2Seq + Attention**：能处理变长序列，但难以并行、长依赖衰减，见
    [Attention](0210_ML_Attention.md)；
4.  **Transformer（2017）**：完全基于自注意力，**可大规模并行训练**，成为所有大模型的基础，见
    [Transformer](0229_ML_Transformer.md)；
5.  **预训练—微调范式（2018）**：BERT（双向编码）与
    GPT（自回归解码）证明"先在大规模无标注文本上预训练，再针对任务微调"效果显著；
6.  **规模化与涌现（2020）**：GPT-3 拥有 1750 亿参数，仅靠提示中的几个示例（上下文学习）就能完成多种任务；Scaling
    Law 揭示损失与参数、数据、算力呈幂律关系，见 [Scaling Law](0931_LM_Train_ScalingLaw.md)；
7.  **对齐（2022）**：InstructGPT / ChatGPT 通过 SFT + RLHF
    让模型"听得懂指令、更有用且更安全"，见
    [大模型对齐](0568_LM_FT_Alignment.md)；
8.  **开源与生态（2023–）**：LLaMA、Mistral、Qwen、DeepSeek 等开源模型与 LoRA、量化、vLLM
    等工具，让个人和中小团队也能训练 / 部署，见 [LLaMA](0504_LM_LLMs_LLaMA.md)；
9.  **长上下文、MoE、多模态、推理模型（2024–）**：上下文扩到百万 token，MoE 降低推理成本，视觉 /
    语音融合，强化学习训练的**推理模型**（o1、R1）出现。

## 驱动因素

  - **算法**：Transformer、预训练目标、对齐方法；
  - **数据**：互联网级文本与代码、合成数据；
  - **算力**：GPU / TPU 集群与分布式训练，见 [Train
    Distributed](0825_LM_Train_Distributed.md)；
  - **工程**：混合精度、FlashAttention、并行策略，使万亿级 token 的训练成为可能。

## 趋势

模型从"越大越好"转向**更高效**（MoE、蒸馏、量化）、**更会推理**（测试时计算）、**更多模态**、**更强的工具使用与
Agent**。

## Reference

  - [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
  - [Language Models are Few-Shot Learners
    (GPT-3)](https://arxiv.org/abs/2005.14165)
  - [A Survey of Large Language
    Models](https://arxiv.org/abs/2303.18223)
