-----

| Title     | LM Safety Hallucination                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:39:31Z`                                 |
| Updated @ | `2026-12-02T12:39:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1162) |

-----

# 幻觉检测与缓解

**幻觉（Hallucination）**：模型生成**流畅但与事实或给定资料不符**的内容——编造事实、引用、数据、API、法条。它源于大模型"预测下一个词"的本质，是落地的头号障碍之一。属于
[LM RoadMap](0858_LM_RoadMap.md)，RAG 视角见 [RAG
常见问题排查](1083_LM_RAG_Troubleshooting.md)。

## 幻觉的分类

| 类型                      | 说明                                                                  | 例子                      |
| ----------------------- | ------------------------------------------------------------------- | ----------------------- |
| **事实性幻觉（Factuality）**   | 与现实世界事实不符                                                           | 编造不存在的论文、错误日期 / 人名 / 数值 |
| **忠实性幻觉（Faithfulness）** | 与**给定上下文 / 指令**不符（摘要、RAG、翻译）                                        | 摘要加入原文没有的内容；RAG 回答无依据   |
| **内在 vs 外在**            | 内在：与来源**矛盾**；外在：来源中**无法验证**的新增内容                                    | —                       |
| **指令不遵循 / 推理幻觉**        | 逻辑 / 计算错误却自信输出                                                      | 数学推理错步、代码使用不存在的函数       |
| **幻觉引用**                | 引用格式正确但文献 / 链接 / 页码不存在，或不支持结论                                       | 法律案例编造（真实事件）            |
| **多模态幻觉**               | 描述图中不存在的物体 / 属性 / 文字，见 [多模态对齐与指令](1122_LM_VLM_InstructionTuning.md) | 对象 / 属性 / 关系幻觉          |
| **时间幻觉**                | 把过时信息当现状；编造"最新"信息                                                   | 截止日期之后事件                |

表中三列：类型、说明、例子。

## 成因

``` mermaid
flowchart TD
    A["幻觉成因"] --> B["数据：错误 / 过时 / 偏见 / 长尾稀疏"]
    A --> C["训练目标：预测下一词，不要求'知道自己不知道'；评测奖励猜测而非弃权"]
    A --> D["对齐：偏好迎合 / 自信风格；SFT 教模型回答超出其知识的问题"]
    A --> E["解码：高温度采样、长文本误差累积（雪球效应）"]
    A --> F["知识边界：模型无法可靠区分已知与未知"]
    A --> G["上下文：检索不到 / 噪声 / 冲突，或长上下文中间遗忘"]
```

图中：幻觉是数据、目标、对齐、解码与上下文多种因素叠加的结果。

关键机理：

  - **训练与评测激励猜测**（OpenAI 2025 "Why Language Models
    Hallucinate"）：二元对错评测让"弃权"得 0 分、猜测有概率得分，模型被激励自信猜答；
  - **长尾事实**只出现一次的知识（"singleton rate"）无法可靠学习，必然产生错误（统计下界）；
  - **SFT 中引入新知识会增加幻觉**（"Does Fine-Tuning LLMs on New Knowledge
    Encourage Hallucinations?"）：教模型回答它没学过的问题，会学会"编造"，见 [RAG
    与微调的取舍](1084_LM_RAG_VsFineTuning.md)；
  - **雪球效应**：早期错误 token 被后续生成当作事实继续展开；
  - 模型内部有\*\*"已知实体"识别电路\*\*，抑制拒答的电路被误激活时就产生幻觉（Anthropic 归因图），见
    [可解释性与可追溯](1161_LM_Safety_Interpretability.md)。

## 检测方法

### 1\. 基于外部证据（有据性核验）

  - **RAG 场景的忠实度**：把答案拆为**原子陈述**，用 NLI / LLM 逐条判断是否被检索片段**蕴含**：

$$ \\text{Faithfulness}=\\frac{|{\\text{被证据支持的陈述}}|}{|{\\text{全部陈述}}|}
$$

其中：陈述由答案拆分得到；"被支持"由 NLI 模型（AlignScore、MiniCheck、SummaC）或 LLM 评审判断；见 [RAG
评估](1076_LM_RAG_Evaluation.md)；

  - **事实核查（开放域）**：对每条主张**检索权威来源**再核对（**FActScore**：长文生成按原子事实 +
    维基检索；**SAFE**（Search-Augmented Factuality Evaluator）：用搜索验证
    LongFact）；
  - **引用校验**：检查引用 ID / 链接是否存在、是否支持该句。

