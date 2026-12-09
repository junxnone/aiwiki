-----

| Title     | Tools OV NPUBatch                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:48Z`                                 |
| Updated @ | `2026-12-09T10:46:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1892) |

-----

# NPU 批处理

NPU 对批大小的处理与 CPU、GPU 不同：模型常以固定批大小编译。较新版本支持在编译时指定批模式，让较大批大小被拆分成多个小批依次执行。

## 基本行为

  - 模型批大小为 1 是最稳妥的情形。
  - 批大小大于 1 时，可能被自动拆分处理，或需要显式配置，视驱动与 OpenVINO 版本而定。
  - 动态批尚受限，见 [NPU 动态形状](1936_Tools_OV_NPUDynamic.md)。

## 配置思路

``` python
compiled = core.compile_model(model, "NPU", {"NPU_BATCH_MODE": "AUTO"})
```

其中：

  - `NPU_BATCH_MODE` 控制批处理方式；`AUTO` 让插件在设备原生支持与拆分之间选择（取值与是否可用以官方文档为准）。
  - 修改批大小用 `model.reshape` 或 `set_batch`，需要正确的 Layout，见 [Layout
    API](1866_Tools_OV_LayoutAPI.md)。

## 取舍

| 做法        | 优点   | 缺点           |
| --------- | ---- | ------------ |
| 批 1 多请求并发 | 延迟稳定 | 吞吐有限         |
| 较大批       | 利用率高 | 延迟更高，兼容性依赖驱动 |

表说明取舍：NPU 本身强调能效与低延迟，通常先用批 1。

## 相关

  - 设备特点见 [NPU 设备详解](1881_Tools_OV_NPUDevice.md)。
  - GPU 的批处理方式见 [自动批处理](1882_Tools_OV_AutoBatch.md)。

## Reference

  - [NPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/npu-device.html)
