-----

| Title     | Tools OV ShapeInference                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:21Z`                                 |
| Updated @ | `2026-12-09T10:54:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1930) |

-----

# 形状推理

形状推理（Shape Inference）根据输入形状，计算每个算子的输出形状。它发生在转换、`reshape`
与编译阶段，是静态与动态形状处理的基础。

## 示例

对 2D 卷积，输出空间尺寸为：

$$H\_{out} = \\left\\lfloor \\frac{H\_{in} + 2p - d,(k - 1) - 1}{s}
\\right\\rfloor + 1$$

其中：

  - $H\_{in}$ 是输入高度，$k$ 是卷积核大小，$s$ 是步长；
  - $p$ 是单侧填充，$d$ 是膨胀系数；
  - 宽度 $W\_{out}$ 同理。

## 在 OpenVINO 中

  - 每个算子实现 `validate_and_infer_types`，更新输出的元素类型与形状。
  - 形状可以是部分已知的（`PartialShape`），含动态维度 `?` 或区间，如 `[1..8]`。
  - `model.reshape({...})` 触发整图重新推理，见 [静态 Shape vs 动态
    Shape](0581_Tools_OV_InputShape.md)。

<!-- end list -->

``` python
model.reshape({"images": [1, 3, 640, 640]})
print(model.output(0).partial_shape)
```

其中：`reshape` 后输出形状随之更新，若某个算子无法推断，会抛出异常指出出错节点。

## 数据相关的形状

有些算子的输出形状取决于数据值（如
`NonZero`、`NonMaxSuppression`），其输出形状只在运行时才确定，称为数据相关动态形状；这类算子限制了静态编译优化。

## 相关

  - 常量折叠可以把形状子图算成常量，见 [常量折叠](1863_Tools_OV_ConstFolding.md)。
  - 设备对动态形状的支持见 [GPU 动态形状](1938_Tools_OV_GPUDynamic.md)。

## Reference

  - [Shape
    Inference](https://docs.openvino.ai/2025/openvino-workflow/running-inference/dynamic-shapes.html)
