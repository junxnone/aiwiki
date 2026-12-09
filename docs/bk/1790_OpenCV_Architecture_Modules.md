-----

| Title     | OpenCV Architecture Modules                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:44:44Z`                                 |
| Updated @ | `2026-12-09T09:23:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1790) |

-----

# 模块依赖与源码目录

读 OpenCV 源码要先有一张地图：有哪些模块、谁依赖谁、一个模块的目录里文件各放哪里、应该按什么顺序读。本文基于 4.15-dev
源码，并标出 5.2-dev 的差异。路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 模块与依赖

每个模块在 `modules/<name>/CMakeLists.txt` 里用 `ocv_add_module(...)` 或
`ocv_define_module(...)` 声明名字、依赖和可选依赖，对应一个构建目标 `opencv_<name>`。例如（来自源码）：

``` cmake
ocv_add_module(dnn opencv_core opencv_imgproc WRAP python java objc js)
ocv_add_module(imgcodecs opencv_imgproc WRAP java objc python)
ocv_add_module(videoio opencv_imgproc opencv_imgcodecs WRAP java objc python)
ocv_add_module(highgui opencv_imgproc OPTIONAL opencv_imgcodecs opencv_videoio WRAP python)
```

写法含义：

| 部分                      | 含义                                                                     |
| ----------------------- | ---------------------------------------------------------------------- |
| `opencv_xxx`            | 必需依赖，缺了该模块就不会被构建                                                       |
| `OPTIONAL opencv_xxx`   | 可选依赖，缺了也能构建，代码里按 `HAVE_OPENCV_XXX` 宏判断                                 |
| `WRAP python java ...`  | 要生成哪些语言的绑定，见 [Python 绑定的整体架构与生成流程 gen2](1833_OpenCV_Binding_Python.md) |
| `INTERNAL` / `BINDINGS` | 内部模块（如 `ts`）与绑定生成模块（`java`、`js`、`objc`）                                |

主要模块（4.x）：

| 模块                                                             | 作用                                                   | 依赖要点                                   |
| -------------------------------------------------------------- | ---------------------------------------------------- | -------------------------------------- |
| `core`                                                         | 数据结构（`Mat`、`UMat`）、基础运算、并行框架、SIMD、OpenCL / CUDA 基础设施 | 不依赖其他模块，是所有模块的根                        |
| `imgproc`                                                      | 滤波、几何变换、颜色、形态学、形状分析                                  | core                                   |
| `imgcodecs`                                                    | 图像读写                                                 | imgproc                                |
| `videoio`                                                      | 视频与相机                                                | imgproc、imgcodecs                      |
| `highgui`                                                      | 窗口与交互                                                | imgproc；可选 imgcodecs、videoio           |
| `features2d`、`calib3d`、`video`、`objdetect`、`photo`、`stitching` | 特征、标定与三维、光流与跟踪、检测、计算摄影、拼接                            | 依赖 core、imgproc，部分依赖 flann、calib3d     |
| `dnn`                                                          | 深度学习推理引擎                                             | core、imgproc                           |
| `gapi`                                                         | 图执行框架                                                | core、imgproc                           |
| `ts`                                                           | 测试框架（内部）                                             | core、imgproc、imgcodecs、videoio、highgui |
| `world`                                                        | 把多个模块链接成一个库的聚合模块                                     | 构建选项 `BUILD_opencv_world`              |

因此 `core` 在依赖图里处于最底层：改 `core` 的头文件会触发几乎全部模块重新编译，改 `core`
的接口则影响所有模块。这也是为什么 `core` 的评审最严格、`core`
里的变化要特别重视二进制与源码兼容性。

