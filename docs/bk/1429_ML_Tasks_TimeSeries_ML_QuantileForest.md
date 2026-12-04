-----

| Title     | ML Tasks TimeSeries ML QuantileForest                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:15:19Z`                                 |
| Updated @ | `2026-12-04T10:15:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1429) |

-----

# 分位数随机森林与 ExtraTrees

GBDT 做概率预测通常要**为每个分位数各训一个模型**，会出现分位数交叉。**分位数回归森林（Quantile Regression
Forest，QRF，Meinshausen
2006）**换了思路：随机森林的每个叶子保存**训练样本的目标值集合**，预测时把新样本落到各树叶子里的目标值**汇总成加权经验分布**，直接给出**条件分布**——任意分位数、区间一次得到，且**天然单调、无交叉**。**ExtraTrees**（极端随机树）是随机森林的变体，分裂阈值随机，方差更低。本文说明原理、权重推导、与
GBDT 分位数的比较、在时序里的使用与局限。分位数基础见 [分位数回归与
NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)。

## 随机森林回顾

随机森林对 $B$
棵树取平均，每棵树用自助样本与随机特征子集。叶子里的预测是叶内目标均值。关键观察：**森林预测可以写成对训练目标的加权平均**：

$$ \\hat\\mu(\\mathbf x)=\\sum\_{i=1}^{n}w\_i(\\mathbf x),y\_i,\\qquad
w\_i(\\mathbf x)=\\frac1B\\sum\_{b=1}^{B}\\frac{\\mathbb 1\[\\mathbf
x\_i\\in R\_{\\ell\_b(\\mathbf x)}\]}{\\lvert R\_{\\ell\_b(\\mathbf
x)}\\rvert} $$

其中 $\\ell\_b(\\mathbf x)$ 为第 $b$ 棵树中 $\\mathbf x$ 所在叶子，$R\_\\ell$
为该叶子里的训练样本集合，$w\_i(\\mathbf x)$ 为训练样本 $i$ 对 $\\mathbf x$
的权重（样本经常与 $\\mathbf x$ 落在同一叶子则权重大）。权重满足 $\\sum\_iw\_i=1$。

## 分位数回归森林

QRF 用同样的权重估计**条件分布函数**：

$$ \\hat F(y\\mid\\mathbf x)=\\sum\_{i=1}^{n}w\_i(\\mathbf x),\\mathbb
1\[y\_i\\le y\],\\qquad \\hat Q\_\\tau(\\mathbf x)=\\inf{y:\\hat
F(y\\mid\\mathbf x)\\ge\\tau} $$

其中 $\\hat F$ 为加权经验 CDF，$\\hat Q\_\\tau$ 为加权分位数。这样：

| 性质          | 说明                                                  |
| ----------- | --------------------------------------------------- |
| 一次训练得所有分位数  | 无需为每个 $\\tau$ 单独训练                                  |
| **分位数不会交叉** | 来自同一个单调的 CDF                                        |
| 非参数         | 不假设分布形状；可捕捉**异方差**、偏态、多峰                            |
| 预测区间        | 取 $\[\\hat Q\_{\\alpha/2},\\hat Q\_{1-\\alpha/2}\]$ |
| 均值预测        | 同随机森林                                               |

``` mermaid
flowchart LR
    A["新样本 x"] --> B["落入 每棵树 的叶子"]
    B --> C["收集 叶内 训练目标值 与权重"]
    C --> D["汇总 加权经验 CDF"]
    D --> E["取 分位数 区间 或 采样"]
```

图中：落叶 → 收集目标 → 加权 CDF → 分位数。结论：QRF 保存的是**训练目标值**，不仅是均值——这是它能给出分布的原因。

## ExtraTrees

| 项    | 随机森林         | ExtraTrees             |
| ---- | ------------ | ---------------------- |
| 分裂阈值 | 在候选特征上搜索最优阈值 | **随机抽取阈值**，再在候选中选最好    |
| 样本   | 自助采样         | 默认**全样本**（不 bootstrap） |
| 方差   | 较低           | **更低**（更强随机化）          |
| 偏差   | 低            | 略高                     |
| 速度   | 中            | **更快**（不排序搜索）          |
| 平滑性  | 一般           | 预测更平滑                  |

