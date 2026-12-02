-----

| Title     | LM Agent A2A                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:57:02Z`                                 |
| Updated @ | `2026-12-02T11:57:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1098) |

-----

# A2A 协议

**A2A（Agent2Agent Protocol）**由 Google 发起（现由 Linux Foundation
托管），定义了**不同厂商、不同框架构建的 Agent 之间互相发现、通信与协作**的开放标准。与
[MCP](1086_LM_Agent_MCP.md)（Agent 连接工具）互补：**MCP 是 Agent ↔ 工具，A2A 是 Agent
↔ Agent。** 属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 要解决的问题

企业里会有许多独立开发的 Agent（HR Agent、IT Agent、财务 Agent、供应商的
Agent……），它们用不同框架（LangGraph、CrewAI、ADK、AutoGen）、运行在不同系统，且是**不透明的黑盒**（不愿暴露内部提示、记忆与工具）。需要一个标准让它们：

1.  **发现**彼此的能力；
2.  **协商**交互方式（文本、表单、文件、流）；
3.  **协作完成长任务**（可能耗时数小时到数天）；
4.  **安全**地交换信息，而无需共享内部实现。

<!-- end list -->

``` mermaid
flowchart LR
    U["用户 / 客户端 Agent"] -- "A2A" --> A["远程 Agent A：差旅"]
    U -- "A2A" --> B["远程 Agent B：财务"]
    A -- "MCP" --> TA["工具：订票 API"]
    B -- "MCP" --> TB["工具：ERP 系统"]
```

图中：Agent 之间用 A2A 协作；每个 Agent 内部再用 MCP 接入自己的工具——两层协议分工明确。

## 核心概念

| 概念                                | 说明                                                                                                                |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **A2A Client / Server（远程 Agent）** | 发起任务的一方 / 提供能力的一方                                                                                                 |
| **Agent Card**                    | 远程 Agent 的"名片"：JSON 文档，通常在 `/.well-known/agent.json`，描述名称、描述、端点 URL、**技能（skills）**、支持的输入输出模态、认证方式、能力（是否支持流式 / 推送） |
| **Task（任务）**                      | 协作的基本工作单元，有**唯一 ID 与生命周期状态**：`submitted → working → input-required → completed / failed / canceled`               |
| **Message（消息）**                   | 一轮交互，角色为 `user` / `agent`，由多个 **Part** 组成                                                                         |
| **Part**                          | 内容单元：文本（`TextPart`）、文件（`FilePart`，内联或 URI）、结构化数据（`DataPart`，JSON）                                                 |
| **Artifact（产物）**                  | 任务的**输出结果**（文档、图片、表格），由 Part 组成，可流式生成                                                                             |
| **Context / contextId**           | 把相关任务与消息归到同一会话上下文                                                                                                 |

表中两列：概念、说明。

## 交互流程

``` mermaid
sequenceDiagram
    participant C as 客户端 Agent
    participant R as 远程 Agent
    C->>R: GET /.well-known/agent.json（发现能力）
    R-->>C: Agent Card
    C->>R: message/send 或 message/stream（创建任务）
    R-->>C: Task 状态 working（可流式更新 / 推送通知）
    R-->>C: 状态 input-required（需要更多信息）
    C->>R: 追加 message（补充信息）
    R-->>C: Task completed + Artifact（结果）
```

图中：先发现（Agent Card），再发起任务；任务可经历"需要输入"的多轮交互，最终返回产物。

### 交互模式

  - **同步请求 / 响应**：短任务；
  - **流式（SSE）**：任务状态与产物增量更新，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)；
  - **异步推送通知（Webhook）**：**长时间运行任务**，完成后回调，见
    [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)；
  - **多轮**：`input-required` 让远程 Agent 向客户端追问。

### 技术栈

  - 传输：**HTTP(S)**；协议：**JSON-RPC 2.0**（也有 gRPC / REST 绑定）；流式：SSE；
  - **认证授权**：与 OpenAPI 对齐的方案（API Key、OAuth 2.0、OIDC、mTLS）在 Agent Card
    中声明；企业级：身份传递、最小权限；
  - **不透明（Opaque）执行**：Agent 之间**只交换消息与产物**，无需共享内部记忆、提示或工具实现，保护知识产权与安全。

<!-- end list -->

