-----

| Title     | LM Agent Workflow                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:33Z`                                 |
| Updated @ | `2026-12-02T11:56:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1090) |

-----

# 工作流编排

很多业务场景的流程是**确定的**：分类 → 检索 → 生成 → 校验 → 入库。把这些步骤用**工作流（Workflow）**显式编排，比让
Agent 自主决定更**可预测、可测试、成本可控**。属于 [LM RoadMap](0858_LM_RoadMap.md)，Agent
对照见 [Agent 架构与规划](1087_LM_Agent_Architecture.md)。

## Workflow vs Agent

| 维度      | Workflow（编排）   | Agent（自主） |
| ------- | -------------- | --------- |
| 控制流     | **代码 / 图预先定义** | LLM 动态决定  |
| 可预测性    | 高              | 低         |
| 延迟 / 成本 | 可估算、较低         | 不确定、较高    |
| 调试      | 容易（每个节点可单测）    | 困难        |
| 灵活性     | 只处理预设路径        | 能应对开放式问题  |
| 适用      | 流程固定、可靠性要求高    | 步骤事先未知    |

表中三列：维度、Workflow、Agent。**多数生产系统是"工作流为骨架，局部嵌入有限自主的 Agent 节点"。**

## 基础编排模式

``` mermaid
flowchart LR
    subgraph 提示链
      A1["步骤1：抽取"] --> A2["校验（Gate）"] --> A3["步骤2：生成"]
    end
    subgraph 路由
      R0["分类器"] --> RA["流程 A"]
      R0 --> RB["流程 B"]
    end
    subgraph 并行
      P0["输入"] --> P1["分支1"]
      P0 --> P2["分支2"]
      P1 --> PJ["汇聚"]
      P2 --> PJ
    end
    subgraph 评估者-优化者
      G["生成"] --> E["评审"] --> G
    end
```

图中：四种基础模式——提示链、路由、并行、评估者-优化者；组合它们可构成大多数应用。

| 模式                       | 说明                                  | 例子                                                          |
| ------------------------ | ----------------------------------- | ----------------------------------------------------------- |
| **提示链（Prompt Chaining）** | 把任务拆成固定顺序的 LLM 调用，中间可加**校验门（Gate）** | 先生成大纲，校验后再写正文；翻译 → 校对                                       |
| **路由（Routing）**          | 先分类，再进入专用流程 / 专用模型                  | 客服：退款 / 技术 / 咨询分流，见 [多模型路由](1055_LM_Deploy_ModelRouting.md) |
| **并行化（Parallelization）** | **分段**（独立子任务并发）或**投票**（同一任务多次）      | 多维度审核；多次采样，见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md)  |
| **编排者—工作者**              | 动态拆解子任务（有限自主）                       | 多文件代码改动，见 [多 Agent 协作](1089_LM_Agent_MultiAgent.md)         |
| **评估者—优化者**              | 生成—评审循环直至达标                         | 文案、代码质量                                                     |
| **Map-Reduce**           | 分块并行处理再汇总                           | 长文档摘要，见 [提示压缩与长文本](1071_LM_Prompt_Compression.md)           |

表中三列：模式、说明、例子。

## 状态机 / 图编排

用**有向图**表示流程：节点是步骤（LLM 调用 / 工具 / 代码 / 人工审批），边是转移（可带条件），显式维护**共享状态**。

  - **LangGraph**：以图和状态为核心，支持循环、条件边、检查点（持久化与恢复）、人在回路（`interrupt`）、时间旅行调试；
  - **LlamaIndex Workflows**：事件驱动的步骤；
  - **Haystack Pipelines**、**Semantic Kernel Process**、**Prefect /
    Airflow / Dagster**（数据工作流，也可编排
    LLM）、**Temporal**（持久化执行，长流程与重试）、**Dify
    / Coze / n8n / Flowise / FastGPT 等可视化编排**；
  - 云平台：AWS Step Functions、Azure Logic Apps / Durable Functions。

<!-- end list -->

