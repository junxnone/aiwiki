-----

| Title     | LM App Text2SQL                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:05:40Z`                                 |
| Updated @ | `2026-12-02T12:05:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1106) |

-----

# 数据分析与 Text2SQL

让非技术用户用**自然语言查询数据**：Text2SQL 把问题翻译成 SQL，数据分析 Agent 进一步完成**取数 → 计算 → 可视化
→ 解读**。属于 [LM RoadMap](0858_LM_RoadMap.md)，代码执行见
[代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)。

## Text2SQL 流程

``` mermaid
flowchart LR
    Q["自然语言问题"] --> S["Schema 链接：选相关表 / 列 / 值"] --> G["生成 SQL（带 schema + 示例）"] --> V["校验：语法、只读、权限、成本预估"] --> E["执行（只读副本）"] --> R["结果 → 解释 / 图表"]
    E -- "报错 / 空结果" --> F["自我修正：把错误回传给模型重写"]
    F --> G
```

图中：先在海量表中定位相关 schema，再生成并校验 SQL，执行失败时携带报错迭代修正。

## 关键难点与对策

| 难点            | 说明                                                | 对策                                                                                    |
| ------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Schema 规模** | 企业库有成百上千张表，放不进提示                                  | **Schema 链接 / 检索**：对表、列、描述建向量索引，检索相关子集；分层（库→表→列）                                      |
| **语义鸿沟**      | 列名晦涩（`c_amt_2`）、业务术语（"活跃用户"）无对应列                  | **语义层 / 数据字典**：表与列的业务描述、同义词、指标定义（"GMV = …"），见 [知识库构建流程](1082_LM_RAG_KnowledgeBase.md) |
| **值的对应**      | 用户说"北京"，库里是 `BJ`                                  | 对高基数列建值索引（实体匹配），提示中给出样例值                                                              |
| **复杂查询**      | 多表 JOIN、嵌套、窗口函数、时间区间（"近 30 天""同比"）                | 示例（few-shot，检索相似问题—SQL 对）、分解为 CTE、分步生成                                                |
| **歧义**        | "最好的产品"（销量？利润？评分？）                                | **澄清追问**或声明假设                                                                         |
| **方言差异**      | MySQL / PostgreSQL / Hive / ClickHouse / BigQuery | 在提示中指定方言与注意事项                                                                         |
| **正确性难评**     | SQL 能执行但语义错                                       | 结果集对比（Execution Accuracy）、业务抽检                                                        |

表中三列：难点、说明、对策。

### 提示组成

``` text
你是 {dialect} 专家。仅生成 SELECT 查询，不要修改数据。
# 相关表结构
CREATE TABLE orders (order_id BIGINT, user_id BIGINT, amount DECIMAL(12,2) COMMENT '订单金额，元', status VARCHAR COMMENT 'paid/refunded/cancelled', created_at TIMESTAMP);
-- 示例值：status ∈ {'paid','refunded','cancelled'}
# 业务口径
- "销售额" = 状态为 paid 的订单金额之和（不含退款）。
# 参考示例
问：上月销售额？ SQL：SELECT SUM(amount) FROM orders WHERE status='paid' AND created_at >= date_trunc('month', now() - interval '1 month') AND created_at < date_trunc('month', now());
# 问题
{question}
只输出 SQL。
```

## 方法与现状

  - **提示 + 检索 + 自我修正**（DIN-SQL、DAIL-SQL、CHESS、MAC-SQL）：分解、示例选择、执行反馈；
  - **微调专用模型**（Qwen2.5-Coder 系列、SQLCoder、Arctic-Text2SQL-R1：用 **GRPO +
    执行结果奖励**训练），小模型亦可高准确率，见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md)；
  - **基准**：**Spider**（跨库，已接近饱和）、**BIRD**（更贴近真实：大库、脏数据、外部知识，最高约 70%+
    执行准确率，人类 92.9%）、**Spider 2.0**（企业级工作流，难度高，通过率低）；
  - 结论：**学术基准上很高，真实企业库上仍需语义层 + 人工验证**。

## 数据分析 Agent

