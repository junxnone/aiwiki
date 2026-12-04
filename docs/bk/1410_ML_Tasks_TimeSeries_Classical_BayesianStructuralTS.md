-----

| Title     | ML Tasks TimeSeries Classical BayesianStructuralTS     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:12Z`                                 |
| Updated @ | `2026-12-04T10:07:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1410) |

-----

# 贝叶斯结构时间序列 BSTS

[结构时间序列](1336_ML_Tasks_TimeSeries_Classical_StructuralTS.md)
把序列分解为水平、趋势、季节、回归等成分。**BSTS（Bayesian Structural
Time Series）**把它放进贝叶斯框架：对状态与参数做**后验推断**，并对大量候选协变量使用 **spike-and-slab
先验**做自动变量选择，给出**完整的预测分布**与**成分的不确定性**。它是 Google 的 CausalImpact
的基础，也是在"协变量很多、样本不长、需要不确定性"的场景（营销归因、需求预测、"现在预测"
nowcasting）中的强工具。

## 模型

观测方程与状态方程（线性高斯）：

$$ y\_t=\\mathbf
Z\_t^{\\top}\\boldsymbol\\alpha\_t+\\boldsymbol\\beta^{\\top}\\mathbf
x\_t+\\varepsilon\_t,\\qquad \\boldsymbol\\alpha\_{t+1}=\\mathbf
T\\boldsymbol\\alpha\_t+\\mathbf R\\boldsymbol\\eta\_t $$

其中 $\\boldsymbol\\alpha\_t$ 为状态向量（局部水平/趋势、季节、周期），$\\mathbf x\_t$
为外生协变量，$\\varepsilon\_t\\sim\\mathcal
N(0,\\sigma\_\\varepsilon^2)$，$\\boldsymbol\\eta\_t\\sim\\mathcal
N(\\mathbf 0,\\mathbf Q)$。与频率派 STS 的区别：**所有参数**（方差
$\\sigma^2\_\\varepsilon,\\mathbf Q$，回归系数
$\\boldsymbol\\beta$，初始状态）都有**先验**，并通过后验采样获得。

## Spike-and-slab 变量选择

当候选协变量很多（搜索指数、竞品指标、几十个相关序列）时，对系数 $\\beta\_j$ 设：

$$ \\gamma\_j\\sim\\text{Bernoulli}(\\pi\_j),\\qquad
\\beta\_j\\mid\\gamma\_j=0\\ \\sim\\ \\delta\_0,\\quad
\\beta\_j\\mid\\gamma\_j=1\\ \\sim\\ \\mathcal
N\\bigl(0,\\sigma\_\\beta^{2}\\bigr) $$

其中 $\\gamma\_j$ 表示变量 $j$ 是否被包含（"spike"在 0，"slab"为宽正态），$\\pi\_j$
为先验包含概率（常通过"期望模型规模"设定，如 3\~5
个变量）。**后验包含概率**（PIP）$P(\\gamma\_j=1\\mid y)$
给出变量重要性，并自然实现**贝叶斯模型平均**，减少过拟合。

## 推断：MCMC

| 步骤            | 内容                                                 |
| ------------- | -------------------------------------------------- |
| 1\. 状态采样      | 给定参数，用 Kalman 滤波 + **模拟平滑器**（Durbin-Koopman）抽取状态路径 |
| 2\. 回归系数与包含指标 | 给定状态，对残差序列做 spike-and-slab 回归（Gibbs 采样）            |
| 3\. 方差参数      | 共轭逆伽马先验的 Gibbs 更新                                  |
| 4\. 重复        | 得到后验样本；丢弃预烧期                                       |
| 5\. 预测        | 对每个后验样本向前模拟，得到**预测分布**                             |

诊断：后验迹图、自相关、有效样本量、残差检验，见
[序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md)。