``` python
# LangGraph 极简示例：分类 → 路由 → 处理
from langgraph.graph import StateGraph, END
from typing import TypedDict
class S(TypedDict): question: str; kind: str; answer: str
def classify(s): return {"kind": llm_classify(s["question"])}
def faq(s):      return {"answer": rag_answer(s["question"])}
def human(s):    return {"answer": escalate(s["question"])}
g = StateGraph(S)
g.add_node("classify", classify); g.add_node("faq", faq); g.add_node("human", human)
g.set_entry_point("classify")
g.add_conditional_edges("classify", lambda s: s["kind"], {"faq": "faq", "complex": "human"})
g.add_edge("faq", END); g.add_edge("human", END)
app = g.compile()
```

## 关键工程能力

| 能力                        | 说明                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------ |
| **状态管理与持久化**              | 每步保存状态（检查点），崩溃可恢复；支持暂停 / 恢复，见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)               |
| **条件分支与循环**               | 基于校验结果重试 / 回退；设**最大循环次数**                                                            |
| **重试与退避、超时、回退（fallback）** | LLM / 工具调用失败的容错；备用模型，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)                       |
| **人在回路（HITL）**            | 在审批、澄清、纠错节点暂停等人输入                                                                    |
| **并发与限流**                 | 并行分支控制并发，遵守 API 速率，见 [计费与限流](1053_LM_Deploy_RateLimit.md)                            |
| **结构化中间结果**               | 节点间传结构化数据（JSON schema），而非自由文本，见 [输出格式 JSON 与结构化](1068_LM_Prompt_StructuredOutput.md) |
| **校验门（Guardrail）**        | 在关键节点校验输出（格式、规则、安全），失败则重试 / 升级                                                       |
| **幂等性**                   | 重试不应产生重复副作用                                                                          |
| **可观测**                   | 节点级追踪、耗时、token、错误，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)                    |
| **版本与灰度**                 | 工作流定义版本化，见 [灰度与回滚](1054_LM_Deploy_Canary.md)                                         |
| **成本控制**                  | 每个节点选合适模型（便宜模型做分类 / 抽取，强模型做难节点）                                                      |

表中两列：能力、说明。

## 设计建议

1.  **能用确定性代码就不用 LLM**（解析、计算、校验、格式转换）；
2.  **每个 LLM 节点职责单一**，提示短而清晰，便于测试与替换；
3.  **用小模型做分类 / 路由 / 抽取**，大模型留给关键推理；
4.  **在节点之间加校验**，尽早发现错误，避免错误向下游累积（可靠性 $p^n$ 问题，见 [Agent
    架构与规划](1087_LM_Agent_Architecture.md)）；
5.  **对每个节点单独评测**（输入输出对），再做端到端评测，见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)；
6.  需要自主性时，把 Agent 限制在**有限范围的节点内**（有最大步数与工具白名单）；
7.  流程图 / 状态机**文档化**，便于业务方理解与审计；
8.  对长流程保留**中间产物**，支持从任意节点重跑。

## 典型工作流示例：客服工单自动处理

``` mermaid
flowchart TD
    A["收到工单"] --> B["意图分类（小模型）"]
    B --> C{"类别"}
    C -- "FAQ" --> D["RAG 检索 + 生成答复"] --> E["质检节点：是否有据 / 语气合规"]
    C -- "退款" --> F["调用订单 API 查询"] --> G["规则引擎判定"] --> H["生成答复"]
    C -- "投诉 / 复杂" --> I["转人工，附摘要与建议"]
    E -- "通过" --> J["发送"]
    E -- "不通过" --> D
    H --> J
```

图中：分类后分流；FAQ 路径带质检回路，退款路径用规则 API 保证确定性，复杂情况转人工。

## 常见陷阱

1.  把所有逻辑塞进一个"超级提示"，难以调试；
2.  工作流过度复杂 / 分支过多，维护困难；
3.  缺少校验与重试上限，导致卡死或无限循环；
4.  状态不持久化，失败后只能从头开始；
5.  对 LLM 节点没有单测与回归；
6.  过早使用重型框架，增加不必要的抽象。

## Reference

  - [Anthropic: Building Effective
    Agents（Workflows）](https://www.anthropic.com/engineering/building-effective-agents)
  - [LangGraph](https://langchain-ai.github.io/langgraph/)
  - [Temporal for AI agents](https://temporal.io/)
  - [Dify](https://github.com/langgenius/dify) / [n8n](https://n8n.io/)
  - [Prompt Chaining（Prompting
    Guide）](https://www.promptingguide.ai/techniques/prompt_chaining)
