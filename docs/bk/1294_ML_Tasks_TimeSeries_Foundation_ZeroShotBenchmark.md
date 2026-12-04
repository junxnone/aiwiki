-----

| Title     | ML Tasks TimeSeries Foundation ZeroShotBenchmark       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:00:36Z`                                 |
| Updated @ | `2026-12-04T03:51:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1294) |

-----

# 零样本评估与基准 GIFT-Eval

**零样本预测**（zero-shot
forecasting）：不在目标数据集上做任何训练或微调，直接用预训练**基础模型**预测。它大大降低了使用门槛（没有历史也能预测、不需要训练管线），但也带来一个关键的评估难题：\*\*怎么保证评测是公平的？\*\*预训练语料可能包含了测试数据（**数据泄漏**），不同论文用不同数据集、不同指标，结果不可比。**GIFT-Eval**
等基准正是为解决这些问题而设计。基础模型总览见
[基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)，具体模型见
[Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md)、[MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)。

> **延伸阅读**：GIFT-Eval 基准的组成、特征分组与榜单解读，见 [GIFT-Eval
> 基准详解](1347_ML_Tasks_TimeSeries_Foundation_GIFTEval.md)。

## 零样本评估的要点

``` mermaid
flowchart TD
    A["预训练语料"] --> M["基础模型"]
    M --> Z["零样本 直接预测 目标数据集"]
    M --> F["少样本或微调 再预测"]
    T["测试数据"] --> Z
    T --> F
    A -. "不得包含" .-> T
    Z --> E["与基线比较 统计 深度 全局"]
    F --> E
```

图中：预训练语料不应包含测试数据，否则零样本结果被高估；评估时与零样本和微调两类设置并列，并与强基线对比。结论：**防泄漏、统一协议、与强基线对比**是三条底线。

| 问题                       | 说明                           | 做法                                                                                                   |
| ------------------------ | ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| **预训练泄漏（contamination）** | 测试序列或其祖先（同一来源、重叠时间段）已在预训练中出现 | 测试集的**时间段**也应晚于预训练截止；或明确标注哪些数据集"见过"，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)          |
| **数据集不统一**               | 各论文挑选数据集与预测长度                | 使用统一基准                                                                                               |
| **指标不统一**                | MSE、MAE、sMAPE、CRPS 混用        | 统一为 MASE + CRPS/WQL，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)                |
| **缺少强基线**                | 只和弱基线比                       | 加入季节朴素、ETS、AutoARIMA、全局 GBDT 与深度模型，见 [朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md) |
| **频率/长度覆盖不足**            | 只测小时/日                       | 覆盖多频率、多领域、短/中/长预测                                                                                    |
| **只报均值**                 | 掩盖失败案例                       | 报告几何平均、排名与各域结果                                                                                       |
| **回看长度不一致**              | 基础模型上下文长度不同                  | 统一或各自最佳并说明，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)                  |

## GIFT-Eval

**GIFT-Eval**（General Time Series Forecasting Model
Evaluation，Salesforce, 2024）：一个面向基础模型的**综合基准**。

| 特点     | 说明                                                           |
| ------ | ------------------------------------------------------------ |
| 规模     | **约 28 个数据集、97 个配置**（含不同频率与预测长度），**超过 14 万条序列、约 1.77 亿数据点**  |
| 覆盖     | 7 大领域（能源、交通、销售、网络运维、气象、医疗、经济等）；10 种频率（秒级到年）；单变量与多变量；短/中/长期预测 |
| 数据特性标注 | 每个数据集标注 **趋势、季节、平稳性、波动性、域**等特征，可**分组分析**模型在何种数据上强/弱          |
| 预训练语料  | 提供配套的 **GIFT-Eval Pretrain**（与测试数据不重叠），用于公平预训练               |
| 指标     | 点预测 **MASE**、概率预测 **CRPS**（归一化版本），并用几何平均与排名汇总                |
| 榜单     | 公开 leaderboard，对比统计、深度、基础模型，并标注是否有**测试泄漏**                   |

