-----

| Title     | ML Tasks TimeSeries ML MatrixProfile                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:54Z`                                 |
| Updated @ | `2026-12-03T03:40:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1264) |

-----

# Matrix Profile 与 Shapelet

两类**基于子序列**的时间序列方法：**Matrix Profile**
以"每个子序列与其最近邻的距离"一次性回答**异常（discord）**与**重复模式（motif）**；**Shapelet**
寻找**最能区分类别的局部子序列**，既是分类器又给出可解释的"判别形状"。二者共同的基础是**子序列距离**，见 [kNN 与 动态时间规整
DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)。

## Matrix Profile

对长度 $n$ 的序列 $T$，取所有长度为 $m$ 的**子序列** $T\_{i,m}$（$n-m+1$
个）。对每个子序列找它在序列中的**最近邻**（**排除平凡匹配**，即相邻重叠的位置），距离记入
**Matrix Profile** $P$：

$$ P\_i=\\min\_{j:\\ \\lvert i-j\\rvert\>m/4}\\
d\\bigl(T\_{i,m},,T\_{j,m}\\bigr),\\qquad d(\\mathbf x,\\mathbf
y)=\\sqrt{\\sum\_{k=1}^{m}\\Bigl(\\frac{x\_k-\\mu\_x}{\\sigma\_x}-\\frac{y\_k-\\mu\_y}{\\sigma\_y}\\Bigr)^2}
$$

其中：

  - $m$：子序列长度（**唯一的主要参数**）；
  - $P\_i$：位置 $i$ 的子序列与全序列中其他子序列的最小**z 归一化欧氏距离**；
  - $\\lvert i-j\\rvert\>m/4$：**排除区**，避免与自身重叠的子序列匹配；
  - 同时记录**索引** $I\_i=\\arg\\min\_j d(\\cdot)$，指出最近邻位置；
  - z 归一化使距离对**幅度与偏移**不敏感，只比较形状。

读法：

| $P\_i$ 的值 | 含义                             |
| --------- | ------------------------------ |
| **很小**（谷） | 有一个几乎相同的子序列 → **重复模式（motif）**  |
| **很大**（峰） | 全序列找不到相似的子序列 → **异常（discord）** |

``` mermaid
flowchart LR
    T["序列 T"] --> S["切出所有长度 m 的子序列"]
    S --> D["计算两两 z 归一化距离"]
    D --> P["每个子序列取最近邻距离 形成 P"]
    P --> M["P 的最小值位置 motif 重复模式"]
    P --> A["P 的最大值位置 discord 异常"]
```

图中：对所有子序列求最近邻距离，得到 $P$，谷对应 motif，峰对应
discord。结论：一条曲线同时给出**异常**与**重复结构**，且**几乎无需调参**（只需窗口
$m$）。

### 计算算法

| 算法            | 复杂度             | 说明                     |
| ------------- | --------------- | ---------------------- |
| 朴素            | $O(n^2m)$       | 太慢                     |
| **STAMP**     | $O(n^2\\log n)$ | 用 FFT 加速，任意时刻可得近似      |
| **STOMP**     | $O(n^2)$        | 利用相邻距离的递推，**与 $m$ 无关** |
| **SCRIMP++**  | $O(n^2)$        | 随时可中止，给出近似             |
| **GPU-STUMP** | 大幅加速            | 亿级序列                   |
| **流式 STUMPI** | 增量更新            | 在线异常检测                 |

递推核心（相邻对角线上的点积可 $O(1)$ 更新）：

$$ QT\_{i,j}=QT\_{i-1,j-1}-t\_{i-1}t\_{j-1}+t\_{i+m-1}t\_{j+m-1} $$

其中 $QT\_{i,j}$ 是子序列 $T\_{i,m}$ 与 $T\_{j,m}$ 的点积，$t\_k$ 为序列第 $k$
个值；由点积与均值/方差可直接得到 z 归一化距离。

### 应用

| 应用                        | 做法                                                                                      |
| ------------------------- | --------------------------------------------------------------------------------------- |
| **异常检测（discord）**         | 取 $P$ 最大的位置，见 [Matrix Profile 子序列异常](1302_ML_Tasks_TimeSeries_Anomaly_MatrixProfile.md) |
| **Motif 发现**              | 取 $P$ 最小的若干位置，用于模式挖掘（如心电重复搏动）                                                           |
| 语义分割（FLUSS）               | 基于最近邻箭头交叉数找状态切换点                                                                        |
| AB-join                   | 比较两条序列的相似子序列（如两台设备）                                                                     |
| 时序链（time series chains）   | 渐变的模式演化                                                                                 |
| 多维 Matrix Profile（mSTAMP） | 多变量联合                                                                                   |

## Shapelet

**Shapelet**（Ye & Keogh, 2009）：能最好地区分类别的**子序列**。分类时，计算序列到 shapelet
的**最小距离**：若该类的序列包含这个形状，则距离小。

