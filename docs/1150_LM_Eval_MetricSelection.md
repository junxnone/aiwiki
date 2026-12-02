---
Title | LM Eval MetricSelection
-- | --
Created @ | `2026-12-02T12:32:22Z`
Updated @| `2026-12-02T12:32:22Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1150)

---
# 评测指标选取

"选什么指标"决定了你**优化的是什么**。错误的指标会让团队朝错误方向努力。本文给出按**任务类型**选择指标的框架，以及指标的使用陷阱。属于 [LM RoadMap](0858_LM_RoadMap.md)，数据见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)。

## 指标选择原则

1. **与业务目标对齐**：指标应反映用户价值（解决问题 / 节省时间 / 避免风险）；
2. **可靠性优先**：能用**确定性、可执行**的指标就不用主观的；
3. **多维度组合**：质量 + 安全 + 成本 + 延迟，避免只优化单一指标（Goodhart 定律）；
4. **可解释、可行动**：指标变化能指导具体改进；
5. **统计上可区分**：样本量足以检出关心的差异，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
6. **防刷**：指标易被针对性优化而偏离真实目标时，补充对抗 / 人评。

## 按任务类型选指标

### 封闭式任务（有标准答案）

任务 | 指标 | 说明
-- | -- | --
**分类 / 路由 / 标签** | Accuracy、**Precision / Recall / F1（宏 / 微平均）**、混淆矩阵、AUROC | 类别不均衡时看 F1 与每类召回
**多选题** | Accuracy（位置洗牌） | 见 [基准测试 MMLU 与 C-Eval](1145_LM_Eval_MMLU.md)
**信息抽取 / NER / 槽位** | **字段级 Precision / Recall / F1**、精确匹配（EM）、部分匹配 | 区分"全对"与"部分对"
**数学 / 推理** | 最终答案精确匹配（符号等价）、pass@k、maj@k | 见 [代码与数学评测](1146_LM_Eval_CodeMath.md)
**代码 / SQL** | **单元测试通过率（pass@k）**、执行结果一致（EX） | 见 [数据分析与 Text2SQL](1106_LM_App_Text2SQL.md)
**结构化输出** | JSON 解析成功率、schema 合规率、字段准确率 | 见 [输出格式 JSON 与结构化](1068_LM_Prompt_StructuredOutput.md)
**检索 / 排序** | Recall@k、MRR、nDCG@k | 见 [检索与重排序](1075_LM_RAG_Rerank.md)
**函数调用 / 工具使用** | 工具选择准确率、参数准确率、调用序列匹配、任务成功率 | 见 [Function Calling](1085_LM_Agent_FunctionCalling.md)

表中三列：任务、指标、说明。

F1 的定义：

$$
F_1=\frac{2\,P\,R}{P+R},\qquad P=\frac{TP}{TP+FP},\quad R=\frac{TP}{TP+FN}
$$

其中：$TP,FP,FN$ 是真阳性、假阳性、假阴性数；$P$ 精确率（预测为正中真正为正的比例）；$R$ 召回率（真实正例中被找出的比例）。

### 开放式生成

任务 | 指标 | 说明
-- | -- | --
**摘要** | ROUGE（词重叠，粗）、BERTScore（语义相似）、**事实一致性（SummaC / AlignScore / LLM 校验）**、**人评 / LLM-Judge** | ROUGE 与人类判断相关性弱；一致性要单独测
**翻译** | BLEU（粗）、**COMET / xCOMET / MetricX**、chrF、MQM（人评错误标注） | 见 [写作与翻译](1107_LM_App_WritingTranslation.md)
**对话 / 写作 / 创作** | **成对偏好胜率**（人 / LLM-Judge）、rubric 评分 | 无单一标准答案
**问答（开放）** | EM / F1（短答）、LLM-Judge 正确性、**忠实度（有据性）** | 见 [RAG 评估](1076_LM_RAG_Evaluation.md)
**指令遵循** | **IFEval（可验证约束）**、规则检查（字数 / 格式） | 可程序验证
**长文生成** | 连贯性、长度遵循、结构、事实性 | 见 [长上下文评测](1148_LM_Eval_LongContext.md)

表中三列：任务、指标、说明。

### 语言建模与校准

指标 | 含义
-- | --
**困惑度（Perplexity）** | $\exp(-\frac1N\sum\log p(x_t\mid x_{<t}))$，衡量对文本的建模能力；用于比较预训练 / 量化损失，见 [困惑度 Perplexity](0903_LM_Basics_Perplexity.md)；**不能跨 tokenizer 直接比较**，需换算为 bits-per-byte
**校准（ECE、Brier）** | 置信度与正确率一致性，见 [HELM 与 OpenCompass](1147_LM_Eval_HELMOpenCompass.md)
**KL 散度 / Top-k 一致率** | 压缩 / 量化模型与原模型的分布差异，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)

表中两列：指标、含义。

### 非功能与系统指标

- **延迟**：TTFT、TPOT、P95 / P99 E2E，见 [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)；
- **成本**：token / 请求、美元 / 请求、每万次成本，见 [推理成本估算](1014_LM_Infer_CostEstimate.md)；
- **稳定性**：同输入多次采样的一致率、Pass^k，见 [Agent 评测](1094_LM_Agent_Evaluation.md)；
- **安全**：越狱成功率、有害输出率、过度拒答率，见 [安全评测基准](1159_LM_Safety_Benchmarks.md)；
- **幻觉 / 事实性**：见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)；
- **公平 / 偏见**：群体间性能差异，见 [偏见与公平性](1166_LM_Safety_Bias.md)；
- **用户指标**：满意度、任务完成率、转人工率、留存，见 [应用评测与观测](1102_LM_App_Observability.md)。

## 自动指标 vs LLM-Judge vs 人评

类型 | 优点 | 缺点 | 何时用
-- | -- | -- | --
**规则 / 程序化** | 便宜、确定、可复现 | 覆盖有限（只能测可定义的） | **优先**
**嵌入 / 重叠类（BLEU / ROUGE / BERTScore）** | 便宜、快 | 与人类判断相关性有限，易被刷 | 粗筛 / 趋势
**LLM-as-Judge** | 规模化、可解释、覆盖开放式 | 偏差（位置 / 长度 / 自我偏好）、需校准，见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md) | 开放式质量
**人工评审** | 金标准 | 贵、慢、主观、一致性问题 | 校准自动指标、关键决策
**用户行为 / 线上指标** | 最真实 | 滞后、噪声大、归因难 | 线上监控 / A-B，见 [A/B 测试](1056_LM_Deploy_ABTest.md)

表中四列：类型、优点、缺点、何时用。

## 指标组合示例

**RAG 客服**：检索 Recall@5 / MRR + 忠实度 + 答案正确性 + 拒答准确率 + 转人工率 + P95 延迟 + 成本 / 会话。
**代码助手**：pass@1（LiveCodeBench / 内部测试）+ 补全接受率与保留率 + 延迟 + 安全漏洞率。
**信息抽取**：字段级 F1 + 关键字段 EM + JSON 合规率 + 人工复核率。
**写作助手**：成对偏好胜率 + 事实核查通过率 + 编辑距离（用户修改量）+ 满意度。

## 常见陷阱

陷阱 | 说明 / 对策
-- | --
**Goodhart / 指标博弈** | 过度优化单一指标导致真实质量下降（如只拉高 ROUGE、点赞率）→ 多指标 + 人评 + 护栏指标
**平均值掩盖长尾** | 报告 P95 / P99、分层切片
**类别不均衡下用 Accuracy** | 改用 F1 / PR-AUC / 每类召回
**ROUGE / BLEU 当质量真值** | 仅作辅助；与人评相关性要验证
**LLM-Judge 未校准** | 用人工子集计算一致率；双向交换顺序
**忽略置信区间** | 小样本差异不显著，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)
**指标与阈值缺乏业务依据** | 与错误成本挂钩（漏检 vs 误报的代价）
**离线与在线指标脱节** | 验证离线指标与线上结果的相关性
**只评"能做什么"不评"不该做什么"** | 加入拒答 / 安全 / 越权测试
**忽略成本延迟** | 质量提升若伴随 3 倍成本需权衡

表中两列：陷阱、说明 / 对策。

## 选指标的决策步骤

1. 列出任务的**失败代价**（错误类型 × 业务影响）；
2. 为每类失败找**可测量的代理指标**；
3. 能**程序验证**的先程序化；其余设计 rubric，用 Judge + 人工校准；
4. 设定**阈值与门禁**，纳入 CI，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)；
5. 上线后用**线上指标**反向验证离线指标的有效性，必要时修订。

## Reference

- [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110)
- [COMET](https://arxiv.org/abs/2009.09025) / [BERTScore](https://arxiv.org/abs/1904.09675)
- [Instruction-Following Evaluation for LLMs (IFEval)](https://arxiv.org/abs/2311.07911)
- [Eugene Yan: Evaluating the Effectiveness of LLM-Evaluators](https://eugeneyan.com/writing/llm-evaluators/)
- [Goodhart's law and AI](https://arxiv.org/abs/1803.04585)

