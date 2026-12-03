-----

| Title     | ML Tasks TimeSeries ML LightGBM                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:17Z`                                 |
| Updated @ | `2026-12-03T03:40:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1257) |

-----

# LightGBM 全局预测实战

M5 竞赛（Walmart 销量，4.2 万条层级序列）的前几名几乎都是 **LightGBM
全局模型**；至今它仍是表格化时序预测里最难被打败的基线之一：训练快、能吃协变量、可处理缺失与类别特征、支持多种损失（Tweedie、分位数）。本文给出一套完整的实战流程。特征见
[滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)，原理见 [GBDT
预测](0658_ML_Tasks_TimeSeries_ML_GBDT.md)、[全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

## 整体流程

``` mermaid
flowchart TD
    D["长表数据 unique_id ds y 协变量"] --> F["特征工程 滞后 滚动 日历 价格"]
    F --> S["按时间切分 训练 验证 测试"]
    S --> T["LightGBM 训练 目标函数 与 早停"]
    T --> P["多步预测 递归 或 直接"]
    P --> E["回测评估 与 误差分析"]
    E --> I["特征重要性 迭代改进"]
    I --> F
```

图中：数据 → 特征 → 按时间切分 → 训练 → 预测 →
回测，再根据误差分析迭代特征。结论：**特征与验证方案**决定上限，模型调参的收益通常较小。

## 数据准备

  - **长表**格式：每行一个 (序列, 时间)，列包含 `unique_id`、`ds`、`y` 与协变量；
  - 类别特征（品类、门店）用 `category` 类型，LightGBM 原生支持；
  - 缺失值保留为 NaN，树自动处理；
  - 每条序列独立归一化或预测相对量，避免量级主导，见
    [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)；
  - 数据量大时先转 `float32`。

## 目标函数选择

| 数据特征                 | 目标                            | 说明                                                                         |
| -------------------- | ----------------------------- | -------------------------------------------------------------------------- |
| 一般连续                 | `regression` (L2) / `huber`   | 对异常值敏感用 Huber                                                              |
| 对相对误差敏感              | 对 $\\log(1+y)$ 做 L2           | 均值偏向几何均值，需校正                                                               |
| **非负、零膨胀、右偏**（销量、计数） | **`tweedie`**                 | M5 常用，参数 `tweedie_variance_power` 1.1\~1.5                                 |
| 计数                   | `poisson`                     | 均值=方差假设                                                                    |
| **分位数**              | `quantile`（alpha=0.1/0.5/0.9） | 概率预测，见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md) |
| 绝对误差                 | `l1`                          | 预测中位数                                                                      |

Tweedie 的方差与均值的幂成正比，用于同时出现大量 0 与偶发大值的需求：

$$ \\text{Var}(y)=\\phi,\\mu^{p},\\qquad 1\<p\<2 $$

其中：

  - $\\mu$：均值；$\\phi$：离散参数；
  - $p$：方差幂次（接近 1 类泊松，接近 2 类 Gamma），LightGBM 参数
    `tweedie_variance_power`；
  - 适合间歇需求，见 [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。

## 参数建议

| 参数                                  | 起点             | 说明           |
| ----------------------------------- | -------------- | ------------ |
| `learning_rate`                     | 0.03\~0.1      | 越小需越多树       |
| `n_estimators`                      | 500\~3000 + 早停 | 以验证集决定       |
| `num_leaves`                        | 31\~255        | 复杂度主控；大数据可更大 |
| `min_data_in_leaf`                  | 50\~500        | 序列多时调大防过拟合   |
| `feature_fraction`                  | 0.5\~0.9       | 列采样，降方差      |
| `bagging_fraction` / `bagging_freq` | 0.7\~0.9 / 1   | 行采样          |
| `lambda_l1` / `lambda_l2`           | 0\~10          | 正则           |
| `max_bin`                           | 255            | 大数据可调小加速     |

调参用时序验证，见
[时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；超参数搜索工具见
[超参数搜索与 Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)。

## 代码

``` python
import numpy as np, pandas as pd, lightgbm as lgb

# 假设已构造 X（特征）、y（目标）、ds（时间戳）
cut_val, cut_test = pd.Timestamp("2025-03-01"), pd.Timestamp("2025-04-01")
tr = ds < cut_val
va = (ds >= cut_val) & (ds < cut_test)

cat_cols = ["store", "cat"]
for c in cat_cols:
    X[c] = X[c].astype("category")

params = dict(objective="tweedie", tweedie_variance_power=1.2, learning_rate=0.05,
              num_leaves=127, min_data_in_leaf=100, feature_fraction=0.8,
              bagging_fraction=0.8, bagging_freq=1, lambda_l2=1.0, verbose=-1)
dtr = lgb.Dataset(X[tr], y[tr], categorical_feature=cat_cols)
dva = lgb.Dataset(X[va], y[va], reference=dtr)
bst = lgb.train(params, dtr, num_boost_round=3000, valid_sets=[dva],
                callbacks=[lgb.early_stopping(100), lgb.log_evaluation(200)])

# 特征重要性
imp = pd.Series(bst.feature_importance("gain"), index=X.columns).sort_values(ascending=False)

# 分位数预测：三个模型
q_models = {a: lgb.train({**params, "objective": "quantile", "alpha": a}, dtr, 800) for a in (0.1, 0.5, 0.9)}
```

## 多步预测

| 策略            | 做法                  | 备注            |
| ------------- | ------------------- | ------------- |
| 递归            | 单步模型滚动，需每步重算滞后/滚动特征 | M5 常用，需注意误差累积 |
| 直接            | 每个 horizon 一个模型     | 精度好，训练成本高     |
| **把 $h$ 当特征** | 堆叠样本，只训一个模型         | 折中            |

细节见 [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)。M5
冠军组合了多个递归/直接模型并平均，见
[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## 诊断与改进

| 现象         | 可能原因       | 处理                                                                        |
| ---------- | ---------- | ------------------------------------------------------------------------- |
| 验证很好，线上很差  | 泄漏、特征线上不一致 | 检查滞后与滚动是否 `shift`，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md) |
| 预测被压平，趋势低估 | 树不外推       | 去趋势/相对化，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)       |
| 个别序列极差     | 异质序列被平均    | 增加序列静态特征，或分组建模                                                            |
| 节假日误差大     | 缺少事件特征     | 增加节假日窗口特征，见 [节假日 日历效应与特殊事件](1226_ML_Tasks_TimeSeries_Data_Calendar.md)    |
| 过拟合        | 叶子太小、树太多   | 调大 `min_data_in_leaf`、早停、正则                                               |
| 训练慢        | 数据大        | 降采样序列、`max_bin`、`float32`、GPU/分布式                                         |

## 评估与部署

  - 回测：多个 cutoff，按步长报告，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
  - 指标：MASE/RMSSE 或业务指标，见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)；
  - 特征管道线上线下一致，见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)；
  - 在线更新与再训练，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)；
  - 模型可导出为 ONNX/Treelite 加速推理。

## Reference

  - [Ke et al., LightGBM
    (NeurIPS 2017)](https://papers.nips.cc/paper/6907-lightgbm-a-highly-efficient-gradient-boosting-decision-tree)
  - [Makridakis et al., M5 accuracy competition: Results, findings, and
    conclusions
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.013)
  - [LightGBM 官方文档](https://lightgbm.readthedocs.io/)
  - [Nixtla mlforecast](https://nixtlaverse.nixtla.io/mlforecast/)
