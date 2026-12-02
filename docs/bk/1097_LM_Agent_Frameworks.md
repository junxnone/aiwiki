-----

| Title     | LM Agent Frameworks                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:59Z`                                 |
| Updated @ | `2026-12-02T11:56:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1097) |

-----

# Multi-Agent 框架 AutoGen CrewAI

构建 Agent 系统有一批开源框架：从**编排底层**（LangGraph）到**多 Agent
协作**（AutoGen、CrewAI）再到**厂商 SDK**（OpenAI Agents SDK、Claude
Agent SDK）。本文比较其设计理念与选型。属于 [LM RoadMap](0858_LM_RoadMap.md)，协作模式见 [多
Agent 协作](1089_LM_Agent_MultiAgent.md)。

## 框架一览

| 框架                                        | 核心抽象                                                                                                        | 特点                                                                                                 |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **LangGraph（LangChain）**                  | **状态图**：节点、边、共享状态                                                                                           | 控制力强、支持循环 / 条件 / 检查点 / 人在回路 / 时间旅行；适合生产级自定义流程，见 [工作流编排](1090_LM_Agent_Workflow.md)                 |
| **AutoGen（微软）**                           | **对话式多 Agent**：Agent 之间通过消息交流；v0.4 起为**事件驱动 Actor 架构**，分层 API（Core / AgentChat / Extensions）、AutoGen Studio | 灵活的群聊、可扩展、跨语言（.NET / Python）；研究友好。**微软已将 AutoGen 与 Semantic Kernel 合并为 Microsoft Agent Framework** |
| **CrewAI**                                | **角色（Role）+ 任务（Task）+ 团队（Crew）+ 流程（Process）**                                                               | 上手最快、直观（"给每个 Agent 一个角色 / 目标 / 背景故事"）；顺序 / 层次流程；Flows 用于确定性编排                                      |
| **OpenAI Agents SDK**（前身 Swarm）           | Agent、**Handoffs（交接）**、Guardrails、Sessions、Tracing                                                          | 极简；原生支持工具 / 交接 / 护栏 / 内置追踪；偏 OpenAI 生态但可接入其他模型                                                     |
| **Claude Agent SDK**                      | 与 Claude Code 同一套 Agent 循环、工具、上下文管理、子 Agent、MCP                                                             | 面向编码与通用自动化 Agent；强调上下文工程与权限控制                                                                      |
| **LlamaIndex（Workflows / AgentWorkflow）** | 事件驱动步骤                                                                                                      | 数据 / RAG 密集型 Agent 友好，见 [LangChain 与 LlamaIndex](1099_LM_App_LangChain.md)                         |
| **Semantic Kernel**                       | Kernel + 插件 + Planner / Process                                                                             | .NET / Java / Python，企业集成                                                                          |
| **smolagents（Hugging Face）**              | **CodeAgent**：用代码作为行动                                                                                       | 极简（约千行）、安全执行选项，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)                                          |
| **MetaGPT / ChatDev**                     | 模拟软件公司的角色流水线（产品经理、架构师、工程师）                                                                                  | 软件开发多 Agent 研究范式                                                                                   |
| **Google ADK（Agent Development Kit）**     | 层次化 Agent、工作流 Agent、A2A                                                                                     | 与 Gemini / Vertex 集成，见 [A2A 协议](1098_LM_Agent_A2A.md)                                              |
| **Dify / Coze / n8n / Flowise / FastGPT** | 可视化拖拽编排                                                                                                     | 低代码，业务人员友好                                                                                         |

表中三列：框架、核心抽象、特点。

## 设计理念对比

``` mermaid
flowchart LR
    A["显式控制：你定义图 / 流程（LangGraph、Workflow）"] --- B["角色协作：定义角色与目标，框架编排对话（CrewAI、AutoGen）"] --- C["模型驱动：给工具和指令，模型自己编排（Agents SDK、Claude Agent SDK）"]
```

图中：从左到右，控制权逐步从开发者转向模型；越靠左越可预测，越靠右越灵活但越难控。

## 重点框架速览

### LangGraph

``` python
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
g = StateGraph(State)
g.add_node("plan", plan); g.add_node("research", research); g.add_node("write", write)
g.add_edge(START, "plan"); g.add_edge("plan", "research")
g.add_conditional_edges("research", should_continue, {"more": "research", "done": "write"})
g.add_edge("write", END)
app = g.compile(checkpointer=MemorySaver(), interrupt_before=["write"])     # 持久化 + 人工审批点
```

优势：明确的状态、可恢复、可观察（LangSmith）、适合复杂生产流程。

### CrewAI

