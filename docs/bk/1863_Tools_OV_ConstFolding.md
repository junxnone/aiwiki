-----

| Title     | Tools OV ConstFolding                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:39Z`                                 |
| Updated @ | `2026-12-09T10:43:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1863) |

-----

# 常量折叠

常量折叠（Constant Folding）指在编译期把输入全是常量的子图直接算出结果，替换成一个常量节点，减少运行时计算。

## 例子

``` mermaid
flowchart LR
    A[Const 2] --> C[Mul]
    B[Const 3] --> C
    C --> D[Add 输入 x]
```

图说明：`Mul` 的两个输入都是常量，可以折叠为常量 6，运行时只剩一次 `Add`。

## 在 OpenVINO 中

  - 转换和 `compile_model` 过程中都会运行 `ConstantFolding` 变换。
  - 形状计算子图（`ShapeOf`、`Gather`、`Concat`
    构成的形状推导）在输入形状固定时会被折叠，这是静态形状更快的原因之一，见
    [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md)。
  - 折叠后的常量权重可能被进一步融合，见 [算子融合](0563_Tools_OV_MO_Fusion.md)。

## 注意

  - 常量过大时折叠会增加模型体积（把小张量展开成大张量）。
  - 动态形状下大量形状子图无法折叠，会留在运行时执行。

## Reference

  - [OpenVINO
    Transformations](https://docs.openvino.ai/2025/documentation/openvino-extensibility/transformation-api.html)
