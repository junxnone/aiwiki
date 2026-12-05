-----

| Title     | ML Tasks TimeSeries Foundation AIOpsFM                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:58:04Z`                                 |
| Updated @ | `2026-12-05T04:58:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1506) |

-----

# 云运维基础模型

云运维（AIOps）每天产生海量**指标、日志、调用链**：CPU、内存、QPS、延迟、错误率……其时序特点是**高频、变量极多、冷启动频繁（新服务不断上线）、尖峰与重尾、周期强、告警标签稀少**。基础模型的价值在于：**新服务没有历史也能零样本预测与检测**。场景背景见
[云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md)。

## 典型任务

| 任务          | 说明             | 相关                                                                                                                       |
| ----------- | -------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 容量预测        | 预测未来资源用量，指导扩缩容 | [Toto](1491_ML_Tasks_TimeSeries_Foundation_Toto.md)（面向可观测性）                                                              |
| 异常检测        | 指标异常 → 告警      | [基础模型异常检测 MOMENT](1528_ML_Tasks_TimeSeries_Anomaly_MOMENTAnomaly.md)、[TSB-AD](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md) |
| 根因分析        | 多指标定位故障源       | [变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)、[因果异常传播](1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation.md) |
| 告警降噪        | 合并/抑制重复告警      | [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)                                                          |
| 日志/指标/调用链联合 | 多模态故障诊断        | [日志 指标 追踪联合](1585_ML_Tasks_TimeSeries_Spatiotemporal_LogMetricTrace.md)                                                  |

## 数据特点与建模

1.  **高重尾**：用 Student-T 或分位数输出，见
    [概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。
2.  **非负与零膨胀**：计数类指标（请求量、错误数）可用负二项或 Tweedie；见
    [间歇需求](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。
3.  **多层级聚合**：实例 → 服务 → 集群，需要层级协调，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。
4.  **流式推理**：延迟敏感，需要因果归一化与增量更新，见
    [边缘与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)。

容量规划常用**预测上界**而不是均值：

$$ \\text{需求预留}*{t+h}=\\hat q^{,0.95}*{t+h}+\\delta,\\qquad
\\text{浪费率}=\\frac{\\sum\_h(\\text{预留}-\\text{实际})^{+}}{\\sum\_h\\text{实际}}
$$

其中：

  - $\\hat q^{0.95}$：95% 分位数预测，对应约 5% 的欠配风险；$\\delta$：安全余量
  - $(\\cdot)^{+}$：取正部分；浪费率衡量过度预留的成本，需要和欠配导致的 SLA 违约成本权衡

## 落地

  - 评测使用滚动回测与告警指标（精确率、召回率、检测延迟），见
    [阈值选择](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)。
  - 竞赛与案例参考 [AIOps
    竞赛案例](1626_ML_Tasks_TimeSeries_Competition_AIOpsCases.md)。

## Reference

  - Cohen et al., *This Time is Different: An Observability Perspective
    on Time Series Foundation Models (Toto)*, Datadog, 2025
  - Notaro, Cardoso & Gerndt, *A Survey of AIOps Methods for Failure
    Management*, ACM TIST, 2021
  - Aksu et al., *GIFT-Eval*, 2024
