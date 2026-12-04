-----

| Title     | ML Tasks TimeSeries Data MultiScaleFeatures            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:53:30Z`                                 |
| Updated @ | `2026-12-04T09:53:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1392) |

-----

# 多尺度分解与特征

时间序列的信息分布在**多个时间尺度**：秒级噪声、分钟级波动、小时/日周期、周/月/年趋势。单一尺度的特征（如固定窗口的均值）容易遗漏其他尺度的结构。**多尺度表示**把序列分解或聚合到若干尺度，再在各尺度上提取特征、建模或融合——这是
N-HiTS、TimeMixer、Pyraformer、WPMixer
等模型的共同设计思想，也是传统特征工程的常用手段。本文总结多尺度表示的**构造方式**、**多尺度特征**、**融合策略**与使用建议。

## 构造多尺度表示

| 方式             | 做法                                                                          | 特点                                                                                                                            |
| -------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **时间聚合（金字塔）**  | 把序列按 $2,4,8\\dots$ 倍聚合（均值/池化），得到多个分辨率                                       | 简单，**因果**，保留趋势                                                                                                                |
| **多窗口统计**      | 对多个窗口长度（如 1 小时、1 天、1 周）计算滚动统计                                               | 工程上最常用                                                                                                                        |
| **小波分解**       | 近似 + 各级细节，见 [小波变换与多分辨率分析](1368_ML_Tasks_TimeSeries_Math_Wavelet.md)         | 频带划分清晰；滚动分解防泄漏                                                                                                                |
| **EMD/VMD**    | 自适应 IMF，见 [经验模态分解 EMD 与 VMD](1367_ML_Tasks_TimeSeries_Math_EMDVMD.md)       | 数据驱动；同样需防泄漏                                                                                                                   |
| **STL / MSTL** | 趋势 + 多个季节 + 残差，见 [X-13 与 MSTL 分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md) | 可解释                                                                                                                           |
| **多尺度 patch**  | 不同 patch 长度的 token                                                          | Pathformer、MultiPatchFormer、Moirai，见 [Pathformer 多尺度](1462_ML_Tasks_TimeSeries_Deep_Pathformer.md)                            |
| **多尺度卷积**      | 不同核大小/膨胀的卷积                                                                 | 见 [InceptionTime](1450_ML_Tasks_TimeSeries_Deep_InceptionTime.md)、[因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md) |
| **下采样 + 上采样**  | N-HiTS 的多速率池化与层级插值                                                          | 见 [N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md)                                                                            |

金字塔聚合的数学形式：第 $s$ 层序列

$$
y^{(s)}*{k}=\\frac{1}{2^{s}}\\sum*{i=0}^{2^{s}-1}y\_{k\\cdot2^{s}-i},\\qquad
s=0,1,\\dots,S $$

其中 $s=0$ 为原序列，$s$ 越大分辨率越低（时间步长为
$2^s$）、噪声越小、趋势越明显。**聚合前应先低通**（块均值本身是简单低通），防混叠，见
[采样率转换与抗混叠](1385_ML_Tasks_TimeSeries_Data_SampleRateConversion.md)。

``` mermaid
flowchart TD
    Y["原序列 s 等于 0"] --> P1["尺度 s 等于 1 聚合 2 倍"]
    P1 --> P2["尺度 s 等于 2 聚合 4 倍"]
    P2 --> P3["尺度 s 等于 3 聚合 8 倍"]
    Y --> F0["特征 0 短期波动"]
    P1 --> F1["特征 1 日内模式"]
    P2 --> F2["特征 2 周模式"]
    P3 --> F3["特征 3 长期趋势"]
    F0 --> M["融合 拼接 注意力 混合"]
    F1 --> M
    F2 --> M
    F3 --> M
```

图中：多层聚合得到各尺度表示，各尺度提取特征后融合。结论：每个尺度负责不同类型的信息，融合后表达更完整。

## 多尺度特征

