-----

| Title     | ML Tasks TimeSeries Math OptimalTransport              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:41:03Z`                                 |
| Updated @ | `2026-12-04T09:41:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1375) |

-----

# 最优传输与 Wasserstein 距离

比较两个分布（或两条序列）时，常用的 KL 散度、欧氏距离有两个缺点：KL
要求**支撑重叠**，欧氏距离逐点比较，对**平移与形变不敏感**。**最优传输（Optimal
Transport，OT）**与 **Wasserstein
距离**把"一个分布变成另一个所需的最小搬运成本"作为距离，具有**几何意义**，能处理不重叠的支撑，并给出分布间的平滑插值（重心）。在时序里它用于**分布漂移度量、序列对齐（与
DTW 的联系）、概率预测评估、生成模型训练、域适应与聚类重心**。

## 定义

给定分布 $\\mu,\\nu$ 与成本函数 $c(x,y)$（如 $\\lVert x-y\\rVert^p$），**Kantorovich
形式**的 $p$-Wasserstein 距离：

$$ W\_p(\\mu,\\nu)=\\Bigl(\\inf\_{\\gamma\\in\\Pi(\\mu,\\nu)}\\int
c(x,y)^{p},\\mathrm d\\gamma(x,y)\\Bigr)^{1/p} $$

其中 $\\Pi(\\mu,\\nu)$ 是边缘分别为 $\\mu,\\nu$
的所有联合分布（**传输方案**）集合；$\\gamma(x,y)$ 表示从
$x$ 搬运到 $y$ 的质量。直观：沙堆 $\\mu$ 搬成沙堆 $\\nu$ 的最小总搬运量，故又称**推土机距离（EMD）**。

## 一维情形的闭式

对一维分布（时序里的取值分布），最优传输是**排序对齐**：

$$ W\_p(\\mu,\\nu)=\\Bigl(\\int\_0^1\\bigl\\lvert
F\_\\mu^{-1}(u)-F\_\\nu^{-1}(u)\\bigr\\rvert^{p},\\mathrm
du\\Bigr)^{1/p} $$

其中 $F^{-1}$ 为分位数函数。对 $p=1$ 就是**两个累积分布函数之间的面积**：$W\_1=\\int\\lvert
F\_\\mu(x)-F\_\\nu(x)\\rvert\\mathrm dx$。对两组 $n$
个样本，只需把样本排序后逐一配对：$W\_p=(\\frac1n\\sum\_i\\lvert
x\_{(i)}-y\_{(i)}\\rvert^p)^{1/p}$，计算 $O(n\\log n)$。

**与 CRPS 的联系**：CRPS 本质上是预测分布与阶跃分布（真值）的 $W$ 类距离，见 [概率预测评估
CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)。

``` mermaid
flowchart LR
    A["分布 mu"] --> C["传输方案 gamma"]
    B["分布 nu"] --> C
    C --> D["最小总搬运成本 W"]
    D --> E["距离 重心 插值"]
```

图中：从两个分布出发，求最小成本的传输方案，得到距离、重心与插值。结论：Wasserstein
距离不仅给出一个数，还给出**质量如何移动**的方案。

## 性质与对比

| 距离              | 支撑不重叠时         | 对平移          | 几何意义 | 计算       |
| --------------- | -------------- | ------------ | ---- | -------- |
| KL 散度           | 无穷             | 不敏感（要求重叠）    | 信息   | 容易       |
| JS 散度           | 饱和为常数          | 梯度消失         | 信息   | 容易       |
| 总变差             | 饱和             | 不敏感          | 概率差  | 容易       |
| **Wasserstein** | **有限且随距离平滑变化** | **敏感，度量平移量** | 搬运成本 | 一维易，高维昂贵 |
| MMD             | 有限             | 敏感           | 核嵌入  | $O(n^2)$ |

这解释了 **WGAN**：用 Wasserstein 距离训练生成器，即使真实与生成分布支撑不重叠也有有意义的梯度。

## 计算

| 方法                     | 说明                                                             |
| ---------------------- | -------------------------------------------------------------- |
| 线性规划（精确）               | 小规模，$O(n^3\\log n)$                                            |
| **熵正则 OT（Sinkhorn）**   | 加熵项 $\\varepsilon H(\\gamma)$，用 Sinkhorn 迭代，$O(n^2)$ 且可 GPU，可微 |
| 切片 Wasserstein（SW）     | 沿随机一维投影计算再平均，快                                                 |
| 1-Wasserstein 对偶（WGAN） | 用 Lipschitz 函数 critic 估计                                       |

Sinkhorn 的核心：把传输矩阵写成 $\\gamma=\\text{diag}(\\mathbf
u),K,\\text{diag}(\\mathbf v)$，$K\_{ij}=e^{-c\_{ij}/\\varepsilon}$，交替缩放
$\\mathbf u,\\mathbf v$ 使行列和匹配边缘分布。$\\varepsilon$ 越小越接近精确解但越慢、越不稳。

## 在时间序列中的应用

| 应用            | 做法                                                                                                                         |
| ------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **分布漂移度量**    | 训练期与近期窗口的取值分布的 $W\_1$；对尺度有意义，比 KS/PSI 更敏感于平移，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)                 |
| **序列对齐**      | 把序列视为一维分布（质量随时间位置）或在时间轴上的 OT，与 DTW 有联系；**soft-DTW** 与 OT 同属可微对齐，见 [DTW 算法与约束](1337_ML_Tasks_TimeSeries_ML_DTWAlgorithm.md) |
| **时间序列聚类/重心** | Wasserstein 重心作为"平均分布/形状"                                                                                                  |
| **生成模型**      | WGAN-GP、扩散/流匹配中的最优传输耦合，见 [流匹配与时间序列](1291_ML_Tasks_TimeSeries_Generative_FlowMatching.md)                                   |
| **域适应**       | 对齐源域与目标域的特征分布（OT-based adaptation）                                                                                         |
| **概率预测评估**    | 预测分布与经验分布的距离；多变量用能量得分，见 [多变量能量得分与 Variogram](1396_ML_Tasks_TimeSeries_Metrics_EnergyScore.md)                              |
| **异常检测**      | 窗口分布与参考分布的 $W$ 距离                                                                                                          |
| **点过程**       | 事件时刻分布的比较                                                                                                                  |

## 局限与建议

1.  高维精确 OT 昂贵，用 Sinkhorn/切片近似；
2.  成本函数的选择决定"相似"的含义（时序里时间位置与数值要不要同权）；
3.  对异常点敏感（$p$ 大更敏感），$W\_1$ 较稳健；
4.  样本估计的偏差随维数上升；
5.  做漂移检测要选合适窗口并校准阈值（可用置换检验）。

## Reference

  - [Villani, Optimal Transport: Old and New
    (Springer, 2009)](https://doi.org/10.1007/978-3-540-71050-9)
  - [Peyré & Cuturi, Computational Optimal Transport (Foundations and
    Trends in Machine Learning, 2019,
    arXiv 1803.00567)](https://arxiv.org/abs/1803.00567)
  - [Cuturi, Sinkhorn Distances: Lightspeed Computation of Optimal
    Transport (NeurIPS 2013,
    arXiv 1306.0895)](https://arxiv.org/abs/1306.0895)
  - [Arjovsky, Chintala, Bottou, Wasserstein GAN (ICML 2017,
    arXiv 1701.07875)](https://arxiv.org/abs/1701.07875)
