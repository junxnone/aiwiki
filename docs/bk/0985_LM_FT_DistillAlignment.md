-----

| Title     | LM FT DistillAlignment                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:37Z`                                |
| Updated @ | `2026-12-02T11:00:37Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/985) |

-----

# 蒸馏式对齐

**蒸馏式对齐**：不让小模型自己经历昂贵的人类偏好 / RL
流程，而是**用强模型（教师）生成的回答与偏好**来训练学生，把教师的对齐能力"蒸馏"过去。Alpaca、Vicuna、Zephyr、Orca、Tulu
都属于这条路线。属于 [LM RoadMap](0858_LM_RoadMap.md)，蒸馏基础见
[蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)。

## 路线

``` mermaid
flowchart LR
    T["强教师模型（GPT-4 / Claude / R1 等）"] --> A["生成指令与回答"] --> S1["SFT 学生"]
    T --> B["给回答打分 / 比较"] --> S2["偏好数据 → DPO 学生"]
    T --> C["生成长思维链"] --> S3["推理蒸馏 SFT"]
```

图中：教师可以提供三类监督——回答（SFT）、偏好（DPO）、推理链（推理蒸馏）。

## 常见做法

| 方法                | 教师提供什么                     | 代表                                          |
| ----------------- | -------------------------- | ------------------------------------------- |
| **指令蒸馏**          | Self-Instruct 式合成指令 + 教师回答 | Alpaca、Vicuna（ShareGPT）                     |
| **解释蒸馏**          | 带步骤说明 / 系统提示的详细回答          | Orca / Orca 2                               |
| **偏好蒸馏**          | 教师对多个回答打分，构造偏好对            | **UltraFeedback + DPO → Zephyr**            |
| **推理蒸馏**          | 教师的长思维链（含反思）               | DeepSeek-R1 蒸馏小模型、OpenThoughts、s1           |
| **拒绝采样蒸馏**        | 教师多采样，规则 / 验证器筛出正确的        | 数学 / 代码推理数据                                 |
| **Logits 蒸馏（白盒）** | 教师概率分布                     | 需要开源教师，见 [白盒蒸馏](0696_MO_KD_LLM_WhiteBox.md) |

表中三列：方法、教师提供什么、代表。黑盒（只有文本输出）见 [黑盒蒸馏](0697_MO_KD_LLM_BlackBox.md)。

## 推理蒸馏的效果

DeepSeek-R1 的发现：把 R1 生成的 \~80 万条带长思维链的样本**直接 SFT** 到 Qwen / Llama
小模型（1.5B–70B），推理能力显著提升，**优于对小模型直接做 RL**；s1、LIMO 表明仅 **1000
条精选**长 CoT 数据就能大幅提升推理。结论：**小模型靠学习强模型的推理轨迹比自己探索更高效**，但上限受教师限制，见
[推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)。

## 数据构造要点

1.  **多样的指令**：覆盖任务与难度，避免只蒸馏"简单提问"；
2.  **教师质量筛选**：用规则 / 验证器 / 奖励模型过滤，保留正确回答；
3.  **去除教师套话**：如 "As an AI language model..."；
4.  **去重与防泄漏**：与评测集隔离，见 [基准污染](1153_LM_Eval_Contamination.md)；
5.  **保持格式一致**：统一对话模板，见 [微调数据构造](0961_LM_FT_DataConstruction.md)；
6.  **混合真实数据**，防止分布单一。

## 风险与限制

  - **许可与条款**：很多闭源模型的服务条款**禁止用其输出训练竞争模型**，开源教师（如
    Qwen、DeepSeek、LLaMA）需遵守各自许可，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
  - **风格而非能力**：只模仿表面风格（"The False Promise of Imitating Proprietary
    LLMs"）；学生事实性与推理未必同步提升；
  - **继承幻觉与偏见**：教师的错误被放大，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)；
  - **能力天花板**：不能超越教师（除非配合验证器筛选 / RL）；
  - **评测陷阱**：用教师（如 GPT-4）做裁判评学生，会偏好教师风格，见
    [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)。

## 实践配方（对话 + 推理）

1.  通用对话：SFT（教师回答）→ DPO（教师偏好 / 同策略采样 + 教师打分），见 [DPO
    与偏好优化](0976_LM_FT_DPO.md)；
2.  推理：教师长 CoT + 验证器筛正确 → SFT，之后可用 [GRPO](0977_LM_FT_GRPO.md) 继续提升；
3.  评测：领域 + 通用基准 + 人评抽查，防止过拟合风格。

## Reference

  - [Stanford Alpaca](https://github.com/tatsu-lab/stanford_alpaca)
  - [Zephyr: Direct Distillation of LM
    Alignment](https://arxiv.org/abs/2310.16944)
  - [Orca](https://arxiv.org/abs/2306.02707)
  - [The False Promise of Imitating Proprietary
    LLMs](https://arxiv.org/abs/2305.15717)
  - [DeepSeek-R1（蒸馏小模型）](https://arxiv.org/abs/2501.12948)
  - [s1: Simple test-time scaling](https://arxiv.org/abs/2501.19393)
