-----

| Title     | ML Tasks TimeSeries Classical AutoForecasting          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:14:29Z`                                 |
| Updated @ | `2026-12-04T10:14:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1420) |

-----

# 自动预测流程 auto.arima

**自动预测（automatic
forecasting）**指让算法自己完成**模型选择、参数估计、预测**，不需要分析师逐序列判断。在需要为成千上万条序列例行出预测时，这是统计预测的工作方式：`auto.arima`、`ets`、`auto_theta`、`forecast::forecast`
及其 Python 对应（pmdarima、statsforecast）。本文讲 Hyndman-Khandakar 的
**auto.arima 算法**（平稳性检验 → 差分阶 → 逐步搜索 → 信息准则）、自动化流程的设计、诊断与失败模式。使用工具见
[statsmodels 与
pmdarima](1319_ML_Tasks_TimeSeries_Tools_statsmodels.md)、[statsforecast
详解](1341_ML_Tasks_TimeSeries_Tools_statsforecast.md)。

## auto.arima 的算法

目标：自动选 $(p,d,q)(P,D,Q)\_m$。

``` mermaid
flowchart TD
    A["序列"] --> B["选 季节差分阶 D 季节强度检验 或 OCSB"]
    B --> C["选 差分阶 d KPSS 检验 逐次"]
    C --> D["起点模型 若干 如 2,d,2 1,d,0 0,d,1 0,d,0"]
    D --> E["逐步搜索 邻域 p q P Q 加减 1 以及 常数项"]
    E --> F["按 AICc 接受更优 直到无改进"]
    F --> G["最终 SARIMA 加 残差诊断 加 预测"]
```

图中：先确定差分阶，再在 $(p,q,P,Q)$ 邻域逐步搜索，用 AICc 选最优。结论：**差分阶由检验确定，AR/MA
阶由信息准则确定**——因为含不同 $d$ 的模型似然**不可比**。

| 步骤           | 做法                                                         |
| ------------ | ---------------------------------------------------------- |
| **季节差分 $D$** | 用季节强度或季节单位根检验（OCSB/CH）决定 $D\\in{0,1}$                      |
| **一阶差分 $d$** | 在 $D$ 处理后重复 **KPSS** 检验直到平稳，$d\\le2$                       |
| **起点模型**     | 在 $(2,d,2),(0,d,0),(1,d,0),(0,d,1)$ 的季节版本中选 AICc 最小的       |
| **逐步搜索**     | 对当前最优模型做 $\\pm1$ 的邻域扰动（$p,q,P,Q$ 各变），若 AICc 降低则移动；也尝试加/去常数 |
| **信息准则**     | AICc（小样本修正的 AIC）                                           |
| 限制           | 最大阶（如 $p,q\\le5$，$P,Q\\le2$）、最大参数数；避免近单位根/近不可逆的估计          |
| 全搜索          | `stepwise=FALSE, approximation=FALSE` 全网格，更慢更准             |

信息准则（见 [模型定阶 ACF PACF
与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md)）：

$$ \\text{AICc}=-2\\ln\\hat L+2k+\\frac{2k(k+1)}{n-k-1} $$

其中 $\\hat L$ 为极大似然，$k$ 为参数个数（含方差），$n$ 为有效样本数。

## 为什么不能跨 $d$ 比较 AIC

差分后序列长度和数据本身改变，似然定义在不同数据上，AIC **不可比**。因此先用**检验**固定 $d$ 与 $D$，再在固定的
$(d,D)$ 内用 AICc 比较 $(p,q,P,Q)$。同理，**不同变换**（对数 vs 原尺度）也不能直接比较 AIC。

## 自动化流程设计

把 auto.arima 放进生产要注意：

