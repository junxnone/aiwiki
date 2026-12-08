-----

| Title     | OpenCV SIMD CPUDispatch                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:05:28Z`                                 |
| Updated @ | `2026-12-08T08:09:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1762) |

-----

# CPU 特性检测与多版本分派

一份发行二进制要同时跑在老 CPU 和带 AVX512 的新 CPU 上。OpenCV
的做法是：**基线（baseline）指令集无条件使用，更高的指令集编译成多个版本，运行时检测
CPU 再选择**。本文拆开这套机制：CMake 配置 → 生成文件 → 宏展开 → 运行时检测。源码版本为 4.15-dev /
5.2-dev。

## 总览

``` mermaid
flowchart LR
    A["CMake: CPU_BASELINE / CPU_DISPATCH"] --> B["ocv_add_dispatched_file(arithm SSE2 AVX2 ...)"]
    B --> C["为每个指令集生成 arithm.avx2.cpp 等\n(只含 #include arithm.simd.hpp)"]
    C --> D["各文件带不同 -mavx2 等编译选项\n和 CV_CPU_DISPATCH_MODE=AVX2"]
    D --> E["同一份 .simd.hpp 编出 opt_AVX2 / opt_SSE4_1 / cpu_baseline 多个命名空间"]
    E --> F["运行时: CV_CPU_DISPATCH(fn, args, MODES)\n按 checkHardwareSupport 选择最高可用版本"]
```

图中：左侧是构建期，右侧是运行期；中间的关键是“同一份源文件被包含多次，每次以不同编译选项和不同宏生成不同命名空间的代码”。

## CMake：baseline 与 dispatch

  - `CPU_BASELINE`：始终启用的指令集，编译到**所有**文件里。默认值按平台（`cmake/OpenCVCompilerOptimizations.cmake`）：x86-64（非
    Apple）为 `SSE3`，32 位 x86 为 `SSE2`，macOS 为 `DETECT`；`DETECT` 表示按编译器的
    `-march=native` 之类选项自动检测。
  - `CPU_DISPATCH`：可选的更高指令集；x86-64 默认
    `SSE4_1;SSE4_2;AVX;FP16;AVX2;AVX512_SKX`，32 位 x86 为
    `SSE4_1;SSE4_2;AVX;FP16`（均视编译器支持）。
  - 高级选项：`CPU_BASELINE_REQUIRE`、`CPU_BASELINE_DISABLE`、`CPU_DISPATCH_REQUIRE`；指令集间的蕴含关系（如
    `AVX2` implies `AVX;FMA3;FP16`）在 cmake 文件里以 `CPU_<opt>_IMPLIES`
    声明，每个指令集的编译选项以 `CPU_<opt>_FLAGS_ON` 声明（GCC/Clang 的
    `-mavx2`、MSVC 的 `/arch:AVX2`）。
  - 输出：`CPU_BASELINE_FINAL`、`CPU_DISPATCH_FINAL`，并生成 `cv_cpu_config.h` 与
    `cv_cpu_helper.h`（宏
    `CV_CPU_COMPILE_<opt>`、`CV_CPU_DISPATCH_COMPILE_<opt>`、`CV_CPU_CALL_<opt>`
    等）。

要注意：`CPU_BASELINE` 抬高（例如设为
`AVX2`）意味着**整个库**都要求运行平台支持，发行版不应这样做；`CPU_DISPATCH`
则安全。

## 声明一个分派文件

在模块的 `CMakeLists.txt` 里（以 `modules/core/CMakeLists.txt` 为例）：

``` cmake
ocv_add_dispatched_file(mathfuncs_core SSE2 AVX AVX2 LASX)
ocv_add_dispatched_file(arithm SSE2 SSE4_1 AVX2 VSX3 LASX)
ocv_add_dispatched_file(matmul SSE2 SSE4_1 AVX2 AVX512_SKX NEON_DOTPROD LASX)
```

宏 `__ocv_add_dispatched_file` 做了三件事：

1.  对每个列出且在 `CPU_DISPATCH_FINAL` 中的指令集 `<opt>`，在构建目录生成
    `arithm.<opt>.cpp`，内容仅为：`#include "precomp.hpp"` 与 `#include
    "arithm.simd.hpp"`；
