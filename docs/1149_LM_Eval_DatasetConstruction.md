---
Title | LM Eval DatasetConstruction
-- | --
Created @ | `2026-12-02T12:32:18Z`
Updated @| `2026-12-02T12:32:18Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1149)

---
# 评测集构建

通用榜单回答"模型整体强不强"，**自建评测集**回答"在**我的任务**上够不够好"。它是提示 / 模型 / 检索迭代的基础设施，也是 [测试与持续评估](1113_LM_App_ContinuousEval.md) 的数据底座。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 构建流程

```mermaid
flowchart LR
    A["定义任务与成功标准"] --> B["收集候选样本：真实 + 专家 + 合成"] --> C["标注：参考答案 / rubric / 偏好"] --> D["质检：一致性、去重、去泄漏"] --> E["分层与划分：开发 / 测试 / 回归 / 安全"] --> F["版本化与维护：持续补充失败案例"]
```

图中：评测集是"活的"数据资产，随线上失败案例持续迭代。

## 1. 定义任务与成功标准

- 明确**用户任务清单**（意图类型、输入形态、输出要求）；
- 为每类任务定义**"好"的标准**：事实正确？格式合规？语气？完整性？安全？写成可操作 rubric；
- 确定**指标与阈值**（如抽取字段 F1 ≥ 0.92；有据性 ≥ 95%）。

## 2. 样本来源

来源 | 优点 | 缺点 / 注意
-- | -- | --
**线上真实日志**（脱敏采样） | **分布最真实**，含长尾与脏输入 | 需标注、隐私合规，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)
**领域专家编写** | 质量高、覆盖关键与边界场景 | 成本高、规模小
**历史失败案例 / 投诉 / 事故** | **最有价值**：每个 bug 变成回归用例 | 分布偏向已知问题
**公开基准的子集** | 现成、可对比 | 与业务脱节；污染风险
**合成数据（LLM 生成）** | 规模大、可定向覆盖（难例、变体、多语言） | 偏容易 / 同质化 / 错误传播，须抽检
**对抗 / 红队样本** | 暴露弱点 | 见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)

表中三列：来源、优点、缺点 / 注意。**推荐组合**：真实采样为主 + 专家难例 + 失败案例回流 + 少量合成补缺。

### 合成评测数据的做法

- 从**文档生成问答**（RAG 评测）：LLM 读片段 → 生成问题与答案 → 过滤"过于贴近原文"的问题；
- **变体扩增**：改写、拼写错误、口语化、多语言、长度变化、加入干扰；
- **难度分层**：由强模型打分 / 用多个模型的通过率估难度；
- **多模型交叉**：用不同模型生成与过滤，降低单一模型偏差；
- **人工抽检**至少 10%–20%，发现系统性错误；
- 合成与真实分开统计，避免高估。

## 3. 标注

标注类型 | 适用 | 要点
-- | -- | --
**参考答案（gold）** | 抽取、分类、问答、翻译 | 允许**多个可接受答案 / 同义表述**
**评分标准（rubric）** | 开放生成 | 分维度（准确 / 完整 / 语气 / 格式）、分档定义与示例
**成对偏好** | 比较两版本 | 比绝对打分更稳定，见 [偏好数据采集与标注](0979_LM_FT_PreferenceData.md)
**检索相关性（相关片段 ID）** | RAG 检索评估 | 见 [RAG 评估](1076_LM_RAG_Evaluation.md)
**可执行断言** | 代码 / SQL / Agent | 单元测试、状态检查，**最可靠**
**应拒答标记** | 安全 / 无答案 | 含"不应回答"样本

表中三列：标注类型、适用、要点。

质量控制：

- **标注指南**（含正反例、边界）；多人标注取多数，计算**一致性（Cohen's κ / Krippendorff's α）**，低一致性说明题目或标准含糊；
- **黄金集**监控标注者质量；
- 标注者培训与校准会议；
- LLM 预标注 + 人工修正可提速，但警惕"确认偏差"（人倾向于接受模型建议）。

## 4. 质检：去重与去泄漏

- **去重**：精确 + 近似（MinHash / 嵌入相似度），避免同一题多次出现夸大结果；
- **与训练 / 提示示例 / 微调数据严格隔离**，防止评测泄漏，见 [评测集污染](1153_LM_Eval_Contamination.md)；
- 检查**答案泄漏**（题干里含答案线索）、**不可答问题被当可答**、**标签错误**；
- 对低置信 / 模型一致答错的题**复核**——常是标注错误（"模型对而标准错"）。

## 5. 规模、分层与划分

- **规模参考**：冒烟集 30–100 条（分钟级跑完）；回归集 200–1000；完整集数千；规模要能分辨你关心的差异——统计上，$n=200$、准确率 80% 的 95% 置信区间约 ±5.5%；
- **分层标签**：任务类型、难度、语言、输入长度、风险等级、来源——便于切片分析与发现局部退化；
- **划分**：**开发集（调提示用）/ 测试集（最终评估，不反复调）/ 回归集（历史 bug）/ 安全集（红队）**；
- 别在同一小集合上反复调优造成**过拟合评测集**；定期换新测试集。

最小可检测差异（两版本正确率比较，近似）：

$$
\delta_{\min}\approx(z_{1-\alpha/2}+z_{1-\beta})\sqrt{\frac{2\,\bar p(1-\bar p)}{n}}
$$

其中：$n$ 是每组样本数；$\bar p$ 是平均正确率；$z$ 是正态分位数（95% 置信 + 80% 功效约 2.8）。例：$n=300$、$\bar p=0.8$：$\delta_{\min}\approx2.8\sqrt{2\times0.16/300}\approx0.091$ ≈ 9 个百分点——**小评测集只能检出大差异**；用配对设计（同题对比，McNemar）可显著提高灵敏度。

## 6. 评分器设计

优先级：**可执行 / 规则 > 参考答案匹配 > LLM 评审 > 人工**（成本相反）。详见 [评测指标选取](1150_LM_Eval_MetricSelection.md)、[LLM-as-Judge](1151_LM_Eval_LLMJudge.md)。

## 7. 维护

- **失败案例回流**：线上差评 / 转人工 / 事故 → 复核标注 → 加入回归集，见 [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)；
- 定期**抽样新流量**补充，防止分布漂移；
- **版本化**（数据 + 评分器 + 配置），评测结果带数据集版本号；
- **下线过时样本**（政策 / 产品已变）；
- 记录每条样本的来源、标注者、难度、最后验证时间；
- 评测集本身要有**评审与变更流程**。

## 工具

- 数据管理与标注：Label Studio、Argilla、Langfuse / LangSmith Datasets、Braintrust、Weights & Biases；
- 合成：Ragas TestsetGenerator、LlamaIndex DatasetGenerator、DeepEval Synthesizer、Distilabel；
- 评测运行：promptfoo、lm-eval、Inspect AI、OpenCompass，见 [HELM 与 OpenCompass](1147_LM_Eval_HELMOpenCompass.md)。

## 常见陷阱

1. 评测集**太小 / 太简单 / 与线上分布不一致**；
2. 全用合成数据，结论过于乐观；
3. 标注标准含糊，一致性低；
4. 评测集泄漏进提示示例 / 微调数据；
5. 只给平均分，没有切片；
6. 不更新，评测集"过期"；
7. 过拟合评测集（反复针对调优）。

## Reference

- [Hamel Husain: Creating a LLM-as-a-Judge That Drives Business Results](https://hamel.dev/blog/posts/llm-judge/)
- [Eugene Yan: Task-Specific LLM Evals that Do & Don't Work](https://eugeneyan.com/writing/evals/)
- [Anthropic: Create strong empirical evaluations](https://docs.anthropic.com/en/docs/test-and-evaluate/develop-tests)
- [Ragas: Synthetic test data generation](https://docs.ragas.io/)
- [Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations](https://arxiv.org/abs/2411.00640)

