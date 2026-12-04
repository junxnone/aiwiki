-----

| Title     | ML Tasks TimeSeries Data Detrending                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:47:47Z`                                 |
| Updated @ | `2026-12-04T09:47:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1389) |

-----

# 趋势估计与去趋势

大多数经典与机器学习模型假设序列**平稳**，而真实序列常有**趋势**：长期上升、下降或缓慢漂移。处理趋势的方式有两大类：**估计趋势并减去（去趋势，趋势平稳）**，或**差分（差分平稳）**。选错会造成**伪回归、预测发散、季节被扭曲**。本文比较趋势的**确定性与随机性**两种观点、常用的**估计方法**（回归、平滑、滤波、分解）、**去趋势
vs 差分**的选择、以及预测场景的因果与外推问题。差分与变换见 [差分与对数变换
Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)，平稳性见 [平稳性
弱平稳与严平稳](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)。

## 两种趋势观

| 观点           | 模型                                         | 冲击效应             | 处理        |
| ------------ | ------------------------------------------ | ---------------- | --------- |
| **趋势平稳（TS）** | $y\_t=\\alpha+\\beta t+u\_t$，$u\_t$ 平稳     | 冲击**暂时**，序列回归趋势线 | 减去趋势（去趋势） |
| **差分平稳（DS）** | $y\_t=y\_{t-1}+\\mu+\\epsilon\_t$（带漂移随机游走） | 冲击**永久**，趋势随机    | 差分        |

两者在样本中**很难区分**，且处理错误后果严重：对 DS 序列去趋势会留下非平稳残差（伪周期）；对 TS 序列差分会引入非可逆的 MA
单位根，浪费信息。检验见 [单位根检验 ADF 与
KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)：ADF 原假设有单位根，KPSS
原假设趋势平稳，**两者联合使用**。

``` mermaid
flowchart TD
    A["序列 有趋势"] --> B["ADF 与 KPSS 联合检验"]
    B --> C{"结论"}
    C -- "差分平稳" --> D["差分 一次或季节差分"]
    C -- "趋势平稳" --> E["估计趋势 并 减去 或 把趋势项放进模型"]
    C -- "不确定" --> F["两种都试 用样本外预测选择"]
```

图中：按检验结果选择差分或去趋势，不确定时以预测表现为准。结论：**样本外预测**是最终的裁判。

## 趋势估计方法

| 方法                         | 模型                                       | 优点                | 缺点                                                                                                              |
| -------------------------- | ---------------------------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------- |
| **线性/多项式回归**               | $y\_t=\\sum\_{k=0}^{p}\\beta\_kt^k+u\_t$ | 简单、可外推            | 高次多项式外推危险；趋势全局固定                                                                                                |
| **分段线性/样条**                | 趋势在节点处改变斜率                               | 灵活，Prophet 的趋势即此类 | 节点选择，见 [Prophet 与可加模型](1242_ML_Tasks_TimeSeries_Classical_Prophet.md)                                           |
| **移动平均**                   | 窗口内平均，窗口为季节周期整数倍                         | 去季节同时估计趋势         | 端点缺失，滞后                                                                                                         |
| **LOESS / 核平滑**            | 局部加权回归                                   | 非线性趋势             | 端点偏差，见 [非参数核回归与 LOESS](1366_ML_Tasks_TimeSeries_Math_KernelRegressionLOESS.md)                                  |
| **Hodrick-Prescott（HP）滤波** | 平衡拟合与平滑                                  | 宏观经济常用            | 端点问题；可能产生虚假周期                                                                                                   |
| **STL / X-13**             | 分解出趋势成分                                  | 稳健，处理季节           | 见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)、[X-13 与 MSTL 分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md)   |
| **状态空间（局部线性趋势）**           | 趋势随机演化                                   | 自适应，在线估计          | 见 [结构时间序列](1336_ML_Tasks_TimeSeries_Classical_StructuralTS.md)                                                  |
| **$\\ell\_1$ 趋势滤波**        | 分段线性                                     | 拐点稀疏、可解释          | 见 [稀疏表示与 Lasso 路径](1374_ML_Tasks_TimeSeries_Math_SparseLasso.md)                                                |
| **EMD / SSA 的低频分量**        | 数据自适应                                    | 非线性               | 见 [经验模态分解 EMD 与 VMD](1367_ML_Tasks_TimeSeries_Math_EMDVMD.md)、[奇异谱分析 SSA](1369_ML_Tasks_TimeSeries_Math_SSA.md) |

