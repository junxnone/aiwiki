-----

| Title     | ML Tasks TimeSeries Intro ProbForecast                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:50:57Z`                                 |
| Updated @ | `2026-12-04T03:51:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1196) |

-----

# 点预测与概率预测

> **概率预测系列**：[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)（概念）→
> [分位数回归与
> NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)（GBDT）→
> [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)（深度模型）→
> [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)（基础模型）→
> [分位数损失 覆盖率 与
> CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)（实用指标）→
> [概率预测评估
> CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)（评分规则）→
> [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)（校准）。

**点预测**（point
forecast）只给出未来每个时刻的**一个数**，通常是条件均值或中位数；**概率预测**（probabilistic
forecast）给出未来值的**整个分布**，或其若干分位数、预测区间。点预测回答"最可能是多少"，概率预测回答"可能的范围有多大、超过某个阈值的概率是多少"。业务决策（备货、调度、风控）往往取决于后者。任务全景见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 为什么只给一个数不够

设未来需求 $Y$ 不确定。点预测给出 $\\hat y$，但决策的最优动作取决于**成本不对称性**，而不是均值本身。

| 场景           | 缺货成本    | 积压成本   | 最优备货量                  |
| ------------ | ------- | ------ | ---------------------- |
| 生鲜食品         | 中       | 高（会过期） | 偏低分位数（例如 $\\tau=0.3$）  |
| 高毛利、可长期存放的商品 | 高（丢失利润） | 低      | 偏高分位数（例如 $\\tau=0.9$）  |
| 电网备用容量       | 极高（停电）  | 中      | 很高分位数（例如 $\\tau=0.99$） |

表中"最优备货量"一列说明：**最优决策是分布的某个分位数**，不是均值。只有概率预测才能同时服务不同成本结构。

经典的"报童问题"给出：当缺货单位成本为 $c\_u$、积压单位成本为 $c\_o$ 时，最优库存是需求分布的分位数

$$ q^{\*} = F^{-1}\!\\left(\\frac{c\_u}{c\_u + c\_o}\\right) $$

其中：

  - $F^{-1}$：需求分布的分位数函数（累积分布函数的反函数）；
  - $c\_u$：每缺一件的损失（underage cost）；$c\_o$：每多一件的损失（overage cost）；
  - $q^{\*}$：使期望总成本最小的库存量；括号内的比值是"临界分位数"，缺货越贵，库存取的分位数越高。

## 概率预测的几种表示

| 表示形式  | 输出                            | 优点              | 缺点         | 代表                                                                                                              |
| ----- | ----------------------------- | --------------- | ---------- | --------------------------------------------------------------------------------------------------------------- |
| 预测区间  | 上下界（如 80% 区间）                 | 直观，易沟通          | 只给两个点，信息有限 | ARIMA 的高斯区间                                                                                                     |
| 分位数   | 一组 $\\tau$ 的 $\\hat q\_\\tau$ | 不假设分布形状；直接服务决策  | 分位数间可能交叉   | [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)、[N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md) 的分位数输出             |
| 参数化分布 | 分布参数（均值、方差、自由度）               | 可采样、可解析求区间      | 分布族假设错了会偏  | [DeepAR](0625_ML_Tasks_TimeSeries_Deep_DeepAR.md)                                                               |
| 样本路径  | 多条未来轨迹                        | 保留时间相关性，可算任意统计量 | 计算量大       | [TimeGrad](0645_ML_Tasks_TimeSeries_Generative_TimeGrad.md)、[CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md) |
| 共形区间  | 有覆盖率保证的区间                     | 与模型无关，分布无关      | 区间宽度可能偏保守  | 见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)                                                |

表后说明：各列依次为表示形式、输出内容、优缺点和代表方法。选择原则：需要**直接决策**用分位数；需要**联合分布或路径**（比如跨时间的累积需求）用样本路径；只要**有保证的区间**用共形。

## 点预测目标对应什么统计量

不同损失函数让模型逼近分布的不同"点"：

| 损失             | 逼近的统计量         | 说明         |
| -------------- | -------------- | ---------- |
| MSE            | 条件均值           | 对离群值敏感     |
| MAE            | 条件中位数          | 对离群值稳健     |
| 分位数（pinball）损失 | 条件 $\\tau$ 分位数 | 概率预测的基础，见下 |