5.x 的差别：快照里 `modules/` 下出现了
`calib`、`geometry`、`features`、`stereo`、`ptcloud` 等，依赖关系也随之变化（如
`imgproc` 依赖 `geometry`）；详见
[版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

## 源码目录结构

仓库顶层（4.x）：

| 目录                 | 内容                                                                                                                                                       |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `modules/`         | 所有模块的源码                                                                                                                                                  |
| `cmake/`           | 构建脚本：探测依赖、编译选项、模块系统、分派逻辑                                                                                                                                 |
| `3rdparty/`        | 内置第三方库：libjpeg-turbo、libpng、libwebp、zlib、ffmpeg 包装、ippicv、tbb、protobuf、openexr 等                                                                         |
| `hal/`             | 各厂商硬件加速库的 HAL 实现，快照里有 `ipp`、`carotene`、`kleidicv`、`armpl`、`fastcv`、`ndsrvp`、`riscv-rvv`（4.x 还有 `openvx`），见 [HAL 函数级替换接口](1770_OpenCV_HAL_Replacement.md) |
| `platforms/`       | 各平台构建脚本：`android`、`ios`、`js`、`linux`、`osx`、`winrt` 等                                                                                                     |
| `doc/`             | Doxygen 配置与教程文档                                                                                                                                          |
| `samples/`、`apps/` | 示例程序与工具（本文快照未检出）                                                                                                                                         |

一个模块目录（以 `imgproc` 为例）：

| 子目录                                                     | 作用                                                                     |
| ------------------------------------------------------- | ---------------------------------------------------------------------- |
| `include/opencv2/<mod>.hpp`、`include/opencv2/<mod>/...` | 公共头文件，安装给用户                                                            |
| `src/`                                                  | 实现文件，`precomp.hpp` 是预编译头；SIMD 相关的 `*.simd.hpp` 与 `*.dispatch.cpp` 也在这里 |
| `test/`                                                 | 精度测试（`test_*.cpp`）                                                     |
| `perf/`                                                 | 性能测试（`perf_*.cpp`）                                                     |
| `misc/`                                                 | 各语言绑定的辅助代码（`python`、`java`、`js`、`objc`）                                |
| `CMakeLists.txt`                                        | 模块声明与 SIMD 分派文件登记（`ocv_add_dispatched_file`）                           |

模块目录规范的细节见 [模块目录规范 include src test perf misc 与 opencv\_
前缀](1794_OpenCV_Build_Module.md)。

## 阅读源码的建议顺序

1.  **`core` 的公共头文件**：`cvdef.h`、`base.hpp`、`types.hpp`、`mat.hpp`，理解类型系统与
    `Mat`，见 [Mat 头与数据分离](1799_OpenCV_Core_Mat.md)。
2.  **`core` 的基础设施**：`parallel.cpp`、`system.cpp`（CPU
    特性与配置）、`alloc.cpp`，对应 [parallel\_for\_
    的实现](1766_OpenCV_ParallelFor_Framework.md) 与 [CPU
    特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)。
3.  **一个简单算子的全链路**：选 `imgproc` 里的 `boxFilter` 或 `resize`，从公共声明读到
    `*.dispatch.cpp`、`*.simd.hpp`，再看 `test/` 与 `perf/` 里怎样测试它。
4.  **一个后端的接入**：OpenCL（`imgproc/src/opencl/*.cl`）或
    HAL（`hal_replacement.hpp`），见 [算子如何走到
    OpenCL](1774_OpenCV_OpenCL_Dispatch.md)、[HAL
    函数级替换接口](1770_OpenCV_HAL_Replacement.md)。
5.  **专题模块**：`dnn`、`calib3d`、`videoio` 等按需阅读。

## 找代码的方法

  - 从公共 API 出发：在 `include/` 里找函数声明，再在 `src/` 里 `grep` 它的名字；注意同名函数可能有
    `cv::` 公共版本与 `cv::hal::` 版本。
  - 从测试出发：精度测试与性能测试（`test_*.cpp`、`perf_*.cpp`）展示了算子的典型输入输出，是最好的用法文档。
  - 从构建出发：`CMakeLists.txt` 里的 `ocv_add_dispatched_file(...)` 列出了哪些文件有多
    ISA 版本。

## Reference

  - OpenCV 源码：`modules/*/CMakeLists.txt`、`cmake/OpenCVModule.cmake`
  - OpenCV Wiki：How to build, OpenCV Modules
