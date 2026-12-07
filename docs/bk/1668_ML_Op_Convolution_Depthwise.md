-----

| Title     | ML Op Convolution Depthwise                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:19:14Z`                                 |
| Updated @ | `2026-12-07T14:55:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1668) |

-----

# 深度可分离卷积

深度可分离卷积（Depthwise Separable
Convolution）把标准卷积拆成“逐通道空间卷积”和“逐点通道混合”两步，在精度接近的情况下将计算量和参数量降低到原来的约
1/8–1/9，是
[MobileNet](0045_ML_Tasks_Image_Classification_MobileNet.md)、[Xception](0050_ML_Tasks_Image_Classification_Xception.md)、[EfficientNet](0801_ML_Tasks_Image_Classification_EfficientNet.md)
的基础。

## 标准卷积的开销

输入 $H\\times W\\times C\_{in}$，核大小 $K\\times K$，输出通道 $C\_{out}$：

$$ \\text{FLOPs}*{std}=H,W,K^2,C*{in},C\_{out} $$

其中：

  - $H,W$：输出特征图空间尺寸（步长为 1）；$K$：核边长
  - $C\_{in},C\_{out}$：输入、输出通道数

标准卷积同时在空间和通道两个维度上做混合，开销为二者之积。

## 拆分为两步

``` mermaid
flowchart LR
    A["输入 HxWxCin"] --> B["Depthwise: 每通道独立 KxK"]
    B --> C["Pointwise: 1x1 卷积混合通道"]
    C --> D["输出 HxWxCout"]
```

图中：第一步 Depthwise 每个输入通道用自己的一个 $K\\times K$ 核做空间滤波，通道之间不交互；第二步 Pointwise
用 $1\\times1$ 卷积把各通道线性组合成 $C\_{out}$ 个输出通道。

$$ \\text{FLOPs}*{sep}=H,W,K^2,C*{in}+H,W,C\_{in},C\_{out} $$

其中前一项为 Depthwise，后一项为 Pointwise。与标准卷积之比：

$$
\\frac{\\text{FLOPs}*{sep}}{\\text{FLOPs}*{std}}=\\frac{1}{C\_{out}}+\\frac{1}{K^2}
$$

其中 $K=3$、$C\_{out}$ 较大时，比值约为 $1/9$，即节省约 8–9 倍。

## 实现

``` python
import torch.nn as nn
def dw_sep(cin, cout, stride=1):
    return nn.Sequential(
        nn.Conv2d(cin, cin, 3, stride, 1, groups=cin, bias=False),  # depthwise
        nn.BatchNorm2d(cin), nn.ReLU6(inplace=True),
        nn.Conv2d(cin, cout, 1, bias=False),                        # pointwise
        nn.BatchNorm2d(cout), nn.ReLU6(inplace=True))
```

Depthwise 即 `groups = in_channels` 的分组卷积，分组卷积见
[分组卷积与通道混洗](1672_ML_Op_Convolution_Group.md)。

## 局限与注意

| 问题          | 说明                                                                     |
| ----------- | ---------------------------------------------------------------------- |
| FLOPs 低不等于快 | Depthwise 算术强度低（每字节访存的运算少），在 GPU 上常受内存带宽限制，实际加速远小于 FLOPs 比例            |
| 量化敏感        | Depthwise 各通道值域差异大，逐层量化精度掉得多，需要逐通道量化，见 [量化总览](0312_MO_Quantization.md) |
| 容量略低        | 通道独立滤波，表达能力不如标准卷积，通常通过倒残差 + 扩张通道补偿（MobileNetV2）                        |

表中指出部署时需要关注的三点。NPU 对 Depthwise 的支持程度也不同，部署前需核对算子支持。

## Reference

  - [Howard et al., MobileNets](https://arxiv.org/abs/1704.04861)
  - [Chollet, Xception](https://arxiv.org/abs/1610.02357)
