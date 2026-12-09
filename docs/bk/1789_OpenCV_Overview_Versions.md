-----

| Title     | OpenCV Overview Versions                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:44:36Z`                                 |
| Updated @ | `2026-12-09T09:23:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1789) |

-----

# 版本演进与仓库分工

做 OpenCV 深度开发，第一件事是搞清楚「在哪个分支上开发」和「代码在哪个仓库里」。本文梳理 3.x、4.x、5.x
的演进与主要不兼容变化，以及
opencv、opencv\_contrib、opencv\_extra 三个仓库的分工。本文的源码观察基于
4.15-dev（`4.x` 分支）与 5.2-dev（`5.x` 分支）的快照。路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 版本演进

| 版本  | 主要变化                                                                                                                                           | 对开发者的影响                           |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| 2.x | C 与 C++ 双接口并存（`IplImage`、`CvMat` 与 `cv::Mat`），模块数量较少                                                                                           | 老代码里大量 C API                      |
| 3.x | 引入 opencv\_contrib 拆分实验性模块、T-API（`UMat` 透明 OpenCL）、HAL 与 Universal Intrinsics 雏形、`parallel_for_` 多后端                                           | 现在讲的大部分优化框架都是 3.x 时期搭好的           |
| 4.x | 最低 C++11；C API 大部分被移除（`core` 里仍保留少量 `core_c.h`、`types_c.h`）；DNN 成为核心模块并持续扩展；G-API 加入；CPU 分派扩展到 AVX-512、NEON、VSX、RVV 等；主线持续演进至今（本文快照为 4.15-dev） | 公共头文件的 C++11 约束；`cv::dnn` 的新旧引擎并存 |
| 5.x | 默认 C++17；模块拆分与重组；核心数据类型扩充；新 DNN 引擎成为重点（本文快照为 5.2-dev）                                                                                          | 新功能多面向 5.x；4.x 以维护与兼容为主           |

表中 4.x、5.x 的信息来自源码快照；版本发布日期、各小版本的具体变更请以官方 release notes 为准，见 [阅读 release
notes 与跟踪上游变化](1838_OpenCV_Contrib_Roadmap.md)。

### 4.x 与 5.x 的差别（从源码可以直接看到的）

下面这些是在两个分支的源码里对照得到的事实，不是发布说明的转述：

1.  **C++ 标准**：4.x 的 `OpenCVDetectCXXCompiler.cmake` 默认
    `CMAKE_CXX_STANDARD 11`，低于 11 直接报错；5.x 默认 17，见 [C++ 惯例：标准、内联、Ptr
    与错误处理](1839_OpenCV_Prerequisite_CPP.md)。
2.  **数据类型**：4.x 的深度（depth）有 `CV_8U` 到 `CV_16F`（0 到 7），通道数上限 `CV_CN_MAX`
    为 512；5.x 在 `hal/interface.h` 里新增
    `CV_16BF`、`CV_Bool`、`CV_64U`、`CV_64S`、`CV_32U` 等深度，`CV_CN_MAX`
    缩小为 128。这意味着依赖「`depth` 只有 0 到 7」假设的老代码，在 5.x 上需要重新审视，见 [类型系统：depth
    channels 与 CV\_MAKETYPE](1800_OpenCV_Core_InputArray.md)。
3.  **模块组织**：4.x 的 `modules/` 下有 `calib3d`、`features2d`、`gapi`、`ml`
    等；5.x 快照里出现了 `calib`、`geometry`、`features`、`stereo`、`ptcloud`
    等新模块，`features2d` 对应成 `features`，`calib3d` 对应拆成了
    `calib`、`geometry`、`stereo`
    等模块（本文只检出了这些模块的构建脚本与部分源码，拆分的具体边界请以所用分支为准），快照里没有
    `gapi` 与 `ml` 目录。具体归属以所用分支的源码为准。
