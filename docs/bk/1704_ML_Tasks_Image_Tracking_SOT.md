-----

| Title     | ML Tasks Image Tracking SOT                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:30:21Z`                                 |
| Updated @ | `2026-12-07T14:58:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1704) |

-----

# 单目标跟踪：孪生网络与 Transformer

单目标跟踪（SOT）：第一帧给出任意目标的框，之后在整段视频中持续定位它。目标类别事先未知，所以不能依赖固定类别的检测器，核心是学习“相似度”。传统方法见
[相关滤波跟踪](1661_CV_Tracking_Correlation.md)。

## 孪生网络跟踪：SiamFC

思想：训练一个通用的相似度函数——模板图像（目标）与搜索区域的相似度图，响应峰值即目标位置。

``` mermaid
flowchart LR
    Z["模板 z (127x127)"] --> F1[共享骨干 φ]
    X["搜索区域 x (255x255)"] --> F2[共享骨干 φ]
    F1 --> C["互相关: 模板作卷积核"]
    F2 --> C
    C --> R[响应图, 峰值即目标位置]
```

图中：模板和搜索区域经同一个骨干网络提取特征，把模板特征当卷积核在搜索区域特征上滑动（互相关），得到响应图。

$$ f(z,x)=\\varphi(z)\\star\\varphi(x)+b $$

其中：

  - $\\varphi$：共享权重的全卷积特征提取器；$\\star$：互相关（见
    [卷积与互相关](1634_CV_Math_Convolution.md)）
  - $z$：目标模板；$x$：搜索区域；$b$：偏置，$f$ 为输出响应图

训练用逻辑损失：响应图中离目标中心近的位置为正，其余为负。推理时模板只在第一帧提取一次，之后每帧只需对搜索区域前向，速度快（SiamFC 约
86 FPS）；多尺度搜索处理尺度变化。

## 孪生网络的演进

| 方法                        | 改进                                         |
| ------------------------- | ------------------------------------------ |
| SiamRPN                   | 引入区域建议网络（RPN）的回归，直接输出框，避免多尺度搜索             |
| SiamRPN++                 | 使用 ResNet 等深骨干，解决平移不变性破坏的问题（位置均衡采样），多层特征融合 |
| SiamBAN / SiamCAR / Ocean | Anchor-Free，逐像素分类 + 回归                     |
| SiamMask                  | 同时输出分割掩码                                   |

表中展示的是从“只定位”到“定位 + 回归框 + 分割”的发展，其中 Anchor-Free 的设计与
[FCOS](1685_ML_Tasks_Image_Detection_FCOS.md) 相同。

## Transformer 跟踪

互相关是局部、线性的，难以建模长程依赖和复杂外观变化。Transformer 用注意力融合模板与搜索区域：

  - **TransT**：用注意力替代互相关，设计自我上下文增强（ECA）和互相关交叉注意力（CFA）。
  - **STARK**：用 Transformer
    编码模板、搜索区域与动态模板的联合特征，解码器直接预测框角点；加入动态模板更新应对外观变化，并通过分类头判断何时更新。
  - **OSTrack / MixFormer**：把模板与搜索区域的 token 拼在一起，用统一的 ViT
    联合提取特征，同时完成特征提取与信息交互（“单流”），在精度与速度之间表现很好。
  - **SAM 系列**：SAMURAI、[SAM 2](1694_ML_Tasks_Image_Segmentation_SAM2.md)
    利用记忆机制做视频目标分割与跟踪，也可用于 SOT。

单流结构：

$$ \\text{Tokens}=\[\\text{模板 patch};\\ \\text{搜索 patch}\]\\
\\xrightarrow{\\text{ViT}}\\ \\text{搜索区域 token}\\ \\to\\ \\text{框头} $$

其中：模板 token 与搜索 token
一起在每层自注意力中交互，所以模板信息能影响搜索区域特征的提取；预测头只读取搜索区域部分的输出来回归目标框。

## 评测

| 基准          | 特点                                               |
| ----------- | ------------------------------------------------ |
| OTB         | 早期基准，见 [相关滤波跟踪](1661_CV_Tracking_Correlation.md) |
| VOT         | 加入失败重初始化机制，指标 EAO                                |
| LaSOT       | 长时序（平均 2500 多帧），1400 个序列                         |
| GOT-10k     | 目标类别在训练/测试集不重叠，检验泛化                              |
| TrackingNet | 大规模（3 万多序列）                                      |

表中几个基准各有侧重。指标：成功率（AUC，基于 [IoU](0383_ML_Metrics_Detection_IoU.md)）与精度。

## 选型

  - 嵌入式、实时：SiamFC / SiamRPN 系列或轻量单流 Transformer（如 LightTrack、HiT）。
  - 精度优先：OSTrack、MixFormer 等。
  - 多目标：转用检测加关联的方式，见 [多目标跟踪](1703_ML_Tasks_Image_Tracking_SORT.md)。

## Reference

  - [Bertinetto et al., Fully-Convolutional Siamese Networks for Object
    Tracking](https://arxiv.org/abs/1606.09549)
  - [Li et al., SiamRPN++](https://arxiv.org/abs/1812.11703)
  - [Yan et al., Learning Spatio-Temporal Transformer for Visual
    Tracking (STARK)](https://arxiv.org/abs/2103.17154)
  - [Ye et al., Joint Feature Learning and Relation Modeling for
    Tracking: A One-Stream Framework
    (OSTrack)](https://arxiv.org/abs/2203.11991)
