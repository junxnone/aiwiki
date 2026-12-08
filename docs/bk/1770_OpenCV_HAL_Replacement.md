-----

| Title     | OpenCV HAL Replacement                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:06:35Z`                                 |
| Updated @ | `2026-12-08T08:10:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1770) |

-----

# HAL 函数级替换接口

HAL（Hardware Acceleration Layer，在 OpenCV 里常被称为 Hardware Abstraction
Layer）是 OpenCV 给**第三方实现**留的函数级替换接口：芯片厂商或库作者可以只实现一部分函数（如
`resize`、`boxFilter`），OpenCV 在调用自己的实现之前先问 HAL“你能不能做”。它与 [Universal
Intrinsics](1759_OpenCV_SIMD_Overview.md)（`core/hal/intrin*.hpp`）名字相近但是两回事：后者是
SIMD 抽象，前者是函数级替换。本文基于 4.15-dev / 5.2-dev 源码。入门见 [HAL Universal
Intrinsics](0435_OpenCV_HAL.md)。

## 工作方式

每个可替换的函数在 `hal_replacement.hpp` 中有一个“**默认返回未实现**”的声明和一个宏别名：

``` cpp
// modules/core/src/hal_replacement.hpp
inline int hal_ni_add8u(const uchar *src1_data, size_t src1_step, const uchar *src2_data, size_t src2_step,
                        uchar *dst_data, size_t dst_step, int width, int height) { return CV_HAL_ERROR_NOT_IMPLEMENTED; }
#define cv_hal_add8u hal_ni_add8u        // ni = not implemented
```

算子实现里先调用 `CALL_HAL`：

``` cpp
#define CALL_HAL_RET2(name, fun, retval, ...) \
{ int res = fun(__VA_ARGS__); \
  if (res == CV_HAL_ERROR_OK) return retval; \
  else if (res != CV_HAL_ERROR_NOT_IMPLEMENTED) \
      CV_Error_(cv::Error::StsInternal, ("HAL implementation " #name " ==> " #fun " returned %d (0x%08x)", res, res)); }
#define CALL_HAL(name, fun, ...) CALL_HAL_RET2(name, fun, , __VA_ARGS__)
// 使用：
CALL_HAL(boxFilter, cv_hal_boxFilter, src.ptr(), src.step, dst.ptr(), dst.step, ...);
// 若 HAL 没处理，继续往下走 OpenCV 自己的实现
```

返回码（`core/hal/interface.h`）：

| 返回值                                | 含义                                |
| ---------------------------------- | --------------------------------- |
| `CV_HAL_ERROR_OK` (0)              | HAL 已完成，OpenCV 直接返回               |
| `CV_HAL_ERROR_NOT_IMPLEMENTED` (1) | HAL 不处理（该参数组合不支持），OpenCV 继续用自己的实现 |
| `CV_HAL_ERROR_UNKNOWN` (-1) 或其他    | **抛 `StsInternal` 异常**，不是回退！      |

因此 HAL 作者必须区分“我不支持这些参数”（返回 NOT\_IMPLEMENTED）与“我支持但失败了”（返回其他值，导致异常）。

### 函数签名约定

HAL 函数的参数是**原始指针 + 步长 + 尺寸**，而不是 `cv::Mat`，这样 HAL 实现不需要依赖 OpenCV 的类型：

  - 图像：`const uchar* src_data, size_t src_step`、`uchar* dst_data, size_t
    dst_step`、`int width, int height`；
  - 类型：用 `src_type`/`depth`/`cn` 整型描述；
  - 带 ROI 与边界的算子（如 `boxFilter`）会传
    `offset_x/y`、`margin_left/top/right/bottom`，让 HAL
    知道图像是否是更大图像的子区域（可以读到 ROI
    外的像素作为边界）；
  - 有状态的算子（`filter2D`）用 **init / run / free
    三段**：`hal_ni_filterInit(cvhalFilter2D** context, ...)`
    创建上下文（保存核等），`hal_ni_filter(context, ...)`
    执行，`hal_ni_filterFree(context)` 释放。OpenCV
    的调用端（`filter.dispatch.cpp`）依次调用，`Init` 返回 NOT\_IMPLEMENTED
    就当作 HAL 不支持；
  - 每个声明上方有 Doxygen 注释，说明每个参数。**这些注释就是 HAL 的接口规范。**

## 外部 HAL 如何挂进去

