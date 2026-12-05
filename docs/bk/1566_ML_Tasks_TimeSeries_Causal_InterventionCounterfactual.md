-----

| Title     | ML Tasks TimeSeries Causal InterventionCounterfactual  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:15:22Z`                                 |
| Updated @ | `2026-12-05T05:15:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1566) |

-----

# 干预效应与反事实预测

预测问"**会怎样**"；因果问\*\*"如果我这样做，会怎样"\*\*。**干预效应**是 $\\mathbb{E}\[Y\\mid
do(T=t)\]$，而不是 $\\mathbb{E}\[Y\\mid
T=t\]$；**反事实**是"同一个单元在另一种处理下会怎样"。时序里的典型问题：**促销提升了多少销量？政策是否降低了排放？**直接用预测模型回答，会被**混淆**误导（比如促销本来就选在旺季）。

## 潜在结果框架

对时刻 $t$ 的处理 $T\_t$，定义两种潜在结果与效应：

$$ \\tau\_t=Y\_t(1)-Y\_t(0),\\qquad \\text{观测到的只有
}Y\_t=T\_tY\_t(1)+(1-T\_t)Y\_t(0) $$

其中：

  - $Y\_t(1),Y\_t(0)$：假设处理/不处理时的潜在结果；$\\tau\_t$：个体处理效应
  - **根本问题**：每个时刻只能观察其中一个，另一个是**反事实**，必须靠**假设与模型**估计
  - 识别通常需要：**无未观测混淆（可忽略性）**、**重叠（positivity）**、**一致性（SUTVA）**，见
    [潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md)

## 时序里的估计思路

| 方法                  | 做法                                    | 适用                                                                             |
| ------------------- | ------------------------------------- | ------------------------------------------------------------------------------ |
| 干预时序分析（ITS）         | 在干预点前后拟合趋势，比较偏离                       | 单序列、清晰干预点，见 [干预分析](1412_ML_Tasks_TimeSeries_Classical_InterventionAnalysis.md) |
| 反事实预测（CausalImpact） | 用对照序列/协变量训练模型，**预测"若无干预"的走势**，与实际差即效应 | 见 [CausalImpact](1413_ML_Tasks_TimeSeries_Classical_CausalImpact.md)           |
| 合成控制                | 用多个对照单元加权合成"反事实"                      | 见 [合成控制进阶](1567_ML_Tasks_TimeSeries_Causal_SyntheticControl.md)                |
| 双重差分                | 处理组与对照组前后差的差                          | 见 [DiD](1414_ML_Tasks_TimeSeries_Classical_DiffInDiff.md)                      |
| 结构因果模型              | 显式因果图 + 干预                            | 需要因果图，见 [PCMCI](1562_ML_Tasks_TimeSeries_Causal_PCMCI.md)                      |

**反事实预测的效应估计**：

$$ \\hat\\tau\_t=Y\_t^{\\text{obs}}-\\hat Y\_t(0),\\qquad \\hat
Y\_t(0)=f\\bigl(\\text{对照序列}\_t,\\ \\text{协变量}\_t;\\
\\text{干预前数据拟合}\\bigr) $$

其中：

  - $\\hat Y\_t(0)$：基于**干预前**关系外推得到的"无干预"预测；$Y\_t^{\\text{obs}}$：实际观测
  - 关键假设：对照序列**不受干预影响**，且**干预前的关系在干预后仍成立**——这两点无法被数据本身验证

## 风险与实践

1.  **预测精度 ≠ 因果有效性**：反事实预测靠"外推关系稳定"；用**安慰剂检验**（假装在更早时间点干预）检查。
2.  **预测区间要诚实**：效应的不确定性包含反事实预测的不确定性，见
    [共形预测](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)。
3.  在线 A/B 实验仍是金标准，见 [因果评估 A/B 与
    Uplift](1403_ML_Tasks_TimeSeries_Eval_ABTestUplift.md)。
4.  时变处理与动态混淆见
    [时变处理效应](1568_ML_Tasks_TimeSeries_Causal_TimeVaryingTreatment.md)；分类器层面的"反事实"（解释模型）见
    [反事实解释](1545_ML_Tasks_TimeSeries_Classification_Counterfactual.md)。

## Reference

  - Rubin, *Estimating causal effects of treatments in randomized and
    nonrandomized studies*, Journal of Educational Psychology, 1974
  - Brodersen et al., *Inferring causal impact using Bayesian structural
    time-series models*, Annals of Applied Statistics, 2015
  - Pearl, *Causality: Models, Reasoning and Inference*, 2nd ed.,
    Cambridge University Press, 2009
