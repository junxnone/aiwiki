-----

| Title     | ML Tasks TimeSeries Competition WebTraffic             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:35:34Z`                                 |
| Updated @ | `2026-12-05T05:35:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1621) |

-----

# Web Traffic 预测 WaveNet 方案

**Web Traffic Time Series Forecasting**（Kaggle，2017，Google 赞助）要求预测约
**14.5 万个维基百科页面**未来 **60 天**的日访问量。数据特点是：**序列数量大、长度中等（约 550
天）、有周周期与年周期、含突发流量尖峰与大量缺失/零值**，评价指标为
**SMAPE**。前列方案中既有 **seq2seq RNN**，也有 **WaveNet 风格的因果膨胀卷积**，体现了"**深度全局模型
+ 对数变换 + 多种集成**"的思路。（具体名次与实现细节请以 Kaggle 讨论区的官方方案帖为准。）

## 数据与指标

| 项目 | 内容                                         |
| -- | ------------------------------------------ |
| 数据 | 维基页面日访问量，含语言、访问类型（桌面/移动、爬虫）等元数据            |
| 难点 | 突发事件（选举、体育赛事、名人去世）造成不可预测的尖峰；缺失值与新页面冷启动     |
| 指标 | **SMAPE**（对称平均绝对百分比误差），注意其对 0 值与小值**极度敏感** |

$$ \\mathrm{SMAPE}=\\frac1N\\sum\_{t}\\frac{2,|y\_t-\\hat
y\_t|}{|y\_t|+|\\hat y\_t|}\\times100% $$

其中：

  - $y\_t,\\hat y\_t$：真值与预测；当 $y\_t=\\hat y\_t=0$ 时通常约定该项为 0；$N$：评估点数
  - 该指标**对低估与高估不对称**，且在真值很小时误差被放大，因此常见做法是**对目标取对数**并训练使其接近中位数，见 [MAPE
    sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)

## WaveNet 式因果膨胀卷积

**因果膨胀卷积**使感受野随层数**指数增长**，用少量层覆盖很长历史，同时保持因果性：

$$
h^{(\\ell)}*t=\\sigma\\Bigl(\\sum*{k=0}^{K-1}W^{(\\ell)}*k,h^{(\\ell-1)}*{t-d\_\\ell
k}\\Bigr),\\qquad d\_\\ell=2^{\\ell-1},\\qquad
R=1+(K-1)\\sum\_{\\ell=1}^{L}d\_\\ell $$

其中：

  - $K$：卷积核大小；$d\_\\ell$：第 $\\ell$ 层的膨胀率（每层翻倍）；$L$：层数；$R$：感受野
  - 取 $K=2$、$L=9$ 时 $R=512$，足以覆盖约 1.5 年历史（含年周期）；每个输出只依赖过去，不泄漏未来
  - 结构详见
    [因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md)、[WaveNet](1279_ML_Tasks_TimeSeries_Deep_WaveNet.md)、[TCN](0626_ML_Tasks_TimeSeries_Deep_TCN.md)

## 方案要点（共性）

| 方面   | 做法                                     |
| ---- | -------------------------------------- |
| 变换   | **$\\log(1+y)$**，缓解重尾并使 SMAPE 优化更稳     |
| 全局模型 | 所有序列共享一个网络；加入**页面/语言/访问类型的嵌入**作为条件     |
| 输入特征 | 滞后（上周、上年同期）、周内位置、页面元数据、缺失掩码            |
| 多步预测 | 一次输出整个 60 天（直接多输出）或逐步生成                |
| 验证   | **按时间切分**，用最近 60 天做验证；尽量贴近私榜的预测窗口      |
| 集成   | 多种子、多窗口、多模型（RNN、CNN、GBDT）的**中位数/均值**集成 |

## 经验教训

1.  \*\*时间切分与评估窗口的"同分布"\*\*很关键：事件驱动的数据，不同窗口的难度差别很大，验证分数噪声大。
2.  **集成通常带来稳定增益**，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。
3.  **与强基线比较**：简单的"中位数 + 季节性"基线在这类数据上很强，见
    [基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)。
4.  之后的
    [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)、[N-BEATS](0628_ML_Tasks_TimeSeries_Deep_NBEATS.md)
    等更简洁的深度结构可以达到相近效果。

## Reference

  - van den Oord et al., *WaveNet: A Generative Model for Raw Audio*,
    2016
  - Borovykh, Bohte & Oosterlee, *Conditional Time Series Forecasting
    with Convolutional Neural Networks*, 2017
  - Kaggle, *Web Traffic Time Series Forecasting*
    竞赛页面与讨论区：<https://www.kaggle.com/c/web-traffic-time-series-forecasting>
