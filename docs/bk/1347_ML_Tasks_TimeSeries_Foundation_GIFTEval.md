-----

| Title     | ML Tasks TimeSeries Foundation GIFTEval                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:45:20Z`                                 |
| Updated @ | `2026-12-04T03:45:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1347) |

-----

# GIFT-Eval 基准详解

[零样本评估与基准
GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)
从方法论角度讨论了零样本评估的要点。本文单独展开 **GIFT-Eval**
这个基准：它由哪些数据组成、如何**按数据特性分组分析**、指标与聚合方式、与预训练语料的关系、榜单怎么读，以及使用时的常见误区。它是目前评估**时序基础模型**最系统的公开基准之一。

## 为什么需要它

在 GIFT-Eval 之前，各基础模型论文**各自挑选数据集与指标**：Chronos 用 Benchmark I/II，Moirai 用
LSF 与 Monash，TimesFM 用 Monash 与
ETT，导致结果无法比较。更严重的是，各模型的预训练语料不同，**测试数据是否出现在预训练中**常常不透明。GIFT-Eval
的目标：

| 目标   | 做法                            |
| ---- | ----------------------------- |
| 统一数据 | 一个覆盖多领域、多频率、多变量的数据集合          |
| 统一指标 | 点预测与概率预测使用同一套归一化指标            |
| 防泄漏  | 提供与测试**不重叠**的预训练语料，并记录各模型是否泄漏 |
| 可诊断  | 给每个数据集标注**特征**，可按特征分组看模型强弱    |
| 公开榜单 | 提交结果，持续对比                     |

## 数据组成

| 维度   | 内容                                             |
| ---- | ---------------------------------------------- |
| 规模   | 约 28 个数据集、97 种配置（数据集 × 预测长度 × 频率等），十万级序列，亿级数据点 |
| 领域   | 能源、交通、销售、网络运维（云）、气象、医疗、经济等                     |
| 频率   | 从秒/分钟级到年度，共约 10 种                              |
| 变量   | 单变量与多变量均有；部分含协变量                               |
| 预测长度 | 短、中、长三档                                        |

表后说明：上述规模为论文给出的量级，具体数量随版本更新；使用时以官方仓库为准。

### 数据特征标注

GIFT-Eval 为每个数据集计算并标注一组**时序特征**（来自 tsfeatures 类的统计量）：

| 特征             | 含义               | 用途          |
| -------------- | ---------------- | ----------- |
| 趋势强度、季节强度      | STL 分解后趋势/季节方差占比 | 判断数据是否"易预测" |
| 平稳性            | 单位根检验结果          | 是否需要差分      |
| 波动性 / 熵        | 序列复杂度            | 噪声大的数据难预测   |
| 领域、频率、预测长度、变量数 | 元数据              | 分组汇总        |

特征强度的定义例（STL 分解 $y=T+S+R$）：

$$ F\_T=\\max\\Bigl(0,\\
1-\\frac{\\text{Var}(R)}{\\text{Var}(T+R)}\\Bigr),\\qquad
F\_S=\\max\\Bigl(0,\\ 1-\\frac{\\text{Var}(R)}{\\text{Var}(S+R)}\\Bigr)
$$

其中 $\\text{Var}(\\cdot)$ 为样本方差，$F\_T,F\_S\\in\[0,1\]$ 越接近 1 说明趋势/季节越强；这与
[STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)
中的强度定义一致。**按特征分组**能回答"某基础模型在强季节数据上是否更好、在高噪声数据上是否退化"。

## 指标与聚合

| 层面   | 指标                       | 说明                                                                              |
| ---- | ------------------------ | ------------------------------------------------------------------------------- |
| 点预测  | **MASE**                 | 以季节朴素为尺度的缩放误差，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md) |
| 概率预测 | **CRPS**（以分位数近似）并按序列尺度归一 | 见 [概率预测评估 CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)                    |
| 数据集内 | 各序列、各窗口平均                | 多个预测窗口取平均                                                                       |
| 跨数据集 | **相对季节朴素的几何平均**、**排名**   | 避免量级差异                                                                          |

几何平均聚合：

$$
\\text{Score}=\\Bigl(\\prod\_{d=1}^{D}\\frac{\\text{Err}\_d(\\text{model})}{\\text{Err}\_d(\\text{SeasonalNaive})}\\Bigr)^{1/D}
$$

其中 $D$ 为配置数，$\\text{Err}\_d$ 为在配置 $d$ 上的 MASE 或归一化
CRPS；$\\text{Score}\<1$ 表示优于季节朴素。

## 如何读榜单

| 看点          | 解释                                                                                     |
| ----------- | -------------------------------------------------------------------------------------- |
| **泄漏标记**    | 某些模型的预训练语料包含部分测试数据，榜单会标注"测试泄漏"；对比时只与同样无泄漏的模型比较或分开看                                     |
| **模型类别**    | 统计、深度、基础模型（零样本/微调）分别标注；基础模型零样本通常好于多数深度专用模型，**不一定好于调好的统计组合**                            |
| **分组结果**    | 按领域、频率、特征分组：不同模型在不同组别排名差异很大                                                            |
| **点 vs 概率** | 点预测排名与概率排名可以不一致                                                                        |
| **成本**      | 榜单精度之外要看推理时间与参数量，见 [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md) |

## 使用误区

1.  **只看总分**：总分高的模型可能在你的领域/频率上并不占优，要看分组结果；
2.  **忽略泄漏**：把有泄漏的模型与无泄漏模型直接比较；
3.  **把零样本当终点**：业务里还应与微调、全局 GBDT、统计组合比较，见 [微调 全参数 LoRA
    线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)；
4.  **误读上下文设置**：不同模型使用不同上下文长度，需要统一或各自最佳并说明，见
    [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)；
5.  **协变量与多变量任务**：并非所有模型都支持，榜单对不支持的模型有不同处理，见
    [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)；
6.  **用榜单代替自己的回测**：最终仍需在自有数据上做滚动回测，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 与其他基准的关系

| 基准                       | 侧重                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------ |
| **GIFT-Eval**            | 基础模型综合评估，含泄漏管理与特征分组                                                                  |
| Monash 预测档案              | 经典全局预测数据集合，见 [M3 M4 M5 预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)       |
| Chronos Benchmark I / II | Chronos 的域内/零样本评测                                                                    |
| TFB / TSLib              | 长期预测的统一管线，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| fev                      | 轻量预测评估库与排行                                                                           |

## Reference

  - [Aksu et al., GIFT-Eval: A Benchmark For General Time Series
    Forecasting Model Evaluation (2024,
    arXiv 2410.10393)](https://arxiv.org/abs/2410.10393)
  - [Godahewa et al., Monash Time Series Forecasting Archive
    (NeurIPS 2021, arXiv 2105.06643)](https://arxiv.org/abs/2105.06643)
  - [Ansari et al., Chronos: Learning the Language of Time Series (2024,
    arXiv 2403.07815)](https://arxiv.org/abs/2403.07815)
  - [Hyndman & Athanasopoulos, FPP3 - STL decomposition
    与特征强度](https://otexts.com/fpp3/stl.html)
  - [GIFT-Eval 榜单（Hugging
    Face）](https://huggingface.co/spaces/Salesforce/GIFT-Eval)