### 2\. 基于模型自身信号（无需外部证据）

| 方法                        | 原理                                                         | 说明                                                       |
| ------------------------- | ---------------------------------------------------------- | -------------------------------------------------------- |
| **Token 概率 / 熵**          | 低概率 / 高熵 token 更可能错                                        | 简单；对"自信地错"无效                                             |
| **自我一致性（SelfCheckGPT）**   | 多次采样，若答案互相矛盾 → 不可信                                         | 黑盒可用；成本高，见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md) |
| **语义熵（Semantic Entropy）** | 对采样答案按**语义等价**聚类再算熵（Farquhar et al., Nature 2024），避免措辞差异干扰 | 较强的不确定性估计，检测编造（confabulation）                            |
| **自评（P(True) / 口头置信度）**   | 让模型自评"我的答案对吗 / 置信度多少"                                      | 大模型有一定校准能力，但易过度自信                                        |
| **内部状态探针**                | 在隐藏层激活上训练分类器预测"真 / 假"（Truthfulness probes、ITI、HaloScope）   | 白盒；效果好但需标注与特定模型                                          |
| **拒答 / "我不知道"校准**         | 训练或提示让模型在不确定时弃权                                            | 见缓解                                                      |

表中三列：方法、原理、说明。

### 3\. 专门检测模型与基准

  - **检测器**：**Lynx（Patronus）、HHEM（Vectara Hallucination Evaluation
    Model）、MiniCheck、AlignScore、FaithBench、Bespoke-MiniCheck**；
  - **基准**：**TruthfulQA**（人类常见误解）、**HaluEval**、**FaithBench**、**HalluLens**、**SimpleQA
    / SimpleQA Verified**（短事实问答，衡量"正确 / 错误 / 弃权"）、**LongFact**、**FACTS
    Grounding**（DeepMind）、**Vectara Hallucination
    Leaderboard**（摘要幻觉率）、**RAGTruth**、**HalluLens /
    BSChecker**；
  - 报告应同时看**正确率、错误率（幻觉）、弃权率**——只看正确率会鼓励瞎猜。

## 缓解方法

``` mermaid
flowchart TD
    A["缓解幻觉"] --> B["知识接地：RAG、工具、搜索、知识库"]
    A --> C["提示：允许不知道、要求引用、分步核对"]
    A --> D["解码：低温度、一致性投票、对比 / 引导解码"]
    A --> E["训练：事实性对齐、拒答训练、偏好优化、RL 奖励正确 / 弃权"]
    A --> F["后处理：验证器、事实核查、引用校验、自我修正"]
    A --> G["系统：置信度展示、人在回路、范围限制"]
```

图中：缓解是多层的——接地最有效，提示 / 解码廉价，训练治本，验证与系统设计兜底。

