-----

| Title     | Tools OV CustomOp                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:56Z`                                |
| Updated @ | `2026-12-02T10:47:20Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/948) |

-----

# 自定义算子

模型里出现 OpenVINO 开箱即用不认识的算子时（比如框架里很新或很少用的算子，或者模型作者自己写的自定义算子），转换或加载会失败，需要扩展
OpenVINO。官方把它拆成两件事：**算子语义的定义**（这个算子怎么算）和**框架算子到 OpenVINO
算子的映射**（转换时怎么翻译）。前者推理时要用，后者读入原框架模型时要用。已经支持的算子分类见
[OpenVINO Ops](0528_Tools_OV_OPs.md)，转换工具见 [ovc 与
convert\_model](0940_Tools_OV_OVC.md)。

## 先判断需不需要写扩展

``` mermaid
flowchart TD
    A[转换或加载报不支持的算子] --> B{OpenVINO 现有算子能组合出来吗}
    B -->|能 且性能可接受| C[只写前端映射 把它分解成现有算子]
    B -->|不能 或太碎太慢| D[实现新的算子类]
    D --> E{需要特定设备的高性能内核吗}
    E -->|否| F[CPU 回退实现 evaluate 够用]
    E -->|GPU| G[OpenCL C 内核加 XML 配置]
    C --> H[注册扩展]
    F --> H
    G --> H
```

图中：优先走左边「分解成现有算子」，不用写任何内核；只有分解不了或分解后太慢，才去写新的算子类；需要在 GPU 上高效执行时，再写 GPU
内核。

  - 官方的建议：如果算子能用现有算子的组合在数学上表示，并且性能满足需要，就**不要**写低层实现。
  - 已经有通用 C++ 内核实现时，写算子类更省事。
  - 也可以用 Python 定义算子，适合快速原型。

## 两部分工作

| 部分                       | 解决什么                    | 什么时候需要                                                 | 实现方式                                |
| ------------------------ | ----------------------- | ------------------------------------------------------ | ----------------------------------- |
| 算子语义（Operation Class）    | 推理时怎么计算：输入输出形状、类型、属性、执行 | 要推理（含 IR 里包含这个算子）                                      | 继承 `ov::Op`（Python 是 `openvino.Op`） |
| 框架映射（Frontend Extension） | 把框架里的算子翻译成 OpenVINO 的算子 | 要从 ONNX、TensorFlow、TFLite、PaddlePaddle、PyTorch 模型读入或转换 | `OpExtension`、`ConversionExtension` |

表中：如果模型已经转成了含自定义算子的 IR，只要有算子类就能读入；从原框架模型读入时两者都要。

## 定义算子类（Python 示例）

``` python
from openvino import Op

class Identity(Op):
    def __init__(self, inputs=None, **attrs):
        super().__init__(self, inputs)
        self._attrs = attrs

    def validate_and_infer_types(self):
        # 声明输出的类型和形状：和输入一样
        self.set_output_type(0, self.get_input_element_type(0), self.get_input_partial_shape(0))

    def clone_with_new_inputs(self, new_inputs):
        return Identity(new_inputs)

    def evaluate(self, outputs, inputs):
        # CPU 上的执行：把输入拷到输出
        outputs[0].shape = inputs[0].shape
        inputs[0].copy_to(outputs[0])
        return True

    def has_evaluate(self):
        return True

    def visit_attributes(self, visitor):
        # 序列化和反序列化属性
        visitor.on_attributes(self._attrs)
        return True
```

其中：

  - `__init__`：用输入和属性初始化；C++ 里还要有一个无参的默认构造函数。
  - `validate_and_infer_types`：图被处理的过程中会被多次调用，用来确定输出的形状和类型。
  - `clone_with_new_inputs`：图变换时用来复制这个算子并接上新的输入，可选但建议实现。
  - `visit_attributes`：通过访问者把属性读出或写入，IR 的保存和加载依赖它。
  - `evaluate`：运行时执行的实现，**只对 CPU 设备有效**，也用于常量折叠（算子位于常量分支时）和部分设备的回退；同时要重写
    `has_evaluate` 返回 `True`。
  - C++ 里还要加 `OPENVINO_OP` 宏声明算子的类型名和版本。

## 注册扩展

``` python
import openvino as ov
from openvino.frontend import ConversionExtension, OpExtension

core = ov.Core()

core.add_extension(Identity)                      # 注册算子类
core.add_extension(ov.OpExtension(Identity))      # 等价写法

# 最简单的映射：框架里的 Relu 对应自定义算子 MyRelu，属性同名自动对应
core.add_extension(OpExtension("Relu", "MyRelu"))

# 复杂映射：用 ConversionExtension 把一个框架算子分解成多个 OpenVINO 算子
import openvino.opset14 as ops
def conversion(node):
    x = node.get_input(0)
    t = x.get_element_type()
    greater = ops.greater(x, ops.constant([node.get_attribute("alpha")], t))
    casted = ops.convert(greater, t.get_type_name())
    return ops.multiply(x, casted).outputs()      # 返回输出列表

core.add_extension(ConversionExtension("ThresholdedRelu", conversion))

model = core.read_model("model.onnx")             # 现在能读含 ThresholdedRelu 的 ONNX 了
```

