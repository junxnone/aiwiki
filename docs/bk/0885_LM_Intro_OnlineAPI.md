-----

| Title     | LM Intro OnlineAPI                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:32Z`                                |
| Updated @ | `2026-12-02T10:12:32Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/885) |

-----

# 调用在线 API 入门

不想自己部署模型时，最快的方式是**调用云端大模型 API**。OpenAI 的 Chat Completions
接口已成为事实标准，几乎所有厂商（以及 Ollama、vLLM
等本地服务）都提供**兼容接口**，换模型只需改
`base_url`、`api_key`、`model`。属于 [LM
RoadMap](0858_LM_RoadMap.md)，计费见 [商业模式与 API
计费](0870_LM_Intro_APIPricing.md)。

## 最小调用

``` python
from openai import OpenAI
client = OpenAI(api_key="sk-...", base_url="https://api.openai.com/v1")     # 其他厂商改 base_url 即可

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "你是一个简洁的助手。"},
        {"role": "user", "content": "用一句话解释什么是 RAG。"},
    ],
    temperature=0.3,
    max_tokens=200,
)
print(resp.choices[0].message.content)
print(resp.usage)                         # prompt_tokens / completion_tokens，用于计费与监控
```

等价的 HTTP 请求：

``` bash
curl https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"你好"}]}'
```

**API Key 不要写进代码或提交仓库**：用环境变量 / 密钥管理，前端不要直接带 Key（经由自己的后端转发）。

## 消息结构

| 字段                | 说明                                                              |
| ----------------- | --------------------------------------------------------------- |
| `role: system`    | 系统提示：设定角色、规则、输出格式，见 [系统提示与角色设定](1056_LM_Prompt_SystemPrompt.md) |
| `role: user`      | 用户输入                                                            |
| `role: assistant` | 模型之前的回复（多轮对话需要把历史带上）                                            |
| `role: tool`      | 工具调用结果，见 [Function Calling](1074_LM_Agent_FunctionCalling.md)   |

表中两列：字段、说明。**API 是无状态的**：多轮对话要在每次请求里带上完整历史，历史越长越贵，见
[上下文窗口与记忆](0875_LM_Intro_ContextWindow.md)。

## 常用参数

| 参数                      | 作用                                                                           |
| ----------------------- | ---------------------------------------------------------------------------- |
| `model`                 | 模型名                                                                          |
| `temperature` / `top_p` | 随机性，见 [Softmax 与温度](0904_LM_Basics_SoftmaxTemperature.md)                    |
| `max_tokens`            | 最多生成 token（控制成本与长度）                                                          |
| `stream`                | 流式返回，见 [流式输出 SSE](1050_LM_Deploy_Streaming.md)                               |
| `stop`                  | 停止词                                                                          |
| `n`                     | 一次生成多个候选                                                                     |
| `response_format`       | JSON 模式 / JSON Schema，见 [输出格式 JSON 与结构化](1057_LM_Prompt_StructuredOutput.md) |
| `tools` / `tool_choice` | 函数调用                                                                         |
| `seed`                  | 尽量可复现                                                                        |
| `logprobs`              | 返回 token 概率，见 [Logprobs 与采样实现](1000_LM_Infer_Logprobs.md)                    |

表中两列：参数、作用。

## 流式与异步

``` python
stream = client.chat.completions.create(model="gpt-4o-mini", messages=[{"role": "user", "content": "讲个笑话"}], stream=True)
for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta: print(delta, end="", flush=True)

# 异步并发
import asyncio
from openai import AsyncOpenAI
aclient = AsyncOpenAI()
async def ask(q): return (await aclient.chat.completions.create(model="gpt-4o-mini", messages=[{"role": "user", "content": q}])).choices[0].message.content
async def main(): print(await asyncio.gather(*[ask(q) for q in ["a", "b", "c"]]))
asyncio.run(main())
```

## 结构化输出与工具调用

``` python
resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "北京今天天气？"}],
    tools=[{"type": "function", "function": {"name": "get_weather", "description": "查询天气",
            "parameters": {"type": "object", "properties": {"city": {"type": "string"}}, "required": ["city"]}}}],
)
call = resp.choices[0].message.tool_calls[0]       # 模型决定调用哪个函数及参数（JSON），由你执行后把结果以 role=tool 回传
print(call.function.name, call.function.arguments)
```

## 其他厂商与兼容

  - **OpenAI 兼容**：DeepSeek、通义（DashScope
    兼容模式）、智谱、Moonshot、硅基流动、OpenRouter、vLLM、Ollama
    等；
  - **Anthropic（Claude）**：Messages API，`system` 是独立字段，`max_tokens` 必填；
  - **Google Gemini**：`generateContent`，也提供 OpenAI 兼容端点；
  - **聚合网关**：LiteLLM / OpenRouter 用统一接口调用多厂商，见
    [多模型路由](1044_LM_Deploy_ModelRouting.md)。

## 工程要点

1.  **超时与重试**：设置 `timeout`；对 `429 / 5xx` 指数退避重试，见 [HTTP
    客户端库](https://junxnone.github.io/xwiki/#/0691_Network_HTTP_Client)；
2.  **限流**：遵守 RPM / TPM 限制，队列与并发控制，见
    [计费与限流](1042_LM_Deploy_RateLimit.md)；
3.  **成本监控**：记录 `usage`，按功能 / 用户统计；
4.  **日志与脱敏**：不要记录敏感数据与 Key；
5.  **缓存**：相同请求命中缓存，提示前缀利用厂商缓存折扣；
6.  **降级**：主模型不可用时切备选模型；
7.  **安全**：用户输入进提示要防提示注入，见 [提示注入与防护](1055_LM_Prompt_Injection.md)。

## Reference

  - [OpenAI API
    Reference](https://platform.openai.com/docs/api-reference/chat)
  - [Anthropic Messages API](https://docs.anthropic.com/en/api/messages)
  - [OpenRouter Docs](https://openrouter.ai/docs)
