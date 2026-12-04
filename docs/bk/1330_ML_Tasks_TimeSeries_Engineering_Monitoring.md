-----

| Title     | ML Tasks TimeSeries Engineering Monitoring             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:26:18Z`                                 |
| Updated @ | `2026-12-04T03:50:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1330) |

-----

# 预测监控与回溯评估

> **生产运行系列**：[批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)（管线与更新）→
> [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)（特征一致性）→
> [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)（漂移与重训）→
> [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)（线上监控）→
> [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)（决策）。

模型上线不是终点。**线上预测的真实表现**取决于数据质量、漂移、业务变化，而不是离线回测的那个数字。**预测监控**持续回答三个问题：**数据管线是否健康？预测精度（与不确定性校准）是否仍达标？模型是否需要干预？**配合**回溯评估**（把存下的历史预测与事后到达的实际值对账），可以形成"监控
→ 诊断 → 再训练/修复"的闭环。漂移与重训见
[概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)，离线回测见
[滚动起点回测 expanding
rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 监控什么

``` mermaid
flowchart TD
    M["预测系统监控"] --> D["数据层 缺失 延迟 分布 异常"]
    M --> F["特征层 新鲜度 一致性 漂移"]
    M --> P["预测层 水平 范围 稳定性 波动"]
    M --> A["精度层 实际到达后 MASE WQL 覆盖率"]
    M --> B["业务层 缺货率 库存 成本"]
    M --> S["系统层 延迟 吞吐 失败率 资源"]
```

图中：六类监控对象，由上游到下游、由内部指标到业务结果。结论：**精度指标有滞后**（要等实际值），所以需要上游的数据/特征/预测层指标做**早期预警**。

| 层              | 指标                                                                                          | 作用                                                                      |
| -------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **数据层**        | 缺失率、到达延迟、重复、范围越界、时间戳连续性                                                                     | 先于模型发现问题（上游故障）                                                          |
| **特征层**        | 特征分布（PSI/KS）、新鲜度、线上线下一致，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md) | 漂移与管线 bug                                                               |
| **预测层（无需实际值）** | 预测值的分布、与最近水平的偏离、预测突变率、区间宽度、**预测之间的一致性**（今日对明天的预测 vs 昨日对明天的预测）                               | 早期异常信号                                                                  |
| **精度层（需实际值）**  | MASE/RMSSE/WAPE、偏差、**区间覆盖率**、WQL                                                            | 真实质量，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)  |
| **业务层**        | 缺货率、过剩库存、SLA 违约、成本                                                                          | 最终价值，见 [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md) |
| **系统层**        | 延迟、吞吐、失败率、资源                                                                                | 工程可靠性                                                                   |

## 回溯评估

**回溯（hindcast / backtesting in
production）**：对每次预测记录**预测原点**与**模型版本**，当实际值到达后对账，得到各原点、各步长的真实误差。

| 步骤            | 说明                                                                                 |
| ------------- | ---------------------------------------------------------------------------------- |
| 1\. **存预测**   | 表结构：`(unique_id, origin, target_ts, horizon, model_version, point, q10, q50, q90)` |
| 2\. **等实际**   | 实际值入库后触发评估作业（注意标签延迟）                                                               |
| 3\. **计算误差**  | 按步长、序列、分组聚合，与**基线**（季节朴素）同口径对比                                                     |
| 4\. **趋势与分组** | 误差随时间的趋势；按品类/区域/序列类型分组找出退化子集                                                       |
| 5\. **校准检查**  | 覆盖率、PIT，见 [分位数损失 覆盖率 与 CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md) |
| 6\. **报告与告警** | 超阈值告警，生成周报                                                                         |

\*\*相对基线的"预测技能（forecast skill）"\*\*监控比绝对误差更稳健：

$$
\\text{Skill}\_t=1-\\frac{\\text{Err}\_t(\\text{model})}{\\text{Err}\_t(\\text{baseline})}
$$

