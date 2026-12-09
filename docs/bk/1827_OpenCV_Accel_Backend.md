-----

| Title     | OpenCV Accel Backend                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:49:21Z`                                 |
| Updated @ | `2026-12-09T09:27:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1827) |

-----

# 其他加速后端：Vulkan、CANN、TIM-VX 与后端选择原则

OpenCV 里的加速后端并不只有 CUDA 与 OpenCL。DNN 模块通过统一的 `Backend` 与 `Target`
枚举接入了一批后端：Vulkan（`VKCOM`）、华为昇腾 CANN、芯原 TIM-VX 的
NPU、WebNN、Halide 等。它们的共同点是：**以 DNN 子图为单位**接入，不是通用的图像算子加速。本文基于 4.15-dev
源码（`modules/dnn/include/opencv2/dnn/dnn.hpp`、`modules/dnn/src/op_vkcom.cpp`、`vkcom/`、`op_cann.cpp`、`net_cann.cpp`、`op_timvx.cpp`、`cmake/OpenCVFindCANN.cmake`、`OpenCVFindTIMVX.cmake`），讲这几个后端的现状与接入方式，并总结选后端的通用原则。DNN
引擎本身见 [DNN 引擎架构：Net Layer Blob](1830_OpenCV_DNN_Architecture.md)，其他后端见
[OpenCL 加速架构](1772_OpenCV_OpenCL_Architecture.md)、[CUDA 模块：cv::cuda
组成、GpuMat Stream Event 与 cudev](1825_OpenCV_CUDA_Module.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## DNN 的 Backend 与 Target

`dnn.hpp` 里的两个枚举（4.x 与 5.x 的名字集合基本一致，细节以所用分支为准）：

| `Backend`                      | 含义                                                         |
| ------------------------------ | ---------------------------------------------------------- |
| `DNN_BACKEND_DEFAULT`          | 等于 `OPENCV_DNN_BACKEND_DEFAULT`，可以用 CMake 或配置参数指定          |
| `DNN_BACKEND_OPENCV`           | OpenCV 自带的实现（CPU、OpenCL）                                   |
| `DNN_BACKEND_INFERENCE_ENGINE` | Intel OpenVINO，目标含 CPU、OPENCL、OPENCL\_FP16、MYRIAD、HDDL、NPU |
| `DNN_BACKEND_CUDA`             | CUDA（cuDNN）                                                |
| `DNN_BACKEND_VKCOM`            | Vulkan 计算                                                  |
| `DNN_BACKEND_CANN`             | 华为昇腾 CANN                                                  |
| `DNN_BACKEND_TIMVX`            | 芯原 TIM-VX（NPU）                                             |
| `DNN_BACKEND_WEBNN`            | WebNN（浏览器）                                                 |
| `DNN_BACKEND_HALIDE`           | Halide（调度语言，历史后端）                                          |

| `Target`                                                | 含义                              |
| ------------------------------------------------------- | ------------------------------- |
| `DNN_TARGET_CPU`、`DNN_TARGET_CPU_FP16`（只支持 ARM）         | CPU，FP16 低精度加速                  |
| `DNN_TARGET_OPENCL`、`DNN_TARGET_OPENCL_FP16`            | OpenCL GPU                      |
| `DNN_TARGET_VULKAN`                                     | Vulkan                          |
| `DNN_TARGET_CUDA`、`DNN_TARGET_CUDA_FP16`                | CUDA                            |
| `DNN_TARGET_NPU`                                        | NPU（TIM-VX、CANN、OpenVINO 的 NPU） |
| `DNN_TARGET_MYRIAD`、`DNN_TARGET_HDDL`、`DNN_TARGET_FPGA` | OpenVINO 的专用设备                  |

使用：`net.setPreferableBackend(cv::dnn::DNN_BACKEND_XXX);
net.setPreferableTarget(cv::dnn::DNN_TARGET_XXX);`。`cv::dnn::getAvailableBackends()`
返回当前构建里可用的（后端、目标）组合，是排查「为什么不加速」的第一步。**「首选（preferable）」的含义**：后端不支持某一层时，该层会回退到
`DNN_BACKEND_OPENCV` 的 CPU 实现，所以模型能跑，但可能有大量设备与主机间的数据来回拷贝；用
`OPENCV_LOG_LEVEL=INFO` 或 `net.dumpToFile`、性能日志查看哪些层回退了。

## Vulkan 后端的现状与接入方式

**现状**：

  - 主仓库的 DNN 里有 `vkcom`（Vulkan
    Compute）后端：`modules/dnn/src/op_vkcom.cpp`、`op_vkcom.hpp` 与
    `vkcom/` 目录（`src/` 里是 Vulkan 运行时封装
    `context.cpp`、`buffer.cpp`、`command.cpp`、`pipeline.cpp`、`tensor.cpp`
    与具体算子 `op_conv.cpp`、`op_matmul.cpp`、`op_naryEltwise.cpp`；`shader/`
    里是计算着色器 `.comp` 文件，如
    `conv_1x1_fast.comp`、`conv_depthwise_3x3.comp`、`conv_implicit_gemm.comp`、`gemm.comp`、`nary_eltwise_binary_forward.comp`，以及预编译的
    SPIR-V 字节码 `*_spv.cpp`，由 `spirv_generator.py` 生成）；
  - 支持的算子集合**较小**（卷积、矩阵乘、逐元素运算等，对应 `vkcom` 里实现的算子），不能覆盖通用模型，没覆盖的层回退到
    CPU；
  - 默认**关闭**：`WITH_VULKAN` 默认 OFF，打开后需要 Vulkan
    SDK（`cmake/OpenCVDetectVulkan.cmake`、`FindVulkan.cmake`），配置摘要会显示
    `Vulkan: YES` 与链接方式（常见是运行时动态加载，`Link libraries: Dynamic load`），见
    [后端编译：CUDA、IPP MKL OpenVINO、OpenCL
    Vulkan](1795_OpenCV_Build_Backend.md)；
  - 它是**面向手机与嵌入式 GPU** 的方案（Android 等没有 OpenCL 或 OpenCL 支持差的平台）。

**接入方式**（读 `op_vkcom.cpp` 就是看「一个 DNN 后端怎样接入」的范例）：

1.  每个 DNN 层实现 `Layer::supportBackend(backendId)`，对 `DNN_BACKEND_VKCOM`
    返回是否支持；
2.  实现 `Layer::initVkCom(const std::vector<Ptr<BackendWrapper>>& inputs,
    ...)`，把层转成后端的算子对象（`vkcom::OpBase` 的子类）；
3.  数据通过 `VkComBackendWrapper`（`BackendWrapper` 子类）包装：把 `Mat` 的数据放进
    Vulkan 缓冲（`Tensor`），并在需要时同步回主机；
4.  `Net::forward` 时，`DNN_BACKEND_VKCOM` 下由 `forwardVkCom` 调用算子，命令缓冲提交到
    Vulkan 队列；
5.  着色器开发：写 GLSL 的 `.comp`，用 `glslangValidator` 或 `spirv_generator.py` 转
    SPIR-V 并嵌入 C++ 数组，这条链路的作用与 OpenCL 的 `.cl` 经 `cl2cpp.cmake` 嵌入类似，见
    [kernel 的嵌入、编译与缓存](1775_OpenCV_OpenCL_KernelBuild.md)。

**局限与建议**：算子覆盖少、驱动质量差异大、调优空间小；有 OpenCL 的平台通常 OpenCL 后端更完整；Vulkan
适合作为没有别的选择时的 GPU 方案，或作为学习「新 DNN 后端接入」的样例。5.x 的树里仍有
`op_vkcom.*` 与 `vkcom/`，但新引擎的接入方式有变化，见
[新旧引擎的差异与切换](1830_OpenCV_DNN_Architecture.md)。

## CANN 与 TIM-VX NPU 后端的接入

**CANN（华为昇腾 Ascend）**：

  - 源码：`op_cann.cpp`、`op_cann.hpp`、`net_cann.cpp`；构建开关 `WITH_CANN`（默认
    OFF），`cmake/OpenCVFindCANN.cmake` 通过 `CANN_INSTALL_DIR`（或环境变量
    `ASCEND_TOOLKIT_HOME`）找到 CANN 工具包，只支持 Unix 与 x86-64 或 arm64 平台；找到后给
    `dnn` 加 `HAVE_CANN=1`；
  - 接入思路：**整图**交给 CANN。`net_cann.cpp` 把 OpenCV 的网络转换成 CANN 的图（用各层的
    `initCann` 返回的算子描述），**编译成离线模型**再用 CANN 运行时执行，由昇腾 NPU 完成；`Target` 是
    `DNN_TARGET_NPU`；
  - 限制：只支持 CANN 有对应算子的层，模型要符合 NPU 的要求（静态形状为主）；

**TIM-VX（芯原 Vivante NPU）**：

  - 源码：`op_timvx.cpp`、`op_timvx.hpp`；构建开关 `WITH_TIMVX`（默认
    OFF），`OpenCVFindTIMVX.cmake` 用 `TIMVX_INSTALL_DIR` 与
    `VIVANTE_SDK_DIR`（默认 `/usr`）找到 `libtim-vx` 与 Vivante 的 SDK
    库（`OpenVX`、`VSC`、`GAL` 等，缺少会报错），`3rdparty/libtim-vx` 是内置的获取方式；
  - 接入思路：层通过 `initTimVX` 把自己转成 TIM-VX 的 tensor 与 op，整图编译后在 NPU
    上执行；**主要面向 INT8 量化模型**（NPU 的优势所在），所以通常需要先量化，见 [DNN 的
    INT8 量化推理](1832_OpenCV_DNN_Backend.md)；目标是 `DNN_TARGET_NPU`；常见于
    Khadas VIM3 一类使用芯原 NPU 的开发板；
  - 限制：支持的层、数据类型与量化格式受限，动态形状基本不支持。

**这类 NPU 后端的共性**：

| 特点    | 说明                                         |
| ----- | ------------------------------------------ |
| 整图编译  | 先转换并编译整个子图，运行时一次性执行，**首次推理慢**（编译开销），之后稳定   |
| 静态形状  | 输入形状改变常需重新编译                               |
| 低精度   | 多为 INT8 或 FP16，需要量化与校准，精度要验证               |
| 回退    | 不支持的算子要么回退 CPU（有性能与同步代价），要么整个网络无法在 NPU 上运行 |
| 工具链闭源 | 依赖厂商 SDK，调试困难，要读厂商文档                       |

## 加速后端选择的通用原则

1.  **先量化需求再选后端**：目标延迟、吞吐、功耗、模型大小、部署平台；对多数服务器与桌面场景，`CUDA`（NVIDIA 显卡）或
    `OpenVINO`（Intel CPU 与 GPU）是首选；嵌入式 ARM 看 `CPU +
    NEON/KleidiCV`、NPU（CANN、TIM-VX）；浏览器用 WebNN；
2.  **看覆盖率**：后端能覆盖模型里**多少比例的层**。回退一层就带来一次设备与主机的数据往返，覆盖率低的后端往往比纯 CPU 还慢，用
    `getAvailableBackends()` 与逐层计时验证；
3.  **同时考虑非 DNN 的算子**：预处理与后处理（`resize`、颜色转换、NMS）若留在
    CPU，也会成为瓶颈，保持数据在同一设备上（如 `UMat` 加
    OpenCL DNN，`GpuMat` 加 CUDA DNN），见 [OpenCL
    加速架构](1772_OpenCV_OpenCL_Architecture.md)；
4.  **精度**：FP16 与 INT8 有精度损失，要用真实数据集验证，并与 FP32 的 CPU 结果对比，见
    [多后端测试](1784_OpenCV_Test_MultiBackend.md)；
5.  **构建与部署成本**：CUDA 需要匹配版本的驱动与库，CANN 与 TIM-VX 需要厂商 SDK，Vulkan
    需要驱动支持；多后端一起编译会增加构建时间与二进制大小，用插件或分开的构建来控制；
6.  **维护状态**：某些后端（Halide、部分 NPU 后端）更新较少，先看 release notes 与 issue 活跃度，见
    [阅读 release notes 与跟踪上游变化](1838_OpenCV_Contrib_Roadmap.md)；
7.  **用数据说话**：对同一模型在目标硬件上跑固定输入，测延迟的中位数与分位数，比较后端，方法见
    [性能分析方法](1805_OpenCV_Profile_Method.md)。

## Reference

  - OpenCV
    源码：`modules/dnn/include/opencv2/dnn/dnn.hpp`、`modules/dnn/src/op_vkcom.cpp`、`vkcom/`、`op_cann.cpp`、`net_cann.cpp`、`op_timvx.cpp`、`modules/dnn/CMakeLists.txt`、`cmake/OpenCVFindCANN.cmake`、`cmake/OpenCVFindTIMVX.cmake`
  - OpenCV 文档：DNN 模块的后端与目标（`dnn.hpp` 头部注释）
