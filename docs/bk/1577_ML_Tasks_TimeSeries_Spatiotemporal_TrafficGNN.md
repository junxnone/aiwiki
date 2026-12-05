-----

| Title     | ML Tasks TimeSeries Spatiotemporal TrafficGNN          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:19:14Z`                                 |
| Updated @ | `2026-12-05T05:19:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1577) |

-----

# 交通预测 DCRNN MTGNN AGCRN

**交通预测**是图时空模型最成熟的应用：路网上的每个传感器是一个节点，要预测未来 15/30/60
分钟的**速度或流量**。三个代表模型代表了三种思路：**DCRNN**（扩散卷积
+ GRU，用**已知路网**）、**MTGNN**（**从数据学习图**，多变量通用）、**AGCRN**（**自适应图卷积 +
节点自适应参数**）。公开数据见 [METR-LA 与
PEMS](1381_ML_Tasks_TimeSeries_Data_METRLAPEMS.md)，基础见
[时空数据基础](1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics.md)。

## DCRNN：扩散卷积

把交通流看作路网上的**扩散过程**，扩散卷积考虑**双向**随机游走（上、下游影响）：

$$
H=\\sum\_{k=0}^{K-1}\\Bigl(\\theta\_{k,1}\\bigl(D\_O^{-1}A\\bigr)^{k}+\\theta\_{k,2}\\bigl(D\_I^{-1}A^{\\top}\\bigr)^{k}\\Bigr)X
$$

其中：

  - $A$：路网邻接（距离阈值核加权）；$D\_O,D\_I$：出度与入度对角矩阵，$D\_O^{-1}A$ 为前向转移矩阵
  - $K$：扩散步数；$\\theta\_{k,\\cdot}$：可学习系数；$X$：节点特征
  - 把该扩散卷积嵌入 GRU（替换其中的线性层）并用 Seq2Seq 解码，得到多步预测；训练采用 **scheduled
    sampling**

## MTGNN 与 AGCRN：不依赖预定义图

| 模型            | 图的来源                                                              | 关键设计                            |
| ------------- | ----------------------------------------------------------------- | ------------------------------- |
| DCRNN         | 预定义路网                                                             | 扩散卷积 + GRU + Seq2Seq            |
| Graph WaveNet | 预定义 + **自适应邻接**，见 [STGNN](1283_ML_Tasks_TimeSeries_Deep_STGNN.md) | 扩散图卷积 + 膨胀因果卷积                  |
| **MTGNN**     | **完全学习**的有向单向图                                                    | 图学习层 + 混合跳传播 + 膨胀初始卷积           |
| **AGCRN**     | 由节点嵌入生成的**自适应邻接**                                                 | 节点自适应参数学习（NAPL）+ 数据自适应图生成（DAGG） |

MTGNN/AGCRN 的自适应邻接都可写为基于**节点嵌入** $E\\in\\mathbb{R}^{N\\times d}$：

$$ \\tilde
A=\\mathrm{softmax}\\Bigl(\\mathrm{ReLU}\\bigl(EE^{\\top}\\bigr)\\Bigr),\\qquad
\\Theta\_i=E\_iW\_{\\text{pool}}\\ \\ \\text{(AGCRN 的节点自适应参数)} $$

其中：

  - $E\_i$：节点 $i$ 的可学习嵌入；$\\tilde A$：由嵌入相似度得到的自适应邻接，**行归一化**；$d$：嵌入维度
  - AGCRN 进一步让每个节点有**自己的卷积参数** $\\Theta\_i$（由嵌入通过参数池 $W\_{\\text{pool}}$
    生成），以刻画节点特异的模式
  - MTGNN 则用两组嵌入构造**非对称**邻接并取 top-$k$ 稀疏化，使图有方向

## 实践

1.  **基准陷阱**：METR-LA/PEMS 的**预处理、划分、缺失处理（是否 mask 0
    值）、指标定义**会显著影响数值，对比要统一协议。
2.  **规模**：节点数上千时邻接 $O(N^2)$ 成本高；用稀疏化与分块。
3.  **泛化到新节点**：基于节点嵌入的模型无法直接处理未见节点，需要归纳式方法或空间留出评估，见
    [时空数据基础](1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics.md)。
4.  近年更强的简单基线（如 STID 用时间/节点嵌入的 MLP）说明**节点身份嵌入**很重要，见
    [时间嵌入](1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding.md)。
5.  项目参考 [交通流预测项目](1351_ML_Tasks_TimeSeries_Project_TrafficForecast.md)。

## Reference

  - Li, Yu, Shahabi & Liu, *Diffusion Convolutional Recurrent Neural
    Network: Data-Driven Traffic Forecasting*, ICLR 2018
  - Wu et al., *Connecting the Dots: Multivariate Time Series
    Forecasting with Graph Neural Networks (MTGNN)*, KDD 2020
  - Bai et al., *Adaptive Graph Convolutional Recurrent Network for
    Traffic Forecasting*, NeurIPS 2020
  - Wu et al., *Graph WaveNet for Deep Spatial-Temporal Graph Modeling*,
    IJCAI 2019
