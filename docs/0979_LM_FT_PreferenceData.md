---
Title | LM FT PreferenceData
-- | --
Created @ | `2026-12-02T11:00:14Z`
Updated @| `2026-12-02T11:00:14Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/979)

---
# 偏好数据采集与标注

偏好数据 `(prompt, chosen, rejected)` 是训练[奖励模型](0978_LM_FT_RewardModel.md)与 [DPO](0976_LM_FT_DPO.md) 的原料。它的质量与分布决定了对齐上限。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 采集流程

```mermaid
flowchart LR
    A["准备 prompt 池<br/>覆盖场景 / 难度"] --> B["生成候选回答<br/>多模型 / 多温度 / 多检查点"] --> C["标注：人工或 AI 排序 / 二选一"] --> D["质检与清洗"] --> E["构造偏好对"] --> F["训练 RM / DPO"] --> G["新模型继续生成（迭代）"]
    G --> B
```

图中：这是一个**迭代**过程——用当前模型生成新回答，再标注，持续提升（on-policy）。

## 1. Prompt 池

- 来源：真实用户请求（脱敏）、公开数据集（UltraFeedback、HH-RLHF、Anthropic Helpful/Harmless）、合成扩展；
- 覆盖：通用问答、写作、代码、数学、安全边界、多轮、长文本；
- 难度分层，避免只含简单题；
- 去重、与评测集隔离，见 [基准污染](1153_LM_Eval_Contamination.md)。

## 2. 候选回答生成

- 同一 prompt 采 **2–8 个**回答；
- 多样性来自：不同模型、不同温度、不同检查点、不同系统提示；
- **同策略（on-policy）**回答尤其重要——RM 需要在**策略实际输出的分布**上准确。

## 3. 标注方式

方式 | 说明 | 特点
-- | -- | --
**成对比较** | 二选一（A 好 / B 好 / 平） | 一致性较高，最常用
**排序（Ranking）** | 对 $K$ 个回答排序，拆成 $\binom K2$ 对 | 信息量大，标注者负担较大
**打分（Likert 1–5 / 多维度）** | 有用性、事实性、无害性分别打分 | 可构造多目标奖励
**二元好坏（KTO 用）** | 单条回答标记"可接受 / 不可接受" | 数据易获取，见 [KTO ORPO SimPO](0981_LM_FT_KTOORPO.md)
**AI 标注** | 强模型 / 规则打分 | 便宜、可扩展，见 [RLAIF 与 Constitutional AI](0980_LM_FT_RLAIF.md)

表中三列：方式、说明、特点。

标注指南要点：先定义准则（有用 > 诚实 > 无害的优先级），给出**正反例与边界案例**；要求写明理由；对敏感内容有隔离与心理支持。

## 4. 质量控制

- **标注者一致性**：Cohen's κ / 两两一致率；一致率低说明指南含糊；
- **黄金集**：混入已知答案的题，监控标注者准确率；
- **多人冗余**：关键数据 2–3 人标注，取多数；
- **去偏**：随机打乱 A/B 位置，避免位置偏置；控制长度，避免"越长越好"的偏置，见 [奖励模型](0978_LM_FT_RewardModel.md)；
- **AI 标注校准**：用小规模人工标注检验 AI 标注的一致率；
- 去掉平局与低置信对。

## 5. 偏好对构造

- 从排序取 **（最好, 最差）** 或 **（最好, 随机较差）** 对；
- chosen 与 rejected **差异要清晰**但不应仅在长度或格式上差异；
- 在 DPO 中，选"自己的高分回答 vs 低分回答"（如 Best-of-N vs Worst-of-N）效果好；
- 保留一部分作为验证集评估 RM。

## 规模与成本

- 对齐一个通用助手：几万到几十万偏好对（Tulu 3 约数十万）；
- 领域对齐：几千条高质量专家偏好即可显著改变风格；
- 人工成本高 → 常用**混合**策略：人工标种子与评测，AI 标大规模训练集。

## 常见坑

1. 位置偏置、长度偏置未处理；
2. 标注者与最终用户偏好不一致；
3. 只用离线他模型回答（off-policy），RM 对策略输出不准；
4. 安全偏好与有用性偏好冲突，导致过度拒绝，见 [安全对齐](0568_LM_FT_Alignment.md)；
5. 合成偏好中**强模型自身偏差**（偏爱自己风格）。

## Reference

- [UltraFeedback](https://arxiv.org/abs/2310.01377)
- [Training a Helpful and Harmless Assistant with RLHF (HH-RLHF)](https://arxiv.org/abs/2204.05862)
- [Open Problems and Fundamental Limitations of RLHF](https://arxiv.org/abs/2307.15217)
- [HelpSteer2](https://arxiv.org/abs/2406.08673)

