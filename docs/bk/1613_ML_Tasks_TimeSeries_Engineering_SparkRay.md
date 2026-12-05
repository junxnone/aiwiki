-----

| Title     | ML Tasks TimeSeries Engineering SparkRay               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:32:30Z`                                 |
| Updated @ | `2026-12-05T05:32:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1613) |

-----

# Spark 与 Ray 分布式预测

零售、IoT、金融常需要**对数万到数百万条序列**分别预测。单机顺序训练会花上数天。这类问题大多是\*\*"尴尬并行"**（embarrassingly
parallel）——每条序列的本地模型**互不依赖\*\*，非常适合分布式。**Spark** 与 **Ray**
是两种主流选择：前者擅长**数据并行的表格/分组计算**，后者擅长**灵活的任务与 Actor
并行、以及 GPU 训练**。

## 两种并行模式

| 模式              | 适用                                  | 做法                                                                                  |
| --------------- | ----------------------------------- | ----------------------------------------------------------------------------------- |
| **按序列并行（本地模型）** | 每条序列一个统计/小模型（ETS、ARIMA、LightGBM 局部） | 按 `series_id` 分组，对每组独立拟合并预测                                                         |
| **按数据并行（全局模型）** | 一个深度/GBDT 全局模型，数据量大                 | 分布式训练（DDP、Horovod、Ray Train），见 [PyTorch 多卡 DDP](0597_Tools_Pytorch_mGPUs_DDP.md)    |
| 超参数搜索并行         | 大量试验                                | Ray Tune / Spark 并行试验，见 [超参数搜索与 Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md) |
| 批量推理            | 大量序列用预训练模型                          | 分片后在多 GPU/多节点推理                                                                     |

## Spark：分组并行（pandas UDF）

``` python
# 每个分组（一条序列）交给一个 Python 函数，在集群各 executor 并行执行
def forecast_one(pdf):
    # pdf: 单个 series_id 的 pandas DataFrame
    model = fit_ets(pdf["y"])
    return make_forecast_frame(pdf["series_id"].iloc[0], model.forecast(14))

result = sdf.groupBy("series_id").applyInPandas(forecast_one, schema=out_schema)
```

## Ray：任务与 Actor

``` python
import ray
@ray.remote
def forecast_one(series):          # 每条序列一个远程任务
    return fit_and_predict(series)

futures = [forecast_one.remote(s) for s in series_list]
results = ray.get(futures)
```

## 加速比与瓶颈

理想情况下加速比与并行度成正比，实际受固定开销与不均衡限制，可用 **Amdahl 定律**估计：

$$ S(p)=\\frac{1}{(1-f)+\\dfrac{f}{p}},\\qquad
\\text{效率}=\\frac{S(p)}{p} $$

其中：

  - $p$：并行的工作进程/核数；$f$：可并行部分占总时间的比例（$0\\le f\\le1$）
  - $S(p)$：加速比；当 $f\<1$ 时，$S(p)\\le
    \\dfrac1{1-f}$——数据读取、汇总、任务调度等**串行部分**限制了上限

## 实践要点

| 问题       | 建议                                                                                                                                                                                                |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 序列长度严重不均 | 少数长序列拖慢整体（"长尾"）；按长度分桶、拆分任务                                                                                                                                                                        |
| 小任务开销    | 每条序列任务过小时调度开销占主导；**把多条序列打包成一个任务**（批处理）                                                                                                                                                            |
| 序列化与数据搬运 | 避免把大对象反复序列化；用对象存储/共享内存（Ray 的 object store）                                                                                                                                                        |
| 数据格式     | 列式存储与分区（按 `series_id` 哈希或日期），见 [Parquet 存储](1383_ML_Tasks_TimeSeries_Data_ParquetStorage.md)                                                                                                      |
| 可复现      | 固定随机种子；记录每条序列的模型与参数，见 [MLflow 实验追踪](1606_ML_Tasks_TimeSeries_Engineering_MLflow.md)                                                                                                               |
| 库支持      | `statsforecast`（内置 Spark/Ray/Dask 后端）、`mlforecast`、`neuralforecast`，见 [statsforecast](1341_ML_Tasks_TimeSeries_Tools_statsforecast.md)、[mlforecast](1342_ML_Tasks_TimeSeries_Tools_mlforecast.md) |

## 选择建议

1.  **只有几千条序列**：单机多进程（`statsforecast` 默认并行）往往已够，**不要过早引入集群**。
2.  已有 Spark 数据平台、结果要落到数据仓库：用 Spark；需要 GPU 训练、复杂任务图、在线服务：用 Ray。
3.  在线低延迟场景见 [预测服务 API
    设计](1610_ML_Tasks_TimeSeries_Engineering_ServingAPI.md)；流式见 [流处理
    Flink 与 Kafka](1614_ML_Tasks_TimeSeries_Engineering_FlinkKafka.md)。
4.  成本核算（集群开销 vs 节省时间）见
    [成本与能耗核算](1615_ML_Tasks_TimeSeries_Engineering_CostEnergy.md)。

## Reference

  - Moritz et al., *Ray: A Distributed Framework for Emerging AI
    Applications*, OSDI 2018
  - Zaharia et al., *Apache Spark: A Unified Engine for Big Data
    Processing*, Communications of the ACM, 2016
  - Garza et al., *StatsForecast: Lightning fast forecasting with
    statistical and econometric models*（Nixtla）
