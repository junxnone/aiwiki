-----

| Title     | Tools OV Serialization                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:52Z`                                 |
| Updated @ | `2026-12-09T10:43:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1870) |

-----

# 权重共享与序列化

保存模型时有几个影响体积与加载速度的选项，同一份权重也可以被多个模型共享。

## 保存

``` python
import openvino as ov
ov.save_model(ov_model, "model.xml", compress_to_fp16=True)
```

其中：

  - `compress_to_fp16`：把 FP32 权重压成 FP16 保存，体积约减半；对精度敏感的模型设为 `False`。
  - 同时生成 `model.bin`，格式见 [IR 格式详解](1868_Tools_OV_IRFormat.md)。

## 内存映射读取

读取时运行时可以对 `.bin` 做内存映射，避免一次性读入全部权重，大模型启动更快、峰值内存更低。保持 `.bin`
位于本地磁盘比网络盘效果好。

## 权重共享

  - 多个 `ov.Model` 可引用同一份常量，减少内存。
  - 多个推理请求共享同一个 `CompiledModel`，权重只在内存里存一份，见
    [异步推理与多流](0941_Tools_OV_AsyncInfer.md)。
  - 缓存的编译产物见 [模型缓存](0943_Tools_OV_ModelCache.md) 与 [OpenVINO
    Blob](0183_Tools_OV_CompileTool.md)。

## 提示

  - 序列化后用 [数值校验](1854_Tools_OV_ConvertValidate.md) 再对比一次，确认压缩没有造成偏差。
  - 加密保存见 [Security](0176_Tools_OV_Security.md)。

## Reference

  - [Model
    Serialization](https://docs.openvino.ai/2025/openvino-workflow/running-inference/integrate-openvino-with-your-application/model-representation.html)
