-----

| Title     | ML Tasks TimeSeries Anomaly MatrixProfile              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:07:40Z`                                 |
| Updated @ | `2026-12-03T04:07:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1302) |

-----

# Matrix Profile 子序列异常

在时间序列异常检测中，有一类异常**不是某个点的数值异常**，而是**一段子序列的形状不寻常**：心电中一次畸形搏动、设备振动中一段异常的波形、网络流量里一个罕见的模式。**Matrix
Profile 的 discord（不一致子序列）**直接回答"**整条序列里最不寻常的那一段在哪**"，只需要一个参数（窗口长度
$m$），精确、可解释，并有高效算法。Matrix Profile 的定义与算法见 [Matrix Profile 与
Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md)，本文聚焦**用于异常检测**的方法、变体与实践。

## Discord：最不寻常的子序列

**Discord** 定义为"与其最近邻距离最大的子序列"。给定 Matrix Profile $P$：

$$ \\text{discord}=\\arg\\max\_{i}P\_i,\\qquad \\text{top-}k\\
\\text{discords：取 }P\\text{ 的前 }k\\text{ 个峰值，且相互间隔至少 }m $$

其中 $P\_i$ 为位置 $i$ 的子序列到其最近邻（排除平凡匹配）的 z
归一化欧氏距离。**含义**：如果一段子序列在整条序列里找不到任何相似的另一段，它就是异常。

``` mermaid
flowchart TD
    X["序列 T"] --> M["计算 Matrix Profile 窗口 m"]
    M --> P["P 曲线 每个子序列的最近邻距离"]
    P --> D["峰值 discord 异常子序列"]
    P --> V["谷值 motif 重复模式 正常行为"]
    D --> T["阈值 或 top-k"]
    T --> A["异常区间 起点 与 长度 m"]
```

图中：对每个位置求最近邻距离，峰值对应异常，谷值对应重复的正常模式。结论：**异常是"没有同伴"的子序列**；这个定义自然适用于周期性或重复结构的序列。

## 优势与局限

| 优势          | 说明                                                                  |
| ----------- | ------------------------------------------------------------------- |
| **参数少**     | 只有窗口长度 $m$                                                          |
| **精确**      | 不是近似，且有并行/GPU 算法（STUMP、SCAMP）                                       |
| **可解释**     | 能指出"与最像的另一段相比差在哪"，可画出两段叠加                                           |
| **无需训练与标签** | 直接对序列计算                                                             |
| **子序列级**    | 检测形状异常，而非仅数值超界                                                      |
| **在线版本**    | STUMPI 增量更新，适合流式                                                    |
| **基准表现**    | 在 UCR 异常基准等单变量数据集上常是强基线（Keogh 的 "Time series anomaly detection" 论述） |

| 局限                                | 处理                                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **重复异常被漏检**：同一异常出现多次时，互为近邻，$P$ 很小 | 用 **kNN 版本（$k$\>1 的第 $k$ 近邻）**，或"多维/AB-join"与历史正常段比较                                                    |
| **窗口 $m$ 选择**                     | 取异常/周期的典型长度；多个 $m$ 取最大分数；**MERLIN** 自动扫描长度范围                                                            |
| **噪声/趋势**                         | 先平滑、去趋势，见 [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)                                 |
| **$O(n^2)$**                      | GPU、SCAMP；对超长序列分块；或下采样                                                                                  |
| **多变量**                           | **mSTAMP/mSTUMP**：选择最相关的子集维度                                                                            |
| **点异常**                           | 对单点尖峰不敏感（子序列 z 归一化会抹平幅度），需配合阈值法，见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) |
| **归一化的副作用**                       | z 归一化忽略幅度；常数段会出现 0 方差问题                                                                                 |

## AB-join：对照"正常参考"

若有一段**干净的正常数据** $A$，可对待测数据 $B$ 做 **AB-join**：对 $B$ 中每个子序列，找它在 $A$
里的最近邻距离：

$$ P^{AB}*i=\\min*{j}\\ d\\bigl(B\_{i,m},,A\_{j,m}\\bigr) $$