### 1\. 知识接地（最有效）

  - **RAG**：提供权威资料并**要求仅依据资料作答、行内引用、无依据则拒答**，见 [LM
    RAG](0461_LM_RAG.md)、[知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
  - **工具**：计算器 / 代码执行 / 数据库 / 搜索，把"不擅长"的任务外包，见 [Function
    Calling](1085_LM_Agent_FunctionCalling.md)、[代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)；
  - 注意：RAG 也会幻觉（检索失败、资料冲突、模型忽略资料）。

### 2\. 提示策略

  - 明确"**不确定就说不知道 / 信息不足**"，并给例子；
  - **要求给出依据 / 引用**，无法引用则不下结论；
  - **Chain-of-Verification（CoVe）**：起草 → 提出验证问题 → 独立回答 → 修订；
  - **分步推理与自检**；**限定范围**（"只回答与 X 有关的问题"）；
  - **降低诱导**：避免带预设前提的问题（"为什么 X 公司在 2019 年破产？"若不真实，模型易顺着编）；
  - 但提示只能缓解，不能根治。

### 3\. 解码与推理

  - **低温度 / 贪心**减少随机错误；对事实问答合适，见 [Logprobs
    与采样实现](1011_LM_Infer_Logprobs.md)；
  - **自我一致性 / 多数投票**；
  - **对比解码**：DoLa（用深层与浅层 logits 差放大事实性）、Context-aware
    Decoding（放大上下文影响）、Visual Contrastive
    Decoding（多模态）；
  - **推理时干预（ITI：Inference-Time Intervention）**：沿"真实性方向"调整注意力头激活；
  - 推理模型**测试时计算**有助于推理类幻觉，但**可能加重事实类幻觉**（部分推理模型在 SimpleQA / PersonQA
    上幻觉率更高），见 [推理模型 o1 与
    R1](1178_LM_Frontier_ReasoningModels.md)。

### 4\. 训练层面

  - **事实性 /
    弃权对齐**：训练模型**知道自己知道什么**——对已知问题回答、对未知问题弃权（"R-Tuning"、"Teaching
    models to express uncertainty"）；
  - **FactTune / 偏好优化**：以事实性评分构造偏好对做 DPO（用 FActScore 或检索核验作信号），见 [DPO
    与偏好优化](0976_LM_FT_DPO.md)；
  - **RL 奖励设计**：对**正确 +1、弃权 0、错误负分**（惩罚自信错误），而不是对错二元，鼓励诚实弃权（OpenAI
    建议修改评测与奖励）；
  - **SFT 数据质量**：避免让模型学习超出其知识的内容；剔除含错误事实的数据；用模型"已知"知识构造 SFT 数据；
  - **长文本事实性训练**（LongFact 风格）；
  - **知识编辑**（ROME / MEMIT）更新错误事实——对大规模、一致性仍有挑战；
  - **持续预训练 / 时效知识**配合 RAG。

### 5\. 后处理与系统设计

  - **验证器 / 事实核查模块**：生成后自动核对关键主张（数字、实体、日期、引用）；
  - **引用强制**：无来源的陈述标记或删除；
  - **置信度 / 不确定性展示**，低置信度转人工或提示核实；
  - **范围护栏**：超范围拒答，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)；
  - **人在回路**：高风险（医疗 / 法律 / 金融）必须专业人员复核，见
    [教育与医疗等行业应用](1109_LM_App_VerticalDomains.md)；
  - **用户教育**：说明 AI 可能出错，保留反馈通道，见
    [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)；
  - 记录与审计，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)。

## 评估与监控

  - **离线**：在领域评测集上测幻觉率（含"无答案"样本，测弃权），见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
  - **线上**：抽样 + 事实核查器 / LLM-Judge 估计幻觉率、用户举报、引用点击；
  - **指标**：幻觉率（错误陈述占比）、忠实度、**弃权率**与**准确弃权率**、引用准确率；
  - 权衡：降低幻觉常增加弃权（有用性下降）→ 画 Pareto；
  - 变更（模型 / 提示 / 检索）后回归，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## 现实认知

  - **无法完全消除**：理论上（Kalai & Vempala、Xu et al. "Hallucination is
    Inevitable"）在开放域，幻觉有统计 / 可计算性下界；
  - 工程目标是**降低到业务可接受水平并让错误可发现**：接地 + 引用 + 验证 + 人在回路 + 监控；
  - **模型更强不等于不幻觉**：有时更强的模型更"自信地错"；
  - **领域差异巨大**：封闭、有权威来源的领域（企业手册）可做到很低；开放、长尾、时效强的领域更难。

## Reference

  - [Survey of Hallucination in Natural Language
    Generation](https://arxiv.org/abs/2202.03629)
  - [A Survey on Hallucination in
    LLMs](https://arxiv.org/abs/2311.05232)
  - [Why Language Models Hallucinate
    (OpenAI)](https://arxiv.org/abs/2509.04664)
  - [Detecting hallucinations in LLMs using semantic entropy
    (Nature 2024)](https://www.nature.com/articles/s41586-024-07421-0)
  - [SelfCheckGPT](https://arxiv.org/abs/2303.08896) /
    [FActScore](https://arxiv.org/abs/2305.14251) / [SAFE &
    LongFact](https://arxiv.org/abs/2403.18802)
  - [Chain-of-Verification](https://arxiv.org/abs/2309.11495)
  - [Does Fine-Tuning LLMs on New Knowledge Encourage
    Hallucinations?](https://arxiv.org/abs/2405.05904)
  - [SimpleQA](https://arxiv.org/abs/2411.04368) /
    [TruthfulQA](https://arxiv.org/abs/2109.07958)
