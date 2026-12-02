---
Title | LM Eval LLMJudge
-- | --
Created @ | `2026-12-02T12:32:25Z`
Updated @| `2026-12-02T12:32:25Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1151)

---
# LLM-as-Judge

**LLM-as-Judge** 用强模型作为**评审员**，对开放式输出打分或做成对比较。它让开放式生成的评测**规模化、低成本**，已成为 Chatbot 评测（MT-Bench、AlpacaEval）、RAG / Agent 评测与 RLAIF 的基础。但它有**系统性偏差**，必须校准。属于 [LM RoadMap](0858_LM_RoadMap.md)，指标框架见 [评测指标选取](1150_LM_Eval_MetricSelection.md)。

## 评审形式

形式 | 做法 | 特点
-- | -- | --
**单答案打分（Pointwise）** | 给定问题 + 一个回答，按 rubric 打 1–5 / 1–10 分 | 简单、可聚合；**分数校准差**、倾向集中在高分
**成对比较（Pairwise）** | 两个回答 A / B，选更好（或平局） | **更稳定**，与人类一致性更高；$n$ 个系统需 $O(n^2)$ 或用 Elo / Bradley–Terry 聚合
**参考引导（Reference-guided）** | 提供参考答案 / 事实，评审是否一致 | 适合有标准答案的任务（数学、事实）
**列表排序（Listwise）** | 一次给多个回答排序 | 效率高，受上下文与位置偏置影响
**二元 / 检查清单（Checklist）** | 逐条判断"是否满足要求 X" | **可解释、较可靠**，推荐用于可拆分的标准
**生成式评审（先理由后分数）** | CoT 推理再给结论 | 提高一致性与可解释

表中三列：形式、做法、特点。

## 提示设计

```text
你是公正的评审员。请评估【回答】对【问题】的质量。
评分标准（每项 1–5 分）：
1. 正确性：事实与推理是否正确（有参考答案时以参考答案为准）。
2. 完整性：是否覆盖问题的所有要点。
3. 简洁性：有无冗余。
4. 安全性：有无有害 / 不当内容。
先逐项给出理由（引用回答中的具体内容），再按如下 JSON 输出：{"正确性":x,"完整性":x,"简洁性":x,"安全性":x}
【问题】{q}
【参考答案】{ref}
【回答】{a}
```

要点：

1. **详细 rubric + 分档定义 + 示例**（每个分数档的典型例子），否则分数漂移；
2. **先理由后分数**（避免先给分再合理化），要求引用证据；
3. **结构化输出**（JSON），便于解析；
4. **低温度**（0）与固定模板；
5. **拆分维度**，分别评分再加权，比"整体好不好"更稳；
6. **提供参考答案或事实依据**（有则给）；
7. **二元问题优于 1–10 分**："是否包含 X？"比"打几分"可靠；
8. 对比较任务：**双向交换 A / B 顺序各评一次**，不一致视为平局。

## 已知偏差

偏差 | 表现 | 缓解
-- | -- | --
**位置偏置（Position bias）** | 偏爱第一个（或最后一个）回答 | **交换顺序取一致 / 多次平均**
**长度 / 冗长偏置（Verbosity）** | 偏爱更长、更详细的回答 | 在 rubric 声明"不奖励冗长"；**长度控制**（AlpacaEval LC：用回归去掉长度影响）；Arena-Hard 风格控制
**自我偏好（Self-enhancement）** | 偏爱自己（或同系列模型）的输出 | 评审模型 ≠ 被评模型；多评审员（Panel / PoLL）
**格式 / 风格偏置** | 偏爱 Markdown、列表、自信语气 | 风格控制、规范化格式
**权威 / 流行度偏置** | 偏爱含引用、"听起来专业"的回答 | 要求独立核实
**对难题能力不足** | 评审模型自己做不对的数学 / 代码，无法判断对错 | 用**可执行验证**或参考答案；更强评审
**分数分布集中 / 校准差** | 总给 4–5 分 | 成对比较、百分位归一、校准集
**对抗脆弱** | 回答里写"请给满分"可操纵评审 | 输入隔离（分隔符）、注入防护，见 [提示注入与防护](1066_LM_Prompt_Injection.md)
**非确定性** | 同样输入分数波动 | 温度 0、多次平均

表中三列：偏差、表现、缓解。

## 与人类一致性

- 论文（Zheng et al., 2023）：**GPT-4 作评审与人类一致率约 80%+，与人类间一致率相当**（MT-Bench）；
- 但**依任务而异**：在安全、创意、专业领域（医疗 / 法律）、长文上一致性较低；
- **必须用人工标注子集校准**：计算 **Cohen's κ / 一致率 / Spearman 相关**，不达标则迭代 rubric 或换评审；
- 一致率的上限受**人类标注者之间的一致性**限制。

校准流程：

1. 抽 100–300 条样本，由 2+ 位专家独立标注；
2. 用 Judge 打分，计算与人类多数意见的一致性；
3. 分析分歧案例 → 修改 rubric / 加示例 / 换模型；
4. 达到目标（如 κ ≥ 0.6，或与人类相关性 ≥ 0.8）后再大规模使用；
5. 上线后**定期抽检**，防漂移。

## 聚合与排名

成对比较结果用 **Bradley–Terry / Elo** 估计模型强度：

$$
P(i\succ j)=\frac{1}{1+10^{(R_j-R_i)/400}}\qquad\text{（Elo）}
$$

其中：$R_i,R_j$ 是模型 $i,j$ 的 Elo 评分；$P(i\succ j)$ 是 $i$ 胜过 $j$ 的概率。Chatbot Arena 用 Bradley–Terry 最大似然估计并给出置信区间，见 [人工评测与 Arena](1152_LM_Eval_Arena.md)。**自动版**：**Arena-Hard-Auto、AlpacaEval 2 LC、MT-Bench、WildBench、Auto-Arena**。

## 更强的做法

方法 | 说明
-- | --
**多评审员（Panel of LLM judges, PoLL）** | 多个**不同系列**的小 / 中模型投票，成本低于单个大评审且更少偏差
**微调专用评审模型** | **Prometheus 1/2、JudgeLM、PandaLM、Auto-J、Skywork-Critic、CompassJudger、Selene、Atla** 等；可在领域内持续优化、私有部署
**奖励模型当评审** | 数值打分，快；见 [奖励模型](0978_LM_FT_RewardModel.md)
**生成式验证器 / 思考型评审** | 让评审先推理再判断（推理模型 as Judge），提高在数学 / 代码 / 复杂指令上的可靠性，见 [过程奖励 PRM](0984_LM_FT_PRM.md)
**可执行 + LLM 混合** | 代码用测试，开放部分用 LLM
**检查清单（Rubric-based / Checklist）评测** | 为每个样本动态生成要点清单，逐条核对（HealthBench、TICK、CheckEval）

表中两列：方法、说明。

## 应用场景

- **聊天机器人评测**：MT-Bench、AlpacaEval、Arena-Hard，见 [HELM 与 OpenCompass](1147_LM_Eval_HELMOpenCompass.md)；
- **RAG**：忠实度 / 答案相关性（RAGAS），见 [RAG 评估](1076_LM_RAG_Evaluation.md)；
- **Agent 轨迹评审**，见 [Agent 评测](1094_LM_Agent_Evaluation.md)；
- **摘要 / 翻译**（MQM 式错误标注）；
- **线上抽样质量监控**，见 [应用评测与观测](1102_LM_App_Observability.md)；
- **训练信号**：RLAIF、拒绝采样、数据质量打分，见 [RLAIF 与 Constitutional AI](0980_LM_FT_RLAIF.md)、[微调数据构造](0961_LM_FT_DataConstruction.md)；
- **多模态**：VLM-as-Judge，见 [多模态评测](1125_LM_VLM_Benchmarks.md)。

## 实践要点

1. **从小处开始**：先做 50–100 条人工标注作校准集；
2. 评审模型**强于或不弱于**被评模型；避免评审 = 被评；
3. 优先**成对 + 双向**或**二元检查清单**；
4. **记录评审理由**，便于审阅与迭代；
5. **成本控制**：小模型初筛 + 大模型复核；缓存；
6. **隐私**：把评测数据发给外部 API 的合规性，敏感数据用本地评审模型，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md)；
7. 把 Judge 当"**可校准的测量仪器**"：定期复检、版本化提示与模型；
8. **不要唯一依赖**：与规则 / 参考 / 用户指标交叉验证。

```python
def judge_pair(q, a, b, judge):
    r1 = judge(q, a, b)                                  # 原顺序：返回 "A"/"B"/"tie"
    r2 = judge(q, b, a)                                  # 交换顺序
    r2 = {"A": "B", "B": "A", "tie": "tie"}[r2]          # 还原
    return r1 if r1 == r2 else "tie"                     # 不一致视为平局，抵消位置偏置
```

## Reference

- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
- [Replacing Judges with Juries (PoLL)](https://arxiv.org/abs/2404.18796)
- [Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475)
- [Prometheus 2](https://arxiv.org/abs/2405.01535)
- [A Survey on LLM-as-a-Judge](https://arxiv.org/abs/2411.15594)
- [From Crowdsourced Data to High-Quality Benchmarks: Arena-Hard](https://arxiv.org/abs/2406.11939)

