-----

| Title     | Tools OV ARMApple                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:34Z`                                 |
| Updated @ | `2026-12-09T10:46:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1885) |

-----

# ARM 与 Apple 芯片

OpenVINO 不只运行在 x86 上，也提供 ARM CPU 插件，覆盖 Linux ARM 与 Apple Silicon 的
macOS。

## 支持情况

| 平台                            | 安装方式           | 说明                           |
| ----------------------------- | -------------- | ---------------------------- |
| Linux ARM64（树莓派、Jetson CPU 等） | pip 或源码编译      | 使用 ARM CPU 插件                |
| macOS Apple Silicon           | pip / Homebrew | 只有 CPU 推理，没有 Intel GPU 与 NPU |
| Windows ARM                   | 按官方支持列表        | 视版本而定                        |

表中是粗略分类，各平台的算子覆盖与性能以官方“系统要求”为准。

## 安装

``` bash
pip install openvino
python -c "import openvino as ov; print(ov.Core().available_devices)"
```

结果应有 `CPU`，其底层实现在 ARM 上是不同的内核集合，见 [ARM CPU
插件](1913_Tools_OV_ARMPlugin.md)。

## 注意

  - 部分 x86 专用特性（AMX、AVX-512）在 ARM 上不存在，相应优化路径不可用。
  - INT8 与 FP16 在支持相应指令的 ARM 核上才有加速。
  - 要在 Apple 芯片上跑 LLM，可以用 GenAI 的 CPU 路径，性能与专用框架会有差距。
  - 其他安装方式见 [conda 与 brew 安装](1844_Tools_OV_CondaBrew.md)。

## Reference

  - [OpenVINO System
    Requirements](https://docs.openvino.ai/2025/about-openvino/release-notes-openvino/system-requirements.html)