ExtraTrees 也可做分位数版本（把叶子里的目标值保留）。两者都**不外推**（预测落在训练目标范围内），见
[树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)。

## 在时序预测中的使用

| 要点       | 做法                                                                                                       |
| -------- | -------------------------------------------------------------------------------------------------------- |
| **特征**   | 滞后、滚动、日历、协变量，先 shift，见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)                         |
| **目标**   | 趋势序列用差分/比率目标，再还原；分位数需要对**变换后**的目标算，还原时单调变换保留分位数                                                          |
| **多步**   | 直接策略（每步一个森林或步长作特征），见 [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)；多步路径**联合**分布不能由边际分位数得到，可用样本路径 |
| **叶子大小** | `min_samples_leaf` 控制叶内样本数——**分位数估计需要足够样本**（如 ≥ 5\~20），否则极端分位数不稳                                         |
| **时间依赖** | 自助采样假设 i.i.d.，时序相关使"袋外误差"乐观；用时序验证，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)             |
| **漂移**   | 森林保存训练期的目标值，新分布偏移时区间不变；需定期重训                                                                             |
| **冷启动**  | 全局模型 + 序列静态特征                                                                                            |
| **区间校准** | 外推能力有限、有偏时用共形校准，见 [时序共形 ACI 与 EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)          |

## 与其他分位数方法比较

| 方法                 | 一次得全部分位数         | 交叉    | 非参数 | 外推    | 计算                                                                  |
| ------------------ | ---------------- | ----- | --- | ----- | ------------------------------------------------------------------- |
| **QRF/ExtraTrees** | 是                | **无** | 是   | 否     | 中，内存存目标值                                                            |
| GBDT 分位数目标         | 否（每个 $\\tau$ 一个） | 可能    | 是   | 否     | 快，见 [LightGBM 全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)      |
| NGBoost/分布 GBDT    | 参数分布             | 无     | 否   | 否     | 中                                                                   |
| 线性分位数回归            | 否                | 可能    | 否   | 是（线性） | 快                                                                   |
| 共形（点预测 + 残差分位）     | 是（对称）            | 无     | 是   |       | 简单，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md) |
| 深度分位数头             | 一次               | 可能    | 是   | 有限    | 见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md) |

## 评估

1.  覆盖率与区间宽度（锐度），按步长分组，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
2.  PIT/可靠性图，见 [PIT
    直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)；
3.  WQL/CRPS（用 QRF 的加权样本近似）；
4.  与 GBDT 分位数、共形做 DM 检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

典型发现：QRF 在**异方差明显、数据量中等**时区间较好；在**极端分位数**或**趋势外推**场景偏窄/失效。

## 局限与建议

  - 内存：需存训练目标与叶子索引；
  - 极端分位数估计差（叶内样本少）；
  - 不外推；
  - 序列相关使 bootstrap 假设不严格；
  - 与 GBDT 精度（点预测）通常略逊。

实务建议：

1.  需要**快速得到一致的分位数**、数据中等时，用 QRF/ExtraTrees 作基线；
2.  叶子大小、树数用时序验证选，树数 ≥ 200；
3.  与 GBDT 分位数模型对比并**事后检查交叉与校准**；
4.  区间用共形校准补强。

## Reference

  - [Meinshausen, Quantile Regression Forests
    (JMLR, 2006)](https://jmlr.org/papers/v7/meinshausen06a.html)
  - [Geurts, Ernst, Wehenkel, Extremely randomized trees (Machine
    Learning, 2006)](https://doi.org/10.1007/s10994-006-6226-1)
  - [Breiman, Random Forests (Machine
    Learning, 2001)](https://doi.org/10.1023/A:1010933404324)
  - [Athey, Tibshirani, Wager, Generalized random forests (Annals of
    Statistics, 2019,
    arXiv 1610.01271)](https://arxiv.org/abs/1610.01271)
