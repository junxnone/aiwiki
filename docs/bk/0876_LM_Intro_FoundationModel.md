-----

| Title     | LM Intro FoundationModel                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:02Z`                                |
| Updated @ | `2026-12-02T13:19:52Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/876) |

-----

# 语言模型 vs 基础模型

"语言模型""大语言模型""基础模型""预训练模型"这些词常被混用。本文厘清它们的区别与关系，属于 [LM
RoadMap](0858_LM_RoadMap.md)。

## 概念

  - **语言模型（LM）**：给定前文，估计下一个 token（或被遮蔽 token）的概率分布的模型，见
    [自回归语言建模](0902_LM_Basics_Autoregressive.md)；
  - **大语言模型（LLM）**：参数与数据规模很大（通常十亿级以上）的语言模型，表现出通用能力；
  - **基础模型（Foundation Model）**：斯坦福 CRFM 2021 年提出，指**在大规模、广泛数据上预训练，可适配（微调
    / 提示）到大量下游任务**的模型。不限于文本：视觉（CLIP、SAM）、语音（Whisper）、多模态、时序都可以是基础模型；
  - **预训练模型（Pretrained Model）**：已完成预训练、等待下游使用的模型（Base 模型）；
  - **指令模型 / 聊天模型（Instruct / Chat）**：在基础模型上经 SFT + 对齐，能遵循指令对话，见
    [大模型对齐](0568_LM_FT_Alignment.md)。

## 关系

``` mermaid
flowchart TB
    FM["基础模型 Foundation Model<br/>(文本 / 视觉 / 语音 / 多模态 / 时序)"]
    FM --> LLM["大语言模型 LLM"]
    FM --> VFM["视觉基础模型 SAM CLIP"]
    FM --> SFM["语音基础模型 Whisper"]
    FM --> TSFM["时序基础模型 TimeGPT"]
    LLM --> BASE["Base 模型<br/>续写能力"]
    BASE --> INST["Instruct / Chat 模型<br/>遵循指令、对话"]
    INST --> RSN["推理模型<br/>长思维链"]
```

图中：语言模型是基础模型的一种；LLM 内部从 Base（只会续写）到 Instruct /
Chat（会对话）再到推理模型，每一步增加了对齐或强化学习。

## Base 与 Instruct 的区别

| 维度   | Base（基础）模型            | Instruct / Chat 模型           |
| ---- | --------------------- | ---------------------------- |
| 训练   | 仅预训练                  | 预训练 + SFT + 对齐（RLHF / DPO 等） |
| 行为   | 续写文本，可能不理会指令          | 遵循指令、对话式回答、拒绝有害请求            |
| 适用   | 继续预训练、微调起点、研究         | 直接应用                         |
| 提示方式 | 需要精心设计续写式提示（few-shot） | 直接用自然语言下达指令                  |
| 输出风格 | 多样、可能跑题               | 稳定、礼貌、格式化                    |

表中三列：维度、Base 模型、Instruct / Chat 模型。做**领域微调**时，常从 Base 或 Instruct
起步：数据多且想完全控制行为选 Base；数据少想保留对话能力选 Instruct，见
[全参数微调与参数高效微调](0960_LM_FT_FullVsPEFT.md)。

## 为什么叫"基础"

1.  **涌现与同质化**：一个模型适配许多任务，方法趋同（预训练 + 适配）；
2.  **规模**：需要大量算力与数据，少数机构训练，多数人在其上构建；
3.  **风险集中**：基础模型的偏见与缺陷会传递到所有下游应用，见 [偏见与公平性](1166_LM_Safety_Bias.md)。

## 术语使用建议

  - 写论文 / 文档时区分 **Base / Instruct / 推理** 版本，名字常带
    `-Base`、`-Instruct`、`-Chat`；
  - 需要部署对话应用，选 Instruct；需要继续训练，选 Base；
  - "大模型"在中文语境里通常指 LLM 与多模态大模型，见 [多模态大模型](0505_LM_LMMs.md)。

## Reference

  - [On the Opportunities and Risks of Foundation
    Models](https://arxiv.org/abs/2108.07258)
  - [Training language models to follow instructions with human
    feedback](https://arxiv.org/abs/2203.02155)
