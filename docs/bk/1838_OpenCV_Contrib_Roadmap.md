-----

| Title     | OpenCV Contrib Roadmap                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:50:41Z`                                 |
| Updated @ | `2026-12-09T09:28:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1838) |

-----

# 社区路线：5.x 方向、跟踪上游与入门贡献点

OpenCV 在持续演进，一个 4.x 的补丁、一个 5.x
的新功能、一个已经被重构掉的模块，在项目里的命运很不同。做深度开发的人要知道**项目往哪走**、**怎么持续跟踪上游**、**从哪里开始贡献最有效**。本文基于对
4.15-dev 与 5.2-dev 两个源码快照的对照（目录结构、CMake、头文件、`CONTRIBUTING.md`），讲 5.x
的路线与重要的重构方向、阅读 release notes
与跟踪上游变化的方法、选择好的入门贡献点。注意：**路线图是上游维护者的决定**，本文只陈述从源码可以直接看到的现状与趋势，官方计划请以
OpenCV Wiki 与发布说明为准。路线见 [OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 5.x 路线与重要的重构方向

两个分支对照（本文快照）可见的**事实**：

| 方向           | 4.15-dev                                                                             | 5.2-dev                                                                                                                                                                        | 影响                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| **分支策略**     | `4.x` 维护模式，只收缺陷修复与小改动                                                                | `5.x` 是默认分支，收所有新工作（见快照中的 `CONTRIBUTING.md` 与 PR 模板）                                                                                                                            | 新功能、优化提到 5.x，见 [贡献流程：issue、PR、性能优化 PR 与许可证](1837_OpenCV_Contrib_Process.md)                              |
| **C++ 标准**   | 默认 C++11                                                                             | 默认 C++17（`OpenCVDetectCXXCompiler.cmake`）                                                                                                                                      | 5.x 可以用 `std::optional`、`string_view`、结构化绑定等，见 [C++ 惯例：标准、内联、Ptr 与错误处理](1839_OpenCV_Prerequisite_CPP.md) |
| **模块结构**     | `calib3d`、`features2d`、`gapi`、`ml` 等                                                 | 出现新的模块：`calib`（相机标定与三维重建）、`geometry`（计算几何基元）、`features`（特征框架）、`stereo`（立体深度）、`ptcloud`（点云与网格的高层操作）；快照里没有 `gapi`、`ml` 目录                                                        | 原来 `calib3d` 的内容被按职责重新分层；贡献者要先确认目标代码在 5.x 里的新位置，见 [版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)          |
| **核心数据类型**   | 深度 `CV_8U` 到 `CV_16F`（0 到 7），`CV_CN_MAX` 为 512                                       | 新增 `CV_16BF`、`CV_Bool`、`CV_64U`、`CV_64S`、`CV_32U`，`CV_CN_SHIFT` 为 5，`CV_CN_MAX` 为 128；`cvdef.h` 里有 `bfloat` 类；`Mat` 的深度字段更宽                                                    | 依赖「深度只有 0 到 7」的代码要审视，见 [接口抽象：InputArray、类型系统与 MatExpr](1800_OpenCV_Core_InputArray.md)                   |
| **ABI**      | `OPENCV_ABI_COMPATIBILITY 400`，`#if OPENCV_ABI_COMPATIBILITY < 500` 里保留旧结构           | 这些条件分支被清理掉的方向                                                                                                                                                                  | 4.x 内 ABI 稳定，5.x 里可以清理，见 [API 边界、ABI 与弃用策略](1791_OpenCV_Architecture_API.md)                             |
| **DNN 引擎**   | 经典引擎（`net_impl.cpp` 等）                                                               | 新增基于**图**的引擎（`net_impl2.cpp`、`graph_*.cpp`、`onnx_importer2.cpp`、`kv_cache_manager.cpp`），`ENGINE_AUTO`、`ENGINE_OPENCV`、`ENGINE_ORT`；新的层（如 `if_layer`、`loop_layer`、`scan_layer`） | 面向 Transformer、大模型与控制流，见 [DNN 引擎架构：Net Layer Blob、新旧引擎与 importer](1830_OpenCV_DNN_Architecture.md)       |
| **文字渲染**     | `putText` 只有 Hershey 字体                                                              | `imgproc.hpp` 里出现 `FontFace` 类，`3rdparty/` 里多了 `harfbuzz`                                                                                                                      | 面向真正的 TrueType 与多语言文字渲染                                                                                  |
| **线性代数**     | 内置实现与可选 LAPACK                                                                       | `3rdparty/` 里有 `clapack`，DNN 的 GEMM 引入 `mlas`（来自 ONNX Runtime，MIT 许可证，见 `3rdparty/readme.txt`，`fast_gemm.cpp` 里使用）                                                             | GEMM 与线性代数的性能与可移植性                                                                                       |
| **HAL 与厂商库** | `hal/` 下有 `armpl`、`carotene`、`fastcv`、`ipp`、`kleidicv`、`ndsrvp`、`openvx`、`riscv-rvv` | 同样的一组（无 `openvx`）                                                                                                                                                              | 厂商加速继续沿 HAL 接口扩展，见 [HAL 函数级替换接口](1770_OpenCV_HAL_Replacement.md)                                         |
| **PR CI**    | 工作流覆盖 Linux、Windows、ARM64、OpenVINO、CUDA、macOS、iOS、Android、TIM-VX、RISC-V 等            | 同类                                                                                                                                                                             | 新代码要能在多平台、多后端通过                                                                                          |

**如何理解这些趋势**：

1.  **从「通用 CV 库」向「CV 与 AI 推理」倾斜**：DNN 的新引擎与注意力、KV cache、控制流是明显的投入方向；
2.  **模块边界的重新划分**：把过去的大模块按职责拆开，降低耦合（`geometry` 被 `imgproc` 依赖，`calib` 依赖
    `stereo`、`geometry` 等，依赖关系见
    [模块依赖与源码目录](1790_OpenCV_Architecture_Modules.md)）；
3.  **数据类型向 AI 时代靠拢**：`bfloat16`、`bool`、64 位整型，对应模型里常见的数据类型；
4.  **平台与指令集广度**：RISC-V（RVV）、LoongArch、Arm（KleidiCV、ArmPL）、Qualcomm（FastCV）持续增加，见
    [跨平台构建：ARM、Android、iOS、WebAssembly 与
    RISC-V](1796_OpenCV_Build_Platform.md)；
5.  **现代 C++ 与清理历史包袱**：C++17、C API 的进一步收缩、旧模块的迁移。

**对贡献者的含义**：针对 4.x 提交新功能会被要求改到 5.x；5.x 上做大改动前先在 issue 里与维护者沟通方向；移植一个 4.x
的补丁到 5.x 时，先看目标文件在 5.x 里是否已搬家或被重写。

## 阅读 release notes 与跟踪上游变化

**信息来源**（由近到远、由粗到细）：

| 来源                                                                               | 用法                                                                                                           |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **GitHub Releases / ChangeLog**（`opencv/opencv` 的 Releases 页面与 Wiki 的 ChangeLog） | 每个版本的变更摘要：新特性、重要缺陷修复、不兼容变化；升级前必读                                                                             |
| **Wiki：Branches、ChangeLog**                                                      | 分支与发布策略、历史变更                                                                                                 |
| **提交历史**（`git log` 与 `git log -S/-G`、`git blame`）                                | 找一个具体行为变更的出处与原因，PR 描述里通常有背景                                                                                  |
| **PR 与 issue**                                                                   | 重要变化都有对应 PR，讨论里有设计取舍；用 `gh pr list`、GitHub 搜索                                                                |
| **`doc/tutorials/introduction/transition_guide`**                                | 从 2.4 迁移到 3.0 的指南（Algorithm 接口、`get/set` 被移除、`highgui` 拆分、CUDA 与 OpenCL API 的变化等），理解历史上的不兼容类型很有帮助            |
| **`opencv_zoo` 与 `opencv_extra`**                                                | 模型与测试数据的变化                                                                                                   |
| **论坛** `forum.opencv.org`                                                        | 使用层面的变化与问答                                                                                                   |
| **源码里的弃用标记**                                                                     | `CV_DEPRECATED`、`#if OPENCV_ABI_COMPATIBILITY < 500` 块，见 [API 边界、ABI 与弃用策略](1791_OpenCV_Architecture_API.md) |

**跟踪的方法**：

1.  **订阅与过滤**：Watch 仓库的 Releases；对关心的模块用 GitHub 的路径过滤看 PR（如
    `path:modules/imgproc`）；
2.  **本地对比两个版本**：`git diff 4.10.0..4.11.0 --stat -- modules/dnn`，或用 `git
    log --oneline 4.10.0..4.11.0 -- modules/imgproc/src/resize.cpp`
    看某个算子的变化；
3.  **构建信息核对**：升级后比较 `cv::getBuildInformation()` 的输出，看后端、默认选项有没有变（见
    [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)）；
4.  **回归测试**：用自己的业务数据与基准（精度与性能）在升级前后各跑一遍，用 `summary.py` 对比 perf 结果，见
    [性能分析方法](1805_OpenCV_Profile_Method.md)；
5.  **关注默认值变化**：比如默认后端、默认线程数、默认边界模式、算法的默认参数，这类改动最容易悄悄改变结果；
6.  **读头文件里的版本注记**：Doxygen 注释里常有「since 4.x」「changed in 5.x」的记录。

**解读 release notes
的注意点**：区分「新增」「改进」「修复」「不兼容」；「不兼容」要逐条核对自己的代码；性能「提升」的前提（平台与输入）要核对；「实验性」功能不要用于生产。

## 选择好的入门贡献点

适合第一次贡献的点，按**风险由低到高**排列：

| 类型                   | 具体做法                                                                                                                                                                                                                        | 为什么好                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **文档与教程**            | 修正 API 注释里的错误与缺失（参数说明、`@sa`、公式），补全示例，修复教程里失效的链接，见 [文档开发：Doxygen 注释规范与教程示例编写](1836_OpenCV_Doc_Writing.md)                                                                                                                    | 不改行为，review 快，是熟悉流程的好起点                                                        |
| **测试**               | 给缺少测试的算子补精度测试、边界情形测试（空输入、1 像素宽、非连续 `Mat`、非常见深度）；给 perf 测试补常见尺寸，见 [精度测试写法](1782_OpenCV_Test_Accuracy.md)、[性能测试写法](1783_OpenCV_PerfTest_Writing.md)                                                                           | 提升质量，也让你读懂算子的契约                                                                |
| **缺陷修复（小）**          | 从 issue 里找有**明确复现**且范围小的缺陷（崩溃、断言错误、越界），按 [提交 issue 与最小复现](1837_OpenCV_Contrib_Process.md) 的方式确认后修复，补回归测试                                                                                                                    | 价值高、范围可控；注意目标分支：`4.x` 收缺陷修复，新工作在 `5.x`                                         |
| **错误信息与参数校验**        | 把含糊的断言改成带上下文的 `CV_Check*`、`CV_Error_`，见 [C++ 惯例：标准、内联、Ptr 与错误处理](1839_OpenCV_Prerequisite_CPP.md)                                                                                                                           | 改善用户体验，风险低                                                                     |
| **构建与平台问题**          | 修复在某个编译器、平台或 CMake 版本下的编译告警与失败；补缺的构建选项说明，见 [CMake 构建：流程、选项、依赖与排查](1793_OpenCV_Build_CMake.md)                                                                                                                               | 需要环境，但 review 往往很快                                                             |
| **绑定与类型存根**          | 给漏掉的 API 加 `CV_EXPORTS_W` 标记、修正存根类型，见 [Python 绑定开发：暴露新 API、GIL 与引用语义、类型存根](1834_OpenCV_Binding_PythonDev.md)                                                                                                                | 影响面广，改动小                                                                       |
| **性能优化（HAL 与 SIMD）** | 为一个热点算子补齐某个 ISA 的 SIMD 版本，或把标量循环改成 Universal Intrinsics，见 [从标量到 SIMD 的算子改写](1764_OpenCV_SIMD_Practice.md)；注意性能优化属于「新工作」，按模板应提交到 `5.x`                                                                                       | 价值高，但要有数据与多平台验证，见 [贡献流程：issue、PR、性能优化 PR 与许可证](1837_OpenCV_Contrib_Process.md) |
| **DNN 算子与 importer** | 新增一个 ONNX 算子的解析，或让某个层支持更多属性，见 [DNN 层开发：ONNX 算子、新增层、融合、卷积优化与动态形状](1831_OpenCV_DNN_Layer.md)                                                                                                                                  | 需求多（用户经常因为缺算子来提 issue），测试清晰                                                    |
| **后端与新平台**           | 新 HAL 实现、新的视频或相机后端、新的 DNN 后端，见 [HAL 函数级替换接口](1770_OpenCV_HAL_Replacement.md)、[videoio 后端：选择、优先级、插件与新增后端](1822_OpenCV_VideoIO_Backend.md)、[DNN 后端接入：OpenCV CPU OpenCL CUDA、OpenVINO 子图与 INT8 量化](1832_OpenCV_DNN_Backend.md) | 工作量大，要与维护者提前沟通                                                                 |

**选题的方法**：

1.  **从自己的使用痛点出发**：你遇到的问题往往也是别人的问题，最容易持续投入；
2.  **读 issue 与 PR
    列表**：看哪些问题有人反复提、却没人修；用标签筛选（标签名随仓库配置，如缺陷、功能、文档等，以仓库实际标签为准）；
3.  **先沟通再动手**：在 issue 里留言说明想做，避免与他人重复，也能得到维护者对方案的早期反馈；
4.  **小步快跑**：第一个 PR 选**能在几天内合并**的，熟悉 CI、review 与测试的节奏，再做大的；
5.  **读同类代码**：照现有算子的写法与测试风格，不要创造新风格；
6.  **保持耐心**：review 周期可能是几天到几周，按反馈迭代；
7.  **遵守政策**：许可证、AI 工具使用说明、分支规则，见 [贡献流程：issue、PR、性能优化 PR
    与许可证](1837_OpenCV_Contrib_Process.md)。

## Reference

  - OpenCV 源码快照：`modules/*/CMakeLists.txt`（4.15-dev 与
    5.2-dev）、`CONTRIBUTING.md`、`cmake/OpenCVDetectCXXCompiler.cmake`、`modules/core/include/opencv2/core/hal/interface.h`、`cvdef.h`、`3rdparty/readme.txt`、`doc/tutorials/introduction/transition_guide/`
  - OpenCV
    Wiki（Branches、ChangeLog、How\_to\_contribute）：<https://github.com/opencv/opencv/wiki>；Releases：<https://github.com/opencv/opencv/releases>