4.  **DNN 引擎**：5.x 的 `dnn/src` 里出现了成组的
    `graph_fusion_*.cpp`、`graph_const_fold.cpp`、`kv_cache_manager.cpp`
    等，以及 `ENGINE_AUTO` / `ENGINE_OPENCV` / `ENGINE_ORT` 等引擎选项（见
    `dnn.hpp`）；4.x 的 `dnn/src` 则是
    `net_impl*.cpp`、`legacy_backend.cpp`、`halide_scheduler.cpp`
    等结构，见 [新旧引擎的差异与切换](1830_OpenCV_DNN_Architecture.md)。

### 常见的不兼容类型

  - **移除或迁移**：C API 的函数与类型、过时的常量名（`CV_` 前缀的旧常量改成 `cv::` 枚举）、被移出主仓库的模块。
  - **行为改变**：默认参数、舍入规则、返回值类型。这类变化最容易引入隐蔽 bug，要读 release notes。
  - **ABI 变化**：小版本之间保持 ABI 兼容的承诺，见 [ABI
    兼容、命名空间与弃用策略](1791_OpenCV_Architecture_API.md)。

## 三个仓库的分工

| 仓库                      | 内容                                                            | 什么时候需要                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `opencv/opencv`         | 主仓库：稳定、通用的核心模块（core、imgproc、dnn 等），3rdparty，构建脚本，文档与示例        | 所有开发                                                                                                                                         |
| `opencv/opencv_contrib` | 额外模块：实验性或依赖较重的功能（`cudev`、`cudaarithm`、`aruco` 等 CUDA 与扩展算法模块） | 要用 CUDA 模块、扩展特征等；构建时通过 `OPENCV_EXTRA_MODULES_PATH` 指向它的 `modules` 目录，见 [模块选择 BUILD\_LIST 与 opencv\_contrib 外置模块](1793_OpenCV_Build_CMake.md) |
| `opencv/opencv_extra`   | 测试数据：图像、视频、DNN 模型、测试用的 yaml                                   | 运行精度测试和 DNN 测试，设置环境变量 `OPENCV_TEST_DATA_PATH` 指向它的 `testdata` 目录，见 [OpenCV 测试体系总览](1780_OpenCV_Test_Overview.md)                             |

要点：

1.  新算法的落脚点：先判断它是否通用且稳定、是否需要新依赖。需要大依赖或还在实验的，先放 contrib；成熟后再迁到主仓库。
2.  `opencv_contrib` 的模块和主仓库的模块在构建系统里是同一套，写法一样，见 [新增一个模块的完整流程与外部 contrib
    模块](1794_OpenCV_Build_Module.md)。
3.  `opencv_extra` 不会参与编译；缺少它时，依赖测试数据的用例会被跳过或报找不到文件。

## 分支策略（开发时的选择）

  - 本文快照里的 `CONTRIBUTING.md` 与 PR 模板写明：**所有新工作都提交到 `5.x`（默认分支）**；`4.x`
    处于**维护模式**，只接受缺陷修复与其他小改动，**不接受新功能、性能优化与大改动**（分支策略的完整说明见 OpenCV
    Wiki 的 Branches 页面）；
  - 同一个缺陷修复若需要进入 4.x，通常按维护者的指示另开面向 4.x 的 PR 或由维护者合并，不要自行把一个补丁同时塞进两个分支；
  - 具体以 PR 模板、维护者在评论里的要求为准，见 [PR 流程、代码风格与 review
    要求](1837_OpenCV_Contrib_Process.md) 与 [5.x
    路线与重要的重构方向](1838_OpenCV_Contrib_Roadmap.md)。

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/version.hpp`、`cmake/OpenCVDetectCXXCompiler.cmake`、`modules/core/include/opencv2/core/hal/interface.h`
  - OpenCV Wiki：<https://github.com/opencv/opencv/wiki>（ChangeLog 与 How
    to contribute）
  - 仓库：<https://github.com/opencv/opencv>、<https://github.com/opencv/opencv_contrib>、<https://github.com/opencv/opencv_extra>
