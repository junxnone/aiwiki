-----

| Title     | Tools OV GPUDevice                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:24Z`                                 |
| Updated @ | `2026-12-09T10:46:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1880) |

-----

# GPU 设备详解

GPU 插件面向 Intel 集成显卡与独立显卡，基于 OpenCL（及相关后端）。适合卷积网络、大批量与 LLM 推理。

## 设备命名

  - 单 GPU：`GPU`；多 GPU：`GPU.0`、`GPU.1`；集成显卡通常是 `GPU.0`，独立显卡随后。
  - 查询名称：`core.get_property("GPU", "FULL_DEVICE_NAME")`。

## 特点

  - 默认 FP16 推理，没有精度要求时可得到较高吞吐；精度敏感模型可设为 FP32，见
    [精度提示](1883_Tools_OV_PrecisionHint.md)。
  - 首次编译要生成内核，较慢，应启用 [模型缓存](0943_Tools_OV_ModelCache.md)。
  - 实现细节见 [GPU Impl](0531_Tools_OV_OPs_GPUImpl.md)。

## 示例

``` python
compiled = core.compile_model("model.xml", "GPU", {
    "PERFORMANCE_HINT": "THROUGHPUT",
    "CACHE_DIR": "./cache",
})
```

其中：吞吐提示会开启多流与更大的内部并行；缓存目录保存编译后的内核二进制。

## 常见问题

| 现象     | 处理                                           |
| ------ | -------------------------------------------- |
| 设备不出现  | 装驱动，见 [GPU 驱动配置](1845_Tools_OV_GPUDriver.md) |
| 首次推理很慢 | 开缓存                                          |
| 显存不足   | 降低批大小、压缩权重，或使用 INT4                          |

## Reference

  - [GPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/gpu-device.html)
