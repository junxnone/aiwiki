-----

| Title     | LM Agent Architecture                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:24Z`                                 |
| Updated @ | `2026-12-02T11:56:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1087) |

-----

# Agent 架构与规划

**LLM Agent**
是以大模型为"大脑"，能**感知环境、规划步骤、调用工具、观察结果并迭代**直到完成目标的系统。它把"单次问答"扩展为"自主完成任务的循环"。属于
[LM RoadMap](0858_LM_RoadMap.md)，基础见 [Function
Calling](1085_LM_Agent_FunctionCalling.md)、[ReAct
与思维树](1070_LM_Prompt_ReActToT.md)。

## 核心组件

``` mermaid
flowchart TD
    G["目标 / 用户输入"] --> B["大脑：LLM（推理、决策）"]
    B <--> P["规划 Planning：分解、反思"]
    B <--> M["记忆 Memory：短期（上下文）+ 长期（外部存储）"]
    B <--> T["工具 Tools：API、检索、代码、浏览器、其他 Agent"]
    T --> E["环境：外部世界 / 系统"]
    E --> B
```

图中：LLM 居中，通过规划、记忆、工具三类能力与环境交互并形成闭环。

| 组件         | 作用           | 参考                                                                                     |
| ---------- | ------------ | -------------------------------------------------------------------------------------- |
| **模型（大脑）** | 理解、推理、决策、生成  | 工具调用与长上下文能力强的模型                                                                        |
| **规划**     | 把目标拆成步骤，动态调整 | 见下文，[计划与反思](1091_LM_Agent_PlanReflect.md)                                              |
| **记忆**     | 保存上下文、历史与知识  | [Agent 记忆](1088_LM_Agent_Memory.md)、[长期记忆与个性化](1096_LM_Agent_LongTermMemory.md)        |
| **工具**     | 获取信息、执行动作    | [Function Calling](1085_LM_Agent_FunctionCalling.md)、[MCP 与工具协议](1086_LM_Agent_MCP.md) |
| **护栏与权限**  | 安全、预算、人工审批   | [Agent 安全](1095_LM_Agent_Security.md)                                                  |

表中三列：组件、作用、参考。

## 常见架构模式

| 模式                                | 做法                      | 适用                                                     |
| --------------------------------- | ----------------------- | ------------------------------------------------------ |
| **单次 + 工具（Tool-augmented LLM）**   | 一次调用，可能附带一两个工具          | 简单查询                                                   |
| **ReAct 循环**                      | 思考 → 行动 → 观察 → …，直到完成   | **通用基线**                                               |
| **Plan-and-Execute**              | 先制定完整计划，再逐步执行（可重规划）     | 步骤明确、长任务；减少反复思考成本                                      |
| **ReWOO**                         | 计划中用占位符引用未来结果，并行执行后一次汇总 | 降低 LLM 调用次数                                            |
| **Reflexion / 自我反思**              | 失败后写反思入记忆再试             | 需试错的任务，见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md) |
| **路由器（Router）**                   | 先分类再分派给不同流程 / 专家        | 多场景入口                                                  |
| **提示链 / 工作流（Workflow）**           | 固定的多步串联：分类→检索→生成→校验     | **可预测、可控**，见 [工作流编排](1090_LM_Agent_Workflow.md)        |
| **并行化**                           | 多个子任务并发 / 同一任务多次投票      | 加速与提质                                                  |
| **编排者—工作者（Orchestrator-Workers）** | 主 Agent 动态拆解并分派给子 Agent | 开放式复杂任务，见 [多 Agent 协作](1089_LM_Agent_MultiAgent.md)    |
| **评估者—优化者**                       | 一个生成，一个评审，循环改进          | 写作 / 代码质量                                              |
| **树 / 图搜索（ToT、LATS）**             | 搜索多条路径                  | 难规划问题                                                  |

表中三列：模式、做法、适用。

### Workflow 与 Agent 的区别（Anthropic 的划分）

  - **Workflow**：LLM 与工具按**预定义代码路径**编排，可预测、易测试；
  - **Agent**：LLM **自主决定**流程与工具使用，灵活但不可预测、成本与风险更高。

