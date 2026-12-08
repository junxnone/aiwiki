-----

| Title     | OpenCV IPP Integration                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:06:26Z`                                 |
| Updated @ | `2026-12-08T08:10:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1769) |

-----

# IPP 的接入方式与开关

Intel IPP（Integrated Performance Primitives）是 Intel
的高度优化的图像/信号处理库。OpenCV 在 x86 上可以链接 IPP，让部分算子走
IPP 实现。入门见 [OpenCV with
IPP](0430_OpenCV_IPP.md)。本文说明它**怎么接进来**、**优先级**与**结果差异**，源码版本
4.15-dev / 5.2-dev。

## 获取 IPP：ippicv

  - OpenCV 默认使用 **IPPICV**——IPP 的一个子集（ICV, Integrated Computer Vision），由
    OpenCV 项目分发，不需要单独安装 IPP；
  - 构建时自动下载：`3rdparty/ippicv/ippicv.cmake`
    里按平台（Linux/Windows/macOS，x86\_64/ia32）固定了版本号与文件哈希，从
    `opencv_3rdparty` 仓库下载（用 `ocv_download`，可通过 CMake 变量或环境变量
    `OPENCV_IPPICV_URL` 换源，离线构建需要预先放置包）；
  - 开关：CMake 选项 `WITH_IPP`（默认在非 MinGW 且未禁用优化时为 ON）。
  - 也可以链接完整的系统 IPP：`-DIPPROOT=<路径>`（或环境变量 `OPENCV_IPP_PATH`）；这时除了 ICV
    子集，还能使用 IPP-IW 层（`HAVE_IPP_IW`）等更多接口。

注意许可：IPPICV 是二进制闭源库，发行与合规时要看其许可文件，这也是有人选择 `-DWITH_IPP=OFF` 的原因之一。

## 两种接入方式

OpenCV 里 IPP 有两代接入方式并存：

### A. 内联：CV\_IPP\_RUN

在算子函数里直接写判断，条件满足就调用 IPP，成功返回即结束。宏在
`core/include/opencv2/core/private.hpp`：

``` cpp
#define CV_IPP_RUN_FAST(func, ...) CV_IPP_RUN_(true, func, __VA_ARGS__)
#define CV_IPP_RUN(condition, func, ...) CV_IPP_RUN_((condition), (func), __VA_ARGS__)
// 默认展开：
if (cv::ipp::useIPP() && (condition)) {
    CV__TRACE_REGION_("IPP:" #func, ...)
    if (func) { CV_IMPL_ADD(CV_IMPL_IPP); return __VA_ARGS__; }   // IPP 成功则直接返回
}
```

典型用法（`smooth.dispatch.cpp`）：`CV_IPP_RUN_FAST(ipp_GaussianBlur(src, dst,
ksize, sigma1, sigma2, borderType));`。调用的 `ipp_xxx` 函数返回 `bool`：`false`
表示“IPP 没处理（不支持该参数）”，调用方继续往后走 OpenCV 自己的实现；因此 **IPP 失败总是可以回退**。当前代码里使用
`CV_IPP_RUN` 的文件包括
`imgproc/src/accum.cpp`、`corner.cpp`、`deriv.cpp`、`median_blur.dispatch.cpp`、`moments.cpp`、`morph.dispatch.cpp`、`pyramids.cpp`、`smooth.dispatch.cpp`、`thresh.cpp`，以及
`core/src/channels.cpp`、`convert.dispatch.cpp` 等。

还有两个调试用的宏定义：`CV_IPP_RUN_VERBOSE`（每次打印“IPP implementation is running”）和
`CV_IPP_RUN_ASSERT`（IPP 路径失败时报错），用来确认某个调用到底走没走 IPP。

### B. HAL：hal/ipp

新代码趋向于把 IPP 作为一个 **HAL 库**接入：`hal/ipp/` 提供 `cv_hal_xxx` 函数的 IPP 实现，由
CMake 在 `HAVE_IPP` 时自动注册（见 [OpenCV
HAL](1770_OpenCV_HAL_Replacement.md)）：

``` cpp
// hal/ipp/include/ipp_hal_imgproc.hpp
int ipp_hal_warpAffine(int src_type, const uchar* src_data, ..., const double M[6], int interpolation, int borderType, const double borderValue[4]);
#undef cv_hal_warpAffine
#define cv_hal_warpAffine ipp_hal_warpAffine
```

`hal/ipp/src/` 里有
`resize_ipp.cpp`、`warp_ipp.cpp`、`filter_ipp.cpp`、`box_filter_ipp.cpp`、`canny_ipp.cpp`、`histogram_ipp.cpp`、`threshold_ipp.cpp`
等。有的集成被宏关闭，例如 `ipp_hal_imgproc.hpp` 中：

``` cpp
// Disabled in https://github.com/opencv/opencv/pull/13085 due large binary size
#define DISABLE_IPP_BOX_FILTER 1
#define DISABLE_IPP_FILTER2D 1
```

即 IPP 的 box filter、filter2D 集成**因二进制体积或结果差异被禁用**。读源码时要注意这类
`DISABLE_`/`IPP_DISABLE_` 宏，否则会以为某个算子走了 IPP，其实没有（如 `morph.dispatch.cpp`
中 `IPP_DISABLE_MORPH_ADV`、`hough.cpp` 中 `IPP_DISABLE_HOUGH`）。

## 分派顺序

