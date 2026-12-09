-----

| Title     | OpenCV Config Runtime                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:44:58Z`                                 |
| Updated @ | `2026-12-09T09:23:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1792) |

-----

# 运行时配置、日志与构建信息

调试和优化 OpenCV 时，经常要在不重新编译的情况下改变它的行为：关掉某个优化、打开日志、看构建时到底启用了哪些后端。OpenCV
提供三个入口：`OPENCV_` 开头的环境变量、日志系统
`cv::utils::logging`、`cv::getBuildInformation()`。本文基于 4.15-dev 源码。路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 环境变量与运行时配置

OpenCV 内部通过一组函数读取配置参数（`core/utils/configuration.private.hpp`）：

| 函数                                           | 返回       | 说明                                                                                           |
| -------------------------------------------- | -------- | -------------------------------------------------------------------------------------------- |
| `getConfigurationParameterBool(name, def)`   | `bool`   | 接受 `1`、`True`、`true`、`TRUE` 与 `0`、`False`、`false`、`FALSE`，其他值会报「Invalid value for parameter」 |
| `getConfigurationParameterSizeT(name, def)`  | `size_t` | 数字，可带 `KB`、`MB` 后缀（大小写 `KB`/`Kb`/`kb`、`MB`/`Mb`/`mb`）                                        |
| `getConfigurationParameterString(name, def)` | 字符串      | 原样返回                                                                                         |
| `getConfigurationParameterPaths(name, def)`  | 路径列表     | Windows 以 `;` 分隔，其他平台以 `:` 分隔                                                                |

在源码里 `grep getConfigurationParameter` 就能找到全部入口。从 4.15-dev
源码里提取出的一部分（只列出名字，具体含义以对应代码为准）：

| 类别        | 变量                                                                                                                                                                                                                                                                                                                                        |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CPU 与优化   | `OPENCV_CPU_DISABLE`、`OPENCV_SKIP_CPU_BASELINE_CHECK`、`OPENCV_IPP`、`OPENCV_ENABLE_MEMALIGN`、`OPENCV_BUFFER_AREA_ALWAYS_SAFE`                                                                                                                                                                                                              |
| 并行        | `OPENCV_PARALLEL_BACKEND`、`OPENCV_PARALLEL_PRIORITY_LIST`，以及线程数变量，见 [并行后端与线程数配置](1767_OpenCV_ParallelFor_Config.md)                                                                                                                                                                                                                       |
| OpenCL    | `OPENCV_OPENCL_DEVICE`、`OPENCV_OPENCL_RUNTIME`、`OPENCV_OPENCL_CACHE_ENABLE`、`OPENCV_OPENCL_CACHE_WRITE`、`OPENCV_OPENCL_CACHE_CLEANUP`、`OPENCV_OPENCL_BUILD_EXTRA_OPTIONS`、`OPENCV_OPENCL_RAISE_ERROR`、`OPENCV_OPENCL_ABORT_ON_BUILD_ERROR`、`OPENCV_OPENCL_SVM_*` 等，见 [OpenCL 加速架构](1772_OpenCV_OpenCL_Architecture.md)                    |
| 日志与诊断     | `OPENCV_LOG_LEVEL`、`OPENCV_LOG_TIMESTAMP`、`OPENCV_LOG_TIMESTAMP_NS`、`OPENCV_DUMP_CONFIG`、`OPENCV_DUMP_ERRORS`、`OPENCV_SETUP_TERMINATE_HANDLER`、`OPENCV_TEMP_PATH`                                                                                                                                                                         |
| 跟踪与剖析     | `OPENCV_TRACE`、`OPENCV_TRACE_LOCATION`、`OPENCV_TRACE_SYNC_OPENCL`、`OPENCV_TRACE_ITT_ENABLE` 等，见 [性能分析工具](1804_OpenCV_Profile_Tools.md)                                                                                                                                                                                                    |
| videoio   | `OPENCV_VIDEOIO_PRIORITY_LIST`、`OPENCV_VIDEOIO_DEBUG`、`OPENCV_VIDEOCAPTURE_DEBUG`、`OPENCV_VIDEOWRITER_DEBUG`、`OPENCV_FFMPEG_CAPTURE_OPTIONS`、`OPENCV_FFMPEG_WRITER_OPTIONS`、`OPENCV_FFMPEG_LOGLEVEL`、`OPENCV_VIDEOIO_GSTREAMER_*`、`OPENCV_VIDEOIO_MSMF_ENABLE_HW_TRANSFORMS` 等，见 [VideoCapture 后端的选择与优先级](1822_OpenCV_VideoIO_Backend.md) |
| imgcodecs | `OPENCV_IO_ENABLE_OPENEXR`、`OPENCV_IO_ENABLE_JASPER` 等                                                                                                                                                                                                                                                                                    |
| DNN       | `OPENCV_DNN_CHECK_NAN_INF`、`OPENCV_DNN_DISABLE_MEMORY_OPTIMIZATIONS`、`OPENCV_DNN_OPENCL_ALLOW_ALL_DEVICES`、`OPENCV_DNN_IE_*` 等                                                                                                                                                                                                            |

使用方式（Linux / macOS 与 Windows）：

``` bash
OPENCV_LOG_LEVEL=INFO ./app                       # Linux、macOS
set OPENCV_LOG_LEVEL=INFO && app.exe              # Windows cmd
```

