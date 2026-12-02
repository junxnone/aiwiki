-----

| Title     | Tools OV Quickstart                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:38Z`                                |
| Updated @ | `2026-12-02T10:45:38Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/935) |

-----

# 第一个推理程序

用一个小模型把 OpenVINO 的完整流程走一遍：**转换模型 → 读入 → 编译到设备 → 推理 → 取结果**，先用 Python，再用
C++。需要先按 [安装与环境配置](0931_Tools_OV_Install.md) 装好运行时。

## 流程概览

``` mermaid
flowchart LR
    A[框架模型 PyTorch ONNX TF] -->|convert_model 或 ovc| B[ov.Model 或 IR xml+bin]
    B -->|read_model| C[ov.Model]
    C -->|compile_model 指定设备| D[CompiledModel]
    D -->|create_infer_request| E[InferRequest]
    E -->|infer| F[输出 Tensor]
```

图中：

  - 左边是训练框架的模型，经 [ovc / convert\_model](0936_Tools_OV_OVC.md) 变成
    OpenVINO 自己的模型表示（`ov.Model`），可以保存成 IR（`.xml` 描述结构、`.bin` 存权重）。
  - `compile_model`
    是关键的一步：把和硬件无关的模型编译成**指定设备**上的可执行对象，融合、布局选择等硬件相关优化在这里发生，见
    [算子融合](0563_Tools_OV_MO_Fusion.md)、[布局重排](0565_Tools_OV_MO_Layout.md)。
  - 推理请求（`InferRequest`）持有输入输出张量，`infer()` 是同步调用；要并行处理多路输入请看
    [异步推理与多流](0937_Tools_OV_AsyncInfer.md)。

## Python 版

下面的例子用 torchvision 的 ResNet-18，不需要准备任何文件（权重会自动下载）：

``` python
import numpy as np
import torch
import torchvision
import openvino as ov

# 1. 转换：PyTorch 模型 → ov.Model，并保存成 IR
model = torchvision.models.resnet18(weights=torchvision.models.ResNet18_Weights.DEFAULT).eval()
ov_model = ov.convert_model(model, example_input=torch.zeros(1, 3, 224, 224))
ov.save_model(ov_model, "resnet18.xml")       # 同时生成 resnet18.bin，权重默认压缩成 FP16

# 2. 读入并编译到设备
core = ov.Core()
print(core.available_devices)                  # 例如 ['CPU', 'GPU', 'NPU']
compiled = core.compile_model("resnet18.xml", "CPU")

# 3. 推理：compiled(...) 是 infer_new_request 的简写
x = np.random.rand(1, 3, 224, 224).astype(np.float32)
result = compiled(x)[0]                        # 按输出序号取结果
print(result.shape, int(result.argmax()))      # (1, 1000) 和得分最高的类别 id
```

其中：

  - `example_input`：用来跟踪（trace）PyTorch 模型的示例输入，形状决定转换后模型的输入形状。
  - `core.compile_model(path, device)` 可以直接收路径，等价于先 `read_model` 再
    `compile_model`。
  - `compiled(x)` 返回按输出排列的结果字典，可以用序号（`[0]`）、输出端口或输出名取值。
  - 设备名可以换成 `"GPU"`、`"NPU"`，或 `"AUTO"` 让运行时自动挑选，见 [AUTO / HETERO /
    MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。

### 加上预处理

真实图像是 `uint8`、`NHWC`、BGR，而模型要的是 `float32`、`NCHW`、RGB 并做归一化。把这些步骤写进模型，用
`PrePostProcessor`，让预处理和模型一起在设备上执行，细节见 [OpenVINO
优化](0509_Tools_OV_Optimizations.md)。官方的 `hello_classification`
示例就是这个套路：设置输入张量信息 → 加缩放步骤 → 声明模型布局 → `build()`。

## C++ 版

``` cpp
#include <iostream>
#include <openvino/openvino.hpp>

int main() {
    ov::Core core;
    std::shared_ptr<ov::Model> model = core.read_model("resnet18.xml");
    ov::CompiledModel compiled = core.compile_model(model, "CPU");
    ov::InferRequest request = compiled.create_infer_request();

    ov::Tensor input = request.get_input_tensor();          // 形状 [1,3,224,224]，类型 f32
    float* data = input.data<float>();
    for (size_t i = 0; i < input.get_size(); ++i) data[i] = 0.5f;

    request.infer();                                         // 同步推理

    ov::Tensor output = request.get_output_tensor();
    const float* scores = output.data<const float>();
    size_t best = 0;
    for (size_t i = 1; i < output.get_size(); ++i)
        if (scores[i] > scores[best]) best = i;
    std::cout << "top-1 class id: " << best << std::endl;
    return 0;
}
```

对应的 `CMakeLists.txt`：

``` cmake
cmake_minimum_required(VERSION 3.26)
project(hello_ov)
find_package(OpenVINO REQUIRED COMPONENTS Runtime)
add_executable(hello_ov main.cpp)
target_link_libraries(hello_ov PRIVATE openvino::runtime)
```

其中：

  - `ov::Model` 是读入后的模型（图），`ov::CompiledModel`
    是编译到设备后的模型，`ov::InferRequest`
    是一次推理的执行上下文，`ov::Tensor` 是输入输出数据。
  - 用 APT 或压缩包安装时，先 `source setupvars.sh`（Windows 用 `setupvars.bat`）或设置
    `OpenVINO_DIR`，CMake 才找得到 OpenVINO。
  - 输入张量直接用 `get_input_tensor()` 拿到的，数据拷贝一次；已经有数据缓冲区时，可以用
    `ov::Tensor(type, shape, ptr)` 包装而不分配新内存，官方示例就是这么做的。

## 从旧的 Inference Engine API 迁移

2022 年之前的代码用的是 Inference Engine API（1.0），2.0 版 API 的对应关系如下，详见 [Inference
Engine](0180_Tools_OV_IE.md)：

| 旧 API                                 | 现在                                           |
| ------------------------------------- | -------------------------------------------- |
| `IECore` / `Core`（`inference_engine`） | `ov.Core` / `ov::Core`                       |
| `read_network()`、`CNNNetwork`         | `read_model()`、`ov.Model`                    |
| `load_network()`、`ExecutableNetwork`  | `compile_model()`、`CompiledModel`            |
| `InferRequest`、`infer()`              | 同名，`infer()` 不变                              |
| `from openvino.runtime import ...`    | `from openvino import ...`（2026.0 起旧命名空间已移除） |

表中：函数名从「网络」换成「模型」，其余概念一一对应；旧代码改名后基本可以直接运行。

## 官方示例

  - Python：`samples/python/hello_classification`（读图、预处理、推理、打印 Top-10）。
  - C++：`samples/cpp/hello_classification`，结构相同，另有
    `hello_reshape_ssd`、`hello_query_device` 等。
  - 官方在示例末尾提醒：示例只是 API 演示，**测性能请用
    [benchmark\_app](0934_Tools_OV_BenchmarkApp.md)**。
  - 更多可运行的教程见 [OpenVINO Notebooks](0933_Tools_OV_Notebooks.md)。

## Reference

  - [OpenVINO
    Samples](https://docs.openvino.ai/2026/get-started/learn-openvino/openvino-samples.html)
  - [hello\_classification（Python）](https://github.com/openvinotoolkit/openvino/tree/master/samples/python/hello_classification)
  - [hello\_classification（C++）](https://github.com/openvinotoolkit/openvino/tree/master/samples/cpp/hello_classification)
  - [Model
    Preparation](https://docs.openvino.ai/2026/openvino-workflow/model-preparation.html)
