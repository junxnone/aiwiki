-----

| Title     | OpenCV Prerequisite Tools                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:44:29Z`                                 |
| Updated @ | `2026-12-09T09:22:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1788) |

-----

# 工程工具：CMake、Git 与调试入门

深度开发 OpenCV 的日常离不开三类工具：CMake（构建）、Git（补丁管理）、gdb / lldb 与
sanitizer（调试）。本文只讲读 OpenCV 源码、提交补丁时用得上的最小集合；更细的构建流程见
[构建流程与关键选项](1793_OpenCV_Build_CMake.md)，调试 OpenCV 见 [Debug
OpenCV](0434_OpenCV_Debug.md)。路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## CMake 基础

OpenCV 用 CMake 做配置，并用一套 `ocv_`
前缀的自带函数封装（`cmake/OpenCVUtils.cmake`）。需要先懂这些概念：

| 概念          | 说明                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------ |
| 源码目录 / 构建目录 | 推荐「源码外构建」：在单独的 `build` 目录里运行 `cmake`，不污染源码                                                       |
| 生成器         | `-G Ninja`、`-G "Unix Makefiles"`、`-G "Visual Studio 17 2022"`；Ninja 增量构建更快                       |
| 缓存变量        | `-DNAME=VALUE`，写入 `CMakeCache.txt`，下次运行保留；改动后需要重新配置                                              |
| 配置类型        | `CMAKE_BUILD_TYPE=Release / Debug / RelWithDebInfo`；单配置生成器在配置时指定，多配置生成器（VS、Xcode）在构建时 `--config` |
| 目标与依赖       | `add_library` / `target_link_libraries`；OpenCV 每个模块是一个目标 `opencv_<name>`                         |
| 工具链文件       | `-DCMAKE_TOOLCHAIN_FILE=...`，用于交叉编译                                                              |

最小的配置、构建、安装流程：

``` bash
cmake -S opencv -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DBUILD_LIST=core,imgproc,ts -DBUILD_TESTS=ON -DBUILD_PERF_TESTS=ON
cmake --build build -j
cmake --install build --prefix /tmp/ocv_install
```

读 OpenCV 构建脚本时常见的函数（均在 `cmake/`
下）：`ocv_add_module`、`ocv_define_module`、`ocv_glob_module_sources`、`ocv_create_module`、`ocv_add_accuracy_tests`、`ocv_add_perf_tests`、`ocv_add_dispatched_file`。它们的含义见
[ocv\_define\_module 与 OpenCV 自带 CMake 函数](1794_OpenCV_Build_Module.md)。

## Git 工作流与 patch 管理

OpenCV 在 GitHub 上以 PR 形式接受补丁。日常工作流：

1.  fork 仓库并克隆自己的 fork，添加上游远程：`git remote add upstream
    https://github.com/opencv/opencv.git`。
2.  选基线分支：本文快照里的 `CONTRIBUTING.md` 与 PR 模板写明，所有新工作面向 `5.x`，`4.x`
    是维护模式，只收缺陷修复与小改动，不收新功能、性能优化与大改动（见 [PR 流程、代码风格与
    review 要求](1837_OpenCV_Contrib_Process.md)）。
3.  每个补丁用独立分支：`git switch -c fix-xxx upstream/<目标分支>`。
4.  小步提交，提交信息说明做了什么、为什么，关联 issue 编号。
5.  变基而不是合并：`git fetch upstream && git rebase upstream/<目标分支>`，保持线性历史。
6.  把多个修补提交整理成一个：`git rebase -i`（交互式变基，需要在自己的终端里运行）。

补丁管理的实用命令：

| 目的        | 命令                                                        |
| --------- | --------------------------------------------------------- |
| 生成补丁文件    | `git format-patch -1 HEAD`                                |
| 应用补丁      | `git am xxx.patch` 或 `git apply xxx.patch`                |
| 找回引入问题的提交 | `git bisect start; git bisect bad; git bisect good <rev>` |
| 看某行代码的来历  | `git blame -L 100,120 modules/imgproc/src/resize.cpp`     |
| 暂存当前修改    | `git stash push -m "wip"`                                 |

`git bisect` 对 OpenCV 尤其有用：性能回归或精度回归时，用 perf 测试作为判据二分，能迅速定位引入问题的提交。

## gdb、lldb 与 sanitizer 使用入门

先决条件：用带调试信息的构建（`Debug` 或 `RelWithDebInfo`），详见 [用 gdb lldb 调试 OpenCV
内部](1797_OpenCV_Build_Debug.md)。入门命令：

| 目的      | gdb                                                    | lldb                                 |
| ------- | ------------------------------------------------------ | ------------------------------------ |
| 启动      | `gdb --args ./bin/opencv_test_core --gtest_filter=...` | `lldb -- ./bin/opencv_test_core ...` |
| 断点      | `break cv::resize`                                     | `breakpoint set -n cv::resize`       |
| 运行 / 继续 | `run` / `continue`                                     | `run` / `continue`                   |
| 调用栈     | `bt`                                                   | `bt`                                 |
| 打印变量    | `print src.rows`                                       | `p src.rows`                         |
| 异常时中断   | `catch throw`                                          | `breakpoint set -E c++`              |

`catch throw` 配合 `cv::Exception` 很有用：`CV_Assert`
失败时程序会停在抛出点，调用栈直接指向出问题的调用者。也可以在代码里调用
`cv::setBreakOnError(true)`。

sanitizer 是编译器内置的运行时检查，用 `CMAKE_CXX_FLAGS` 与 `CMAKE_EXE_LINKER_FLAGS`
传入对应标志即可。OpenCV 另有一个选项
`OPENCV_ENABLE_MEMORY_SANITIZER`，用来让内部的内存分配更好地配合内存类
sanitizer（例如 `AutoBuffer` 的固定栈缓冲会被关闭，让越界更容易暴露）。常见 sanitizer 如下：

| sanitizer                         | 检查                | 编译标志                   |
| --------------------------------- | ----------------- | ---------------------- |
| AddressSanitizer（ASan）            | 越界、use-after-free | `-fsanitize=address`   |
| UndefinedBehaviorSanitizer（UBSan） | 有符号溢出、未对齐访问、空指针   | `-fsanitize=undefined` |
| ThreadSanitizer（TSan）             | 数据竞争              | `-fsanitize=thread`    |
| MemorySanitizer（MSan）             | 未初始化读取（Clang）     | `-fsanitize=memory`    |

用法与在 CI 中的位置见 [质量保障：Sanitizer、覆盖率、fuzz 与
CI](1785_OpenCV_Test_Quality.md)。TSan 与 ASan 不能同时开。

## 小结

  - CMake：会配置、会看缓存变量、知道 `ocv_` 函数在哪。
  - Git：独立分支、变基、小步提交，性能或精度回归时用 `bisect`。
  - 调试：`catch throw` 找断言来源，ASan / UBSan 抓内存与未定义行为。

## Reference

  - CMake 官方文档：<https://cmake.org/cmake/help/latest/>
  - OpenCV
    构建教程：<https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html>
  - OpenCV
    贡献指南：<https://github.com/opencv/opencv/wiki/How_to_contribute>
  - gdb 与 lldb 手册
