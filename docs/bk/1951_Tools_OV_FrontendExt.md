-----

| Title     | Tools OV FrontendExt                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:56:13Z`                                 |
| Updated @ | `2026-12-09T10:56:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1951) |

-----

# 前端扩展映射

模型里含有 OpenVINO 前端不认识的算子时，可以通过“前端扩展”告诉转换器如何把它映射为已有的算子组合或自定义算子，不用改源码。

## 概念

``` mermaid
flowchart LR
    A[框架模型 含未知算子] --> B[前端 + 扩展映射]
    B --> C[ov.Model 使用已支持算子]
```

图说明：转换阶段遇到未知算子时，按扩展里的规则生成 OpenVINO 的算子。

## Python 示例

``` python
import openvino as ov
from openvino.frontend import ConversionExtension
from openvino import opset13 as ops

def convert_my_gelu(node):
    x = node.get_input(0)
    return [ops.gelu(x, "erf").output(0)]

ov_model = ov.convert_model(
    "model.onnx",
    extension=ConversionExtension("MyGelu", convert_my_gelu),
)
```

其中：

  - `ConversionExtension(框架算子名, 转换函数)` 把原算子 `MyGelu` 转为 OpenVINO 的
    `gelu`。
  - 转换函数通过 `node.get_input` 取输入、`node.get_attribute` 取属性，返回输出列表。
  - 对于简单的一一对应，还有 `OpExtension` 之类的更简便写法，以官方文档为准。

## 适用

| 场景         | 做法                                                       |
| ---------- | -------------------------------------------------------- |
| 算子可由已有算子组合 | 前端扩展映射（本文）                                               |
| 需要全新的计算逻辑  | 自定义算子，见 [自定义算子](0948_Tools_OV_CustomOp.md)               |
| 设备要加速该算子   | 还需要设备侧内核，见 [GPU 自定义内核](1953_Tools_OV_GPUCustomKernel.md) |

## Reference

  - [Frontend
    Extensions](https://docs.openvino.ai/2025/documentation/openvino-extensibility/frontend-extensions.html)
