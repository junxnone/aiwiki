-----

| Title     | ML Tasks TimeSeries ML DTW                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:33Z`                                 |
| Updated @ | `2026-12-04T02:54:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1260) |

-----

# kNN 与 动态时间规整 DTW

时间序列**分类、聚类、检索与预测**里最朴素也最经典的思路是：**找相似的历史片段**。这需要定义两条序列"相似"的度量。欧氏距离逐点比较，对**时间轴上的轻微错位**（同一形状但相位略偏、速度略不同）非常敏感；**动态时间规整**（Dynamic
Time Warping，DTW）允许在时间轴上**弹性对齐**，是序列相似度的标杆方法。**kNN + DTW** 长期是时间序列分类（UCR
基准）上难以被击败的强基线。数据集见 [Datasets TS](0623_Datasets_TS.md)，分类家族见
[ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)。

## 欧氏距离的局限

两条同样形状但**相位错开**一格的序列，逐点欧氏距离可能很大；而 DTW 把对应点"拉伸/压缩"对齐，距离很小。

``` mermaid
flowchart LR
    A["序列 A 波峰在 t 等于 5"] --> E["欧氏 逐点对齐 距离大"]
    B["序列 B 波峰在 t 等于 7"] --> E
    A --> D["DTW 弹性对齐 距离小"]
    B --> D
```

图中：同一对序列，欧氏距离逐点比较会因相位差而变大，DTW 通过弹性对齐使距离变小。结论：当序列存在**速度/相位变化**时，DTW
更符合"形状相似"的直觉。

## DTW 的定义

给定序列 $\\mathbf a=(a\_1,\\dots,a\_n)$ 与 $\\mathbf
b=(b\_1,\\dots,b\_m)$。**规整路径** $\\pi={(i\_k,j\_k)}$
是满足**边界、单调、连续**的匹配序列。DTW 距离是代价最小的路径：

$$ \\text{DTW}(\\mathbf a,\\mathbf
b)=\\min\_{\\pi}\\sum\_{(i,j)\\in\\pi}\\bigl(a\_i-b\_j\\bigr)^2 $$

用动态规划计算累计代价矩阵 $D$：

$$ D(i,j)=\\bigl(a\_i-b\_j\\bigr)^2+\\min\\bigl{D(i-1,j),\\ D(i,j-1),\\
D(i-1,j-1)\\bigr} $$

其中：

  - $D(i,j)$：对齐 $a\_{1:i}$ 与 $b\_{1:j}$ 的最小累计代价；
  - 三个候选依次对应：$a\_i$ 与 $b\_{j}$ 之前的点重复匹配（$b$ 拉伸）、$b\_j$ 重复匹配（$a$
    拉伸）、对角线匹配；
  - 边界条件 $D(0,0)=0$，$D(i,0)=D(0,j)=\\infty$；最终
    $\\text{DTW}=D(n,m)$（有时取平方根）；
  - 复杂度 $O(nm)$。

## 加速与约束

| 技术                   | 做法                             | 作用                                          |
| -------------------- | ------------------------------ | ------------------------------------------- |
| **Sakoe-Chiba 带**    | 只允许 $\\lvert i-j\\rvert\\le w$ | 限制弹性幅度，**降复杂度到 $O(nw)$**；也常**提升精度**（避免病态对齐） |
| Itakura 平行四边形        | 斜率约束                           | 限制拉伸比                                       |
| **LB\_Keogh 下界**     | 用包络线廉价计算 DTW 的下界，先剪枝           | 最近邻搜索的核心加速                                  |
| LB\_Kim、LB\_Improved | 更紧的下界                          | 级联剪枝                                        |
| FastDTW              | 多分辨率近似                         | 近似，精度略损                                     |
| 提前终止（early abandon）  | 累计超过当前最优就停止                    | 搜索加速                                        |
| UCR Suite            | 上述技巧的集成                        | 亿级子序列精确搜索                                   |
| **DDTW / WDTW**      | 对导数或加权相位惩罚                     | 避免过度弯曲                                      |
| soft-DTW             | 可微分松弛                          | 用于深度学习的损失与聚类                                |

> **延伸阅读**：动态规划细节、窗口与步进约束、LB\_Kim/LB\_Keogh 级联剪枝、soft-DTW 公式与代码，见 [DTW
> 算法与约束](1337_ML_Tasks_TimeSeries_ML_DTWAlgorithm.md)。

## kNN + DTW 分类

**k 近邻**：对待分类序列，计算它到训练集每条序列的 DTW 距离，取最近的 $k$ 条，按多数表决。经验上 $k=1$（1NN-DTW）在
UCR 数据集上表现很强：

