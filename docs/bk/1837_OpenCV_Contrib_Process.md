-----

| Title     | OpenCV Contrib Process                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:50:34Z`                                 |
| Updated @ | `2026-12-09T09:28:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1837) |

-----

# 贡献流程：issue、PR、性能优化 PR 与许可证

读懂源码之后，下一步是把改动贡献回上游。OpenCV 的贡献流程有明确的约定：提什么样的 issue、PR 怎样组织、性能类 PR
要附什么数据、许可证怎么处理。本文综合 4.15-dev 源码快照里的
`CONTRIBUTING.md`、`README.md`、PR
模板（`.github/PULL_REQUEST_TEMPLATE.md`）、issue
模板（`.github/ISSUE_TEMPLATE/`）、CI 配置（`.github/workflows/`）与
`LICENSE`；更详细的规则在 OpenCV Wiki 的
How\_to\_contribute、Coding\_Style\_Guide、Branches 页面，**以那些页面与最新版的
`CONTRIBUTING.md` 为准**。路线见 [OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 提交 issue 与最小复现

**issue
模板**（`.github/ISSUE_TEMPLATE/`）有三种：`bug_report.yml`（缺陷）、`feature_request.yml`（功能请求）、`documentation.yml`（文档问题）（外加
`config.yml`，是 issue 模板选择页的配置文件）。缺陷报告模板（文件头）要求先看 FAQ、搜索已有的与历史的 issue
确认没有重复，然后填写：

| 栏目                         | 内容                                                                      |
| -------------------------- | ----------------------------------------------------------------------- |
| System Information         | OpenCV 版本（Python 用户要给出 `cv2.__version__` 与构建信息）、操作系统与平台、编译器与版本、其他相关的库版本 |
| Detailed description       | 期望行为与实际行为，**错误信息原文**                                                    |
| Steps to reproduce         | **最小复现**：能独立运行的最短代码，包括输入数据                                              |
| Issue submission checklist | 已读 FAQ、已搜索重复                                                            |

**写好最小复现**：

1.  **最小化**：删到只剩触发问题所需的几行，去掉无关的预处理、网络、GUI；
2.  **自包含**：不依赖本地私有文件；图像用 `np.zeros`、`np.random`
    生成，或附上很小的文件，或指向公开的测试数据（`opencv_extra`）；
3.  **环境信息完整**：`cv2.getBuildInformation()` 的输出（见
    [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)）能一次回答「用了哪个后端、哪种
    ISA、是否开了 IPP、OpenCL」的大半问题；崩溃要给调用栈（见 [用 gdb 与 lldb 调试 OpenCV
    内部](1797_OpenCV_Build_Debug.md)）；
4.  **对比参照**：说明预期结果的依据（别的库的输出、数学上的正确值、旧版本的行为）；回归问题尽量给出**首个出问题的版本**（`git
    bisect`，见 [工程工具：CMake、Git
    与调试入门](1788_OpenCV_Prerequisite_Tools.md)）；
5.  **一个 issue 一个问题**；
6.  **使用问题**不要发在 issue，去官方论坛（README 里列出的 forum.opencv.org）；
7.  性能问题给出**测量方法与数据**，见 [性能分析方法](1805_OpenCV_Profile_Method.md)；
8.  配套材料：模型文件的问题附上（或给出可下载的）小模型；跨平台问题说明在哪个平台复现与不复现。

## PR 流程 代码风格 与 review 要求

### 分支

`CONTRIBUTING.md` 与 PR 模板（本文快照）写明：**所有新工作进入 `5.x`（默认分支）；`4.x`
处于维护模式，只接受缺陷修复与其他小改动，不接受新功能、性能优化与大改动**（完整策略见 Wiki
的 Branches 页）。这决定了你的 PR 要选的目标分支，见
[版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

### 基本流程

1.  **fork 与克隆**，从目标分支创建**专用的特性分支**（不要在 `5.x` 上直接改）；
2.  **开发**：遵循
    [代码风格](https://github.com/opencv/opencv/wiki/Coding_Style_Guide)，并参考本路线里的各章（C++
    惯例见 [C++ 惯例：标准、内联、Ptr 与错误处理](1839_OpenCV_Prerequisite_CPP.md)）；
3.  **本地验证**：构建（至少相关模块，见 [CMake
    构建：流程、选项、依赖与排查](1793_OpenCV_Build_CMake.md)）、跑相关的精度测试与性能测试（见
    [OpenCV 测试体系总览](1780_OpenCV_Test_Overview.md)）、跑 sanitizer（见
    [质量保障：Sanitizer、覆盖率、fuzz 与
    CI](1785_OpenCV_Test_Quality.md)）；
4.  **整理提交**：README 的摘要写明「Clean up "oops" commits before
    submitting」，即**提交前把「修一下」「再修」之类的杂乱提交合并**（`git rebase
    -i`），提交信息说明做了什么与为什么，一个 PR 解决一个问题（「One pull request per
    issue」）；
5.  **开 PR**：描述里**保留 PR 模板的检查清单**（模板明确要求「Keep the checklist below ... Do
    not drop, reword or reorder its items, and tick a box only when the
    statement is true」），只在为真时勾选；
6.  **CI**：工作流（`.github/workflows/PR-4.x.yaml` 等）在 PR
    上自动触发，覆盖多个平台与配置，快照里可见的有：Linux（含
    no-HAL 与 Alpine）、Windows、Ubuntu ARM64（含 Debug）、Ubuntu 带
    OpenVINO、Ubuntu 带 CUDA、macOS（ARM64 与 x64，含 Vulkan）、iOS、Android
    SDK、TIM-VX、文档构建、Linux RISC-V（Clang）等，具体的作业在独立的
    `opencv/ci-gha-workflow` 仓库里定义；**CI
    失败要看日志**，区分是你的改动、平台特有问题，还是已有的不稳定测试（flaky）；
7.  **review**：维护者会评论，按要求修改后继续推送（追加提交或整理后强制推送，按评审者习惯）；回复每一条评论，不同意就说明理由；review
    经常关心：兼容性（API 与 ABI，见 [API 边界、ABI
    与弃用策略](1791_OpenCV_Architecture_API.md)）、测试是否充分、性能数据、对其他后端的影响、代码风格；
8.  **合并**：由有权限的维护者合并，必要时会 squash 或 rebase。

### PR 模板检查清单（来自快照里的模板）

| 项                                        | 含义                                                                                                                                                                 |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 同意在 Apache 2 许可证下贡献                      | 见下文                                                                                                                                                                |
| 补丁不基于 GPL 或其他与 OpenCV 不兼容的许可证下的代码        | 不能从 GPL 项目复制代码；引入第三方代码要说明来源与许可证                                                                                                                                    |
| 提交到正确的分支                                 | 新工作到 `5.x`，`4.x` 只收缺陷修复                                                                                                                                            |
| 有对原始缺陷报告与相关工作的引用                         | PR 描述里写 issue 编号（`Fixes #1234`）与相关 PR                                                                                                                              |
| 有精度测试、性能测试，以及 `opencv_extra` 中的测试数据（如适用） | 补丁需要的 `opencv_extra` 改动要**用相同的分支名**提 PR，CI 会成对检出                                                                                                                   |
| 功能有文档，示例代码能随项目的 CMake 构建                 | 见 [文档开发：Doxygen 注释规范与教程示例编写](1836_OpenCV_Doc_Writing.md)                                                                                                           |
| 「Agent details」小节                        | 如果用 AI 工具写或改写了补丁或描述，要在此说明并附上自己的评述；`CONTRIBUTING.md` 要求先读 `AI_POLICY.md`，在仓库里工作的 agent 必须遵守 `AGENTS.md`；模板里还说明自动化 agent 的特别流程（在 PR 标题末尾加指定标记）。这是本快照里新增的规则，请以最新的文件为准 |

### 代码风格要点

以 Wiki 的 Coding\_Style\_Guide 为准，下面是常见的几条（需对照 Wiki 核对）：

  - 缩进用 4 个空格，不用 Tab；大括号换行风格与现有代码一致；
  - 命名：函数与变量驼峰（`getOptimalDFTSize`）、类首字母大写、宏全大写、成员变量无统一前缀（看周围）；
  - 公共 API 用 `CV_EXPORTS`、`InputArray`、`OutputArray` 的约定，见
    [接口抽象：InputArray、类型系统与
    MatExpr](1800_OpenCV_Core_InputArray.md)；
  - 头文件的包含顺序、不要在公共头文件里引入不必要的重头文件；
  - 不加无谓的格式化改动（一个 PR 里夹带整文件重排会让 review 无法进行）；
  - 新文件带许可证头，沿用同目录文件的写法。

## 提交性能优化 PR 的规范 数据与测试要求

性能 PR 是最容易被「无数据」卡住的一类。除了上面的通用要求，建议准备：

**1. 数据**（见 [性能分析方法](1805_OpenCV_Profile_Method.md) 的完整方法）：

| 内容 | 要求                                                                                                                                                                     |
| -- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 环境 | CPU 型号与频率策略、核数、操作系统、编译器与选项、构建类型（Release）、`CPU_BASELINE` 与 `CPU_DISPATCH`、是否开启 IPP 与 OpenCL                                                                             |
| 基准 | **改动前后**对比，用 OpenCV 自带的 perf 测试（`opencv_perf_<module>`，见 [性能测试写法](1783_OpenCV_PerfTest_Writing.md)），输出 XML 并用 `modules/ts/misc/summary.py` 生成对比表；没有现成用例就**新增 perf 测试** |
| 规模 | 多个尺寸与类型，包含小图与大图、单线程与多线程；报告**加速比的范围**而非挑最好的一个数                                                                                                                          |
| 解释 | 为什么快了：减少指令数、更好的访存、向量化宽度等，用 `perf stat` 或 VTune 的指标佐证，见 [性能分析工具](1804_OpenCV_Profile_Tools.md)                                                                          |
| 退化 | 在其他 ISA、其他平台、小输入上是否变慢，诚实报告                                                                                                                                             |

**2. 正确性**：

  - **不能改变结果**：位精确算子要求输出完全一致，其他算子在已有精度测试的容差内，见 [数值与精度：浮点、定点、饱和与
    bit-exact](1787_OpenCV_Prerequisite_Numeric.md)；
  - 多 ISA 一致性：在不同 `CPU_DISPATCH` 与 `OPENCV_CPU_DISABLE` 组合下跑测试，见 [多 ISA
    一致性验证](1765_OpenCV_SIMD_Verification.md)；
  - 覆盖各种输入：连续与非连续、ROI、边界尺寸（宽小于向量长度、1 像素宽）、各数据类型与通道数，见
    [精度测试写法](1782_OpenCV_Test_Accuracy.md)；
  - 多后端：对 HAL、IPP、OpenCL 路径的交互，见
    [多后端测试](1784_OpenCV_Test_MultiBackend.md)。

**3. 代码**：

  - 优先复用 Universal Intrinsics，而不是直接写某个 ISA 的 intrinsic，见 [从标量到 SIMD
    的算子改写](1764_OpenCV_SIMD_Practice.md)；用 `CV_CPU_DISPATCH`
    保证在不支持的 CPU 上回退；
  - 保持标量参考实现可用，便于对照与回退；
  - 改动范围小而集中：优化与重构分开提 PR；
  - 说明与 `4.x` 的关系：性能优化属于**新工作**，按 PR 模板的分支规则提交到 `5.x`（4.x 不收性能优化，见上文）。

**4. 沟通**：大的优化先开 issue 或在已有 issue 里讨论方案；PR 描述里放**一张对比表**与复现命令，让评审者能自己复现。

## 许可证与 CLA 相关事项

  - **许可证**：本快照的 `LICENSE` 是 **Apache License 2.0**（开头为 Apache License
    Version 2.0）；PR 模板的第一项要求勾选「I agree to contribute to the project
    under Apache 2 License」。即**提交 PR 就等于同意你的贡献以 Apache 2.0 授权**；
  - **CLA**：本快照的文件（`CONTRIBUTING.md`、PR 模板）没有出现需要单独签署 CLA 的要求，贡献的授权声明是通过
    PR 模板里的勾选完成的；如果将来政策变化，以 Wiki 与最新模板为准；
  - **第三方代码**：不能引入 GPL 等不兼容许可证的代码（模板第二项）；引入许可证兼容的第三方代码（BSD、MIT、Apache
    2.0）时，要保留其版权与许可声明，放在合适的位置（通常是 `3rdparty/` 并在 `3rdparty/readme.txt`
    里登记，见 [发行与分发：Python
    wheel、静态库与许可证](1798_OpenCV_Build_Release.md)）；
  - **专利与算法**：受专利保护的算法一般不进入主仓库；contrib 里的 `nonfree` 路径与
    `OPENCV_ENABLE_NONFREE` 是历史做法，是否接受由维护者决定；
  - **雇主的权利**：为公司工作时，确认你有权以 Apache 2.0 贡献代码，必要时先取得内部许可；
  - **版权头**：新文件沿用目录里已有文件的许可证头；不要删除别人的版权声明；
  - **AI 辅助的代码**：本快照的 PR 模板新增了「Agent details」要求（见上表），对 AI
    生成的代码，许可证与来源的责任仍在提交者。

## Reference

  - OpenCV
    源码快照：`CONTRIBUTING.md`、`README.md`、`LICENSE`、`.github/PULL_REQUEST_TEMPLATE.md`、`.github/ISSUE_TEMPLATE/`、`.github/workflows/`
  - OpenCV
    Wiki：How\_to\_contribute、Coding\_Style\_Guide、Branches：<https://github.com/opencv/opencv/wiki>
