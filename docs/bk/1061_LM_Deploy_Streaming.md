-----

| Title     | LM Deploy Streaming                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:36:34Z`                                 |
| Updated @ | `2026-12-02T11:36:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1061) |

-----

# 流式输出 SSE

LLM 生成慢（几秒到几十秒），若等全部生成完再返回，用户体验差。**流式输出（Streaming）**边生成边返回，让用户在**首 token
到达时**就开始阅读。最常用的传输方式是 **SSE（Server-Sent Events）**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，指标见 [TTFT 与
TPOT](0995_LM_Infer_TTFTTPOT.md)。

## 为什么流式

  - **感知延迟 ≈ TTFT**，而不是完整生成时间：10 秒的生成，流式下用户 0.5 秒就看到文字；
  - 用户可**提前中止**，节省 GPU；
  - Agent 可边接收边解析（工具调用、结构化片段）；
  - 长输出 / 推理模型（长思考）几乎必须流式。

## SSE 协议

SSE 是基于 HTTP 的**单向服务器推送**：响应 `Content-Type:
text/event-stream`，保持连接，持续发送事件：

    data: {"id":"c1","choices":[{"delta":{"role":"assistant"},"index":0}]}
    
    data: {"id":"c1","choices":[{"delta":{"content":"你"},"index":0}]}
    
    data: {"id":"c1","choices":[{"delta":{"content":"好"},"index":0}]}
    
    data: {"id":"c1","choices":[{"delta":{},"finish_reason":"stop","index":0}],"usage":{"prompt_tokens":10,"completion_tokens":2}}
    
    data: [DONE]

要点：

  - 每个事件以 ` data:  ` 开头、以**空行**结束；
  - OpenAI 兼容流中每个 chunk 是增量 `delta`（不是累计文本）；
  - 以 `data: [DONE]` 标记结束；
  - 可选字段：`event:`、`id:`（断点续传 `Last-Event-ID`）、`retry:`；
  - 注释行（`: keep-alive`）作为心跳。

## 与其他方案对比

| 方案                           | 方向        | 特点                     | 适用                                               |
| ---------------------------- | --------- | ---------------------- | ------------------------------------------------ |
| **SSE**                      | 服务端 → 客户端 | 基于 HTTP，简单，自动重连，穿透代理友好 | **LLM 文本流首选**                                    |
| **WebSocket**                | 双向        | 低延迟全双工，需维护连接           | 实时语音 / 多模态 / 需客户端中途发消息，如 Realtime API            |
| **HTTP 分块（chunked）/ NDJSON** | 单向        | 每行一个 JSON              | gRPC 之外的简单流（Ollama）                              |
| **gRPC 流式**                  | 双向        | 高效，强类型                 | 内部服务间、Triton                                     |
| **轮询**                       | —         | 简单但延迟高                 | 长任务进度，见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md) |

表中四列：方案、方向、特点、适用。

## 客户端消费

``` python
# Python：OpenAI SDK
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")
with client.chat.completions.stream(model="m", messages=[{"role":"user","content":"讲个故事"}]) as s:
    for text in s.text_stream: print(text, end="", flush=True)
```

``` javascript
// 浏览器：fetch + ReadableStream（EventSource 仅支持 GET，无法 POST 带 body）
const res = await fetch("/v1/chat/completions", {method:"POST", headers:{"Content-Type":"application/json"},
  body: JSON.stringify({model:"m", messages, stream:true})});
const reader = res.body.getReader(), dec = new TextDecoder(); let buf = "";
while (true) {
  const {done, value} = await reader.read(); if (done) break;
  buf += dec.decode(value, {stream:true});
  const parts = buf.split("\n\n"); buf = parts.pop();                      // 按空行切事件，保留不完整尾部
  for (const p of parts) { const d = p.replace(/^data: /, ""); if (d === "[DONE]") return; render(JSON.parse(d).choices[0].delta.content ?? ""); }
}
```

## 服务端实现要点

1.  **逐 token（或小批 token）flush**：禁用响应缓冲；
2.  **反向代理配置**：Nginx 需 `proxy_buffering off;`、`proxy_read_timeout`
    足够长、`X-Accel-Buffering: no`，否则被缓冲后"一次性吐出"；CDN / 网关同理；
3.  **心跳**：长时间无 token（排队、推理模型思考）发送注释行 `: ping`，防止中间设备超时断连；
4.  **超时设置**：连接超时、首 token 超时、总时长超时分别设置；
5.  **客户端断开检测**：捕获断连，**取消请求并释放 KV**（vLLM 的 `abort`），否则 GPU 空耗，见
    [Continuous Batching](1001_LM_Infer_ContinuousBatching.md)；
6.  **背压**：客户端读得慢时避免内存堆积；
7.  **UTF-8 与 token 边界**：一个汉字可能由多个字节 token
    组成，**增量解码**要等到字符完整才输出，否则出现乱码（引擎的
    detokenizer 已处理，自行实现需注意）；
8.  **用量统计**：流式结尾返回 `usage`（`stream_options.include_usage`）；中途断开的计费策略，见
    [计费与限流](1053_LM_Deploy_RateLimit.md)；
9.  **错误处理**：流开始后无法改 HTTP 状态码，错误通过事件体（`event: error`）传递；
10. **自动重试与幂等**：重连后避免重复生成（用 `Last-Event-ID` 或请求 ID 续传），见 [流式 +
    工具调用](1085_LM_Agent_FunctionCalling.md)。

## 流式 + 结构化 / 工具调用

  - **工具调用流**：`tool_calls[i].function.arguments` 以**碎片**形式逐步到达，需累积拼接完整
    JSON 后再解析；
  - **流式 JSON**：使用增量解析器（partial-json）渐进渲染；
  - **推理模型**：`reasoning_content` 与 `content` 分开流式，前端可折叠思考；
  - **内容审核**：流式输出难以"先审后发"——常用**滑动窗口审核**，命中违规则中止并撤回，见
    [输出过滤与审核](1157_LM_Safety_OutputModeration.md)；
  - **引用与后处理**：流式场景下的 Markdown / 公式渲染要容忍不完整片段。

## 前端体验

  - 打字机效果、骨架屏、"停止生成"按钮；
  - 合并极小 chunk 降低渲染开销（按帧批量更新）；
  - 滚动跟随与"用户上滚后暂停跟随"；
  - 失败重试与"继续生成"；
  - 记录 TTFT 与流畅度（卡顿次数）作为前端指标，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## 常见问题

1.  **"不是流式，一次性出来"**：中间层缓冲（Nginx / CDN / 网关 / 浏览器代理）；
2.  **长时间无响应后断开**：缺少心跳 / 超时过短；
3.  **乱码**：UTF-8 切在字符中间；
4.  **JSON 解析失败**：SSE 事件被拆包，需按空行缓冲再解析；
5.  **断开后 GPU 仍在算**：未实现取消传播；
6.  **HTTP/1.1 的每域名 6 连接限制**：多标签流式用 HTTP/2；
7.  **移动端 / 弱网**：断线重连与续传。

## Reference

  - [MDN: Server-sent
    events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
  - [OpenAI
    Streaming](https://platform.openai.com/docs/api-reference/chat-streaming)
  - [vLLM
    请求取消](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html)
  - [Nginx SSE
    配置](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffering)
