-----

| Title     | OpenCV Profile Tools                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:46:27Z`                                 |
| Updated @ | `2026-12-09T09:24:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1804) |

-----

# 性能分析工具：perf、VTune、Valgrind 与 OpenCV trace

优化 OpenCV 算子的第一步是找到时间花在哪里。凭直觉改代码，常常改的不是瓶颈。本文介绍四类工具在 OpenCV 开发中的用法：Linux
`perf` 与火焰图、Intel VTune 的微架构分析、Valgrind 的 cachegrind 与访存分析、OpenCV 自带的
trace 与 ITT 集成。分析方法见 [性能分析方法](1805_OpenCV_Profile_Method.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 先让被测程序可分析

  - **构建**：用 `RelWithDebInfo`（优化加调试符号），或 `Release` 加
    `-DBUILD_WITH_DEBUG_INFO=ON`，让工具能把采样地址还原到源码行；关闭 LTO，否则函数边界被打乱。GCC 或
    Clang 加 `-fno-omit-frame-pointer`
    能让基于帧指针的调用栈采样更完整（`-DCMAKE_CXX_FLAGS="-fno-omit-frame-pointer"`）。
  - **被测对象**：优先用 perf 测试二进制，如 `opencv_perf_imgproc`，配 `--gtest_filter`
    选定单个用例，并加 `--perf_min_samples`、`--perf_force_samples`
    等选项固定迭代次数，见
    [性能测试写法](1783_OpenCV_PerfTest_Writing.md)。这样样本里几乎全是目标算子，不会被图像读取、初始化稀释。
  - **固定环境**：锁频、绑核、关掉其他负载，见 [性能分析方法](1805_OpenCV_Profile_Method.md)。

## perf 与火焰图

`perf` 是 Linux 内核的采样分析器，开销低，能看到内核与用户态。

``` bash
# 1. 采样 CPU 周期，记录调用栈
perf record -F 999 -g -- ./bin/opencv_perf_imgproc --gtest_filter='*Resize*' --perf_force_samples=50

# 2. 文本报告：按符号汇总
perf report --stdio --no-children | head -60

# 3. 看某个函数里哪几行最热（需要符号与源码）
perf annotate --stdio -s cv::opt_AVX2::resizeAreaFast_

# 4. 硬件计数器：IPC、cache 缺失、分支预测
perf stat -e cycles,instructions,cache-references,cache-misses,branch-misses ./bin/opencv_perf_imgproc --gtest_filter='*Resize*'
```

**火焰图**：用 Brendan Gregg 的 FlameGraph 脚本把 `perf script` 的输出折叠并画成 SVG：

``` bash
perf script | stackcollapse-perf.pl | flamegraph.pl > resize.svg
```

读火焰图：横轴是占比，越宽的帧耗时越多；从顶部（叶子函数）往下找「自身宽度大」的帧，才是热点。对 OpenCV 常见的几种形态：

| 现象                                                   | 含义                                                                                |
| ---------------------------------------------------- | --------------------------------------------------------------------------------- |
| 一个宽的 `cv::opt_AVX2::...` 或 `cv::cpu_baseline::...` 帧 | 时间花在 SIMD 内核里，是计算或访存受限，下一步看 `perf stat` 与 `annotate`                              |
| 大量时间在 `cv::parallel_for_`、`pthread`、`futex`          | 线程调度、同步开销大，任务划分过细，见 [并行后端与线程数配置](1767_OpenCV_ParallelFor_Config.md)               |
| `fastMalloc`、`memcpy`、`memset` 占比高                   | 反复分配或不必要的拷贝，检查输出矩阵是否复用，见 [Mat 内存模型：头与数据分离、step、分配器与 TLS](1799_OpenCV_Core_Mat.md) |
| 时间落在 `cv::hal::...` 的标量函数                            | 没走 SIMD 或 IPP，检查 `CPU_DISPATCH`、`OPENCV_CPU_DISABLE` 是否误设                         |

注意：多 ISA
分派会让同一个算子出现在不同的命名空间（`opt_AVX2`、`opt_AVX512_SKX`、`cpu_baseline`），用符号名就能确认实际走的是哪个版本，见
[CPU 特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)。

## VTune 与微架构分析

Intel VTune Profiler 提供比 `perf` 更结构化的微架构分析：

| 分析类型                          | 回答的问题                                                                                                      |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Hotspots                      | 哪些函数、哪些行最耗时（带调用栈）                                                                                          |
| Microarchitecture Exploration | 把周期分成 Retiring、Bad Speculation、Front-End Bound、Back-End Bound（再分 Core Bound 与 Memory Bound），告诉你是计算瓶颈还是访存瓶颈 |
| Memory Access                 | 各级缓存与内存带宽使用、热点访存地址                                                                                         |
| Threading                     | 线程利用率、锁等待、负载均衡                                                                                             |
| GPU Offload                   | 使用 OpenCL 时，kernel 的耗时与占用，见 [kernel 调优](1777_OpenCV_OpenCL_KernelTuning.md)                                |

典型流程：

``` bash
vtune -collect uarch-exploration -result-dir r001 -- ./bin/opencv_perf_imgproc --gtest_filter='*Resize*'
vtune -report summary -result-dir r001
```

解读：

  - **Back-End Bound / Memory Bound 高**：数据来不及，从
    [访存优化：对齐、分块、滑动窗口与定点](1771_OpenCV_CPUOpt_Memory.md)
    入手；
  - **Back-End Bound / Core Bound
    高**：算术单元或指令依赖受限，考虑展开、减少依赖链、用更宽的向量或融合乘加；
  - **Front-End Bound 高**：代码体积大、分支多、指令缓存或解码受限，检查是否过度展开或有难以预测的分支；
  - **Bad Speculation 高**：分支预测失败多，用掩码或选择指令代替分支（`v_select`）。

VTune 对 AMD 与 ARM 处理器的支持有限，这些平台上用 `perf` 的硬件事件（或 AMD uProf、Arm
Streamline）。

## Valgrind：cachegrind 与访存分析

Valgrind 在软件模拟的环境里运行程序，**速度慢 20 到 50 倍**，但结果是确定的、不受环境噪声影响：

``` bash
valgrind --tool=cachegrind --cache-sim=yes ./bin/opencv_perf_imgproc --gtest_filter='*Resize*' --perf_force_samples=1
cg_annotate cachegrind.out.<pid> /path/to/resize.cpp
```

`cachegrind` 统计每一行的指令数（Ir）、一级与末级缓存读写缺失（D1mr、DLmr 等）。适用场景：

  - 验证「某次改动是否减少了指令数」，因为指令数是确定的，不需要多次取平均；
  - 比较分块大小对缓存缺失的影响；
  - 无法使用硬件计数器的环境（虚拟机、容器内）。

相关工具：`callgrind`（调用图，用 KCachegrind
查看）、`massif`（堆使用）、`memcheck`（内存错误）。限制：不模拟真实的预取与乱序执行，不支持部分新指令集（如较新的
AVX-512 扩展，视 Valgrind 版本），所以拿它看「相对变化」而不是绝对时间。内存错误检查与 sanitizer 的对比见
[质量保障：Sanitizer、覆盖率、fuzz 与 CI](1785_OpenCV_Test_Quality.md)。

## OpenCV 内置 trace 与 ITT 集成

**trace
机制**（`core/utils/trace.hpp`、`src/trace.cpp`）：在源码里用宏标出「区域」，运行时记录每个区域的进入与退出时间、嵌套关系、参数：

| 宏                                                         | 作用                             |
| --------------------------------------------------------- | ------------------------------ |
| `CV_TRACE_FUNCTION()`                                     | 以函数为区域                         |
| `CV_TRACE_REGION("name")`、`CV_TRACE_REGION_NEXT("name")`  | 命名区域；`_NEXT` 关闭上一个区域并开始下一个     |
| `CV_TRACE_ARG(arg)`、`CV_TRACE_ARG_VALUE(id, name, value)` | 把参数值记入区域                       |
| `CV_INSTRUMENT_REGION()`                                  | OpenCV 内部算子的统一入口宏，可用于追踪与收集调用统计 |

使用步骤：

1.  构建时 trace 已默认编入（`cmake/OpenCVDetectTrace.cmake` 把 `OPENCV_TRACE` 置
    1）；`WITH_ITT`（默认 ON）会把 Intel ITT 的 `ittnotify`
    也编进来（`3rdparty/ittnotify`）；
2.  运行时设环境变量 `OPENCV_TRACE=1` 启用，每个线程输出一个文本文件，文件名
    `<OPENCV_TRACE_LOCATION>-<线程号>.txt`，位置默认前缀是 `OpenCVTrace`；
3.  相关的环境变量：`OPENCV_TRACE_DEPTH_OPENCV`（OpenCV 内部区域的最大嵌套深度，默认
    1）、`OPENCV_TRACE_MAX_CHILDREN`、`OPENCV_TRACE_MAX_CHILDREN_OPENCV`（限制记录量）、`OPENCV_TRACE_SYNC_OPENCL`（每个区域结束时同步
    OpenCL 队列，使耗时包含 GPU
    执行，默认关）、`OPENCV_TRACE_ITT_ENABLE`、`OPENCV_TRACE_ITT_PARENT`；
4.  设了 `OPENCV_TRACE_ITT_ENABLE`（默认真）后，用 VTune 采集时，OpenCV 的区域会作为 ITT
    任务出现在时间线上，可以把「OpenCV 算子」与「硬件事件」对齐。

`ENABLE_INSTRUMENTATION`（CMake 选项，默认
OFF）会对函数插桩收集调用链与性能（`CV_INSTRUMENT_REGION`
生效），用于生成算子调用的统计，开销较大，只在分析时使用。环境变量总表见
[运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)。

## 工具选择速查

| 想知道                    | 用什么                                                                             |
| ---------------------- | ------------------------------------------------------------------------------- |
| 时间花在哪个函数               | `perf record` + 火焰图                                                             |
| 是计算还是访存瓶颈              | VTune 微架构探索，或 `perf stat` 的 IPC 与缓存缺失                                           |
| 某改动是否真的减少了工作量          | cachegrind 的指令数                                                                 |
| 某个 OpenCV 算子在整条流水线里占多少 | `OPENCV_TRACE=1` 或 ITT + VTune                                                  |
| OpenCL kernel 慢在哪      | VTune GPU Offload 或设备厂商的分析器，见 [性能剖析、调试与精度对齐](1778_OpenCV_OpenCL_DebugVerify.md) |

## Reference

  - Linux perf 手册、Brendan Gregg: *Flame
    Graphs*（<https://www.brendangregg.com/flamegraphs.html>）
  - Intel VTune Profiler 文档；Valgrind 手册（Cachegrind）
  - OpenCV
    源码：`modules/core/include/opencv2/core/utils/trace.hpp`、`modules/core/src/trace.cpp`、`cmake/OpenCVDetectTrace.cmake`