``` python
from crewai import Agent, Task, Crew, Process
researcher = Agent(role="行业研究员", goal="收集并核验关于{topic}的最新信息", backstory="十年行业分析经验", tools=[search])
writer = Agent(role="技术作者", goal="把研究结果写成面向工程师的简报", backstory="擅长清晰表达")
t1 = Task(description="调研 {topic}", expected_output="要点列表 + 来源", agent=researcher)
t2 = Task(description="撰写简报", expected_output="800 字 Markdown", agent=writer, context=[t1])
crew = Crew(agents=[researcher, writer], tasks=[t1, t2], process=Process.sequential)
result = crew.kickoff(inputs={"topic": "推理模型"})
```

优势：概念直观、快速出原型；局限：复杂控制流需用 Flows，底层灵活度相对低。

### AutoGen

``` python
from autogen_agentchat.agents import AssistantAgent
from autogen_agentchat.teams import RoundRobinGroupChat
from autogen_agentchat.conditions import TextMentionTermination
coder = AssistantAgent("coder", model_client=client, system_message="编写 Python 代码。")
reviewer = AssistantAgent("reviewer", model_client=client, system_message="审查代码，通过时回复 APPROVE。")
team = RoundRobinGroupChat([coder, reviewer], termination_condition=TextMentionTermination("APPROVE"))
await team.run(task="实现一个 LRU 缓存")
```

优势：多 Agent 对话模式丰富（群聊、辩论、嵌套）、代码执行集成；注意**对话式易失控**，需终止条件与预算。

### OpenAI Agents SDK

``` python
from agents import Agent, Runner, handoff, function_tool
@function_tool
def refund(order_id: str) -> str: ...
billing = Agent(name="Billing", instructions="处理账单与退款。", tools=[refund])
triage = Agent(name="Triage", instructions="判断问题类型并交接。", handoffs=[billing])
result = await Runner.run(triage, "我要退款，订单 A123")
```

优势：极简、**Handoff** 模式清晰、内置 Guardrails 与 Tracing。

## 选型建议

| 场景                        | 推荐                                              |
| ------------------------- | ----------------------------------------------- |
| 需要**精确控制、可恢复、可审计**的生产流程   | **LangGraph**（或自写工作流 + Temporal）                |
| 快速原型 / 角色式团队协作            | **CrewAI**                                      |
| 研究多 Agent 对话行为、群聊 / 辩论    | **AutoGen**（或 Microsoft Agent Framework）        |
| 客服分流 / 交接式                | **OpenAI Agents SDK**（Handoffs）                 |
| 编码 / 通用自动化 Agent，强调上下文与权限 | **Claude Agent SDK**                            |
| 数据 / RAG 密集               | **LlamaIndex Workflows**                        |
| .NET / 企业集成               | **Semantic Kernel / Microsoft Agent Framework** |
| 代码即行动、极简                  | **smolagents**                                  |
| 业务人员低代码                   | **Dify / Coze / n8n**                           |

表中两列：场景、推荐。

## 选框架的考量

1.  **从简单开始**：Anthropic 建议先**直接调用 LLM
    API**，理解底层循环，再决定是否引入框架——框架增加抽象层，可能掩盖提示与响应，增加调试难度，见
    [Agent 架构与规划](1087_LM_Agent_Architecture.md)；
2.  **控制力 vs 便利**：生产系统通常需要显式状态与可恢复性；
3.  **可观测性**：是否支持追踪（OpenTelemetry、LangSmith、Langfuse），见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
4.  **模型 / 工具生态**：是否支持多模型、MCP（见 [MCP
    与工具协议](1086_LM_Agent_MCP.md)）、你的向量库与工具；
5.  **人在回路 / 持久化 / 长任务**能力；
6.  **安全**：沙箱、权限、护栏支持，见 [Agent 安全](1095_LM_Agent_Security.md)；
7.  **成熟度与社区**：版本稳定性、文档、更新频率（该领域演进极快，API 常变）；
8.  **可移植性**：避免深度绑定，业务逻辑与框架解耦；
9.  **性能与成本**：框架额外的 LLM 调用与提示开销；
10. **团队技能**：语言与现有技术栈。

## 常见陷阱

1.  为简单任务引入重型多 Agent 框架（过度工程）；
2.  对话式多 Agent 无终止条件，成本失控；
3.  框架隐藏了实际提示，难以优化与排错；
4.  框架升级导致破坏性变更；
5.  忽略评测：没有任务集就无法比较框架 / 配置，见 [Agent 评测](1094_LM_Agent_Evaluation.md)；
6.  把"角色扮演"当作能力提升的灵丹妙药。

## Reference

  - [LangGraph](https://langchain-ai.github.io/langgraph/)
  - [AutoGen](https://microsoft.github.io/autogen/) / [Microsoft Agent
    Framework](https://github.com/microsoft/agent-framework)
  - [CrewAI](https://docs.crewai.com/)
  - [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
  - [Claude Agent
    SDK](https://docs.anthropic.com/en/docs/claude-code/sdk)
  - [Anthropic: Building Effective
    Agents](https://www.anthropic.com/engineering/building-effective-agents)
