-----

| Title     | ML Tasks TimeSeries Finance HighFrequency              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:27:45Z`                                 |
| Updated @ | `2026-12-05T05:27:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1599) |

-----

# 高频数据与微观结构

**高频金融数据**是逐笔成交与订单簿更新，时间戳到毫秒/微秒，**不规则到达**。它带来**更多信息**（如
[已实现波动率](1598_ML_Tasks_TimeSeries_Finance_HARRV.md)），也带来**特有问题**：**微观结构噪声**——买卖价差反弹、价格离散、交易延迟——使观测价格偏离"有效价格"。处理高频数据必须理解这些机制，否则估计会严重**有偏**。

## 数据类型

| 类型             | 内容          | 特点           |
| -------------- | ----------- | ------------ |
| 成交（tick/trade） | 价格、数量、时间戳   | 事件驱动，不等间隔    |
| 报价（quote）      | 最优买卖价、数量    | 价差 = 卖一 − 买一 |
| 订单簿（LOB）       | 多档挂单量       | 更丰富，高维       |
| 聚合（K 线）        | 固定时间窗 OHLCV | 等间隔，丢失细节     |

## 微观结构噪声模型

观测价格 $\\tilde P$ 是有效价格 $P$ 加噪声：

$$ \\tilde p\_{t\_i}=p\_{t\_i}+u\_{t\_i},\\qquad
r^{\\text{obs}}*i=r\_i+u*{t\_i}-u\_{t\_{i-1}} $$

其中：

  - $p=\\ln P$：对数有效价格（随机游走）；$u$：微观结构噪声（如买卖价差反弹），**近似独立同分布、均值 0**
  - 观测收益 $r^{\\text{obs}}\_i$ 里噪声以**差分**形式出现，使观测收益呈现**一阶负自相关**（价差反弹）
  - 后果：用越高频的数据求 RV，噪声累积越多；噪声方差为 $2\\omega^2$ 的项随 $M$ 线性增长，使 RV 高估波动

## 降噪的做法

| 方法                   | 思路                                  |
| -------------------- | ----------------------------------- |
| 稀疏采样                 | 用 5 分钟等较低频率，牺牲数据换取低噪声（**签名图**帮助选频率） |
| 子采样 / 平均             | 多个错开的稀疏网格取平均（Two-Scales RV）         |
| 核估计（Realized Kernel） | 对自协方差加核权重去噪                         |
| 预平均（Pre-averaging）   | 先对价格局部平均再求平方和                       |
| 价格/事件时间采样            | 按成交笔数或成交量采样，而非时钟时间                  |

**签名图（signature plot）**：画 RV 随采样间隔的变化，噪声主导时 RV 在高频段上升，平台区即合适的采样频率。

## 订单流与预测

LOB 数据常用于**短期价格变动预测**（深度模型如 DeepLOB）。注意：

1.  **标签定义**：价格变动阈值、预测视野，对结果影响极大。
2.  **交易成本与滑点**：预测准确率高 ≠ 可盈利，价差与冲击成本常吞噬收益，见
    [回测框架与过拟合陷阱](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfit.md)。
3.  **时钟问题**：不规则到达时，可用事件时间或点过程建模，见 [Hawkes
    过程](1580_ML_Tasks_TimeSeries_Spatiotemporal_Hawkes.md)（订单到达的自激励）。
4.  **数据量与存储**：高频数据量大，需要列式存储，见 [Parquet
    存储](1383_ML_Tasks_TimeSeries_Data_ParquetStorage.md)、[时序数据库](1382_ML_Tasks_TimeSeries_Data_TimeSeriesDatabase.md)。

## 数据清洗要点

  - 剔除**异常报价**（错误 tick）、开盘/收盘竞价阶段分开处理；
  - **时间戳对齐**（交易所与本地时钟），避免前视偏差，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
  - 行情来源与许可见 [金融行情数据](1379_ML_Tasks_TimeSeries_Data_MarketData.md)。

## Reference

  - Hansen & Lunde, *Realized Variance and Market Microstructure Noise*,
    Journal of Business & Economic Statistics, 2006
  - Zhang, Mykland & Aït-Sahalia, *A Tale of Two Time Scales*, JASA,
    2005
  - Barndorff-Nielsen et al., *Designing Realized Kernels to Measure the
    ex post Variation of Equity Prices in the Presence of Noise*,
    Econometrica, 2008
  - Zhang, Zohren & Roberts, *DeepLOB: Deep Convolutional Neural
    Networks for Limit Order Books*, IEEE TSP, 2019
