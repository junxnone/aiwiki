-----

| Title     | ML Tasks TimeSeries Metrics WinklerMSIS                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:53:58Z`                                 |
| Updated @ | `2026-12-04T09:53:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1397) |

-----

# 区间评分 Winkler 与 MSIS

很多业务只要**预测区间**：给出下界与上界，而不是完整分布。评估区间要同时考虑两件事：**包含真值的比例（覆盖）**与**区间的宽度（锐度）**。单看覆盖率会被"无限宽的区间"欺骗，单看宽度又会奖励"过窄的区间"。**Winkler
区间得分**把两者合成一个**适当评分规则**；\*\*MSIS（Mean Scaled Interval Score）\*\*是其缩放版本，被
M4 竞赛采用，便于跨序列比较。本文给出定义、性质、与分位数损失的关系和使用方法。覆盖与校准诊断见 [PIT
直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)。

## Winkler / 区间得分

对名义覆盖率 $1-\\alpha$ 的预测区间 $\[l,u\]$ 与真值 $y$：

$$ \\text{IS}\_\\alpha(l,u;y)=(u-l)+\\frac{2}{\\alpha},(l-y),\\mathbb
1\[y\<l\]+\\frac{2}{\\alpha},(y-u),\\mathbb 1\[y\>u\] $$

其中：

  - $(u-l)$：**区间宽度**（惩罚过宽）；
  - $\\frac2\\alpha(l-y)$ 在真值低于下界时生效，$\\frac2\\alpha(y-u)$
    在真值高于上界时生效：**未覆盖惩罚**，与偏离程度成正比；
  - 惩罚系数 $2/\\alpha$：名义覆盖越高（$\\alpha$ 越小），未覆盖的惩罚越重。

**得分越小越好**。直觉：未覆盖时，每偏离一单位罚 $2/\\alpha$（如 80% 区间 $\\alpha=0.2$，罚 10
倍），因而模型不会为了窄而牺牲覆盖。

## 与分位数损失的关系

$\\text{IS}\_\\alpha$ 恰好等于上下分位数（$\\tau=\\alpha/2$ 与 $1-\\alpha/2$）的
**pinball 损失之和乘以 $2/\\alpha$**：

$$
\\text{IS}*\\alpha=\\frac{2}{\\alpha}\\Bigl\[\\rho*{\\alpha/2}\\bigl(y-l\\bigr)+\\rho\_{1-\\alpha/2}\\bigl(y-u\\bigr)\\Bigr\],\\qquad
\\rho\_\\tau(u)=\\max(\\tau u,(\\tau-1)u) $$

其中 $\\rho\_\\tau$ 为 pinball 损失。因此区间得分是**适当的**：当 $l,u$ 取真实的 $\\alpha/2$ 与
$1-\\alpha/2$ 分位数时期望得分最小。这也意味着训练区间可直接用上下分位数的 pinball 损失，见 [分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。

## MSIS：缩放版

M4 竞赛的 **MSIS** 对多个序列可比：

$$
\\text{MSIS}=\\frac{\\dfrac1h\\sum\_{t=n+1}^{n+h}\\text{IS}*\\alpha\\bigl(l\_t,u\_t;y\_t\\bigr)}{\\dfrac1{n-m}\\sum*{t=m+1}^{n}\\lvert
y\_t-y\_{t-m}\\rvert} $$

其中 $h$ 为预测步长，$n$ 为训练样本数，$m$ 为季节周期；分母是训练集上**季节朴素一步预测的 MAE**（与 MASE
相同的尺度）。含义：区间得分相对于"朴素误差尺度"的倍数。MSIS 为 0 最理想；跨序列平均时不被大序列主导。

``` mermaid
flowchart LR
    A["上下界 l u 与 真值 y"] --> B["宽度 u 减 l"]
    A --> C["未覆盖 超出量 乘 2 除 alpha"]
    B --> D["区间得分 IS"]
    C --> D
    D --> E["除以 朴素 MAE 尺度 得 MSIS"]
```

图中：IS 由宽度与未覆盖惩罚构成，缩放后得到 MSIS。结论：**一个数里同时包含锐度与覆盖**，适合模型排序。

## 示例解读

名义 80%（$\\alpha=0.2$，惩罚系数 10）：

| 情形      | 区间          | 真值  | 宽度 | 惩罚                | IS  |
| ------- | ----------- | --- | -- | ----------------- | --- |
| 区间宽且覆盖  | \[80, 120\] | 100 | 40 | 0                 | 40  |
| 区间窄且覆盖  | \[95, 105\] | 100 | 10 | 0                 | 10  |
| 区间窄但未覆盖 | \[95, 105\] | 110 | 10 | $10\\times5=50$   | 60  |
| 区间宽且未覆盖 | \[80, 120\] | 130 | 40 | $10\\times10=100$ | 140 |

表后说明：窄且覆盖得分最优；窄但未覆盖会被重罚；过宽的区间虽覆盖但得分偏大。多个样本平均后，最优策略是报告**真实的分位数**。

## 评估注意

| 注意               | 说明                                                                                               |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| **只对单个名义水平**     | 想评估多个水平（50/80/95）需分别计算再平均（≈ 加权分位数损失 WQL）                                                         |
| 与覆盖率联合报告         | IS 不直接显示覆盖偏差，建议同时给覆盖率，见 [分位数损失 覆盖率 与 CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md) |
| 分层与多步            | 按步长汇总；层级预测按层汇报，见 [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)                  |
| 对称性              | IS 不要求区间对称                                                                                       |
| 区间必须单调 $l\\le u$ | 否则先修正，见 [分位数交叉与修正](1395_ML_Tasks_TimeSeries_Metrics_QuantileCrossing.md)                         |
| 缩放选择             | 分母用朴素 MAE（M4）或真值均值（相对误差）                                                                         |
| 极端值              | 未覆盖惩罚与偏离成正比，单个极端点可主导平均 → 看分布与中位数                                                                 |

## 与其他指标的关系

| 指标                  | 评估对象      | 与 IS 的关系                |
| ------------------- | --------- | ----------------------- |
| 覆盖率（PICP）+ 宽度（MPIW） | 校准 + 锐度   | IS 把二者合成一个数             |
| **WQL / pinball**   | 分位数       | IS 是一对分位数 pinball 的缩放和  |
| **CRPS**            | 完整分布      | 积分所有分位水平；IS 对应一个区间      |
| 对数得分                | 密度        | 需要密度                    |
| 区间评分（Winkler 原始）    | 原版用不同惩罚系数 | 本文是 Gneiting-Raftery 形式 |

## 实务建议

1.  业务以**区间**为输出时，用 IS/MSIS 作为主指标，辅以覆盖率；
2.  对多个名义水平取平均，得到近似 CRPS 的稳健指标；
3.  区间缩放因子（如共形校准）的调节要以 IS 与覆盖率**共同**判断，见 [时序共形 ACI 与
    EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)；
4.  比较模型时用相同的区间水平与同一批起点，并做显著性检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## Reference

  - [Winkler, A Decision-Theoretic Approach to Interval Estimation
    (JASA, 1972)](https://doi.org/10.1080/01621459.1972.10481224)
  - [Gneiting & Raftery, Strictly Proper Scoring Rules, Prediction, and
    Estimation (JASA, 2007)](https://doi.org/10.1198/016214506000001437)
  - [Makridakis, Spiliotis, Assimakopoulos, The M4 Competition: 100,000
    time series and 61 forecasting methods
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.04.014)
  - [Hyndman & Athanasopoulos, FPP3 - Evaluating distributional forecast
    accuracy](https://otexts.com/fpp3/distaccuracy.html)
