-----

| Title     | Tools OV AutoBatch                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:28Z`                                 |
| Updated @ | `2026-12-09T10:46:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1882) |

-----

# 自动批处理

自动批处理（Automatic Batching）把多个批大小为 1 的推理请求在运行时合并成一个大批次，提高 GPU
等设备的吞吐，而用户代码仍按单样本提交。

## 工作方式

``` mermaid
flowchart LR
    A[请求 1] --> D[批处理调度]
    B[请求 2] --> D
    C[请求 3] --> D
    D -->|合并成批大小 3| E[GPU 推理]
```

图说明：调度器等待一小段超时时间，把到达的请求合并后一起执行，再把结果拆回各请求。

## 启用

``` python
compiled = core.compile_model("model.xml", "GPU", {"PERFORMANCE_HINT": "THROUGHPUT"})
# 或显式设备名: "BATCH:GPU(4)"
```

其中：

  - GPU 上使用吞吐提示时默认会尝试启用自动批处理。
  - 显式写法 `BATCH:GPU(4)` 指定批大小为 4。
  - 超时可由属性调整，超时越长，延迟越高但批越满。

## 适用条件

  - 模型批大小为 1 且批维度可以修改（需要正确的 Layout，见 [Layout
    API](1866_Tools_OV_LayoutAPI.md)）。
  - 请求并发度足够高，否则等不满批只会增加延迟。
  - 延迟敏感的单路场景不要使用。

## 相关

  - 并发请求与流见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md)。
  - 调度插件概览见 [AUTO / HETERO /
    MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。

## Reference

  - [Automatic
    Batching](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/automatic-batching.html)
