-----

| Title     | Tools OV StreamChat                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:43Z`                                 |
| Updated @ | `2026-12-09T10:57:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1958) |

-----

# 流式输出与对话历史

对话应用需要两件事：边生成边显示（流式），以及多轮对话保留上下文。

## 流式输出

``` python
def streamer(subword: str) -> ov_genai.StreamingStatus:
    print(subword, end="", flush=True)
    return ov_genai.StreamingStatus.RUNNING

pipe.generate("讲个笑话", max_new_tokens=100, streamer=streamer)
```

其中：

  - 回调每产出一段文本被调用一次；返回值用于控制是否继续（不同版本返回布尔或状态枚举，以所用版本为准）。
  - 回调里不要做耗时操作，否则会拖慢生成。

## 对话历史

``` python
pipe.start_chat()
print(pipe.generate("我叫小明"))
print(pipe.generate("我叫什么？"))     # 管线记住了上文
pipe.finish_chat()
```

其中：

  - `start_chat()` 到 `finish_chat()` 之间，管线保存历史并复用 KV 缓存，不必重新处理整个历史。
  - 也可以自己管理历史，把消息列表按模型的聊天模板拼接成提示。

<!-- end list -->

``` mermaid
flowchart LR
    A[用户消息] --> B[套用聊天模板]
    B --> C[生成回复]
    C --> D[追加到历史]
    D --> A
```

图说明：每轮把新消息与历史一同送入模型。

## 注意

  - 历史越长占用越多，参见 [长上下文与内存](1964_Tools_OV_LongContext.md)。
  - 前缀缓存可复用相同历史的计算，见 [前缀缓存](1958_Tools_OV_PrefixCache.md)。

## Reference

  - [Chat
    Scenario](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/text-generation/)
