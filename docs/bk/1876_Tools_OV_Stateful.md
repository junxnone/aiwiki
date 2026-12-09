-----

| Title     | Tools OV Stateful                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:16Z`                                 |
| Updated @ | `2026-12-09T10:46:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1876) |

-----

# 有状态模型

有状态模型（Stateful Model）在推理请求之间保留内部变量，典型例子是自回归语言模型的 KV 缓存或 RNN 的隐状态。状态由
`ReadValue` / `Assign` 算子表达。

## 为什么需要

没有状态时，每个生成步骤都要把完整历史作为输入重新计算。有状态模型把 KV 缓存留在请求内部，每步只传新 token。

``` mermaid
flowchart LR
    A[新 token] --> B[模型]
    S[(KV 缓存状态)] --> B
    B --> C[logits]
    B --> S
```

图说明：状态既是输入也是输出，被保留在请求内部，不需要用户来回搬运。

## 使用

``` python
req = compiled.create_infer_request()
for state in req.query_state():
    print(state.name)

req.infer({"input_ids": ids})     # 状态自动更新
req.reset_state()                 # 开始新的序列时清空
```

其中：

  - `query_state()` 列出状态变量，可用 `state.state` 读写。
  - 切换到另一条序列前要 `reset_state()`。
  - 一个请求只对应一条序列的状态，多会话并发需要多个请求，或使用 GenAI 的连续批处理，见
    [GenAI](0946_Tools_OV_GenAI.md)。

## 注意

  - 转换大模型时，Optimum Intel 默认导出有状态版本，见 [Optimum Intel
    导出](1872_Tools_OV_OptimumExport.md)。
  - 状态占用显存或内存，长上下文的开销见 KV 缓存相关文章。

## Reference

  - [Stateful
    Models](https://docs.openvino.ai/2025/openvino-workflow/running-inference/stateful-models.html)
