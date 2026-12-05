-----

| Title     | ML Tasks TimeSeries Competition RossmannFavorita       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:35:40Z`                                 |
| Updated @ | `2026-12-05T05:35:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1622) |

-----

# Rossmann 与 Favorita 零售

两个 Kaggle 零售预测赛事是**表格化时序**的经典案例：**Rossmann Store Sales**（2015，德国药妆连锁，预测
1115 家门店未来 6 周的日销售额）与 **Corporación Favorita Grocery Sales
Forecasting**（2017 到
2018，厄瓜多尔连锁超市，预测各店各商品的未来销量）。二者共同说明：**在强协变量（促销、节假日、价格、油价）的零售数据上，GBDT
与带嵌入的神经网络表现突出**，特征工程与验证设计是胜负关键。（具体名次与方案细节请以各赛事官方讨论区的获奖方案帖为准。）

## 两个赛事对比

| 项目  | Rossmann                  | Favorita                     |
| --- | ------------------------- | ---------------------------- |
| 粒度  | 门店 × 日                    | 门店 × 商品 × 日                  |
| 规模  | 约 1100 家店                 | 数十家店 × 数千商品，序列数量更大           |
| 协变量 | 促销、节假日（学校/国家）、竞争对手距离、门店类型 | 促销、节假日、油价、门店属性、商品属性（类别、易腐）   |
| 预测期 | 约 6 周                     | 约 16 天                       |
| 指标  | RMSPE（均方根百分比误差）           | NWRMSLE（带权重的对数均方根误差，易腐品权重更高） |
| 难点  | 促销与节假日效应、竞争对手开业           | **间歇需求**、新商品、大量零销量           |

## 指标

$$ \\mathrm{RMSPE}=\\sqrt{\\frac1N\\sum\_i\\Bigl(\\frac{y\_i-\\hat
y\_i}{y\_i}\\Bigr)^{2}},\\qquad
\\mathrm{NWRMSLE}=\\sqrt{\\frac{\\sum\_iw\_i\\bigl(\\ln(1+\\hat
y\_i)-\\ln(1+y\_i)\\bigr)^2}{\\sum\_iw\_i}} $$

其中：

  - RMSPE：相对误差的均方根，对**小销量点**很敏感（真值为 0 的点被排除）；$w\_i$：样本权重（Favorita
    中易腐商品权重为 1.25，其余 1.0）
  - NWRMSLE 在**对数空间**度量，等价于关注相对误差，也使训练目标自然取 $\\log(1+y)$
  - 因此两个赛事的常见做法都是**对目标取对数**再训练，见
    [损失函数选择](1446_ML_Tasks_TimeSeries_Deep_LossSelection.md)

## 方案的共同点

| 方面  | 做法                                                                      |
| --- | ----------------------------------------------------------------------- |
| 模型  | **GBDT（XGBoost/LightGBM）** 全局模型；神经网络用**类别实体嵌入（entity embedding）**       |
| 特征  | 日历（星期、月、节假日前后）、促销（是否促销、促销持续天数）、**历史统计**（同店同星期的历史均值、滚动统计）、竞争与外部变量（油价、天气） |
| 验证  | **按时间**留出最后一段，与预测期等长；避免随机切分                                             |
| 集成  | 多个模型平均                                                                  |
| 后处理 | 门店关闭日置 0；对数空间预测的偏差修正                                                    |

**实体嵌入**把类别（门店 ID、商品 ID、星期）映射为可学习的稠密向量，使网络能表达类别间的相似性，见
[目标编码](1425_ML_Tasks_TimeSeries_ML_TargetEncoding.md)、[实体嵌入](1426_ML_Tasks_TimeSeries_ML_EntityEmbedding.md)。

## 经验教训

1.  **特征 \> 模型**：历史统计与促销交互特征贡献最大，见
    [滞后/滚动/日历/傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)。
2.  **防止特征泄漏**：目标编码与历史均值必须**只用预测起点之前**的数据，否则线下分数虚高，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
3.  **间歇需求**需要专门处理（零膨胀损失、分类 + 回归两阶段），见 [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。
4.  与 [M5 冠军方案 LightGBM
    复盘](1620_ML_Tasks_TimeSeries_Competition_M5LightGBM.md)
    一脉相承：同类问题的最佳实践高度一致。
5.  项目实践见
    [零售需求预测项目](1350_ML_Tasks_TimeSeries_Project_RetailForecast.md)，场景背景见
    [零售与供应链需求预测](1199_ML_Tasks_TimeSeries_Scenario_Retail.md)。

## Reference

  - Guo & Berkhahn, *Entity Embeddings of Categorical Variables*,
    2016（Rossmann 竞赛中神经网络方案的论文）
  - Kaggle, *Rossmann Store
    Sales*：<https://www.kaggle.com/c/rossmann-store-sales>
  - Kaggle, *Favorita Grocery Sales
    Forecasting*：<https://www.kaggle.com/c/favorita-grocery-sales-forecasting>
