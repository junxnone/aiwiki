-----

| Title     | LM FT RLAIF                                           |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:18Z`                                |
| Updated @ | `2026-12-02T11:00:18Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/980) |

-----

# RLAIF 与 Constitutional AI

人工标注偏好数据昂贵且难以扩展。\*\*RLAIF（RL from AI
Feedback）\*\*用强模型代替人类给出偏好；\*\*Constitutional
AI（CAI）**让模型依据一组书面**原则（宪法）\*\*自我批评与修订，实现无需人工标注有害性的无害对齐。属于 [LM
RoadMap](0858_LM_RoadMap.md)，人工流程见
[偏好数据采集与标注](0979_LM_FT_PreferenceData.md)。

## RLAIF

把人类标注者换成 LLM 判官：

``` mermaid
flowchart LR
    P["prompt"] --> G["策略模型生成多个回答"] --> J["AI 判官（强 LLM）按准则比较"] --> D["AI 偏好数据"] --> T["训练 RM / DPO"] --> N["对齐模型"]
```

图中：与 RLHF 相比只替换了"偏好来源"；之后的 RM 训练、DPO、PPO 流程不变。

研究（Lee et al., 2023）显示，在摘要、有用对话等任务上，RLAIF 与 RLHF 的人类评价**相当**；"**直接
RLAIF**"甚至跳过 RM，直接把 LLM 判官的打分当奖励。

AI 判官的做法与改进：

  - **提示设计**：给出明确准则与评分标准，要求先写理由再给结论（CoT）；
  - **位置去偏**：同一对回答交换顺序各判一次，不一致则丢弃或判平；
  - **多判官 / 多采样投票**，提升稳定性；
  - **自我奖励（Self-Rewarding LM）**：模型既是生成者也是判官，迭代提升；
  - **用小规模人工数据校准**，计算与人类的一致率。

## Constitutional AI（Anthropic）

两阶段流程：

``` mermaid
flowchart TD
    A["有用性 RLHF 模型"] --> B["红队提示诱导有害回答"] --> C["监督阶段 SL-CAI：<br/>模型依据宪法原则 批评 → 修订自己的回答"] --> D["用修订后的回答 SFT"]
    D --> E["RL 阶段 RL-CAI：<br/>AI 依据宪法比较两个回答，生成偏好"] --> F["训练偏好模型 + RL"]
```

图中：第一阶段用"批评—修订"生成更无害的 SFT 数据；第二阶段用 AI 偏好（而非人工）做 RL。

**宪法**是一组自然语言原则，例如："选择更无害、更少歧视性的回答""选择不会协助违法行为的回答"。每次随机抽取一条原则来指导批评与比较。

好处：

1.  **可扩展**：无害性不再依赖大量人工阅读有害内容；
2.  **可解释 / 可控**：行为规范写在明文原则里，易审计与修改；
3.  **减少"回避式"拒答**：训练模型给出有解释的无害回答（"非回避性"），而不仅是拒绝；
4.  后续的 **Collective CAI** 让公众参与制定原则。

## 与相关方法对比

| 方法        | 偏好来源         | 特点                                              |
| --------- | ------------ | ----------------------------------------------- |
| RLHF      | 人类           | 质量高，成本高，见 [RLHF 与 PPO](0975_LM_FT_RLHF.md)      |
| **RLAIF** | AI 判官        | 成本低、可扩展；受判官偏差影响                                 |
| **CAI**   | AI + 书面原则    | 可控、可解释，重点在无害性                                   |
| RLVR      | 程序验证         | 难被黑客，仅可验证任务，见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md) |
| 蒸馏式对齐     | 强模型生成回答 / 偏好 | 见 [蒸馏式对齐](0985_LM_FT_DistillAlignment.md)       |

表中三列：方法、偏好来源、特点。

## 风险与注意

  - **判官偏差**：偏爱长回答、偏爱自身风格（self-preference）、位置偏置；
  - **错误放大**：判官的系统性错误会被策略学习并放大；
  - **能力天花板**：判官需比被训练模型更强或至少相当，否则信号不可靠；
  - **价值观**：原则的选择本身是价值判断，应透明、可审计；
  - **评估**：始终用人工抽检与独立基准验证，见 [安全评测基准](1159_LM_Safety_Benchmarks.md)。

## 实践配方（轻量）

1.  写 5–15 条清晰准则；
2.  用强模型对 `(prompt, A, B)` 判优劣，双向各一次，保留一致样本；
3.  混合少量人工偏好数据；
4.  用 [DPO](0976_LM_FT_DPO.md) 训练；
5.  在红队集与通用基准上回归，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)。

## Reference

  - [Constitutional AI: Harmlessness from AI
    Feedback](https://arxiv.org/abs/2212.08073)
  - [RLAIF vs. RLHF](https://arxiv.org/abs/2309.00267)
  - [Self-Rewarding Language Models](https://arxiv.org/abs/2401.10020)
  - [Collective Constitutional AI](https://arxiv.org/abs/2406.07814)