### 分位数损失（pinball loss）

$$ L\_\\tau(y, \\hat q) = \\max\\bigl(\\tau (y-\\hat q),\\
(\\tau-1)(y-\\hat q)\\bigr) $$

其中：

  - $y$：真实值；$\\hat q$：模型对第 $\\tau$ 分位数的预测；
  - $\\tau\\in(0,1)$：目标分位数，例如 0.9 表示 90% 分位数；
  - 当 $y\>\\hat q$（低估）时惩罚权重为 $\\tau$；当 $y\<\\hat q$（高估）时惩罚权重为
    $1-\\tau$；$\\tau$ 越大，低估惩罚越重，模型就越倾向于输出更高的值。

多个分位数的平均损失在实践中也叫加权分位数损失（WQL），它是 CRPS 的一个离散近似，详见 [概率预测评估
CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)。

## 怎么评价概率预测

好的概率预测需要同时满足两点：

1.  **校准性（calibration）**：声称 80% 的区间，长期看确实覆盖约 80% 的真值；
2.  **锐度（sharpness）**：在校准的前提下，区间越窄越好。

常用评估：覆盖率（coverage）、区间宽度、WQL、CRPS，见 [分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。**只看点指标无法发现区间失效**。

## 实操建议

  - 起步：保持点预测基线（朴素、季节朴素，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)），再加分位数头或共形校准；
  - GBDT 可以用分位数目标训练（见 [分位数回归与
    NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)）；
  - 深度模型换成分位数输出头即可（见
    [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)）；
  - 基础模型多数原生输出分位数或样本（见
    [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)）。

## 决策例子：同一个预测，三种使用方式

某门店下周某商品需求的预测分布近似 $D\\sim\\mathcal N(100,\\
20^2)$。库存决策取决于**成本结构**，而不是均值：

| 决策            | 缺货成本 $c\_u$ | 积压成本 $c\_o$ | 最优备货量      |
| ------------- | ----------- | ----------- | ---------- |
| 日用品（便宜，缺货损失小） | 1           | 3           | 约 P25 ≈ 87 |
| 普通商品          | 1           | 1           | P50 = 100  |
| 热销品（缺货损失大）    | 4           | 1           | P80 ≈ 117  |

表后说明：同一分布下，最优备货量由临界比率 $\\frac{c\_u}{c\_u+c\_o}$ 对应的分位数决定；只给点预测（均值
100）无法同时满足三种商品。最优备货量满足：

$$ q^{\*}=F^{-1}\!\\Bigl(\\frac{c\_u}{c\_u+c\_o}\\Bigr),\\qquad
F^{-1}(\\tau)=\\mu+\\sigma,\\Phi^{-1}(\\tau) $$

其中：

  - $F^{-1}$：预测分布的分位数函数；$\\Phi^{-1}$：标准正态分位数（$\\Phi^{-1}(0.8)\\approx0.84$）；
  - 代入热销品：$q^\*=100+20\\times0.84\\approx117$；
  - 这说明**概率预测的价值在于支持不同的成本结构**，更多讨论见
    [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)。

## 校准：区间说的话是否可信

概率预测必须**校准**：名义 80% 区间应在约 80% 的情形包含真值。常见偏差：

| 现象         | 诊断         | 处理                                                                         |
| ---------- | ---------- | -------------------------------------------------------------------------- |
| 实际覆盖 \< 名义 | 区间过窄（过度自信） | 共形校准、增大方差，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md) |
| 实际覆盖 \> 名义 | 区间过宽（保守）   | 重新校准或改用更锐的模型                                                               |
| 上下界不对称偏差   | 点预测有系统偏差   | 去偏，检查偏差指标                                                                  |

表后说明：覆盖率只能说明校准，还需要同时看宽度（锐度）；综合评价用 CRPS，见 [概率预测评估
CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)。

## Reference

  - [Forecasting: Principles and Practice - Prediction intervals /
    Distributional forecasts](https://otexts.com/fpp3/)
  - [Gneiting & Katzfuss, Probabilistic Forecasting (Annual Review of
    Statistics, 2014)](https://doi.org/10.1146/annurev-statistics-062713-085831)
  - [Salinas et al., DeepAR
    (arXiv 1704.04110)](https://arxiv.org/abs/1704.04110)
