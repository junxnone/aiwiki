-----

| Title     | OpenCV DNN Architecture                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:49:42Z`                                 |
| Updated @ | `2026-12-09T09:27:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1830) |

-----

# DNN 引擎架构：Net Layer Blob、新旧引擎与 importer

OpenCV 的 `dnn`
模块是一个**推理引擎**：把训练好的模型读进来，转成内部的网络表示，选后端与目标设备，逐层执行。读它的源码前要先弄清三件事：`Net`、`Layer`、`Blob`（`Mat`）怎样分工；4.x
与 5.x 里**新旧两套引擎**的差异；各种格式的 **importer** 怎样把模型变成层。本文基于 4.15-dev 与 5.2-dev
源码（`modules/dnn/include/opencv2/dnn/dnn.hpp`、`src/net_impl.cpp`、`net_impl2.cpp`、`layer_internals.hpp`、`dnn_read.cpp`、`onnx/`、`caffe/`、`tensorflow/`、`darknet/`、`tflite/`）。使用见
[OpenCV DNN 模块](1755_OpenCV_DNN.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## Net Layer Blob 的架构

### 三个核心概念

| 概念        | 对应的类型                                                                                                    | 说明                                                                   |
| --------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Net**   | `cv::dnn::Net`（`dnn.hpp`，内部是 `Net::Impl`，pimpl 模式）                                                       | 整个网络：层的集合与连接、输入输出、后端与目标的设置                                           |
| **Layer** | `cv::dnn::Layer`（继承 `Algorithm`，见 [通用设施：Algorithm、FileStorage 与 TickMeter](1801_OpenCV_Core_Utility.md)） | 一个运算节点，带参数（`blobs`，即权重）；子类在 `src/layers/` 下，如 `ConvolutionLayerImpl` |
| **Blob**  | 就是 `cv::Mat`（多维 `Mat`，内部按 NCHW 等布局解释）                                                                    | 层之间传递的数据；权重也是 `Mat`                                                  |

`Layer` 的主要虚函数（`dnn.hpp`）：

| 方法                                                             | 作用                                                                           |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `getMemoryShapes(inputs, requiredOutputs, outputs, internals)` | 由输入形状推导输出与内部缓冲的形状（建图与内存规划用）                                                  |
| `finalize(inputs, outputs)`                                    | 形状确定后做一次性准备（预算权重变换、分配 scratch、选算法）                                           |
| `forward(inputs, outputs, internals)`                          | 执行；有 `Mat` 指针向量与 `InputArrayOfArrays` 两种签名                                   |
| `supportBackend(backendId)`                                    | 是否支持某个后端，见 [其他加速后端：Vulkan、CANN、TIM-VX 与后端选择原则](1827_OpenCV_Accel_Backend.md) |
| `initCUDA`、`initNgraph`、`initVkCom`、`initCann`、`initTimVX`     | 为各后端创建对应的节点对象                                                                |
| `tryFuse(top)`、`setActivation(layer)`                          | 与上一层或下一层融合，见 [层融合 内存复用 与 图优化](1831_OpenCV_DNN_Layer.md)                      |
| `getFLOPS(inputs, outputs)`                                    | 估计计算量（用于性能统计）                                                                |
| `dynamicOutputShapes()`（5.x 里可见）                               | 输出形状是否依赖输入数据的值，见动态形状一节                                                       |

层的注册：`init.cpp` 里一长串 `CV_DNN_REGISTER_LAYER_CLASS(Slice, SliceLayer)`
一类宏把层类型字符串（如
`"Convolution"`、`"Slice"`）与类对应进工厂（`layer_factory.cpp`、`LayerFactory`）；用户也可以注册自己的层（`LayerFactory::registerLayer`）。

### Net::Impl 内部（4.x 经典引擎）

`net_impl.cpp`、`layer_internals.hpp`：

| 结构            | 内容                                                                                                                                                                                                                                                                                           |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `LayerData`   | 一个层在网络里的**节点**：`id`、`name`、`type`、`dtype`、`params`（`LayerParams`，从模型读来的属性与权重）、`inputBlobsId`（`LayerPin` 列表，每个是「哪个层的哪个输出」）、`inputLayersId`、`consumers`（谁在用我的输出）、`layerInstance`（真正的 `Ptr<Layer>`）、`outputBlobs`、`inputBlobs`、`internals`、`skip`（被融合后跳过）、`flag`（是否已分配）、各后端的包装 `*BlobsWrappers` |
| `LayerPin`    | `(lid, oid)`：层 id 加输出序号，标识图中的一条「边」                                                                                                                                                                                                                                                           |
| `layers`      | `std::map<int, LayerData>`，网络就是 `LayerData` 的有向无环图                                                                                                                                                                                                                                           |
| `blobManager` | 内存管理器，为各层输出分配与**复用**内存                                                                                                                                                                                                                                                                       |

**一次前向的流程**：

``` mermaid
flowchart LR
  A["setInput 设置输入 Mat"] --> B["setUpNet 首次或变化时"]
  B --> C["getLayersShapes 形状推导"]
  C --> D["fuseLayers 层融合"]
  D --> E["allocateLayers 内存分配与复用"]
  E --> F["forwardToLayer 按拓扑序逐层 forward"]
  F --> G["返回输出 Mat"]
```

图中第一次 `forward` 时才做
`setUpNet`（`net_impl.cpp`：`validateBackendAndTarget`、`setUpNet`
里依次完成后端检查、融合、内存分配、`finalize`），之后输入形状不变就只重复最后一步。`allocateLayer`（`net_impl.cpp`）对每个层调用
`blobManager.allocateBlobsForLayer(...)` 分配输出与内部缓冲，层用完后调用
`releaseReferences` 释放引用，使后面的层可以**重用同一块内存**。这是 DNN 内存占用小的原因，开关是环境变量
`OPENCV_DNN_DISABLE_MEMORY_OPTIMIZATIONS`（调试时可关），见
[运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)。`forwardLayer`
按 `preferableBackend` 与 `preferableTarget` 调不同的执行路径（CPU 的
`Layer::forward`，CUDA、OpenVINO、CANN 等的各自 `forward`）。

## 新旧引擎的差异与切换

**两个分支的现状（本文的源码快照）**：

| 项             | 4.15-dev                                                                       | 5.2-dev                                                                                                                                                                                                          |
| ------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 引擎枚举          | `dnn.hpp` 里没有 `EngineType`                                                     | `enum EngineType { ENGINE_AUTO=0, ENGINE_OPENCV=1, ENGINE_ORT=2 }`                                                                                                                                               |
| 网络实现文件        | `net_impl.cpp`、`net_impl_backend.cpp`、`net_impl_fuse.cpp`、`legacy_backend.cpp` | 另有 `net_impl2.cpp`（基于**图 `Graph` 与 `Arg`** 的新实现）、`adjacency_graph.cpp`、一组 `graph_fusion_*.cpp`、`graph_const_fold.cpp`、`graph_buffer_allocator.cpp`、`graph_block_layout.cpp`、`kv_cache_manager.cpp`               |
| ONNX importer | `onnx/onnx_importer.cpp`                                                       | `onnx/onnx_importer.cpp` 与 `onnx_importer2.cpp`（新）                                                                                                                                                               |
| 引擎选择          | 无，只有一个经典引擎                                                                     | `readNetFromONNX(file, engine)` 等函数带 `int engine = ENGINE_AUTO` 参数；`ENGINE_AUTO` 当前解析为 `ENGINE_OPENCV`；`ENGINE_ORT` 用 ONNX Runtime 封装（仅 ONNX，要求 `WITH_ONNXRUNTIME=ON`）；头文件注释写明 `ENGINE_OPENCV` 目前**不支持非 CPU 后端** |

两种引擎的结构差异：

| 方面    | 经典引擎（4.x）                                             | 新引擎（5.x，`net_impl2.cpp`）                                                                                                                                                                 |
| ----- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 网络表示  | 层的 map（`LayerData`），边由 `LayerPin` 表示，基本是**一个平的 DAG**  | `Graph`（含输入、输出、`prog` 层列表）、`Arg`（带名字的张量参数，有常量、输入、输出、中间类型）；**支持子图**（`If`、`Loop`、`Scan` 这类带控制流的 ONNX 算子）                                                                                   |
| 形状    | 主要是**静态**，输入形状变了要重新推导（`updateLayersShapes`）           | 以动态形状为一等公民（`dynamicOutputShapes`，`tryInferShapes`、`tryInferGraphShapes`）                                                                                                                 |
| 图优化   | `fuseLayers`（`net_impl_fuse.cpp`）：Conv+BN+激活等，直接嵌进层对象 | 独立的图遍：常量折叠（`graph_const_fold.cpp`）、多种融合（注意力、RMSNorm、MatMul 到 Gemm、QDQ、Reshape-Transpose、共享 Gemm 等 `graph_fusion_*.cpp`）、缓冲分配（`graph_buffer_allocator.cpp`）、块布局（`graph_block_layout.cpp`） |
| 内存    | `BlobManager` 按引用计数复用                                 | 基于「`useCounts` 使用计数」的缓冲池，`finalizeGraph` 里规划                                                                                                                                             |
| 新模型能力 | 受限（Transformer、控制流支持弱）                                | 面向大模型与 Transformer（KV cache 管理 `kv_cache_manager.cpp`、注意力融合）                                                                                                                             |
| 后端    | 全部后端                                                  | 以 CPU 为主，CUDA 有一部分（`cudaUploadArg` 等），其余后端逐步迁移                                                                                                                                           |

**切换方法**：

  - 4.x：没有选项，经典引擎就是唯一的；
  - 5.x：`cv::dnn::readNetFromONNX("m.onnx",
    cv::dnn::ENGINE_OPENCV)`，`ENGINE_AUTO` 目前等价；`ENGINE_ORT` 用外部的 ONNX
    Runtime 执行（需构建选项）；
  - 迁移建议：新项目面向 5.x 与新引擎；旧项目留在 4.x，用 `getAvailableBackends()`
    与测试确认模型在两个版本上都能跑，精度用
    [多后端测试](1784_OpenCV_Test_MultiBackend.md) 的方法对比，见
    [版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

## 模型加载 读取 ONNX Caffe TensorFlow 的 importer

### 统一入口 readNet

`cv::dnn::readNet(model, config,
framework)`（`dnn_read.cpp`）根据**框架名或文件扩展名**选
importer：

| 条件                                                | importer            | 函数                          |
| ------------------------------------------------- | ------------------- | --------------------------- |
| `framework=="caffe"` 或扩展名 `caffemodel`、`prototxt` | Caffe               | `readNetFromCaffe`          |
| `"tensorflow"` 或 `pb`、`pbtxt`                     | TensorFlow          | `readNetFromTensorflow`     |
| `"tflite"` 或 `tflite`                             | TFLite              | `readNetFromTFLite`         |
| `"torch"` 或 `t7`、`net`                            | Torch（旧）            | `readNetFromTorch`          |
| `"darknet"` 或 `weights`、`cfg`                     | Darknet（YOLO v3、v4） | `readNetFromDarknet`        |
| `"dldt"`、`"openvino"` 或 `bin`、`xml`               | OpenVINO IR         | `readNetFromModelOptimizer` |
| `"onnx"` 或 `.onnx`                                | ONNX                | `readNetFromONNX`           |

每个 importer 的源码在 `src/<格式>/`
下（`caffe/caffe_importer.cpp`、`tensorflow/tf_importer.cpp`、`darknet/darknet_importer.cpp`、`tflite/tflite_importer.cpp`、`onnx/onnx_importer.cpp`），共同的套路：

1.  **解析文件**：Caffe、ONNX、TensorFlow 用 **protobuf**（`3rdparty/protobuf`
    内置，源文件 `opencv-caffe.proto`、`opencv-onnx.proto`、TF 的
    `*.proto`），TFLite 用
    **FlatBuffers**（`schema.fbs`，`3rdparty/flatbuffers`），Darknet 解析
    `.cfg` 文本与 `.weights` 二进制；
2.  **图简化**：先在原始图上做模式匹配与合并（`graph_simplifier.cpp`、`onnx_graph_simplifier.cpp`、`tf_graph_simplifier.cpp`）：把「Reshape+Transpose」「MatMul+Add」「LayerNorm
    分解的多个小算子」等合并成 OpenCV 里存在的单个层；
3.  **逐节点转换**：遍历节点，为每个节点创建 `LayerParams`（类型字符串、属性、权重 `Mat`），调用
    `net.addLayer(name, type, dtype, params)` 并 `connect` 到输入；权重从模型的
    initializer 或常量节点取出；
4.  **输入输出**：登记网络输入名，`registerOutput`；
5.  **返回 `Net`**，此时只是**结构**，尚未分配内存与融合，首次 `forward` 时才做。

**ONNX importer 特写**：`ONNXImporter::populateNet` 遍历节点，按算子类型分派到各
`parseXxx` 函数（如卷积、Gemm、Reshape），每个函数把 ONNX 属性映射到 OpenCV
层参数；不支持的算子在日志里报告并生成占位层（`not_implemented_layer.cpp`），首次
`forward` 时才失败。ONNX 对 opset 版本敏感，所以模型导出时建议用较稳妥的 opset，并先用
`onnx-simplifier` 化简。新增算子的步骤见 [ONNX
解析器的实现与新增算子支持](1831_OpenCV_DNN_Layer.md) 与
[新增一个 DNN 层的完整流程](1831_OpenCV_DNN_Layer.md)。

**从自己的流程里排错**：模型读取失败时，用 `OPENCV_LOG_LEVEL=DEBUG` 看 importer
打印的节点信息；`net.getLayerNames()`、`net.getUnconnectedOutLayersNames()`、`net.dump()`
或 `dumpToFile` 查看读进来的结构；对比原框架（PyTorch、ONNX Runtime）的输出验证数值，见
[精度测试写法](1782_OpenCV_Test_Accuracy.md)。

## Reference

  - OpenCV
    源码：`modules/dnn/include/opencv2/dnn/dnn.hpp`、`modules/dnn/src/net_impl.cpp`、`net_impl2.cpp`、`layer_internals.hpp`、`dnn_read.cpp`、`init.cpp`、`onnx/onnx_importer.cpp`、`onnx_importer2.cpp`、`caffe/`、`tensorflow/`、`darknet/`、`tflite/`
  - OpenCV 文档：Deep Neural Network module（`dnn.hpp`）
