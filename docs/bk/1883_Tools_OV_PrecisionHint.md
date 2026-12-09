-----

| Title     | Tools OV PrecisionHint                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:30Z`                                 |
| Updated @ | `2026-12-09T10:46:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1883) |

-----

# 精度提示

`INFERENCE_PRECISION_HINT` 告诉设备用什么数值精度执行计算。它与模型文件里存储的精度是两回事。

## 取值与默认

| 设备  | 常见默认                       | 说明               |
| --- | -------------------------- | ---------------- |
| CPU | 支持 BF16 的硬件上用 BF16，否则 FP32 | 可手动设为 `f32` 以保精度 |
| GPU | FP16                       | 精度敏感时设 `f32`     |
| NPU | FP16                       | 由硬件决定            |

表中为典型情况，具体默认行为随版本变化，以文档为准。

## 使用

``` python
import openvino.properties.hint as hints
import openvino as ov

compiled = core.compile_model("model.xml", "CPU",
    {hints.inference_precision: ov.Type.f32})
```

其中：`ov.Type.f32` 强制 FP32 计算，会慢一些，但能排除精度来源的问题。

## 排查精度问题

当 GPU 输出与 CPU 明显不同时：

1.  把 GPU 设为 `f32` 重试；
2.  若恢复正常，说明 FP16 溢出或精度不够，可保持 FP32，或让个别层保持高精度；
3.  仍不一致再排查转换与算子问题，见 [转换结果数值校验](1854_Tools_OV_ConvertValidate.md)。

## 与量化的区别

提示控制浮点精度；INT8、INT4 属于量化，由 [NNCF](0451_Tools_OV_NNCF.md) 等工具在模型层面完成，见
[INT8 Model](0182_Tools_OV_INT8Model.md)。

## Reference

  - [Precision
    Control](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/precision-control.html)
