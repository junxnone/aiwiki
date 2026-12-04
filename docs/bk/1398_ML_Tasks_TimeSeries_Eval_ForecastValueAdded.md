-----

| Title     | ML Tasks TimeSeries Eval ForecastValueAdded            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:54:04Z`                                 |
| Updated @ | `2026-12-04T09:54:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1398) |

-----

# 预测价值 FVA

组织里的预测往往经过多个环节：统计基线 → 机器学习模型 → 专家人工调整 → 共识会议 →
最终预测。每一环都要花时间、精力与成本。\*\*预测价值增量（Forecast
Value Added，FVA）\*\*回答一个朴素而尖锐的问题：\*\*这个环节相比上一环节，是让预测更准了，还是更差了？\*\*它由
Michael Gilliland
推广，是供应链预测流程改进的核心方法：**把每个步骤的预测与一个朴素基线逐级比较，删除没有增值（甚至负增值）的环节。**

## 定义

对流程的第 $k$ 步产出预测 $\\hat y^{(k)}$，选定误差指标 $E(\\cdot)$（如 MASE、WAPE、sMAPE），则：

$$ \\text{FVA}\_k=E\\bigl(\\hat y^{(k-1)}\\bigr)-E\\bigl(\\hat
y^{(k)}\\bigr)\\quad\\text{或相对形式}\\quad \\text{FVA}\_k%=\\frac{E(\\hat
y^{(k-1)})-E(\\hat y^{(k)})}{E(\\hat y^{(k-1)})} $$

其中 $\\hat y^{(0)}$ 为**朴素基线**（如季节朴素），$\\hat y^{(k)}$ 为经过第 $k$
步处理后的预测。**FVA \> 0** 表示该步骤让预测更准；**FVA \< 0**
表示**损害**了准确性，应当移除或改进。

``` mermaid
flowchart LR
    N["朴素基线 季节朴素"] --> S["统计模型 ETS ARIMA"]
    S --> M["机器学习模型 全局 GBDT"]
    M --> H["人工调整 销售 与 市场"]
    H --> C["共识 会议 最终预测"]
    N -. "FVA 1" .-> S
    S -. "FVA 2" .-> M
    M -. "FVA 3" .-> H
    H -. "FVA 4" .-> C
```

图中：沿流程逐步计算相邻环节的误差差。结论：**每个环节都要证明自己的价值**，尤其是人工环节。

## 示例

| 环节            | WAPE | 相对前一环节 FVA | 结论      |
| ------------- | ---- | ---------- | ------- |
| 朴素基线（季节朴素）    | 32%  | —          | 基准      |
| 统计模型（ETS 组合）  | 26%  | \+6 个百分点   | 有价值     |
| 机器学习（全局 GBDT） | 22%  | \+4        | 有价值     |
| 销售团队调整        | 24%  | **−2**     | **负增值** |
| 共识会议后         | 25%  | **−1**     | **负增值** |

表后说明：数字为示意。该例中人工调整与共识反而降低了准确性——这在实践中屡见不鲜。**注意**：人工调整的价值往往集中在**特定场景**（已知的新品、促销、一次性事件），因此要**分情景**评估
FVA。

## 经验发现（文献与实践）

| 发现                          | 说明                                               |
| --------------------------- | ------------------------------------------------ |
| 人工调整**平均**降低精度              | 调整常带有乐观偏差（销售倾向上调）与过度反应                           |
| **大幅度调整**更可能有害，**小幅调整**更常无益 | 研究显示（Fildes 等）：大幅正向调整常导致更差；**负向**、**大幅**调整往往更有价值 |
| 调整的价值在于**信息**而非**判断**       | 提供模型不知道的信息（促销计划）时有价值                             |
| 流程越复杂，累积"负增值"越多             | 简化流程有益                                           |
| 朴素基线常常**难被超越**（尤其噪声大的序列）    | FVA 让团队认识到"不可预测"的事实                              |

## 如何做 FVA 分析

1.  **选基线**：季节朴素（或最近值朴素）；
2.  **记录每个环节的预测快照**（含时间戳），按**预测原点**保存，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；
3.  **统一评估口径**：同一批序列、同一步长（提前量）、同一指标，**只用已有实际值的时段**；
4.  **聚合**：按序列、品类、提前量、情景分组（促销期/非促销期，新品/成熟品）；
5.  **统计显著性**：对各环节误差差用配对检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)；
6.  **决策**：保留正增值环节，对负增值环节**移除、简化或收紧准入规则**（如仅在有可验证信息时才允许调整）；
7.  **持续监控**：FVA 随时间变化。

## 注意与局限

| 项             | 说明                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------- |
| **指标选择**      | 用无量纲、稳健的指标（MASE/WAPE），避免 MAPE 偏差，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md) |
| **样本量**       | 人工调整次数有限时，FVA 估计噪声大                                                                                |
| **偏差 vs 方差**  | 同时看准确性与**偏差**（过度乐观），见 [MAE MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)             |
| **业务价值 ≠ 精度** | 即使精度略降，若人工环节带来**协调与承诺**价值，也需权衡；但应让这类价值显式化                                                          |
| **提前量**       | 不同提前量的 FVA 不同                                                                                      |
| **与"可预测性"区分** | FVA\<0 不代表预测"没用"，而是该环节没用                                                                           |
| **激励与行为**     | 公布 FVA 可能引发防御，需要文化支持                                                                               |

## 与其他概念的关系

| 概念                | 关系                                                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 预测技能（skill score） | $\\text{Skill}=1-E/E\_{\\text{naive}}$，是相对基线的 FVA 特例，见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md) |
| 基线对比              | FVA 把基线对比扩展到**整条流程**                                                                                                   |
| 预测组合              | 人工与模型的**加权组合**常优于任一者，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)                                       |
| 决策指标              | 最终仍要看库存/缺货等业务指标，见 [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)                                     |

## 实务建议

1.  先把**朴素基线**做出来并保留；每个环节的输出都存档；
2.  人工调整**要求给出理由与证据**，并在事后核对，形成反馈；
3.  对人工调整建模：把"是否调整、方向、幅度"作为特征，看能否被统计学习替代；
4.  复杂的共识流程要在 FVA 上证明价值；
5.  定期（季度）复盘 FVA，调整流程。

## Reference

  - [Gilliland, The Business Forecasting Deal: Exposing Myths,
    Eliminating Bad Practices, Providing Practical Solutions
    (Wiley, 2010)](https://www.wiley.com/en-us/The+Business+Forecasting+Deal%3A+Exposing+Myths%2C+Eliminating+Bad+Practices%2C+Providing+Practical+Solutions-p-9780470574430)
  - [Fildes, Goodwin, Lawrence, Nikolopoulos, Effective forecasting and
    judgmental adjustments: an empirical evaluation and strategies for
    improvement in supply-chain planning
    (IJF, 2009)](https://doi.org/10.1016/j.ijforecast.2008.11.010)
  - [Fildes & Goodwin, Against Your Better Judgment? How Organizations
    Can Improve Their Use of Management Judgment in Forecasting
    (Interfaces, 2007)](https://doi.org/10.1287/inte.1070.0309)
  - [Petropoulos et al., Judgmental forecasting (in Forecasting: theory
    and practice,
    IJF 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.001)
