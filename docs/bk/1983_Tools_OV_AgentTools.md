-----

| Title     | Tools OV AgentTools                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:01:57Z`                                 |
| Updated @ | `2026-12-09T11:01:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1983) |

-----

# Agent 与工具调用

Agent 让 LLM 通过调用外部工具（搜索、计算、查询数据库）完成任务：模型输出结构化的调用请求，程序执行后把结果回填，模型再继续。

## 循环

``` mermaid
flowchart LR
    A[用户任务] --> B[LLM 决定]
    B -->|调用工具| C[执行工具]
    C --> D[结果回填]
    D --> B
    B -->|给出答案| E[结束]
```

图说明：模型与工具交替进行，直到模型认为可以直接回答。

## 关键能力

| 能力    | 说明                       |
| ----- | ------------------------ |
| 工具描述  | 用 JSON Schema 描述名称、参数、用途 |
| 结构化输出 | 模型必须输出可解析的 JSON          |
| 多轮    | 工具结果作为新消息继续对话            |

表说明：模型的指令遵循与格式稳定性决定了 Agent 的可靠程度，小模型和低比特压缩需要重点测试。

## 示意代码

``` python
import json, openvino_genai as ov_genai

pipe = ov_genai.LLMPipeline("qwen_int4", "GPU")
tools_prompt = '可用工具：get_weather(city)。需要时只输出 JSON：{"tool":"get_weather","args":{"city":"北京"}}'

def run(question):
    out = pipe.generate(tools_prompt + "\n问题：" + question, max_new_tokens=100)
    try:
        call = json.loads(out)
        result = get_weather(**call["args"])
        return pipe.generate(f"工具结果：{result}\n请回答：{question}", max_new_tokens=100)
    except json.JSONDecodeError:
        return out
```

其中：这是最简的“提示 + 解析”写法；较新的 GenAI 版本提供结构化输出能力，约束模型只产生合法
JSON，可显著提升稳定性，具体接口以官方文档为准。

## 注意

  - 对工具参数做校验，不要直接执行模型生成的任意代码或命令。
  - 限制循环次数，避免死循环。
  - 标准化工具接入见 [MCP 集成](1984_Tools_OV_MCP.md)。

## Reference

  - [Yao et al., ReAct](https://arxiv.org/abs/2210.03629)