| 特征              | 说明                                                                                 |
| --------------- | ---------------------------------------------------------------------------------- |
| **多窗口滚动统计**     | 均值、标准差、最大/最小、分位数、趋势斜率，窗口 $w\\in{7,14,28,90}$                                       |
| **跨尺度比率**       | 短期均值/长期均值（动量、偏离度）；$\\text{ratio}=\\bar y\_{\\text{short}}/\\bar y\_{\\text{long}}$ |
| **各尺度能量/方差**    | 小波各级系数方差（小波方差），描述不同尺度的波动强度                                                         |
| **尺度间差分**       | $y^{(s)}-y^{(s+1)}$ 近似带通分量                                                         |
| **多尺度熵/排列熵**    | 不同尺度上的复杂度，见 [信息论 熵与互信息](1361_ML_Tasks_TimeSeries_Math_InformationTheory.md)        |
| **各尺度的趋势/季节强度** | 用 STL 在各聚合粒度上计算                                                                    |
| **多粒度预测作为特征**   | 低粒度的预测值作为高粒度模型的输入（自上而下）                                                            |

时序基础与特征工程的因果要求：所有特征只用截至预测时点的数据，见 [滞后 滚动
日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)。

## 多尺度融合

| 融合方式            | 说明                         | 代表                                                                    |
| --------------- | -------------------------- | --------------------------------------------------------------------- |
| 拼接              | 各尺度特征直接拼接，下游线性/GBDT        | 特征工程                                                                  |
| 并行分支 + 求和       | 每个尺度一个预测头，预测相加             | N-HiTS、WPMixer                                                        |
| **自下而上/自上而下混合** | 在尺度间做 MLP 混合，细尺度补充粗尺度，反之亦然 | TimeMixer                                                             |
| 注意力             | 对尺度加权                      | Pathformer 的自适应路由                                                     |
| **层级协调**        | 不同时间粒度的预测协调一致（时间层级）        | THieF，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md) |
| 集成              | 各尺度独立预测后平均                 | 简单稳健，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)      |

N-HiTS
的核心想法：**高层用大池化核看长期，低层用小池化核看短期**，每层预测"低分辨率"的系数再插值回完整长度，输出相加，减少参数与计算。

## 使用建议

1.  先从**多窗口滚动统计 + 日历**做起，是最稳妥的多尺度基线；
2.  尺度选择与**周期**对应（日、周、月），见
    [周期检测与季节长度估计](1391_ML_Tasks_TimeSeries_Data_PeriodDetection.md)；
3.  分解类方法（小波、EMD）**必须滚动分解**，否则泄漏，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
4.  尺度过多会冗余、过拟合；用消融验证每个尺度的贡献，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
5.  评估时对**各预测步长**分别看多尺度模型的增益（通常在长步长上更明显）。

## 局限

  - 聚合会丢失高频信息，异常检测应保留极值（max/min）；
  - 不同尺度的样本数不同，粗尺度的有效样本少；
  - 多尺度模型参数与调参更复杂；
  - 在简单数据集（如 ETT）上，线性模型常已足够，见 [MLP 与 Transformer
    之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。

## Reference

  - [Challu et al., N-HiTS: Neural Hierarchical Interpolation for Time
    Series Forecasting (AAAI 2023,
    arXiv 2201.12886)](https://arxiv.org/abs/2201.12886)
  - [Wang et al., TimeMixer: Decomposable Multiscale Mixing for Time
    Series Forecasting (ICLR 2024,
    arXiv 2405.14616)](https://arxiv.org/abs/2405.14616)
  - [Liu et al., Pyraformer: Low-Complexity Pyramidal Attention for
    Long-Range Time Series Modeling and Forecasting
    (ICLR 2022)](https://openreview.net/forum?id=0EXmFzUn5I)
  - [Athanasopoulos et al., Forecasting with temporal hierarchies
    (EJOR, 2017)](https://doi.org/10.1016/j.ejor.2017.02.046)
