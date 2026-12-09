-----

| Title     | Tools OV WSL2                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:49Z`                                 |
| Updated @ | `2026-12-09T09:41:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1847) |

-----

# WSL2 使用

在 Windows 上开发 Linux 工程时，常用 WSL2 跑 OpenVINO。CPU 推理与 Linux 原生基本一致；GPU、NPU
需要宿主 Windows 驱动加上 WSL 的设备透传，限制较多，使用前要先确认哪些设备能用。

## 基本流程

``` bash
# 在 WSL2 的 Ubuntu 里
python3 -m venv ov && source ov/bin/activate
pip install openvino
python -c "import openvino as ov; print(ov.Core().available_devices)"
```

这与 [安装与环境配置](0933_Tools_OV_Install.md) 中的 Linux 流程相同。得到 `['CPU']`
说明运行时可用。

## 设备支持

| 设备        | WSL2 下的情况                                                          |
| --------- | ------------------------------------------------------------------ |
| CPU       | 完全可用                                                               |
| Intel GPU | 通过 `/dev/dxg` 与 GPU 半虚拟化，需要 Windows 侧新版显卡驱动，WSL 内装计算运行时，见 GPU 驱动配置 |
| NPU       | 支持情况随驱动与 WSL 版本变化，需按官方说明确认                                         |

表中的状态会随驱动更新而变化，遇到问题时以官方文档为准。

## 与 Windows 原生对比

``` mermaid
flowchart LR
    A[Windows 宿主机] -->|原生| B[Windows 版 OpenVINO]
    A -->|WSL2| C[Linux 版 OpenVINO]
    C -->|dxg 透传| D[GPU]
```

图说明两条路径：原生运行直接用 Windows 驱动，路径最短；WSL2 多一层虚拟化，CPU 开销基本可忽略，但 GPU 路径有额外限制。

## 实用建议

  - 项目文件放在 WSL 的 Linux 文件系统（`~/`）里，而不是 `/mnt/c`，后者的 IO 慢很多，会拖慢模型读取与编译缓存。
  - 内存默认受 WSL 限制，可在 `%UserProfile%\.wslconfig` 里调整 `memory` 与
    `processors`，转换大模型时尤其需要，见 大模型转换的内存问题。
  - 性能测试以 Windows 原生或真实 Linux 为准，WSL2 数据只能作参考。

## Reference

  - [Microsoft: 安装 WSL](https://learn.microsoft.com/windows/wsl/install)
  - [OpenVINO
    安装指南](https://docs.openvino.ai/2025/get-started/install-openvino.html)