``` mermaid
flowchart LR
    A["先验 方差 系数 包含概率"] --> B["MCMC 采样 状态 参数 变量选择"]
    D["数据 y 与 协变量 x"] --> B
    B --> C["后验样本"]
    C --> E["成分分解 水平 季节 回归 及不确定性"]
    C --> F["预测分布 区间"]
    C --> G["变量重要性 PIP"]
```

图中：先验与数据经 MCMC 得到后验样本，派生出分解、预测与变量选择。结论：BSTS
提供了**统一的概率输出**：分解、预测、变量重要性都带不确定性。

## 因果影响：CausalImpact

BSTS 的经典用法（Brodersen 等 2015）：干预前用对照序列 $\\mathbf x\_t$ 拟合 BSTS，**外推反事实**
$\\hat y\_t^{(0)}$，干预后观测与反事实之差为效应。后验给出效应及可信区间，见 [CausalImpact
与合成控制](1413_ML_Tasks_TimeSeries_Classical_CausalImpact.md)。前提：对照序列不受干预影响，且与目标的关系在干预前后稳定。

## 与其他方法比较

| 方法                            | 变量选择                  | 不确定性     | 成分        | 计算                                                                 |
| ----------------------------- | --------------------- | -------- | --------- | ------------------------------------------------------------------ |
| 频率派 STS（UnobservedComponents） | 手动                    | 近似       | 有         | 快                                                                  |
| **BSTS**                      | **spike-and-slab 自动** | **完整后验** | 有         | MCMC，较慢                                                            |
| Prophet                       | 无（手动加回归元）             | MAP/近似   | 趋势+季节+节假日 | 快，见 [Prophet 与可加模型](1242_ML_Tasks_TimeSeries_Classical_Prophet.md) |
| Lasso 回归                      | $\\ell\_1$            | 弱        | 无         | 快，见 [稀疏表示与 Lasso 路径](1374_ML_Tasks_TimeSeries_Math_SparseLasso.md) |
| 动态回归 ARIMAX                   | 手动                    | 近似       | 无         | 快                                                                  |
| 全局 GBDT                       | 重要性                   | 无        | 无         | 快，见 [LightGBM 全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)     |

## 应用

| 应用                   | 说明                           |
| -------------------- | ---------------------------- |
| **现在预测（nowcasting）** | 用搜索指数、高频指标预测尚未发布的低频指标（如失业申领） |
| **营销效果/干预评估**        | 活动前后的因果影响                    |
| **需求预测（含大量协变量）**     | 促销、价格、天气的变量选择                |
| **异常与结构变化诊断**        | 成分的后验变化                      |
| **小样本**              | 先验提供正则化                      |

## 使用要点

1.  先验设置：期望模型规模、先验标准差、方差先验；**对先验做敏感性分析**；
2.  状态规格：局部水平 vs 局部线性趋势、季节周期，别过度；
3.  协变量要**标准化**，并保证"未来已知"才能用于预测；
4.  评估用滚动回测，比较区间的校准，见 [PIT
    直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)；
5.  对高频序列与长序列，MCMC 计算较慢，可降低采样次数或改用变分近似；
6.  协变量选择只表示**预测关联**，不是因果，见 [因果推断基础
    潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md)。

## Reference

  - [Scott & Varian, Predicting the present with Bayesian structural
    time series (International Journal of Mathematical Modelling and
    Numerical
    Optimisation, 2014)](https://doi.org/10.1504/IJMMNO.2014.059942)
  - [Brodersen et al., Inferring causal impact using Bayesian structural
    time-series models (Annals of Applied
    Statistics, 2015)](https://doi.org/10.1214/14-AOAS788)
  - [George & McCulloch, Variable Selection via Gibbs Sampling
    (JASA, 1993)](https://doi.org/10.1080/01621459.1993.10476353)
  - [Durbin & Koopman, A simple and efficient simulation smoother for
    state space time series analysis
    (Biometrika, 2002)](https://doi.org/10.1093/biomet/89.3.603)