其中：

  - `OpExtension("框架算子名", "OpenVINO
    算子名")`：一对一映射，属性名相同就自动对应；属性名、类型不同时可以加属性映射。
  - `ConversionExtension("框架算子名",
    回调)`：回调拿到一个节点对象，可以读输入（`node.get_input(i)`）和属性（`node.get_attribute(name)`），返回若干个
    OpenVINO 节点的输出，因此可以把一个算子翻译成「多个算子的组合」。
  - 示例里的 `ThresholdedRelu` 被分解成「比较、转换、乘」三个现有算子，所以不需要写任何内核。
  - 也可以把已经编译好的扩展库交给 `core.add_extension("libxxx.so")`。

### 转换时带上扩展

``` python
import torch
import openvino as ov
from openvino.frontend import ConversionExtension
import openvino.opset14 as ops

def convert_hardtanh(node):
    x = node.get_input(0)
    lo = node.get_values_from_const_input(1)
    hi = node.get_values_from_const_input(2)
    return ops.clamp(x, lo, hi).outputs()

ext = ConversionExtension("aten::hardtanh", convert_hardtanh)
ov_model = ov.convert_model(model, extension=[ext])    # PyTorch 的算子以 aten:: 开头
```

命令行转换用 `ovc model.onnx --extension libxxx.so`，要求扩展先编译成动态库。

## 扩展库（C++）

下面几种情况需要把扩展编译成共享库：

  - 在 `ovc`（`--extension`）里转换含自定义算子的模型；
  - 在 Python 应用里加载含自定义算子的模型（原框架模型和 IR 都算）；
  - 在支持加载扩展库的工具里使用，比如 `benchmark_app -extensions libxxx.so`，见
    [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。

做法：用 `OPENVINO_CREATE_EXTENSIONS()` 宏定义库的入口，参数是所有扩展对象的向量；用 CMake 的
`find_package(OpenVINO)` 编译成动态库；之后 `core.add_extension(路径)`。官方的
`template_extension`（`src/core/template_extension`）是完整的参考实现。用 PyPI
安装时，可以用 `openvino.utils.get_cmake_path()` 拿到 CMake 配置路径。

## 在设备上高效执行

`evaluate` 只在 CPU 上提供一个通用实现，性能有限。需要在设备上高效执行时：

  - **GPU**：用 OpenCL C 写内核，再写一个 XML 配置文件（每个自定义算子一个 `CustomLayer`
    节点）把内核参数和算子参数对应起来。配置文件可以追加到自动加载的
    `cldnn_global_custom_kernels/cldnn_global_custom_kernels.xml`，也可以在加载模型前
    `core.set_property("GPU", {"CONFIG_FILE":
    "path/to/config.xml"})`，GPU 插件的实现背景见 [OPs GPU
    Impl](0531_Tools_OV_OPs_GPUImpl.md)。
  - **CPU / NPU**：自定义算子的高性能实现需要写插件层面的代码；先尝试分解成现有算子，让融合和内核选择帮你优化，见
    [算子融合](0563_Tools_OV_MO_Fusion.md) 和
    [Snippets](0576_Tools_OV_OPs_CPUImpl_Snippets.md)。
  - 更底层的图变换要写 Transformation，插件开发见官方的 Plugin Developer Guide。

## 常见问题

  - **转换时报算子不支持**：先到官方 [Supported Framework
    Operations](https://docs.openvino.ai/2026/documentation/compatibility-and-support/supported-operations.html)
    里查，再看是否新版本已支持，升级往往比写扩展快。
  - **读入 IR 时报未知算子**：IR 里的算子类型必须已注册，在 `read_model` 之前先 `add_extension`。
  - **PyTorch 算子名怎么写**：在转换日志里找到的 `aten::xxx`；写映射时也用这个名字。
  - **Python 算子只能在 CPU 上算**：`evaluate` 只对 CPU 有效，GPU / NPU
    会因为没有对应内核而失败，要么分解成现有算子，要么提供设备内核。

## Reference

  - [OpenVINO Extensibility
    Mechanism](https://docs.openvino.ai/2026/documentation/openvino-extensibility.html)
  - [Custom OpenVINO
    Operations](https://docs.openvino.ai/2026/documentation/openvino-extensibility/custom-openvino-operations.html)
  - [Frontend
    Extensions](https://docs.openvino.ai/2026/documentation/openvino-extensibility/frontend-extensions.html)
  - [How to Implement Custom GPU
    Operations](https://docs.openvino.ai/2026/documentation/openvino-extensibility/custom-gpu-operations.html)
  - [Template extension
    参考实现](https://github.com/openvinotoolkit/openvino/tree/master/src/core/template_extension)
  - [Supported Framework
    Operations](https://docs.openvino.ai/2026/documentation/compatibility-and-support/supported-operations.html)
