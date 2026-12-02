-----

| Title     | Tools OV Install                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:09Z`                                |
| Updated @ | `2026-12-02T10:46:47Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/933) |

-----

# 安装与环境配置

OpenVINO 有多种安装渠道。绝大多数 Python 用户只需要一条 `pip install openvino`；要写 C++ 程序、跑
GPU / NPU，或者做容器部署，则要多装几样东西。本文按「选渠道 → 装运行时 → 装设备驱动 → 验证」的顺序整理（以 2026.5
为准，该版本 2026-11-30 发布；系统要求等细节取自官方文档源码，文档页面本身可能还标着 2026.4）。

## 先选渠道

``` mermaid
flowchart TD
    A[要用 OpenVINO 做什么] --> B{用什么语言}
    B -->|只写 Python| C[pip install openvino]
    B -->|写 C++ 或要示例代码| D{操作系统}
    B -->|大模型 LLM VLM 语音生成| G[pip install openvino-genai]
    B -->|JavaScript| H[npm install openvino-genai-node]
    D -->|Ubuntu 或 RHEL| E[APT 或 YUM 仓库]
    D -->|Windows 或 macOS| F[压缩包 archive 或 winget brew]
    A --> I[容器部署 Docker 镜像]
```

图中：从「用什么语言」出发分出五条路线，每个叶子节点就是推荐的安装命令或渠道。

  - 只写 Python：`pip` 最省事，但 PyPI 包只带 Python API。
  - 要 C/C++ 头文件、CMake 配置和示例程序：用 APT / YUM（仅 Linux）或压缩包。
  - 做生成式 AI：直接装 `openvino-genai`，它依赖并附带运行时和 tokenizers。
  - 容器：官方在 Docker Hub、Quay.io 提供镜像，裸机分发和 Docker 分发内容相同。

| 渠道                                            | API            | 系统                                                      | 附带示例  | 适合                    |
| --------------------------------------------- | -------------- | ------------------------------------------------------- | ----- | --------------------- |
| PyPI（pip）                                     | 仅 Python       | Windows / Linux / macOS（x86\_64、arm64；macOS 只支持 CPU 推理） | 否     | Python 开发、快速上手        |
| APT / YUM                                     | C/C++ 和 Python | 仅 Linux                                                 | 是     | Ubuntu / RHEL 服务器与开发机 |
| 压缩包（archive）                                  | C/C++ 和 Python | Windows / Linux / macOS                                 | 是     | 没有包管理器、需要固定版本的环境      |
| Docker 镜像                                     | 视镜像而定          | Linux，Windows 用 WSL2                                    | 视镜像而定 | 部署、CI                 |
| conda / brew / vcpkg / conan / winget / Yocto | 视渠道而定          | 视渠道而定                                                   | 视渠道而定 | 已有这类包管理体系的项目          |

表中：「附带示例」指安装包里是否带有 samples 目录；PyPI 包的示例要到 GitHub 仓库或
[Notebooks](0936_Tools_OV_Notebooks) 里找。

## Python：pip 安装（最常用）

``` bash
python -m venv openvino_env
# Windows:    openvino_env\Scripts\activate
# Linux/macOS: source openvino_env/bin/activate
python -m pip install --upgrade pip
python -m pip install openvino
python -c "from openvino import Core; print(Core().available_devices)"
```

最后一行应该打印本机可用设备，例如 `['CPU', 'GPU', 'NPU']`。只有 `['CPU']` 并不一定是错误：GPU / NPU
需要另外安装驱动（见下文）。

  - `pip install openvino` 已经包含 `ovc`（模型转换）和
    `benchmark_app`（基准测试）命令行工具，见
    [ovc](0940_Tools_OV_OVC) 和
    [benchmark\_app](0937_Tools_OV_BenchmarkApp)。
  - 独立的 `openvino-dev` 开发工具包在 2025 年起不再发布，`mo`、`pot` 等旧工具也随之消失，见 [Model
    Optimizer](0181_Tools_OV_MO) 和 [POT](0177_Tools_OV_POT)。
  - PyPI 包里带有 CMake 配置和静态库，需要时可用 `from openvino.utils import
    get_cmake_path` 取得路径。
  - 一定要用虚拟环境，避免和系统里其他版本的 Python 包冲突。

## Linux：APT 仓库

``` bash
wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
sudo gpg --output /etc/apt/trusted.gpg.d/intel.gpg --dearmor GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
echo "deb https://apt.repos.intel.com/openvino ubuntu24 main" | sudo tee /etc/apt/sources.list.d/intel-openvino.list
sudo apt update
sudo apt install openvino
```

其中：

  - `ubuntu24` 要换成自己的发行版：`ubuntu22`、`ubuntu24`、`ubuntu26`。
  - 2025.1 起仓库不再按年份分子目录，2026.0 起旧结构不可用；以前写的带 `2024`、`2025` 的源地址要改掉。
  - `apt-cache search openvino` 可以列出所有可装的包，指定版本时用 `apt install
    openvino-<版本>`。
  - RHEL 用 YUM 仓库，步骤类似。

