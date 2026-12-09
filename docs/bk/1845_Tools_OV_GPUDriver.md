-----

| Title     | Tools OV GPUDriver                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:45Z`                                 |
| Updated @ | `2026-12-09T09:41:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1845) |

-----

# GPU 驱动配置

OpenVINO 的 GPU 插件基于 OpenCL（并逐步引入 Level Zero），要在 Intel 集成显卡或独立显卡（Arc、Data
Center GPU）上推理，需要先装好 **Intel 计算运行时（compute-runtime）**。驱动没装好是 `GPU`
设备不出现的最常见原因。

## 原理

``` mermaid
flowchart TD
    A[OpenVINO GPU 插件] --> B[OpenCL ICD 加载器]
    B --> C[Intel compute-runtime]
    C --> D[内核驱动 i915 或 xe]
    D --> E[Intel GPU 硬件]
```

图中各层的职责：

  - 内核驱动（Linux 的 `i915` 或新的 `xe`，Windows 的显示驱动）负责与硬件通信。
  - compute-runtime 提供 OpenCL 与 Level Zero 的用户态实现。
  - ICD 加载器根据 `/etc/OpenCL/vendors/*.icd` 找到 Intel 的实现。

缺哪一层，`available_devices` 里就没有 `GPU`。

## Linux

具体包名随发行版变化，推荐按 Intel 官方文档或 compute-runtime 仓库的发布页安装。一般步骤是：

1.  确认内核已识别显卡：`ls /dev/dri`，应有 `renderD128` 之类的设备。
2.  安装 compute-runtime、`intel-opencl-icd`、Level Zero 相关包。
3.  把用户加入 `render` 组：`sudo usermod -aG render $USER`，重新登录。
4.  用 `clinfo` 检查 OpenCL 是否能看到 Intel 平台。

验证：

``` bash
clinfo | grep -i "device name"
python -c "import openvino as ov; print(ov.Core().available_devices)"
```

第二条输出里应有 `GPU`（多块 GPU 会显示为 `GPU.0`、`GPU.1`）。

## Windows

Windows 上随 Intel 显卡驱动一起安装 OpenCL 与 Level Zero 运行时，从 Intel
官网或设备厂商处更新到较新的显卡驱动即可。装完后同样用
`available_devices` 验证。

## 常见问题

| 现象         | 可能原因                                                 |
| ---------- | ---------------------------------------------------- |
| `GPU` 不出现  | 未装 compute-runtime；没有 `render` 组权限；容器里没透传 `/dev/dri` |
| 能看到设备但编译失败 | 驱动版本太旧，与 OpenVINO 版本不匹配                              |
| 性能很差       | 实际跑在软件实现上，检查 `clinfo` 的设备名                           |

表里的原因按出现频率大致排序，容器场景见 Docker 镜像。

## Reference

  - [OpenVINO GPU
    配置](https://docs.openvino.ai/2025/get-started/configurations/configurations-intel-gpu.html)
  - [intel/compute-runtime](https://github.com/intel/compute-runtime)
