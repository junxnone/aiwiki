-----

| Title     | ML Tasks TimeSeries ML Clustering                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:47:34Z`                                 |
| Updated @ | `2026-12-03T03:47:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1266) |

-----

# 时间序列聚类与原型

**聚类**把一批时间序列按相似性分成若干组，用于**客群/设备分型、异常模式发现、数据探索、分组建模**。相比表格聚类，时间序列聚类有两个独有的问题：①**相似性怎么定义**（形状、相位、尺度）；②**簇的"中心"怎么表示**（不能简单取逐点平均）。相似度见
[kNN 与 动态时间规整 DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)。

## 三步框架

``` mermaid
flowchart LR
    S["N 条序列"] --> R["表示 原始 特征 嵌入"]
    R --> D["相似度 欧氏 DTW 相关 特征距离"]
    D --> A["聚类算法 kmeans 层次 谱 DBSCAN"]
    A --> P["原型 簇中心 DBA 或 medoid"]
```

图中：先选序列表示，再选相似度，最后选聚类算法并生成簇原型。结论：**表示与距离**的选择比聚类算法本身更决定结果。

## 表示与相似度

| 方式                 | 说明                                                                                            | 适用                                                                 |
| ------------------ | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **原始序列 + 欧氏**      | 逐点比较，要求等长对齐                                                                                   | 相位固定、尺度一致                                                          |
| **z-score + 欧氏**   | 去除水平与幅度，只比形状                                                                                  | 关注形状                                                               |
| **相关距离**           | $d=\\sqrt{2(1-\\rho)}$，$\\rho$ 为皮尔逊相关                                                         | 关注同升同降                                                             |
| **DTW**            | 弹性对齐                                                                                          | 有相位/速度差异                                                           |
| **soft-DTW / DBA** | 可微与均值                                                                                         | 求原型                                                                |
| **特征向量**           | tsfresh / catch22 后聚类，见 [tsfresh 与 catch22 特征](1263_ML_Tasks_TimeSeries_ML_TsfreshCatch22.md) | 不等长、噪声大                                                            |
| **深度嵌入**           | 自监督表示（TS2Vec 等）后聚类                                                                            | 大规模、复杂模式，见 [TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md) |
| 谱表示                | 傅里叶系数 / 周期图                                                                                   | 周期性为主                                                              |
| 模型参数               | 每条序列拟合 AR/ETS，聚类参数                                                                            | 序列特性由模型刻画                                                          |

皮尔逊相关与欧氏距离的关系（对 z-score 标准化后的序列，长度 $n$）：

$$ d\_{\\text{Euclid}}^2=2n,(1-\\rho) $$

其中：

  - $d\_{\\text{Euclid}}$：两条 z-score 序列的欧氏距离；
  - $n$：序列长度；$\\rho$：皮尔逊相关系数；
  - 表明：对 z-score 序列，**欧氏距离与相关性等价**（单调关系）——所以先标准化再用欧氏，就是"按形状聚类"。

## 聚类算法

| 算法                     | 特点                     | 注意                                                  |
| ---------------------- | ---------------------- | --------------------------------------------------- |
| **k-means（欧氏）**        | 快、需要指定 $k$             | 簇中心是逐点平均，**相位错位时会被抹平**                              |
| **k-means + DTW（DBA）** | 用 DTW 距离与 DBA 求中心      | 慢，但更贴合形状                                            |
| **k-medoids / PAM**    | 中心取实际序列                | 任意距离，更稳健                                            |
| **层次聚类**               | 树状图，无需预设 $k$，任意距离      | $O(N^2)$ 内存                                         |
| **谱聚类**                | 基于相似度图                 | 适合非凸簇                                               |
| **DBSCAN / HDBSCAN**   | 基于密度，可识别噪声             | 距离阈值敏感                                              |
| **k-Shape**            | 基于**互相关**的形状距离（SBD）与中心 | 尺度/平移不变，速度快                                         |
| **深度聚类**               | 编码器 + 聚类损失             | 见 [自监督表示学习](0607_ML_Tasks_TimeSeries_Generative.md) |