**建议**：从最简单的方案开始，**只在确实需要时才增加自主性**；多数业务场景用 Workflow（或有限自主的 Agent）就足够。

## 规划（Planning）

### 任务分解

  - 一次性分解（Plan-and-Solve）、分层分解（高层目标 → 子目标 → 动作）；
  - **Least-to-Most**：由简到难；
  - 带**依赖关系的计划图（DAG）**，可并行执行无依赖步骤（LLMCompiler）。

### 动态重规划

计划可能因工具失败、信息变化而失效：每步后评估"是否按计划进行"，必要时修改剩余计划。

### 终止条件与预算

  - 目标达成判断（自检 / 验证器）；
  - **最大步数、最大 token、超时、工具调用次数**，防止无限循环；
  - 无法完成时**优雅失败**并说明原因。

### 推理模型作为规划器

o1 / R1 / Claude 扩展思考等推理模型内化了规划与回溯，可作为 Agent 的"规划脑"，工具执行交由便宜模型 / 代码，见
[推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)。

## 关键设计原则

1.  **简单优先**：能用工作流 / 单次调用解决就不用复杂 Agent；
2.  **工具设计比提示更重要**：工具要清晰、少而精、面向任务、返回有用信息（ACI：Agent-Computer Interface
    的设计如同 UI 设计）；
3.  **透明可观察**：展示计划与每步行动，便于用户监督与调试；
4.  **人在回路**：在高风险节点加入审批 / 澄清；
5.  **环境反馈**：每步从环境获取"真实结果"（测试通过？页面变化？）而非仅靠模型自评；
6.  **上下文管理**：长任务要压缩 / 摘要 / 外存，见
    [上下文压缩](1013_LM_Infer_ContextCompression.md)；
7.  **可恢复**：持久化状态，崩溃后可续跑，见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)；
8.  **沙箱与最小权限**，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)；
9.  **评测驱动**：构建任务集，度量成功率、步数、成本，见 [Agent
    评测](1094_LM_Agent_Evaluation.md)。

## 成本与可靠性

Agent 的可靠性随步数**指数衰减**：设每步成功率为 $p$，$n$ 步任务整体成功率约为：

$$ P\_{\\text{success}}\\approx p^{n} $$

其中：$p$ 是单步成功率；$n$ 是需要连续正确的步数。例如
$p=0.95$、$n=20$：$0.95^{20}\\approx0.36$。因此要**缩短链路、增加校验与重试、使用确定性代码代替
LLM 步骤**，并在关键步加入验证器。

成本 ≈ 步数 × 每步 token（上下文随步累积），需设预算并监控，见
[成本优化与削峰](1059_LM_Deploy_CostOptimization.md)。

## 常见失败模式

1.  **循环 / 重复调用**同一工具；
2.  **规划过长 / 过度规划**；
3.  **工具参数错误**或选错工具（工具过多）；
4.  **上下文爆炸**导致遗忘早期指令；
5.  **过早宣告完成 / 幻觉完成**（没有真正验证）；
6.  **被工具返回内容注入**，见 [提示注入与防护](1066_LM_Prompt_Injection.md)；
7.  **错误累积**；
8.  **不知何时求助 / 澄清**。

## 框架

LangGraph、OpenAI Agents SDK、Claude Agent SDK、AutoGen、CrewAI、LlamaIndex
Agents、Semantic Kernel、smolagents、Dify / Coze 等，见 [Multi-Agent 框架
AutoGen CrewAI](1097_LM_Agent_Frameworks.md)、[LangChain 与
LlamaIndex](1099_LM_App_LangChain.md)。**框架不是必须**，可先用原生 API 理解底层循环。

## Reference

  - [Anthropic: Building Effective
    Agents](https://www.anthropic.com/engineering/building-effective-agents)
  - [Lilian Weng: LLM Powered Autonomous
    Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
  - [A Survey on LLM-based Autonomous
    Agents](https://arxiv.org/abs/2308.11432)
  - [ReWOO](https://arxiv.org/abs/2305.18323) /
    [LLMCompiler](https://arxiv.org/abs/2312.04511)
  - [LangGraph](https://langchain-ai.github.io/langgraph/)
