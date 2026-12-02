-----

| Title     | LM Agent FunctionCalling                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:17Z`                                 |
| Updated @ | `2026-12-02T11:56:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1085) |

-----

# Function Calling

**Function Calling（函数调用 / 工具调用）**让模型在需要时输出**结构化的工具调用请求**（函数名 + JSON
参数），由应用执行后把结果回传，模型再据此作答。它是 Agent、RAG 工具化、数据库 / API 集成的基础能力。属于
[LM RoadMap](0858_LM_RoadMap.md)，协议标准化见 [MCP
与工具协议](1086_LM_Agent_MCP.md)。

## 基本流程

``` mermaid
sequenceDiagram
    participant U as 用户
    participant A as 应用
    participant M as 模型
    participant T as 工具 / API
    U->>A: 问题："上海明天天气？"
    A->>M: messages + tools（函数 schema）
    M-->>A: tool_calls: get_weather({"city":"上海","date":"明天"})
    A->>T: 执行 get_weather
    T-->>A: {"temp":"22-28℃","cond":"多云"}
    A->>M: 追加 tool 消息（结果）
    M-->>A: 最终回答："明天上海多云，22–28℃"
    A-->>U: 回答
```

图中：**模型只"提出"调用，真正执行的是应用代码**；结果回到对话后模型继续推理，可多轮、可并行调用。

## 工具定义

用 JSON Schema 描述名称、用途与参数：

``` json
{"type": "function", "function": {
  "name": "get_weather",
  "description": "查询指定城市某天的天气预报。仅用于天气相关问题。",
  "parameters": {"type": "object",
    "properties": {"city": {"type": "string", "description": "城市名，如 上海"},
                   "date": {"type": "string", "description": "YYYY-MM-DD，缺省为今天"}},
    "required": ["city"]}}}
```

**描述质量决定调用质量**：

1.  `description` 写清**何时使用、何时不用、返回什么**；
2.  参数名有语义，`description` 给格式与示例，用 `enum` 限定取值；
3.  工具数量不宜过多（20+ 个后选择准确率下降）→ 分组 / 先路由 / 动态检索工具；
4.  避免功能重叠的工具；
5.  返回值精简且结构化（避免把整页 HTML 回灌）。

## 调用过程要点

``` python
resp = client.chat.completions.create(model="m", messages=messages, tools=tools, tool_choice="auto")
msg = resp.choices[0].message
if msg.tool_calls:
    messages.append(msg)                                           # 保留模型的调用请求
    for tc in msg.tool_calls:                                      # 可能有多个（并行调用）
        args = json.loads(tc.function.arguments)                   # 必须校验！
        result = registry[tc.function.name](**args)
        messages.append({"role": "tool", "tool_call_id": tc.id, "content": json.dumps(result, ensure_ascii=False)})
    resp = client.chat.completions.create(model="m", messages=messages, tools=tools)    # 带结果再次请求
```

控制参数
`tool_choice`：`auto`（模型决定）、`none`（禁用）、`required`（必须调用某个工具）、指定函数名（强制）。

## 进阶特性

| 特性            | 说明                                                                     |
| ------------- | ---------------------------------------------------------------------- |
| **并行工具调用**    | 一次返回多个独立调用（查多个城市），应用并发执行                                               |
| **多步 / 链式调用** | 工具结果引出下一次调用，循环直到完成（即 [ReAct 与思维树](1070_LM_Prompt_ReActToT.md) 的原生形式）   |
| **Strict 模式** | 约束解码保证参数严格符合 schema，见 [约束解码 Grammar](1010_LM_Infer_GrammarDecoding.md) |
| **流式工具调用**    | 参数分片到达，需累积后解析，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)                |
| **内置工具**      | 服务端托管：网页搜索、代码解释器、文件检索、计算机操作，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md) |
| **工具结果中的多模态** | 返回图片 / 文件                                                              |

表中两列：特性、说明。

