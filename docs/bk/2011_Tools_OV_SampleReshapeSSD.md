-----

| Title     | Tools OV SampleReshapeSSD                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:35Z`                                 |
| Updated @ | `2026-12-09T11:04:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2011) |

-----

# SSD 改形状示例

`hello_reshape_ssd` 演示如何在读取模型后调整输入形状：把 SSD 检测模型的输入改成图片的实际尺寸，并处理检测输出。

## 流程

``` mermaid
flowchart LR
    A[read_model] --> B[读取图片取得 H W]
    B --> C[model.reshape 输入形状 1 3 H W]
    C --> D[compile_model]
    D --> E[推理 解析检测结果]
```

图说明：先根据图片尺寸改形状，再编译，避免缩放图片。

## 关键代码

``` python
import openvino as ov
core = ov.Core()
model = core.read_model("ssd.xml")

h, w = image.shape[:2]
model.reshape({model.input().any_name: [1, 3, h, w]})
compiled = core.compile_model(model, "CPU")
result = compiled(preprocessed)[0]          # [1, 1, N, 7]
```

其中：

  - `reshape` 重新推断所有算子的输出形状，见 [形状推理](1930_Tools_OV_ShapeInference.md)。
  - SSD 的输出形状 `[1, 1, N, 7]`，每行是 `[图片序号, 类别, 置信度, xmin, ymin, xmax,
    ymax]`（坐标为归一化值）。

## 要点

| 项      | 说明                                                            |
| ------ | ------------------------------------------------------------- |
| 改形状的限制 | 全卷积网络通常可以，含固定全连接层的模型不行                                        |
| 动态形状   | 也可用动态维度，见 [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md) |
| 后处理    | 过滤低置信度，必要时 NMS                                                |

表说明：能否改形状取决于网络结构。

## Reference

  - [Hello Reshape SSD
    Sample](https://docs.openvino.ai/2025/get-started/learn-openvino/openvino-samples/hello-reshape-ssd.html)
