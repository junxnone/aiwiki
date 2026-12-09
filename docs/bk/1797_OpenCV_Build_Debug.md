-----

| Title     | OpenCV Build Debug                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:45:35Z`                                 |
| Updated @ | `2026-12-09T09:23:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1797) |

-----

# 用 gdb 与 lldb 调试 OpenCV 内部

OpenCV 的算子里有 SIMD
内联、并行线程、模板展开和宏，直接单步调试体验不好。本文给出一套可操作的调试方法：怎样构建出可调试版本、怎样在断言和异常处停下、怎样看
`Mat` 与向量寄存器、并行与 SIMD 代码怎样调。OpenCV 的整体调试入口见 [Debug
OpenCV](0434_OpenCV_Debug.md)，gdb 基本命令见 [工程工具：CMake、Git
与调试入门](1788_OpenCV_Prerequisite_Tools.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 构建可调试版本

| 构建类型                                     | 效果                                                           | 适用                |
| ---------------------------------------- | ------------------------------------------------------------ | ----------------- |
| `Debug`                                  | `-O0 -g`，变量不会被优化掉；运行很慢；`CV_DbgAssert` 生效；MSVC 下还会启用 STL 调试检查 | 追踪逻辑错误            |
| `RelWithDebInfo`                         | `-O2 -g`，接近真实性能，带符号                                          | 调试优化后才出现的问题       |
| `Release` + `-DBUILD_WITH_DEBUG_INFO=ON` | Release 优化，附带调试信息（`OCV_OPTION` 默认 OFF）                       | 对已有 Release 配置补符号 |

补充要点：

  - 调 SIMD 版本的算子时用 `RelWithDebInfo`，因为 `Debug` 下 `CPU_DISPATCH` 的路径与
    Release 一致，但每个 intrinsic 包装函数不再内联，栈很深、很慢；
  - 调试时想只保留一部分模块以加快构建，用 `BUILD_LIST`，见 [CMake
    构建：流程、选项、依赖与排查](1793_OpenCV_Build_CMake.md)；
  - 调试 Debug 与 Release 混用的链接错误：见 [API 边界、ABI
    与弃用策略](1791_OpenCV_Architecture_API.md) 里的
    `debug_build_guard`。

## 在断言与异常处停下

OpenCV 用 `CV_Assert`、`CV_Error` 抛出 `cv::Exception`，见 [C++ 惯例：标准、内联、Ptr
与错误处理](1839_OpenCV_Prerequisite_CPP.md)。

``` text
# gdb
(gdb) catch throw                      # 所有 C++ 异常抛出处
(gdb) catch throw cv::Exception        # 部分 gdb 版本支持类型过滤；不支持时用 catch throw 再看类型
(gdb) run
(gdb) bt                               # 调用栈，直接指向触发断言的调用者

# lldb
(lldb) breakpoint set -E c++           # C++ 异常断点
(lldb) run
(lldb) bt
```

也可以在程序里调用 `cv::setBreakOnError(true)`：此后 `cv::error` 在出错点不再抛异常，而是调用
`std::terminate()`（`system.cpp`），调试器会停在 terminate
的调用栈上，栈里仍然能看到触发错误的函数；不依赖调试器的异常断点功能。

## 设置断点与查看数据

``` text
(gdb) break cv::resize                          # 函数断点
(gdb) break imgproc/src/resize.cpp:4102         # 文件行断点（路径以符号信息为准）
(gdb) tbreak cv::GaussianBlur                   # 一次性断点
(gdb) info functions boxFilter                  # 找名字包含 boxFilter 的函数
```

  - 模板与内联：函数名带模板参数，如 `cv::hal::cpu_baseline::...`、`cv::opt_AVX2::...`（多
    ISA 分派生成的命名空间，见 [CPU 特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)）；在
    gdb 里 `break` 时用 `rbreak` 配合正则，或者在源码行号上下断点。
  - 查看 `Mat`：`print src.rows`、`print src.cols`、`print
    src.step[0]`、`print src.data`、`print src.flags`。看像素用 `x/16xb
    src.data`（按字节）或 `x/8fw src.data`（按 float）。`Mat` 的 `type()`
    等方法在调试器里能不能调用取决于是否内联，可以用 `print src.flags
    & 7`（4.x，深度字段 3 位）手动取 depth；5.x 的深度字段更宽（`CV_CN_SHIFT` 为 5，掩码是
    31），见 [版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。
  - 官方提供了 `Mat` 的 gdb pretty printer：`samples/gdb/mat_pretty_printer.py`
    与 `gdbinit`（教程
    `doc/tutorials/introduction/linux_gdb_pretty_printer`，作者给出的兼容性是
    OpenCV 4.0 及以上），能显示元素类型、`is_continuous`、`is_submatrix`
    标志与（可能被截断的）矩阵内容，已知可用于 CLion、VS Code 与
    gdb；安装方法是把 `mat_pretty_printer.py` 放到合适位置，把 `gdbinit` 重命名为
    `.gdbinit` 放进家目录，并修改其中 `source` 行的路径。
  - 从内存导出图像：在断点处调用函数 `call (void)cv::imwrite("/tmp/dbg.png",
    cv::Mat(...))`，需要符号可调用且没有被优化掉，更稳的办法是在代码里临时加 `imwrite`。

## 并行与多线程

`parallel_for_` 默认使用线程池，断点可能在多个线程同时命中。

  - 把线程数降到 1 再复现：`cv::setNumThreads(1)` 或环境变量
    `OPENCV_FOR_THREADS_NUM=1`，让 body 在调用线程里串行执行，见
    [并行后端与线程数配置](1767_OpenCV_ParallelFor_Config.md)；
  - gdb 命令：`info threads`、`thread N` 切换线程、`set scheduler-locking on`
    避免单步时其他线程跑掉、`thread apply all bt` 看所有线程的栈；
  - 死锁或挂住：对进程 `gdb -p <pid>` 附加，`thread apply all bt` 一次看清；
  - 数据竞争用 TSan 比单步更有效，见 [质量保障：Sanitizer、覆盖率、fuzz 与
    CI](1785_OpenCV_Test_Quality.md)。

## SIMD 代码的调试

1.  **先排除 SIMD**：用 `OPENCV_CPU_DISABLE=AVX2,...` 或
    `cv::setUseOptimized(false)` 关闭优化路径，看结果是否变化；若变化，问题在 SIMD 路径，见 [多 ISA
    一致性验证](1765_OpenCV_SIMD_Verification.md)。
2.  **看向量寄存器**：x86 上 `info registers ymm0` 或 `p $ymm0.v8_float`；AVX-512
    用 `$zmm0`；AArch64 用 `p $v0`。
3.  **看 Universal Intrinsics 变量**：`v_float32x8` 等类型在调试器里是 `__m256` 的包装，用
    `p/x v.val` 打印；也可以写一个小函数把向量存回数组再打印，不依赖调试器对向量类型的支持。
4.  **临时降级**：在小 case 上 `-DCPU_DISPATCH=` 置空（只用基线）重新编译，可以定位是哪一个 ISA
    版本出的问题。
5.  **用 `OPENCV_TRACE`** 或日志确认实际走了哪个版本，见
    [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)。

## 常见问题

| 现象                         | 原因与处理                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------ |
| 断点设上了但不触发                  | 函数被分派到另一个 ISA 命名空间，或者被 IPP、HAL 或 OpenCL 接管；用 `OPENCV_IPP=0`、`setUseOpenCL(false)` 排除 |
| 看不到局部变量（`<optimized out>`） | 用了 Release；换 `RelWithDebInfo` 或 `-O0`                                                |
| 调用栈里没有 OpenCV 内部符号         | 使用的是发行版二进制；用自己构建的版本，或安装对应的 debuginfo 包                                               |
| 单步到 `parallel_for_` 后丢失    | 工作线程另起；设 `OPENCV_FOR_THREADS_NUM=1`                                                  |
| 断言信息看不懂                    | 到 `modules/core/src/` 里搜索断言文本，对应到函数开头的校验                                             |

## Reference

  - GDB 手册：Breakpoints、Catchpoints、Threads
  - LLDB 命令对照：<https://lldb.llvm.org/use/map.html>
  - OpenCV
    源码：`modules/core/include/opencv2/core/base.hpp`（`CV_Assert`、`setBreakOnError`）、`cmake/OpenCVCompilerOptions.cmake`
