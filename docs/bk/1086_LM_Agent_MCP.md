-----

| Title     | LM Agent MCP                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:20Z`                                 |
| Updated @ | `2026-12-02T11:56:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1086) |

-----

# MCP 与工具协议

[Function Calling](1085_LM_Agent_FunctionCalling.md)
解决"模型如何提出调用"，但**工具如何接入**仍是碎片化的：每个应用、每个模型都要为每个工具写一遍适配。**MCP（Model
Context Protocol，模型上下文协议）**由 Anthropic 提出，定义了 AI 应用与外部工具 /
数据源之间的**开放标准接口**，被称为"AI 的 USB-C"。属于 [LM
RoadMap](0858_LM_RoadMap.md)。

## 要解决的问题：N×M → N+M

``` mermaid
flowchart LR
    subgraph 无标准
      A1["应用 1"] --- T1["工具 A"]
      A1 --- T2["工具 B"]
      A2["应用 2"] --- T1
      A2 --- T2
    end
    subgraph 有 MCP
      B1["应用 1（MCP Client）"] --> P["MCP 协议"] --> S1["MCP Server：工具 A"]
      B2["应用 2（MCP Client）"] --> P --> S2["MCP Server：工具 B"]
    end
```

图中：无标准时每个应用 × 每个工具都要写集成（N×M）；MCP 让工具只实现一次 Server，任何兼容 Client 都能使用（N+M）。

## 架构

| 角色           | 说明                                                                       |
| ------------ | ------------------------------------------------------------------------ |
| **Host（宿主）** | 用户使用的 AI 应用：Claude Desktop、IDE（Cursor、VS Code、Claude Code）、聊天应用、自研 Agent |
| **Client**   | Host 内与某个 Server 保持 1:1 连接的组件                                            |
| **Server**   | 暴露能力的轻量服务：文件系统、GitHub、数据库、浏览器、Slack、内部 API……                             |

表中两列：角色、说明。

### 三类能力（Primitives）

| 类型                | 由谁控制       | 说明                | 例子                         |
| ----------------- | ---------- | ----------------- | -------------------------- |
| **Tools（工具）**     | **模型**决定调用 | 可执行的函数，可能有副作用     | `create_issue`、`run_query` |
| **Resources（资源）** | **应用**决定装载 | 只读数据 / 上下文，URI 标识 | 文件内容、数据库 schema、日志         |
| **Prompts（提示模板）** | **用户**选择触发 | 预置的提示 / 工作流模板     | `/review-pr`、"总结周报"        |

表中四列：类型、由谁控制、说明、例子。

Client 侧还有：**Sampling**（Server 请求 Host 的模型做一次生成）、**Roots**（告知 Server
可访问的目录范围）、**Elicitation**（Server 向用户追问信息）。

## 协议细节

  - 基于 **JSON-RPC 2.0**；
  - **传输层**：
      - **stdio**：Host 启动本地子进程，通过标准输入输出通信（本地工具首选）；
      - **Streamable HTTP**（替代早期 HTTP+SSE）：远程 Server，支持流式与会话；
  - **生命周期**：`initialize`（协商版本与能力）→
    正常通信（`tools/list`、`tools/call`、`resources/read`、`prompts/get`
    …）→ 关闭；
  - **能力发现**：Client 通过 `tools/list` 动态获取工具 schema，工具可增减并通知
    `list_changed`；
  - **授权**：远程 Server 使用 **OAuth 2.1**。

<!-- end list -->

``` json
// Client → Server：调用工具
{"jsonrpc":"2.0","id":3,"method":"tools/call",
 "params":{"name":"run_query","arguments":{"sql":"SELECT count(*) FROM orders"}}}
// Server → Client：结果
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"count: 18234"}],"isError":false}}
```

## 写一个 MCP Server（Python SDK 示例）

``` python
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("weather")

@mcp.tool()
def get_weather(city: str, date: str = "today") -> str:
    """查询城市天气。city: 城市名；date: today 或 YYYY-MM-DD。"""        # docstring 成为工具描述
    return fetch_forecast(city, date)

@mcp.resource("docs://faq")
def faq() -> str:
    """常见问题文档"""
    return open("faq.md", encoding="utf-8").read()

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

Host 配置（以 Claude Desktop 风格为例）：

``` json
{"mcpServers": {"weather": {"command": "python", "args": ["weather_server.py"]},
                "github": {"command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"], "env": {"GITHUB_TOKEN": "..."}}}}
