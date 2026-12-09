-----

| Title     | Tools OV PyCustomOp                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:56:15Z`                                 |
| Updated @ | `2026-12-09T10:56:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1952) |

-----

# Python 自定义算子

OpenVINO 支持用 Python 定义新的算子，实现与图融合，适合原型验证；性能要求高的场合应改用 C++ 实现。

## 思路

自定义算子需要实现：形状与类型推断、CPU 上的执行逻辑。基础概念见 [自定义算子](0948_Tools_OV_CustomOp.md)。

``` python
import numpy as np
import openvino as ov
from openvino.runtime import Op

class MyScale(Op):
    class_type_info = ov.runtime.DiscreteTypeInfo("MyScale", "extension")   # 示意

    def __init__(self, inputs, scale=2.0):
        super().__init__(self)
        self.scale = scale
        self.set_arguments(inputs)
        self.constructor_validate_and_infer_types()

    def validate_and_infer_types(self):
        self.set_output_type(0, self.get_input_element_type(0), self.get_input_partial_shape(0))

    def evaluate(self, outputs, inputs):
        outputs[0].data[:] = inputs[0].data * self.scale
        return True
```

其中：

  - `validate_and_infer_types` 决定输出类型与形状，见
    [形状推理](1930_Tools_OV_ShapeInference.md)。
  - `evaluate` 提供 CPU 上的参考实现。
  - 这段代码用于说明结构，类属性与基类 API 在不同版本中有差异，请以官方 Python 扩展文档的示例为准。

## 使用

扩展需要在读取或转换模型前注册，之后含该算子的 IR 才能被加载。

## 限制

  - 只提供 CPU 参考实现，不能自动在 GPU、NPU 运行。
  - Python 回调有开销，不适合高频、小算子。
  - 要融入前端转换见 [前端扩展映射](1951_Tools_OV_FrontendExt.md)，要打包发布见
    [扩展库打包](1954_Tools_OV_ExtLibPack.md)。

## Reference

  - [Custom
    Operations](https://docs.openvino.ai/2025/documentation/openvino-extensibility/custom-openvino-operations.html)
