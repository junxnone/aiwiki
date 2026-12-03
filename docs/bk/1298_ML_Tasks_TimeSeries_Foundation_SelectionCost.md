-----

| Title     | ML Tasks TimeSeries Foundation SelectionCost           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:07:09Z`                                 |
| Updated @ | `2026-12-03T04:07:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1298) |

-----

# 基础模型选型与部署成本

时序基础模型层出不穷（Chronos、TimesFM、Moirai、MOMENT、Lag-Llama、Toto、TTM、Sundial……），在榜单上各有胜负。真正落地时，**精度只是选型的一个维度**：许可证、推理延迟、显存、是否支持协变量与概率输出、能否微调、量化/导出是否友好，同样关键。本文给出一套**面向工程的选型清单与成本核算方法**。零样本评估见
[零样本评估与基准
GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)，总览见
[基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)。

## 选型维度

``` mermaid
flowchart TD
    A["业务需求"] --> B["任务 预测 分类 异常 插补"]
    A --> C["数据 单变量 多变量 协变量 频率 长度"]
    A --> D["输出 点 分位数 样本"]
    A --> E["约束 延迟 吞吐 显存 许可 隐私 部署环境"]
    B --> F["候选模型"]
    C --> F
    D --> F
    E --> F
    F --> G["回测对比 加 成本核算"]
    G --> H["选定 或 零样本 微调 专用模型 组合"]
```

图中：任务、数据、输出与约束共同筛出候选，再用回测与成本核算定夺。结论：**先用约束过滤，再比精度**。

| 维度        | 要问的问题                                                                                   |
| --------- | --------------------------------------------------------------------------------------- |
| **任务覆盖**  | 只做预测？还要分类/异常/插补（MOMENT 类通用模型）？                                                          |
| **输入**    | 单变量 / 多变量 / 协变量支持？见 [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)      |
| **输出**    | 点 / 分位数 / 样本路径？见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md) |
| **上下文长度** | 业务需要的历史长度是否在模型支持范围                                                                      |
| **频率与领域** | 是否覆盖你的采样频率（秒级？月度？）                                                                      |
| **精度**    | 在**自己数据**的回测上，而非仅看论文榜单                                                                  |
| **许可证**   | Apache-2.0 / MIT 可商用；部分模型有非商用限制                                                         |
| **隐私合规**  | 数据能否离开本地？是否需要私有化部署                                                                      |
| **可微调性**  | 是否提供训练代码与适配器，见 [微调 全参数 LoRA 线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)    |
| **生态**    | 是否被 GluonTS / Nixtla / AutoGluon-TimeSeries / Hugging Face 集成                           |
| **维护活跃度** | 版本迭代、文档、社区                                                                              |

## 常见模型对照（量级，供筛选）

| 模型                         | 规模         | 输入         | 概率输出           | 协变量             | 备注                                                                           |
| -------------------------- | ---------- | ---------- | -------------- | --------------- | ---------------------------------------------------------------------------- |
| **Chronos / Chronos-Bolt** | 8M\~710M   | 单变量        | 采样 / 分位数（Bolt） | 否（Chronos-2 支持） | T5 骨架，Bolt 推理快数倍，见 [Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md) |
| **TimesFM**                | 200M\~500M | 单变量（+XReg） | 分位数            | 部分              | Google，decoder-only patch                                                    |
| **Moirai / Moirai-MoE**    | 14M\~311M  | 任意变量       | 分布混合           | 是               | Salesforce，any-variate                                                       |
| **MOMENT**                 | 40M\~385M  | 多任务        | 点（默认）          | 否               | 多任务通用，见 [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)              |
| **Lag-Llama**              | \~2.5M     | 单变量        | Student-t      | 弱               | 小而开源                                                                         |
| **TTM（Tiny Time Mixers）**  | 1M\~5M     | 多变量        | 点              | 是（微调）           | IBM，**极小**，CPU 可跑                                                            |
| **Toto**                   | 100M+      | 多变量        | 分布             | 弱               | Datadog，面向可观测性指标                                                             |

（规模与能力随版本变化，以官方文档为准。）

## 部署成本核算

成本由三部分组成：

