-----

| Title     | Tools OV Opset                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:50Z`                                 |
| Updated @ | `2026-12-09T11:09:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1869) |

-----

# Opset 算子集

Opset 是 OpenVINO 的算子集版本。每个 opset 固定了一批算子的名字、属性与语义，`opset1`、`opset2` ……
依次递增，新版本包含旧版本的算子，也会增加新算子或修订旧算子。

## 为什么需要版本

同一个算子的语义可能演进（例如 `Interpolate` 的参数）。IR 中每层都带有
`version="opsetN"`，保证模型在不同运行时版本下含义一致。

## 使用

``` python
from openvino import opset13 as ops
import openvino as ov

x = ops.parameter([1, 3, 8, 8], dtype=ov.Type.f32, name="x")
y = ops.relu(x)
model = ov.Model([y], [x], "relu_model")
```

其中：

  - `opsetN` 模块提供该版本的算子工厂函数。
  - 手工构图时按需要的算子选择对应 opset，较新的 opset 可用更多算子。

## 查看支持

  - 官方的“Operation Sets”文档列出每个 opset 的算子清单。
  - 设备实际支持哪些算子，见 [Ops](0528_Tools_OV_OPs.md) 与
    [算子支持查询](1931_Tools_OV_OpSupport.md)。
  - IR 里的版本字段见 [IR 格式详解](1868_Tools_OV_IRFormat.md)。

## Reference

  - [Operation
    Sets](https://docs.openvino.ai/2025/documentation/openvino-ir-format/operation-sets.html)