**簇原型（prototype）**：

  - 欧氏下是逐点均值；
  - **DBA（DTW Barycenter Averaging）**：迭代地把各序列与当前中心做 DTW
    对齐，再对**对齐后的点**取均值，得到保持形状的"重心"；
  - **medoid**：簇内到其他序列平均距离最小的真实序列，可解释；
  - **k-Shape 的形状提取**：用互相关对齐后做特征分解得到中心。

## 评估

| 方法       | 说明                                                                                    |
| -------- | ------------------------------------------------------------------------------------- |
| 内部指标     | 轮廓系数（silhouette）、Davies-Bouldin、肘部法选 $k$（用与聚类相同的距离计算）                                 |
| 外部指标     | 有标签时：ARI、NMI、纯度（UCR 数据集常用），见 [UCR UEA 时序数据集](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md) |
| 稳定性      | 重采样/不同初始化是否稳定                                                                         |
| **业务解释** | 簇原型画出来，领域专家能否命名（如"工作日双峰型""夜间型"）                                                       |

## 代码

``` python
import numpy as np
from tslearn.clustering import TimeSeriesKMeans, silhouette_score
from tslearn.preprocessing import TimeSeriesScalerMeanVariance

X = TimeSeriesScalerMeanVariance().fit_transform(Xraw)           # 每条序列 z-score

for k in [2, 3, 4, 5]:
    km = TimeSeriesKMeans(n_clusters=k, metric="dtw", max_iter=20,
                          metric_params={"global_constraint": "sakoe_chiba", "sakoe_chiba_radius": 5}, random_state=0)
    labels = km.fit_predict(X)
    print(k, silhouette_score(X, labels, metric="dtw"))

centers = km.cluster_centers_                                     # DBA 原型，可直接画出

# k-Shape
from tslearn.clustering import KShape
ks = KShape(n_clusters=3, random_state=0).fit(X)

# 特征聚类
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler
km2 = KMeans(n_clusters=4, n_init=10).fit(StandardScaler().fit_transform(feature_matrix))
```

## 应用与实践

1.  **分组建模**：把序列聚成若干类，每类训练一个全局模型，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)；
2.  **新序列冷启动**：找最近簇，借用簇原型做预测；
3.  **异常发现**：远离所有簇中心的序列/子序列是可疑对象，见 [Matrix Profile 与
    Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md)；
4.  **用电/用户画像**：典型日负荷曲线聚类，见
    [能源负荷与新能源预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)；
5.  **聚类窗口**（子序列聚类）：注意相邻窗口高度重叠，会得到近似正弦的无意义簇（Keogh
    的"子序列聚类无意义"警告），应只聚类**非重叠**窗口或用
    motif 方法；
6.  超参数 $k$ 缺少绝对标准，结合内部指标与业务解释；
7.  大规模：先降维/特征化或用 mini-batch，常用 `tslearn`、`sktime`、`aeon`，见 [tsai 与
    tslearn](1324_ML_Tasks_TimeSeries_Tools_tsaitslearn.md)。

## Reference

  - [Paparrizos & Gravano, k-Shape: Efficient and Accurate Clustering of
    Time Series (SIGMOD 2015)](https://doi.org/10.1145/2723372.2737793)
  - [Petitjean, Ketterlin, Gançarski, A global averaging method for
    dynamic time warping, with applications to clustering (Pattern
    Recognition, 2011)](https://doi.org/10.1016/j.patcog.2010.09.013)
  - [Keogh & Lin, Clustering of time-series subsequences is meaningless
    (KAIS, 2005)](https://doi.org/10.1007/s10115-004-0172-7)
  - [Aghabozorgi et al., Time-series clustering - A decade review
    (Information
    Systems, 2015)](https://doi.org/10.1016/j.is.2015.04.007)
