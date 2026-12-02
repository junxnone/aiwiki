-----

| Title     | LM Deploy OpenAIAPI                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:36:30Z`                                 |
| Updated @ | `2026-12-02T11:36:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1060) |

-----

# API 兼容 OpenAI 接口

**OpenAI API 已成为 LLM
服务的事实标准接口**。vLLM、SGLang、llama.cpp、Ollama、TGI、各云厂商与国产模型平台都提供**OpenAI
兼容**端点。统一接口意味着客户端、SDK、框架（LangChain、LlamaIndex）可以无痛切换后端。属于 [LM
RoadMap](0858_LM_RoadMap.md)，网关见 [LM Deploy
Gateway](0851_LM_Deploy_Gateway.md)。

## 主要端点

| 端点                                          | 用途               | 说明                                                      |
| ------------------------------------------- | ---------------- | ------------------------------------------------------- |
| `POST /v1/chat/completions`                 | 对话补全             | **最常用**，`messages` 数组（system / user / assistant / tool） |
| `POST /v1/completions`                      | 文本补全（旧）          | 适合基座模型、FIM 补全                                           |
| `POST /v1/embeddings`                       | 文本嵌入             | RAG，见 [Embedding 模型选型](1078_LM_RAG_EmbeddingModels.md)  |
| `POST /v1/responses`                        | Responses API（新） | 有状态、内置工具、多模态；部分引擎已兼容                                    |
| `GET /v1/models`                            | 列出模型             | 客户端发现                                                   |
| `POST /v1/audio/transcriptions` / `speech`  | 语音识别 / 合成        | Whisper、TTS，见 [语音识别 ASR](1126_LM_Speech_ASR.md)         |
| `POST /v1/images/generations`               | 图像生成             | 扩散模型服务                                                  |
| `POST /v1/batches`、`/v1/files`              | 批量异步             | 离线批处理，见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)        |
| `POST /v1/rerank`、`/tokenize`、`/detokenize` | 扩展（非官方标准）        | vLLM / SGLang 扩展                                        |

表中三列：端点、用途、说明。

## 请求与响应

``` bash
curl http://localhost:8000/v1/chat/completions -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" -d '{
  "model": "qwen2.5-72b",
  "messages": [
    {"role": "system", "content": "你是一个简洁的助手。"},
    {"role": "user", "content": "什么是 PagedAttention？"}],
  "temperature": 0.7, "top_p": 0.9, "max_tokens": 256, "stream": true,
  "stop": ["\n\n"], "seed": 42, "logprobs": true, "top_logprobs": 3
}'
```

关键参数：

| 参数                                                  | 说明                                                                                      |
| --------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `model`                                             | 模型名（网关据此路由），见 [多模型路由](1055_LM_Deploy_ModelRouting.md)                                   |
| `messages`                                          | 对话列表；多模态用 `content` 数组（`text` / `image_url`）                                            |
| `temperature / top_p / top_k / min_p`               | 采样（后两者为扩展参数），见 [Logprobs 与采样实现](1011_LM_Infer_Logprobs.md)                              |
| `max_tokens / max_completion_tokens`                | 输出上限                                                                                    |
| `stream`                                            | 是否 SSE 流式，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)                                     |
| `stop` / `seed` / `n`                               | 停止词、随机种子、采样条数                                                                           |
| `tools` / `tool_choice`                             | 工具调用，见 [Function Calling](1085_LM_Agent_FunctionCalling.md)                             |
| `response_format`                                   | `json_object` / `json_schema`（结构化输出），见 [约束解码 Grammar](1010_LM_Infer_GrammarDecoding.md) |
| `logprobs / top_logprobs`                           | 对数概率                                                                                    |
| `frequency_penalty / presence_penalty / logit_bias` | 惩罚与偏置                                                                                   |
| `stream_options.include_usage`                      | 流式结尾返回 usage                                                                            |

