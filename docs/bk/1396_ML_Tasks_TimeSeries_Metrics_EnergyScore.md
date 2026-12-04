-----

| Title     | ML Tasks TimeSeries Metrics EnergyScore                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:53:52Z`                                 |
| Updated @ | `2026-12-04T09:53:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1396) |

-----

# 多变量能量得分与 Variogram

[概率预测评估 CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)
针对单个变量。但很多决策依赖**联合分布**：多个时间步的路径（电网调度要整个 24
小时的联合不确定性）、多个变量之间的相关（组合风险）、多个节点（电网的区域负荷）。逐维 CRPS
的平均**无法发现相关结构错误**——两个预测可以有完全相同的边缘分布，但相关性一个对一个错。**能量得分（Energy
Score）**与 **Variogram 得分**是评估多变量预测分布的**适当评分规则**，能同时惩罚边缘与依赖结构的错误。

## 为什么逐维 CRPS 不够

| 问题       | 说明                                                         |
| -------- | ---------------------------------------------------------- |
| 只评估边缘    | 联合结构（相关、路径平滑度）被忽略                                          |
| CRPS-sum | 先对维度求和再算 CRPS，**只看总量**，对相关结构误设不敏感                          |
| 例        | 预测两序列相关系数应为 0.9，却给 0；每个边缘的 CRPS 都完全正确，但联合预测有害（如组合风险被低估/高估） |

适用场景：**多步路径**（需要时间相关结构）、**多变量**（空间/变量相关）、**层级**（协调后的一致性）。

## 能量得分

对多元预测分布 $F$（用 $M$ 个样本表示）与真实观测向量 $\\mathbf y\\in\\mathbb R^{d}$：

$$ \\text{ES}(F,\\mathbf y)=\\mathbb E\_F\\lVert\\mathbf X-\\mathbf
y\\rVert\_2^{\\beta}-\\frac12\\mathbb E\_F\\lVert\\mathbf X-\\mathbf
X'\\rVert\_2^{\\beta},\\qquad \\beta\\in(0,2) $$

其中 $\\mathbf X,\\mathbf X'$ 为独立的预测样本，$\\lVert\\cdot\\rVert\_2$ 为欧氏范数；常取
$\\beta=1$。当 $d=1$、$\\beta=1$ 时退化为 **CRPS**，所以能量得分是 CRPS 的多元推广。样本估计：