## 原理与训练

  - 模型通过\*\*微调（SFT + 偏好 / RL）\*\*学会：何时调用、选哪个、参数如何填、如何整合结果；
  - 不同模型的**工具调用模板 / 特殊 token** 各异（Llama 的 `<|python_tag|>`、Qwen 的
    `<tool_call>`、Mistral 的 `[TOOL_CALLS]`）；开源推理服务需配置对应 **tool-call
    parser**，见 [API 兼容 OpenAI 接口](1060_LM_Deploy_OpenAIAPI.md)；
  - 数据构造：合成多样的函数 schema + 调用轨迹（ToolBench、APIGen、xLAM、Gorilla），见
    [微调数据构造](0961_LM_FT_DataConstruction.md)；
  - 评测：**BFCL（Berkeley Function Calling
    Leaderboard）、τ-bench、ToolBench、API-Bank**，见 [Agent
    评测](1094_LM_Agent_Evaluation.md)。

## 工程实践

1.  **参数必须校验**：`json.loads` 可能失败；用 Pydantic / jsonschema
    校验类型与范围；对**不信任**的参数（SQL、路径、命令）严格转义 / 白名单；
2.  **错误回传**：工具失败时把**可读的错误信息**作为 tool 结果返回，让模型修正参数或换策略，而不是抛异常中断；
3.  **超时与重试**：工具调用设超时、幂等；
4.  **最大迭代次数**：防止无限工具循环；
5.  **权限最小化**：只读优先；写操作 / 资金 / 外发需人工确认，见
    [提示注入与防护](1066_LM_Prompt_Injection.md)、[Agent
    安全](1095_LM_Agent_Security.md)；
6.  **结果裁剪**：大返回值先摘要 / 截断，见
    [上下文压缩](1013_LM_Infer_ContextCompression.md)；
7.  **日志与追踪**：记录每次调用的参数、结果、耗时，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
8.  **幻觉调用**：模型可能调用不存在的函数 / 编造参数 → 注册表校验、对必填参数缺失时让模型追问用户；
9.  **成本**：工具定义占用提示 token，固定部分利用前缀缓存，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)。

## 与结构化输出的关系

二者都让模型产出 JSON，区别在**意图**：结构化输出是"把答案格式化"，Function Calling
是"请求外部动作"。底层常共用约束解码，见 [输出格式 JSON
与结构化](1068_LM_Prompt_StructuredOutput.md)。

## 不同厂商的差异

  - **OpenAI**：`tools` / `tool_calls`，`tool` 角色，Responses API 内置工具；
  - **Anthropic**：`tools`、`tool_use` / `tool_result` 内容块，支持并行与服务端工具；
  - **Gemini**：`function_declarations`、`function_call` /
    `function_response`；
  - **开源**：Qwen2.5 / Llama 3.x / Mistral / DeepSeek / GLM 等，配合 vLLM /
    SGLang 的解析器；
  - 通过\*\*网关 / SDK（LiteLLM、LangChain）\*\*抹平差异，见 [LangChain 与
    LlamaIndex](1099_LM_App_LangChain.md)。

## 常见问题

1.  **不调用 / 乱调用**：描述不清、工具太多 → 精简并改 `description`，用 `tool_choice` 约束；
2.  **参数缺失 / 格式错**：加 `required`、`enum`、示例；strict 模式；
3.  **重复调用循环**：设最大轮数、记录已调用结果避免重复；
4.  **开源模型 `tool_calls` 为空**：未配置解析器或模板不对；
5.  **小模型能力不足**：微调或换模型，见 [小模型 SLM](1031_LM_Compress_SLM.md)；
6.  **延迟**：每次工具往返一次 LLM 调用，合并 / 并行调用，批量接口。

## Reference

  - [OpenAI Function
    Calling](https://platform.openai.com/docs/guides/function-calling)
  - [Anthropic Tool
    Use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview)
  - [Berkeley Function Calling
    Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)
  - [Toolformer](https://arxiv.org/abs/2302.04761)
  - [Gorilla](https://arxiv.org/abs/2305.15334)
  - [APIGen](https://arxiv.org/abs/2406.18518)
