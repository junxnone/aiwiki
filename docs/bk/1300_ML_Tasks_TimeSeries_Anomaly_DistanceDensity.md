-----

| Title     | ML Tasks TimeSeries Anomaly DistanceDensity            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:07:29Z`                                 |
| Updated @ | `2026-12-03T04:07:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1300) |

-----

# 距离与密度方法 LOF kNN

不假设数据服从某个分布，而是看**一个点（或子序列）与其"邻居"的关系**：离近邻很远（**距离方法**），或所在区域比邻居稀疏（**密度方法**），就可能是异常。这类方法对时间序列的用法是：先把序列切成**滑动窗口/子序列**，每个窗口当作高维点，再用
kNN、LOF、孤立森林等判断。思想直观、无需训练标签，但需要特别处理**时间序列特有的问题**：相邻窗口高度重叠、距离度量、计算量。通用方法见
[Isolation
Forest](0733_ML_OML_IsolationForest.md)、[KNN](0724_ML_OML_KNN.md)。

## 把序列变成点

``` mermaid
flowchart LR
    S["序列 x"] --> W["滑动窗口 长度 m 步长 s"]
    W --> V["每个窗口一个 m 维向量"]
    V --> D["距离或密度检测 kNN LOF 孤立森林"]
    D --> A["每个窗口的异常分数"]
    A --> M["映射回时间点 取窗口分数的最大或平均"]
```

图中：滑窗把序列变为向量集合，再做距离/密度检测，最后映射回时间轴。结论：**窗口长度 $m$**
是最关键的超参数，应覆盖异常的典型长度与一个周期。

注意事项：

  - **排除自匹配**：与窗口 $i$ 重叠的邻居（$\\lvert
    i-j\\rvert\<m$）几乎一定最近但无意义，近邻搜索必须排除**平凡匹配**（同
    Matrix Profile 的排除区），见 [Matrix Profile
    子序列异常](1302_ML_Tasks_TimeSeries_Anomaly_MatrixProfile.md)；
  - **归一化**：对每个窗口 z-score 后只比形状；或全局归一化比较水平；
  - **维度灾难**：$m$ 大时欧氏距离区分度下降，可先 PCA/PAA 降维，见 [PCA
    与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md)。

## kNN 距离

窗口 $\\mathbf w\_i$ 的异常分数 = 到第 $k$ 个近邻的距离（或前 $k$ 个距离的平均）：

$$ \\text{score}\_{\\text{kNN}}(i)=d\\bigl(\\mathbf w\_i,\\
\\text{NN}*k(\\mathbf
w\_i)\\bigr)\\quad\\text{或}\\quad\\frac1k\\sum*{j\\in\\text{NN}\_k(i)}d(\\mathbf
w\_i,\\mathbf w\_j) $$

其中 $\\text{NN}\_k(i)$ 为 $i$ 的 $k$ 个近邻（排除平凡匹配），$d$ 为距离（欧氏、DTW 等，见 [kNN 与
动态时间规整 DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)）。离群点远离所有邻居，分数高。

| 优点            | 缺点                                 |
| ------------- | ---------------------------------- |
| 简单，无训练        | $O(N^2)$（可用 kd-tree / 近似近邻 / 采样加速） |
| 可结合 DTW 处理相位差 | 对密度不均匀的数据效果差（簇内/簇间尺度不同）            |
| 参数少（$k,m$）    | $k$ 需合理（\>1 可抵抗少数重复异常）             |

当异常**重复出现**（如同一故障发生多次），$k=1$ 会把它们互为近邻而漏检，需 $k$ 大于异常出现次数。Matrix Profile 的
discord 就是 $k=1$ 的 kNN。

## LOF：局部离群因子

**LOF**（Local Outlier Factor，Breunig et al.,
2000）通过比较**局部密度**检测异常，能处理密度不均匀的簇：

$$ \\text{lrd}*k(p)=\\Bigl(\\frac{1}{\\lvert N\_k(p)\\rvert}\\sum*{o\\in
N\_k(p)}\\text{reach-dist}\_k(p,o)\\Bigr)^{-1},\\qquad
\\text{LOF}*k(p)=\\frac{1}{\\lvert N\_k(p)\\rvert}\\sum*{o\\in
N\_k(p)}\\frac{\\text{lrd}\_k(o)}{\\text{lrd}\_k(p)} $$

其中：

  - $N\_k(p)$：$p$ 的 $k$ 近邻集合；
  - $\\text{reach-dist}\_k(p,o)=\\max{k\\text{-dist}(o),\\
    d(p,o)}$：可达距离（避免过近点的距离波动）；
  - $\\text{lrd}\_k(p)$：局部可达密度，**邻居平均可达距离的倒数**；
  - $\\text{LOF}\_k(p)$：邻居的密度与自身密度之比的均值：**$\\approx1$
    表示与邻居密度相当（正常），$\\gg1$ 表示自身比邻居稀疏得多（异常）**。

