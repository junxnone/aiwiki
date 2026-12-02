-----

| Title     | Tools OV IE                                           |
| --------- | ----------------------------------------------------- |
| Created @ | `2018-11-11T15:07:02Z`                                |
| Updated @ | `2026-12-02T10:47:42Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/180) |

-----

# Inference Engine

Inference Engine（IE）是 OpenVINO 早期的推理 API 名字。**IE 的 API 1.0 已在 OpenVINO
2024.0 停止支持**（2023.2 是最后一个支持它的版本），2022.1 起的 API 2.0 把它取代，库名也从
`inference_engine` 变成 `openvino`，所以现在更常说 **OpenVINO Runtime**。本文按现在的 API
2.0 讲推理引擎的构成、使用步骤和设备插件，并列出新旧对照，方便读懂老代码。第一次动手见
[第一个推理程序](0935_Tools_OV_Quickstart.md)。

## 构成：核心库、插件、前端

``` mermaid
flowchart TB
    APP[应用 Python C++ C Node.js] --> CORE[openvino 核心库 ov::Core]
    CORE --> FE[前端 IR ONNX TF TFLite Paddle PyTorch]
    CORE --> AUTO[AUTO HETERO BATCH 调度插件]
    CORE --> CPU[CPU 插件]
    CORE --> GPU[GPU 插件]
    CORE --> NPU[NPU 插件]
    AUTO --> CPU
    AUTO --> GPU
    AUTO --> NPU
```

图中：

  - 应用只和核心库（`ov::Core`）打交道；核心库按需加载**前端**（读各种格式的模型）和**设备插件**（在具体硬件上编译、执行）。
  - AUTO、HETERO、BATCH 这类调度插件自己不做计算，而是在 CPU / GPU / NPU 插件之上决定怎么用设备，见
    [AUTO / HETERO / MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。
  - 关键结论：同一份应用代码，只换设备名字符串，就能换设备；插件是动态库，按需加载。

库文件（Linux / Windows）：

| 部分     | Linux                                                                                          | Windows                         |
| ------ | ---------------------------------------------------------------------------------------------- | ------------------------------- |
| 核心库    | `libopenvino.so`                                                                               | `openvino.dll`                  |
| CPU 插件 | `libopenvino_intel_cpu_plugin.so`                                                              | `openvino_intel_cpu_plugin.dll` |
| GPU 插件 | `libopenvino_intel_gpu_plugin.so`                                                              | `openvino_intel_gpu_plugin.dll` |
| NPU 插件 | `libopenvino_intel_npu_plugin.so`                                                              | `openvino_intel_npu_plugin.dll` |
| 调度插件   | `libopenvino_auto_plugin.so`、`libopenvino_hetero_plugin.so`、`libopenvino_auto_batch_plugin.so` | 对应的 `.dll`                      |
| 前端     | `libopenvino_ir_frontend.so`、`libopenvino_onnx_frontend.so` 等                                  | 对应的 `.dll`                      |

表中：库名取自常见安装；不同版本和打包方式下文件名可能略有差别，以安装目录为准。早期的
`libMKLDNNPlugin.so`、`libclDNNPlugin.so`、MYRIAD、HDDL、FPGA、GNA
等插件已经不再提供。

## 使用步骤

| 步骤               | Python                                        | C++                                |
| ---------------- | --------------------------------------------- | ---------------------------------- |
| 创建核心对象           | `core = ov.Core()`                            | `ov::Core core;`                   |
| 读取模型             | `model = core.read_model("m.xml")`            | `core.read_model("m.xml")`         |
| 指定输入输出格式、预处理（可选） | `ov.preprocess.PrePostProcessor(model)`       | `ov::preprocess::PrePostProcessor` |
| 编译并载入到设备         | `compiled = core.compile_model(model, "CPU")` | `core.compile_model(model, "CPU")` |
| 创建推理请求           | `req = compiled.create_infer_request()`       | `compiled.create_infer_request()`  |
| 设置输入             | `req.set_input_tensor(t)` 或直接传 numpy          | `req.set_input_tensor(t)`          |
| 执行推理             | `req.infer()`（同步）、`req.start_async()`（异步）     | `req.infer()`、`req.start_async()`  |
| 取输出              | `req.get_output_tensor()`                     | `req.get_output_tensor()`          |

表中：同步和异步的选择见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md)；预处理见 [OpenVINO
优化](0509_Tools_OV_Optimizations.md)；`compile_model`
可以加配置字典，如性能提示，并可以开启
[模型缓存](0943_Tools_OV_ModelCache.md)。

``` python
import openvino as ov

