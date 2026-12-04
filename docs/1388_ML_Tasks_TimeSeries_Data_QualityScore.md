---
Title | ML Tasks TimeSeries Data QualityScore
-- | --
Created @ | `2026-12-04T09:47:42Z`
Updated @| `2026-12-04T09:47:42Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1388)

---
# 数据质量评分与监控

"垃圾进，垃圾出"在时序预测中尤其真实：**缺失、重复、延迟、异常值、传感器卡死、单位变更**都会悄悄破坏模型。更糟的是，这些问题常常**在线上才暴露**。**数据质量评分与监控**把质量问题变成可量化、可告警、可追溯的指标，是生产预测系统的第一道防线。本文给出时序数据质量的**维度**、**指标定义**、**评分方法**、监控架构，以及与异常检测、漂移监控的区别。相关见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)、[概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## 质量维度

| 维度 | 含义 | 典型问题 |
| -- | -- | -- |
| **完整性** | 应有的数据是否都在 | 缺失、断点、缺失时段连续 |
| **及时性** | 数据是否按时到达 | 延迟、晚到、批量补数 |
| **一致性** | 格式、单位、口径稳定 | 单位变更、字段含义改变、重复 |
| **有效性** | 值在合理范围与类型 | 越界、负值、NaN、非法编码 |
| **唯一性** | 无重复 | 重复时间戳、重复记录 |
| **准确性** | 与真实相符 | 传感器漂移、冻结、系统性偏差，见 [传感器漂移与校准](1386_ML_Tasks_TimeSeries_Data_SensorDrift.md) |
| **时间性** | 时间戳规则、单调、时区正确 | 乱序、时钟回拨、夏令时 |
| **代表性** | 数据分布与服务期一致 | 分布漂移 |

## 指标定义（每序列、每窗口）

| 指标 | 公式或做法 |
| -- | -- |
| **缺失率** | $\text{miss}=1-\dfrac{\text{实际点数}}{\text{期望点数}}$ |
| **最长连续缺失** | 窗口内最大缺口长度 |
| **到达延迟** | $\text{lag}_t=\text{入库时间}-\text{事件时间}$，看 P50/P95/P99 |
| **重复率** | 重复时间戳比例 |
| **越界率** | 超出物理/业务范围的比例 |
| **冻结检测** | 连续相同值长度超过阈值（如 $>k$ 个点方差为 0） |
| **零值占比** | 异常高的 0 比例（可能是故障值，见 [时空数据集 METR-LA 与 PEMS](1381_ML_Tasks_TimeSeries_Data_METRLAPEMS.md)） |
| **尖峰率** | 超过稳健阈值 $\lvert z\rvert>k$ 的点比例（MAD 标准化） |
| **分布漂移** | 与参考窗口比较的 PSI/KS/Wasserstein，见 [最优传输与 Wasserstein 距离](1375_ML_Tasks_TimeSeries_Math_OptimalTransport.md) |
| **时间戳规则性** | 间隔标准差/期望间隔 |
| **跨源一致性** | 冗余序列的差异 |

## 评分

对每个维度定义 $[0,1]$ 的得分，再加权汇总：

$$
Q=\sum_{k}w_k\,q_k,\qquad q_k=\max\bigl(0,\ 1-\frac{m_k}{\tau_k}\bigr),\quad \sum_k w_k=1
$$

其中 $m_k$ 为第 $k$ 个指标的观测值（如缺失率），$\tau_k$ 为该指标可接受上限（超过则得 0），$w_k$ 为业务权重（对预测影响大的维度权重高）。可再引入**硬门槛**：关键维度低于最低线时 $Q=0$，直接拒绝使用该窗口数据。

```mermaid
flowchart LR
    S["数据源"] --> C["质量检查 指标计算"]
    C --> Q["评分 Q 与 维度明细"]
    Q --> G{"门禁"}
    G -- "通过" --> P["进入训练 或 推理"]
    G -- "警告" --> W["降级 如 回退基线 加标记"]
    G -- "拒绝" --> A["告警 与 修复流程"]
    Q --> M["质量趋势 看板"]
```

图中：质量检查产出评分，经门禁分流到正常使用、降级或拒绝。结论：质量评分的价值在于**驱动动作**（降级、回退、告警），而不只是记录。

## 监控架构

| 层 | 内容 |
| -- | -- |
| **采集层** | 心跳、端到端延迟、行数对账 |
| **批检查** | 每日/每小时对新分区做指标计算，写入质量表 |
| **流检查** | 对实时数据做滑窗规则（缺失、冻结、越界） |
| **基线** | 对每个指标的历史分布建立基线，用动态阈值而非固定值，见 [阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md) |
| **告警** | 分级（警告/严重），去抖与抑制，见 [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md) |
| **溯源** | 记录数据版本、血缘、上游任务；定位问题根源 |
| **反馈** | 质量事件复盘，沉淀规则 |

常用工具思路：规则/期望式检查（Great Expectations、Deequ 类的"期望"声明）、统计过程监控（见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)）、数据可观测平台。

## 与相关概念的区别

| 概念 | 关注点 | 区别 |
| -- | -- | -- |
| **数据质量** | 数据**本身**是否合格 | 输入侧，与模型无关 |
| 数据/概念漂移 | 分布或关系是否变化 | 数据合格但分布变了，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md) |
| 异常检测 | 业务指标本身是否异常 | 异常是真实事件，质量问题是**测量问题**；需要区分 |
| 预测监控 | 预测精度 | 输出侧，延迟反馈 |

区分"真实异常 vs 数据质量问题"至关重要：把传感器卡死当作"设备正常"，或把采集中断当作"业务暴跌"，都会造成误判。

## 实务建议

1. **上线前先定义质量基线**：每个关键序列的缺失、延迟上限；
2. **质量门禁**接在训练与推理入口，失败时回退到统计基线；
3. 把质量指标本身作为**特征或标记**喂给模型（如缺失标志）；
4. 质量问题**记录并复盘**，修复上游而非在下游无限补丁；
5. 回测时模拟历史质量问题（缺失、延迟），检验系统鲁棒性，见 [鲁棒性评估 噪声与扰动](1401_ML_Tasks_TimeSeries_Eval_Robustness.md)；
6. 质量规则也要**版本化**。

## Reference

- [Redman, Data Driven: Profiting from Your Most Important Business Asset (Harvard Business Press, 2008)](https://hbr.org/product/data-driven-profiting-from-your-most-important-business-asset/10088)
- [Schelter et al., Automating Large-Scale Data Quality Verification (PVLDB 2018)](https://doi.org/10.14778/3229863.3229867)
- [Breck et al., Data Validation for Machine Learning (SysML 2019)](https://mlsys.org/Conferences/2019/doc/2019/167.pdf)
- [Great Expectations 文档](https://docs.greatexpectations.io/)

