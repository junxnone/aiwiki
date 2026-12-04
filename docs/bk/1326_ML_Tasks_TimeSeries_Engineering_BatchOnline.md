-----

| Title     | ML Tasks TimeSeries Engineering BatchOnline            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:25:57Z`                                 |
| Updated @ | `2026-12-04T03:50:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1326) |

-----

# 批量预测与在线更新

> **生产运行系列**：[批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)（管线与更新）→
> [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)（特征一致性）→
> [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)（漂移与重训）→
> [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)（线上监控）→
> [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)（决策）。

预测系统进入生产后，要回答两个工程问题：**怎么给成千上万条序列按时产出预测（批量预测）**，以及**随着新数据到来怎么更新模型和预测（在线更新）**。常见需求包括：每天凌晨为全部
SKU 预测未来 28 天、每 5 分钟为所有监控指标滚动预测。本文讲**批处理管线设计、重训/更新策略、增量与在线学习**。模型层面的漂移见
[概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)，监控见
[预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## 批量预测管线

``` mermaid
flowchart LR
    A["数据源 增量拉取"] --> B["特征与清洗 对齐 缺失 异常"]
    B --> C["分块 分区 序列分片"]
    C --> D["并行预测 模型加载 复用"]
    D --> E["后处理 协调 取整 非负 截断"]
    E --> F["写入 预测表 版本 时间戳"]
    F --> G["下游 消费 与 监控"]
```

图中：增量拉取数据、清洗、分片并行预测、后处理、写入带版本的预测表。结论：批量预测的关键是**可重复、可回溯、可扩展**。

| 环节        | 要点                                                                                                  |
| --------- | --------------------------------------------------------------------------------------------------- |
| **数据拉取**  | 只拉增量或固定窗口；记录**数据截止时间**（as-of），避免用到预测时点之后的数据，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md) |
| **特征**    | 与训练**同一份代码**（或特征存储），见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)             |
| **分片并行**  | 按 `unique_id` 哈希分块；进程/线程/Spark/Ray；模型只加载一次，复用                                                       |
| **模型加载**  | 全局模型一个文件；局部模型（每序列一个）需要模型仓库与缓存                                                                       |
| **推理批量**  | 大 batch 提高吞吐，见 [OpenVINO 部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)                  |
| **后处理**   | 非负截断、取整、层级协调（见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)）、业务约束                  |
| **写入**    | 预测表主键 `(unique_id, forecast_origin, target_ts, model_version)`，保留历史预测以便回测                           |
| **幂等与重跑** | 同一输入重跑得到同一结果；失败可分片重试                                                                                |
| **调度**    | Airflow/Cron；依赖数据就绪检查                                                                               |
| **回退**    | 单序列失败时回退到统计基线（季节朴素/ETS），见 [朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)           |

保留**预测原点（forecast origin）**：每次预测都存下"在 $t\_0$ 做出的对 $t\_0+h$
的预测"。事后用实际值与存下的预测对比，才能做真实的**线上回溯评估**（而非用当前模型重算的"事后诸葛"）。

## 在线更新的几个层次

| 层次          | 内容                                   | 成本   | 适用                                                                                  |
| ----------- | ------------------------------------ | ---- | ----------------------------------------------------------------------------------- |
| **只更新输入**   | 模型不变，用最新数据重新预测                       | 极低   | 模型稳定；多数深度/GBDT 模型日常做法                                                               |
| **更新状态**    | 递归/状态模型更新滤波状态（卡尔曼、ETS 的状态）           | 低    | 状态空间、指数平滑，见 [状态空间模型与卡尔曼滤波](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)        |
| **增量/在线学习** | 用新样本更新参数（SGD、`partial_fit`、在线 ARIMA） | 低\~中 | 流式、漂移                                                                               |
| **微调**      | 近期数据上少量步微调                           | 中    | 基础模型/深度模型适应，见 [微调 全参数 LoRA 线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md) |
| **定期重训**    | 按周/月用全部（或滑窗）数据重新训练                   | 中\~高 | 通用、最稳妥                                                                              |
| **事件触发重训**  | 监控到漂移/精度下降时触发                        | 视触发  | 与监控联动，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)                 |

