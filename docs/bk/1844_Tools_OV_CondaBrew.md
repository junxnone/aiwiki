-----

| Title     | Tools OV CondaBrew                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:43Z`                                 |
| Updated @ | `2026-12-09T09:41:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1844) |

-----

# conda 与 brew 安装

除了 `pip install openvino`，OpenVINO 还能通过 conda-forge 和 Homebrew
安装。它们适合已经用 conda 管理科学计算环境、或在 macOS 上开发的用户。基础安装流程见
[安装与环境配置](0933_Tools_OV_Install.md)。

## 选哪种安装方式

| 方式              | 适合场景               | 说明                          |
| --------------- | ------------------ | --------------------------- |
| pip             | Python 开发、CI       | 最常用，装的是 Python 包，已带 CPU 等插件 |
| conda-forge     | 已用 conda 管理环境      | 与其他 conda 包依赖一起解析，避免 ABI 冲突 |
| Homebrew        | macOS、部分 Linux     | 安装运行时与头文件，便于 C++ 开发         |
| 归档包 / APT / YUM | C++ 部署、无 Python 环境 | 官方发行包，见官方安装页                |

表里只比较使用场景，具体命令与包名以官方安装页的选择器为准。

## conda

``` bash
conda create -n ov python=3.11 -y
conda activate ov
conda install -c conda-forge openvino
python -c "import openvino as ov; print(ov.__version__)"
```

其中：

  - 新建独立环境是为了避免与已有的 numpy、protobuf 版本冲突。
  - `-c conda-forge` 指定频道；conda-forge 上的版本可能略晚于 PyPI，需要最新特性时请核对版本号。
  - 不要在同一个环境里混用 pip 与 conda 装 openvino，否则容易出现两份库互相覆盖。

## Homebrew

``` bash
brew install openvino
```

安装完成后，头文件与库位于 Homebrew 的 prefix 下（Apple 芯片通常是 `/opt/homebrew`，Intel Mac
与 Linux 不同），编译 C++ 工程时用 CMake 的 `find_package(OpenVINO)` 即可，见 C 与 C++
工程搭建。

## 验证

``` python
import openvino as ov
core = ov.Core()
print(core.available_devices)
```

在没有 Intel GPU / NPU 的机器上只会看到 `CPU`，这是正常现象；Apple 芯片和 ARM
平台的支持情况见官方文档的系统要求。

## Reference

  - [OpenVINO
    安装选择器](https://docs.openvino.ai/2025/get-started/install-openvino.html)
  - [conda-forge openvino
    feedstock](https://github.com/conda-forge/openvino-feedstock)
