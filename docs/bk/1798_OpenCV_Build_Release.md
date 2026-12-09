-----

| Title     | OpenCV Build Release                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:45:43Z`                                 |
| Updated @ | `2026-12-09T09:24:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1798) |

-----

# 发行与分发：Python wheel、静态库与许可证

做完一个优化或新模块，最终要变成用户能安装的包。本文讲两件事：`opencv-python` 这类 wheel
是怎么构建和分发的；以及静态库、动态库的选择与许可证合规要点。内容基于
OpenCV 主仓库的构建选项与许可证文件，并明确标出哪些来自其他仓库的约定。路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## opencv-python wheel 的构建与 manylinux

**仓库与产物**：PyPI 上的
`opencv-python`、`opencv-contrib-python`、`opencv-python-headless`、`opencv-contrib-python-headless`
不是主仓库直接产出的，而是独立仓库 `opencv/opencv-python` 用 CI 构建（该仓库把 `opencv` 与
`opencv_contrib` 作为子模块，以 `setup.py` 驱动 CMake，并把构建好的 `cv2` 扩展与动态库打进
wheel）。以下细节以该仓库的 README 与 `setup.py` 为准，不同版本可能调整。

四种包的区别：

| 包                                | contrib 模块 | GUI（`imshow` 等）                      |
| -------------------------------- | ---------- | ------------------------------------ |
| `opencv-python`                  | 否          | 是（Linux 上依赖 GTK 或 Qt 的 xcb 插件等，随包内置） |
| `opencv-contrib-python`          | 是          | 是                                    |
| `opencv-python-headless`         | 否          | 否，适合服务器与容器                           |
| `opencv-contrib-python-headless` | 是          | 否                                    |

**manylinux**：Linux 的 wheel 必须符合 `manylinux` 标准（PEP 600 等），做法是在一个旧版
glibc 的 Docker 镜像里编译，使得 wheel 能在较新的发行版上运行；然后用 `auditwheel`
检查并把依赖的外部库「修复」进 wheel（`auditwheel
repair`，把共享库拷贝进包并改写 `RPATH`）。影响：

  - 编译环境的旧编译器与旧 glibc 限制了可用的 C++ 特性与 SIMD 编译选项；OpenCV 的多 ISA
    分派设计在这里起作用：同一个二进制里包含 SSE、AVX2、AVX-512
    等多个版本，运行时选，见 [CPU
    特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)；
  - 包体积较大，因为内置了 FFmpeg、Qt 或 GTK 的运行库等；
  - 不同平台的 wheel 命名里带 `cp38-abi3` 一类标签（stable ABI），可以用于多个 Python
    版本，具体以发布的文件名为准。

**本地复现一个最小 wheel 的思路**：

1.  在主仓库用
    `-DBUILD_opencv_python3=ON`、`-DPYTHON3_EXECUTABLE`、`-DPYTHON3_NUMPY_INCLUDE_DIRS`
    等选项构建，得到 `lib/python3/cv2*.so`；
2.  用 `opencv-python` 仓库的脚本把它打成 wheel，或者直接 `PYTHONPATH` 指向构建目录的
    `lib/python3` 做开发测试；
3.  用 `python -c "import cv2; print(cv2.getBuildInformation())"`
    确认模块与后端，见
    [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)；
4.  发布前在干净的虚拟环境里 `pip install` 并运行最小测试。

开发 OpenCV 时通常不用打 wheel，而是用构建目录里的 `python_loader` 或直接设置 `PYTHONPATH`，见
[Python 绑定的整体架构与生成流程 gen2](1833_OpenCV_Binding_Python.md)。

## 静态库与动态库

