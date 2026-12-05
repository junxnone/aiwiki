-----

| Title     | ML Tasks TimeSeries Deep InceptionTime                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:44:50Z`                                 |
| Updated @ | `2026-12-05T04:44:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1450) |

-----

# InceptionTime

**InceptionTime** 是时间序列分类的代表性深度模型：把图像里的 Inception
模块改造成一维，用**多种长度的卷积核并行**提取不同时间尺度的模式，再把
5 个随机初始化的网络做集成。它在 UCR 档案上达到与 HIVE-COTE
相当的精度而**训练快得多**，也常被改造用于预测与回归。分类视角见
[InceptionTime 与 ResNet
分类](1535_ML_Tasks_TimeSeries_Classification_InceptionResNet.md)。

## 结构

``` mermaid
flowchart LR
    X["输入 序列"] --> B["瓶颈 1x1 卷积"]
    B --> K1["卷积核 10"]
    B --> K2["卷积核 20"]
    B --> K3["卷积核 40"]
    X --> MP["MaxPool"] --> C1["1x1 卷积"]
    K1 --> CAT["拼接 + BN + ReLU"]
    K2 --> CAT
    K3 --> CAT
    C1 --> CAT
```

图中：每个 Inception 模块先用 $1\\times1$
瓶颈卷积降低通道数，再并行三种不同长度的卷积核以及一条池化支路，最后沿通道拼接。结论：不同核长对应不同时间尺度，模块自动融合短期细节与长期形态。

## 关键设计

| 设计                     | 作用                                                                    |
| ---------------------- | --------------------------------------------------------------------- |
| 多尺度卷积核（如 10/20/40）     | 同时捕获局部和较长模式，是性能关键                                                     |
| 瓶颈 $1\\times1$ 卷积      | 降低参数量与计算                                                              |
| 残差连接（每 3 个模块）          | 缓解深层退化                                                                |
| Global Average Pooling | 与序列长度无关，输出固定维度                                                        |
| 5 模型集成                 | 降低随机种子方差，见 [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md) |

## 适用与局限

  - 适合**长度几十到上千**的单/多变量序列分类；多变量输入作为通道维。
  - 与 [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md) 相比，精度接近，但需要 GPU
    训练，调参更多；ROCKET 更快。
  - 用于预测时通常接线性头，但不是长期预测榜单上的首选，见
    [TimesNet](0631_ML_Tasks_TimeSeries_Deep_TimesNet.md)。

## Reference

  - Ismail Fawaz et al., *InceptionTime: Finding AlexNet for Time Series
    Classification*, Data Mining and Knowledge Discovery, 2020
  - Szegedy et al., *Going Deeper with Convolutions*, CVPR 2015