2.  这些生成的 `.cpp` 以对应的编译选项（`CPU_DISPATCH_FLAGS_<opt>`）和宏
    `CV_CPU_DISPATCH_MODE=<opt>`
    编译；`ocv_compiler_optimization_process_sources` 负责按文件名后缀
    `.avx2.cpp` 匹配并设置这些属性；
3.  生成 `arithm.simd_declarations.hpp`，其中定义
    `CV_CPU_DISPATCH_MODES_ALL`，形如 `AVX2, SSE4_1, SSE2,
    BASELINE`（最高优先），并为每个模式包含一次 `.simd.hpp` 的声明部分。

还有 `ocv_add_dispatched_file_force_all`：不管 `CPU_DISPATCH_FINAL`
里有没有，都生成所有列出的版本——测试里用它保证每个 ISA 的路径都被编译，见 [多 ISA
验证](1765_OpenCV_SIMD_Verification.md)。

## 源文件的固定三件套

以 `has_non_zero` 为例（`modules/core/src/`）：

| 文件                          | 内容                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `has_non_zero.simd.hpp`     | 算子实现。声明部分放在 `CV_CPU_OPTIMIZATION_NAMESPACE_BEGIN` 里，实现部分被 `#ifndef CV_CPU_OPTIMIZATION_DECLARATIONS_ONLY` 包住 |
| `has_non_zero.dispatch.cpp` | 对外 API 与分派。包含 `.simd.hpp` 与 `.simd_declarations.hpp`，调用 `CV_CPU_DISPATCH`                                    |
| `has_non_zero.<opt>.cpp`    | 构建期生成，仅 include `.simd.hpp`                                                                                  |

`dispatch.cpp` 里的调用：

``` cpp
static HasNonZeroFunc getHasNonZeroTab(int depth)
{
    CV_INSTRUMENT_REGION();
    CV_CPU_DISPATCH(getHasNonZeroTab, (depth),
        CV_CPU_DISPATCH_MODES_ALL);
}
```

## 宏如何展开

`cv_cpu_dispatch.h` 定义：

``` cpp
#define CV_CPU_DISPATCH(fn, args, ...) __CV_CPU_DISPATCH_EXPAND(fn, args, __VA_ARGS__, END)
// 递归展开为链：
//   CV_CPU_CALL_AVX2(fn, args);  CV_CPU_CALL_SSE4_1(fn, args);  ...  CV_CPU_CALL_BASELINE(fn, args)
```

每个 `CV_CPU_CALL_<opt>` 由 CMake 生成（`cv_cpu_helper.h`）：

``` cpp
#define CV_CPU_CALL_AVX2(fn, args) if (CV_CPU_HAS_SUPPORT_AVX2) return (opt_AVX2::fn args)
// 最后一项（baseline）无条件：
#define CV_CPU_CALL_BASELINE(fn, args) return (cpu_baseline::fn args)
```

其中 `CV_CPU_HAS_SUPPORT_AVX2` 有两种定义：该指令集已被编译进基线时（`CV_CPU_COMPILE_AVX2`
已定义）恒为 1，且 `CV_CPU_CALL_AVX2` 直接调用 `cpu_baseline::fn`；否则为运行时的
`cv::checkHardwareSupport(CV_CPU_AVX2)`。于是展开结果相当于：

``` cpp
if (checkHardwareSupport(CV_CPU_AVX2))   return opt_AVX2::getHasNonZeroTab(depth);
if (checkHardwareSupport(CV_CPU_SSE4_1)) return opt_SSE4_1::getHasNonZeroTab(depth);
...
return cpu_baseline::getHasNonZeroTab(depth);
```

次序由 `CV_CPU_DISPATCH_MODES_ALL` 决定，从高到低。还有
`CV_CPU_DISPATCH_FN`（同一套机制，返回函数指针而不是调用）适合“解析一次、缓存指针”的场景。

