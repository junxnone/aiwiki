-----

| Title     | Tools OV SaveIntermediateIR                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:15Z`                                 |
| Updated @ | `2026-12-09T10:54:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1927) |

-----

# 保存中间 IR

要理解模型在编译前后发生了什么，可以把各阶段的 IR 保存下来，用 Netron 或文本对比。

## 三个阶段

| 阶段          | 获取方式                                       | 说明                                               |
| ----------- | ------------------------------------------ | ------------------------------------------------ |
| 转换后的模型      | `ov.save_model(ov_model, "converted.xml")` | 与设备无关，见 [IR 格式详解](1868_Tools_OV_IRFormat.md)     |
| 编译后的运行时模型   | `compiled.get_runtime_model()` 再保存         | 含设备特定的融合与布局，见 [算子融合](0563_Tools_OV_MO_Fusion.md) |
| 变换过程中的逐步 IR | 环境变量转储（调试版本）                               | 需要支持调试功能的构建                                      |

表说明：运行时模型最能说明设备实际执行了什么。

## 保存运行时模型

``` python
compiled = core.compile_model("model.xml", "CPU")
rt = compiled.get_runtime_model()
ov.save_model(rt, "runtime_model.xml")
for op in rt.get_ordered_ops():
    print(op.get_friendly_name(), op.get_rt_info()["layerType"].astype(str))
```

其中：`get_runtime_model()` 返回的图里，节点信息中包含实际使用的实现类型、精度等，用来判断算子是否被融合、用了哪种内核。

## 用途

  - 验证融合是否发生，见 [Debug](0527_Tools_OV_Debug.md)。
  - 对比不同设备或版本的图差异，辅助 [精度问题排查](1925_Tools_OV_AccuracyDebug.md)。
  - 排查慢层：与 [性能分析工具](0580_Tools_OV_Profiling.md) 的逐层耗时结合。

## Reference

  - [OpenVINO Debug
    Capabilities](https://github.com/openvinotoolkit/openvino/tree/master/docs/dev/debug_capabilities)
