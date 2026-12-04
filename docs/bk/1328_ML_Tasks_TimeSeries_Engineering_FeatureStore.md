-----

| Title     | ML Tasks TimeSeries Engineering FeatureStore           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:26:08Z`                                 |
| Updated @ | `2026-12-04T03:50:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1328) |

-----

# 特征管道与特征存储

> **生产运行系列**：[批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)（管线与更新）→
> [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)（特征一致性）→
> [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)（漂移与重训）→
> [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)（线上监控）→
> [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)（决策）。

时序预测系统里，**特征管道**出问题的代价往往超过模型选择：线上线下特征计算不一致（**training-serving
skew**）、用到了预测时点之后才有的数据（**前视泄漏**）、特征重复开发。**特征存储（feature
store）**把特征的**定义、计算、存储与服务**统一起来，并提供\*\*时间点正确（point-in-time
correct）\*\*的历史特征，使训练与线上共用同一份逻辑。特征本身见 [滞后 滚动
日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)。

## 时序特征管道的特殊问题

| 问题                     | 说明                                                                    |
| ---------------------- | --------------------------------------------------------------------- |
| **时间点正确性（as-of join）** | 训练样本在时刻 $t$ 的特征，必须只用 $\\le t$（甚至考虑数据到达延迟）的信息                          |
| **数据到达延迟**             | 某些数据 $t$ 时刻"事件时间"已发生，但"可用时间"晚到（如日销量次日才汇总）；回测要按**可用时间**模拟              |
| **数据修订**               | 宏观/财务数据事后被修订，需存**版本快照**（vintage）                                      |
| **线上线下一致**             | 同一特征逻辑（代码）用于批量训练与实时服务                                                 |
| **窗口特征的状态**            | 滚动统计需要保留窗口状态，在线计算与离线重算要一致                                             |
| **未来已知特征**             | 节假日、促销计划需提前入库并可按时间点查询                                                 |
| **缺失与回填**              | 线上缺失处理策略与离线一致，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md) |
| **特征新鲜度**              | 特征多久更新一次（分钟/小时/天）                                                     |

## 点对点时间正确的数学表述

设样本的**预测原点** $t\_0$，特征 $f$ 在该原点的值应为：

$$ f(t\_0)=g\\Bigl({(x\_s,\\ a\_s):\\ a\_s\\le t\_0}\\Bigr) $$

其中：

  - $x\_s$：事件时间 $s$ 的原始数据；
  - $a\_s$：该数据**可用时间**（availability time，实际入库/可被读取的时刻），$a\_s\\ge s$；
  - 只允许使用 $a\_s\\le t\_0$ 的数据，保证没有前视；
  - 若只按事件时间 $s\\le t\_0$ 过滤，而忽略延迟
    $a\_s\>t\_0$，会产生**微妙的泄漏**：离线训练时看到了线上预测时还没到的数据。

这是时序特征存储与普通特征存储最大的差异点，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 架构

``` mermaid
flowchart LR
    R["原始数据 事件流 日志 数仓"] --> T["特征转换 批 与 流"]
    T --> OFF["离线存储 历史特征 时间点查询"]
    T --> ON["在线存储 最新特征 低延迟"]
    OFF --> TR["训练集构造 as-of join"]
    ON --> SV["在线服务 预测"]
    TR --> M["模型训练 回测"]
    M --> SV
    SV --> MON["监控 特征分布 漂移"]
    OFF --> MON
```

图中：同一套转换同时写入离线与在线存储，训练用离线历史、服务用在线最新，并共同接受监控。结论：**一次定义、两处使用**，消除线上线下不一致。

| 组件                      | 作用                                        |
| ----------------------- | ----------------------------------------- |
| **特征定义（registry）**      | 特征名、数据源、转换逻辑、负责人、版本                       |
| **离线存储**                | 数仓/Parquet，存全历史，支持 as-of 查询               |
| **在线存储**                | Redis/DynamoDB 等，毫秒级读最新特征                 |
| **批/流转换**               | Spark/Flink/SQL 计算窗口聚合                    |
| **训练集构造**               | 对每个 `(entity, 预测原点)` 做 point-in-time join |
| **物化（materialization）** | 周期性把离线特征刷新到在线                             |
| **监控**                  | 特征分布、缺失率、新鲜度、漂移                           |

## 常见工具

| 工具                                                | 特点                                                                                                 |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Feast**                                         | 开源，点对点时间正确 join（`get_historical_features`），在线/离线                                                   |
| **Tecton / Hopsworks / Databricks Feature Store** | 托管/平台，含流式特征                                                                                        |
| **自建**：SQL + Parquet + 一致性库                       | 小规模足够；关键是**同一份代码**                                                                                 |
| **mlforecast 等库内特征**                              | 库内自动生成滞后/滚动，并在预测时递归更新，见 [statsforecast 与 NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md) |

## 代码

``` python
import pandas as pd

# 点对点正确的滚动特征：先 shift 再 rolling，保证不含当前及未来
df = df.sort_values(["unique_id", "ds"])
g = df.groupby("unique_id")["y"]
df["lag_7"] = g.shift(7)
df["rmean_28"] = g.transform(lambda s: s.shift(1).rolling(28, min_periods=7).mean())

# as-of join：按"可用时间"取最近一条
facts = pd.read_parquet("promo_plan.parquet")             # 列：entity, avail_ts, promo_flag
samples = pd.DataFrame({"entity": ents, "origin": origins}).sort_values("origin")
facts = facts.sort_values("avail_ts")
train = pd.merge_asof(samples, facts, left_on="origin", right_on="avail_ts", by="entity", direction="backward")

# Feast 风格（示意）
# store.get_historical_features(entity_df=samples_with_event_timestamp, features=["sales:rmean_28", "promo:flag"])
# 线上：store.get_online_features(entity_rows=[{"entity": "sku_1"}], features=[...])

# 线上线下一致性测试：同一批样本，离线算 vs 在线算，比较
assert np.allclose(offline_feat.loc[idx], online_feat.loc[idx], equal_nan=True, atol=1e-6)
```

## 一致性与测试

1.  **同一份转换代码**：用共享库/SQL，避免重复实现；
2.  **单元测试**：构造小序列，验证滞后/滚动不含当前值；
3.  **线上线下对账**：定期抽样对比线上取到的特征与离线重算的特征；
4.  **回放测试**：用历史数据回放流式管线，结果应与批式一致；
5.  **特征版本化**：特征逻辑变更产生新版本，模型绑定特征版本；
6.  **数据质量检查**：缺失率、范围、分布突变，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## 实务建议

1.  小团队可先用"**共享函数库 + 离线 Parquet + as-of join**"，不必上重型平台；
2.  明确每个特征的**事件时间与可用时间**，回测按可用时间模拟，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
3.  未来已知特征要在预测原点时已经存在（计划数据入库时间要早于预测）；
4.  对批量与在线两种模式共用特征，见
    [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)；
5.  把特征分布监控接入漂移告警，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## Reference

  - [Feast - Feature Store for ML](https://docs.feast.dev/)
  - [Sculley et al., Hidden Technical Debt in Machine Learning Systems
    (NeurIPS 2015)](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
  - [Breck et al., The ML Test Score: A Rubric for ML Production
    Readiness and Technical Debt Reduction (IEEE Big
    Data 2017)](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/)
  - [Kaufman et al., Leakage in data mining: Formulation, detection, and
    avoidance (TKDD, 2012)](https://doi.org/10.1145/2382577.2382579)
