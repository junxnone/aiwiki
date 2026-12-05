-----

| Title     | ML Tasks TimeSeries Classification InceptionResNet     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:06:35Z`                                 |
| Updated @ | `2026-12-05T05:06:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1535) |

-----

# InceptionTime 与 ResNet 分类

在深度时序分类里，**ResNet**、**FCN**、**InceptionTime** 是三个最重要的基线。Wang 等 2017 年在
UCR 上提出的 **FCN / ResNet** 基线（"从零开始训练"）证明了**简单的 1D
卷积网络**即可与传统方法竞争；**InceptionTime**
进一步用多尺度卷积核与集成，使深度方法达到与 HIVE-COTE 相当的精度。结构细节见
[InceptionTime](1450_ML_Tasks_TimeSeries_Deep_InceptionTime.md)，本文侧重**分类基线的对比与使用**。

## 三个基线

| 模型            | 结构                                | 特点                                                                            |
| ------------- | --------------------------------- | ----------------------------------------------------------------------------- |
| FCN           | 3 个卷积块（核 8/5/3）+ BN + ReLU + GAP  | 简单，可用 CAM 做可解释，见 [CAM 与关键子序列](1543_ML_Tasks_TimeSeries_Classification_CAM.md) |
| ResNet        | 3 个残差块（每块 3 个卷积），每块通道数 64/128/128 | 残差连接使训练更稳，常是强基线                                                               |
| InceptionTime | 多尺度 Inception 模块 + 残差，5 模型集成      | UCR 上深度方法中最强之一                                                                |

残差块的数学形式：

$$
y=\\mathrm{ReLU}\\bigl(\\mathcal{F}(x;{W\_i})+\\mathcal{S}(x)\\bigr),\\qquad
\\mathcal{F}=\\mathrm{BN}\!\\circ\!\\mathrm{Conv}\\circ\\mathrm{ReLU}\\circ\\mathrm{BN}\!\\circ\!\\mathrm{Conv}\\circ\\cdots
$$

其中：

  - $x$：块输入；$\\mathcal{F}(\\cdot)$：残差分支（若干卷积 + BN + ReLU）；${W\_i}$：卷积权重
  - $\\mathcal{S}(x)$：捷径连接，通道数变化时用 $1\\times1$ 卷积匹配，否则为恒等映射
  - GAP（全局平均池化）把长度维度聚合，使模型能处理不同长度的输入

## 与非深度方法的对比

| 方法                                                                                                        | 训练代价          | 精度          |
| --------------------------------------------------------------------------------------------------------- | ------------- | ----------- |
| 1-NN + DTW                                                                                                | 无训练，推理慢       | 基线          |
| [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md) / [MiniRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md) | **极快**（线性分类器） | 与深度方法相当，常更好 |
| ResNet / InceptionTime                                                                                    | 需 GPU，较慢      | 强，数据多时更有优势  |
| [HIVE-COTE](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md)                                                      | 最慢            | 精度最高之一      |

## 实践建议

1.  小数据集（几百条）上，**ROCKET 家族通常优于深度网络**；数据量大才发挥深度模型优势。
2.  多个随机种子**集成**可显著降低方差，见
    [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)。
3.  评估遵循 [UCR UEA
    评估协议](1531_ML_Tasks_TimeSeries_Classification_UCRUEAProtocol.md)；Transformer
    类方法见 [Transformer 分类
    TST](1536_ML_Tasks_TimeSeries_Classification_TSTClassification.md)。

## Reference

  - Wang, Yan & Oates, *Time Series Classification from Scratch with
    Deep Neural Networks: A Strong Baseline*, IJCNN 2017
  - Ismail Fawaz et al., *InceptionTime: Finding AlexNet for Time Series
    Classification*, Data Mining and Knowledge Discovery, 2020
  - He et al., *Deep Residual Learning for Image Recognition*, CVPR 2016