超出单条 SQL：

1.  **取数**：Text2SQL / API；
2.  **计算与处理**：用 Python（pandas）在**沙箱**中清洗、聚合、建模，见
    [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)；
3.  **可视化**：生成 matplotlib / Plotly / ECharts 配置，渲染后可让多模态模型自检图表；
4.  **解读**：用文字总结发现、异常、建议，**引用具体数字与口径**；
5.  **迭代探索**：根据结果提出下一个问题（计划—执行—反思循环），见
    [计划与反思](1091_LM_Agent_PlanReflect.md)；
6.  报告生成：Markdown / Notebook / 仪表盘。

常见产品 / 框架：ChatGPT Advanced Data
Analysis、Vanna、**WrenAI**、**DB-GPT**、LangChain SQL
Agent、LlamaIndex Text-to-SQL、Databricks Genie、Snowflake Cortex
Analyst、BI 厂商的"对话式分析"。

## 安全与治理（重点）

| 风险                                      | 对策                                                           |
| --------------------------------------- | ------------------------------------------------------------ |
| **破坏性 SQL**（`DROP / DELETE / UPDATE`）   | **只读账号 / 只读副本**；解析 SQL AST，白名单仅允许 `SELECT`；禁用多语句             |
| **越权访问数据**                              | 以**用户身份**连接数据库，利用行 / 列级权限（RLS / CLS）；不能用超级账号                 |
| **敏感列泄露（PII）**                          | 列级脱敏 / 屏蔽；对输出做 DLP                                           |
| **资源滥用**（全表扫描 / 笛卡尔积）                   | `EXPLAIN` 预估代价、超时、`LIMIT`、并发与配额                              |
| **SQL 注入（经提示）**：恶意用户让模型生成危险语句，或数据内容中含指令 | 视数据为不可信、校验 AST、最小权限，见 [提示注入与防护](1066_LM_Prompt_Injection.md) |
| **错误结论**                                | 展示 SQL 与口径供核验；关键决策人工复核；"置信度 / 假设"披露                          |
| **审计**                                  | 记录谁在何时问了什么、生成了什么 SQL                                         |

表中两列：风险、对策。**权限控制必须在数据库层强制**，不能依赖提示，见 [Agent
安全](1095_LM_Agent_Security.md)。

## 评估

  - **Execution Accuracy（EX）**：生成 SQL 与标准 SQL **执行结果一致**的比例（首选）；
  - Exact Match（EM）：SQL 结构匹配，过于严格；
  - **Valid Efficiency Score（VES）**：兼顾效率；
  - 业务评测集：真实问题 + 人工校验的答案，按难度分层，覆盖歧义与"不可回答"问题；
  - 在线：SQL 执行成功率、用户修改率、👍 率，见
    [应用评测与观测](1102_LM_App_Observability.md)、[代码与数学评测](1146_LM_Eval_CodeMath.md)。

## 落地建议

1.  **先建语义层**（指标口径、表 / 列描述、示例问答），比换更强的模型更有效；
2.  范围先**收窄**（几个主题域、几十张核心表）；
3.  对常用指标预置**经过验证的查询模板 / 视图**，LLM 负责选择与填参（更可靠）；
4.  展示 SQL + 结果 + 口径，支持用户**纠正并沉淀为示例**，见
    [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)；
5.  只读与权限强制；
6.  对歧义**追问**，不要猜；
7.  持续评测回归，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## Reference

  - [BIRD benchmark](https://arxiv.org/abs/2305.03111) /
    [Spider](https://arxiv.org/abs/1809.08887) /
    [Spider 2.0](https://arxiv.org/abs/2411.07763)
  - [DIN-SQL](https://arxiv.org/abs/2304.11015) /
    [DAIL-SQL](https://arxiv.org/abs/2308.15363)
  - [CHESS](https://arxiv.org/abs/2405.16755)
  - [Arctic-Text2SQL-R1](https://arxiv.org/abs/2505.20315)
  - [Vanna](https://github.com/vanna-ai/vanna) /
    [WrenAI](https://github.com/Canner/WrenAI)