其中 $A\_{j,m}$
为正常参考中的子序列。**好处**：①不受自身内部重复异常的影响；②适合**训练-测试**设定（用训练期正常数据作参考，在线检测新数据）；③避免排除区。这相当于"以正常字典为基准的
kNN"，见 [距离与密度方法 LOF
kNN](1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity.md)。

## 变体与相关方法

| 方法                       | 要点                                            |
| ------------------------ | --------------------------------------------- |
| **DAMP**                 | 面向流式/海量的 Matrix Profile 近似，向左（历史）近邻，极快，可处理数亿点 |
| **MERLIN / MERLIN++**    | 无参数：扫描一段长度范围，找每个长度下的 discord，自动选择 $m$         |
| **Left Matrix Profile**  | 只看**过去**的近邻，符合在线因果检测                          |
| **Time Series Chains**   | 渐变的模式演化（漂移检测）                                 |
| **FLUSS / FLOSS**        | 基于 MP 的语义分割（状态/体制切换点）                         |
| **SCRIMP++**             | 随时可中止的近似                                      |
| **NormA / Series2Graph** | 基于子序列图/正常模型的子序列异常检测                           |
| **Matrix Profile + 深度**  | 用 MP 生成伪标签训练模型                                |

## 实践流程

1.  **定窗口** $m$：取一个典型周期或异常长度（例如心跳周期的 1\~1.5 倍）；
2.  **预处理**：去除明显的数据质量问题（缺失、常数段），见
    [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)；
3.  **计算 MP**（单变量用 STUMP，大数据用 GPU 或 DAMP）；
4.  **打分与阈值**：取 top-$k$ 或阈值（如 $\\mu\_P+3\\sigma\_P$；或 POT，见 [阈值选择 POT
    与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)）；
5.  **解释**：画出 discord 与其最近邻的叠加；
6.  **评估**：用区间级/VUS 指标，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)、[基准 TSB-AD
    与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)。

## 代码

``` python
import numpy as np, stumpy

# 1) 自连接：top-k discord
m = 100
mp = stumpy.stump(T, m)
P = mp[:, 0].astype(float)
order = np.argsort(-P)
picked = []
for i in order:
    if all(abs(i - j) >= m for j in picked):                 # 不重叠
        picked.append(i)
    if len(picked) == 3: break
print([(i, P[i]) for i in picked])

# 2) AB-join：用训练期正常数据作参考
ab = stumpy.stump(T_test, m, T_train, ignore_trivial=False)
score = ab[:, 0].astype(float)

# 3) 多变量
mps, idx = stumpy.mstump(T_multi, m)                          # T_multi: (d, n)

# 4) 左 Matrix Profile（在线）
stream = stumpy.stumpi(T_train, m, egress=True)
for x in new_points:
    stream.update(x)
    left_score = stream.left_P_[-1]                           # 当前点相对于历史的异常程度
```

## 实务建议

1.  周期明显、异常是**形状异常**的序列（心电、设备波形）最适合；
2.  异常**重复出现**时用 AB-join 或 $k$ 近邻版本；
3.  实时检测用 left MP / DAMP；
4.  作为基线与重构类模型对比，见 [重构类 USAD 与
    LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)、[预测类 与
    对比学习类](1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive.md)；
5.  阈值需结合业务与误报成本，告警需降噪，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。

## Reference

  - [Yeh et al., Matrix Profile I: All Pairs Similarity Joins for Time
    Series (ICDM 2016)](https://doi.org/10.1109/ICDM.2016.0179)
  - [Lu et al., Matrix Profile XXIV: Scaling Time Series Anomaly
    Detection to Trillions of Datapoints and Ultra-fast Arriving Data
    Streams (DAMP, KDD 2022)](https://doi.org/10.1145/3534678.3539271)
  - [Nakamura et al., MERLIN: Parameter-Free Discovery of Arbitrary
    Length Anomalies in Massive Time Series Archives
    (ICDM 2020)](https://doi.org/10.1109/ICDM50108.2020.00147)
  - [Keogh et al., HOT SAX: Efficiently Finding the Most Unusual Time
    Series Subsequence
    (ICDM 2005)](https://doi.org/10.1109/ICDM.2005.79)
  - [STUMPY](https://stumpy.readthedocs.io/)
