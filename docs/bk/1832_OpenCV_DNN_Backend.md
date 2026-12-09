-----

| Title     | OpenCV DNN Backend                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:49:57Z`                                 |
| Updated @ | `2026-12-09T09:27:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1832) |

-----

# DNN 后端接入：OpenCV CPU OpenCL CUDA、OpenVINO 子图与 INT8 量化

DNN 的「后端」（backend）是怎样接到引擎上的，决定了一个新设备或新推理库能否加进来、能加速多少。本文基于 4.15-dev
源码（`modules/dnn/src/net_impl_backend.cpp`、`net_openvino.cpp`、`ie_ngraph.cpp`、`net_cann.cpp`、`legacy_backend.cpp`、`op_cuda.cpp`、`cuda4dnn/`、`ocl4dnn/`、`net_quantization.cpp`、`int8layers/`），讲
OpenCV 自带 CPU、OpenCL、CUDA 后端怎么接入、OpenVINO 后端的子图转换、INT8 量化推理。后端的总览与选择见
[其他加速后端：Vulkan、CANN、TIM-VX
与后端选择原则](1827_OpenCV_Accel_Backend.md)，引擎结构见 [DNN
引擎架构：Net Layer Blob、新旧引擎与
importer](1830_OpenCV_DNN_Architecture.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## DNN 后端 OpenCV CPU OpenCL CUDA 的接入

### 统一的接入机制

每个后端要回答四个问题：这个层我支持吗（`supportBackend`）、怎么把这个层变成后端的节点（`initXxx`）、数据怎么在后端内存与主机
`Mat` 之间包装（`BackendWrapper`）、怎么执行（`forward` 路径）。对应：

| 抽象                                     | 作用                                                                                                                                                                                                                             |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Layer::supportBackend(int backendId)` | 层是否支持该后端；`DNN_BACKEND_OPENCV` 恒真                                                                                                                                                                                               |
| `Layer::initXxx(...)`                  | 为后端创建 `BackendNode`：`initCUDA`、`initNgraph`、`initVkCom`、`initCann`、`initTimVX`、`initWebnn`、`initHalide`                                                                                                                        |
| `BackendNode`                          | 后端的**算子对象**（如 CUDA 的 `CUDABackendNode`、OpenVINO 的 `InfEngineNgraphNode`）                                                                                                                                                       |
| `BackendWrapper`                       | 后端的**数据对象**包装：持有设备内存，与主机 `Mat` 同步；`Net::Impl::wrap(Mat&)` 按当前后端创建                                                                                                                                                              |
| `Net::Impl::initBackend(blobsToKeep)`  | 首次前向时初始化后端：根据 `preferableBackend` 派发到 `initCUDABackend`、`initVkComBackend`、`initTimVXBackend`、`initWebnnBackend`、`initHalideBackend`（编译时没开对应选项时抛 `StsNotImplemented`，文字是「This OpenCV version is built without support of ...」） |
| `Net::Impl::forwardLayer(ld)`          | 执行一个层：按后端走不同路径                                                                                                                                                                                                                 |

**两种接入风格**：

1.  **逐层风格**：后端为每个支持的层创建一个节点，图仍按层顺序执行。CUDA、Vulkan、TIM-VX 的
    `initXxxBackend` 属于这种；
2.  **整图或子图风格**：把一组层**一起交给后端的图编译器**，后端自己调度。OpenVINO、CANN 是这种，它们通过**继承
    `Net::Impl`**
    实现（`NetImplOpenVINO`、`NetImplCann`，`net_openvino.cpp`、`net_cann.cpp`，重写
    `initBackend`、`fuseLayers`、`forwardLayer`）；`initBackend`
    里对这两个后端的分支直接 `CV_Assert(0 && "Inheritance
    must be used ...")`，因为它们不走基类流程。

### OpenCV 自带的 CPU 与 OpenCL

  - **CPU**：`DNN_BACKEND_OPENCV` + `DNN_TARGET_CPU`，每层 `Layer::forward`
    的 CPU 实现，卷积用 `cpu_kernels` 的快速路径，见 [DNN 层开发：ONNX
    算子、新增层、融合、卷积优化与动态形状](1831_OpenCV_DNN_Layer.md)；`DNN_TARGET_CPU_FP16`
    只支持 ARM；
  - **OpenCL**：仍是 `DNN_BACKEND_OPENCV`，目标为 `DNN_TARGET_OPENCL` 或
    `DNN_TARGET_OPENCL_FP16`（`initBackend` 里的断言就是 `preferableTarget ==
    DNN_TARGET_CPU || DNN_TARGET_CPU_FP16 ||
    IS_DNN_OPENCL_TARGET(...)`）。层的 `forward` 开头用
    `CV_OCL_RUN(IS_DNN_OPENCL_TARGET(preferableTarget),
    forward_ocl(...))`，`forward_ocl` 用 `UMat` 与 OpenCL kernel 实现，见
    [算子如何走到
    OpenCL](1774_OpenCV_OpenCL_Dispatch.md)。卷积、全连接、池化、LRN、Softmax
    有专门的 **ocl4dnn**
    实现（`ocl4dnn/src/ocl4dnn_conv_spatial.cpp`、`ocl4dnn_inner_product.cpp`
    等，含**自动调优**：对同一层尝试多种 kernel 配置，把最快的缓存起来）；
  - 环境变量 `OPENCV_DNN_OPENCL_ALLOW_ALL_DEVICES` 控制是否允许在所有 OpenCL 设备上启用
    DNN 的 OpenCL 目标（默认不是所有设备都允许，具体的设备白名单见 `dnn_params.cpp` 与 OpenCL
    目标检查代码），见 [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)；
  - `DNN_TARGET_OPENCL_FP16` 用半精度计算，更快但需验证精度。

### CUDA 后端

结构在 `src/cuda4dnn/`：

| 目录                           | 内容                                                                                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `csl/`（CUDA Support Library） | C++ 对 CUDA 与 cuDNN、cuBLAS 的封装：`stream.hpp`、`event.hpp`、`memory.hpp`、`pointer.hpp`、`span.hpp`、`tensor.hpp`、`tensor_ops.hpp`（调 cuDNN）、`workspace.hpp`、`cublas.hpp`、`cudnn/`       |
| `kernels/`                   | 手写的 CUDA kernel（`.cu`）：逐元素、归一化、`permute`、`slice`、`resize` 等                                                                                                                     |
| `primitives/`                | 每个层对应一个 **primitive**（`convolution.hpp`、`pooling.hpp`、`eltwise.hpp`、`softmax.hpp`、`matmul.hpp`、`layer_norm.hpp` 等），实现 `CUDABackendNode` 的 `forward(inputs, outputs, workspace)` |
| `init.hpp`                   | 初始化：设备、cuDNN 句柄、流                                                                                                                                                               |

流程：层的 `initCUDA(context, inputs, outputs)` 返回一个 `CUDABackendNode`，里面是对应的
primitive；`Net::Impl::initCUDABackend` 创建共享的 CUDA 上下文（流、cuDNN 与 cuBLAS
句柄、**工作区 workspace** 统一分配），为各层的输入输出创建 `CUDABackendWrapper`（设备内存
`Tensor`），并处理主机与设备间的同步（`cudaD2HBackgroundTransfers` 等字段在 `LayerData`
里）；`DNN_TARGET_CUDA_FP16` 用半精度张量。融合在 CUDA 下也有（卷积加激活用 cuDNN 的融合接口）。

要点：权重上传一次后常驻显存；输入输出在主机与设备间的拷贝是主要额外开销；首次前向包含 cuDNN 算法选择，会比后续慢，需要预热。

### 新增一个后端的步骤

1.  定义后端 id（`dnn.hpp` 的 `Backend` 枚举）与目标；
2.  实现 `BackendNode` 与 `BackendWrapper` 子类；
3.  在需要支持的层里实现 `supportBackend` 与 `initXxx`；
4.  在 `Net::Impl` 里添加初始化（逐层风格）或继承 `Net::Impl`（整图风格）；
5.  在 `getAvailableBackends()` 的注册里加入组合；
6.  写测试：`modules/dnn/test` 里的测试用 `dnnBackendsAndTargets()`
    把所有可用的（后端，目标）组合参数化（见
    [多后端测试](1784_OpenCV_Test_MultiBackend.md)），新后端加进去就自动参与。

## OpenVINO 后端的接入与子图转换

OpenVINO 后端用 `DNN_BACKEND_INFERENCE_ENGINE`（内部会被换成
`DNN_BACKEND_INFERENCE_ENGINE_NGRAPH`，`setPreferableBackend`
里做了转换），构建要求见 [后端编译：CUDA、IPP MKL OpenVINO、OpenCL
Vulkan](1795_OpenCV_Build_Backend.md)，目标有
`DNN_TARGET_CPU`、`OPENCL`、`OPENCL_FP16`、`MYRIAD`、`HDDL`、`NPU`。

**子图转换**（`net_openvino.cpp` 的 `NetImplOpenVINO::initBackend`）：

1.  **逐层「包」成 nGraph 节点**：对每个层，若
    `layer->supportBackend(preferableBackend)` 为真，调用 `initNgraph(...)`
    把它变成一个 **nGraph（`ov::Node`）** 节点（`InfEngineNgraphNode`），日志里显示
    `DNN/IE: wrap layer <name>@<type>`；
2.  **分组成子网络**：相邻、都被支持的层被归入同一个 `InfEngineNgraphNet`（一个 OpenVINO 的
    `ov::Model`）；遇到**不被支持的层**（`backendNodes` 里没有对应节点），子网络在这里**断开**，该层回退到
    OpenCV 的 CPU 实现，其后的支持层开新的子网络；源码里「mark input pins as outputs from
    other subnetworks」的部分，就是在子网络边界处，把「别的子网络（或 CPU
    层）产生的数据」声明为本子网络的输入、把「要被别人使用的中间结果」声明为输出；
3.  **编译**：每个子网络独立交给 OpenVINO 的 `Core::compile_model`（在 `ie_ngraph.cpp`
    里）创建推理请求，权重常量作为 nGraph 常量嵌入；
4.  **执行**：`forwardLayer`：对分到 OpenVINO 的层，找到所属的 `InfEngineNgraphNet`，调用
    `net->forward(...)` 执行**所属的整个子网络**（`forwardLayer` 里
    `ieNode->net->forward(ld.outputBlobsWrappers,
    isAsync)`），支持异步推理（`isAsync`）；CPU 层照常执行；
5.  **融合**：`NetImplOpenVINO` 重写了 `fuseLayers`，融合策略与经典路径不同（OpenVINO
    自己有图优化），具体的融合规则请读 `net_openvino.cpp` 里的该函数。

**含义与建议**：

  - **覆盖率决定效果**：回退的层越多，子网络越碎，边界上的数据拷贝越多（OpenVINO 的内存与 OpenCV 的 `Mat`
    之间要来回），性能越差。先用 `getAvailableBackends()`
    与日志（`OPENCV_LOG_LEVEL=DEBUG` 看 `wrap layer`
    与没被包的层）确认主要的层都被覆盖；
  - **直接读 IR**：`readNetFromModelOptimizer` 读 OpenVINO 的 `.xml` 与
    `.bin`（`NetImplOpenVINO::createNetworkFromModelOptimizer`），这时整个模型原本就是
    OpenVINO 的图，只能用 OpenVINO 后端，由它整体执行，是最完整的路径；
  - **版本匹配**：OpenVINO 版本与 OpenCV 的配套关系影响支持的算子，配置时的 `INF_ENGINE_RELEASE`
    宏记录了版本；
  - **量化网络**：源码里 `setPreferableBackend` 明确：量化网络只支持默认（OpenCV）、TIM-VX 与
    OpenVINO 后端，其他后端会被警告并改回 OpenCV 后端；OpenVINO
    后端对量化网络的版本还有门槛（`INF_ENGINE_VER_MAJOR_LT(INF_ENGINE_RELEASE_2023_0)`
    的判断）。

## DNN 的 INT8 量化推理

**量化的目的**：用 8 位整数代替 32 位浮点，权重与激活的存储与带宽降到 1/4，用整数 SIMD（`v_dotprod`
一类、VNNI、`SDOT`）加速，常见 1.5 到 3 倍速度提升，精度略有下降。线性量化：

$$ q =
\\operatorname{clamp}\\left(\\operatorname{round}\\left(\\frac{x}{s}\\right)
+ z,; -128,; 127\\right), \\qquad x \\approx s,(q - z) $$

其中：$x$ 为浮点值，$q$ 为 INT8 值，$s$ 为缩放因子（scale），$z$ 为零点（zero point）。**对称量化**时
$z = 0$（权重常用），**非对称量化**用于激活。\*\*逐通道（per-channel）\*\*量化给每个输出通道一个
$s$，精度更好。

**两种使用方式**：

1.  **加载已量化的 ONNX 模型**（QDQ 格式或 QLinear 算子）：importer（见 [DNN 引擎架构：Net
    Layer Blob、新旧引擎与 importer](1830_OpenCV_DNN_Architecture.md)）识别
    `QuantizeLinear`、`DequantizeLinear`、`QLinearConv`、`QLinearMatMul`
    等，直接构建 INT8 层；
2.  **用 OpenCV 自己量化**：`Net::quantize(calibData, inputsDtype,
    outputsDtype,
    perChannel)`（`net.cpp`、`net_quantization.cpp`），把一个浮点网络变成
    INT8 网络。

**`Net::quantize` 的流程**（`net_quantization.cpp`）：

1.  **前置检查**：网络只能量化一次（再量化会报「Cannot quantize a quantized
    net」）；输入输出的数据类型只能是 `CV_32F` 或 `CV_8S`；
2.  **校准**：临时关闭融合并用 CPU 后端，把**校准数据**（代表性的输入 `Mat`，或多输入时的 `Mat`
    向量，数量等于输入个数）喂给网络前向，记录**每层输出的取值范围**；
3.  **计算缩放与零点**：对每个层的输出，由范围算出 $s$ 与 $z$（`std::vector<std::vector<float>>
    scales, zeropoints`）；
4.  **逐层量化**：对每个层调用 `Layer::tryQuantize(scales, zeropoints,
    params)`，层把自己转成对应的 **INT8 层**，成功返回 true，不能量化的层保持浮点，前后自动插入
    `Quantize` 与 `Dequantize`（`Requantize`）层；INT8 层在
    `src/int8layers/`（卷积、全连接、池化、Softmax、逐元素、Eltwise、BatchNorm、Scale
    等）与 `all_layers.hpp` 里的
    `ConvolutionLayerInt8`、`PoolingLayerInt8`、`InnerProductLayerInt8`
    等；
5.  **返回新的 `Net`**，并标记为已量化（`netWasQuantized`）。

**INT8 卷积的实现要点**（`int8layers/convolution_layer.cpp`）：权重预量化并打包，累加用
`int32`，输出前用**重量化**（乘以 $s\_{in} s\_w / s\_{out}$ 的定点倍数加移位）转回 INT8；融合的偏置在
`int32` 域；有 SIMD 实现，另有针对特定指令集扩展的内核文件（如 `int8layers/layers_rvp052.cpp`）。

**限制与注意**：

| 点    | 说明                                                                          |
| ---- | --------------------------------------------------------------------------- |
| 后端   | 仅 OpenCV CPU、TIM-VX（NPU）、OpenVINO 支持，见上；CUDA 与 OpenCL 目标下量化网络会被改回 OpenCV 后端 |
| 精度   | 一定要用真实数据验证精度（分类的 Top-1、检测的 mAP），校准数据要有代表性（几十到几百张）；对敏感层（首尾层、`Softmax` 前）保持浮点 |
| 算子覆盖 | 只有实现了 `tryQuantize` 的层能量化，注意融合后的结构差异                                        |
| 动态量化 | `quantize_dynamic_layer.cpp` 提供运行时动态量化激活的层，不需要校准                            |
| 工具   | 复杂模型常用 ONNX Runtime 或 OpenVINO NNCF 先量化，再导入 OpenCV                          |

量化的精度与速度评估方法见
[量化总览](0312_MO_Quantization.md)、[性能分析方法](1805_OpenCV_Profile_Method.md)。

## Reference

  - OpenCV
    源码：`modules/dnn/src/net_impl_backend.cpp`、`net_openvino.cpp`、`ie_ngraph.cpp`、`net_cann.cpp`、`op_cuda.cpp`、`cuda4dnn/`、`ocl4dnn/`、`net_quantization.cpp`、`int8layers/`、`modules/dnn/include/opencv2/dnn/dnn.hpp`、`all_layers.hpp`
  - OpenVINO 文档：Integrate with OpenVINO Runtime；Jacob et al.,
    *Quantization and Training of Neural Networks for Efficient
    Integer-Arithmetic-Only Inference*, CVPR 2018
