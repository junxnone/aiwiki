-----

| Title     | ML Tasks TimeSeries Intro ModelSelection               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:59:20Z`                                 |
| Updated @ | `2026-12-04T03:51:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1205) |

-----

# 模型选型决策树

时间序列模型从统计、机器学习、深度学习到基础模型，数量繁多。**选型不是挑最新的**，而是依据**数据规模、序列条数、是否有协变量、是否需要概率输出、是否有标注、算力与延迟约束**逐步缩小范围。本文给出一棵实用的决策树和一张对照表，并强调：**无论选什么，都先建立简单基线**。总览见
[时间序列模型](0603_ML_Tasks_TimeSeries.md)。

## 第一步：先确定任务

任务定义不同，模型家族完全不同，见 [时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)：

  - 预测 → 本文决策树；
  - 异常检测 → [时间序列异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md)；
  - 分类 → [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md) 系优先；
  - 填补/表示 → [生成式](0607_ML_Tasks_TimeSeries_Generative.md)。

## 预测任务的决策树

``` mermaid
flowchart TD
    A["开始 预测任务"] --> B["先做基线 朴素 季节朴素 ETS"]
    B --> C{"序列条数"}
    C -->|"一条或少数几条"| D{"数据长度与结构"}
    C -->|"数百到数百万条 相似序列"| E["全局模型 GBDT 或 深度全局模型"]
    D -->|"较短 季节清晰"| F["ETS ARIMA Theta Prophet"]
    D -->|"很长 多变量 非线性"| G["深度模型 PatchTST DLinear"]
    E --> H{"有丰富协变量 需要概率输出"}
    H -->|"是"| I["TFT N-HiTS DeepAR 分位数 GBDT"]
    H -->|"否"| J["LightGBM 或 N-BEATS"]
    B --> K{"几乎没有训练数据 或 想快速验证"}
    K -->|"是"| L["基础模型零样本 Chronos TimesFM Moirai"]
```

图中：从基线出发，先按**序列条数**分支——少数序列用局部统计模型；大量相似序列用全局模型；再按数据长度、协变量与输出需求细分；没有训练数据或想快速验证时可直接用**基础模型零样本**。结论：**局部
vs 全局**和**是否需要协变量/概率输出**是两个最重要的判断。

## 家族对照表

| 家族                                   | 适合               | 优点               | 局限                |
| ------------------------------------ | ---------------- | ---------------- | ----------------- |
| 统计（ETS、ARIMA、Theta）                  | 单条序列、短期、强季节      | 可解释、快、小数据稳健、自带区间 | 难利用大量协变量；一条序列一套参数 |
| GBDT（LightGBM）                       | 大量序列、丰富协变量、表格式特征 | 强基线、训练快、易调       | 不外推趋势、多步预测需策略     |
| 深度全局（N-BEATS、N-HiTS、TFT、DeepAR）      | 大量序列、需要概率或可解释    | 端到端、多步输出、概率头     | 需要调参与算力，小数据易过拟合   |
| 长序列深度（PatchTST、DLinear、iTransformer） | 多变量长期预测基准        | 长回看窗口性能强         | 与业务场景的差距，需谨慎验证    |
| 基础模型（Chronos、TimesFM、Moirai）         | 无训练数据、冷启动、快速验证   | 零样本、无需训练         | 推理成本、协变量支持有限，需评估  |

表后说明：各行依次为家族、适用场景、优点、局限。**没有家族总是最优**：[M4 与 M5
竞赛](1317_ML_Tasks_TimeSeries_Eval_MCompetitions.md) 的经验是统计与 GBDT
常常非常强，组合预测更稳。

## 关键判断因素

| 因素             | 倾向                                                                                     |
| -------------- | -------------------------------------------------------------------------------------- |
| 小数据（\< 数百点/序列） | 统计模型、基础模型零样本；避免大深度模型，见 [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)           |
| 大量相似序列         | 全局模型，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)                         |
| 有未来已知协变量       | GBDT、TFT、带外生变量的 ARIMA/ETS 扩展                                                           |
| 需要概率预测         | 分位数 GBDT、DeepAR、TFT、共形，见 [点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md) |
| 长期（多周期）预测      | 线性/Patch 类模型 + 情景，见 [短期 中期 长期预测](1197_ML_Tasks_TimeSeries_Intro_Horizon.md)            |
| 需要可解释          | 分解 + 统计模型、TFT 的变量重要性                                                                   |
| 实时/低延迟/边缘      | 轻量统计或小模型，见 [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)           |
| 无标注            | 无监督/自监督                                                                                |

## 实用流程

1.  **基线**：朴素、季节朴素、移动平均，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
2.  **统计强基线**：ETS/ARIMA/Theta，一次拟合所有序列也很快；
3.  **全局 GBDT**：加滞后、日历、协变量；
4.  **深度或基础模型**：只在上面不足时加入，并与基线做显著性比较，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)；
5.  **组合**：平均几个差异大的模型常优于单个，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)；
6.  **评估协议**：滚动起点回测，不泄漏，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 常见误区

  - "越新的模型越好"：学术基准上的提升在业务数据上常不存在；
  - 忽略基线：深度模型比季节朴素还差却没有人发现；
  - 只看单次切分的点指标；
  - 把基准协议（如标准化后 MSE、Drop-last）当成业务指标，见
    [长期预测基准协议](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

## 三个选型案例

| 场景                               | 数据特点                 | 推荐路径                               | 理由                                                                        |
| -------------------------------- | -------------------- | ---------------------------------- | ------------------------------------------------------------------------- |
| **门店日销量**（3000 SKU，3 年，含促销价格）    | 序列多、有未来已知协变量、部分间歇    | 全局 GBDT + 统计基线 + 层级协调；评估用 MASE/WQL | 协变量强，GBDT 稳健，见 [LightGBM 全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md) |
| **数据中心 CPU 利用率**（1000 台，分钟级，周期强） | 周期强、有突发、需要提前 30 分钟告警 | 季节基线 + 全局小模型 + 分位数输出；异常用残差控制图      | 要高分位数与低延迟，见 [云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md)        |
| **新建电厂的光伏出力**（几周历史，气象预报可得）       | 历史极短、协变量关键           | 基础模型零样本 + 协变量回归 + 物理先验；积累数据后微调     | 数据不足，见 [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)     |

表后说明：选型从**任务、数据量、协变量、时延与成本**四个维度出发，而不是从"最新模型"出发。

## 把选型写成可检查的决策

在项目文档中记录四件事，方便复盘与审查：

1.  **任务定义**：预测对象、步长、更新频率、输出形态（点/分位数）；
2.  **基线与门槛**：必须超过的基线及显著性要求；
3.  **候选与淘汰理由**：每个候选的预期收益与成本；
4.  **回退方案**：线上异常时的降级模型。

## Reference

  - [Forecasting: Principles and Practice - The forecaster's
    toolbox](https://otexts.com/fpp3/)
  - [Makridakis et al., The M4 Competition: 100,000 time series and 61
    forecasting methods
    (IJF 2020)](https://doi.org/10.1016/j.ijforecast.2019.04.014)
  - [时间序列模型总览](0603_ML_Tasks_TimeSeries.md)
