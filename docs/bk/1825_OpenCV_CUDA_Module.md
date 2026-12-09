-----

| Title     | OpenCV CUDA Module                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:49:07Z`                                 |
| Updated @ | `2026-12-09T09:27:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1825) |

-----

# CUDA 模块：cv::cuda 组成、GpuMat Stream Event 与 cudev

OpenCV 的 CUDA 支持分成两层：**基础设施**在主仓库的 `core`
里（`GpuMat`、`Stream`、`Event`、`HostMem`），**算子**在
`opencv_contrib` 的一组 `cuda*`
模块里（`cudev`、`cudaarithm`、`cudaimgproc`、`cudafilters`
等）。要读懂或扩展 CUDA 算子，先要知道这三者怎么分工。本文基于 4.15-dev 主仓库与对应的
opencv\_contrib 源码，讲 `cv::cuda` 的模块组成与和主模块的关系、`GpuMat`、`Stream`、`Event`
的封装、`cudev` 模板工具库与算子编写模式。构建开关见 [后端编译：CUDA、IPP MKL OpenVINO、OpenCL
Vulkan](1795_OpenCV_Build_Backend.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## cv::cuda 模块组成与主模块的关系

| 位置                                                                                           | 内容                                                                                                                                   | 说明                                                                                                                                          |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 主仓库 `core`                                                                                   | `GpuMat`、`GpuMatND`、`Stream`、`Event`、`HostMem`、`BufferPool`、设备信息（`DeviceInfo`、`TargetArchs`、`getCudaEnabledDeviceCount`、`setDevice`） | 声明在 `core/cuda.hpp`，实现在 `core/src/cuda_*.cpp` 与 `core/src/cuda/*.cu`；没开 CUDA 的构建里这些函数仍然存在，但调用会走 `throw_no_cuda()` 抛出「未启用 CUDA」的异常，保证 API 一致 |
| 主仓库 `core/include/opencv2/core/cuda/`                                                        | 一组设备端的头文件与工具（`cuda/common.hpp`、`vec_math.hpp`、`reduce.hpp`、`warp.hpp` 等，老风格的 CUDA 工具库）                                               | 供各模块的 `.cu` 文件包含                                                                                                                            |
| 主仓库 `dnn`                                                                                    | `dnn/src/cuda4dnn`、`dnn/src/cuda`                                                                                                    | DNN 的 CUDA 后端，自成一体使用 cuDNN 与 cuBLAS，见 [DNN 后端 OpenCV CPU OpenCL CUDA 的接入](1832_OpenCV_DNN_Backend.md)                                       |
| 主仓库其他模块的 `src/cuda/*.cu`                                                                     | 各模块内的可选 GPU 实现（`photo` 的去噪、`core` 的 `gpu_mat.cu`）                                                                                    | 在 `HAVE_CUDA` 时由 `ocv_glob_module_sources` 收集，见 [模块系统：目录规范、CMake 函数与新增模块](1794_OpenCV_Build_Module.md)                                      |
| contrib `cudev`                                                                              | **模板化的设备端工具库**：指针适配器、函数对象、网格级算法（`gridTransform`、`gridReduce`）、warp 与 block 原语                                                        | 纯头文件为主，是写新算子的基础                                                                                                                             |
| contrib `cudaarithm`                                                                         | 算术、逻辑、规约、变换（`add`、`multiply`、`minMax`、`sum`、`norm`、`dft`、`transpose`、`gemm` 等）                                                       | 基于 `cudev`                                                                                                                                  |
| contrib `cudaimgproc`、`cudafilters`、`cudawarping`                                            | 颜色转换、直方图、滤波、`resize`、`warpAffine`、`remap` 等                                                                                          | 依赖 `cudaarithm` 与 `cudev`                                                                                                                   |
| contrib `cudaobjdetect`、`cudaoptflow`、`cudastereo`、`cudafeatures2d`、`cudabgsegm`、`cudacodec` | 检测、光流、立体、特征、背景建模、视频编解码                                                                                                               | 视需要启用                                                                                                                                       |

要点：

  - **依赖方向**：contrib 的 `cuda*` 模块依赖主仓库的 `core` 里的 `GpuMat`，不反向依赖；主仓库代码在
    `HAVE_OPENCV_CUDAARITHM` 一类宏下可选地使用它们（如 `photo/CMakeLists.txt` 里
    `OPTIONAL opencv_cudaarithm opencv_cudaimgproc`）；
  - **接口**：与 CPU 版本同名但在 `cv::cuda` 命名空间，签名上用
    `InputArray`、`OutputArray`（实际接受 `GpuMat`、`HostMem`，部分接受
    `Mat`），多一个 `Stream& stream = Stream::Null()` 参数；
  - **构建**：用 `-DWITH_CUDA=ON
    -DOPENCV_EXTRA_MODULES_PATH=<contrib>/modules`，并且 `BUILD_LIST` 里要包含
    `cudev` 与需要的 `cuda*` 模块；
  - **与 T-API 的对比**：T-API（`UMat`）是**透明**的，同一个函数可能走 OpenCL，但只对已经实现了
    OpenCL 路径的算子有效；`cv::cuda` 是**显式**的，需要用户自己
    `upload`、`download`、管理流，能控制得更精细，算子覆盖也不同，见 [OpenCL
    加速架构](1772_OpenCV_OpenCL_Architecture.md)。

## GpuMat 与 Stream 与 Event 的封装

### GpuMat

`cv::cuda::GpuMat`（`core/cuda.hpp`）是显存里的二维矩阵，接口与 `Mat`
相似：`rows`、`cols`、`data`、`step`、`type()`、`create`、`clone`、`copyTo`、`convertTo`、`setTo`、`rowRange`、`colRange`、`operator()(Rect)`（ROI）等，**也带引用计数**：拷贝构造只复制头并增加计数，所以
`GpuMat` 的值语义与 `Mat` 一致，见 [Mat 内存模型：头与数据分离、step、分配器与
TLS](1799_OpenCV_Core_Mat.md)。

**分配**（`core/src/cuda/gpu_mat.cu` 的 `DefaultAllocator`）：

  - 行数与列数都大于 1 时用 `cudaMallocPitch`，设备**为每行补齐**到满足内存合并要求的对齐，`step`（字节）由
    CUDA 决定，往往大于 `cols * elemSize`；
  - 单行或单列用 `cudaMalloc`，保证连续；
  - 引用计数用主机端 `fastMalloc` 的整数；`free` 时 `cudaFree(datastart)`；
  - 可以通过 `GpuMat::setDefaultAllocator(Allocator*)` 替换（比如用内存池），与
    `MatAllocator` 的思路一致；`BufferPool`（配合 `Stream` 的栈式分配器
    `StackAllocator`）为临时 `GpuMat` 提供基于流的栈式复用，避免反复 `cudaMalloc`（它同步，代价大）；

**数据传输**：`upload(InputArray)` 与 `download(OutputArray)`（同步版本用
`cudaMemcpy2D`）、带 `Stream&`
的异步版本（`cudaMemcpy2DAsync`）。异步传输要想真的异步，主机端内存必须是**页锁定**（pinned）的，所以要用
`HostMem`（`PAGE_LOCKED`），见下文；对普通 `Mat` 的异步传输 CUDA 会退化为同步拷贝。

**设备选择**：`cv::cuda::setDevice(id)`、`getDevice()`、`getCudaEnabledDeviceCount()`、`DeviceInfo`（算力、显存、SM
数）、`TargetArchs`（编译时包含了哪些架构）、`printCudaDeviceInfo()`。

### HostMem

`HostMem` 是主机端内存的三种特殊类型（`AllocType`）：

| 类型                | 含义                                                   |
| ----------------- | ---------------------------------------------------- |
| `PAGE_LOCKED`（默认） | 页锁定内存（`cudaHostAlloc` 默认），传输速度更快，且是**异步拷贝的前提**       |
| `SHARED`          | 零拷贝映射内存（`cudaHostAllocMapped`），GPU 可直接访问主机内存，集成显卡上有用 |
| `WRITE_COMBINED`  | 写合并缓冲，CPU 不缓存，适合 CPU 只写、GPU 只读的场景                    |

### Stream 与 Event

  - **`Stream`**：对 `cudaStream_t` 的封装（`cuda_stream.cpp` 里
    `cudaStreamCreate` 或带标志的 `cudaStreamCreateWithFlags`）。所有 `cv::cuda`
    函数的最后一个参数 `Stream& stream = Stream::Null()`：`Stream::Null()`
    是默认流（头文件注明「默认情况下所有 CUDA 例程在 `Stream::Null()`
    里启动」），**同步语义**：用默认流启动的 `cudev` 内核在内核结束时会
    `cudaDeviceSynchronize()`（`transform.hpp` 里 `if (stream == 0) ...
    cudaDeviceSynchronize()`），所以不传流的调用在函数返回时结果已就绪；传入自己创建的 `Stream`
    则是**异步**的，函数立即返回，结果需用 `stream.waitForCompletion()` 或 `Event`
    等待。接口还有
    `queryIfComplete()`、`waitEvent(event)`、`enqueueHostCallback(callback,
    userData)`；
  - **`Event`**：对 `cudaEvent_t`
    的封装，`record(stream)`、`waitForCompletion()`、`queryIfComplete()`、静态的
    `Event::elapsedTime(start, end)`（毫秒）。用途：测量 GPU 时间（比 CPU 计时准确）、跨流同步；
  - **`StreamAccessor`**：`StreamAccessor::getStream(stream)` 取出原生
    `cudaStream_t`，`wrapStream(cudaStream_t)` 把外部（如 PyTorch 创建的）流包成
    `cv::cuda::Stream`，是与其他框架互操作的钥匙，见 [CUDA 算子实现、多流、优化与 PyTorch
    互操作](1826_OpenCV_CUDA_Kernel.md)。

## cudev 模板工具库与算子编写模式

`cudev`（contrib 的 `modules/cudev/include/opencv2/cudev/`）是 OpenCV 的 CUDA
元编程库，目录结构反映了它的分层：

| 目录               | 内容                                                                                                                                                                                             |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ptr2d/`         | **二维指针适配器**：`GpuMat_<T>`、`GlobPtr<T>`（原始指针加 `step`，`globPtr(mat)` 创建）、`constant`、`texture`、`LutPtr`、`ResizePtr`、`RemapPtr`、`zip`、`mask` 等；每个适配器重载 `operator()(y, x)`，**把「怎么取值」与「怎么计算」解耦**      |
| `functional/`    | 函数对象库：`plus`、`minus`、`multiplies`、`abs_func`、`sqrt_func`、`saturate_cast_func`、颜色转换仿函数（`color_cvt.hpp`）等，类似 STL 的 `<functional>` 但是设备端                                                          |
| `expr/`          | **表达式模板**：让 `GpuMat_` 的运算符（`a + b`、`abs(a)`）构造一个表达式，赋值时展开成一个融合内核                                                                                                                               |
| `grid/`          | **网格级算法**：`gridTransformUnary`、`gridTransformBinary`、`gridCopy`、`gridReduceToRow`、`gridHistogram`、`gridIntegral`、`gridTranspose`、`gridPyrDown`、`gridSplit`、`gridMerge` 等，每个对应一个通用 kernel 加调度逻辑 |
| `block/`、`warp/` | 块级与 warp 级原语：`blockReduce`、`blockScan`、`warpReduce`、`warpScan`                                                                                                                                 |
| `util/`          | 类型萃取、`saturate_cast`、原子操作、向量类型数学                                                                                                                                                               |

**算子编写模式**（一个逐元素算子）：定义设备端函数对象，调用 `gridTransform*`：

``` cpp
template <typename T, typename D> struct AddOp : binary_function<T, T, D> {
    __device__ __forceinline__ D operator()(T a, T b) const { return saturate_cast<D>(a + b); }
};
void addMat(const GpuMat& src1, const GpuMat& src2, GpuMat& dst, Stream& stream) {
    gridTransformBinary(globPtr<uchar>(src1), globPtr<uchar>(src2),
                        globPtr<uchar>(dst), AddOp<uchar, uchar>(), stream);
}
```

（取自 `cudaarithm/src/cuda/add_mat.cu` 的 `AddOp1` 与 `gridTransformBinary`
写法，类型简化）。

好处：算子作者只写**一个仿函数**，网格划分、对齐检查、向量化加载、边界处理、流同步都由 `gridTransform`
统一处理；增加新类型或新操作只是实例化模板。限制：复杂算子（有数据依赖、需要共享内存的卷积、直方图）仍要手写
kernel，或使用 `block/`、`warp/` 原语，见 [CUDA 算子实现、多流、优化与 PyTorch
互操作](1826_OpenCV_CUDA_Kernel.md)。

**源文件约定**：每个 `.cu` 文件开头要 `#include "opencv2/opencv_modules.hpp"`，并检查
`HAVE_OPENCV_CUDEV`（`add_mat.cu` 里 `#ifndef HAVE_OPENCV_CUDEV
#error`）；`.cu` 里的主机包装函数声明在同一文件，再由 `.cpp`（如
`element_operations.cpp`）里的公共 API 按类型选择函数表中的函数；没有 CUDA 时 `.cpp`
里提供空实现并 `throw_no_cuda()`。

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/cuda.hpp`、`modules/core/src/cuda/gpu_mat.cu`、`core/src/cuda_stream.cpp`、`cuda_host_mem.cpp`；opencv\_contrib：`modules/cudev/`、`modules/cudaarithm/`
  - OpenCV CUDA
    简介：<https://docs.opencv.org/4.x/d2/dbc/cuda_intro.html>；NVIDIA
    CUDA C++ Programming Guide