关键是“头文件里 `#undef` 再 `#define`”：

``` cpp
// hal/riscv-rvv/include/core.hpp
namespace cv { namespace rvv_hal { namespace core {
int merge8u(const uchar** src, uchar* dst, int len, int cn);
#undef cv_hal_merge8u
#define cv_hal_merge8u cv::rvv_hal::core::merge8u      // 把默认的 hal_ni_merge8u 换成自己的实现
}}}
```

`hal_replacement.hpp` 最后 `#include "custom_hal.hpp"`，这个文件由 CMake 从
`cmake/templates/custom_hal.hpp.in` 生成，内容是所有已启用 HAL 的头文件 `#include`
列表。这样，宏替换发生在所有 `CALL_HAL` 使用点之前，调用点编译时就直接绑定到 HAL
函数，**没有运行时分发开销**。多个 HAL
同时启用时，后包含的头文件覆盖先包含的同名宏，因此顺序与“谁覆盖谁”要注意，逐函数确认。

### CMake 侧

顶层 `CMakeLists.txt` 里有 `OpenCV_HAL` 列表与宏 `ocv_hal_register(LIBS HEADERS
INCLUDE_DIRS)`：每个 HAL 目录的 CMake 提供三个变量（库、头文件、include
路径），`ocv_hal_register` 把库加到 `OPENCV_HAL_LINKER_LIBS`，头文件写入
`custom_hal.hpp`，include 路径加入编译选项。内置的 HAL（`hal/` 目录）及其开关：

| 目录              | 厂商/平台                     | CMake 开关                     | 条件                                                                             |
| --------------- | ------------------------- | ---------------------------- | ------------------------------------------------------------------------------ |
| `hal/ipp`       | Intel IPP                 | 随 `HAVE_IPP`（`WITH_IPP`）自动加入 | 见 [IPP 集成](1769_OpenCV_IPP_Integration.md)                                     |
| `hal/carotene`  | NVIDIA Carotene（ARM NEON） | `WITH_CAROTENE`              | 要求基线含 NEON                                                                     |
| `hal/kleidicv`  | Arm KleidiCV              | `WITH_KLEIDICV`              | ARM 平台；构建时从 Arm 的 GitLab 下载指定版本（`kleidicv.cmake`，可通过 `OPENCV_KLEIDICV_URL` 换源） |
| `hal/fastcv`    | Qualcomm FastCV           | `WITH_FASTCV`（默认 OFF）        | ARM/AArch64 的 Android 或 Linux                                                  |
| `hal/armpl`     | Arm Performance Libraries | `WITH_ARMPL`（默认 OFF，自动下载）    | ARM，非 iOS                                                                      |
| `hal/ndsrvp`    | Andes RVP 扩展              | `WITH_NDSRVP`                | 需要 `-mext-dsp` 且没有 RVV 基线                                                      |
| `hal/riscv-rvv` | RISC-V RVV                | `WITH_HAL_RVV`               | 基线含 RVV                                                                        |
| `hal/openvx`    | Khronos OpenVX            | `WITH_OPENVX`（默认 OFF）        |                                                                                |

自己的 HAL（不进 OpenCV 源码树）：

1.  做一个 CMake 包，提供 `<name>_FOUND`、版本，并设置
    `OpenCV_HAL_LIBRARIES`、`OpenCV_HAL_HEADERS`、`OpenCV_HAL_INCLUDE_DIRS`；
2.  构建 OpenCV 时 `-DOpenCV_HAL=<name>`（`foreach(hal ${OpenCV_HAL})` 的
    else 分支会 `find_package(<name> NO_MODULE QUIET)`）；
3.  配置输出里 `Custom HAL:` 一行会列出已启用的 HAL。

## ARM：Carotene 与 KleidiCV

  - **Carotene**：NVIDIA 为 Tegra（ARM NEON）写的函数库，早期随 OpenCV
    发布，覆盖算术、色彩转换、滤波、缩放等；通过
    `hal/carotene/hal/tegra_hal.hpp` 暴露成 `cv_hal_xxx`。要求基线启用
    NEON（`CPU_BASELINE_FINAL` 含 `NEON`）。
  - **KleidiCV**：Arm 的计算机视觉内核库，针对 NEON/SVE/SME，通过 HAL 提供；这正是 [UI
    设计篇](1759_OpenCV_SIMD_Overview.md) 里说 SVE 通过 KleidiCV
    集成的原因。启用后构建系统自动下载对应版本的源码（`hal/kleidicv/kleidicv.cmake`
    里固定了 `KLEIDICV_SRC_COMMIT` 与哈希）。
  - 其他 ARM 路线：Qualcomm 的 FastCV（需要 Qualcomm SDK）、Arm Performance
    Libraries（`WITH_ARMPL`）。
  - 选择：ARM 通用设备优先 KleidiCV；老 Tegra/NEON 设备可用
    Carotene；同时开启时留意覆盖关系，并用性能测试验证（见
    [性能测试](1783_OpenCV_PerfTest_Writing.md)）。