其中 $\\text{Err}\_t$ 为时段 $t$ 内的误差（如 MAE 或 WQL），baseline 通常取季节朴素。含义：Skill
$\>0$ 表示优于基线；**绝对误差上升可能只是数据本身变难（如促销期），而 Skill 下降才说明模型变差**。

## 告警设计

| 告警        | 条件示例                                | 级别         |
| --------- | ----------------------------------- | ---------- |
| 数据缺失/延迟   | 到达延迟 \> 阈值；缺失率 \> 5%                | 高（影响预测可用性） |
| 特征漂移      | PSI \> 0.25                         | 中          |
| 预测异常      | 预测值超出历史范围 $k$ 倍；预测与上一版相差 \> 30%     | 中          |
| **精度下降**  | 滚动 7 日 Skill \< 0 或 MASE 超过基线 20%   | 高          |
| **覆盖率偏离** | 80% 区间的实际覆盖 \< 70% 或 \> 90%（连续 N 期） | 中          |
| 系统故障      | 作业失败、延迟超 SLA                        | 高          |

告警要有**滞回、持续时间与冷却**，避免噪声，见 [阈值选择 POT
与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)、[告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)；误差序列的突变用控制图检测，见
[控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)。

## 诊断流程

当精度下降时：

1.  **数据**：上游是否有缺失、延迟、重复、单位/口径变更？
2.  **特征**：特征是否漂移、线上线下不一致？
3.  **范围**：是全部序列还是某些分组？（局部 → 业务事件；全局 → 管线/模型）
4.  **时间**：是突变（发布/政策）还是渐变（漂移）？
5.  **步长**：是否只有长步长变差（趋势变化）？
6.  **基线**：基线是否同样变差（数据变难）？
7.  **措施**：修复数据 / 截断旧数据 / 重训 / 切换回退模型，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## 代码

``` python
import numpy as np, pandas as pd

def hindcast_eval(pred, actual, naive):
    """pred/naive: 含 unique_id, origin, target_ts, horizon, yhat, q10, q90；actual: unique_id, target_ts, y"""
    d = pred.merge(actual, on=["unique_id", "target_ts"]).merge(
        naive, on=["unique_id", "origin", "target_ts"], suffixes=("", "_naive"))
    d["ae"], d["ae_naive"] = (d.y - d.yhat).abs(), (d.y - d.yhat_naive).abs()
    d["covered"] = (d.y >= d.q10) & (d.y <= d.q90)
    by = d.groupby(pd.Grouper(key="target_ts", freq="W"))
    return pd.DataFrame({"mae": by.ae.mean(), "mae_naive": by.ae_naive.mean(),
                         "skill": 1 - by.ae.mean() / by.ae_naive.mean(), "coverage80": by.covered.mean()})

rep = hindcast_eval(pred_log, actual_df, naive_log)
alerts = rep[(rep.skill < 0) | (rep.coverage80 < 0.7)]            # 触发告警的周
```

## 实务建议

1.  **一开始就存预测原点与版本**，否则无法做真实回溯；
2.  用 **Skill 相对基线**与**覆盖率**监控，比单看绝对误差可靠；
3.  先做**数据与特征监控**（零标签延迟），再做精度监控；
4.  关键业务设**人工复核与回退路径**（统计基线），见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
5.  周期性（如每月）复盘：误差分解（偏差/方差、分组），形成改进清单；
6.  监控指标与业务 KPI 联动，见
    [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)；
7.  对分层预测同时监控一致性，见
    [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)。

## Reference

  - [Breck et al., The ML Test Score: A Rubric for ML Production
    Readiness and Technical Debt Reduction (IEEE Big
    Data 2017)](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/)
  - [Klaise et al., Monitoring and explainability of models in
    production (2020,
    arXiv 2007.06299)](https://arxiv.org/abs/2007.06299)
  - [Hewamalage, Ackermann, Bergmeir, Forecast evaluation for data
    scientists: common pitfalls and best practices (DMKD, 2023,
    arXiv 2203.10716)](https://arxiv.org/abs/2203.10716)
  - [Forecasting: Principles and Practice - Evaluating forecast
    accuracy](https://otexts.com/fpp3/accuracy.html)
