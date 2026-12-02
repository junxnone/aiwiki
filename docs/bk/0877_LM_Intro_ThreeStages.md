-----

| Title     | LM Intro ThreeStages                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:05Z`                                |
| Updated @ | `2026-12-02T13:19:54Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/877) |

-----

# 预训练 微调 对齐三阶段

现代对话式大模型几乎都经历**三个阶段**：**预训练（Pretraining）→ 监督微调（SFT）→ 对齐（Alignment，RLHF /
DPO 等）**。每个阶段的数据、目标、成本都不同。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 总览

``` mermaid
flowchart LR
    A["阶段 1 预训练<br/>万亿 token 无标注文本<br/>目标：预测下一个 token"] --> B["阶段 2 监督微调 SFT<br/>数万–百万条指令-回答对<br/>目标：学会遵循指令"]
    B --> C["阶段 3 对齐<br/>偏好数据 / 奖励<br/>目标：更有用 更诚实 更安全"]
    C --> D["可选：推理强化学习<br/>可验证奖励 RLVR<br/>目标：长思维链推理"]
```

图中：能力主要在预训练中形成；SFT 把能力"格式化"为对话与指令执行；对齐进一步按人类偏好微调；推理强化学习（如 R1
类）训练模型生成长思维链。

| 阶段    | 数据                       | 目标函数                 | 算力占比          | 产物      |
| ----- | ------------------------ | -------------------- | ------------- | ------- |
| 预训练   | 万亿级 token 的网页、书籍、代码、论文   | 下一 token 预测（交叉熵）     | **约 95%–99%** | Base 模型 |
| SFT   | 高质量指令-回答（人工 + 合成），数万–百万条 | 对回答部分的交叉熵            | 很小            | 指令模型    |
| 对齐    | 偏好对 / 奖励信号               | RLHF（PPO）、DPO、GRPO 等 | 小–中           | Chat 模型 |
| 推理 RL | 可自动验证的题（数学、代码）           | 强化学习                 | 中             | 推理模型    |

表中五列：阶段、数据、目标函数、算力占比、产物。

## 阶段 1：预训练

  - 从随机初始化开始，学习语言的统计规律与世界知识；
  - 关键设计：数据配比与质量、Tokenizer、模型架构、规模与学习率，见 [Train
    Pretrain](0824_LM_Train_Pretrain.md)、[数据清洗与去重](0921_LM_Train_DataCleaning.md)；
  - 成本极高（数百万–数亿美元），多数团队直接使用开放的 Base 模型；
  - 损失：

$$ \\mathcal{L}*{\\text{PT}} = -\\sum*{t} \\log p\_\\theta(x\_t \\mid
x\_{\<t}) $$

其中：$x\_t$ 是第 $t$ 个 token；$x\_{\<t}$ 是其前面的所有 token；$p\_\\theta$ 是参数为
$\\theta$ 的模型预测的概率。训练就是让真实下一个 token 的概率最大。

## 阶段 2：监督微调（SFT）

  - 数据形如 `{指令, 输入, 期望输出}`，经过**对话模板**拼接；
  - 只对**输出部分计算损失**（指令部分 mask）；
  - "少而精"：LIMA 等研究表明约千条高质量数据即可激发已有能力（**表面对齐假说**：能力来自预训练，SFT 学格式和风格）；
  - 详见 [指令微调 SFT
    实践](0962_LM_FT_SFT.md)、[微调数据构造](0961_LM_FT_DataConstruction.md)。

## 阶段 3：对齐

  - 目标：让模型的回答更**有帮助、诚实、无害**；
  - 方法：RLHF（先训练奖励模型再用 PPO）、DPO（直接用偏好对）、RLAIF、GRPO；
  - 数据：成对偏好 $(x, y\_w, y\_l)$：同一提示下更好和更差的回答；
  - 注意：对齐也会带来**对齐税**（部分能力下降）、过度拒答、奉承（sycophancy）；
  - 详见 [大模型对齐](0568_LM_FT_Alignment.md)、[RLHF 与
    PPO](0975_LM_FT_RLHF.md)、[DPO 与偏好优化](0976_LM_FT_DPO.md)。

## 在应用中的位置

选择从哪一层开始取决于需求：

| 需求                | 起点                                                                   |
| ----------------- | -------------------------------------------------------------------- |
| 只想用               | 直接用 Chat / Instruct 模型 + 提示 / RAG                                    |
| 让模型学会领域知识         | 继续预训练（数据大）或 RAG（数据小 / 常变），见 [持续预训练](0963_LM_FT_ContinualPretrain.md) |
| 让模型学会格式 / 风格 / 任务 | SFT / LoRA，见 [LoRA](0406_LM_FT_LoRA.md)                              |
| 让模型偏好某种行为         | 偏好优化（DPO 等）                                                          |
| 让模型推理更强           | 推理 RL / 蒸馏推理模型，见 [Reasoning](0833_LM_FT_Reasoning.md)                |

表中两列：需求、起点。

## Reference

  - [Training language models to follow instructions with human
    feedback](https://arxiv.org/abs/2203.02155)
  - [LIMA: Less Is More for Alignment](https://arxiv.org/abs/2305.11206)
  - [Direct Preference Optimization](https://arxiv.org/abs/2305.18290)