core = ov.Core()
for d in core.available_devices:
    print(d, core.get_property(d, "FULL_DEVICE_NAME"))   # 例如 CPU / GPU / NPU 及其型号

model = core.read_model("model.xml")
compiled = core.compile_model(model, "AUTO")             # AUTO 自动选设备
print(compiled.get_property("EXECUTION_DEVICES"))        # 实际执行用的设备
```

## 新旧 API 对照

读老代码时用这张表对应：

| 旧（Inference Engine API 1.0）                  | 新（API 2.0）                                           |
| -------------------------------------------- | ---------------------------------------------------- |
| `IECore`、`InferenceEngine::Core`             | `ov.Core`、`ov::Core`                                 |
| `read_network()`、`CNNNetwork`、`CNNNetReader` | `read_model()`、`ov.Model`                            |
| `load_network()`、`ExecutableNetwork`         | `compile_model()`、`CompiledModel`                    |
| `InferRequest`、`Blob`                        | `InferRequest`、`Tensor`                              |
| `set_batch_size`、`reshape` 前先加载网络            | `model.reshape(...)`，见 [Tips](0184_Tools_OV_Tips.md) |
| `from openvino.inference_engine import ...`  | `import openvino as ov`                              |
| `from openvino.runtime import ...`           | `from openvino import ...`（2026.0 起旧命名空间已移除）         |
| 输入输出用名字取 `Blob`                              | 用 `get_input_tensor` / `get_output_tensor` 或按端口取     |

表中：概念基本一一对应，数据容器由 `Blob` 换成 `Tensor`，模型对象由 `CNNNetwork` 换成
`ov.Model`，编译对象由 `ExecutableNetwork` 换成 `CompiledModel`。

## 设备与调度

  - 支持的设备：CPU、GPU、NPU。早期文档里的 VPU（MYRIAD、HDDL）、FPGA、GNA 已不在支持列表里；`HETERO`
    的含义是把一张图拆到多个设备，`MULTI` 现在只是 `AUTO` 的映射。
  - 设备特性查询：`core.get_property(device,
    "SUPPORTED_PROPERTIES")`，看一个设备能设置哪些属性。
  - 各设备的功能支持矩阵见 [OpenVINO](0185_Tools_OV.md)；NPU 的特点见 [OPs NPU
    Impl](0575_Tools_OV_OPs_NPUImpl.md)。

## 基准测试

C++ 和 Python 都有 `benchmark_app`，参数基本一致，用法见
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。

## Reference

  - [OpenVINO Runtime
    集成指南](https://docs.openvino.ai/2026/openvino-workflow/running-inference.html)
  - [Supported
    Devices](https://docs.openvino.ai/2026/documentation/compatibility-and-support/supported-devices.html)
  - [Legacy Features and Components（IE API 1.0
    的状态）](https://docs.openvino.ai/2026/documentation/legacy-features.html)
  - [Inference Devices and
    Modes](https://docs.openvino.ai/2026/openvino-workflow/running-inference/inference-devices-and-modes.html)
  - [Benchmark
    Tool](https://docs.openvino.ai/2026/get-started/learn-openvino/openvino-samples/benchmark-tool.html)