$$ \\text{dist}(\\mathbf s,\\mathbf x)=\\min\_{j}\\ d\\bigl(\\mathbf
s,\\ \\mathbf x\_{j:j+\\lvert\\mathbf s\\rvert-1}\\bigr) $$

其中：

  - $\\mathbf s$：候选 shapelet（长度 $\\lvert\\mathbf s\\rvert$）；$\\mathbf
    x$：一条序列；
  - $\\mathbf x\_{j:j+\\lvert\\mathbf s\\rvert-1}$：$\\mathbf x$ 上从 $j$
    开始的同长度滑窗；
  - 距离越小，说明序列**局部**包含该形状；
  - 判别力用**信息增益**（按距离阈值划分后，类别纯度的提升）评估。

### 发现与使用

| 方式                     | 说明                                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------------- |
| **穷举 + 剪枝**            | 候选量 $O(N n^2)$，需要大量加速                                                                                         |
| **Shapelet Transform** | 选出前 $K$ 个 shapelet，把每条序列映射为 $K$ 维距离向量，再用任意分类器，见 [HIVE-COTE 与区间 字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) |
| **Learning Shapelets** | 把 shapelet 当作可学习参数，用梯度下降联合优化（可微最小池化）                                                                          |
| **随机 Shapelet（RDST）**  | 随机采样大量 shapelet + 线性分类器，速度与精度兼备                                                                               |
| 可解释性                   | 可视化 shapelet 与其匹配位置，解释"为什么属于该类"                                                                               |

典型例子：区分"健康 vs 故障"的振动波形，shapelet 就是故障特有的**局部冲击形状**。

## 比较

| 方法             | 任务              | 是否监督 | 输出          | 优点          | 局限                                                                            |
| -------------- | --------------- | ---- | ----------- | ----------- | ----------------------------------------------------------------------------- |
| Matrix Profile | 异常 / motif / 分割 | 无监督  | 每个位置的距离值    | 参数极少、精确、可解释 | 窗口 $m$ 需合理；$O(n^2)$；多维、多尺度处理复杂                                                |
| Shapelet       | 分类              | 监督   | 判别子序列 + 分类器 | 可解释的局部形状    | 搜索代价高；需标签                                                                     |
| 1NN-DTW        | 分类              | 监督   | 最近类别        | 简单          | 整体匹配，忽视局部                                                                     |
| ROCKET         | 分类              | 监督   | 类别          | 快且准         | 可解释性差，见 [MiniRocket 与 MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md) |

## 代码

``` python
import numpy as np
import stumpy

T = np.random.randn(5000)
T[2000:2050] += 5 * np.sin(np.linspace(0, 6, 50))        # 注入异常
m = 50
mp = stumpy.stump(T, m)                                   # 列 0: 距离, 列 1: 最近邻索引
P = mp[:, 0].astype(float)

discord_idx = int(np.argmax(P))                            # 异常
motif_idx = int(np.argmin(P))                              # 重复模式
print(discord_idx, P[discord_idx], motif_idx, mp[motif_idx, 1])

# 流式增量
stream = stumpy.stumpi(T[:1000], m)
for x in T[1000:1100]:
    stream.update(x)

# Shapelet：tslearn 的 Learning Shapelets
from tslearn.shapelets import LearningShapelets, grabocka_params_to_shapelet_size_dict
sizes = grabocka_params_to_shapelet_size_dict(n_ts=Xtr.shape[0], ts_sz=Xtr.shape[1], n_classes=2, l=0.1, r=2)
ls = LearningShapelets(n_shapelets_per_size=sizes, max_iter=200).fit(Xtr, ytr)
```

## 实务建议

1.  **选窗口 $m$**：取领域内"一个完整模式"的长度（心跳周期、设备工作周期）；可以多个 $m$ 比较；
2.  Matrix Profile 对噪声较稳健，但**高噪声或非平稳**序列可先平滑/去趋势，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
3.  异常检测用 discord 时要确认**异常是否出现过两次**——重复出现的异常不会成为 discord；
4.  评价异常检测别被"点调整"误导，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)；
5.  大规模用 GPU 或 SCRIMP++，在线用 STUMPI；
6.  分类需要**可解释性**时选 shapelet，需要**精度**时选 ROCKET 家族。

## Reference

  - [Yeh et al., Matrix Profile I: All Pairs Similarity Joins for Time
    Series (ICDM 2016)](https://doi.org/10.1109/ICDM.2016.0179)
  - [Zhu et al., Matrix Profile II: Exploiting a Novel Algorithm and
    GPUs to Break the One Hundred Million Barrier for Time Series Motifs
    and Joins (ICDM 2016)](https://doi.org/10.1109/ICDM.2016.0085)
  - [Ye & Keogh, Time series shapelets: a new primitive for data mining
    (KDD 2009)](https://doi.org/10.1145/1557019.1557122)
  - [Grabocka et al., Learning time-series shapelets
    (KDD 2014)](https://doi.org/10.1145/2623330.2623613)
  - [STUMPY](https://stumpy.readthedocs.io/)
