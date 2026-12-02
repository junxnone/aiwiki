-----

| Title     | LM FT RewardModel                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:10Z`                                |
| Updated @ | `2026-12-02T11:00:10Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/978) |

-----

# 奖励模型

\*\*奖励模型（Reward Model, RM）\*\*把"人类偏好"变成一个可优化的标量信号：给定 prompt
与回答，输出一个分数。它是
[RLHF](0975_LM_FT_RLHF.md)、拒绝采样（Best-of-N）和
[DPO](0976_LM_FT_DPO.md) 隐式奖励的核心概念。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 结构

在语言模型（通常用 SFT 模型初始化）的最后一层上去掉 LM Head，接一个**标量回归头**：取最后一个
token（EOS）的隐状态，线性映射为分数 $r\_\\phi(x,y)$。规模通常与策略模型相当或更小。

``` mermaid
flowchart LR
    X["prompt + 回答"] --> M["Transformer 主干（SFT 初始化）"] --> H["最后 token 隐状态"] --> L["线性头 → 标量分数"]
```

图中：与普通语言模型的区别仅是输出头——预测一个分数而非词表分布。

## 训练：Bradley–Terry 偏好模型

给定偏好对 $(x,y\_w,y\_l)$（$y\_w$ 优于 $y\_l$），认为 $y\_w$ 胜出的概率为：

$$ P(y\_w\\succ y\_l\\mid
x)=\\sigma\\big(r\_\\phi(x,y\_w)-r\_\\phi(x,y\_l)\\big) $$

损失为负对数似然：

$$
\\mathcal{L}*{\\text{RM}}=-\\mathbb{E}*{(x,y\_w,y\_l)}\\big\[\\log\\sigma\\big(r\_\\phi(x,y\_w)-r\_\\phi(x,y\_l)\\big)\\big\]
$$

其中：$\\sigma$ 是 sigmoid；只关心分差，所以分数的绝对值无意义。训练后常对分数做归一化（如在参考集上零均值）。偏好数据见
[偏好数据采集与标注](0979_LM_FT_PreferenceData.md)。

## 种类

| 类型                       | 做什么                | 特点                                                 |
| ------------------------ | ------------------ | -------------------------------------------------- |
| **结果奖励模型（ORM）**          | 对整个回答打一个分          | 简单、标注便宜                                            |
| **过程奖励模型（PRM）**          | 对每个推理步骤打分          | 信用分配细，标注贵，见 [过程奖励 PRM](0984_LM_FT_PRM.md)          |
| **生成式奖励 / LLM-as-Judge** | 让强模型写评语再给分         | 可解释、免训练，见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md) |
| **规则 / 验证器奖励**           | 程序判断对错             | 难被黑客，见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md)           |
| **多目标奖励**                | 有用性、无害性、事实性分别建模后加权 | 兼顾多个目标                                             |

表中三列：类型、做什么、特点。

## 评估奖励模型

  - **偏好准确率**：在留出偏好对上，$r(y\_w)\>r(y\_l)$ 的比例（人类标注一致性本身通常只有 70%–80%，所以 RM
    准确率上限有限）；
  - **RewardBench**：覆盖对话、推理、安全等类别的标准基准；
  - **下游效果**：用 RM 做 Best-of-N 或 PPO 后，策略的人类评分 / AlpacaEval 是否提升；
  - **校准**：分差是否与偏好强度相关。

## 常见问题

1.  **长度偏置**：RM 倾向给长回答高分，导致策略啰嗦；对策：长度归一化或长度惩罚、构造等长偏好对；
2.  **分布偏移**：RM 在其训练分布（SFT 模型输出）上准确，策略变化后输出分布外会打分失真 → 见
    [奖励黑客与过优化](0983_LM_FT_RewardHacking.md)；
3.  **标注噪声**：偏好不一致时 RM 学到噪声；做数据清洗、多标注者取多数；
4.  **规模**：更大的 RM 更鲁棒；用集成（Ensemble）降低过优化；
5.  **过拟合**：RM 通常只训练 1 个 epoch。

## 训练示例（TRL）

``` python
from trl import RewardTrainer, RewardConfig
cfg = RewardConfig(output_dir="rm", num_train_epochs=1, learning_rate=1e-5, per_device_train_batch_size=4, bf16=True, max_length=2048)
RewardTrainer(model="sft_model_seqcls", args=cfg, train_dataset=pref_ds).train()      # 数据含 chosen / rejected
```

`model` 需为带 `AutoModelForSequenceClassification`（`num_labels=1`）头的模型。

## Reference

  - [Training language models to follow instructions
    (InstructGPT)](https://arxiv.org/abs/2203.02155)
  - [RewardBench](https://arxiv.org/abs/2403.13787)
  - [Scaling Laws for Reward Model
    Overoptimization](https://arxiv.org/abs/2210.10760)
  - [Secrets of RLHF Part II: Reward
    Modeling](https://arxiv.org/abs/2401.06080)
