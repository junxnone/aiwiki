-----

| Title     | ML Tasks TimeSeries Spatiotemporal Basics              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:18:58Z`                                 |
| Updated @ | `2026-12-05T05:18:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1574) |

-----

# 时空数据基础

**时空数据**同时带有**空间**与**时间**两个维度：交通流量在路网上随时间变化，气温在网格上逐小时演化，传感器网络每个节点都有自己的时间序列。把它们分开建模会丢失结构——**邻近位置往往相关**（空间自相关），且**影响会沿空间传播**（如拥堵向上游蔓延）。本文给出时空数据的类型、表示与基本统计概念，后续模型见
[ConvLSTM 与
PredRNN](1575_ML_Tasks_TimeSeries_Spatiotemporal_ConvLSTMPredRNN.md)、[交通预测](1577_ML_Tasks_TimeSeries_Spatiotemporal_TrafficGNN.md)。

## 数据类型与表示

| 类型     | 空间结构      | 张量形态                                                                          | 例子             |
| ------ | --------- | ----------------------------------------------------------------------------- | -------------- |
| 网格（栅格） | 规则网格      | $X\\in\\mathbb{R}^{T\\times H\\times W\\times C}$                             | 气象场、雷达回波、人流热力图 |
| 图（网络）  | 不规则节点 + 边 | $X\\in\\mathbb{R}^{T\\times N\\times C}$，邻接矩阵 $A\\in\\mathbb{R}^{N\\times N}$ | 路网传感器、电网、站点    |
| 点过程/轨迹 | 事件位置与时间   | 事件列表 $(t\_i,s\_i)$                                                            | 地震、犯罪、出行轨迹     |
| 稀疏观测   | 不规则分布的站点  | 站点 × 时间，位置可变                                                                  | 气象站、空气质量站      |

其中 $T$ 为时间步数，$N$ 为节点数，$H\\times W$ 为网格大小，$C$ 为特征（变量）数。

## 空间自相关与第一定律

**Tobler 第一地理学定律**：近处的事物比远处的更相关。常用 **Moran's I** 度量空间自相关：

$$ I=\\frac{N}{\\sum\_{i,j}w\_{ij}}\\
\\frac{\\sum\_{i,j}w\_{ij}(x\_i-\\bar x)(x\_j-\\bar
x)}{\\sum\_i(x\_i-\\bar x)^2} $$

其中：

  - $x\_i$：位置 $i$ 的取值；$\\bar x$：均值；$N$：位置数；$w\_{ij}$：空间权重（邻接或距离衰减，如
    $w\_{ij}=\\exp(-d\_{ij}^2/\\sigma^2)$）
  - $I\>0$：正自相关（相似值聚集）；$I\<0$：负自相关（棋盘式）；$I\\approx0$：无空间结构
  - 对每个时间步各算一次，再看随时间的变化；时空联合有时空半变异函数等度量

## 建模的基本积木

| 积木              | 作用                      | 代表                                                                                           |
| --------------- | ----------------------- | -------------------------------------------------------------------------------------------- |
| 卷积（2D/3D）       | 局部空间邻域 + 时间窗口           | [ConvLSTM](1575_ML_Tasks_TimeSeries_Spatiotemporal_ConvLSTMPredRNN.md)、3D CNN                |
| 图卷积 / 消息传递      | 沿邻接关系聚合                 | [DCRNN、MTGNN、AGCRN](1577_ML_Tasks_TimeSeries_Spatiotemporal_TrafficGNN.md)                   |
| 循环 / 时间卷积 / 注意力 | 时间依赖                    | LSTM、TCN、Transformer，见 [Earthformer](1576_ML_Tasks_TimeSeries_Spatiotemporal_Earthformer.md) |
| 邻接矩阵的来源         | 物理距离、路网连通、**数据学习（自适应）** | 见 [时空图模型 STGCN 与 Graph WaveNet](1283_ML_Tasks_TimeSeries_Deep_STGNN.md)                      |

## 实践要点

1.  **空间划分验证**：只按时间划分会泄漏——相邻站点的未来可能与训练站点高度相关；评估泛化到**新站点**需要按空间留出（spatial
    hold-out / block CV）。
2.  **非平稳 + 异质性**：不同区域的统计性质不同（空间非平稳），共享参数需谨慎。
3.  缺失与稀疏观测：见
    [空间插值与克里金](1578_ML_Tasks_TimeSeries_Spatiotemporal_Kriging.md)、[缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md)。
4.  公开基准：[METR-LA 与
    PEMS](1381_ML_Tasks_TimeSeries_Data_METRLAPEMS.md)；项目参考见
    [交通流预测项目](1351_ML_Tasks_TimeSeries_Project_TrafficForecast.md)。

## Reference

  - Cressie & Wikle, *Statistics for Spatio-Temporal Data*, Wiley, 2011
  - Tobler, *A Computer Movie Simulating Urban Growth in the Detroit
    Region*, Economic Geography, 1970
  - Moran, *Notes on Continuous Stochastic Phenomena*, Biometrika, 1950
  - Wang et al., *Deep Learning for Spatio-Temporal Data Mining: A
    Survey*, IEEE TKDE, 2022