HP 滤波的目标：

$$ \\min\_{\\tau}\\
\\sum\_{t=1}^{T}(y\_t-\\tau\_t)^{2}+\\lambda\\sum\_{t=2}^{T-1}\\bigl\[(\\tau\_{t+1}-\\tau\_t)-(\\tau\_t-\\tau\_{t-1})\\bigr\]^{2}
$$

其中 $\\tau\_t$ 为趋势，$\\lambda$ 为平滑参数（季度数据常用 1600，年度 6.25，月度
129600）；第二项惩罚趋势的二阶差分（弯曲）。

## 去趋势 vs 差分：选择原则

| 场景                  | 建议                                                                                           |
| ------------------- | -------------------------------------------------------------------------------------------- |
| 趋势稳定、长期可外推（线性增长）    | 回归趋势项（ARIMA 的漂移项）或趋势平稳处理                                                                     |
| 趋势不稳定、有随机漂移（价格、累计量） | 差分                                                                                           |
| 乘性趋势（增长率稳定）         | 取对数后再去趋势/差分，对数差分即增长率                                                                         |
| 树模型预测               | **必须**处理趋势（树不外推），常用差分或预测相对于基线的变化，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md) |
| 神经网络                | 实例归一化/减窗口末值，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)                            |
| 需要解释趋势              | 分解/状态空间，保留趋势成分                                                                               |
| 需要预测水平值             | 差分后预测增量，再累加还原                                                                                |

差分预测后要**还原**：若预测的是一阶差分 $\\hat\\Delta y\_{t+h}$，则水平预测为 $\\hat
y\_{t+h}=y\_t+\\sum\_{i=1}^{h}\\hat\\Delta y\_{t+i}$，不确定性随 $h$ 累积（方差增大）。

## 预测场景的注意

1.  **因果性**：趋势估计若用**全样本**（含未来）的平滑，会泄漏未来信息；预测特征必须只用截至预测时点的数据，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
2.  **端点问题**：对称滤波在序列末端缺数据，端点趋势估计最不可靠，而预测恰恰依赖端点；
3.  **趋势外推风险**：高次多项式外推会爆炸，线性外推在长期往往乐观；阻尼趋势（Holt 阻尼）更稳，见 [指数平滑
    ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)；
4.  **结构突变**：趋势斜率或水平突变，需要变点检测，见 [变点检测 PELT 与
    BOCPD](1405_ML_Tasks_TimeSeries_Classical_ChangePoint.md)；
5.  **去趋势残差的平稳性**要再检验；
6.  评估时**还原到原尺度**再算指标，见 [MAE MSE RMSE
    与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)。

## 实务建议

1.  先画图 + 检验，再决定；
2.  季节与趋势**一起**处理（分解或 STL），不要先粗暴去趋势破坏季节；
3.  默认用差分或"相对基线的变化量"作为机器学习预测目标；
4.  用滚动回测比较"去趋势 / 差分 / 不处理"三种方案，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

  - [Nelson & Plosser, Trends and random walks in macroeconomic time
    series (Journal of Monetary
    Economics, 1982)](https://doi.org/10.1016/0304-3932%2882%2990012-5)
  - [Hodrick & Prescott, Postwar U.S. Business Cycles: An Empirical
    Investigation (Journal of Money, Credit and
    Banking, 1997)](https://doi.org/10.2307/2953682)
  - [Hamilton, Why You Should Never Use the Hodrick-Prescott Filter
    (Review of Economics and
    Statistics, 2018)](https://doi.org/10.1162/rest_a_00706)
  - [Hyndman & Athanasopoulos, FPP3 - Stationarity and
    differencing](https://otexts.com/fpp3/stationarity.html)
