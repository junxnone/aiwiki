-----

| Title     | LM App Observability                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:05:25Z`                                 |
| Updated @ | `2026-12-02T12:05:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1102) |

-----

# 应用评测与观测

LLM
应用上线后，**"感觉不错"不是证据**。需要把\*\*评测（Evaluation）**与**观测（Observability）\*\*做成体系：离线保证上线前质量，线上持续发现问题，并反哺迭代。属于
[LM RoadMap](0858_LM_RoadMap.md)，基础设施层见 [可观测
日志指标追踪](1058_LM_Deploy_Observability.md)。

## 评测与观测的关系

``` mermaid
flowchart LR
    D["开发：提示 / 模型 / 检索变更"] --> O["离线评测：数据集 + 评分器"] --> G{"门禁通过？"}
    G -- "是" --> R["上线（灰度）"] --> L["线上观测：追踪、指标、反馈"] --> S["抽样评估 + 失败分析"] --> N["新用例入数据集"] --> O
    G -- "否" --> D
```

图中：离线评测是上线门禁；线上观测发现真实问题；失败案例沉淀回评测集，形成闭环。

## 离线评测

  - 数据集：真实采样 + 专家用例 + 历史故障 + 对抗；
  - 评分器：规则 / 精确匹配 / 单测 / LLM-as-Judge / 人工，见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)、[LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
  - 按场景的专项指标：RAG（忠实度、召回），见 [RAG
    评估](1076_LM_RAG_Evaluation.md)；Agent（成功率、Pass^k），见
    [Agent 评测](1094_LM_Agent_Evaluation.md)；
  - CI 集成与回归门禁，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## 线上观测的数据模型

### Trace / Span（追踪）

一次用户请求 = 一个 **Trace**，内部每个步骤 = **Span**，形成树：

``` mermaid
flowchart TD
    T["Trace：一次对话轮"] --> S1["Span: 输入审核"]
    T --> S2["Span: 查询改写（LLM）"]
    T --> S3["Span: 检索（向量库）"]
    T --> S4["Span: 重排"]
    T --> S5["Span: 生成（LLM）：模型、提示、响应、token、延迟、成本"]
    T --> S6["Span: 工具调用"]
    T --> S7["Span: 输出审核"]
```

图中：每个 Span 记录输入、输出、耗时、token、成本、错误；便于定位"哪一步慢 / 错 / 贵"。

每个 LLM Span
建议记录：模型与版本、**完整渲染后的提示**（脱敏）、响应、采样参数、`prompt/completion/cached
tokens`、TTFT / 总时长、`finish_reason`、成本、提示版本 ID、用户 / 会话
ID、标签（环境、功能、租户）。标准：**OpenTelemetry
GenAI 语义约定**。

### 会话（Session）与用户级

多轮对话按 `session_id` 聚合，分析整段体验（放弃、重复提问、转人工）。

## 核心观测指标

| 类别      | 指标                                                                                      |
| ------- | --------------------------------------------------------------------------------------- |
| **质量**  | 用户反馈（👍 / 👎、评论）、重新生成率、编辑率、转人工率、**抽样 Judge 评分**（有据性、相关性、有害性）、格式合规率、工具调用成功率                |
| **性能**  | TTFT、E2E 延迟 P50 / P95 / P99、各 Span 耗时、队列等待                                              |
| **成本**  | token / 请求、成本 / 请求 / 租户 / 功能 / 模型、缓存命中率，见 [成本优化与削峰](1059_LM_Deploy_CostOptimization.md) |
| **可靠性** | 错误率、超时、限流、重试、降级次数                                                                       |
| **安全**  | 护栏触发率、注入检测、越权拒绝、PII 命中                                                                  |
| **漂移**  | 输入主题 / 长度分布变化、输出长度与拒答率变化、嵌入分布漂移                                                         |

表中两列：类别、指标。

## 工具生态

| 工具                                                                                                                         | 特点                                                   |
| -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Langfuse**（开源 / 云）                                                                                                       | 追踪、提示管理、数据集与评测、成本分析、用户反馈                             |
| **LangSmith**                                                                                                              | LangChain 官方；追踪、评测、提示 Hub、在线评估                       |
| **Arize Phoenix / Arize AX**                                                                                               | OpenTelemetry 原生，评测、嵌入可视化                            |
| **Braintrust、W\&B Weave、Helicone、Traceloop / OpenLLMetry、MLflow Tracing、Datadog LLM Observability、Opik、Galileo、HoneyHive** | 各有侧重（评测、网关代理日志、APM 集成）                               |
| **自建**                                                                                                                     | OpenTelemetry + ClickHouse / Elasticsearch + Grafana |

表中两列：工具、特点。接入方式：**SDK 装饰器 / 回调**、**OTel 自动埋点**、**网关代理**（Helicone、LiteLLM
日志）。

``` python
# Langfuse 装饰器示例
from langfuse import observe, get_client
@observe()                                   # 自动记录输入输出、耗时、嵌套 Span
def answer(question: str):
    docs = retrieve(question)                # 内部带 @observe 的函数成为子 Span
    return generate(question, docs)
get_client().score_current_trace(name="user_feedback", value=1)        # 绑定用户反馈
```

## 在线评估

  - **抽样 + 异步 Judge**：对 1%–10% 流量打分（有据性 / 相关性 / 有害性），监控趋势与回归；
  - **规则型实时检查**：JSON 合法、引用存在、敏感词、长度；
  - **用户信号**：👍 / 👎、重试、复制、会话放弃；
  - **人工标注队列**：把低分 / 低置信 / 点踩的样本送到标注，持续补充评测集；
  - **异常检测**：成本 / 延迟 / 拒答率突变告警。

## 数据治理

  - **隐私**：提示与响应含个人 / 商业机密，**脱敏、采样、短期保留、访问审计**，见
    [隐私与数据泄露](1165_LM_Safety_Privacy.md)；
  - **保留策略**：元数据长期、原文短期；
  - **合规**：用户可选择不被记录；
  - **成本**：全量存原文昂贵，按需采样 / 压缩；
  - **回放**：保留足够信息以复现问题（提示版本、模型、参数、检索结果快照）。

## 从观测到改进

1.  **聚类失败样本**（嵌入 + 主题）发现系统性问题；
2.  区分原因：**知识缺口 / 检索失败 / 提示问题 / 模型能力 / 工具故障**，见 [RAG
    常见问题排查](1083_LM_RAG_Troubleshooting.md)；
3.  修复后**加入回归集**；
4.  用 A/B 验证，见 [A/B 测试](1056_LM_Deploy_ABTest.md)；
5.  高质量线上样本可用于**微调数据**，见 [微调数据构造](0961_LM_FT_DataConstruction.md)；
6.  定期复盘看板（质量 / 成本 / 延迟 / 安全）。

## 常见陷阱

1.  只监控服务健康（延迟 / 错误），**不监控质量**；
2.  没有记录提示版本，问题无法复现；
3.  日志含 PII 且无保护；
4.  评测集陈旧，与线上分布脱节；
5.  只依赖点赞率（稀疏且有偏）；
6.  Judge 未校准，分数噪声大；
7.  指标太多无人看，缺乏告警阈值与负责人。

## Reference

  - [OpenTelemetry GenAI Semantic
    Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
  - [Langfuse](https://langfuse.com/docs) /
    [LangSmith](https://docs.smith.langchain.com/)
  - [Arize Phoenix](https://docs.arize.com/phoenix)
  - [Hamel Husain: Your AI Product Needs
    Evals](https://hamel.dev/blog/posts/evals/)
  - [Eugene Yan: Patterns for Building LLM-based
    Systems](https://eugeneyan.com/writing/llm-patterns/)