| 方法             | 度量             | 能处理密度不均 | 复杂度                                                                                                         |
| -------------- | -------------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| kNN 距离         | 到近邻的绝对距离       | 否       | $O(N^2)$                                                                                                    |
| **LOF**        | 相对于邻居的**相对密度** | **是**   | $O(N^2)$                                                                                                    |
| COF（连通性离群）     | 链式连通距离         | 是（非球形簇） |                                                                                                             |
| **孤立森林**       | 随机切分的平均路径长度    | 近似      | $O(N\\log N)$，**快**，见 [Isolation Forest](0733_ML_OML_IsolationForest.md)                                    |
| One-Class SVM  | 边界             |         | 对大数据慢                                                                                                       |
| HBOS / ECOD    | 直方图 / 经验 CDF   |         | 极快，对高维独立特征                                                                                                  |
| 聚类（k-means 距离） | 到质心距离          |         | 见 [kNN 与 动态时间规整 DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)、[聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md) |

## 对时间序列的特殊考量

| 问题               | 说明                  | 处理                                                                      |
| ---------------- | ------------------- | ----------------------------------------------------------------------- |
| **窗口重叠**         | 相邻窗口几乎相同，互为近邻，密度被高估 | 排除平凡匹配；或用不重叠窗口                                                          |
| **点异常 vs 子序列异常** | 窗口分数如何映射到点          | 取覆盖该点的窗口分数最大值/平均                                                        |
| **季节**           | 不同时段的"正常"不同         | 先去季节取残差，或加入时段特征（星期、小时）                                                  |
| **漂移**           | 正常模式随时间变化           | 用滑动参考窗口（只与最近历史比较）                                                       |
| **多变量**          | 窗口展平维度高             | 降维、逐通道打分再聚合，或多变量 LOF                                                    |
| **阈值**           | 分数需转换为告警            | 见 [阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)       |
| **评估**           | 点级 F1 受点调整影响        | 见 [点调整 PA 的陷阱与 VUS 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md) |

## 代码

``` python
import numpy as np
from sklearn.neighbors import LocalOutlierFactor, NearestNeighbors
from sklearn.ensemble import IsolationForest
from numpy.lib.stride_tricks import sliding_window_view

m = 64
W = sliding_window_view(x, m)                         # (N-m+1, m)
W = (W - W.mean(1, keepdims=True)) / (W.std(1, keepdims=True) + 1e-8)   # 逐窗 z-score

# LOF（novelty=False：对训练集内部打分）
lof = LocalOutlierFactor(n_neighbors=30, contamination="auto").fit(W)
score_lof = -lof.negative_outlier_factor_             # 越大越异常

# kNN 距离，排除平凡匹配
nn = NearestNeighbors(n_neighbors=2 * m + 5).fit(W)
dist, idx = nn.kneighbors(W)
score_knn = np.array([next(dj for dj, ij in zip(d, i) if abs(ij - ii) >= m)   # 第一个非平凡匹配的距离
                      for ii, (d, i) in enumerate(zip(dist, idx))])

iso = IsolationForest(n_estimators=200, random_state=0).fit(W)
score_if = -iso.score_samples(W)

# 映射回点：每个点取覆盖它的窗口分数最大值
point_score = np.zeros(len(x)); cnt = np.zeros(len(x))
for i, s in enumerate(score_lof):
    point_score[i:i + m] = np.maximum(point_score[i:i + m], s)
```

## 实务建议

1.  作为基线非常有价值，但**窗口长度与排除自匹配**决定成败；
2.  数据量大时用孤立森林或近似近邻；
3.  对周期明显的序列，用**残差**或**同时段对比**，见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)；
4.  与 Matrix Profile 比较：Matrix Profile 精确、几乎无参数、专为子序列设计，见 [Matrix
    Profile 与 Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md)；
5.  评估使用时间序列专用基准与指标，见 [基准 TSB-AD
    与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)；
6.  报警量大时配合降噪，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。

## Reference

  - [Breunig, Kriegel, Ng, Sander, LOF: Identifying Density-Based Local
    Outliers (SIGMOD 2000)](https://doi.org/10.1145/335191.335388)
  - [Ramaswamy, Rastogi, Shim, Efficient algorithms for mining outliers
    from large data sets
    (SIGMOD 2000)](https://doi.org/10.1145/342009.335437)
  - [Liu, Ting, Zhou, Isolation Forest
    (ICDM 2008)](https://doi.org/10.1109/ICDM.2008.17)
  - [scikit-learn Outlier
    detection](https://scikit-learn.org/stable/modules/outlier_detection.html)