注意事项：

  - 环境变量在**第一次使用该配置**时读取并缓存（常见于函数内静态变量），程序运行中途再改环境变量一般不生效；
  - 公共 API 能完成的事，优先用
    API：`cv::setUseOptimized(false)`、`cv::setNumThreads(n)`、`cv::ocl::setUseOpenCL(false)`；环境变量更适合在不能改代码时做诊断；
  - 变量名会随版本新增或改名，不要在产品里依赖未文档化的变量；写新的配置项时沿用 `OPENCV_<模块>_<含义>` 的命名，用
    `getConfigurationParameter*` 读取，不要直接 `getenv`。

## 日志系统 cv::utils::logging

头文件 `opencv2/core/utils/logger.hpp` 与 `logger.defines.hpp`。

**级别**（`LogLevel`）：`SILENT`(0)、`FATAL`(1)、`ERROR`(2)、`WARNING`(3)、`INFO`(4)、`DEBUG`(5)、`VERBOSE`(6)。默认级别：调试构建为
`INFO`，Release 构建为 `WARNING`（`logger.cpp` 里
`m_defaultUnconfiguredGlobalLevel`）。DEBUG 与 VERBOSE 在 Release
构建里可能被编译掉（`CV_LOG_STRIP_LEVEL` 宏决定编译期剥离的级别）。

**写日志**：

``` cpp
CV_LOG_INFO(NULL, "loaded " << n << " items");       // tag 传 NULL 表示全局
CV_LOG_WARNING(NULL, "fallback to slow path");
CV_LOG_DEBUG(NULL, cv::format("size=%d", sz));        // Release 下可能被剥离
CV_LOG_ONCE_WARNING(NULL, "deprecated usage");        // 同一位置只输出一次
CV_LOG_IF_WARNING(NULL, cond, "unexpected value");    // 条件日志
```

**控制级别**：

  - 程序里：`cv::utils::logging::setLogLevel(cv::utils::logging::LOG_LEVEL_DEBUG)`
    与 `getLogLevel()`；
  - 环境变量 `OPENCV_LOG_LEVEL`：值可以是单个级别（`INFO`、`DEBUG`、`I`、`D`
    等首字母缩写，数字也行），也可以是「标签:级别」组合，分隔符为空格、制表符或分号；标签和级别之间用
    `:` 或 `=`；
  - 日志标签（`LogTag`）：模块可以注册自己的标签，`setLogTagLevel("videoio", level)`
    单独调整，这样可以只开某个模块的调试日志而不被全局日志淹没。

<!-- end list -->

``` bash
OPENCV_LOG_LEVEL=DEBUG ./app                      # 全局调试
OPENCV_LOG_LEVEL="*:WARNING;videoio:DEBUG" ./app  # 只让 videoio 输出 DEBUG
```

时间戳由 `OPENCV_LOG_TIMESTAMP`（默认开）与 `OPENCV_LOG_TIMESTAMP_NS` 控制。

写日志的原则：热点路径里不要写 `INFO` 以上的日志；需要诊断但不想影响性能的信息用 `DEBUG` 或
`VERBOSE`；日志内容要含关键参数（尺寸、类型、后端名）以便复现。

## getBuildInformation 与构建信息排查

`cv::getBuildInformation()` 返回一个多行字符串，内容在编译 `core` 时由 CMake
生成（`version_string.inc`，在 `system.cpp` 里被包含）。Python 里是
`cv2.getBuildInformation()`。设置环境变量 `OPENCV_DUMP_CONFIG=1`，程序启动时就会把它打印到
stderr，在不能改代码时很方便。

典型内容分段：

| 段                           | 看什么                                                                        |
| --------------------------- | -------------------------------------------------------------------------- |
| General configuration       | 版本号、编译时间、模块列表（Disabled / Unavailable 能看出哪些模块没编出来）                          |
| Platform                    | 系统、CPU 架构、编译器与版本、C++ 标准                                                    |
| C/C++                       | 编译选项（`-O3`、`-fvisibility`、`-DNDEBUG`）、`CPU_BASELINE` 与 `CPU_DISPATCH` 的实际值 |
| Media I/O                   | zlib、JPEG、PNG、WebP、OpenEXR 等是用内置版还是系统版                                     |
| Video I/O                   | FFmpeg、GStreamer、V4L 等后端是否启用                                               |
| Parallel framework          | 实际使用的并行后端（pthreads、TBB、OpenMP、GCD 等）                                       |
| Other third-party libraries | Intel IPP、LAPACK、Eigen 等                                                   |
| OpenCL                      | 是否编译了 OpenCL 支持、运行时库                                                       |
| Python / Java 绑定            | 解释器、numpy 版本、安装路径                                                          |

**排查清单**：

1.  性能不及预期：看 `CPU_BASELINE` / `CPU_DISPATCH` 是否包含期望的 ISA，是否是 Release
    构建，并行后端是不是预期的，IPP 是否启用；
2.  功能缺失（`imread` 读不了 WebP、`VideoCapture` 打不开文件）：在 Media I/O 与 Video I/O
    里找对应后端是否 `YES`；
3.  Python 里 `cv2.imshow` 报「not implemented」：看 GUI 段是否是 `NO`（常见于
    headless 包）；
4.  同一台机器上多份 OpenCV 混用：用 `cv2.__file__` 与构建信息交叉确认到底加载了哪一份。

另外，`cv::getCPUFeaturesLine()`、`cv::checkHardwareSupport(CV_CPU_AVX2)`
可以查看运行时的 CPU 特性，见 [CPU
特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)。

## Reference

  - OpenCV
    源码：`modules/core/src/system.cpp`、`logger.cpp`、`utils/logtagconfigparser.cpp`、`include/opencv2/core/utils/logger.hpp`、`logger.defines.hpp`、`configuration.private.hpp`
