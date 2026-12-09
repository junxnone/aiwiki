-----

| Title     | Tools OV Chatbot                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:01Z`                                 |
| Updated @ | `2026-12-09T11:02:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1985) |

-----

# 聊天机器人

本地聊天机器人的基本构成：LLM、对话管理、界面。OpenVINO 负责模型推理，其余用常规工具完成。

## 命令行版本

``` python
import openvino_genai as ov_genai

pipe = ov_genai.LLMPipeline("qwen_int4", "GPU")
config = ov_genai.GenerationConfig(max_new_tokens=300)

pipe.start_chat("你是一个简洁的中文助手。")
while True:
    q = input("你：")
    if q in {"exit", "quit"}:
        break
    print("助手：", end="", flush=True)
    pipe.generate(q, config, streamer=lambda s: print(s, end="", flush=True) or False)
    print()
pipe.finish_chat()
```

其中：

  - `start_chat` 可带系统提示，`finish_chat` 结束会话，见
    [流式输出与对话历史](1958_Tools_OV_StreamChat.md)。
  - 流式回调打印每个片段，返回值含义随版本而异（返回 False 表示继续是常见约定，以官方为准）。

## 网页界面

用 Gradio 几行代码构建：

``` python
import gradio as gr

def respond(message, history):
    return pipe.generate(message, config)

gr.ChatInterface(respond).launch()
```

其中：`ChatInterface` 提供现成的聊天界面；实际应用中应保持会话状态并使用流式输出。

## 工程要点

| 问题     | 建议                                                     |
| ------ | ------------------------------------------------------ |
| 历史越来越长 | 截断或摘要，控制上下文，见 [长上下文与内存](1978_Tools_OV_LongContext.md)  |
| 多用户并发  | 使用连续批处理，见 [连续批处理](1972_Tools_OV_ContinuousBatching.md) |
| 响应慢    | INT4、GPU、缓存，见 [GPU 上跑 LLM](1976_Tools_OV_LLMOnGPU.md)  |
| 需要知识库  | 加 RAG，见 [RAG 应用](1982_Tools_OV_RAG.md)                 |

## Reference

  - [OpenVINO Notebooks: LLM
    Chatbot](https://github.com/openvinotoolkit/openvino_notebooks)
