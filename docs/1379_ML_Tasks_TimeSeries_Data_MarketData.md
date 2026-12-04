---
Title | ML Tasks TimeSeries Data MarketData
-- | --
Created @ | `2026-12-04T09:41:25Z`
Updated @| `2026-12-04T09:41:25Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1379)

---
# 金融行情数据源

金融时序研究和回测的结论只能和**数据质量**一样可靠。行情数据看似简单（价格与成交量），实际上充满陷阱：**复权与分红拆股、幸存者偏差、时间戳与时区、盘口与成交的区别、数据延迟与修订**。本文说明常见数据类型、数据源类别、数据处理要点与回测中最容易出错的偏差。回测与过拟合见 [回测框架与过拟合陷阱](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfitting.md)，高频数据见 [高频数据与微观结构](1599_ML_Tasks_TimeSeries_Finance_HighFrequency.md)。

## 数据类型

| 类型 | 内容 | 粒度 | 用途 |
| -- | -- | -- | -- |
| 日线 OHLCV | 开高低收、成交量 | 日 | 中低频研究、波动率、因子 |
| 分钟/Tick | 逐笔成交、报价 | 秒~毫秒 | 高频、微观结构 |
| **Level 1 / Level 2 盘口** | 最优买卖价与深度 / 多档 | 事件级 | 流动性、冲击成本 |
| 基本面（财报） | 营收、利润、资产负债表 | 季/年（含公告日） | 价值/质量因子 |
| 宏观 | 利率、通胀、就业 | 月/季 | 宏观预测，注意发布与修订 |
| 衍生品 | 期权链、期货曲线、波动率曲面 | 日/分钟 | 隐含波动率、期限结构 |
| 另类数据 | 新闻、社交媒体、卫星、卡交易 | 各异 | 信号挖掘，需合规 |
| 指数成分与行业分类 | 历史成分变动 | 日 | 无幸存者偏差样本 |

## 数据源类别

| 类别 | 例子 | 特点 |
| -- | -- | -- |
| 交易所/监管 | 交易所官网、监管披露系统 | 权威，格式各异 |
| 商业数据商 | Bloomberg、Refinitiv、Wind、聚宽/米筐类平台 | 质量高、覆盖广，有授权费用 |
| 免费/开源 | Yahoo Finance、Stooq、FRED（宏观）、各类开源行情库 | 方便，但复权、缺失、历史一致性需要核查 |
| 加密货币 | 交易所 API、聚合平台 | 24×7，无交易日历，各所价格不同 |
| 数据湖/在线平台 | Nasdaq Data Link、Kaggle 等 | 多样 |

使用任何数据源前先做**数据卡**：来源、更新频率、复权方式、是否含退市标的、时间戳含义、许可。

## 关键处理：复权与公司行为

价格序列因**分红、拆股、配股**出现不连续，直接用未复权价格会把拆股当成暴跌。**复权**用调整因子使序列连续：

$$
P_t^{\text{adj}}=P_t\times\prod_{s>t}f_s,\qquad f_s=\frac{\text{除权后价格基准}}{\text{除权前价格基准}}
$$

其中 $f_s$ 为第 $s$ 日的复权因子（拆股比例、分红折算），向后累乘到当前。**前复权**以最新价格为基准修正历史；**后复权**以上市首日为基准、保持历史价格不变并向后调整。

| 用途 | 推荐 |
| -- | -- |
| 收益率、波动率、回测 | 使用**含分红的总回报**（复权）价格 |
| 显示、支撑阻力位 | 前复权 |
| 成交额、市值 | 未复权价格 × 当时股本 |

## 回测中的数据偏差

```mermaid
flowchart TD
    A["回测数据偏差"] --> B["幸存者偏差 只含存活标的"]
    A --> C["前视偏差 使用了当时未公布的信息"]
    A --> D["复权不当 价格不连续"]
    A --> E["时间对齐 时区 收盘与公告先后"]
    A --> F["流动性与成本 忽略冲击成本 停牌"]
    A --> G["数据修订 使用了事后修订值"]
```

图中：六类偏差。结论：**这些偏差都会让回测收益被系统性高估**，必须逐项排查。

| 偏差 | 说明 | 做法 |
| -- | -- | -- |
| **幸存者偏差** | 数据只包含至今仍上市的标的，把退市者排除 | 使用包含退市标的的**时点（point-in-time）样本** |
| **前视偏差** | 财报用报告期而不是**公告日**；宏观用修订后的终值 | 以"可得时间"（公告日、首次发布值）对齐，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md) |
| **时间戳问题** | 收盘价、财报发布、新闻时间的先后顺序；不同交易所时区 | 统一时区；明确信号在 $t$ 日收盘生成、$t+1$ 日执行 |
| **停牌、涨跌停** | 无法成交却被回测当作成交 | 剔除不可交易日，考虑成交约束 |
| **交易成本** | 佣金、印花税、滑点、冲击成本 | 显式建模，敏感性分析 |
| **流动性** | 小盘股成交量不足 | 限制成交量占比 |
| **数据挖掘** | 同一数据集反复尝试 | 样本外、多重检验校正 |

## 质量检查清单

1. 价格是否有 0、负、极端跳变（检查复权）；
2. 日期是否有重复、缺失、非交易日数据；
3. 成交量与成交额是否一致；
4. 不同数据源的收盘价对账；
5. 停牌与复牌后的第一天收益异常；
6. 分红与拆股事件的日期；
7. 时间戳的含义（K 线起始还是结束，交易所时间还是 UTC）。

## 与预测任务的结合

- 构造收益序列用**对数收益**，见 [收益率风格化事实](1597_ML_Tasks_TimeSeries_Finance_StylizedFacts.md)；
- 高频→日频聚合得到已实现波动率，见 [HAR-RV 已实现波动率](1598_ML_Tasks_TimeSeries_Finance_HARRV.md)；
- 外生变量（宏观、情绪）要按**可得时间**对齐，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
- 长期存储使用列式格式，见 [Parquet 与时序数据存储](1383_ML_Tasks_TimeSeries_Data_ParquetStorage.md)。

## 合规

行情数据的**再分发**通常受许可限制；公开发表研究需要遵守数据商条款；使用另类数据要注意隐私与监管（见 [数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_ComplianceAudit.md)）。

## Reference

- [Lopez de Prado, Advances in Financial Machine Learning (Wiley, 2018)](https://www.wiley.com/en-us/Advances+in+Financial+Machine+Learning-p-9781119482086)
- [Brown, Goetzmann, Ross, Survival (Journal of Finance, 1995)](https://doi.org/10.1111/j.1540-6261.1995.tb04828.x)
- [Bailey, Borwein, Lopez de Prado, Zhu, The Probability of Backtest Overfitting (Journal of Computational Finance, 2017)](https://doi.org/10.21314/JCF.2016.322)
- [Federal Reserve Economic Data (FRED)](https://fred.stlouisfed.org/)