$$ C\_{\\text{total}}=C\_{\\text{infer}}\\cdot
N\_{\\text{calls}}+C\_{\\text{ft}}+C\_{\\text{ops}} $$

其中：

  - $C\_{\\text{infer}}$：单次推理成本（GPU/CPU 时间 ×
    单价）；$N\_{\\text{calls}}$：调用次数（序列数 × 预测频次）；
  - $C\_{\\text{ft}}$：（可选）微调成本；
  - $C\_{\\text{ops}}$：运维成本（部署、监控、模型更新、人力）。

| 因素           | 影响                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------ |
| **模型参数量**    | 显存与延迟；小模型（TTM、Lag-Llama）可 CPU 推理                                                           |
| **采样型输出**    | 概率预测需多次采样，延迟 ×$M$，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md) |
| **上下文长度**    | 注意力 $O(L^2)$，patch 化缓解                                                                     |
| **批量大小**     | 批量推理摊薄固定开销，见 [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)              |
| **序列数量**     | 百万序列需要吞吐规划                                                                                 |
| **精度 vs 成本** | 小模型 + 本地统计基线可能"够用"：用**成本-精度曲线**决定                                                          |

估算方法：在目标硬件上实测，固定批量与上下文长度：

``` python
import time, torch

def measure(pipe, series_list, H, ctx=512, bs=64, n_samples=20):
    t0 = time.time(); n = 0
    for i in range(0, len(series_list), bs):
        batch = [torch.tensor(s[-ctx:], dtype=torch.float32) for s in series_list[i:i + bs]]
        _ = pipe.predict(batch, prediction_length=H, num_samples=n_samples)
        n += len(batch)
    dt = time.time() - t0
    return {"series_per_sec": n / dt, "ms_per_series": 1000 * dt / n,
            "peak_mem_MB": torch.cuda.max_memory_allocated() / 2**20 if torch.cuda.is_available() else None}
```

## 部署形态

| 形态             | 说明                                                                                           | 适合                                                                       |
| -------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **托管 API**     | 使用厂商接口（TimeGPT 等）                                                                            | 快速试验，数据可外送                                                               |
| **自托管 GPU 服务** | Triton / TorchServe / vLLM 风格                                                                | 高吞吐，中大型模型                                                                |
| **CPU 推理**     | 小模型 + ONNX/OpenVINO 量化，见 [OpenVINO 部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md) | 成本敏感、边缘                                                                  |
| **边缘端**        | 极小模型（TTM、线性）                                                                                 | 离线设备，见 [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md) |
| **批处理**        | 离线夜间批量预测                                                                                     | 补货计划、容量规划                                                                |

## 决策建议

1.  **没有历史数据 / 冷启动**：零样本基础模型；
2.  **有足够历史、序列同质**：全局 GBDT 或专用深度模型常**更便宜更准**，见 [LightGBM
    全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)；
3.  **需要快速覆盖大量异构序列**：基础模型零样本 + 统计基线组合，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)；
4.  **强协变量**：支持协变量的模型或 GBDT/TFT；
5.  **极低延迟/边缘**：小模型或线性/统计，见 [岭回归与
    SVR](1259_ML_Tasks_TimeSeries_ML_RidgeSVR.md)；
6.  **数据敏感**：自托管开源模型；
7.  一律与**强基线**同台回测，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)、[滚动起点回测
    expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
8.  保留**回退方案**：基础模型异常时降级到统计基线，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## Reference

  - [Aksu et al., GIFT-Eval (2024,
    arXiv 2410.10393)](https://arxiv.org/abs/2410.10393)
  - [Ansari et al., Chronos (2024,
    arXiv 2403.07815)](https://arxiv.org/abs/2403.07815)
  - [Ekambaram et al., Tiny Time Mixers (TTMs): Fast Pre-trained Models
    for Enhanced Zero/Few-Shot Forecasting of Multivariate Time Series
    (NeurIPS 2024, arXiv 2401.03955)](https://arxiv.org/abs/2401.03955)
  - [Shchur et al., AutoGluon-TimeSeries: AutoML for Probabilistic Time
    Series Forecasting (AutoML 2023,
    arXiv 2308.05566)](https://arxiv.org/abs/2308.05566)