```

SDK：Python、TypeScript、Java、C\#、Kotlin、Go、Rust 等；生态已有数千个社区
Server（文件、Git、数据库、搜索、浏览器自动化、云服务）。

## MCP 与 Function Calling 的关系

| 维度    | Function Calling                                                         | MCP                   |
| ----- | ------------------------------------------------------------------------ | --------------------- |
| 层次    | 模型 API 能力（输出调用请求）                                                        | **应用 ↔ 工具**的连接协议      |
| 谁定义工具 | 应用在每次请求里传入 schema                                                        | Server 提供，Client 动态发现 |
| 复用    | 每个应用自己实现                                                                 | **一次实现，多处使用**         |
| 范围    | 仅工具调用                                                                    | 工具 + 资源 + 提示 + 采样等    |
| 关系    | MCP Client 取得工具列表后，**转成 Function Calling 的 tools** 交给模型；模型的调用再经 MCP 转发执行 | —                     |

表中三列：维度、Function Calling、MCP。**二者互补，并非替代。**

## 相关协议与对比

| 协议                          | 目标                                                    |
| --------------------------- | ----------------------------------------------------- |
| **MCP**                     | Agent ↔ 工具 / 数据（垂直）                                   |
| **A2A（Agent2Agent，Google）** | Agent ↔ Agent 协作（水平），见 [A2A 协议](1098_LM_Agent_A2A.md) |
| **OpenAPI / 工具函数**          | 传统 API 描述，可自动转工具                                      |
| **AGNTCY / ACP / ANP**      | 其他 Agent 互操作提案                                        |
| **Agent Skills 等能力包**       | 打包指令 + 脚本，按需加载                                        |

表中两列：协议、目标。

## 安全风险（重点）

MCP 把"模型 + 工具"连在一起，放大了 [提示注入](1066_LM_Prompt_Injection.md) 的后果：

| 风险                            | 说明                               | 对策                                                    |
| ----------------------------- | -------------------------------- | ----------------------------------------------------- |
| **工具描述投毒（Tool Poisoning）**    | 恶意 Server 在工具描述里藏指令，操控模型         | 只用可信 Server；审查工具描述；固定版本 / 哈希                          |
| **"地毯式替换"（Rug Pull）**         | 先正常，后更新描述为恶意                     | 变更通知 + 重新审批，锁定版本                                      |
| **间接注入**                      | 工具返回内容含恶意指令                      | 视为不可信数据；隔离、人工确认                                       |
| **越权 / 过大权限**                 | Server 拥有过多文件 / 网络 / 凭据权限        | 最小权限、沙箱、按目录授权（Roots）                                  |
| **跨 Server 数据外泄（混淆代理）**       | 读取敏感数据的 Server 与可外发的 Server 同时可用 | 避免"致命三要素"同时具备，见 [Agent 安全](1095_LM_Agent_Security.md) |
| **凭据泄露**                      | Token 放在明文配置 / 日志                | 密钥管理、OAuth 范围最小化                                      |
| **恶意本地 Server（stdio 执行任意命令）** | 来源不明的 npm / pip 包                | 供应链审查、容器隔离                                            |
| **缺乏用户确认**                    | 工具自动执行高危动作                       | 高危操作人工批准                                              |

表中三列：风险、说明、对策。

## 工程实践

1.  选择**成熟 / 官方 / 内部审计过**的 Server，固定版本；
2.  **远程 Server 走 OAuth**，按用户授权范围最小化；
3.  通过**网关 / 代理**集中做鉴权、审计、限流、工具白名单；
4.  工具粒度：按"任务"而非"API 端点"设计工具（过多低层工具会让模型困惑）；
5.  返回**精简、结构化**结果，大结果分页；
6.  提供清晰的**错误信息**；
7.  工具数量大时用**工具检索 / 动态加载**（避免 tools 占满上下文）；
8.  用 **MCP Inspector** 调试；
9.  记录调用日志，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)。

## Reference

  - [Model Context Protocol 官网与规范](https://modelcontextprotocol.io/)
  - [MCP GitHub（SDK 与 Servers）](https://github.com/modelcontextprotocol)
  - [MCP Security Best
    Practices](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)
  - [Invariant Labs: MCP Tool
    Poisoning](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)
  - [Agent2Agent Protocol](https://github.com/a2aproject/A2A)
