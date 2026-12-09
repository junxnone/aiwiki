-----

| Title     | Tools OV MultiTile                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:40Z`                                 |
| Updated @ | `2026-12-09T10:54:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1940) |

-----

# 多 tile 与多卡

大型 Intel 数据中心 GPU 由多个 tile（计算芯片）组成，一块卡也可能包含多个可独立寻址的子设备；同一台机器上还可有多块卡。

## 层次

``` mermaid
flowchart TD
    A[机器] --> B[卡 GPU.0]
    A --> C[卡 GPU.1]
    B --> D[tile 0]
    B --> E[tile 1]
```

图说明：一块卡可能暴露为一个设备，也可能把 tile 作为独立子设备；具体行为取决于硬件、驱动与配置。

## 在 OpenVINO 中

  - 多卡：枚举为 `GPU.0`、`GPU.1`……，见 [多 GPU 使用](1884_Tools_OV_MultiGPU.md)。
  - 多 tile：部分设备的 tile 可作为 `GPU.0.0`、`GPU.0.1` 之类的子设备出现（命名以实际
    `available_devices` 输出为准），可单独选用。

<!-- end list -->

``` python
print(core.available_devices)       # 例如 ['CPU', 'GPU.0', 'GPU.1']
```

## 使用策略

| 目标    | 做法                                                                                  |
| ----- | ----------------------------------------------------------------------------------- |
| 吞吐最大  | 每个设备创建独立的 `CompiledModel`，把请求分发到各设备                                                 |
| 单模型太大 | 多卡切分（张量并行）目前不由 OpenVINO 通用自动完成，需结合框架或服务层                                            |
| 简单多设备 | `AUTO:GPU.0,GPU.1`，见 [AUTO / HETERO / MULTI](0578_Tools_OV_OPs_PluginScheduling.md) |

表说明：数据并行（各设备跑同一模型不同输入）最容易实现，模型并行复杂得多。

## 注意

  - 设备间互传数据开销大，避免在设备间频繁切分同一次推理。
  - 内存与驱动细节见 [GPU 内存管理](1937_Tools_OV_GPUMemory.md)。

## Reference

  - [GPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/gpu-device.html)
