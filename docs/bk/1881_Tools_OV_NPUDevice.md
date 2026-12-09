-----

| Title     | Tools OV NPUDevice                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:26Z`                                 |
| Updated @ | `2026-12-09T10:46:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1881) |

-----

# NPU 设备详解

NPU 是低功耗的 AI 加速单元，适合持续运行的小到中等模型，也支持部分大模型。

## 特点

  - 能效高，适合笔记本上的后台推理，把 CPU 与 GPU 空出来。
  - 偏好静态形状；动态形状支持较新，见 [NPU 动态形状](1936_Tools_OV_NPUDynamic.md)。
  - 支持 FP16 与 INT8；大模型常用 INT4 权重压缩。
  - 模型在编译时由 NPU 编译器生成可执行 blob，首次较慢，可用缓存，见
    [模型缓存](0943_Tools_OV_ModelCache.md)。

## 使用

``` python
compiled = core.compile_model("model.xml", "NPU")
```

没有 `NPU` 设备时先检查驱动，见 [NPU 驱动配置](1846_Tools_OV_NPUDriver.md)。

## 常用属性

| 属性                            | 含义             |
| ----------------------------- | -------------- |
| `NPU_COMPILATION_MODE_PARAMS` | 编译参数           |
| `PERFORMANCE_HINT`            | 延迟或吞吐          |
| `NPU_TURBO`                   | 提升性能的开关（视版本而定） |

表中为部分示例，实际可用属性以 `supported_properties` 为准，见
[属性查询与设置](1877_Tools_OV_Properties.md)。

## 注意

  - 并非所有算子都可在 NPU 运行，不支持的会编译失败；可借助 `HETERO` 让部分算子回退，见 [AUTO / HETERO /
    MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。
  - 实现层面的内容见 [NPU Impl](0575_Tools_OV_OPs_NPUImpl.md)。

## Reference

  - [NPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/npu-device.html)
