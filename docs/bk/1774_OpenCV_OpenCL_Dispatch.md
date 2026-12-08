-----

| Title     | OpenCV OpenCL Dispatch                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:07:08Z`                                 |
| Updated @ | `2026-12-08T08:11:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1774) |

-----

# 算子如何走到 OpenCL

调用 `cv::blur(umat_src, umat_dst, ...)` 时，OpenCV 如何决定走
OpenCL？为什么有时没走？本文拆开分派逻辑、回退条件与源码组织。架构见 [OpenCL
架构](1772_OpenCV_OpenCL_Architecture.md)，内存模型见 [UMat
内存](1773_OpenCV_OpenCL_UMat.md)。

## 分派模式：T-API 是“输入类型驱动”

OpenCV 公共 API 的参数是 `InputArray`/`OutputArray`，它们能装 `Mat`、`UMat`、`vector`
等。算子内部**检查输出（或输入）是不是 `UMat`**，是才尝试 OpenCL：

``` cpp
void boxFilter(InputArray _src, OutputArray _dst, int ddepth, Size ksize, Point anchor, bool normalize, int borderType)
{
    CV_INSTRUMENT_REGION();
    CV_Assert(!_src.empty());
    CV_OCL_RUN(_dst.isUMat() &&
               (borderType == BORDER_REPLICATE || borderType == BORDER_CONSTANT ||
                borderType == BORDER_REFLECT || borderType == BORDER_REFLECT_101),
               ocl_boxFilter3x3_8UC1(_src, _dst, ddepth, ksize, anchor, borderType, normalize))
    CV_OCL_RUN(_dst.isUMat(), ocl_boxFilter(_src, _dst, ddepth, ksize, anchor, borderType, normalize))
    Mat src = _src.getMat();      // 以上都没走通才到这里：CPU 路径
    ...
}
```

这就是 **T-API**：同一个函数名，传 `Mat` 走 CPU，传 `UMat` 走 OpenCL，用户代码不变。这段取自
`imgproc/src/box_filter.dispatch.cpp`，注意它的优先顺序：OpenCL → HAL（`CALL_HAL`）→
SIMD 分派（见 [IPP 集成](1769_OpenCV_IPP_Integration.md)）。

## CV\_OCL\_RUN 宏

`modules/core/include/opencv2/core/opencl/ocl_defs.hpp`：

``` cpp
#define CV_OCL_RUN_(condition, func, ...)  \
try {                                                                       \
    if (cv::ocl::isOpenCLActivated() && (condition) && func)                \
    {                                                                       \
        CV_IMPL_ADD(CV_IMPL_OCL);                                           \
        return __VA_ARGS__;                                                 \
    }                                                                       \
}                                                                           \
catch (const cv::Exception& e) { CV_UNUSED(e); /* TODO: Add some logging here */ }
#define CV_OCL_RUN(condition, func) CV_OCL_RUN_(condition, func)
```

三个要点：

1.  `isOpenCLActivated()`：OpenCL 可用且未被 `setUseOpenCL(false)` 关闭；
2.  `condition`：算子自己给的前置条件（UMat、维度、类型、边界等）；
3.  `func`：返回 `bool` 的 `ocl_xxx` 函数，**返回 true 表示 OpenCL 路径成功，宏直接
    `return`**；返回 false 或抛出 `cv::Exception`，**静默回退**到后面的 CPU
    代码——**默认不记录日志**（注释里的 TODO）。

调试时有两个替代定义（编译时定义宏）：

| 宏                       | 行为                                                                                             |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| `CV_OPENCL_RUN_VERBOSE` | 每次调用都打印 `OpenCL implementation is running` 或 `Plain implementation is running`，**能看清到底走了哪条路径** |
| `CV_OPENCL_RUN_ASSERT`  | 条件满足但 OpenCL 路径失败时，抛 `StsAssert`，不让它静默回退，用于测试里保证 OpenCL 真的被覆盖                                  |

`CV_OCL_RUN_(condition, func, ...)` 的 `...` 是函数的返回值（有返回值的算子用，如
`hasNonZero`：`CV_OCL_RUN_(..., ocl_hasNonZero(_src, res), res)`）。

## 回退的常见原因

