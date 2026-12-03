-----

| Title     | ML Tasks TimeSeries Intro Horizon                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:51:03Z`                                 |
| Updated @ | `2026-12-03T02:51:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1197) |

-----

# 短期 中期 长期预测

"预测多远"（预测步长
horizon）是时间序列预测里最先要确定的参数。**短期、中期、长期**没有统一的数值定义，而是**相对于序列的采样频率、周期和业务决策周期**而言的：对分钟级的服务器指标，"长期"可能是几小时；对月度销量，"长期"可能是一两年。步长不同，**主导的信息来源、适用模型、误差来源、评估方式**都会变。总览见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 三类步长的含义

| 类别 | 相对尺度（经验）                | 主要依赖的信息               | 典型用途           |
| -- | ----------------------- | --------------------- | -------------- |
| 短期 | 不超过一个季节周期的一部分，数步到一个周期以内 | 最近的值、自相关、短期动态         | 实时调度、告警、下一小时负荷 |
| 中期 | 约一到数个季节周期               | 季节模式、趋势、协变量（日历、促销、天气） | 周/月度销量、备货、排班   |
| 长期 | 多个周期以上，直至年度             | 趋势、结构变化、情景假设、外生变量     | 容量规划、预算、能源规划   |

表中"相对尺度"是经验划分，不是标准；关键是**把 horizon 与周期长度、决策周期对齐**，而不是套用固定数字。

## 误差随步长增长

对于大多数序列，预测不确定性随步长变大。以平稳 AR(1)（$y\_t=\\phi
y\_{t-1}+\\varepsilon\_t$）与随机游走为例，$h$ 步预测的方差：

$$ \\text{Var}(e\_{t+h}) = \\sigma^2,\\frac{1-\\phi^{2h}}{1-\\phi^{2}}\\
\\ (\\text{AR(1)}),\\qquad \\text{Var}(e\_{t+h}) = h,\\sigma^2\\ \\
(\\text{随机游走}) $$

其中：

  - $e\_{t+h}$：第 $h$ 步预测误差；$\\sigma^2$：一步预测误差的方差；
  - $\\phi$：AR(1) 系数，$|\\phi|\<1$；
  - 平稳 AR(1) 的方差随 $h$ 增大趋于上界
    $\\sigma^2/(1-\\phi^2)$，区间"变宽后趋平"；随机游走的方差线性增长，区间一直变宽。

结论：**长期预测的区间天然更宽**，如果模型给出的区间不随步长变宽，几乎一定是低估了不确定性。

``` mermaid
flowchart LR
    S["短期 高度依赖最近观测 误差小 区间窄"] --> M["中期 季节与协变量主导 误差中等"]
    M --> L["长期 趋势与结构变化主导 误差大 区间宽 更像情景分析"]
```

图中：从左到右步长增加；短期靠"惯性"，中期靠"规律"，长期靠"假设"。结论是：越往右，越应该用**情景与区间**表达，而不是单一数字。

## 步长与模型的匹配

| 步长  | 适合                                                                                                                          | 说明                                                                                             |
| --- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 短期  | 自回归、ETS、GBDT 的滞后特征、小型深度模型                                                                                                   | 最近值信息量大，简单模型常够用                                                                                |
| 中期  | 带日历与协变量的全局模型：GBDT、[TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)、[N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md)              | 需要显式处理季节与已知的未来输入                                                                               |
| 长期  | [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)、[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md) 等长回看窗口模型；加情景/结构模型 | 学术基准里的"长期预测"（96\~720 步）与业务意义上的长期不同，见 [长期预测基准协议](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| 零样本 | [基础模型](0608_ML_Tasks_TimeSeries_Foundation.md)                                                                              | 通常有最大预测长度限制，超长步长要分段滚动                                                                          |

## 多步预测的策略

预测 $H$ 步有递归、直接、多输出和混合四种做法，详见
[滑窗与多步预测四种策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)。一般经验：

  - 步长短，递归即可，误差累积有限；
  - 步长长，直接或多输出避免误差累积，但模型数量或输出维度增加；
  - 深度模型多采用多输出一次生成整段（MIMO）。

## 评估也要分步长

  - 汇报**分步长指标**（例如 $h=1,7,28$），不要只给整个窗口的平均值：平均值会被长步长的大误差拉高，掩盖短期表现；
  - 回测时每个预测起点都要保证 horizon 内的数据不泄漏，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
  - 长期预测的评估样本少（有效起点少），置信区间宽，对比模型时需做显著性检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## 业务视角的建议

1.  **先问决策周期**：补货按周下单，那预测粒度和 horizon 至少覆盖提前期（lead time）加复查周期；
2.  一个业务通常要**多个步长**的预测（日、周、月），可分别建模，再用层级方法协调，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)；
3.  长期预测要结合**情景假设**（价格、政策、宏观），单纯外推历史不可靠；
4.  定期用最新数据**滚动重训**，避免长时间不更新导致漂移，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## Reference

  - [Forecasting: Principles and Practice - Forecasting
    basics](https://otexts.com/fpp3/)
  - [Hyndman & Athanasopoulos, 预测区间随 horizon
    增长的讨论](https://otexts.com/fpp3/prediction-intervals.html)
  - [Taieb et al., A review and comparison of strategies for multi-step
    ahead time series forecasting (Expert Systems with
    Applications, 2012)](https://doi.org/10.1016/j.eswa.2012.01.039)
