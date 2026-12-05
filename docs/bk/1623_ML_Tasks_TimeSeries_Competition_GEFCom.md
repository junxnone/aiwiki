-----

| Title     | ML Tasks TimeSeries Competition GEFCom                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:35:45Z`                                 |
| Updated @ | `2026-12-05T05:35:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1623) |

-----

# GEFCom 能源预测

**GEFCom（Global Energy Forecasting Competition）**是由 Tao Hong
等人发起的**能源预测系列竞赛**：**2012**（电力负荷与风电的点预测）、**2014**（**概率预测**：负荷、电价、风电、光伏）、**2017**（**层级概率预测**：区域负荷）。它推动能源预测从**点预测走向概率预测**，并确立了**分位数预测
+ pinball 损失评估**的行业标准。场景见
[能源负荷与新能源出力预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)。

## 三届竞赛概览

| 届别         | 年份   | 主题                          | 评价             |
| ---------- | ---- | --------------------------- | -------------- |
| GEFCom2012 | 2012 | 电力负荷（20 个区域，含缺失的历史）+ 风电     | 点预测（加权 RMSE 等） |
| GEFCom2014 | 2014 | **概率预测**：负荷、电价、风、光伏，99 个分位数 | **Pinball 损失** |
| GEFCom2017 | 2017 | 层级概率预测（新英格兰地区的区域/总负荷）+ 滚动预测 | Pinball 损失     |

## 评价：Pinball 损失

对每个分位数 $\\tau\\in{0.01,\\dots,0.99}$：

$$
\\mathrm{PL}=\\frac{1}{|\\mathcal{T}|,N}\\sum\_{\\tau\\in\\mathcal{T}}\\sum\_{t=1}^{N}\\rho\_\\tau\\bigl(y\_t-\\hat
q^{\\tau}*t\\bigr),\\qquad \\rho*\\tau(u)=\\max{\\tau u,\\ (\\tau-1)u}
$$

其中：

  - $\\mathcal{T}$：分位数集合（GEFCom2014 取
    $\\tau=0.01,0.02,\\dots,0.99$）；$\\hat q^{\\tau}\_t$：对时刻 $t$ 的
    $\\tau$ 分位数预测
  - $\\rho\_\\tau$：非对称的线性损失，$\\tau$ 大则对**低估**惩罚更重；平均 pinball 损失是 **CRPS
    的近似**，见 [分位数损失 覆盖率与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)

## 获胜方案的共同思路

| 要素           | 做法                                                        |
| ------------ | --------------------------------------------------------- |
| **相关性强的协变量** | 负荷由**温度**驱动；使用气象站数据、**温度的多项式与交互项**、历史温度的滞后与滚动（"累计/加权温度"）  |
| 日历           | 小时 × 星期 × 月交互、节假日及前后效应                                    |
| **回归 + 分位数** | 线性回归（Tao Hong 的"回归基线"）、**分位数回归**、GBDT 的分位数版本、QRA（分位数回归平均） |
| **集成与组合**    | 对多个点预测模型做**分位数回归平均**或残差模拟，得到分位数；**组合概率预测**优于单一模型          |
| **情景/残差模拟**  | 对温度做多种历史情景（如过去多年同日温度）驱动模型，输出的经验分布给出分位数                    |
| 验证           | 多个**滚动起点**；为不同分位数检查校准                                     |

## 经验

1.  **天气是第一驱动**：在负荷预测中，高质量的**温度预测/情景**比复杂模型更重要；评估时区分"使用真实气象"与"使用预报气象"，后者才贴近实际，见
    [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)。
2.  **简单的可解释模型很强**：以温度多项式 + 日历为基础的线性模型，经集成后常能赢，见 [岭回归与
    SVR](1259_ML_Tasks_TimeSeries_ML_RidgeSVR.md)。
3.  **层级一致性**（2017）：区域加总应与总量一致，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。
4.  **校准**：分位数要既**可靠**（覆盖率对）又**尖锐**，见 [PIT
    与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)。
5.  能源基础模型的零样本评估见
    [电力与能源基础模型](1502_ML_Tasks_TimeSeries_Foundation_EnergyFM.md)；电价问题见
    [电价预测 EPF](1624_ML_Tasks_TimeSeries_Competition_EPF.md)。

## Reference

  - Hong, Pinson & Fan, *Global Energy Forecasting Competition 2012*,
    International Journal of Forecasting, 2014
  - Hong et al., *Probabilistic energy forecasting: Global Energy
    Forecasting Competition 2014 and beyond*, International Journal of
    Forecasting, 2016
  - Hong et al., *Energy forecasting: A review and outlook*, IEEE Open
    Access Journal of Power and Energy, 2020
