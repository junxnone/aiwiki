-----

| Title     | ML Tasks TimeSeries Engineering ServingAPI             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:30:28Z`                                 |
| Updated @ | `2026-12-05T05:30:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1610) |

-----

# 预测服务 API 设计

预测模型要被业务系统调用，需要一个**稳定、可预期**的服务接口。时序预测的 API 与普通分类服务不同：输入是**历史序列 +
协变量**，输出是**多步预测 +
不确定性**，并且要处理**批量序列、时间对齐、缺失与时区**。好的接口设计能减少集成错误与训练-服务偏差。

## 两类服务形态

| 形态           | 说明                 | 适用                                                                           |
| ------------ | ------------------ | ---------------------------------------------------------------------------- |
| **批量预测（离线）** | 定时对全部序列预测，结果写入表/存储 | 零售补货、日级规划，见 [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md) |
| **在线预测（实时）** | 请求时给出最新预测，低延迟      | 实时定价、容量调度                                                                    |
| 流式           | 随事件到达持续更新          | 见 [流处理 Flink 与 Kafka](1614_ML_Tasks_TimeSeries_Engineering_FlinkKafka.md)    |

## 请求与响应示例

``` json
// POST /v1/forecast
{
  "series": [{
    "id": "store_12_sku_345",
    "freq": "D",
    "history": {"start": "2025-01-01", "values": [12, 15, null, 9, 14]},
    "known_future": {"promo": [0, 0, 1, 1, 0, 0, 0]},
    "static": {"category": "dairy"}
  }],
  "horizon": 7,
  "quantiles": [0.1, 0.5, 0.9],
  "model": "champion",
  "timezone": "Asia/Shanghai"
}
```

``` json
// 200 OK
{
  "model_version": "pm-ets-v14",
  "series": [{
    "id": "store_12_sku_345",
    "forecast_start": "2025-01-06",
    "mean": [13.1, 13.4, 16.0, 15.2, 13.0, 12.8, 13.2],
    "quantiles": {"0.1": [8,8,10,9,8,8,8], "0.9": [18,19,22,21,18,18,19]}
  }],
  "warnings": ["series store_12_sku_345: 1 missing value imputed"]
}
```

## 设计要点

| 方面    | 建议                                                                                        |
| ----- | ----------------------------------------------------------------------------------------- |
| 时间语义  | 明确 `start`、`freq`、**时区**；用 ISO 8601；预测起点的定义要写清                                            |
| 缺失    | 允许 `null`，响应里**返回处理方式与告警**，而不是静默处理                                                        |
| 协变量   | 区分**历史协变量**、**已知未来协变量**、**静态属性**；长度校验（未来协变量必须覆盖 horizon）                                  |
| 输出    | 点预测 + 分位数；预测区间的含义（名义覆盖率）写入文档                                                              |
| 版本    | `model_version` 回传；API 版本化（`/v1`）；兼容性策略                                                   |
| 批量    | 一次请求多序列，**限制批大小**；异步任务模式（提交 → 轮询/回调）                                                      |
| 幂等与追溯 | 请求 ID、记录输入与输出以便**回溯评估**，见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md) |
| 错误    | 明确的错误码：输入过短、频率不匹配、未知序列、超时                                                                 |

## 延迟与吞吐

端到端延迟由数据拉取、预处理、推理、后处理组成：

$$
T\_{\\text{e2e}}=T\_{\\text{fetch}}+T\_{\\text{pre}}+T\_{\\text{infer}}+T\_{\\text{post}},\\qquad
\\text{吞吐}\\approx\\frac{B}{T\_{\\text{infer}}(B)} $$

其中：

  - $B$：批大小；$T\_{\\text{infer}}(B)$：批大小为 $B$
    的推理时间；批处理摊薄固定开销，提升吞吐但增加单请求延迟
  - 瓶颈常在**数据拉取与预处理**而非模型本身；缓存最近窗口、预先计算特征可显著降低
    $T\_{\\text{fetch}},T\_{\\text{pre}}$，见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)

## 避免训练-服务偏差

1.  **预处理逻辑复用**：服务端与训练使用同一份特征/归一化代码与参数，随模型一并版本化，见
    [模型注册与版本](1607_ML_Tasks_TimeSeries_Engineering_ModelRegistry.md)。
2.  **输入校验**：长度 ≥ 回看窗口、频率一致、时间戳单调、无未来泄漏。
3.  **安全**：认证、限流、输入大小限制，见 [Agent 安全](1095_LM_Agent_Security.md)
    的通用原则；部署加速见 [ONNX Runtime 与
    TensorRT](1611_ML_Tasks_TimeSeries_Engineering_ONNXTensorRT.md)。

## Reference

  - Fielding, *Architectural Styles and the Design of Network-based
    Software Architectures*（REST）, PhD thesis, 2000
  - Nixtla / sktime 等库的预测服务示例文档
  - Sculley et al., *Hidden Technical Debt in Machine Learning Systems*,
    NeurIPS 2015