### 状态更新的例子：指数平滑与卡尔曼

简单指数平滑每来一个观测，只需 $O(1)$ 更新水平：

$$ \\ell\_t=\\alpha,y\_t+(1-\\alpha),\\ell\_{t-1},\\qquad \\hat
y\_{t+h\\mid t}=\\ell\_t $$

其中 $\\ell\_t$ 为当前水平（唯一的状态），$\\alpha$ 为平滑系数；无需存历史、无需重训，非常适合流式批量，见
[移动平均与加权平滑](1234_ML_Tasks_TimeSeries_Classical_MovingAverage.md)。

### 在线梯度更新

对线性/线性化模型，用新样本 $(x\_t,y\_t)$ 做一步 SGD：

$$ \\mathbf w\\leftarrow\\mathbf w-\\eta,\\nabla\_{\\mathbf
w},\\ell\\bigl(y\_t,\\mathbf w^{\\top}x\_t\\bigr) $$

其中 $\\eta$ 为学习率，$\\ell$ 为损失；$\\eta$ 固定使模型**遗忘旧数据**、适应漂移，$\\eta$
衰减则趋于稳定。需要**防止灾难性遗忘与不稳定**：学习率裁剪、保留一个验证集监控。

## 时间切分与更新频率

| 决策         | 建议                                                                                      |
| ---------- | --------------------------------------------------------------------------------------- |
| **重训频率**   | 与业务节奏和漂移速度匹配：零售按周，运维指标按天/小时，工业设备按月；用回测对比"不重训 / 每周 / 每月"                                 |
| **训练窗口**   | 扩展窗口 vs 滑动窗口，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md) |
| **预测频率**   | 每日/每小时滚动；**预测起点前移**时，用最新数据                                                              |
| **新序列冷启动** | 全局模型/基础模型零样本，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)                  |
| **模型版本**   | 版本化，保留上一版本可回滚；A/B 或影子模式对比                                                               |
| **数据修订**   | 历史数据被修订时，重新计算特征并考虑重训                                                                    |

## 代码

``` python
import pandas as pd
from concurrent.futures import ProcessPoolExecutor
import joblib

model = joblib.load("model_v12.pkl")                       # 全局模型，加载一次

def predict_chunk(ids):
    sub = fetch_features(ids, asof=ASOF)                   # 与训练一致的特征，限定 as-of 时间
    p = model.predict(sub)
    out = postprocess(p)                                   # 非负、协调、取整
    out["forecast_origin"] = ASOF; out["model_version"] = "v12"
    return out

ids = list_all_series()
chunks = [ids[i:i + 5000] for i in range(0, len(ids), 5000)]
with ProcessPoolExecutor(8) as ex:
    parts = list(ex.map(predict_chunk, chunks))
pred = pd.concat(parts)
pred.to_parquet(f"forecasts/origin={ASOF}/part.parquet")   # 分区存储，保留历史预测

# 在线更新（sklearn 的 partial_fit 示例）
from sklearn.linear_model import SGDRegressor
reg = SGDRegressor(learning_rate="constant", eta0=1e-3)
for X_new, y_new in stream_batches():
    reg.partial_fit(X_new, y_new)
```

## 实务建议

1.  **先把批量做对**：可重复、有 as-of、存预测原点、有回退；
2.  在线更新**从简单开始**：只更新输入 + 定期重训，必要时才上增量学习；
3.  重训前后做**回测对比**，通过才发布（模型门禁）；
4.  为每个序列保存**训练时的归一化统计量**或使用实例归一化，见 [归一化
    RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)；
5.  大规模场景用分片并行，监控各分片耗时与失败；
6.  预测结果要对接业务系统与决策，见
    [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)。

## Reference

  - [Hyndman & Athanasopoulos, Forecasting: Principles and Practice -
    Practical forecasting
    issues](https://otexts.com/fpp3/practical.html)
  - [Gama et al., A survey on concept drift adaptation (ACM
    CSUR, 2014)](https://doi.org/10.1145/2523813)
  - [Sculley et al., Hidden Technical Debt in Machine Learning Systems
    (NeurIPS 2015)](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
  - [Nixtla - Forecasting at scale](https://nixtlaverse.nixtla.io/)