``` json
// Agent Card（示意）
{"name": "差旅规划 Agent", "description": "根据行程与预算规划机票与酒店",
 "url": "https://travel.example.com/a2a", "version": "1.0",
 "capabilities": {"streaming": true, "pushNotifications": true},
 "defaultInputModes": ["text/plain"], "defaultOutputModes": ["application/json", "text/plain"],
 "skills": [{"id": "plan_trip", "name": "行程规划", "description": "生成多日行程与预算", "tags": ["travel"], "examples": ["规划 5 月东京 4 日游，预算 2 万"]}],
 "securitySchemes": {"oauth": {"type": "oauth2"}}}
```

## 与 MCP 的区别

| 维度   | MCP                               | A2A                            |
| ---- | --------------------------------- | ------------------------------ |
| 关系   | Agent ↔ **工具 / 数据源**              | Agent ↔ **Agent**              |
| 被调用方 | 通常是**确定性函数 / 服务**（有明确输入输出 schema） | **自主的、有状态的 Agent**，可多轮协商、长时间运行 |
| 交互形态 | 请求—响应的工具调用、资源读取                   | 任务生命周期、消息、产物、流式、推送             |
| 透明度  | 工具行为可预期                           | **不透明**：内部实现不暴露                |
| 发现   | 配置 Server 列表；`tools/list`         | **Agent Card**                 |
| 典型场景 | 查数据库、读文件、调 API                    | 把"订差旅"整个子任务委托给另一个 Agent        |

表中三列：维度、MCP、A2A。**常见组合：编排 Agent 用 A2A 委托子 Agent，子 Agent 用 MCP 调工具。**

## 与多 Agent 框架的关系

框架内部的多 Agent（同一进程 / 同一框架，见 [Multi-Agent 框架 AutoGen
CrewAI](1097_LM_Agent_Frameworks.md)）与 A2A 的**跨组织 / 跨框架 / 跨网络**协作互补：A2A
让"CrewAI 写的 Agent"与"LangGraph 写的 Agent"互操作。主流框架（Google
ADK、LangGraph、CrewAI、Semantic Kernel、AutoGen 等）已提供 A2A 适配。

## 安全考量

| 风险                             | 对策                                                                  |
| ------------------------------ | ------------------------------------------------------------------- |
| **不可信的远程 Agent 返回恶意内容 / 注入指令** | 视其输出为**不可信数据**，见 [提示注入与防护](1066_LM_Prompt_Injection.md)             |
| **冒充 / 伪造 Agent Card**         | 校验域名与签名（Agent Card 签名）、TLS / mTLS、可信注册中心                            |
| **权限扩散（链式委托）**                 | 令牌受众与范围收窄；**身份在委托链中传递且不放大**，见 [Agent 安全](1095_LM_Agent_Security.md) |
| **数据泄露**                       | 只传最小必要信息；数据分类；审计                                                    |
| **拒绝服务 / 成本**                  | 限流、配额、任务超时                                                          |
| **任务劫持（taskId 猜测）**            | 授权校验、不可预测 ID                                                        |
| **合规与责任归属**                    | 完整审计链：谁委托谁、做了什么                                                     |

表中两列：风险、对策。

## 落地建议

1.  **先明确边界**：哪些能力封装为独立 Agent 对外服务，哪些只是内部函数（后者用 MCP / 函数调用即可）；
2.  为每个 Agent 写好 **Agent Card**（技能描述清晰、示例丰富，便于路由选择）；
3.  **长任务**务必支持 `taskId` 查询、取消、推送通知；
4.  统一**认证与审计**；建立 **Agent 注册中心**（发现与治理）；
5.  对外部 Agent 的输出做**校验与隔离**；
6.  追踪跨 Agent 的调用链（OpenTelemetry trace 贯穿），见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
7.  评估端到端任务成功率与成本，见 [Agent 评测](1094_LM_Agent_Evaluation.md)。

## 现状

A2A 于 2025 年发布，后捐赠给 Linux Foundation；与 IBM 的 **ACP**（Agent Communication
Protocol）等合并 / 对齐。Agent 互操作协议仍在快速演进（另有 ANP、AGNTCY 等），具体字段与 API
以**最新规范**为准。

## Reference

  - [A2A Protocol 官网](https://a2a-protocol.org/)
  - [A2A GitHub](https://github.com/a2aproject/A2A)
  - [Google: Announcing the Agent2Agent
    Protocol](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)
  - [MCP 与 A2A 的关系](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)
  - [A Survey of Agent Interoperability
    Protocols](https://arxiv.org/abs/2505.02279)
