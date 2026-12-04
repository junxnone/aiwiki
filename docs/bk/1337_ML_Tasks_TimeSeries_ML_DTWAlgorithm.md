-----

| Title     | ML Tasks TimeSeries ML DTWAlgorithm                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T02:52:57Z`                                 |
| Updated @ | `2026-12-04T02:52:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1337) |

-----

# DTW 算法与约束

[kNN 与 动态时间规整 DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md) 介绍了 DTW 的用途与
1NN-DTW
分类。本文深入**算法本身**：动态规划的细节、步进模式、窗口约束对精度与速度的影响、下界剪枝（LB\_Kim、LB\_Keogh、LB\_Improved）、提前终止、导数
DTW、**soft-DTW** 的可微形式，以及如何选择窗口与实现高效版本。

## 动态规划

设 $\\mathbf a\\in\\mathbb R^{n}$、$\\mathbf b\\in\\mathbb R^{m}$，局部代价
$c(i,j)=(a\_i-b\_j)^2$。累计代价矩阵：

$$ D(i,j)=c(i,j)+\\min\\bigl{D(i-1,j-1),\\ D(i-1,j),\\
D(i,j-1)\\bigr},\\qquad D(0,0)=0,\\ D(i,0)=D(0,j)=\\infty $$

其中 $D(i,j)$ 为对齐 $\\mathbf a\_{1:i}$ 与 $\\mathbf b\_{1:j}$
的最小累计代价；三项依次是对角（一一匹配）、纵向（$a\_i$ 与更多 $b$
匹配）、横向。最终 $\\text{DTW}(\\mathbf a,\\mathbf
b)=\\sqrt{D(n,m)}$，通过**回溯**得到规整路径 $\\pi$。

``` mermaid
flowchart LR
    S["D 0 0 起点"] --> M["逐行逐列 填表 取三个前驱最小值"]
    M --> E["D n m 终点"]
    E --> P["回溯 得到 对齐路径"]
```

图中：从起点逐格填累计代价表，到终点后回溯得到对齐路径。结论：时间与空间都是 $O(nm)$，仅要距离值时可用**滚动数组**把空间降到
$O(\\min(n,m))$。

## 路径约束

| 约束                 | 含义                      |
| ------------------ | ----------------------- |
| 边界                 | 路径从 $(1,1)$ 到 $(n,m)$   |
| 单调                 | $i,j$ 不回退               |
| 连续                 | 每步只前进到相邻格               |
| **窗口（global）**     | 路径限制在带内，限制弹性            |
| **斜率（local，步进模式）** | 限制连续水平/垂直步数，避免"一点对应一大段" |

### Sakoe-Chiba 带

限制 $\\lvert i-j\\rvert\\le r$（$r$ 为半径，常取序列长度的 $5%\\sim10%$）：

$$ D(i,j)=\\infty\\quad\\text{若}\\ \\lvert i-j\\rvert\>r $$

其中 $r=0$ 退化为欧氏距离，$r\\ge\\max(n,m)$ 为无约束 DTW。窗口的作用：①**降复杂度**到
$O(n,r)$；②**防止病态对齐**（一个点被拉伸匹配很长段），常使**分类精度上升**；③窗口太小则灵活性不足。窗口 $r$
用训练集留一交叉验证选择。

### Itakura 平行四边形与步进模式

Itakura 约束斜率范围；对称/非对称**步进模式**（如 symmetric2、Rabiner-Juang
类型）给不同路径权重，使距离在序列长度不同时更可比。常见做法：对"水平/垂直步"的代价加权，或把总代价除以路径长度归一化。

## 变体

| 变体                  | 思路                             | 用途                                                        |
| ------------------- | ------------------------------ | --------------------------------------------------------- |
| **DDTW**（导数 DTW）    | 对一阶导数（估计的斜率）做 DTW              | 抗纵向偏移，关注形状变化，避免"奇异点对齐"                                    |
| **WDTW**            | 对路径偏离对角线加权罚                    | 抑制过度弯曲                                                    |
| **多变量 DTW**         | 独立 DTW（逐维相加）或依赖 DTW（向量欧氏做局部代价） | 多通道                                                       |
| **子序列 DTW（SPRING）** | 放松边界，在长序列中找最佳匹配段               | 流式模式匹配                                                    |
| **FastDTW**         | 多分辨率粗化+细化的近似                   | 近似、对长序列提速（精度略损，某些情况不及精确+窗口）                               |
| **DTW 重心 DBA**      | 对一组序列求平均                       | 聚类中心，见 [聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md) |
| **soft-DTW**        | 可微松弛，用于梯度学习                    | 深度模型损失                                                    |

## 下界与剪枝：最近邻加速

在 1NN 搜索中，若能用**便宜的下界** $LB\\le\\text{DTW}$ 排除候选，就可以跳过昂贵的 DTW。

### LB\_Kim

只比较首、尾、最小/最大等少数点，$O(1)$：

$$ LB\_{\\text{Kim}}=\\sqrt{(a\_1-b\_1)^2+(a\_n-b\_m)^2} $$

其中 $a\_1,b\_1$ 为首点，$a\_n,b\_m$ 为尾点（对 z 归一化序列有效）；非常弱但极便宜，作第一级过滤。

### LB\_Keogh

对查询序列 $\\mathbf q$ 构造**包络**（半径 $r$ 内的上下界）：

