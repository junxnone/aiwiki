-----

| Title     | ML Tasks TimeSeries Scenario Retail                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:51:14Z`                                 |
| Updated @ | `2026-12-04T02:58:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1199) |

-----

# 零售与供应链需求预测

需求预测是时间序列预测最大的商业应用：预测每个
SKU、每个门店、每个仓库未来的销量或需求，用于**补货、定价、排班、产能规划**。它的难点不在"模型多先进"，而在**序列条数极多、大量间歇零值、促销与价格强驱动、层级结构要一致、决策关心服务水平而非
MSE**。任务背景见 [时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 数据特点

| 特点      | 表现                        | 对建模的影响                                                                                                                           |
| ------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 序列条数多   | SKU × 门店可达数十万到上亿条         | 局部模型成本高，适合**全局模型**，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)                                                     |
| 间歇与长尾   | 大量日销量为 0，少数畅销品占大部分销量      | 需要专门方法，见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                                                     |
| 外生驱动强   | 价格、促销、节假日、天气、新品上市         | 需要**未来已知协变量**，见 [单变量 多变量 与协变量](1198_ML_Tasks_TimeSeries_Intro_Variates.md)、[节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md) |
| 冷启动     | 新品没有历史                    | 依赖静态属性（品类、价位）借用同类序列                                                                                                              |
| 层级结构    | 商品 → 品类 → 总量；门店 → 区域 → 全国 | 各层预测需要一致，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)                                                         |
| 缺货导致的审查 | 销量为 0 可能是**缺货**而非**无需求**  | 销量是**受限需求**，直接建模会低估真实需求                                                                                                          |

表后说明：左列是数据特点，中列是表现，右列是对方法的影响。最容易被忽视的是最后一行：销量 ≠ 需求。

## 评估与决策

零售决策的核心是**服务水平与库存成本的权衡**，所以关注的是分位数而不是均值：

  - 缺货成本高于积压成本的品类应预测较高分位数；
  - 指标常用 **WRMSSE**（M5 竞赛采用，按销售额加权、按序列自身尺度归一化）、WQL；
  - 批量预测后要看**分层一致性**，见
    [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)。

补货的临界分位数思路见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)。

## 方法路线

``` mermaid
flowchart TD
    D["销量 价格 促销 日历 属性"] --> B["基线 季节朴素 移动平均"]
    B --> G["全局 GBDT LightGBM 滞后 滚动 日历特征"]
    G --> N["深度全局模型 TFT N-HiTS DeepAR"]
    G --> I["间歇序列 Croston TSB 或 Tweedie 目标"]
    N --> R["层级协调 MinT"]
    G --> R
    I --> R
    R --> O["补货 定价 排班决策"]
```

图中：从基线出发，主力是全局
GBDT；深度全局模型可作对照或集成；间歇序列单独处理；最后做层级协调再喂给决策。结论：零售预测的最佳实践通常是**强基线
+ 全局 GBDT + 特征工程 + 协调**，而不是追新的深度架构，见 [LightGBM
全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md) 与 [M4 M5
竞赛复盘](1317_ML_Tasks_TimeSeries_Eval_MCompetitions.md)。

## 关键实践

1.  **特征**：滞后（7、14、28、364 天）、滚动均值/标准差、价格变化率、促销标志、距节假日天数、商品属性；
2.  **目标变换**：对数、Tweedie 目标（处理零膨胀与右偏），见
    [数据差分与变换](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
3.  **促销与价格弹性**：把促销作为已知未来协变量，避免模型把促销峰值当成普通季节；
4.  **去除缺货影响**：缺货期间的零销量要标记或补全，否则模型学到"这周没需求"；
5.  **回测**：按天滚动起点、分层评估，不要用随机切分，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
6.  **冷启动**：用品类/价位/店型的静态特征让全局模型借用相似序列；
7.  **上线**：批量预测 + 每周重训 + 预测监控，见
    [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)。

## 与决策的衔接

预测只是输入，补货决策还需要提前期、最小起订量、保质期、库存上限。**预测→库存优化**常通过仿真或解析公式（报童、(s,S) 策略）完成，见
[预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)。

## 一个完整的需求预测流水线

``` mermaid
flowchart LR
    A["POS 与库存数据"] --> B["清洗 缺货期标记 删失"]
    B --> C["特征 滞后 价格 促销 日历"]
    C --> D["全局 GBDT 加 层级协调"]
    D --> E["分位数预测 提前期累计需求"]
    E --> F["补货优化 安全库存"]
    F --> G["回测 与 业务指标 缺货率 库存周转"]
```

图中：从数据到补货决策的完整链路。结论：**缺货期销量被截断**（删失）和**提前期累计需求**是零售预测与一般预测的两个特殊点。

### 价格弹性

促销与价格对需求的影响常用**对数-对数模型**：

$$ \\ln q\_t=\\alpha+\\varepsilon\_p\\ln
p\_t+\\boldsymbol\\beta^{\\top}\\mathbf x\_t+u\_t $$

其中 $q\_t$ 为销量，$p\_t$ 为价格，$\\varepsilon\_p$ 为**价格弹性**（价格上涨 1%，销量变化
$\\varepsilon\_p$%，通常为负），$\\mathbf x\_t$
为日历/促销特征。树模型虽能学到非线性，但可借助这个先验做**特征（价格比、折扣率）**。

### 新品与冷启动

| 场景     | 做法                                                                                                        |
| ------ | --------------------------------------------------------------------------------------------------------- |
| 无历史的新品 | 用同品类相似商品的全局模型预测，或基础模型零样本，见 [零样本评估与基准 GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md) |
| 历史很短   | 全局 GBDT + 静态特征（品类、价格带）                                                                                    |
| 促销首次出现 | 以相似促销的提升系数作先验                                                                                             |
| 淘汰商品   | TSB 等处理陈旧，见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                           |

表后说明：冷启动的共同思路是**借用相似序列的信息**，这也是全局模型的核心价值，见
[全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

## Reference

  - [M5 Forecasting competition - Accuracy / Uncertainty
    (Kaggle)](https://www.kaggle.com/c/m5-forecasting-accuracy)
  - [Makridakis et al., The M5 competition: Background, organization,
    and implementation
    (IJF 2022)](https://doi.org/10.1016/j.ijforecast.2021.07.007)
  - [Forecasting: Principles and Practice - Hierarchical
    forecasting](https://otexts.com/fpp3/hierarchical.html)
