-----

| Title     | LM Intro GPTEvolution                                 |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:05:34Z`                                |
| Updated @ | `2026-12-02T13:19:17Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/861) |

-----

# GPT 系列演进

GPT（Generative Pre-trained Transformer）是 OpenAI
提出的**仅解码器（Decoder-only）自回归**模型系列，也是理解今天大模型路线图最清晰的一条主线。属于
[LM RoadMap](0858_LM_RoadMap.md)。

## 各代对比

| 模型               | 年份      | 参数规模         | 关键点                                     |
| ---------------- | ------- | ------------ | --------------------------------------- |
| GPT-1            | 2018    | 1.17 亿       | 预训练 + 任务微调，证明生成式预训练有效                   |
| GPT-2            | 2019    | 15 亿         | 更大数据 WebText，零样本能力初现，一度因担心滥用分阶段发布       |
| GPT-3            | 2020    | 1750 亿       | 上下文学习（In-context Learning）、少样本，API 化    |
| InstructGPT      | 2022    | 13 亿–1750 亿  | SFT + 奖励模型 + PPO（RLHF），小模型经对齐超过大模型的原始版本 |
| ChatGPT（GPT-3.5） | 2022-11 | 未公开          | 对话形式，引爆大众应用                             |
| GPT-4            | 2023    | 未公开（传言为 MoE） | 多模态输入、更强推理、长上下文                         |
| GPT-4o / o 系列    | 2024–   | 未公开          | 原生多模态与实时语音；o1 / o3 强化学习训练的**推理模型**      |

表中五列：模型、年份、参数规模、关键点；"未公开"表示官方未披露。

## 技术脉络

``` mermaid
flowchart LR
    A["GPT-1<br/>预训练+微调"] --> B["GPT-2<br/>零样本"]
    B --> C["GPT-3<br/>少样本 / 上下文学习"]
    C --> D["InstructGPT<br/>SFT + RLHF 对齐"]
    D --> E["ChatGPT<br/>对话产品化"]
    E --> F["GPT-4<br/>多模态 / 更强推理"]
    F --> G["o1 / o3<br/>强化学习推理 / 测试时计算"]
```

图中：从左到右是能力获取方式的变化——先靠**规模**获得泛化（GPT-1→3），再靠**对齐**获得可用性（InstructGPT /
ChatGPT），最后靠**强化学习与测试时计算**获得推理能力（o 系列）。

### 三个关键思想

1.  **自回归语言建模**：用前面的 token 预测下一个 token，目标简单、数据无需标注，见
    [自回归语言建模](0902_LM_Basics_Autoregressive.md)；
2.  **规模带来能力**：参数、数据、算力同步放大，损失按幂律下降，见 [Scaling
    Law](0931_LM_Train_ScalingLaw.md)；
3.  **对齐把能力变成产品**：RLHF 让模型遵循指令，见 [RLHF 与 PPO](0975_LM_FT_RLHF.md)。

## 对其他模型的影响

LLaMA、Qwen、DeepSeek、Mistral 等开源模型大多沿用 GPT 式 **Decoder-only + RoPE +
RMSNorm + SwiGLU + GQA** 的结构（见 [Decoder-only
GPT](0894_LM_Basics_GPT.md)），区别主要在数据、规模、训练配方和对齐。

## Reference

  - [Improving Language Understanding by Generative Pre-Training
    (GPT-1)](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)
  - [Language Models are Unsupervised Multitask Learners
    (GPT-2)](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)
  - [Training language models to follow instructions with human
    feedback](https://arxiv.org/abs/2203.02155)
  - [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774)