| 环节       | 建议                                                                                                                                                              |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **预处理**  | 对数/Box-Cox 稳定方差，见 [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；缺失与异常值处理，见 [鲁棒 ARIMA 与异常值调整](1419_ML_Tasks_TimeSeries_Classical_RobustARIMA.md) |
| **季节周期** | 外部提供 $m$ 或自动检测，见 [周期检测与季节长度估计](1391_ML_Tasks_TimeSeries_Data_PeriodDetection.md)                                                                                |
| **模型集合** | 同时跑 ETS、ARIMA、Theta 等，取**组合**或按 AICc/交叉验证选，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)                                                          |
| **外生变量** | `xreg`（节假日、促销），见 [SARIMA 与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)                                                                               |
| **预测区间** | 高斯或 bootstrap，见 [预测区间的 bootstrap](1421_ML_Tasks_TimeSeries_Classical_BootstrapIntervals.md)                                                                     |
| **失败兜底** | 估计不收敛/奇异时回退到季节朴素或 ETS                                                                                                                                           |
| **批量**   | 用 statsforecast 并行，见 [statsforecast 详解](1341_ML_Tasks_TimeSeries_Tools_statsforecast.md)                                                                        |
| **版本化**  | 记录选出的阶数与 AICc，便于监控模型变化                                                                                                                                          |

## 诊断与失败模式

| 问题             | 表现                | 处理                                                                                            |
| -------------- | ----------------- | --------------------------------------------------------------------------------------------- |
| **选出过复杂模型**    | 小样本、噪声大           | 限制最大阶；用 BIC                                                                                   |
| **过度差分**       | 残差呈 MA 单位根，预测区间过宽 | 检查 $d$，对比 ETS                                                                                 |
| **季节误判**       | 季节强度弱却加季节项        | 季节强度阈值，或对比无季节模型                                                                               |
| **逐步搜索陷入局部最优** | 与全搜索结果不同          | 用 `stepwise=FALSE` 复核                                                                         |
| **异常值/突变**     | 参数被扭曲             | 异常处理，见 [结构突变检验 Chow 与 Bai-Perron](1406_ML_Tasks_TimeSeries_Classical_StructuralBreakTests.md) |
| **多季节/长周期**    | SARIMA 难以处理 $m$ 大 | 傅里叶项 + ARIMA 误差，或 MSTL，见 [X-13 与 MSTL 分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md)           |
| **间歇需求**       | ARIMA 不适合         | 见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                         |
| **残差有自相关**     | 阶数不足或结构突变         | 增阶、查结构，见 [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)                            |
| **预测发散**       | $d=2$ 且有趋势外推      | 阻尼/改用 ETS，见 [指数平滑 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)                    |

## 自动化的价值与边界

| 优点              | 局限                                                                               |
| --------------- | -------------------------------------------------------------------------------- |
| 规模化、一致、可复现      | 对**每条序列单独选**，噪声下选择不稳定                                                            |
| 比随意手工好，常常接近专家水平 | 不一定优于**简单基线**（季节朴素、ETS）                                                          |
| 内置检验与准则         | 不会理解业务（促销、节假日、事件）                                                                |
| 可作为强基线          | 不能替代**全局模型**在大规模序列上的借力，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md) |

M3/M4 竞赛证据显示：**自动 ETS/ARIMA/Theta 的组合**是极难击败的基线；单一 auto.arima 往往稍逊于组合，见
[M4 M5 竞赛复盘](1317_ML_Tasks_TimeSeries_Eval_MCompetitions.md)。

## 实务建议

1.  作为**基线组**的一员，与 ETS、Theta 一起做**平均**；
2.  序列短（\<2 个季节周期）时限制阶数；
3.  回测评估自动选择本身（每个起点重选），而非只评估一次选出的模型，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
4.  对关键序列人工复核残差；
5.  遇到系统性失败的序列类型（间歇、多季节、强协变量）切换到相应方法。

## Reference

  - [Hyndman & Khandakar, Automatic Time Series Forecasting: The
    forecast Package for R
    (JSS, 2008)](https://doi.org/10.18637/jss.v027.i03)
  - [Hyndman & Athanasopoulos, FPP3 - ARIMA modelling in
    fable](https://otexts.com/fpp3/arima-r.html)
  - [Smith et al., pmdarima: ARIMA estimators for
    Python](https://alkaline-ml.com/pmdarima/)
  - [Makridakis, Spiliotis, Assimakopoulos, The M4 Competition
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.04.014)
