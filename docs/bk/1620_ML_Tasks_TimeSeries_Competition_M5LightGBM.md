-----

| Title     | ML Tasks TimeSeries Competition M5LightGBM             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:35:29Z`                                 |
| Updated @ | `2026-12-05T05:35:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1620) |

-----

# M5 冠军方案 LightGBM 复盘

**M5（2020）**以 Walmart 的**层级销量数据**为题：3049 个商品 × 10 家店（跨 3 个州），约 4.2
万条序列（含 12 个聚合层级），含**价格、促销（SNAP）、日历事件**；任务是预测未来 **28
天**的销量（准确性赛道），并另设**不确定性赛道**（9 个分位数）。**LightGBM 全局模型 +
大量特征工程**成为前列方案的共同选择。赛事整体复盘见 [M4 M5
竞赛复盘](1317_ML_Tasks_TimeSeries_Eval_MCompetitions.md)，本文聚焦**方案要点与可迁移经验**。

## 数据与评价

| 项目 | 内容                                 |
| -- | ---------------------------------- |
| 数据 | 1941 天历史；商品价格、日历（节假日、SNAP 日）、层级属性  |
| 特点 | **大量间歇需求**（很多日销量为 0）、强周内季节、价格与促销影响 |
| 指标 | **WRMSSE**：对 12 个层级的 RMSSE 按销售额加权  |

**WRMSSE** 的核心：

$$
\\mathrm{RMSSE}*i=\\sqrt{\\frac{\\frac1h\\sum*{t=n+1}^{n+h}(y\_{i,t}-\\hat
y\_{i,t})^2}{\\frac1{n-1}\\sum\_{t=2}^{n}(y\_{i,t}-y\_{i,t-1})^2}},\\qquad
\\mathrm{WRMSSE}=\\sum\_{i}w\_i,\\mathrm{RMSSE}\_i $$

其中：

  - $h=28$：预测步数；$n$：训练长度；分母是**一步朴素预测**在训练期的均方误差（尺度化）
  - $w\_i$：序列 $i$ 的权重（按最近 28 天销售额占其所在层级总额的比例）；12 个层级各占一份总权重
  - 尺度化使不同序列可比，且**对零值稳健**，见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)

## 前列方案的共同做法

| 方面        | 做法                                                                                                                                                       |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **模型**    | **LightGBM** 全局模型（跨序列共享），而非逐序列的统计模型，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)、[LightGBM 全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md) |
| **目标/损失** | **Tweedie** 损失（适合非负、零膨胀的计数/销量）；部分方案直接优化 RMSE                                                                                                             |
| **特征**    | 滞后（按周期：7、14、28 天）、滚动均值/标准差、**价格特征**（相对价格、价格变化、历史价格分位）、日历与事件、商品/店铺类别编码，见 [滞后/滚动/日历/傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)                        |
| **多步策略**  | 对不同预测步或不同店铺**分别训练模型**（直接策略）与递归策略并用，见 [多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)                                                                  |
| **验证**    | **多个时间折**（用最近 28 天及其前面的若干个 28 天），贴近"向前预测"，见 [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)                                                       |
| **集成**    | 多个模型/多个种子/不同训练窗口的**平均**，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)                                                                      |
| 乘数后处理     | 对不同层级的预测乘一个经验缩放系数（"魔法乘数"），带来小幅收益但**易过拟合**                                                                                                                |

Tweedie 目标的直觉：方差与均值呈幂关系 $\\mathrm{Var}(Y)=\\phi\\mu^{p}$，$1\<p\<2$
时是**复合泊松—伽马**，天然允许 0 与连续正值。

## 经验教训

1.  **简单的深度/统计方法没有胜出**：在大规模、有协变量、间歇需求的数据上，调好的 GBDT 简单直接；这与
    M4（混合与统计占优）相反——**数据特性决定最优方法**。
2.  **验证设计比模型选择更重要**：公开榜单与最终私榜之间的洗牌，主要来自过拟合验证集的方案。
3.  **特征工程决定上限**：价格相对特征、事件、周期滞后是主要增益来源。
4.  **层级一致性**：多数方案**只预测最底层再自底向上加总**；层级协调见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。
5.  **不确定性赛道**常用**分位数 LightGBM** 或**点预测 × 经验分布**，见 [分位数回归与
    NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)、[分位数森林](1429_ML_Tasks_TimeSeries_ML_QuantileForest.md)。

## 复现建议

  - 用公开数据集复现时，先建立**季节朴素与指数平滑**基线，再逐步加特征，量化每组特征的边际收益；
  - 记录**每组特征、每个折的得分**，见 [MLflow
    实验追踪](1606_ML_Tasks_TimeSeries_Engineering_MLflow.md)；
  - 项目参考 [零售需求预测项目](1350_ML_Tasks_TimeSeries_Project_RetailForecast.md)。

## Reference

  - Makridakis, Spiliotis & Assimakopoulos, *The M5 accuracy
    competition: Results, findings, and conclusions*, International
    Journal of Forecasting, 2022
  - Makridakis, Spiliotis & Assimakopoulos, *The M5 uncertainty
    competition: Results, findings and conclusions*, International
    Journal of Forecasting, 2022
  - Ke et al., *LightGBM: A Highly Efficient Gradient Boosting Decision
    Tree*, NeurIPS 2017