意义：用**同一数据、同一协议、同一指标**比较各类模型，并能回答"基础模型在什么类型的数据上比专用模型好"。

## 其他基准

| 基准                             | 来源         | 特点                                                                                             |
| ------------------------------ | ---------- | ---------------------------------------------------------------------------------------------- |
| **Monash Forecasting Archive** | Monash     | 30 个数据集、数十万序列，经典全局预测基准，见 [M3 M4 M5 预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)     |
| **Chronos Benchmark I / II**   | Amazon     | Chronos 论文的域内/零样本评测（42 个数据集）                                                                   |
| **Time-Series-Library / TFB**  | 清华         | LTSF 与更全面的公平基准，见 [Time-Series-Library 复现](1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary.md) |
| **ProbTS**                     |            | 概率预测基准                                                                                         |
| **fev (Forecast EValuation)**  | Amazon     | 轻量的预测评估库与排行                                                                                    |
| **TSB-AD / TSB-UAD**           |            | 异常检测基准，见 [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)                        |
| **Moirai LOTSA 评测**            | Salesforce | 大规模预训练评测                                                                                       |

## 聚合指标

多数据集、多量纲时常用**相对于基线的几何平均**：

$$
\\text{Rel}=\\Bigl(\\prod\_{d=1}^{D}\\frac{\\text{Err}\_d(\\text{model})}{\\text{Err}\_d(\\text{baseline})}\\Bigr)^{1/D}
$$

其中：

  - $D$：数据集（或配置）数量；
  - $\\text{Err}\_d$：在数据集 $d$ 上的误差（如 MASE 或 CRPS）；
  - baseline 通常取**季节朴素**；
  - 几何平均对尺度不敏感，避免一个大误差的数据集主导；$\\text{Rel}\<1$ 表示优于基线。

也可报告**平均排名**与**胜率**（在多少数据集上优于基线）。

## 评估零样本模型的清单

1.  **查数据溯源**：模型的预训练语料是否包含测试数据；
2.  统一**回看窗口、预测长度、频率**；
3.  与**强基线**同台：AutoETS、AutoARIMA、Theta、全局 LightGBM、PatchTST 微调；
4.  同时报告**点与概率**指标；
5.  报告**推理成本**（延迟、显存）与部署复杂度，见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)；
6.  按**数据特征分组**（季节强度、趋势、间歇性）分析，找出失败场景；
7.  对**业务自有数据**做小规模回测，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)，再决定零样本/微调/自训，见
    [微调 全参数 LoRA
    线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)。

## 代码

``` python
import numpy as np

def mase(y, yhat, y_train, m=1):
    scale = np.mean(np.abs(y_train[m:] - y_train[:-m]))
    return np.mean(np.abs(y - yhat)) / scale

def geo_mean_rel(model_errs, baseline_errs):
    r = np.array(model_errs) / np.array(baseline_errs)
    return float(np.exp(np.mean(np.log(r))))

# Chronos 零样本示例
# from chronos import ChronosPipeline
# pipe = ChronosPipeline.from_pretrained("amazon/chronos-t5-small")
# fc = pipe.predict(context=torch.tensor(history), prediction_length=24, num_samples=20)
# 点预测：fc.median(dim=1).values；概率：fc 的样本分位数

# GIFT-Eval：按官方仓库的数据加载与 evaluate 脚本，得到各配置 MASE/CRPS，再做几何平均与排名
```

## Reference

  - [Aksu et al., GIFT-Eval: A Benchmark For General Time Series
    Forecasting Model Evaluation (2024,
    arXiv 2410.10393)](https://arxiv.org/abs/2410.10393)
  - [Ansari et al., Chronos: Learning the Language of Time Series (2024,
    arXiv 2403.07815)](https://arxiv.org/abs/2403.07815)
  - [Godahewa et al., Monash Time Series Forecasting Archive
    (NeurIPS 2021, arXiv 2105.06643)](https://arxiv.org/abs/2105.06643)
  - [GIFT-Eval Leaderboard (Hugging
    Face)](https://huggingface.co/spaces/Salesforce/GIFT-Eval)
