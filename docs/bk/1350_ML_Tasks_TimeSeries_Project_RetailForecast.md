-----

| Title     | ML Tasks TimeSeries Project RetailForecast             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:27:31Z`                                 |
| Updated @ | `2026-12-04T09:27:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1350) |

-----

# 项目 零售需求预测与补货仿真

本项目把**需求预测**与**补货决策**串成一条闭环：先预测未来 28 天各 SKU
的销量分布，再用临界比率把预测变成补货量，最后用**库存仿真**回放历史，评估预测对缺货率与库存成本的影响。它对应真实零售系统的核心流程，适合作为"从预测到决策"的完整练习。场景背景见
[零售与供应链需求预测](1199_ML_Tasks_TimeSeries_Scenario_Retail.md)，经验方案见 [M3 M4
M5 预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)。

## 项目目标与交付物

| 项    | 内容                                  |
| ---- | ----------------------------------- |
| 业务问题 | 每周为每个 SKU 给出未来 28 天的需求预测与补货量        |
| 数据   | 日销量、价格、促销、日历、商品层级（品类 → 部门 → SKU）、店铺 |
| 预测产出 | 点预测 + P10/P50/P90 分位数               |
| 决策产出 | 每个 SKU 的订货量与安全库存                    |
| 评估   | 预测指标（MASE、WQL）与业务指标（缺货率、库存周转、总成本）   |
| 交付物  | 回测报告、特征清单、仿真结果对比、上线方案               |

## 分步流程

``` mermaid
flowchart LR
    D["数据审计 缺货期 删失 价格异常"] --> F["特征 滞后 滚动 价格比 促销 日历"]
    F --> M["模型 基线 全局 GBDT 分位数"]
    M --> B["回测 12 个起点 28 步"]
    B --> S["库存仿真 临界比率补货"]
    S --> R["报告 指标 与 成本对比"]
```

图中：从数据审计到仿真报告的六步。结论：**仿真是项目的关键一环**，它把误差折算成成本，才能判断模型改进是否值得。

| 步骤     | 要做的事                                         | 验收点                                                                                                                              |
| ------ | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 1 数据审计 | 标记**缺货期**（销量为 0 但库存为 0，属于删失）；检查价格为 0/异常；统一日历 | 缺货期不当作"零需求"训练，见 [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)                                                 |
| 2 基线   | 季节朴素（7 日、28 日）、历史均值                          | 给出 MASE 基准，见 [朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)                                                     |
| 3 特征   | 滞后（1、7、14、28）、滚动均值/标准差、价格相对变化、促销标记、日历、静态属性   | 所有历史特征先 `shift` 再滚动，见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)                                                  |
| 4 模型   | 全局 GBDT（Tweedie 目标）+ 分位数模型；对间歇序列用 TSB        | 见 [LightGBM 全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)、[间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md) |
| 5 回测   | 12 个滚动起点、步进 28、扩展窗口                          | 协议见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)                                                     |
| 6 协调   | 层级协调（SKU → 品类 → 总量）                          | 见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)                                                                  |
| 7 仿真   | 用预测分位数确定订货量，对照历史真实需求回放，统计缺货与持有成本             | 临界比率 $c\_u/(c\_u+c\_o)$                                                                                                          |
| 8 汇报   | 预测精度、业务指标、分组结果（快销/慢销/新品）                     | 报告模板见 [项目 电力负荷预测](1206_ML_Tasks_TimeSeries_Project_Energy.md) 的汇报结构                                                              |

## 补货规则与仿真口径

订货量取预测分布的分位数：

$$ q\_t=\\hat
F^{-1}\_{t:t+L}\!\\Bigl(\\frac{c\_u}{c\_u+c\_o}\\Bigr)-I\_t-\\text{在途}
$$

其中：

  - $\\hat F^{-1}\_{t:t+L}$：未来提前期 $L$
    内**累计需求**的预测分位数函数（需要把多日分布累加，不是单日分位数之和）；
  - $c\_u$：缺货单位损失，$c\_o$：积压单位成本；
  - $I\_t$：当前库存，"在途"：已下单未到的数量。

仿真统计量：

| 指标   | 定义                                  |
| ---- | ----------------------------------- |
| 缺货率  | 发生缺货的天数/总天数（或缺货量/需求量）               |
| 库存周转 | 销量/平均库存                             |
| 总成本  | $c\_u\\times$缺货量 $+c\_o\\times$剩余库存 |
| 服务水平 | 需求被满足的比例                            |

表后说明：比较"按点预测均值补货"与"按分位数补货"，通常后者在相同总成本下显著降低缺货；同样的结论也说明**概率预测的价值在决策层**。

## 常见坑

1.  **缺货期的销量当需求**：低估需求，形成恶性循环；
2.  **提前期累计需求直接用单日分位数求和**：高估不确定性（各日并非完全相关）；
3.  **促销、价格用事后值**：未来已知的计划值才能用于预测，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
4.  **只看总体精度**：慢销、新品、间歇序列的误差被大序列掩盖，需分组汇报；
5.  **仿真没有考虑到货延迟与起订量**：与真实流程差距大。

## 扩展方向

  - 加入价格弹性特征，做促销模拟；
  - 新品冷启动用基础模型零样本或相似商品，见 [零样本评估与基准
    GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)；
  - 用共形预测校准区间，见 [时序共形 ACI 与
    EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)。

## Reference

  - [Makridakis et al., M5 accuracy competition: Results, findings, and
    conclusions
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.013)
  - [Hyndman & Athanasopoulos, Forecasting: Principles and Practice (3rd
    ed.)](https://otexts.com/fpp3/)
  - [Ban & Rudin, The Big Data Newsvendor (Operations
    Research, 2019)](https://doi.org/10.1287/opre.2018.1757)