| 原因                  | 代码里的体现                                                                                                                                          |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 输出不是 UMat           | `condition` 里的 `_dst.isUMat()`；用了 `Mat` 就根本不会尝试                                                                                                 |
| 维度大于 2              | `_src.dims() <= 2`                                                                                                                              |
| 设备不支持双精度            | 如 `ocl_arithm_op` 里 \`if (\!doubleSupport && (depth2 == CV\_64F                                                                                 |
| 参数组合没有对应 kernel     | 如 boxFilter 的特殊 3×3 kernel 仅支持某些边界类型；`ocl_xxx` 里 `return false`                                                                                 |
| kernel 构建失败         | `ocl::Kernel k(...); if (k.empty()) return false;`：编译错误（设备不支持某扩展、驱动 bug）也走这里；环境变量 `OPENCV_OPENCL_ABORT_ON_BUILD_ERROR=1` 会让构建失败时 `abort()`，便于定位 |
| kernel 执行失败         | `k.run(...)` 返回 false                                                                                                                           |
| 性能判定                | `OCL_PERFORMANCE_CHECK(condition)`（见下）                                                                                                          |
| 抛出了 `cv::Exception` | 被宏捕获并吞掉；OpenCL API 错误是否抛异常取决于 `OPENCV_OPENCL_RAISE_ERROR`（Release 构建默认不抛，Debug 构建总是抛）                                                           |

### OCL\_PERFORMANCE\_CHECK

有些算子在 CPU 上很快，OpenCL 版本小图上反而慢。`ocl.hpp` 定义：

``` cpp
#define OCL_PERFORMANCE_CHECK(condition) (cv::ocl::internal::isPerformanceCheckBypassed() || (condition))
```

算子里写成 `CV_OCL_RUN(OCL_PERFORMANCE_CHECK(_dst.isUMat()) && ...,
...)`，在条件里放“只有达到某规模/类型才值得走 OpenCL”的判断；设置
`OPENCV_OPENCL_PERF_CHECK_BYPASS=1` 可以绕过这类检查，强制走 OpenCL（测试里使用）。

## 排查：这次调用走了 OpenCL 吗

1.  编译时定义 `CV_OPENCL_RUN_VERBOSE`（对 `ocl_defs.hpp` 生效，需要重新编译 OpenCV）；
2.  运行时：用 `OPENCV_OPENCL_DEVICE`、`cv::ocl::haveOpenCL()`、`useOpenCL()`
    确认前置状态；
3.  用 `cv::ocl::Timer` 或 GPU 分析工具（Intel GPA、NVIDIA Nsight、`clinfo` + 厂商
    profiler）看 kernel 是否被提交；
4.  在 perf 测试里：`--perf_list_impls` 列出可用的实现变体（默认只有 `plain`，模块的 perf main
    用 `CV_PERF_TEST_MAIN_WITH_IMPLS` 声明更多），`--perf_collect_impl`
    收集实际执行的实现（见
    [性能测试](1783_OpenCV_PerfTest_Writing.md)）；OpenCL 版本的 perf
    测试单独写在 `perf/opencl/` 下并用 UMat；
5.  对 imgproc 之类的算子，直接读 `xxx.dispatch.cpp` 里的 `CV_OCL_RUN`
    条件，通常就能看出缺少哪个条件。

## 源码组织

| 位置                                  | 内容                                                                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `modules/<m>/src/opencl/*.cl`       | OpenCL C kernel 源码，如 `core/src/opencl/arithm.cl`、`imgproc/src/opencl/boxFilter.cl`、`resize.cl`、`warp_affine.cl`、`pyr_down.cl`…… |
| `modules/<m>/src/<op>.cpp`          | 公共 API 与 `ocl_xxx` 函数（`#ifdef HAVE_OPENCL` 包住）：构造 build 选项，创建 `ocl::Kernel`，设置参数，`run`                                          |
| 构建生成的 `opencl_kernels_<m>.hpp/.cpp` | 由 `cmake/cl2cpp.cmake` 把 `.cl` 文件嵌入成 C 字符串，见 [kernel 构建](1775_OpenCV_OpenCL_KernelBuild.md)                                     |
| 引用方式                                | `#include "opencl_kernels_imgproc.hpp"` 后使用 `ocl::imgproc::boxFilter_oclsrc` 之类的 `ProgramSource` 对象                             |

`imgproc/src/opencl/` 下有约 50 个 kernel
文件：`accumulate`、`bilateral`、`blend_linear`、`boxFilter`、`canny`、`clahe`、`color_hsv/lab/rgb/yuv`、`corner`、`filter2D`、`filterSep*`、`gaussianBlur3x3/5x5`、`histogram`、`hough_lines`、`integral_sum`、`laplacian3/5`、`match_template`、`medianFilter`、`morph`、`moments`、`pyr_down/up`、`remap`、`resize`、`threshold`、`warp_affine/perspective`
等；`core/src/opencl/` 有
`arithm`、`convert`、`copyset`、`flip`、`gemm`、`intel_gemm`、`lut`、`mixchannels`、`reduce`、`transpose`
等。

这个分布也说明了**哪些算子有 OpenCL 加速**：没有对应 `.cl` 文件的算子（如 imgproc 里的
`findContours`、`connectedComponents`）调用 UMat 时会自动转成 Mat 在 CPU
上执行（T-API 的“透明”回退），并且中间的数据传输可能抵消收益——用 UMat 时要确认关键算子确实有 OpenCL
实现。

## 注意事项

  - **输入与输出类型一致性**：混用 `Mat` 输入、`UMat` 输出，内部会按需要上传/映射，但可能不走 OpenCL；
  - **线程**：`CV_OCL_RUN` 内部使用当前线程的 `OpenCLExecutionContext`（见
    [架构篇](1772_OpenCV_OpenCL_Architecture.md)）；
  - **精度差异**：OpenCL 的浮点（尤其 `-cl-mad-enable`、fast-math）与 CPU
    不完全一致，测试需要容差，见
    [验证](1778_OpenCV_OpenCL_DebugVerify.md)。

## Reference

  - `modules/core/include/opencv2/core/opencl/ocl_defs.hpp`、`opencv2/core/ocl.hpp`
  - `modules/imgproc/src/box_filter.dispatch.cpp`、`modules/core/src/has_non_zero.dispatch.cpp`、`modules/core/src/arithm.cpp`