表中两列：参数、说明。

### 响应结构

``` json
{"id":"chatcmpl-123","object":"chat.completion","created":1730000000,"model":"qwen2.5-72b",
 "choices":[{"index":0,"message":{"role":"assistant","content":"..."},"finish_reason":"stop"}],
 "usage":{"prompt_tokens":24,"completion_tokens":87,"total_tokens":111,
          "prompt_tokens_details":{"cached_tokens":16}}}
```

`finish_reason`：`stop`（自然结束 / 命中停止词）、`length`（达
`max_tokens`，输出被截断）、`tool_calls`、`content_filter`。**务必处理
`length`**，否则可能得到不完整的 JSON。

## 用 SDK 对接自建服务

``` python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")        # 只需改 base_url
resp = client.chat.completions.create(model="qwen2.5-72b", messages=[{"role": "user", "content": "你好"}], stream=True)
for chunk in resp:
    print(chunk.choices[0].delta.content or "", end="")
```

LangChain / LlamaIndex / Dify / Open WebUI 等均支持"自定义 Base URL"，见
[LangChain 与 LlamaIndex](1099_LM_App_LangChain.md)。

## 兼容性差异（常见坑）

1.  **非标准扩展**：`top_k`、`min_p`、`repetition_penalty`、`guided_json`、`chat_template_kwargs`
    等需放在 `extra_body`；
2.  **工具调用格式与解析器**：不同模型（Qwen、Llama、Mistral、DeepSeek）的 function calling
    模板不同，引擎需要指定 `--tool-call-parser`，否则 `tool_calls` 为空；
3.  **`n > 1`、`logprobs`、`seed` 的支持程度**不一；
4.  **`system` 角色**：部分模型模板不支持，引擎可能合并到首条 user；
5.  **推理模型的思考内容**：`reasoning_content` 字段（DeepSeek-R1
    风格）而非标准字段，需引擎解析（`--reasoning-parser`），见
    [推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)；
6.  **多模态输入格式**（`image_url` base64 / URL、视频、音频）差异；
7.  **`usage` 在流式中**：需 `stream_options={"include_usage": true}`；
8.  **错误码与限流头**：`429`、`x-ratelimit-*` 的一致性，见
    [计费与限流](1053_LM_Deploy_RateLimit.md)；
9.  **模型名**与 `GET /v1/models` 返回要对齐；
10. **Responses API / Realtime API** 并非所有后端支持。

## 网关的作用

在多后端之上提供**统一的 OpenAI 兼容入口**：

  - 协议转换（Anthropic / Gemini / 自有协议 ↔
    OpenAI）：LiteLLM、OpenRouter、Portkey、Higress；
  - 统一鉴权、限流、计费、审计、缓存、路由、故障转移，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - 屏蔽后端差异，客户端只对接一个标准。

## 设计自己的服务接口时

  - **优先兼容 OpenAI 标准**，在 `extra_body` 或自定义头里放扩展；
  - 返回 `request_id`、`model_version`，便于追踪，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
  - 稳定的**错误模型**（错误类型、可重试性）；
  - 版本化（`/v1`），避免破坏性变更；
  - **鉴权**：Bearer Token / 多 Key / 租户；
  - **输入校验**：长度上限、参数范围，防滥用，见 [提示注入与防护](1066_LM_Prompt_Injection.md)；
  - **超时与取消**：客户端断开应取消生成释放 KV；
  - **健康检查**：`/health`、`/ready`。

## Reference

  - [OpenAI API
    Reference](https://platform.openai.com/docs/api-reference)
  - [vLLM OpenAI-Compatible
    Server](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html)
  - [SGLang OpenAI
    APIs](https://docs.sglang.ai/basic_usage/openai_api.html)
  - [llama.cpp
    server](https://github.com/ggerganov/llama.cpp/tree/master/tools/server)
  - [LiteLLM](https://docs.litellm.ai/)