| 步骤                   | 说明                                                                            |
| -------------------- | ----------------------------------------------------------------------------- |
| 1\. 归一化              | 每条序列做 z-score，去除水平与幅度差异，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |
| 2\. 选 warping 窗口 $w$ | 用留一交叉验证在训练集选择 $w$（常为长度的 0\~20%）                                               |
| 3\. 最近邻搜索            | 用 LB\_Keogh 等剪枝                                                               |
| 4\. 表决               | 多数投票或距离加权                                                                     |

| 特点 | 说明                                                                                                                                                                                  |
| -- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 优点 | 无需训练；无参数（除 $w$）；直观、可解释（可视化对齐路径）                                                                                                                                                     |
| 缺点 | **推理慢**（要和所有训练序列比较），$O(N\\cdot nm)$；对长序列和大数据集代价高；无法学习"判别性特征"                                                                                                                        |
| 现状 | 精度被 ROCKET、HIVE-COTE 等超越，但 1NN-DTW 仍是**必做基线**，见 [MiniRocket 与 MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)、[HIVE-COTE 与区间 字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) |

## kNN 用于预测

**kNN 预测**（模拟"类比法"）：取最近 $L$ 步窗口，在历史中找 $k$
个最相似的窗口，用其**后续值**的均值/加权平均作预测。适合有**重复模式**的序列（如周期性负荷）。注意：

  - 对**水平**敏感，先对窗口去均值/归一化再比较；
  - 相似窗口数量不足时预测不稳；
  - 不外推趋势，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)；
  - 与 KNN 通用原理见 [KNN](0724_ML_OML_KNN.md)。

## DTW 的其他应用

| 应用      | 说明                                                                                                                  |
| ------- | ------------------------------------------------------------------------------------------------------------------- |
| **聚类**  | DTW 距离 + 层次聚类/k-medoids；**DBA**（DTW Barycenter Averaging）求聚类中心，见 [聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md) |
| 相似性检索   | 查询子序列，按 DTW 排序                                                                                                      |
| 异常检测    | 序列与正常原型的 DTW 距离，见 [Matrix Profile 与 Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md)                         |
| 语音/手势识别 | 经典用途：不同说话速度的对齐                                                                                                      |
| 序列对齐    | 多条传感器信号的时间校准                                                                                                        |

注意：DTW **不满足三角不等式**，因此不是严格度量，用度量树（VP-tree）索引要小心。

## 代码

``` python
import numpy as np
from tslearn.metrics import dtw, dtw_path
from tslearn.neighbors import KNeighborsTimeSeriesClassifier
from tslearn.preprocessing import TimeSeriesScalerMeanVariance

a, b = np.sin(np.linspace(0, 6, 100)), np.sin(np.linspace(0.6, 6.6, 100))
print(np.linalg.norm(a - b), dtw(a, b))                        # 欧氏 vs DTW
path, dist = dtw_path(a, b, global_constraint="sakoe_chiba", sakoe_chiba_radius=10)

# 1NN-DTW 分类
Xs = TimeSeriesScalerMeanVariance().fit_transform(Xtrain)
clf = KNeighborsTimeSeriesClassifier(n_neighbors=1, metric="dtw",
                                    metric_params={"global_constraint": "sakoe_chiba", "sakoe_chiba_radius": 10})
clf.fit(Xs, ytrain)
pred = clf.predict(TimeSeriesScalerMeanVariance().fit_transform(Xtest))

# sktime 同样提供 KNeighborsTimeSeriesClassifier(distance="dtw")
```

## 实务建议

1.  **先归一化**再比较；
2.  用 **warping 窗口**限制弹性并提速；
3.  数据量大时用下界剪枝或近似 DTW；
4.  分类先试 1NN-DTW 作为基线，再用 ROCKET 等，见 [tsai 与
    tslearn](1324_ML_Tasks_TimeSeries_Tools_tsaitslearn.md)；
5.  多变量序列：独立 DTW（逐维相加）或依赖 DTW（联合距离）；
6.  异常/漂移检测里的距离，见 [距离与密度方法 LOF
    kNN](1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity.md)。

## Reference

  - [Sakoe & Chiba, Dynamic programming algorithm optimization for
    spoken word recognition
    (1978)](https://doi.org/10.1109/TASSP.1978.1163055)
  - [Keogh & Ratanamahatana, Exact indexing of dynamic time warping
    (KAIS, 2005)](https://doi.org/10.1007/s10115-004-0154-9)
  - [Bagnall et al., The Great Time Series Classification Bake Off
    (DMKD, 2017)](https://doi.org/10.1007/s10618-016-0483-9)
  - [tslearn](https://tslearn.readthedocs.io/)
