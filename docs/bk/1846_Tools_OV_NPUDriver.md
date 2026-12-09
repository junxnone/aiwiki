-----

| Title     | Tools OV NPUDriver                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:47Z`                                 |
| Updated @ | `2026-12-09T09:41:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1846) |

-----

# NPU 驱动配置

NPU（Neural Processing Unit）是 Intel Core Ultra 等处理器里的低功耗 AI 加速单元，OpenVINO
通过 NPU 插件使用它，适合长时间运行的低功耗推理。要让 `available_devices` 出现 `NPU`，需要装好 **NPU
驱动**（Linux 内核模块 `intel_vpu` 加用户态驱动，Windows 为 NPU 驱动包）。

## 组成

``` mermaid
flowchart TD
    A[OpenVINO NPU 插件] --> B[Level Zero 加载器]
    B --> C[NPU 用户态驱动与编译器]
    C --> D[内核模块 intel_vpu]
    D --> E[NPU 硬件]
```

图的说明：

  - NPU 插件通过 Level Zero 与驱动交互，因此 Level Zero 加载器是必需的。
  - 用户态驱动里包含 NPU 编译器，负责把模型编译成 NPU 可执行的 blob；编译器随驱动版本更新，见 NPU 编译器 一类的话题。
  - 设备节点在 Linux 上是 `/dev/accel/accel0`。

## Linux 检查清单

1.  内核识别设备：`ls /dev/accel`，没有则内核版本过旧或固件缺失。
2.  安装 Intel 提供的 NPU
    驱动包（`intel-driver-compiler-npu`、`intel-level-zero-npu`
    与固件包），版本要求以 linux-npu-driver 仓库发布页为准。
3.  用户权限：把用户加入 `render` 组，使其可读写 `/dev/accel/accel0`，必要时配置 udev 规则。
4.  重启后验证。

<!-- end list -->

``` bash
ls -l /dev/accel/
python -c "import openvino as ov; print(ov.Core().available_devices)"
```

输出里应出现 `NPU`。

## Windows

通过 Windows 更新或 Intel 官网安装 NPU 驱动，在“设备管理器”的“神经处理器”下能看到设备即为成功，然后再用
`available_devices` 验证。

## 使用提示

  - NPU 对算子和精度的支持比 CPU、GPU 窄，不支持的模型会在编译时报错，建议使用官方验证过的模型与量化方式。
  - NPU 偏好静态形状，动态形状的处理方式见 [静态 Shape vs 动态
    Shape](0581_Tools_OV_InputShape.md)。
  - 实现层面的细节见 [OPs NPU Impl](0575_Tools_OV_OPs_NPUImpl.md)。

## 常见问题

| 现象          | 可能原因                           |
| ----------- | ------------------------------ |
| 没有 `NPU` 设备 | 驱动未装、内核过旧、BIOS 中被禁用            |
| 权限报错        | 用户不在 `render` 组或 udev 规则缺失     |
| 编译失败        | 驱动与 OpenVINO 版本不匹配，或模型包含不支持的算子 |

## Reference

  - [OpenVINO NPU
    配置](https://docs.openvino.ai/2025/get-started/configurations/configurations-intel-npu.html)
  - [intel/linux-npu-driver](https://github.com/intel/linux-npu-driver)
