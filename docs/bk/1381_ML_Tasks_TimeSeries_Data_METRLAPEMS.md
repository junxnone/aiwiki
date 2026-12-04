-----

| Title     | ML Tasks TimeSeries Data METRLAPEMS                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:47:05Z`                                 |
| Updated @ | `2026-12-04T09:47:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1381) |

-----

# 时空数据集 METR-LA 与 PEMS

**时空预测**研究中最常用的基准是路网传感器数据：**METR-LA**、**PEMS-BAY** 与
**PEMS03/04/07/08**。它们提供多个传感器在 5 分钟粒度的速度/流量序列，以及传感器之间的路网距离，用来评测
DCRNN、STGCN、Graph WaveNet
等模型。本文说明数据来源、规模、统计特性、标准预处理（含邻接矩阵构造）、评估协议与常见陷阱。项目见
[项目 交通流量时空预测](1351_ML_Tasks_TimeSeries_Project_TrafficForecast.md)，模型见
[图时空模型 STGCN 与 Graph WaveNet](1283_ML_Tasks_TimeSeries_Deep_STGNN.md)。

## 数据集一览

| 数据集          | 来源           | 传感器数 | 时间范围                      | 指标        | 粒度   |
| ------------ | ------------ | ---- | ------------------------- | --------- | ---- |
| **METR-LA**  | 洛杉矶高速公路环形检测器 | 207  | 2012-03 至 2012-06（约 4 个月） | 速度        | 5 分钟 |
| **PEMS-BAY** | 加州湾区（PeMS）   | 325  | 2017-01 至 2017-05（约 6 个月） | 速度        | 5 分钟 |
| **PEMS03**   | PeMS D3      | 358  | 2018-09 至 2018-11         | 流量        | 5 分钟 |
| **PEMS04**   | PeMS D4      | 307  | 2018-01 至 2018-02         | 流量、速度、占用率 | 5 分钟 |
| **PEMS07**   | PeMS D7      | 883  | 2017-05 至 2017-08         | 流量        | 5 分钟 |
| **PEMS08**   | PeMS D8      | 170  | 2016-07 至 2016-08         | 流量、速度、占用率 | 5 分钟 |

表后说明：PEMS
系列的"PEMS-BAY/PEMS03/04/07/08"来自不同研究团队的整理版本，字段、时间范围和预处理略有差异；引用时务必说明所用版本。

## 数据特点

| 特点        | 说明                                  |
| --------- | ----------------------------------- |
| 强周期       | 日周期（早晚高峰）与周周期（工作日 vs 周末）            |
| 空间相关      | 上下游路段相互影响；相关性随距离衰减，但**路网距离不等于欧氏距离** |
| 非线性与突发    | 事故、天气、事件造成突降                        |
| **缺失/故障** | 传感器故障常记为 0；METR-LA 约 8% 的读数为 0      |
| 异质性       | 不同传感器流量尺度、波动性差异大                    |

## 标准预处理与邻接矩阵

**数据划分**：按时间 7:1:2（训练:验证:测试），统计量只来自训练期。**输入/输出**：用过去 12 步（1 小时）预测未来
3/6/12 步（15/30/60 分钟）。

**邻接矩阵**（DCRNN 约定）：以传感器间**路网距离** $d\_{ij}$ 的高斯核加阈值：

$$
A\_{ij}=\\begin{cases}\\exp\!\\Bigl(-\\dfrac{d\_{ij}^{2}}{\\sigma^{2}}\\Bigr),&\\text{若
}\\exp\!\\Bigl(-\\dfrac{d\_{ij}^{2}}{\\sigma^{2}}\\Bigr)\\ge\\kappa\\0,&\\text{否则}\\end{cases}
$$

其中 $d\_{ij}$ 为传感器 $i$ 到 $j$ 的路网距离，$\\sigma$ 为距离标准差，$\\kappa$ 为稀疏化阈值（如
0.1）。PEMS03/04/07/08 通常使用基于**连通性**或距离的邻接。学习式邻接（自适应图）可不依赖这一先验，见 [图时空模型
STGCN 与 Graph WaveNet](1283_ML_Tasks_TimeSeries_Deep_STGNN.md)。

**时间特征**：一天中的时刻（0\~287）与星期，作为额外输入或嵌入，往往能显著提升性能。

## 评估协议

| 项  | 常用设定                                                                     |
| -- | ------------------------------------------------------------------------ |
| 指标 | MAE、RMSE、MAPE（速度数据）；**只在有效观测（非 0、非缺失）上计算**                               |
| 步长 | 15、30、60 分钟分别汇报                                                          |
| 损失 | 训练使用**掩码 MAE**                                                           |
| 基线 | 历史平均（HA）、ARIMA、VAR、SVR、FC-LSTM、DCRNN、STGCN、Graph WaveNet、GMAN、MTGNN、STID |

掩码 MAE：

$$ \\text{MAE}=\\frac{\\sum\_{i,t}m\_{i,t},\\lvert\\hat
y\_{i,t}-y\_{i,t}\\rvert}{\\sum\_{i,t}m\_{i,t}},\\qquad
m\_{i,t}=\\mathbb 1\[y\_{i,t}\\ne0\] $$

其中 $m\_{i,t}$ 标记有效观测；若不遮蔽故障值，模型会被迫预测大量 0，扭曲评估。

## 常见陷阱

1.  **掩码不一致**：不同论文对缺失值的处理不同，数值不可直接比较；
2.  **划分与归一化**：全数据标准化造成泄漏，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
3.  **预测步长含义**：有的报告"第 12 步"，有的报告"前 12 步平均"；
4.  **邻接版本**：使用的距离矩阵不同；
5.  **时间特征**：加不加时刻嵌入影响很大，对比时要对齐；
6.  **过度依赖单一基准**：这些数据集平滑、周期强，简单模型（STID）已接近复杂图模型，需谨慎下结论，见 [MLP 与
    Transformer 之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。

## 延伸

  - 跨城市/迁移评估、稀疏传感器（克里金式插值，见
    [空间插值与克里金](1578_ML_Tasks_TimeSeries_SpatioTemporal_Kriging.md)）、事故事件分析；
  - 大规模路网（LargeST）基准：上万传感器，更接近实际；
  - 与天气、事件协变量结合，见
    [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)。

## Reference

  - [Li, Yu, Shahabi, Liu, Diffusion Convolutional Recurrent Neural
    Network (ICLR 2018,
    arXiv 1707.01926)](https://arxiv.org/abs/1707.01926)
  - [Yu, Yin, Zhu, STGCN (IJCAI 2018,
    arXiv 1709.04875)](https://arxiv.org/abs/1709.04875)
  - [Chen et al., Freeway Performance Measurement System
    (PeMS)](https://pems.dot.ca.gov/)
  - [Liu et al., LargeST: A Benchmark Dataset for Large-Scale Traffic
    Forecasting (NeurIPS 2023,
    arXiv 2306.08259)](https://arxiv.org/abs/2306.08259)
