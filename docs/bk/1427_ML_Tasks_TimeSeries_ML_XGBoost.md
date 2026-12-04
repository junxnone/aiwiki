-----

| Title     | ML Tasks TimeSeries ML XGBoost                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:15:07Z`                                 |
| Updated @ | `2026-12-04T10:15:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1427) |

-----

# XGBoost 时序实战

XGBoost 是 GBDT 的经典高效实现，在表格化时序预测中与 LightGBM、CatBoost
并列。它把序列转成监督学习问题（滞后/滚动/日历/协变量特征），用**二阶泰勒展开
+ 正则化的目标**逐棵拟合。本文给出 XGBoost 用于时序的**目标函数与关键参数**、与 LightGBM/CatBoost
的差异、**多步策略、分位数/Tweedie 目标、趋势外推处理**，以及调参与诊断。GBDT 总览见 [GBDT
预测](0658_ML_Tasks_TimeSeries_ML_GBDT.md)，LightGBM 版本见 [LightGBM
全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)。

## 目标函数

XGBoost 在第 $m$ 轮加入树 $f\_m$，最小化**正则化目标**的二阶近似：

$$ \\mathcal L^{(m)}\\approx\\sum\_{i}\\Bigl\[g\_if\_m(\\mathbf
x\_i)+\\tfrac12h\_if\_m^2(\\mathbf x\_i)\\Bigr\]+\\Omega(f\_m),\\qquad
\\Omega(f)=\\gamma T+\\tfrac12\\lambda\\sum\_{j}w\_j^2 $$

其中 $g\_i,h\_i$ 为损失对当前预测的一阶、二阶导，$T$ 为叶子数，$w\_j$ 为叶权重，$\\gamma$
惩罚叶子数，$\\lambda$ 为叶权重的 $L\_2$ 正则。最优叶权重与分裂增益：

$$ w\_j^{\*}=-\\frac{G\_j}{H\_j+\\lambda},\\qquad
\\text{Gain}=\\tfrac12\\Bigl\[\\frac{G\_L^2}{H\_L+\\lambda}+\\frac{G\_R^2}{H\_R+\\lambda}-\\frac{(G\_L+G\_R)^2}{H\_L+H\_R+\\lambda}\\Bigr\]-\\gamma
$$

其中 $G=\\sum g\_i$，$H=\\sum h\_i$ 在叶/左右子节点内求和。含义：增益小于 $\\gamma$
就不分裂（预剪枝）。

## 与 LightGBM、CatBoost 的差异

| 维度       | XGBoost                       | LightGBM      | CatBoost                                                         |
| -------- | ----------------------------- | ------------- | ---------------------------------------------------------------- |
| 树生长      | 默认逐层（level-wise），可选 leaf-wise | **leaf-wise** | 对称（oblivious）树                                                   |
| 速度       | 中（`hist` 方法快）                 | 快             | 中                                                                |
| 类别特征     | 需编码（新版实验支持原生）                 | 原生            | **强原生**（有序目标统计）                                                  |
| 缺失值      | 自动学习默认方向                      | 同             | 同                                                                |
| 默认过拟合倾向  | 较保守                           | 叶子多易过拟合       | 稳健                                                               |
| 分位数/多种目标 | 有（分位数、Tweedie、Poisson）        | 有             | 有（含 MultiQuantile）                                               |
| GPU      | 强                             | 有             | 强                                                                |
| 适用       | 通用、稳                          | 大数据、快         | 类别多、少调参，见 [CatBoost 预测](1428_ML_Tasks_TimeSeries_ML_CatBoost.md) |

## 时序实战要点

``` mermaid
flowchart LR
    A["特征 滞后 滚动 日历 协变量"] --> B["XGBoost 回归 目标 Tweedie 分位数"]
    B --> C["多步策略 直接 或 递归"]
    C --> D["还原 差分 对数 变换"]
    D --> E["预测 与 区间"]
```

图中：特征 → 模型 → 多步策略 → 还原。结论：**目标变换与多步策略**对精度的影响常大于超参数。