## 平台数学库：不是 HAL

Apple Accelerate、Intel MKL、OpenBLAS 一类**不是通过 HAL 接入**的，而是作为
**LAPACK/BLAS 后端**：CMake 选项
`WITH_LAPACK`（`cmake/OpenCVFindLAPACK.cmake`）按
`LAPACK_IMPL`（`MKL`、`OpenBLAS`、`Apple Accelerate` 等）寻找实现，定义
`HAVE_LAPACK`，由 `core` 里的 `solve`、`SVD`、`gemm` 等路径使用；Apple 平台还有选项
`OPENCV_OSX_USE_ACCELERATE_NEW_LAPACK` 选择新版 Accelerate 接口。MKL 在 Windows
链接时还有与 TBB 相关的 link 目录处理。所以“接入平台库”分两条路线：**函数级 HAL**，或**数学库级 LAPACK**。

## 新增一个 HAL 函数的流程（给 OpenCV 增加扩展点）

假设给 `foo` 算子开放 HAL：

1.  在 `modules/<module>/src/hal_replacement.hpp` 里增加声明，写清 Doxygen 参数说明：

<!-- end list -->

``` cpp
inline int hal_ni_foo(const uchar* src_data, size_t src_step, uchar* dst_data, size_t dst_step,
                      int width, int height, int src_depth, double param) { return CV_HAL_ERROR_NOT_IMPLEMENTED; }
//! @cond IGNORED
#define cv_hal_foo hal_ni_foo
//! @endcond
```

2.  在算子实现中，位于参数检查之后、自己的实现之前插入 `CALL_HAL(foo, cv_hal_foo, src.ptr(),
    src.step, dst.ptr(), dst.step, src.cols, src.rows, src.depth(),
    param);`；要传递 ROI 与边界的信息时参考 `boxFilter` 的写法；
3.  保证默认构建（无 HAL）下行为不变：`hal_ni_foo` 返回 NOT\_IMPLEMENTED，继续走原实现；
4.  在测试中覆盖（精度测试与 perf 测试），确保 HAL 路径与参考实现结果一致；
5.  给某个 HAL 目录增加实现：声明、`#undef cv_hal_foo`、`#define cv_hal_foo ...`，并在对应
    `.cpp` 实现；
6.  在 PR 里说明是否影响二进制体积，并附加性能数据（见 OpenCV RoadMap 的“参与社区贡献”一章）。

## 排查：某次调用是否走了 HAL

  - 在 `CALL_HAL` 宏里临时加日志，或用调试器在 `cv_hal_xxx` 对应符号上设断点；
  - 看构建配置 `Custom HAL:` 一行确认哪些 HAL 被启用；
  - 对比 `OPENCV_CPU_DISABLE`/`setUseOptimized(false)` 前后：HAL
    调用是**编译期绑定**，`OPENCV_CPU_DISABLE`、`setUseOptimized`
    对大多数 HAL 不起作用（IPP HAL 例外：入口有 `CV_HAL_CHECK_USE_IPP()`，即
    `if(!cv::ipp::useIPP()) return CV_HAL_ERROR_NOT_IMPLEMENTED;`，所以
    `setUseIPP(false)` 对它有效）；要彻底禁用 HAL 只能重新构建（例如用 `-DOpenCV_HAL=` 清空，并关闭
    `WITH_IPP`、`WITH_CAROTENE` 等）；CI 里就有一个“Linux-no-HAL”任务专门检查无 HAL 构建。

## Reference

  - `modules/core/src/hal_replacement.hpp`、`modules/imgproc/src/hal_replacement.hpp`
  - `modules/core/include/opencv2/core/hal/interface.h`
  - `CMakeLists.txt`（`ocv_hal_register`）、`cmake/templates/custom_hal.hpp.in`
  - `hal/` 各子目录
