-----

| Title     | Tools OV AccuracyDebug                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:11Z`                                 |
| Updated @ | `2026-12-09T10:54:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1925) |

-----

# 精度问题排查

模型在 OpenVINO 上的输出和原框架不一致，按“从大到小”的顺序缩小范围：先确认是否真的有问题，再定位到层。

## 排查顺序

``` mermaid
flowchart TD
    A[输出不一致] --> B[确认输入与预处理一致]
    B --> C[CPU FP32 对比]
    C -->|一致| D[降精度导致 GPU FP16 或量化]
    C -->|不一致| E[转换或算子问题]
    E --> F[逐层对比定位]
```

图说明：先排除数据与预处理，再把精度固定为 FP32 排除数值精度，最后才是转换与算子。

## 步骤

1.  输入对齐：同样的图片，同样的归一化、通道顺序（RGB 与 BGR）、布局。
2.  设备与精度：先用 `CPU` + `INFERENCE_PRECISION_HINT=f32`，见
    [精度提示](1883_Tools_OV_PrecisionHint.md)。
3.  与原框架比较：见 [转换结果数值校验](1854_Tools_OV_ConvertValidate.md)。
4.  FP32 CPU 一致而 GPU 不一致：多为 FP16 溢出，GPU 用 FP32 验证。
5.  仍不一致：逐层比较。

## 逐层比较

把中间节点加为输出：

``` python
model = core.read_model("model.xml")
for op in model.get_ordered_ops():
    if op.get_type_name() == "Convolution":
        model.add_outputs(op.output(0))
compiled = core.compile_model(model, "CPU")
```

其中：为所有卷积输出加上端口，一次推理得到各层结果，再与原框架的对应层输出比较，找到第一个偏离的层。注意编译时的融合可能改变中间节点，可用
[保存中间 IR](1927_Tools_OV_SaveIntermediateIR.md) 辅助检查。

## 常见原因

| 原因      | 表现              |
| ------- | --------------- |
| 预处理不一致  | 整体偏差，没有特定层      |
| FP16 溢出 | GPU 出现 NaN 或极大值 |
| 动态形状处理  | 特定形状才出错         |
| 算子语义差异  | 某一层起偏离          |

## Reference

  - [Debugging](https://docs.openvino.ai/2025/openvino-workflow/running-inference.html)
