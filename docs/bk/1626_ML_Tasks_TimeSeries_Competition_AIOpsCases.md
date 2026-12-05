-----

| Title     | ML Tasks TimeSeries Competition AIOpsCases             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:36:03Z`                                 |
| Updated @ | `2026-12-05T05:36:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1626) |

-----

# AIOps 竞赛案例

**AIOps**
把机器学习用于**运维**：异常检测、故障预测、根因定位、容量预测。围绕它有一系列**工业界与学界联合办的竞赛**，真实地呈现了运维时序的挑战：**海量
KPI、标注稀少且含噪、业务对延迟与误报敏感**。典型代表有 **2018 AIOps 挑战赛（清华 NetMan 实验室等，KPI
异常检测）**、**国际 AIOps 挑战赛（如 Tsinghua / CCF 系列的根因分析与日志故障诊断）**，以及
\*\*NAB（Numenta Anomaly Benchmark）\*\*等流式检测基准。（具体赛题与榜单请以官方站点为准。）

## 典型赛题类型

| 类型             | 输入                   | 目标                   | 难点                                                                            |
| -------------- | -------------------- | -------------------- | ----------------------------------------------------------------------------- |
| **KPI 异常检测**   | 单条业务指标（PV、延迟、成功率）的时序 | 逐点标注异常               | 周期/趋势多样、**标注稀少**、概念漂移                                                         |
| **多指标/多维根因定位** | 多维度（地区、运营商、机型）聚合指标   | 找出导致异常的维度组合          | 维度爆炸、层级聚合关系                                                                   |
| **日志/调用链故障诊断** | 日志、追踪、指标             | 故障类型与根因服务            | 多模态，见 [日志 指标 追踪联合](1585_ML_Tasks_TimeSeries_Spatiotemporal_LogMetricTrace.md) |
| 磁盘/节点故障预测      | SMART 日志、系统指标        | 预测未来 $\\Delta$ 内是否故障 | 极度类别不平衡、标签延迟                                                                  |

## KPI 异常检测：评估要点

运维关心的是**异常段**而非单点：只要在一段异常内**及时**报警一次就算"成功检测"，这就是**延迟容忍的段级评估**。**简化的段级
F1**：

$$ P=\\frac{\#\\text{命中的报警}}{\#\\text{报警总数}},\\qquad
R=\\frac{\#\\text{被及时检测的异常段}}{\#\\text{异常段总数}},\\qquad
F\_1=\\frac{2PR}{P+R} $$

其中：

  - 一个异常段内**在容忍延迟 $\\Delta$ 内**出现任何一次报警，该段即视为被检测到；该段内其余报警不重复计分（或计为同一次）
  - 这种评估**宽松**，易被"异常段内任意报警即满分"的策略取巧；因此在学界被批评为可能**高估**检测器，需与更严格的度量（VUS、点级无调整
    F1）共同报告，见 [点调整的陷阱与
    VUS](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)、[TSB-AD](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)

## 方案共性

| 方面          | 做法                                                                                                                                                                                                  |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **特征 + 集成** | 对每个 KPI 提取大量**检测器输出作为特征**（各种阈值法、同比环比差分、STL 残差、简单预测残差），用随机森林/GBDT 集成（如 **Opprentice** 的做法）                                                                                                           |
| **半监督/迁移**  | 少量标注，用 [半监督异常检测](1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised.md)、[主动学习](1521_ML_Tasks_TimeSeries_Anomaly_ActiveLearning.md) 与 [合成异常](1522_ML_Tasks_TimeSeries_Anomaly_SyntheticInjection.md) 扩充 |
| **深度重构**    | VAE、自编码器学习"正常"模式（如 Donut 用于周期 KPI），见 [扩散与流模型异常检测](1529_ML_Tasks_TimeSeries_Anomaly_DiffusionFlowAnomaly.md) 的重构思想                                                                                   |
| **后处理**     | 持续 $k$ 个点异常才报警、冷却时间，减少抖动，见 [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)                                                                                                          |
| **阈值**      | 在线自适应阈值（POT/EVT），见 [阈值选择](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)                                                                                                                            |
| **根因（多维）**  | 在维度聚合树上用异常分与\*\*波动守恒（Ripple Effect）\*\*定位，见 [因果异常传播](1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation.md)                                                                                         |

## 经验教训

1.  **标注质量与覆盖**决定上限；标注者对"什么算异常"不一致，需统一规范。
2.  **简单特征集成往往强**，不要一上来就用深度模型；与
    [基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md) 对比。
3.  **线上线下的差距**：竞赛的静态评估 ≠ 线上的延迟与误报成本，见
    [云运维基础模型](1506_ML_Tasks_TimeSeries_Foundation_AIOpsFM.md)。
4.  **漂移**：业务变化使阈值/模型失效，需监控与更新，见 [漂移检测 ADWIN
    DDM](1518_ML_Tasks_TimeSeries_Anomaly_DriftDetection.md)。

## Reference

  - Liu et al., *Opprentice: Towards Practical and Automatic Anomaly
    Detection Through Machine Learning*, IMC 2015
  - Xu et al., *Unsupervised Anomaly Detection via Variational
    Auto-Encoder for Seasonal KPIs in Web Applications (Donut)*, WWW
    2018
  - Lavin & Ahmad, *Evaluating Real-time Anomaly Detection Algorithms –
    the Numenta Anomaly Benchmark*, ICMLA 2015
  - Li et al., *Generic and Robust Localization of Multi-Dimensional
    Root Causes (Squeeze)*, ISSRE 2019
