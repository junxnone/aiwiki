-----

| Title     | ML Tasks TimeSeries Project FoundationModelCompare     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:27:47Z`                                 |
| Updated @ | `2026-12-04T09:27:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1353) |

-----

# 项目 基础模型零样本对比实验

本项目在自有（或公开）数据上，**公平比较时序基础模型的零样本预测**与强基线（季节朴素、ETS/ARIMA 组合、全局
LightGBM、PatchTST）。重点不是跑出最高分，而是练习**正确的评估协议**：统一上下文、统一指标、控制泄漏、报告成本。方法论见
[零样本评估与基准
GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)、[基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)。

## 项目目标

| 项      | 内容                                                           |
| ------ | ------------------------------------------------------------ |
| 问题     | 在你的数据上，零样本基础模型是否优于统计组合与专用小模型？优势体现在哪些序列类型？                    |
| 候选基础模型 | Chronos 系、TimesFM、Moirai、MOMENT、TiRex 等（按可用性选择 3\~4 个）       |
| 对照     | 季节朴素、AutoETS+AutoARIMA+Theta 组合、全局 LightGBM、PatchTST（在本数据训练） |
| 指标     | MASE（点）、WQL/CRPS（概率）、覆盖率                                     |
| 成本     | 参数量、单序列延迟、显存、吞吐                                              |
| 交付     | 对比表、分组结果、选型建议                                                |

## 实验设计

``` mermaid
flowchart TD
    A["数据 划分 多个起点"] --> B["统一输入 上下文长度 预测步长"]
    B --> C["基础模型 零样本"]
    B --> D["统计基线"]
    B --> E["训练型模型"]
    C --> F["同一指标 同一起点 聚合"]
    D --> F
    E --> F
    F --> G["分组分析 与 成本核算"]
```

图中：同一输入协议下并列三类方法，聚合后做分组与成本分析。结论：**协议一致**比模型多更重要。

| 设计点  | 做法                                                                                                 |
| ---- | -------------------------------------------------------------------------------------------------- |
| 滚动起点 | 至少 10 个起点；同一起点对所有模型评估，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)   |
| 上下文  | 统一（如 512），或各自搜索最佳并公布，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)      |
| 泄漏检查 | 确认测试期不在基础模型预训练语料内；使用公开基准时参考其泄漏标记，见 [污染与评估泄漏](1501_ML_Tasks_TimeSeries_Foundation_Contamination.md) |
| 概率输出 | 统一为同一组分位数；采样型模型取足够样本                                                                               |
| 聚合   | 对季节朴素的几何平均、排名，见 [GIFT-Eval 基准详解](1347_ML_Tasks_TimeSeries_Foundation_GIFTEval.md)                  |
| 分组   | 按序列长度、季节强度、频率、间歇性分组，找出强弱场景                                                                         |
| 显著性  | 配对检验，见 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)             |

## 成本核算

$$
\\text{单位成本}=\\frac{\\text{单序列推理时间}\\times\\text{单价}}{\\text{精度提升（相对季节朴素的
MASE 降幅）}} $$

其中分子是在目标硬件上的实测推理成本，分母是相对基线的增益；该比值把"精度"与"成本"放在同一尺度，便于决定是否值得部署。

## 预期发现与解读

| 现象                         | 解读                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------- |
| 零样本在短序列/冷启动上明显优于训练型模型      | 无需训练数据的价值                                                                             |
| 在长历史、强协变量序列上，调好的全局 GBDT 更优 | 专用模型利用了协变量和领域信息                                                                       |
| 不同基础模型的排名随数据类型变化           | 没有"全能"模型，需分组选择                                                                        |
| 概率区间覆盖不足                   | 用共形校准，见 [时序共形 ACI 与 EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md) |
| 小模型+统计组合已够用                | 成本可能不支持更大模型                                                                           |

## 汇报要点

1.  写明协议（数据、起点、上下文、指标）；
2.  给出总表与分组表；
3.  报告每个模型的成本；
4.  明确结论的适用范围与不确定性；
5.  保留可复现信息（数据版本、模型版本、随机种子）。

## Reference

  - [Aksu et al., GIFT-Eval (2024,
    arXiv 2410.10393)](https://arxiv.org/abs/2410.10393)
  - [Ansari et al., Chronos (2024,
    arXiv 2403.07815)](https://arxiv.org/abs/2403.07815)
  - [Das et al., A decoder-only foundation model for time-series
    forecasting (ICML 2024,
    arXiv 2310.10688)](https://arxiv.org/abs/2310.10688)
  - [Woo et al., Unified Training of Universal Time Series Forecasting
    Transformers (ICML 2024,
    arXiv 2402.02592)](https://arxiv.org/abs/2402.02592)
