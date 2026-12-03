-----

| Title     | ML Tasks TimeSeries Deep STGNN                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:54:00Z`                                 |
| Updated @ | `2026-12-03T03:54:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1283) |

-----

# 图时空模型 STGCN 与 Graph WaveNet

很多多变量时间序列背后有**空间/拓扑结构**：路网上的交通传感器、电网节点、气象站、脑电电极。这些变量之间的依赖不是任意的"全连接"，而是由**图**决定（相邻道路流量相互影响）。**时空图神经网络（Spatio-Temporal
GNN）**把**图卷积**（建模空间依赖）与**时间卷积/循环**（建模时间依赖）结合，是交通预测等领域的主流。与通道独立的对比见
[通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)。

## 问题设定

给定图 $\\mathcal G=(\\mathcal V,\\mathcal E,A)$：$N$ 个节点、邻接矩阵
$A\\in\\mathbb R^{N\\times N}$；节点特征序列 $X\\in\\mathbb R^{T\\times
N\\times F}$。目标：预测未来 $H$ 步 $\\hat Y\\in\\mathbb R^{H\\times N}$。

``` mermaid
flowchart LR
    X["节点时间序列 T 乘 N 乘 F"] --> ST1["时空块 时间卷积"]
    ST1 --> ST2["时空块 图卷积"]
    ST2 --> ST3["时空块 时间卷积"]
    ST3 --> O["输出 H 步 每节点"]
    A["邻接矩阵 A 先验或学习"] --> ST2
```

图中：时空块交替使用时间卷积与图卷积，邻接矩阵提供空间结构。结论：**"时间-空间-时间"三明治**结构是 STGNN 的基本形态。

## 图卷积基础

**GCN** 的一层（Kipf & Welling）：

$$ H^{(l+1)}=\\sigma\\Bigl(\\tilde D^{-1/2}\\tilde A\\tilde
D^{-1/2}H^{(l)}W^{(l)}\\Bigr),\\qquad \\tilde A=A+I $$

其中：

  - $H^{(l)}\\in\\mathbb R^{N\\times d}$：第 $l$ 层的节点表示；$W^{(l)}$：可学习权重；
  - $\\tilde A=A+I$：加自环的邻接矩阵；$\\tilde D$：其度矩阵（对角阵，$\\tilde
    D\_{ii}=\\sum\_j\\tilde A\_{ij}$）；
  - $\\tilde D^{-1/2}\\tilde A\\tilde
    D^{-1/2}$：对称归一化，使每个节点聚合其**邻居（含自己）表示的加权平均**；
  - 扩散卷积（DCRNN）用随机游走转移矩阵的 $K$
    阶多项式，表达**扩散过程**：$\\sum\_{k=0}^{K}\\theta\_k
    P^{k}X$。

## STGCN

**STGCN**（Yu, Yin, Zhu, IJCAI 2018）：

| 组成        | 说明                                       |
| --------- | ---------------------------------------- |
| **时空卷积块** | 门控时间卷积（GLU）→ 图卷积（Chebyshev/一阶近似）→ 门控时间卷积 |
| 时间部分      | 一维卷积（非 RNN），**并行、快**                     |
| 空间部分      | 谱图卷积                                     |
| 输出层       | 时间卷积 + 全连接                               |
| 邻接        | **预定义**（按传感器距离的高斯核）                      |
| 优点        | 全卷积，训练快于 DCRNN                           |

## Graph WaveNet

**Graph WaveNet**（Wu et al., IJCAI 2019）改进点：

| 改进          | 说明                                                                                                                                                       |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **自适应邻接矩阵** | 学习节点嵌入 $E\_1,E\_2\\in\\mathbb R^{N\\times c}$，$\\tilde A\_{\\text{adp}}=\\text{softmax}\\bigl(\\text{ReLU}(E\_1E\_2^{\\top})\\bigr)$，**不需要预定义图**，可发现隐含依赖 |
| **膨胀因果卷积**  | 采用 WaveNet 的时间模块，指数增长感受野，见 [WaveNet](1279_ML_Tasks_TimeSeries_Deep_WaveNet.md)、[因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md)               |
| **扩散图卷积**   | $\\sum\_{k=0}^{K}P\_f^{k}XW\_{k1}+P\_b^{k}XW\_{k2}+\\tilde A\_{\\text{adp}}^{k}XW\_{k3}$，同时用前向/后向转移与自适应矩阵                                                |
| 跳跃连接        | 多层输出聚合                                                                                                                                                   |

自适应邻接的含义：

$$ \\tilde
A\_{\\text{adp}}=\\text{SoftMax}\\bigl(\\text{ReLU}(E\_1E\_2^{\\top})\\bigr)
$$