$$ U\_i=\\max\_{\\lvert j-i\\rvert\\le r}q\_j,\\qquad
L\_i=\\min\_{\\lvert j-i\\rvert\\le r}q\_j,\\qquad
LB\_{\\text{Keogh}}(\\mathbf q,\\mathbf
c)=\\sqrt{\\sum\_{i}\\begin{cases}(c\_i-U\_i)^2,\&c\_i\>U\_i\\(c\_i-L\_i)^2,\&c\_i\<L\_i\\0,&\\text{否则}\\end{cases}}
$$

其中 $\\mathbf c$ 为候选序列。含义：候选落在查询包络之外的部分，**无论如何弯曲**都至少产生这么多代价。复杂度
$O(n)$，包络可 $O(n)$ 预计算。$LB\_{\\text{Keogh}}\\le\\text{DTW}$
严格成立（等长序列、同一窗口）。

### 级联与提前终止

典型的 **UCR Suite** 流程：

1.  **LB\_Kim**（$O(1)$）→ 若 $\\ge$ 当前最优距离 $d\_{\\text{best}}$，丢弃；
2.  **LB\_Keogh**（$O(n)$）→ 同上；
3.  **反向 LB\_Keogh**（互换查询与候选）；
4.  **LB\_Improved**：用投影后的序列再算一次，更紧；
5.  通过全部过滤的才计算 **DTW**，且在填表时若某行最小值已 $\\ge d\_{\\text{best}}$
    就**提前终止（early abandon）**。

这些技巧使 1NN-DTW 在大数据上可提速几个数量级且结果**精确**。

## soft-DTW

DTW 中的 $\\min$ 不可导。soft-DTW（Cuturi & Blondel, 2017）用**软最小**替代：

$$
\\text{softmin}*\\gamma(x\_1,\\dots,x\_k)=-\\gamma\\ln\\sum*{i}e^{-x\_i/\\gamma},\\qquad
\\text{sDTW}*\\gamma(\\mathbf a,\\mathbf b)=D*\\gamma(n,m) $$

其中 $\\gamma\>0$ 为平滑参数；$\\gamma\\to0$ 恢复
DTW。可微，可作为**训练损失**（序列预测、对齐学习），也用于求
DBA 重心。注意：soft-DTW 可能为负，且计算与空间 $O(nm)$，常用 GPU/CUDA
实现；预测里用它可缓解对点对点对齐的过度惩罚（对相位误差更宽容），与
MSE 的对比见 [MAE MSE RMSE
与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)。

## 代码

``` python
import numpy as np

def dtw(a, b, r=None):
    n, m = len(a), len(b); r = max(n, m) if r is None else r
    D = np.full((n + 1, m + 1), np.inf); D[0, 0] = 0.0
    for i in range(1, n + 1):
        lo, hi = max(1, i - r), min(m, i + r)
        for j in range(lo, hi + 1):
            c = (a[i - 1] - b[j - 1]) ** 2
            D[i, j] = c + min(D[i - 1, j - 1], D[i - 1, j], D[i, j - 1])
    return np.sqrt(D[n, m])

def envelope(q, r):
    n = len(q); U = np.empty(n); L = np.empty(n)
    for i in range(n):
        seg = q[max(0, i - r):min(n, i + r + 1)]
        U[i], L[i] = seg.max(), seg.min()
    return U, L

def lb_keogh(U, L, c):
    d = np.where(c > U, c - U, np.where(c < L, L - c, 0.0))
    return np.sqrt(np.sum(d ** 2))

def nn_search(q, cands, r):
    U, L = envelope(q, r); best, bi = np.inf, -1
    for k, c in enumerate(cands):
        if lb_keogh(U, L, c) >= best: continue            # 下界剪枝
        d = dtw(q, c, r)
        if d < best: best, bi = d, k
    return bi, best

# 生产：用 tslearn.metrics.dtw / dtaidistance（C 实现）/ numba 加速
```

## 实务建议

1.  **先 z 归一化**再算 DTW（下界在归一化序列上最有效），见 [归一化
    RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)；
2.  窗口 $r$ 从 5%～10% 起，用留一交叉验证选择；
3.  大规模最近邻用 **UCR Suite 级联**或 `dtaidistance`、`aeon` 的优化实现；
4.  与 ROCKET 类方法对比：DTW 推理慢但无需训练，ROCKET 更快更准，见 [MiniRocket 与
    MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)；
5.  需要在神经网络里用对齐损失时选 soft-DTW，注意 $\\gamma$ 与数值稳定；
6.  DTW 异常检测见 [距离与密度方法 LOF
    kNN](1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity.md)。

## Reference

  - [Sakoe & Chiba, Dynamic programming algorithm optimization for
    spoken word recognition (IEEE
    TASSP, 1978)](https://doi.org/10.1109/TASSP.1978.1163055)
  - [Keogh & Ratanamahatana, Exact indexing of dynamic time warping
    (KAIS, 2005)](https://doi.org/10.1007/s10115-004-0154-9)
  - [Rakthanmanon et al., Searching and Mining Trillions of Time Series
    Subsequences under Dynamic Time Warping
    (KDD 2012)](https://doi.org/10.1145/2339530.2339576)
  - [Cuturi & Blondel, Soft-DTW: a Differentiable Loss Function for
    Time-Series (ICML 2017,
    arXiv 1703.01541)](https://arxiv.org/abs/1703.01541)
  - [Keogh & Pazzani, Derivative Dynamic Time Warping
    (SDM 2001)](https://doi.org/10.1137/1.9781611972719.1)
