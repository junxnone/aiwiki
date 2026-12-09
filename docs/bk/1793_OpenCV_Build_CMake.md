-----

| Title     | OpenCV Build CMake                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:45:06Z`                                 |
| Updated @ | `2026-12-09T09:23:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1793) |

-----

# CMake 构建：流程、选项、依赖与排查

要改 OpenCV、跑它的测试，首先得能稳定地把它编出来。本文覆盖构建的五件事：配置流程与关键选项、模块选择（`BUILD_LIST` 与
contrib）、依赖探测与内置 3rdparty、编译加速、构建问题排查。源码为 4.15-dev，路径均相对仓库根目录。CMake
本身的入门见 [工程工具：CMake、Git
与调试入门](1788_OpenCV_Prerequisite_Tools.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 配置流程

顶层 `CMakeLists.txt` 按固定顺序执行。下表是从源码里按出现顺序整理的阶段：

| 阶段           | 做什么                                                                      | 主要文件                                                                                                                                    |
| ------------ | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| 引导           | 检查最低依赖版本、加载工具函数、创建工程                                                     | `cmake/OpenCVMinDepVersions.cmake`、`OpenCVUtils.cmake`、`project(OpenCV CXX C)`                                                          |
| 编译器探测        | 识别编译器与 C++ 标准（4.x 默认 11）                                                 | `OpenCVDetectCXXCompiler.cmake`                                                                                                         |
| 选项定义         | 用 `OCV_OPTION(...)` 声明所有 `WITH_*`、`BUILD_*`、`ENABLE_*`                   | 顶层 `CMakeLists.txt`                                                                                                                     |
| 编译选项与 CPU 优化 | 警告、visibility、`CPU_BASELINE` / `CPU_DISPATCH` 的计算                        | `OpenCVCompilerOptions.cmake`、`OpenCVCompilerOptimizations.cmake`                                                                       |
| 依赖探测         | 图像格式、GUI、视频、性能库、LAPACK、Protobuf 等                                        | `OpenCVFindLibsGrfmt.cmake`、`OpenCVFindLibsGUI.cmake`、`OpenCVFindLibsVideo.cmake`、`OpenCVFindLibsPerf.cmake`、`OpenCVFindLAPACK.cmake` 等 |
| 模块注册         | 扫描 `modules/*` 与外部模块，解析依赖，决定哪些模块构建                                       | `OpenCVModule.cmake`（`ocv_glob_modules`、`ocv_register_modules`）                                                                         |
| 生成           | `cvconfig.h`、`opencv2/opencv_modules.hpp`、`OpenCVConfig.cmake`           | `OpenCVGenHeaders.cmake`、`OpenCVGenConfig.cmake`                                                                                        |
| 状态输出         | 打印「General configuration for OpenCV ...」，这些信息会进入 `getBuildInformation()` | 顶层 `CMakeLists.txt`                                                                                                                     |

整个过程中分布着 `ocv_cmake_hook(...)`
钩子点（`CMAKE_INIT`、`POST_OPTIONS`、`POST_DETECT_DEPENDENCIES`、`PRE_FINALIZE`
等），外部项目可以在这些时机插入自己的 CMake 脚本，而不改 OpenCV 源码。

### 关键选项

| 选项                                                                                                                                                    | 作用                                                               | 默认（4.x 源码里的取值）                                                                |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `CMAKE_BUILD_TYPE`                                                                                                                                    | Release、Debug、RelWithDebInfo                                     | 取决于生成器；务必显式指定                                                                 |
| `BUILD_SHARED_LIBS`                                                                                                                                   | 动态库或静态库                                                          | Android 与 Apple framework 以外为 ON                                              |
| `BUILD_LIST`                                                                                                                                          | 只构建列出的模块（逗号分隔）                                                   | 空，表示全部                                                                        |
| `BUILD_TESTS`、`BUILD_PERF_TESTS`                                                                                                                      | 精度测试、性能测试                                                        | 非 `INSTALL_CREATE_DISTRIB` 时为 ON                                              |
| `BUILD_EXAMPLES`、`BUILD_DOCS`                                                                                                                         | 示例、文档                                                            | OFF                                                                           |
| `BUILD_WITH_DEBUG_INFO`                                                                                                                               | Release 也带调试信息                                                   | OFF                                                                           |
| `CPU_BASELINE`、`CPU_DISPATCH`                                                                                                                         | SIMD 基线与分派集合，见 [CPU 特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md) | 平台相关                                                                          |
| `ENABLE_CCACHE`、`ENABLE_PRECOMPILED_HEADERS`、`ENABLE_LTO`                                                                                             | 编译加速与链接期优化                                                       | ccache 在 Unix 的 Makefile / Ninja / Xcode 生成器下默认 ON；PCH 默认只在 MSVC 开；LTO 默认 OFF |
| `WITH_IPP`、`WITH_OPENCL`、`WITH_CUDA`、`WITH_TBB`、`WITH_OPENMP`、`WITH_EIGEN`、`WITH_FFMPEG`、`WITH_GSTREAMER`、`WITH_LAPACK`、`WITH_VULKAN`、`WITH_OPENVINO` | 打开对应第三方支持                                                        | 各不相同，见源码 `OCV_OPTION` 行                                                       |
| `OPENCV_EXTRA_MODULES_PATH`                                                                                                                           | 外部（contrib）模块路径，可用分号分隔多个                                         | 空                                                                             |
| `OPENCV_ENABLE_NONFREE`                                                                                                                               | 非自由算法（如 SURF）                                                    | OFF                                                                           |

用 `cmake -LH build` 或 `cmake-gui` / `ccmake` 可以列出所有缓存变量及其说明。

## 模块选择：BUILD\_LIST 与 contrib

  - `BUILD_LIST`：在 `OpenCVModule.cmake` 的 `__ocv_resolve_dependencies`
    里处理。输入可以用逗号、冒号或空格分隔，并自动补 `opencv_` 前缀；然后**递归展开必需依赖**（最多迭代 10
    轮，把每个模块的 `REQ_DEPS` 与 `PRIVATE_REQ_DEPS` 加进来），所以
    `BUILD_LIST=imgproc` 会连带构建 `core`。配置时会打印 `Using whitelist: ...`
    方便确认。

<!-- end list -->

``` bash
cmake -S opencv -B build -G Ninja -DBUILD_LIST=core,imgproc,imgcodecs,ts \
      -DBUILD_TESTS=ON -DBUILD_PERF_TESTS=ON -DBUILD_EXAMPLES=OFF -DBUILD_opencv_python3=OFF
```

  - 单个模块的开关：`-DBUILD_opencv_<name>=OFF`（例如关闭 `python3`、`java`、`dnn`）。
  - **外部模块**：`-DOPENCV_EXTRA_MODULES_PATH=/path/to/opencv_contrib/modules`，OpenCV
    会在 `modules/` 之外多扫描这些目录（`ocv_glob_modules(${OPENCV_MODULES_PATH}
    ${OPENCV_EXTRA_MODULES_PATH})`），contrib 里的模块和主仓库模块走同一套规则。开发 CUDA
    模块通常需要这一步，见 [开启 CUDA
    的编译与架构选择](1795_OpenCV_Build_Backend.md)。
  - 版本匹配：contrib 的分支要和主仓库一致（4.x 对 4.x）；否则容易出现头文件接口不一致的编译错误。

## 依赖探测与 3rdparty

OpenCV 对多数第三方库采用「**先找系统库，找不到或被要求时用内置源码构建**」的策略：

  - 图像编解码库（zlib、libjpeg-turbo、libpng、libtiff、libwebp、OpenJPEG、OpenEXR
    等）有对应的 `BUILD_<LIB>` 选项：`ON` 表示用 `3rdparty/` 里的源码，`OFF`
    表示用系统库。默认值在 Windows、Android、Apple 上为 ON，Linux 上为
    OFF（除非设了
    `OPENCV_FORCE_3RDPARTY_BUILD`，它会把大部分内置库都强制打开）。`3rdparty/readme.txt`
    里写明了每个库的许可证与用法。
  - 探测脚本命名规律：`OpenCVFindLibs*.cmake` 负责一类（Grfmt 图像格式、GUI、Video、Perf
    性能库），`OpenCVDetect*.cmake`
    负责一个后端（CUDA、OpenCL、TBB、Vulkan、Halide、InferenceEngine
    等），`OpenCVFind<Lib>.cmake` 负责单个库（IPP、MKL、LAPACK、WebP 等）。
  - 探测结果会变成 `HAVE_XXX` 宏，写入生成的 `cvconfig.h`，代码里用 `#ifdef HAVE_XXX`
    条件编译，见 [模块的可选依赖与条件编译 HAVE\_
    宏](1794_OpenCV_Build_Module.md)。
  - 需要下载的预编译包（如 ippicv）放在 `OPENCV_DOWNLOAD_PATH`（默认
    `<源码>/.cache`），下载记录在构建目录的
    `CMakeDownloadLog.txt`。离线或网络受限时，提前把包放进这个缓存目录，或把
    `OPENCV_DOWNLOAD_PATH` 指向一个已有的缓存。
  - 用 `-D<VAR>_DIR=...`、`-DCMAKE_PREFIX_PATH=...` 指定自装库的位置，而不是修改探测脚本。

## 编译加速

| 手段         | 做法                                                           | 说明                                                                           |
| ---------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| Ninja      | `-G Ninja`                                                   | 增量构建、并行调度优于 Makefile                                                         |
| ccache     | `-DENABLE_CCACHE=ON`（Unix 的 Makefile、Ninja、Xcode 生成器默认就开）    | `OpenCVCompilerOptions.cmake` 里会 `find_host_program(ccache)`，并试编译确认可用，不可用则回退 |
| 减少模块       | `BUILD_LIST`、`BUILD_opencv_python3=OFF`、`BUILD_EXAMPLES=OFF` | 最有效，开发某一个模块时只编相关模块                                                           |
| 减少 SIMD 分派 | 开发时缩小 `CPU_DISPATCH`                                         | 每个分派文件会被多次编译（每个 ISA 一份），减少 ISA 能明显缩短时间；发布时再恢复                                |
| 预编译头       | `ENABLE_PRECOMPILED_HEADERS`                                 | 默认只在 MSVC 开启                                                                 |
| 并行度        | `cmake --build build -j <N>`                                 | 内存不足时降低 N，链接阶段与 `ts` 测试的编译很占内存                                               |
| 增量测试构建     | 只构建需要的目标：`cmake --build build --target opencv_test_imgproc`  | 不要每次 `all`                                                                   |

`ENABLE_LTO` 能提高运行速度，但会显著拖慢链接，只在发布构建里考虑。

## 构建问题排查

1.  **先看 CMake 的摘要**：配置结束时输出的「General configuration」是第一手信息（模块列表、各后端
    YES/NO、`CPU_BASELINE`）。出现了意料之外的 `NO`，就去对应的 `OpenCVFind*.cmake`
    看探测条件。
2.  **缓存问题**：改了依赖库的安装位置或升级了编译器后配置异常，先删掉构建目录里的 `CMakeCache.txt`
    或整个构建目录重新配置；很多「怪」现象都来自过期缓存。
3.  **探测日志**：构建目录里的 `CMakeFiles/CMakeOutput.log` 与 `CMakeError.log`
    记录试编译的过程与失败原因（例如某个编译选项或头文件探测失败）。
4.  **看实际命令**：Ninja 用 `ninja -v`，Makefile 用 `make VERBOSE=1`，确认真正的编译命令与
    `-m`、`-O`、`-D` 选项。
5.  **模块没有被构建**：配置输出里的「Disabled」「Unavailable」列表会说明原因（被用户关闭、缺必需依赖、平台不支持）。
6.  **运行时与构建不一致**：运行时用 `cv::getBuildInformation()` 或
    `OPENCV_DUMP_CONFIG=1`，见
    [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)。
7.  **链接或头文件找不到**：多半是用了多份 OpenCV，检查
    `OpenCV_DIR`、`LD_LIBRARY_PATH`（Windows 是 `PATH`）与安装前缀。

## Reference

  - OpenCV
    源码：`CMakeLists.txt`、`cmake/OpenCVModule.cmake`、`cmake/OpenCVCompilerOptions.cmake`、`cmake/OpenCVDownload.cmake`、`3rdparty/readme.txt`
  - OpenCV
    官方构建教程：<https://docs.opencv.org/4.x/df/d65/tutorial_table_of_content_introduction.html>
