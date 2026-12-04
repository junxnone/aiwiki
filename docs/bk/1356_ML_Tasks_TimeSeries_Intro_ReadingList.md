-----

| Title     | ML Tasks TimeSeries Intro ReadingList                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:28:04Z`                                 |
| Updated @ | `2026-12-04T09:28:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1356) |

-----

# 综述与经典论文阅读清单

时间序列领域文献分散在统计、计量、信号处理、机器学习多个社区。本文给出**按主题、按难度**组织的阅读清单：先读哪些教材和综述建立框架，再读各方向的奠基论文与近年里程碑。清单偏重"读了能少走弯路"的文章，并在每项后注明读什么、为什么读。

## 阅读路径

``` mermaid
flowchart TD
    A["教材 建立框架"] --> B["综述 看全景"]
    B --> C["经典方法 奠基论文"]
    B --> D["深度方法 里程碑"]
    D --> E["基础模型 前沿"]
    C --> F["评估与方法论 避坑"]
    D --> F
    E --> F
```

图中：从教材到综述，再分叉到经典与深度，最后汇合到方法论。结论：**评估与方法论的论文要尽早读**，它们决定你怎么看待其余所有结果。

## 教材

| 书                                                                           | 用途                             |
| --------------------------------------------------------------------------- | ------------------------------ |
| Hyndman & Athanasopoulos, *Forecasting: Principles and Practice*（FPP3，在线免费） | 预测入门首选，覆盖基线、ETS、ARIMA、回归、层级、评估 |
| Hamilton, *Time Series Analysis*                                            | 计量经济学经典，理论完整                   |
| Brockwell & Davis, *Introduction to Time Series and Forecasting*            | 平稳过程与 ARMA 理论                  |
| Durbin & Koopman, *Time Series Analysis by State Space Methods*             | 状态空间与 Kalman 滤波                |
| Shumway & Stoffer, *Time Series Analysis and Its Applications*              | 时域与频域并重                        |
| Harvey, *Forecasting, Structural Time Series Models and the Kalman Filter*  | 结构时间序列                         |

## 综述

| 综述                                                                                                         | 内容                |
| ---------------------------------------------------------------------------------------------------------- | ----------------- |
| Petropoulos et al., *Forecasting: theory and practice*（IJF 2022）                                           | 预测领域全景，覆盖理论、方法与实践 |
| Lim & Zohren, *Time-series forecasting with deep learning: a survey*（2020）                                 | 深度预测早期综述          |
| Wang et al., *Deep Time Series Models: A Comprehensive Survey and Benchmark*（2024）                         | 深度模型与 TSLib       |
| Zhang et al., *Self-Supervised Learning for Time Series Analysis: Taxonomy, Progress, and Prospects*（2023） | 自监督分类法            |
| Ye et al., *A Survey of Time Series Foundation Models*（2024）等                                              | 基础模型综述            |
| Schmidl et al., *Anomaly Detection in Time Series: A Comprehensive Evaluation*（PVLDB 2022）                 | 异常检测大规模评测         |
| Bagnall et al., *The Great Time Series Classification Bake Off*（2017）                                      | 分类方法评测            |
| Bergmeir 等：*Forecast evaluation for data scientists*（2023）                                                 | 评估陷阱              |

## 经典方法的奠基论文

| 主题     | 推荐阅读                                             |
| ------ | ------------------------------------------------ |
| 平稳与自回归 | Box & Jenkins 的 ARIMA 方法；Wold 分解                 |
| 指数平滑   | Hyndman 等 ETS 状态空间框架（2002）                       |
| 状态空间   | Kalman（1960）；Durbin & Koopman 教材                 |
| 波动率    | Engle（1982）ARCH；Bollerslev（1986）GARCH            |
| 协整     | Engle & Granger（1987）；Johansen（1988）             |
| 组合与层级  | Bates & Granger（1969）；Wickramasuriya 等（2019）MinT |
| 间歇需求   | Croston（1972）；Teunter 等（2011）TSB                 |
| 竞赛     | M3/M4/M5 的总结论文                                   |

## 深度与基础模型的里程碑

| 年份   | 论文                                                       | 要点              |
| ---- | -------------------------------------------------------- | --------------- |
| 2017 | DeepAR                                                   | 概率自回归 RNN       |
| 2019 | N-BEATS                                                  | 纯 MLP 预测，击败统计   |
| 2020 | TFT                                                      | 可解释多时域注意力       |
| 2021 | Informer、Autoformer                                      | 长序列 Transformer |
| 2022 | FEDformer、Non-stationary Transformers                    | 频域与去平稳          |
| 2023 | DLinear（Are Transformers Effective...）、PatchTST、TimesNet | 线性基线与 patch 化   |
| 2024 | iTransformer、Chronos、TimesFM、Moirai、MOMENT               | 变量 token 与基础模型  |
| 2025 | Chronos-2、TiRex 等                                        | 协变量与新骨架         |

## 方法论与评估

| 文章                                                                                 | 为什么读      |
| ---------------------------------------------------------------------------------- | --------- |
| Hyndman & Koehler, *Another look at measures of forecast accuracy*（2006）           | 为什么用 MASE |
| Diebold & Mariano（1995）                                                            | 预测精度比较检验  |
| Gneiting & Raftery（2007）                                                           | 适当评分规则    |
| Wu & Keogh, *Current Time Series Anomaly Detection Benchmarks are Flawed*（2021）    | 异常检测基准缺陷  |
| Kim et al., *Towards a Rigorous Evaluation of Time-series Anomaly Detection*（2022） | 点调整的陷阱    |
| Zeng et al., *Are Transformers Effective for Time Series Forecasting?*（2023）       | 线性基线的警示   |
| Qiu et al., TFB（2024）                                                              | 公平基准      |

## 如何读

1.  **先读结论与实验设置，再读方法**：判断评估是否公平；
2.  读论文时记录：数据、划分、基线、指标、种子数；
3.  对每一篇问三个问题：**改进来自哪里**（消融）、**对比是否公平**、**复现代价**；
4.  对照本站相关文章，见
    [论文复现与消融实验方法](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)、[消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。

## Reference

  - [Hyndman & Athanasopoulos, Forecasting: Principles and
    Practice](https://otexts.com/fpp3/)
  - [Petropoulos et al., Forecasting: theory and practice (IJF, 2022,
    arXiv 2012.03854)](https://arxiv.org/abs/2012.03854)
  - [Wang et al., Deep Time Series Models: A Comprehensive Survey and
    Benchmark (2024,
    arXiv 2407.13278)](https://arxiv.org/abs/2407.13278)
  - [Lim & Zohren, Time-series forecasting with deep learning: a survey
    (2020, arXiv 2004.13408)](https://arxiv.org/abs/2004.13408)
