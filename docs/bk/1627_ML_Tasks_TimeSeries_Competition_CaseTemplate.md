-----

| Title     | ML Tasks TimeSeries Competition CaseTemplate           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:36:09Z`                                 |
| Updated @ | `2026-12-05T05:36:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1627) |

-----

# 案例复盘模板

每次做完一个预测/检测项目或复现一个竞赛方案，都应当**写一份结构化的复盘**：它让经验**可复用、可检验、可传承**，也避免"做过就忘"或"只记得结果、不记得为什么"。本文给出一份适用于时序项目的**复盘模板**，并解释每个部分**为什么需要**。竞赛案例可参考
[M5 冠军方案 LightGBM
复盘](1620_ML_Tasks_TimeSeries_Competition_M5LightGBM.md)、[Web Traffic
预测 WaveNet 方案](1621_ML_Tasks_TimeSeries_Competition_WebTraffic.md) 等。

## 模板

### 1\. 背景与目标

| 项    | 内容                                                                      |
| ---- | ----------------------------------------------------------------------- |
| 业务问题 | 谁在用预测？用来做什么决策？                                                          |
| 任务类型 | 预测 / 异常检测 / 分类 / 插补，见 [任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md) |
| 成功标准 | 业务指标 + 技术指标 + 阈值（"相对基线降低 X%"）                                           |
| 约束   | 延迟、成本、合规、数据可得性                                                          |

### 2\. 数据

| 项       | 内容                                                                    |
| ------- | --------------------------------------------------------------------- |
| 来源与规模   | 序列数、长度、频率、起止时间                                                        |
| 质量      | 缺失、异常、重复、断档，见 [数据质量评分](1388_ML_Tasks_TimeSeries_Data_QualityScore.md) |
| 协变量     | 历史 / 已知未来 / 静态；**可得时间**（预测时点能否拿到）                                     |
| 划分与泄漏防护 | 切分点、回测折数，见 [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)           |

### 3\. 基线与评估协议

| 项   | 内容                                                                          |
| --- | --------------------------------------------------------------------------- |
| 基线  | 季节朴素、ETS、线性等**必须有**，见 [基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md) |
| 评估  | 指标定义、窗口、折数、是否多种子，见 [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)   |
| 显著性 | 与基线的差异是否显著，见 [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)     |

### 4\. 方案与迭代记录

用**改进日志**记录每次尝试的**假设、改动、结果、结论**（无论成败）：

$$
\\Delta\_k=\\mathrm{Metric}\\bigl(\\text{方案}*k\\bigr)-\\mathrm{Metric}\\bigl(\\text{方案}*{k-1}\\bigr),\\qquad
\\text{收益率}=\\frac{\\Delta\_k}{\\text{投入}\_k} $$

其中：

  - $\\Delta\_k$：第 $k$ 次迭代相对上一版本的指标变化（须在**同一评估协议**上）；投入指时间/算力
  - 记录**收益率**帮助识别"高性价比"的改进（通常是数据与特征，而非更换更大的模型），也避免重复无效尝试

| 版本 | 假设     | 改动   | 结果（均值 ± 标准差） | 结论 |
| -- | ------ | ---- | ------------ | -- |
| v0 | 基线     | 季节朴素 | …            | 基准 |
| v1 | 加入价格特征 | …    | …            | …  |

### 5\. 结果与分析

| 项    | 内容                                                                             |
| ---- | ------------------------------------------------------------------------------ |
| 总体指标 | 与基线对比，含置信区间、多种子方差，见 [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md) |
| 分层分析 | 按序列类型、时间段、预测步长、峰值/节假日分解，找出**失败的地方**                                            |
| 误差分析 | 典型坏样本的原因（数据问题？模型问题？不可预测事件？）                                                    |
| 消融   | 哪些组件真的有用，见 [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)           |
| 不确定性 | 区间校准，见 [PIT 与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)         |

### 6\. 部署与运行

| 项      | 内容                                                                                 |
| ------ | ---------------------------------------------------------------------------------- |
| 上线方式   | 批量/在线、影子与 A/B，见 [影子部署与 A/B](1609_ML_Tasks_TimeSeries_Engineering_ShadowAB.md)      |
| 监控与再训练 | 漂移指标、触发条件，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)            |
| 成本     | 算力、能耗、运维，见 [成本与能耗核算](1615_ML_Tasks_TimeSeries_Engineering_CostEnergy.md)           |
| 业务影响   | 决策是否改善（库存、停机、成本），见 [预测价值 FVA](1398_ML_Tasks_TimeSeries_Eval_ForecastValueAdded.md) |

### 7\. 经验教训与后续

  - **做对了什么**（可复用的做法）；**做错了什么**（陷阱与代价）；
  - **未解决的问题**与**下一步**；
  - **可迁移结论**：哪些结论依赖本数据特性（不可直接推广），哪些是通用的。

## 写复盘的原则

1.  **诚实**：记录失败与无效尝试，不要只留下"最终最好"的路径；
2.  **可复现**：附代码版本、数据版本、环境与随机种子，见 [MLflow
    实验追踪](1606_ML_Tasks_TimeSeries_Engineering_MLflow.md)；
3.  **对照基线**：任何"提升"都要说明相对谁、是否显著；
4.  **区分相关与因果**：业务结论要有证据支撑，见
    [干预效应与反事实预测](1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual.md)；
5.  **控制篇幅**：一页摘要 + 详细附录，读者能在几分钟内抓住要点。

## Reference

  - Hyndman & Athanasopoulos, *Forecasting: Principles and
    Practice*（项目工作流相关章节）
  - Breck et al., *The ML Test Score: A Rubric for ML Production
    Readiness and Technical Debt Reduction*, IEEE Big Data 2017
  - Mitchell et al., *Model Cards for Model Reporting*, FAT\* 2019
