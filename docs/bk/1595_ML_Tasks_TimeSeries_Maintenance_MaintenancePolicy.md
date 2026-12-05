-----

| Title     | ML Tasks TimeSeries Maintenance MaintenancePolicy      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:24:39Z`                                 |
| Updated @ | `2026-12-05T05:24:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1595) |

-----

# 维护策略与成本优化

预测（RUL）本身没有价值，**价值在于据此做出更好的维护决策**。维护策略的目标是在**故障损失**与**维护成本**之间取得平衡。主要策略有：**事后维修（CM）**、**定期预防（时间基）**、**视情维护（CBM，基于状态）**、**预测性维护（PdM，基于
RUL）**。选择取决于**故障代价、监测成本、退化可预测性**。

## 策略对比

| 策略        | 触发条件        | 优点           | 缺点          |
| --------- | ----------- | ------------ | ----------- |
| 事后维修      | 故障后         | 零预防成本        | 非计划停机、二次损伤  |
| 定期预防      | 固定时间/循环数    | 简单，可计划       | 过度维护，浪费剩余寿命 |
| 视情维护（CBM） | 健康指标越过阈值    | 按状态，减少浪费     | 需要监测与阈值设定   |
| 预测性维护     | RUL 预测低于提前量 | 最大化利用寿命，可预排产 | 依赖预测质量与数据   |

## 经典：年龄更换策略

设备年龄达到 $T$ 时预防更换，失效则故障更换。**单位时间期望成本**（更新报酬定理）：

$$ C(T)=\\frac{c\_p,R(T)+c\_f,\\bigl(1-R(T)\\bigr)}{\\int\_0^{T}R(t),dt}
$$

其中：

  - $c\_p$：预防更换成本；$c\_f$：故障更换成本（$c\_f\>c\_p$，含停机损失）；$R(t)$：可靠度函数
  - 分母 $\\int\_0^TR(t)dt$：一个更换周期的期望长度；$C(T)$：长期单位时间平均成本
  - 最优 $T^{*}=\\arg\\min\_TC(T)$；当故障率**递增**（Weibull $\\beta\>1$）且
    $c\_f\\gg c\_p$ 时存在有限的最优 $T^{*}$

## 基于 RUL 的决策

用 RUL 的分布，按**成本不对称**确定触发时机：

$$ \\min\_{\\tau}\\ \\
c\_p,\\mathbb{P}\\bigl(\\mathrm{RUL}\>\\tau\\bigr)\\cdot\\frac{\\mathbb{E}\[\\mathrm{RUL}-\\tau\\mid\\mathrm{RUL}\>\\tau\]}{\\bar
L}+c\_f,\\mathbb{P}\\bigl(\\mathrm{RUL}\\le\\tau\\bigr) $$

其中：

  - $\\tau$：从现在起计划的维护时刻（决策变量）；$\\bar L$：设备典型寿命，用来把"浪费的剩余寿命"折算成成本
  - 第一项：维护得"过早"，浪费了剩余寿命的代价；第二项：维护得"过晚"，设备已失效的故障代价
  - 在简化假设下，最优解是 RUL
    分布的某个**分位数**：$\\tau^{\*}=F^{-1}\_{\\mathrm{RUL}}\\bigl(\\tfrac{c\_p'}{c\_p'+c\_f}\\bigr)$，故障代价越高，取越\*\*保守（更低）\*\*的分位数，见
    [RUL 不确定性](1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty.md)

## 实施要点

1.  **度量业务价值**：非计划停机率、维护成本、设备可用率（OEE）、误报/漏报代价，而不是只看 RUL 的 RMSE。
2.  **误报成本**：不必要的检修也有成本；用成本矩阵评价，见
    [类别不平衡与代价敏感](1534_ML_Tasks_TimeSeries_Classification_ImbalanceCostSensitive.md)。
3.  **备件与排程联动**：RUL 预测决定何时订购备件、安排停机窗口，见
    [备件需求与库存联动](1596_ML_Tasks_TimeSeries_Maintenance_SparePartsInventory.md)。
4.  **多设备优化**：资源（维修人员、停机窗口）有限，需要对多设备排程联合优化。
5.  **A/B 或影子评估**：在小范围试点，与原策略对比，见 [影子部署与
    A/B](1609_ML_Tasks_TimeSeries_Engineering_ShadowAB.md)、[预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)。

## Reference

  - Jardine, Lin & Banjevic, *A review on machinery diagnostics and
    prognostics implementing condition-based maintenance*, Mechanical
    Systems and Signal Processing, 2006
  - Barlow & Hunter, *Optimum Preventive Maintenance Policies*,
    Operations Research, 1960
  - Wang, *A survey of maintenance policies of deteriorating systems*,
    European Journal of Operational Research, 2002
