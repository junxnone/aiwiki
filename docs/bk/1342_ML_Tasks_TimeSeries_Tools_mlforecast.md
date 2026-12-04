-----

| Title     | ML Tasks TimeSeries Tools mlforecast                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:44:54Z`                                 |
| Updated @ | `2026-12-04T03:44:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1342) |

-----

# mlforecast 详解

[statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md) 总览中提到
mlforecast：它把 **LightGBM、XGBoost、scikit-learn
回归器**变成时间序列预测器，并**自动生成滞后、滚动、日历特征**，处理**递归与直接**多步预测，以及目标变换与回测。核心价值是把
[滞后 滚动
日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)、[滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)
的工程细节（防泄漏、递归更新特征）封装好。

## 它解决什么问题

手写机器学习预测流水线容易出现三类错误：

| 常见错误                      | mlforecast 的处理                     |
| ------------------------- | ---------------------------------- |
| 滚动/滞后特征把当前值算进去（泄漏）        | 特征在内部先 `shift` 再计算，保证只用过去          |
| 递归预测时，滞后/滚动特征没有用**预测值**更新 | 预测循环内部逐步回填并**重算**特征                |
| 回测时每折特征不一致                | `cross_validation` 在每个起点重建特征，与训练一致 |
| 多序列特征混算                   | 所有变换按 `unique_id` 分组               |

结论：把"特征工程 + 递归预测 + 回测"放进同一个对象，减少线上线下不一致，见
[特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)。

## 核心概念

``` mermaid
flowchart LR
    D["长表 unique_id ds y"] --> F["特征生成 lags lag_transforms date_features"]
    F --> T["目标变换 差分 缩放 对数"]
    T --> M["任意 sklearn 风格回归器 LightGBM XGBoost 线性"]
    M --> P["预测 递归 或 直接"]
    P --> I["逆变换 还原到原尺度"]
```

图中：从长表出发，自动生成特征，对目标做变换，用回归器训练，预测后做逆变换。结论：**回归器可替换**，其余部分由 mlforecast
保证一致。

| 概念                  | 含义                                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `lags`              | 目标的滞后 $y\_{t-k}$，如 `[1, 7, 14, 28]`                                                                                                  |
| `lag_transforms`    | 在某个滞后上做滚动/扩展统计，如"滞后 1 之后的 7 日滚动均值"，只含过去                                                                                              |
| `date_features`     | 日历特征（星期、月、周、年内第几天等）                                                                                                                  |
| `target_transforms` | 对目标做 `Differences`（差分）、`LocalStandardScaler`、`LocalBoxCox` 等；预测后自动还原，见 [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md) |
| `static_features`   | 每条序列不变的特征（类别、规模）                                                                                                                     |
| 外生变量                | 过去已知的列放在训练表；**未来已知**的列在预测时通过 `X_df` 提供                                                                                               |
| `max_horizon`       | 设置后改用**直接策略**（每个步长一个模型）                                                                                                              |

## 多步策略的选择

| 策略         | mlforecast 中的做法            | 优缺点                 |
| ---------- | -------------------------- | ------------------- |
| **递归**（默认） | 单个模型，逐步预测并回填               | 模型少、快；误差累积，需要每步重算特征 |
| **直接**     | 设 `max_horizon`，每个步长训练一个模型 | 无误差累积；模型多，训练慢       |
| 混合         | 对不同步长区间采用不同策略（自行拼接）        | 灵活，需要更多实验           |

递归预测的一步更新，可写成：

$$ \\hat y\_{t+h}=f\\bigl(\\underbrace{\\hat y\_{t+h-1},\\dots,\\hat
y\_{t+h-L}}*{\\text{滞后（含预测值）}},\\ \\underbrace{\\text{roll}\\bigl(\\hat
y*{t+h-1:\\cdot}\\bigr)}*{\\text{滚动特征重算}},\\ \\mathbf x*{t+h}\\bigr) $$

其中 $f$ 为回归器，$L$ 为最大滞后，$\\mathbf x\_{t+h}$
为已知的未来协变量与日历特征；滚动统计在每一步用**含预测值的序列**重新计算——这正是手写时最容易漏掉的步骤。

## 与深度/统计工具的配合

| 场景    | 做法                                                                                                                                                                     |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 先建立基线 | 用 [statsforecast 详解](1341_ML_Tasks_TimeSeries_Tools_statsforecast.md) 的统计模型作基线，再用 mlforecast 的 LightGBM 对比                                                             |
| 全局模型  | 一个模型服务所有序列，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)、[LightGBM 全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)                                        |
| 非负/计数 | 回归器用 Tweedie 或 Poisson 目标，见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                                                                        |
| 概率预测  | 用分位数回归器训练多个模型，或用共形，见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)、[时序共形 ACI 与 EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md) |
| 趋势序列  | 用 `Differences` 目标变换，避免树模型不外推的问题，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)                                                                           |

## 使用要点与坑

1.  **缺失与不等长**：序列起点不一致时，早期样本因滞后而缺失，训练会自动丢弃；要保证序列有足够长度；
2.  **未来协变量**必须在预测时给齐，否则报错；"未来未知"的变量不能放进去，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
3.  **特征重要性**：用回归器自带重要性或排列重要性做诊断，注意相关特征分摊重要性；
4.  **滚动特征窗口**与预测步长的关系：直接策略预测 $h$ 步时只能使用滞后 $\\ge h$ 的信息；
5.  **回测**：`cross_validation` 默认每个起点重训，成本高时可降低起点数，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
6.  **保存与加载**：保存整个预测器对象（含特征配置），保证线上同样的特征逻辑。

## 局限

  - 特征工程基于**规则的统计量**，不如深度模型能自动学习复杂模式；
  - 递归预测在长步长上误差累积，对强趋势序列要配合差分；
  - 特征数量大时，每个起点重算很耗时；
  - 对层级结构需要另配 `hierarchicalforecast` 做协调，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。

## 实务建议

1.  项目内用同一份长表，对比 **统计基线 → mlforecast → 深度** 三类结果；
2.  先用少量特征（几个滞后、一个滚动均值、日历）起步，再逐个加特征，用回测验证每一步；
3.  对数/差分变换常比增加特征带来更大改善；
4.  给出特征清单和版本，保证可复现，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)。

## Reference

  - [Nixtla mlforecast 文档](https://nixtlaverse.nixtla.io/mlforecast/)
  - [Makridakis et al., M5 accuracy competition: Results, findings, and
    conclusions
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.013)
  - [Taieb et al., A review and comparison of strategies for multi-step
    ahead time series forecasting (2012,
    arXiv 1108.3259)](https://arxiv.org/abs/1108.3259)
  - [Ke et al., LightGBM: A Highly Efficient Gradient Boosting Decision
    Tree
    (NeurIPS 2017)](https://papers.nips.cc/paper/6907-lightgbm-a-highly-efficient-gradient-boosting-decision-tree)