$$ \\widehat{\\text{ES}}=\\frac1M\\sum\_{m=1}^{M}\\lVert\\mathbf
x^{(m)}-\\mathbf
y\\rVert\_2-\\frac{1}{2M^{2}}\\sum\_{m,m'}\\lVert\\mathbf
x^{(m)}-\\mathbf x^{(m')}\\rVert\_2 $$

其中 $\\mathbf x^{(m)}$ 为第 $m$
条样本路径。第一项是准确性，第二项是样本离散度（奖励合理的分散）。**是适当评分规则**（真实分布得分最优）。

**局限**：能量得分对**相关结构的错误不够敏感**（尤其高维时被边缘误差主导），Pinson &
Tastu（2013）指出其**区分相关性错误的能力弱**。

## Variogram 得分

**Variogram 得分**（Scheuerer & Hamill, 2015）对**成对差异的分布**进行评估，对依赖结构更敏感：

$$ \\text{VS}*p(F,\\mathbf y)=\\sum*{i,j=1}^{d}w\_{ij}\\Bigl(\\lvert
y\_i-y\_j\\rvert^{p}-\\mathbb E\_F\\lvert
X\_i-X\_j\\rvert^{p}\\Bigr)^{2} $$

其中 $w\_{ij}$ 为权重（可按维度间距离/重要性设置，如时间上相邻的权重大），$p$ 常取 0.5 或 1；$\\mathbb
E\_F\\lvert X\_i-X\_j\\rvert^p$
用样本估计。直觉：**真值各分量之间的差异**应与**预测分布里这些分量差异的期望**一致；若相关结构错了（如相邻小时的预测路径过于抖动或过于平滑），该项偏大。

| 特性         | 能量得分                   | Variogram 得分                              |
| ---------- | ---------------------- | ----------------------------------------- |
| 适当性        | 严格适当                   | **适当（并非严格）**：只依赖二阶增量结构，不能识别均值错误（需与其他指标配合） |
| 对相关结构敏感    | 弱                      | **强**                                     |
| 对均值/边缘误差敏感 | 强                      | 弱                                         |
| 计算         | $O(M^2d)$              | $O(M,d^2)$                                |
| 常用搭配       | **联合使用**：ES 看总体，VS 看依赖 |                                           |

## 其他多变量评估

| 方法                                       | 说明                                                               |
| ---------------------------------------- | ---------------------------------------------------------------- |
| **多元排序直方图（Multivariate Rank Histogram）** | 对每个观测，把真值与样本路径在预设预排序（如各维排序和、范数）下比较，得到秩直方图；诊断多元校准                 |
| **Dawid-Sebastiani 得分**                  | 仅用均值与协方差（高斯近似的对数得分）                                              |
| **对数得分**                                 | 需要密度，高维困难                                                        |
| **CRPS-sum / 加权 CRPS**                   | 对总量或感兴趣的线性组合；注意其局限                                               |
| **按子集的 CRPS**                            | 对关键聚合（区域总和、日峰值）评估                                                |
| 层级一致性指标                                  | 见 [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md) |

## 使用流程

``` mermaid
flowchart LR
    A["模型 生成 M 条 联合样本路径"] --> B["能量得分 总体联合质量"]
    A --> C["Variogram 得分 相关结构"]
    A --> D["逐维 CRPS 边缘质量"]
    A --> E["多元秩直方图 校准"]
    B --> F["综合 报告"]
    C --> F
    D --> F
    E --> F
```

图中：从同一批样本路径同时计算联合、依赖、边缘与校准四类指标。结论：**分别报告**才能定位问题出在边缘还是依赖结构。

要点：

1.  评分需要**样本路径**（联合样本），而不是各维独立的分位数；
2.  样本数 $M$ 要足够（≥100，高维更多），并固定种子；
3.  对不同尺度的维度**先标准化**（否则大尺度维度主导欧氏距离），例如用训练集的尺度；
4.  多个起点、多个步长上平均并给置信区间，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
5.  模型间比较用 DM 检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## 应用

| 场景                      | 说明                                                                                                  |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| **电力/新能源**              | 多站点、多小时联合出力情景，见 [能源负荷与新能源出力预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)                         |
| **层级预测**                | 协调后样本的联合评估，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)                          |
| **扩散/流模型预测**            | 评估生成的路径是否有正确的时间相关，见 [扩散模型 TSDiff 与 DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md) |
| **多变量 DeepAR / Copula** | 依赖结构建模的比较                                                                                           |
| **库存与调度**               | 联合需求影响决策                                                                                            |

## Reference

  - [Gneiting & Raftery, Strictly Proper Scoring Rules, Prediction, and
    Estimation (JASA, 2007)](https://doi.org/10.1198/016214506000001437)
  - [Scheuerer & Hamill, Variogram-Based Proper Scoring Rules for
    Probabilistic Forecasts of Multivariate Quantities (Monthly Weather
    Review, 2015)](https://doi.org/10.1175/MWR-D-14-00269.1)
  - [Pinson & Tastu, Discrimination ability of the Energy score (DTU
    Technical
    Report, 2013)](https://orbit.dtu.dk/en/publications/discrimination-ability-of-the-energy-score)
  - [Salinas et al., High-dimensional multivariate forecasting with
    low-rank Gaussian Copula Processes (NeurIPS 2019,
    arXiv 1910.03002)](https://arxiv.org/abs/1910.03002)