其中 $E\_1$（源嵌入）、$E\_2$（目标嵌入）是可学习的节点嵌入；$E\_1E\_2^{\\top}$ 的 $(i,j)$ 项衡量"节点
$i$ 对 $j$ 的影响强度"；ReLU 去掉负的关联，SoftMax 按行归一化。

## 其他代表模型

| 模型                 | 要点                                                                                |
| ------------------ | --------------------------------------------------------------------------------- |
| **DCRNN**（Li 2018） | 扩散卷积 + GRU（编码器-解码器），见 [LSTM 与 GRU 预测基线](1277_ML_Tasks_TimeSeries_Deep_LSTMGRU.md) |
| **ASTGCN**         | 时空注意力                                                                             |
| **GMAN**           | 图多注意力网络                                                                           |
| **MTGNN**（Wu 2020） | 学习图结构 + 混合跳卷积                                                                     |
| **AGCRN**          | 节点自适应参数 + 学习图                                                                     |
| **GTS、STEP**       | 离散图结构学习/预训练                                                                       |
| **STID**           | 极简 MLP + 时空身份嵌入，击败许多复杂 STGNN                                                      |

最后一条值得注意：和 [MLP 与 Transformer
之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md) 类似，一个只有 **MLP
+ 节点/时间嵌入**的简单模型 STID 在交通基准上与复杂 STGNN 相当，提示**节点身份区分**才是关键。

## 数据集与评估

| 数据集                 | 内容                                     | 规模                                                                |
| ------------------- | -------------------------------------- | ----------------------------------------------------------------- |
| **METR-LA**         | 洛杉矶高速公路速度                              | 207 传感器，5 分钟                                                      |
| **PEMS-BAY**        | 湾区速度                                   | 325 传感器                                                           |
| **PEMS03/04/07/08** | 加州流量                                   | 170\~883 节点                                                       |
| 评估                  | MAE、RMSE、MAPE，预测 15/30/60 分钟（3/6/12 步） | 见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md) |

基准数据集与协议见 [LTSF
长期预测基准数据集](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)（长期预测）与交通基准（短期）；缺失值（传感器故障）常用掩码损失（masked
MAE），见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

## 代码

``` python
import torch, torch.nn as nn, torch.nn.functional as F

class AdaptiveGraphConv(nn.Module):
    def __init__(self, N, cin, cout, emb=10, K=2):
        super().__init__()
        self.e1, self.e2 = nn.Parameter(torch.randn(N, emb)), nn.Parameter(torch.randn(N, emb))
        self.K = K
        self.lin = nn.Linear(cin * (K + 1), cout)
    def forward(self, x):                                   # x: (B, N, C)
        A = F.softmax(F.relu(self.e1 @ self.e2.T), dim=1)   # 自适应邻接 (N, N)
        out, h = [x], x
        for _ in range(self.K):
            h = A @ h                                       # 图上扩散一步
            out.append(h)
        return self.lin(torch.cat(out, -1))

# 时间模块：膨胀因果卷积（见 CausalConv1d），堆叠 "时间卷积 → 图卷积" 组成时空块
```

## 实务建议

1.  路网/电网等有**明确拓扑**时用 STGNN；变量间无明确图时，先用 CI 基线或学习图；
2.  先试 **STID/MLP + 节点嵌入** 等简单基线；
3.  图的质量决定上限：距离阈值、相关性图、可学习图，注意**图随时间变化**（事故、施工）；
4.  大图（上万节点）需子图采样或线性化图卷积；
5.  统一用掩码损失处理缺失；
6.  多步预测的评估注意各 horizon 分别报告，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

  - [Yu, Yin, Zhu, Spatio-Temporal Graph Convolutional Networks: A Deep
    Learning Framework for Traffic Forecasting (IJCAI 2018,
    arXiv 1709.04875)](https://arxiv.org/abs/1709.04875)
  - [Wu et al., Graph WaveNet for Deep Spatial-Temporal Graph Modeling
    (IJCAI 2019, arXiv 1906.00121)](https://arxiv.org/abs/1906.00121)
  - [Li, Yu, Shahabi, Liu, Diffusion Convolutional Recurrent Neural
    Network (ICLR 2018,
    arXiv 1707.01926)](https://arxiv.org/abs/1707.01926)
  - [Shao et al., Spatial-Temporal Identity: A Simple yet Effective
    Baseline for Multivariate Time Series Forecasting (CIKM 2022,
    arXiv 2208.05233)](https://arxiv.org/abs/2208.05233)
  - [Kipf & Welling, Semi-Supervised Classification with Graph
    Convolutional Networks (ICLR 2017,
    arXiv 1609.02907)](https://arxiv.org/abs/1609.02907)
