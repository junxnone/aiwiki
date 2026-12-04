---
Title | ML Tasks TimeSeries Data LogsToSeries
-- | --
Created @ | `2026-12-04T09:47:36Z`
Updated @| `2026-12-04T09:47:36Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1387)

---
# 日志与事件数据转时序

运维与业务系统大量数据以**日志与事件**形式存在：服务日志、告警记录、用户点击、交易流水、工单。它们是**非规则时间戳的文本/结构化记录**，不能直接用于时间序列模型。需要先转为**规则时间网格上的数值序列**：计数、速率、占比、分布统计、模板频次。本文介绍转换流程：**日志解析（模板提取）→ 事件分类 → 窗口聚合 → 构造特征**，并讨论粒度选择、缺失与零计数、异常检测应用与常见错误。

## 转换流程

```mermaid
flowchart LR
    A["原始日志 非结构化文本"] --> B["解析 提取模板 与 参数"]
    B --> C["结构化事件 时间 类型 实体 数值"]
    C --> D["窗口聚合 按固定粒度"]
    D --> E["时间序列 计数 速率 占比 分位数"]
    E --> F["建模 预测 异常检测"]
```

图中：从文本日志到数值序列的四步。结论：**解析质量与聚合设计**决定序列是否保留了有用信息。

## 日志解析

非结构化日志如 `Connection from 10.0.0.5 timed out after 30s` 与 `Connection from 10.0.0.9 timed out after 45s` 属于**同一模板** `Connection from <*> timed out after <*>s`。解析的目标是提取**模板**（常量部分）与**参数**（变量部分）。

| 方法 | 思路 | 例子 |
| -- | -- | -- |
| 正则/规则 | 人工写规则 | 简单稳定，维护成本高 |
| 基于日志频繁项/聚类 | 统计相同位置词的稳定性 | Drain（固定深度树）、IPLoM、LogCluster |
| 语义/深度解析 | 用语言模型识别模板 | 对未见模板更稳健 |
| 结构化日志 | 直接输出 JSON 字段 | **最好的做法**：从源头结构化 |

**Drain** 是流行的在线解析器：按日志长度与前缀词分层，在叶节点里按相似度归并为模板，速度快、可流式。

## 聚合为时间序列

设在时间窗口 $[t,t+\Delta)$ 内事件集合 $\mathcal E_t$，可构造：

| 序列类型 | 定义 | 用途 |
| -- | -- | -- |
| **计数/速率** | $c_t=\lvert\mathcal E_t\rvert$，或除以窗口长度得速率 | 告警量、请求量、错误数 |
| **按类型计数** | 每个模板/事件类型一个序列 | 多变量序列（模板数可能很多） |
| **占比** | 某类型占总事件比例 | 错误率、成功率 |
| **数值参数统计** | 窗口内延迟/金额的均值、分位数、最大 | 性能指标 |
| **去重计数** | 唯一用户/主机数 | 活跃度 |
| **间隔统计** | 相邻事件间隔均值/方差 | 事件聚集度 |
| **会话/序列特征** | 事件序列的 n-gram、转移 | 行为模式 |

要点：事件计数是**非负整数、常含大量 0**，要用适合计数数据的方法与指标（泊松/负二项、MASE 而非 MAPE），见 [泊松过程与点过程](1358_ML_Tasks_TimeSeries_Math_PoissonProcess.md)、[间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。

## 粒度选择

粒度 $\Delta$ 的权衡：

| 粒度 | 优点 | 缺点 |
| -- | -- | -- |
| 细（秒/分钟） | 保留突发 | 稀疏、噪声大、零多 |
| 粗（小时/天） | 稳定 | 抹平尖峰，检测延迟大 |

建议：**多粒度并行**（如 1 分钟用于告警，1 小时用于容量预测）；以业务响应时间为依据，见 [采样率转换与抗混叠](1385_ML_Tasks_TimeSeries_Data_SampleRateConversion.md)。

## 零计数与缺失

日志数据的一个关键歧义：**"窗口内没有事件" ≠ "数据缺失"**。

| 情形 | 含义 | 处理 |
| -- | -- | -- |
| 系统运行、无事件 | 真实 0 | 填 0 |
| 采集器故障、日志丢失 | 缺失 | 标记缺失，不填 0 |
| 服务停机 | 无活动 | 单独标记状态 |

需要**心跳/采集健康指标**来区分，见 [数据质量评分与监控](1388_ML_Tasks_TimeSeries_Data_QualityScore.md)。

## 应用

| 应用 | 做法 |
| -- | -- |
| **异常检测** | 对模板计数/错误率序列做异常检测；新模板出现或模板分布突变；见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)、[多变量异常的变量定位](1513_ML_Tasks_TimeSeries_Anomaly_VariableLocalization.md) |
| **容量/流量预测** | 请求速率的季节预测，见 [云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md) |
| **根因分析** | 把错误日志计数与指标曲线对齐，见 [日志 指标 追踪联合](1585_ML_Tasks_TimeSeries_Multimodal_MetricsLogsTraces.md) |
| **用户行为** | 事件序列预测与点过程，见 [事件序列预测](1582_ML_Tasks_TimeSeries_SpatioTemporal_EventSequence.md) |
| **业务预测** | 订单、点击流量 |
| **故障预警** | 前兆日志模式 |

深度日志异常检测（DeepLog、LogAnomaly 等）把日志**模板序列**当作"语言"建模，预测下一个模板，预测误差大则异常；这是**序列建模**，但与数值时序的方法互补。

## 常见错误

1. **在全部日志上拟合解析器再评估**：新模板泄漏，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
2. **时间戳用日志生成时间 vs 入库时间不分**：延迟到达造成最近窗口的计数偏低；
3. **窗口边界对齐不一致**；
4. **模板数爆炸**：把参数误认为模板的一部分，产生海量模板，需要后处理合并；
5. **只看计数，不看数值参数**；
6. **跨时区聚合**。

## 实务建议

1. 能结构化就不要靠解析；
2. 模板数很多时先选 top-$K$ 或聚类合并，再作为多变量；
3. 对每个窗口同时输出**事件总数与采集健康**；
4. 评估时以**可得时间**对齐，见 [多源数据时间对齐与融合](1384_ML_Tasks_TimeSeries_Data_MultiSourceFusion.md)；
5. 保存模板库版本，保证重现。

## Reference

- [He et al., Drain: An Online Log Parsing Approach with Fixed Depth Tree (ICWS 2017)](https://doi.org/10.1109/ICWS.2017.13)
- [Du et al., DeepLog: Anomaly Detection and Diagnosis from System Logs through Deep Learning (CCS 2017)](https://doi.org/10.1145/3133956.3134015)
- [He et al., Loghub: A Large Collection of System Log Datasets for AI-driven Log Analytics (2020, arXiv 2008.06448)](https://arxiv.org/abs/2008.06448)
- [Zhu et al., Tools and Benchmarks for Automated Log Parsing (ICSE-SEIP 2019, arXiv 1811.03509)](https://arxiv.org/abs/1811.03509)

