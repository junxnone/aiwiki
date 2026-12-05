-----

| Title     | ML Tasks TimeSeries Maintenance SparePartsInventory    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:24:44Z`                                 |
| Updated @ | `2026-12-05T05:24:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1596) |

-----

# 备件需求与库存联动

备件管理的难点在于**需求间歇且稀少**：大多数时间需求为 0，偶尔出现 1
到几件。同时备件缺货的代价（停机）很高，持有成本也不低。**预测性维护**为这个问题带来新信息：**设备的
RUL 预测告诉我们未来哪些部件将需要更换**，可以把**备件需求预测**与**库存策略**联动，降低库存并减少缺货。

## 间歇需求预测

需求序列由**零膨胀、不规则的非零需求**构成，常用 **Croston** 及其变体（SBA、TSB），见 [间歇需求 Croston 与
TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。Croston
分别平滑**需求大小**与**需求间隔**：

$$ \\hat z\_{t}=\\alpha,z\_{t}+(1-\\alpha)\\hat z\_{t-1},\\qquad \\hat
p\_{t}=\\alpha,p\_{t}+(1-\\alpha)\\hat p\_{t-1},\\qquad \\hat
y=\\frac{\\hat z}{\\hat p} $$

其中：

  - $z\_t$：第 $t$ 次非零需求的**大小**；$p\_t$：与上次非零需求的**间隔**；仅在**发生需求时**更新
  - $\\hat z,\\hat p$：平滑后的需求大小与间隔；$\\hat y$：每期平均需求预测；$\\alpha$：平滑系数
  - 评估要用**不依赖尺度与零的指标**（如 MASE、CRPS、服务水平），**不要用 MAPE**，见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)

## 与 RUL 联动

| 场景             | 做法                                 |
| -------------- | ---------------------------------- |
| 已装机群设备有 RUL 预测 | 汇总**未来提前期内预计失效的部件数**作为需求预测（自底向上）   |
| 无监测的设备         | 用设备的**可靠性分布**（Weibull）与装机年龄估计期望更换数 |
| 混合             | 监测设备用 RUL，无监测设备用统计；总需求相加           |

提前期 $L$ 内的需求等于**未来 $L$ 内到失效的设备数**：

$$ D\_L=\\sum\_{i=1}^{n}\\mathbb{1}\\bigl\[\\mathrm{RUL}*i\\le
L\\bigr\],\\qquad
\\mathbb{E}\[D\_L\]=\\sum*{i=1}^{n}F\_{\\mathrm{RUL}\_i}(L) $$

其中：

  - $n$：已装机的设备数；$\\mathrm{RUL}*i$：设备 $i$
    的剩余寿命（随机变量）；$F*{\\mathrm{RUL}\_i}$：其累积分布
  - $D\_L$：提前期内需要更换的件数，是设备失效指示变量之和；期望为各设备失效概率之和
  - 若各设备独立，$D\_L$ 是**泊松二项分布**，可据此得到**需求的分布**，不只是均值，见 [RUL
    不确定性](1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty.md)

## 库存策略

用需求的分布来设定**再订货点**与**订货量**（如 $(s,S)$ 策略）。**目标服务水平**对应的安全库存：

$$ s=F\_{D\_L}^{-1}(\\text{服务水平}),\\qquad \\text{缺货成本}\\ \\text{vs}\\
\\text{持有成本}:\\ \\ \\text{临界比}=\\frac{c\_u}{c\_u+c\_o} $$

其中：

  - $F\_{D\_L}^{-1}$：提前期需求分布的分位数函数；服务水平如 95% 即取 95% 分位数
  - $c\_u$：缺货（欠储）单位成本；$c\_o$：持有（过储）单位成本；**报童模型**下最优服务水平等于临界比
  - 备件价高但缺货代价更高时，服务水平应取更高，见
    [维护策略与成本优化](1595_ML_Tasks_TimeSeries_Maintenance_MaintenancePolicy.md)

## 实践

1.  **提前期不确定**（采购/运输）要纳入分布；**批量更换**（同批次部件同时失效）使需求成簇，需要考虑相关性。
2.  **可修复备件**（循环件）与消耗件的库存模型不同。
3.  **评估业务指标**：缺货次数、库存周转、持有成本，见
    [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)；层级汇总见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。
4.  零售类似问题见 [零售与供应链需求预测](1199_ML_Tasks_TimeSeries_Scenario_Retail.md)。

## Reference

  - Croston, *Forecasting and Stock Control for Intermittent Demands*,
    Operational Research Quarterly, 1972
  - Syntetos & Boylan, *The accuracy of intermittent demand estimates*,
    International Journal of Forecasting, 2005
  - Boylan & Syntetos, *Spare parts management: a review of forecasting
    research and extensions*, IMA Journal of Management Mathematics,
    2010
