-----

| Title     | Tools OV GPUDynamic                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:36Z`                                 |
| Updated @ | `2026-12-09T10:54:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1938) |

-----

# GPU 动态形状

GPU 插件支持动态形状模型（批大小、序列长度不固定），但机制与静态形状不同，性能特征也不同。

## 机制

  - 静态形状：编译时已知所有形状，内核提前选定并编译。
  - 动态形状：运行时每次推理按实际形状推断输出，选择或编译内核；形状不变时可以复用，形状变化则可能触发新的编译。

<!-- end list -->

``` mermaid
flowchart TD
    A[推理请求 形状 S] --> B{S 的内核已编译?}
    B -->|是| C[直接执行]
    B -->|否| D[编译内核后执行]
```

图说明：新的形状首次出现会带来一次额外开销，之后复用。

## 对性能的影响

| 现象        | 原因          | 缓解                                                       |
| --------- | ----------- | -------------------------------------------------------- |
| 首次遇到新形状变慢 | 即时编译        | 预热常用形状，使用缓存，见 [内核编译与缓存](1936_Tools_OV_GPUKernelCache.md) |
| 稳态比静态略慢   | 形状推断与动态调度开销 | 能固定形状就固定                                                 |
| 内存波动      | 按形状分配       | 限制最大形状                                                   |

表说明：动态形状带来灵活性，也带来开销，通常用“有限几个固定形状”折中。

## 建议

  - 对序列长度，可将长度分桶（如 128、256、512），补齐到桶大小，换取更少的编译。
  - 对 LLM，GenAI 与 Optimum 导出的模型已针对动态形状优化，见
    [GenAI](0946_Tools_OV_GenAI.md)。
  - 基本概念见 [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md)，推断机制见
    [形状推理](1930_Tools_OV_ShapeInference.md)。

## Reference

  - [Dynamic
    Shapes](https://docs.openvino.ai/2025/openvino-workflow/running-inference/dynamic-shapes.html)