| 方面       | 建议                                                                                                                                     |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **目标变换** | 趋势序列用差分/比率；正偏数据用对数；见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)、[趋势估计与去趋势](1389_ML_Tasks_TimeSeries_Data_Detrending.md) |
| **目标函数** | `reg:squarederror`（均值）、`reg:absoluteerror`（中位数）、**`reg:tweedie`**（非负、零膨胀）、`count:poisson`、`reg:quantileerror`（分位数，新版）                  |
| **多步**   | 直接策略（每步一个模型或步长作特征）或递归，见 [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)                                                          |
| **特征**   | 先 shift 再滚动，防泄漏，见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)                                                            |
| **验证**   | 时间切分 + 早停，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)                                                                   |
| **类别**   | 序列 ID 等用整数编码（树可以分裂）或实验性原生类别；高基数用嵌入/目标编码，见 [目标编码与类别特征](1425_ML_Tasks_TimeSeries_ML_TargetEncoding.md)                                   |
| **样本权重** | 近期样本权重大（适应漂移），或按序列尺度加权                                                                                                                 |

## 关键参数

| 参数                               | 作用                    | 常用范围                 |
| -------------------------------- | --------------------- | -------------------- |
| `n_estimators` + `learning_rate` | 树数量与步长（取小学习率+早停）      | $\\eta=0.02\\sim0.1$ |
| `max_depth`                      | 树深（level-wise 的主要复杂度） | 4\~8                 |
| `min_child_weight`               | 叶子最小 Hessian 和（防止小叶）  | 1\~100（序列多时调大）       |
| `subsample`                      | 行采样                   | 0.7\~0.9             |
| `colsample_bytree`               | 列采样                   | 0.5\~0.9             |
| `reg_lambda`、`reg_alpha`         | $L\_2$/$L\_1$ 正则      | 1\~10                |
| `gamma`                          | 分裂最小增益                | 0\~5                 |
| `tree_method`                    | `hist`（快）、`gpu_hist`  |                      |
| `objective`                      | 见上                    |                      |
| `early_stopping_rounds`          | 用验证集早停                | 50\~200              |

调参用时序验证与 Optuna，见 [超参数搜索与
Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)；同时注意**不要把测试期用于早停**。

## 分位数与不确定性

  - 分位数目标训练多个模型（0.1/0.5/0.9），事后排序避免交叉，见
    [分位数交叉与修正](1395_ML_Tasks_TimeSeries_Metrics_QuantileCrossing.md)；
  - 或预测均值 + 残差分位数 + **共形校准**，见 [时序共形 ACI 与
    EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)；
  - Tweedie/泊松适用于计数与零膨胀，见 [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。

## 诊断

| 现象         | 可能原因     | 处理                                                                    |
| ---------- | -------- | --------------------------------------------------------------------- |
| 预测被压平、趋势低估 | 树不外推     | 差分/比率目标，加线性趋势基线                                                       |
| 验证好、线上差    | 泄漏/特征不一致 | 检查 shift、特征管道                                                         |
| 重要性集中在某个特征 | 泄漏或尺度偏置  | 排列重要性，见 [特征选择与滚动重要性](1423_ML_Tasks_TimeSeries_ML_FeatureSelection.md) |
| 过拟合        | 树太深/太多   | 降深、加正则、早停                                                             |
| 个别序列极差     | 序列异质     | 加静态特征、分组建模，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)  |
| 递归预测漂移     | 误差累积     | 改直接策略                                                                 |

## 实务建议

1.  起点：`hist` + 小学习率 + 早停；
2.  先做强基线对比：季节朴素、ETS、LightGBM；
3.  对特征和目标变换做消融，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
4.  模型保存与线上推理要保证特征管道一致，见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)。

## Reference

  - [Chen & Guestrin, XGBoost: A Scalable Tree Boosting System
    (KDD 2016, arXiv 1603.02754)](https://arxiv.org/abs/1603.02754)
  - [Friedman, Greedy Function Approximation: A Gradient Boosting
    Machine (Annals of
    Statistics, 2001)](https://doi.org/10.1214/aos/1013203451)
  - [XGBoost 文档](https://xgboost.readthedocs.io/)
  - [Makridakis et al., M5 accuracy competition
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.013)