## 生成式 AI：openvino-genai

``` bash
python -m pip install openvino-genai      # Python
npm install openvino-genai-node           # Node.js，会自动装版本匹配的 openvino-node
```

GenAI 的压缩包同样包含运行时和
[tokenizers](https://docs.openvino.ai/2026/openvino-workflow-generative/ov-tokenizers.html)。详见
[OpenVINO GenAI](0946_Tools_OV_GenAI)。

## 设备驱动：GPU 和 NPU

驱动**不包含在** OpenVINO 安装包里，需要按系统自行安装；装好后 `available_devices` 才会出现对应设备。

| 设备  | Linux                                                                                                                                                                                                | Windows                                                                                                         |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| CPU | 无需额外驱动；2026.0 起 CPU 插件要求至少支持 AVX2                                                                                                                                                                    | 同左                                                                                                              |
| GPU | 安装 Intel Compute Runtime：`apt-get install -y ocl-icd-libopencl1 intel-opencl-icd intel-level-zero-gpu level-zero`，并把用户加入 `render` 组（`sudo usermod -a -G render $LOGNAME`）；独立显卡需要合适的内核（Arc 建议 6.2 以上） | 安装 Intel 显卡驱动，在设备管理器的「显示适配器」里确认驱动版本                                                                             |
| NPU | 安装 [linux-npu-driver](https://github.com/intel/linux-npu-driver)；推理要求至少 Ubuntu 22.04、内核 6.6；`dmesg` 里出现 `Initialized intel_vpu` 说明加载成功                                                               | 驱动可通过 Windows Update 安装，也可手动安装；设备管理器里应有「Intel(R) NPU Accelerator」，找不到时可能列在「其他设备」的「Multimedia Video Controller」下 |

表中：先确认设备出现在 `Core().available_devices` 里，再去排查
[性能](0580_Tools_OV_Profiling) 或
[插件](0578_Tools_OV_OPs_PluginScheduling) 的问题；设备不出现，几乎都是驱动或内核版本不对。

  - WSL 里 GPU 通过 `/dev/dxg` 访问（原生 Linux 是 `/dev/dri`），要求 Windows 端驱动
    30.0.100.9955 以上，并执行 `wsl --update`。
  - 需要 OpenCV 时，OpenVINO 的示例用到的是单独编译的 OpenCV，不由 OpenVINO 安装包提供。

## 系统要求速查（2026.5）

| 项目      | 要求                                                                                              |
| ------- | ----------------------------------------------------------------------------------------------- |
| Python  | 3.11 到 3.15；3.10 自 OpenVINO 2026.5（以及 GenAI 2026.5、NNCF 3.5.0）起不再提供安装包                          |
| Linux   | Ubuntu 22.04（内核 5.15+）、24.04（6.8+）、26.04（7.0+），RHEL 8 / 9；Debian 10、Ubuntu 20.04、CentOS 7 已不再支持 |
| Windows | Windows 10 / 11，64 位；NPU 需要 Windows 11 22H2 以上                                                  |
| macOS   | 12.6 以上，仅 ARM64（macOS x86 已不再支持），仅 CPU 推理                                                       |
| 编译 C++  | GCC 7.5 以上或 Visual Studio 2019 以上，CMake 3.26 以上                                                 |

表中：要点是 Python 版本区间和各系统的最低内核；不在表里的系统不保证可用。

## 验证与排错

1.  `python -c "import openvino; print(openvino.__version__)"`：确认版本。
2.  `python -c "from openvino import Core;
    print(Core().available_devices)"`：确认设备。
3.  跑一个最小示例，见 [第一个推理程序](0935_Tools_OV_Quickstart)。
4.  找不到 GPU / NPU：回到上面的驱动表，逐项核对；容器里还要把设备文件挂进去，参见 Docker CI 的
    [accelerators](https://github.com/openvinotoolkit/docker_ci/blob/master/docs/accelerators.md)
    说明。
5.  从 2026.0 起旧的 `openvino.runtime` 命名空间被移除，旧代码里的 `from openvino.runtime
    import Core` 要改成 `from openvino import Core`。

## Reference

  - [Install
    OpenVINO](https://docs.openvino.ai/2026/get-started/install-openvino.html)
  - [Install from
    PyPI](https://docs.openvino.ai/2026/get-started/install-openvino/install-openvino-pip.html)
  - [Install using
    APT](https://docs.openvino.ai/2026/get-started/install-openvino/install-openvino-apt.html)
  - [Install from Docker
    image](https://docs.openvino.ai/2026/get-started/install-openvino/install-openvino-docker-linux.html)
  - [Additional configurations（GPU / NPU /
    GenAI）](https://docs.openvino.ai/2026/get-started/install-openvino/configurations.html)
  - [System
    Requirements](https://docs.openvino.ai/2026/about-openvino/release-notes-openvino/system-requirements.html)
  - [OpenVINO 2026.5 Release
    Notes](https://github.com/openvinotoolkit/openvino/releases/tag/2026.5.0)
