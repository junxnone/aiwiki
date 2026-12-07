-----

| Title     | ML Tasks Image Classification ConvNeXt                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:20:29Z`                                 |
| Updated @ | `2026-12-07T14:56:08Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1671) |

-----

# ConvNeXt

ConvNeXt（Liu 等，2022）回答了一个问题：Transformer 的优势究竟来自注意力，还是来自训练方法与宏观设计？作者从
[ResNet](0051_ML_Tasks_Image_Classification_ResNet.md) 出发，逐步吸收 Swin
Transformer 的设计，得到纯卷积网络，精度和速度均可与 [Swin](1674_ML_Transformer_Swin.md) 相比。

## 演进路线（从 ResNet-50 到 ConvNeXt-T）

| 步骤        | 改动                                                 | 来源思想                          | ImageNet Top-1 |
| --------- | -------------------------------------------------- | ----------------------------- | -------------- |
| 基线        | ResNet-50                                          |                               | 76.1           |
| 训练策略      | 300 epoch、AdamW、Mixup、CutMix、RandAugment、随机深度、标签平滑 | 现代训练配方                        | 78.8           |
| 宏观设计      | 阶段比例 (3,3,9,3)，Stem 改为 4×4 步长 4 的 patchify         | Swin                          | 79.4           |
| ResNeXt 化 | 分组为通道数的 Depthwise 卷积，宽度提升                          | ResNeXt / 轻量网络                | 80.5           |
| 倒瓶颈       | 隐藏层维度为输入的 4 倍                                      | Transformer MLP / MobileNetV2 | 80.6           |
| 大核        | Depthwise 卷积核 7×7，并把它前移                            | Swin 的大窗口                     | 80.6           |
| 微观设计      | GELU 替换 ReLU，减少激活与归一化，BN 换 LN，独立的下采样层              | Transformer                   | 82.0           |

表中从上到下每一步的改动及其对应的 Top-1 精度，最终达到 82.0%，与 Swin-T 的 81.3%
相当。总体收益来自训练策略与一系列小设计的叠加，没有任何单一的“关键改动”。

## ConvNeXt Block

``` mermaid
flowchart LR
    A[输入] --> B["DWConv 7x7"]
    B --> C[LayerNorm]
    C --> D["1x1 Conv: C -> 4C"]
    D --> E[GELU]
    E --> F["1x1 Conv: 4C -> C"]
    F --> G[Layer Scale + DropPath]
    G --> H((+))
    A --> H
```

图中：一个块 = 7×7 深度卷积（空间混合）+ LayerNorm + 两个 1×1 卷积构成的倒瓶颈（通道混合，中间 4 倍宽）+
GELU，外加残差连接。空间混合与通道混合分离，正是 Transformer 中“注意力 + MLP”的卷积版本。深度卷积见
[深度可分离卷积](1668_ML_Op_Convolution_Depthwise.md)，归一化见
[BatchNorm](0614_ML_Op_Norm_BatchNorm.md)。

## 后续与意义

  - ConvNeXt V2：加入全卷积掩码自编码器（FCMAE）预训练和 GRN（全局响应归一化）层。
  - 说明：精度的提升很大程度上来自训练配方和宏观设计，而非注意力本身；卷积网络在配合现代训练方法后依然很强，对部署友好（算子简单）。
  - 作为检测/分割骨干（Mask R-CNN、UperNet）表现优异，常用作 backbone。

## 使用

``` python
import timm
model = timm.create_model("convnext_tiny", pretrained=True, num_classes=10)
```

模型库见 [timm 与 torchvision](1680_Tools_timm.md)。

## Reference

  - [Liu et al., A ConvNet for
    the 2020s](https://arxiv.org/abs/2201.03545)
  - [Woo et al., ConvNeXt V2](https://arxiv.org/abs/2301.00808)