## 命名空间

  - `.simd.hpp` 中的代码在 `CV_CPU_OPTIMIZATION_NAMESPACE_BEGIN/END`
    里。`CV_CPU_DISPATCH_MODE` 有定义时命名空间是 `opt_<MODE>`（如
    `opt_AVX2`），否则是 `cpu_baseline`。
  - 所以同一个函数名在多个翻译单元里对应不同符号，链接时不冲突；同时 UI 的 `hal_<MODE>`
    命名空间保证向量类型的符号也分开（见
    [设计篇](1759_OpenCV_SIMD_Overview.md)）。
  - 辅助头 `cv_cpu_include_simd_declarations.hpp` 通过再次包含 `.simd.hpp` 且定义
    `CV_CPU_OPTIMIZATION_DECLARATIONS_ONLY` 的方式，只把**声明**带进
    `dispatch.cpp`，让它能引用 `opt_AVX2::fn` 而不重复编译实现。

## 运行时检测

`modules/core/src/system.cpp` 的 `HWFeatures`：

  - x86：用 `cpuid` 读取特性位。例如叶 1 的 `ecx` 第 28 位是 AVX、第 12 位是 FMA3；叶 7 的
    `ebx` 第 5 位是 AVX2、第 16 位是 AVX512F、第 30 位是 AVX512BW 等；
  - ARM64 Linux：读 `/proc/self/auxv` 的 `AT_HWCAP`，得到
    NEON\_DOTPROD（`HWCAP_ASIMDDP`）、NEON\_FP16、SVE 等；`AT_HWCAP2` 得到
    BF16；
  - Android 32 位 ARM：`android_getCpuFeatures()` 或根据编译选项推断；
  - 检测结果存入 `have[]`，通过 `cv::checkHardwareSupport(feature)`
    查询；`cv::getCPUFeaturesLine()` 返回形如 `SSE SSE2 SSE3 *SSE4_1
    *AVX2` 的字符串（带 `*` 的是分派项，带 `?` 的表示编译进来了但当前 CPU 不支持）。

x86 的 AVX 类指令还需要操作系统支持保存 YMM 状态：`HWFeatures` 会再用 `xgetbv` 读 XCR0，若 OS
不支持 YMM 寄存器，就把 AVX 一族标记为不可用（`have_AVX_OS_support`），自己实现检测逻辑时务必注意。

## 运行时开关

| 开关                               | 作用                                                                                                                                                                                                  |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OPENCV_CPU_DISABLE=AVX2,SSE4_2` | 环境变量，逗号或分号分隔，运行时禁用某些指令集，用来在同一台机器上测试低一级的代码路径。若禁用的是**基线**特性，OpenCV 会打印警告说明几乎无效，因为基线代码是无条件执行的；禁用平台上本来就没有的特性或拼写错误也会打印提示                                                                                 |
| `cv::setUseOptimized(false)`     | 切换到“全部禁用”的特性表（`featuresDisabled`），所有 `CV_CPU_CALL_<opt>` 都不命中，退回基线实现；**同时关闭 IPP 和 OpenCL**（该函数内部调用了 `ipp::setUseIPP` 和 `ocl::setUseOpenCL`）。头文件文档提醒：这是全局标志、内层循环里不检查，只应在应用最顶层、确定没有其他 OpenCV 函数在执行时调用 |
| `cv::useOptimized()`             | 查询当前状态                                                                                                                                                                                              |

因此 `setUseOptimized(false)` 并不等于“只关 SIMD”，对比性能时要意识到 IPP 与 OpenCL
路径也一起被关闭了。

## 排查清单

  - 想知道某个函数走了哪个版本：用 `getCPUFeaturesLine()` 与 `OPENCV_CPU_DISABLE`
    逐级禁用并对比耗时；
  - 新增的 `.simd.hpp` 没生效：检查 `ocv_add_dispatched_file` 是否已加入、对应指令集是否在
    `CPU_DISPATCH_FINAL` 中（`cmake` 日志会有 `Excluding from source files
    list` 提示）；
  - `CMake` 配置后看 `cv_cpu_config.h` 和 `cv_cpu_helper.h` 的内容确认宏；
  - `cv::getBuildInformation()` 的输出里有 `CPU/HW features` 小节，列出基线与分派的指令集。

## Reference

  - `cmake/OpenCVCompilerOptimizations.cmake`
  - `modules/core/include/opencv2/core/cv_cpu_dispatch.h`、`modules/core/include/opencv2/core/private/cv_cpu_include_simd_declarations.hpp`
  - `modules/core/src/system.cpp`、`modules/core/src/has_non_zero.dispatch.cpp`