| 方面   | 动态库（`BUILD_SHARED_LIBS=ON`）                                                    | 静态库（`OFF`）                     |
| ---- | ------------------------------------------------------------------------------ | ------------------------------ |
| 默认   | Android 与 Apple framework 以外默认 ON                                              | Android、Apple framework 默认 OFF |
| 体积   | 应用小，多个应用共享                                                                     | 只链接用到的部分，但多个应用重复拷贝             |
| 更新   | 替换库文件即可修复                                                                      | 需要重新链接                         |
| 链接顺序 | 简单                                                                             | 模块间有依赖，必须按顺序链接并带上 3rdparty 静态库 |
| 符号冲突 | 受 `visibility=hidden` 保护，见 [API 边界、ABI 与弃用策略](1791_OpenCV_Architecture_API.md) | 与应用里同名的第三方库（如自带的 libpng）可能冲突   |
| 许可证  | LGPL 类库动态链接的限制较松                                                               | 静态链接 LGPL 库需要额外满足              |

其他选项：

  - **`BUILD_opencv_world`**（`world`
    模块）：把所有模块合并成一个库，简化部署，但改任何模块都要重新链接大库；
  - **`OPENCV_FORCE_3RDPARTY_BUILD`** 或 `BUILD_<LIB>=ON`：把
    zlib、libpng、libjpeg-turbo 等编进去，减少对系统库的依赖，见 [CMake
    构建：流程、选项、依赖与排查](1793_OpenCV_Build_CMake.md)；
  - **plugin 机制**：videoio
    与部分后端可以以插件形式动态加载（FFmpeg、GStreamer），减小主库对依赖的硬绑定，见
    [videoio 插件机制与动态加载后端](1822_OpenCV_VideoIO_Backend.md)。

## 许可证合规

| 内容                                   | 许可证                       | 要点                                                                     |
| ------------------------------------ | ------------------------- | ---------------------------------------------------------------------- |
| OpenCV 4.5 及以后的主仓库                   | Apache License 2.0        | 允许商用与闭源集成；需要保留版权与许可声明，修改过的文件要标明改动                                      |
| OpenCV 4.4 及以前                       | BSD 3-Clause              | 类似宽松；升级到 4.5+ 时许可证变化，但对用户义务仍较轻                                         |
| `opencv_contrib`                     | 各模块不同，多数 Apache 2.0 或 BSD | 要逐模块检查，少数模块含专利算法                                                       |
| `OPENCV_ENABLE_NONFREE` 下的算法（如 SURF） | 专利或非自由                    | 默认关闭；商用前必须确认专利状态                                                       |
| `3rdparty/` 内置库                      | 各自的许可证                    | 在 `3rdparty/readme.txt` 与各库目录里有说明；FFmpeg 视编译配置为 LGPL 或 GPL，Qt 为 LGPL 等 |
| 预训练模型与测试数据（`opencv_extra`）           | 数据集与模型各有协议                | 分发模型前单独确认                                                              |

做发行前要做的事：

1.  **整理依赖清单**：用 `ldd`（Linux）、`otool -L`（macOS）、`dumpbin
    /dependents`（Windows）列出最终二进制链接的所有库；
2.  **检查 GPL / LGPL 传染**：FFmpeg 若用 GPL 配置编译，会让整个发行物受 GPL
    约束；GStreamer、GTK 的 LGPL 要求允许用户替换库，所以动态链接更安全；
3.  **附带许可证文本**：随包提供 `LICENSE`、第三方许可证清单（`3rdparty` 的说明与各库的
    LICENSE）；`opencv-python` 的 wheel 里就带了第三方许可证汇总；
4.  **专利与非自由模块**：在不需要时保持 `OPENCV_ENABLE_NONFREE=OFF`；
5.  贡献代码时的版权约定见 [许可证与 CLA 相关事项](1837_OpenCV_Contrib_Process.md)。

本文不构成法律意见，商业发行请咨询法务。

## Reference

  - OpenCV
    源码：`CMakeLists.txt`（`BUILD_SHARED_LIBS`、`OPENCV_FORCE_3RDPARTY_BUILD`、`OPENCV_ENABLE_NONFREE`）、`LICENSE`、`3rdparty/readme.txt`
  - opencv-python 仓库：<https://github.com/opencv/opencv-python>
  - PEP 600（manylinux）、auditwheel 文档