一个典型 imgproc 算子的实现路径（以 `boxFilter`
为例，`imgproc/src/box_filter.dispatch.cpp`）：

``` mermaid
flowchart TD
    A["API: cv::boxFilter"] --> B{"dst 是 UMat?"}
    B -- 是 --> C["CV_OCL_RUN: OpenCL"]
    B -- 否/失败 --> D["CALL_HAL(cv_hal_boxFilter) 外部 HAL (含 IPP HAL, Carotene, KleidiCV ...)"]
    D -- NOT_IMPLEMENTED --> E["CV_CPU_DISPATCH: SIMD 多版本 (AVX2/SSE4/.../baseline)"]
```

图中：先看是不是 UMat 走 OpenCL；再给 HAL 机会；最后才是 OpenCV 自己的 SIMD 分派实现。使用内联
`CV_IPP_RUN` 的算子，则 IPP 判断通常在 HAL/SIMD
之前（见各文件）。**同一算子的实际实现取决于输入类型、核大小、边界类型与构建配置**，不能一概而论。

要确认实际走了哪条路径：

  - 定义 `CV_IPP_RUN_VERBOSE` / `CV_OPENCL_RUN_VERBOSE` 重新编译；
  - 用 `perf_collect_impl`、`--perf_instrument` 等选项（见
    [性能测试](1783_OpenCV_PerfTest_Writing.md)）统计实现；
  - 用 perf/VTune 看调用栈里是否出现 `ippi*`、`ipp_hal_*`。

## 开关与优先级

| 开关                                     | 作用                                                                                                                   |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `cv::ipp::setUseIPP(false)`            | 关闭 IPP；**状态是线程局部的**（存在 TLS 数据里，`data.useIPP`），只影响调用它的线程，其他线程不受影响；若 IPP 初始化失败则始终为 false                               |
| `cv::ipp::useIPP()`                    | 查询当前线程                                                                                                               |
| `cv::setUseOptimized(false)`           | 同时调用 `ipp::setUseIPP(false)` 与 `ocl::setUseOpenCL(false)`，并关闭 SIMD 分派（见 [CPU 特性分派](1762_OpenCV_SIMD_CPUDispatch.md)） |
| `OPENCV_IPP=disabled`                  | 环境变量，完全禁用                                                                                                            |
| `OPENCV_IPP=sse42` / `avx2` / `avx512` | 限制 IPP 使用的指令集上限（只能比真实 CPU 低，会与真实特性取交集）；`avx512` 仅 Intel64；值错误会在日志里提示可选值                                              |
| `OPENCV_IPP=ne,avx2`（以 `ne` 开头）        | 启用“NE（non-exact，非精确）”路径：允许 IPP 使用结果与 OpenCV 纯 C++ 不逐位一致的快速实现                                                         |
| `cv::ipp::getIppVersion()`             | 查询 IPP 版本字符串                                                                                                         |

CPU 要求：OpenCV 对 IPP 的集成只支持 **SSE4.2、AVX2、AVX-512**；若 CPU
这三者都不具备，`useIPP` 被置为 false；只有 AVX 的 CPU 上，AVX 位被屏蔽，退回
SSE4.2（源码注释：不为 AVX1 跟踪回归）。

## 结果差异与位精确

IPP 与 OpenCV 自己的实现可能在**取整方式、定点精度、边界处理**上不一致：

  - 浮点算子（如滤波）最后几个 ulp 的差异很常见；
  - 整数算子（如 `resize` 的插值、`warpAffine`）可能因为内部定点位数不同，差 1 个灰度级；
  - 这使得“同一份代码在有 IPP 和无 IPP 的机器上输出不同”，也会让精度测试需要容差，或者对 IPP
    路径用单独的阈值（`IPP_DISABLE_*` 宏通常就是因为差异过大而关闭）。
  - `useIPP_NE` 默认值由构建选项 `OPENCV_ALGO_HINT_DEFAULT` 决定：默认为
    `ALGO_HINT_APPROX` 时为 true。API 层面对应
    `cv::AlgorithmHint`（`ALGO_HINT_ACCURATE`、`ALGO_HINT_APPROX` 等，定义在
    `utility.hpp`，“APPROX”表示允许结果因平台而异的近似快速实现）参数，调用者可以显式要求“精确”还是“近似”。

要求可复现（例如算法回归、跨机器一致性）：

1.  发布时固定构建配置（`WITH_IPP`、`CPU_BASELINE`）；
2.  在测试中分别用 `OPENCV_IPP=disabled` 与默认各跑一次，比较输出；
3.  用 `cv::setUseOptimized(false)` 得到纯 C++ 基准，把它当作“参考”，见 [多 ISA
    验证](1765_OpenCV_SIMD_Verification.md)。

## 动态加载

IPP 的接入没有专门的插件机制（和 videoio、parallel 不同）：ippicv 在构建时静态链接进
`opencv_core`（`WITH_IPP=ON` 时）。系统完整 IPP 也是链接时决定。所以“运行时换
IPP”需要重新构建或替换共享库，这与 OpenCL（运行时动态加载
`libOpenCL`）不同。

## Reference

  - `modules/core/include/opencv2/core/private.hpp`（`CV_IPP_RUN`）、`modules/core/src/system.cpp`（`IPPInitSingleton`、`OPENCV_IPP`）
  - `hal/ipp/`、`3rdparty/ippicv/ippicv.cmake`
  - `modules/imgproc/src/box_filter.dispatch.cpp`
