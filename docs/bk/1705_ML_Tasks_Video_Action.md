-----

| Title     | ML Tasks Video Action                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:30:25Z`                                 |
| Updated @ | `2026-12-07T14:58:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1705) |

-----

# 视频理解：动作识别与定位

视频比图像多了时间维度。视频理解任务包括动作识别（整段视频是什么动作）、时序动作定位（动作在何时开始结束）、时空动作检测（何时、何处）。视频的编码与流媒体见
[Video 总览](0036_Media_Video.md)。

## 动作识别的演进

``` mermaid
flowchart LR
    A["2D CNN + 池化 / LSTM"] --> B["双流网络: RGB + 光流"]
    B --> C["3D 卷积: C3D / I3D / SlowFast"]
    C --> D["视频 Transformer: TimeSformer / ViViT / VideoSwin / VideoMAE"]
```

图中：从逐帧提特征再聚合，到显式引入光流，再到直接在时空上做卷积，最后用注意力建模长程时空关系。

## 双流网络

Two-Stream（Simonyan & Zisserman, 2014）：

  - 空间流：输入单帧 RGB，捕获外观。
  - 时间流：输入堆叠的多帧光流（见 [光流](0559_CV_OpticalFlow.md)），捕获运动。
  - 两流分别分类，得分融合。TSN（Temporal Segment
    Network）把视频分成若干段，每段随机采样一帧，覆盖整段时长且开销低。

缺点：光流需要预先计算（耗时、占存储），且外观与运动融合浅。

## 3D 卷积

把卷积核扩展到时间维度，直接学时空特征：

$$ y(t,h,w)=\\sum\_{\\tau,i,j}K(\\tau,i,j),x(t+\\tau,h+i,w+j) $$

其中：

  - $x$：输入视频，$t$ 为时间索引，$(h,w)$ 为空间位置
  - $K$：3D 卷积核，$(\\tau,i,j)$ 分别为时间、高、宽偏移（如 3×3×3）

演进：

| 模型            | 思路                                          |
| ------------- | ------------------------------------------- |
| C3D           | 全程 3×3×3 卷积，结构简单，参数大                        |
| I3D           | 把 ImageNet 预训练的 2D 权重“膨胀”到 3D（沿时间复制），大幅提升效果 |
| R(2+1)D / P3D | 把 3D 卷积分解为空间 2D + 时间 1D，更易优化、参数更少           |
| SlowFast      | 慢通路（低帧率，高通道）捕获空间语义，快通路（高帧率，低通道）捕获运动，侧向连接融合  |

表中从上到下参数和计算越来越合理，其中 R(2+1)D 的分解思想与
[深度可分离卷积](1668_ML_Op_Convolution_Depthwise.md) 类似。

## 视频 Transformer

  - **TimeSformer**：把 [ViT](0223_ML_Transformer_ViT.md)
    扩展到视频，分离的时空注意力（先时间、后空间）降低 $O(T^2
    N^2)$ 的代价。
  - **ViViT**：对视频切时空管（tubelet）嵌入，多种因子化编码器。
  - **Video Swin**：把 [Swin](1674_ML_Transformer_Swin.md) 的窗口扩展到 3D 时空窗口。
  - **VideoMAE**：对视频使用 90% 高比例掩码重建预训练，高效、数据利用率高，见
    [MAE](1678_ML_SSL_MAE.md)。
  - 视频-语言：把视频帧编码器接大语言模型（Video-LLaVA 等），见 [VLM](0506_LM_VLM.md)。

对比：Transformer 在大规模预训练下精度最高，但 token 数量随帧数增长，长视频成本高；工程中常通过稀疏帧采样（如每 8–32
帧取 1 帧）控制。

## 时序动作定位与提议

在未裁剪的长视频中找出动作发生的起止时间并分类：

1.  动作提议（proposal）：生成可能包含动作的时间片段候选。如 BSN、BMN
    预测每个时间点是“开始/结束/动作中”的概率，再组合成边界匹配的候选；
2.  分类与回归：对候选分类并微调边界；
3.  评价：不同 tIoU 阈值下的 mAP，时间 IoU：

$$
\\mathrm{tIoU}=\\frac{|\[s\_p,e\_p\]\\cap\[s\_g,e\_g\]|}{|\[s\_p,e\_p\]\\cup\[s\_g,e\_g\]|}
$$

其中：

  - $\[s\_p,e\_p\]$：预测片段的起止时间；$\[s\_g,e\_g\]$：真值片段的起止时间

端到端的 TAD 方法（ActionFormer、TriDet）直接在时序特征上做类似“一维检测”的预测，借鉴了
[FCOS](1685_ML_Tasks_Image_Detection_FCOS.md) 的无 anchor 设计。时空动作检测（AVA
数据集）则在检测人的基础上预测其动作标签。

## 数据集

Kinetics-400/600/700（动作识别）、UCF101、HMDB51（小）、Something-Something（强调时序）、ActivityNet
/ THUMOS14（时序定位）、AVA（时空检测）。

## Reference

  - [Simonyan & Zisserman, Two-Stream Convolutional Networks for Action
    Recognition in Videos](https://arxiv.org/abs/1406.2199)
  - [Carreira & Zisserman, Quo Vadis, Action Recognition?
    (I3D)](https://arxiv.org/abs/1705.07750)
  - [Feichtenhofer et al., SlowFast
    Networks](https://arxiv.org/abs/1812.03982)
  - [Bertasius et al., Is Space-Time Attention All You Need for Video
    Understanding? (TimeSformer)](https://arxiv.org/abs/2102.05095)
  - [Zhang et al., ActionFormer](https://arxiv.org/abs/2202.07925)
