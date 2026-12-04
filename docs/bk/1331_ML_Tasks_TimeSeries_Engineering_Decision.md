-----

| Title     | ML Tasks TimeSeries Engineering Decision               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:26:23Z`                                 |
| Updated @ | `2026-12-04T03:50:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1331) |

-----

# 预测结果与业务决策的衔接

> **生产运行系列**：[批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)（管线与更新）→
> [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)（特征一致性）→
> [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)（漂移与重训）→
> [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)（线上监控）→
> [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)（决策）。

预测本身不产生价值，**基于预测做出的决策**才产生价值：补多少货、开多少机组、何时检修、报警还是不报警。**预测精度最高的模型，不一定带来最好的决策**——决策依赖的是**不确定性**与**成本结构**（缺货的代价远大于积压？误报的代价大于漏报？）。本文讨论如何把预测（点、分位数、分布）转成决策，以及如何用**决策质量**而非仅精度来评价预测系统。评估见
[预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)，概率预测见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)。

## 从预测到决策

``` mermaid
flowchart LR
    F["预测分布 点 分位数 样本"] --> D["决策模型 成本函数 约束"]
    D --> A["行动 订货量 排班 报警 检修"]
    A --> O["结果 缺货 积压 成本 利润"]
    O --> E["评估 决策质量 与 预测质量"]
    E --> F
```

图中：预测输入决策模型，行动带来结果，再回头评估并反馈改进预测。结论：**预测与决策是一个闭环**，评价要看决策结果。

## 成本结构决定"最优预测量"

当决策是"选一个数量 $q$（订货/备货）"，并且高估与低估的单位成本不同：低估（缺货）单位成本 $c\_u$，高估（积压）单位成本
$c\_o$，则**最优决策是需求分布的一个分位数**（报童问题）：

$$ q^{\*}=F^{-1}\!\\Bigl(\\frac{c\_u}{c\_u+c\_o}\\Bigr) $$

其中：

  - $F^{-1}$：需求（预测）分布的分位数函数；
  - $\\dfrac{c\_u}{c\_u+c\_o}$：**临界比率（critical
    ratio）**，缺货成本占比越高，应备货的分位数越高；
  - 例：缺货损失是积压损失的 4 倍（$c\_u=4c\_o$）→ 临界比率 $0.8$，应按需求分布的 **P80**
    备货，而不是均值或中位数。

这解释了为什么**点预测（均值/中位数）直接用于补货会系统性地缺货或积压**，也解释了为什么要做**分位数预测**，见 [分位数回归与
NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)、[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。训练损失
pinball 的 $\\tau$ 取临界比率时，模型直接学习最优备货量，见 [分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。

## 常见决策场景与所需的预测形态

| 场景          | 决策           | 需要的预测              | 关键                                                                                      |
| ----------- | ------------ | ------------------ | --------------------------------------------------------------------------------------- |
| **库存/补货**   | 订货点、订货量、安全库存 | **提前期内累计需求分布**、分位数 | 临界比率；提前期不确定性；间歇需求，见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md) |
| **产能/排班**   | 人员、机组、算力扩缩容  | 峰值分位（P90/P95）、持续时间 | 峰值比均值重要                                                                                 |
| **能源调度/交易** | 机组组合、电价报价    | 负荷/出力分位数与场景样本      | 联合分布、爬坡，见 [能源负荷与新能源预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)                     |
| **定价/促销**   | 价格与促销力度      | 需求对价格的响应（协变量）      | 因果而非相关                                                                                  |
| **预测性维护**   | 检修时机         | 剩余寿命分布、故障概率        | 误报/漏报成本，见 [设备预测性维护与健康管理](1202_ML_Tasks_TimeSeries_Scenario_Maintenance.md)              |
| **异常告警**    | 是否报警/升级      | 分数 + 阈值            | 阈值取自成本，见 [阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)                |
| **风控/金融**   | 仓位、VaR       | 波动/分位数             | 尾部风险，见 [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)                  |
| **预算/规划**   | 目标设定         | 总量预测 + 层级一致        | 汇总一致，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)                    |

## 阈值决策：报警还是不报警

对二分类式决策（如是否报警），设漏报成本 $C\_{FN}$、误报成本 $C\_{FP}$，事件概率为 $p$，则**期望成本最小**的规则：

$$ \\text{报警}\\iff p\\cdot C\_{FN}\>(1-p)\\cdot C\_{FP}\\iff
p\>\\frac{C\_{FP}}{C\_{FP}+C\_{FN}} $$

其中 $p$ 是模型给出的事件概率（需**校准**）；阈值 $\\tfrac{C\_{FP}}{C\_{FP}+C\_{FN}}$
由成本比决定——漏报代价越高，阈值越低。**分数未校准时，这个规则不成立**，需做概率校准，见
[共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)。

## 评价"决策质量"

| 层次                                  | 指标                                        | 说明                                                                   |
| ----------------------------------- | ----------------------------------------- | -------------------------------------------------------------------- |
| **预测质量**                            | MASE、WQL、CRPS、覆盖率                         | 常规，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md) |
| **决策质量**                            | 缺货率/服务水平、库存周转、总成本、利润、SLA 违约率              | 业务真正关心                                                               |
| **成本加权误差**                          | 非对称损失：低估与高估权重不同（$\\tau$ 对应的 pinball 本身就是） | 把成本结构放进指标                                                            |
| **模拟/回放**                           | 用历史预测 + 历史真实需求模拟决策结果（库存仿真）                | 把预测误差转成成本                                                            |
| **预测价值（forecast value added, FVA）** | 每个处理步骤（模型、人工调整）相对朴素基线的增量价值                | 找出"没有价值"的步骤                                                          |
| **人工调整**                            | 人工修改预测是否变好                                | 经验：人工调整常增加偏差，需度量                                                     |

库存仿真骨架（用预测的分位数做补货，对照历史真实需求）：

``` python
import numpy as np

def simulate_inventory(demand, order_qty_fn, lead_time=7, cu=4.0, co=1.0, init=0):
    stock, cost, stockouts = init, 0.0, 0
    pipeline = [0] * lead_time
    for t, d in enumerate(demand):
        stock += pipeline.pop(0)                         # 到货
        q = order_qty_fn(t, stock)                       # 基于预测的订货量
        pipeline.append(q)
        sold = min(stock, d); short = d - sold
        stock -= sold
        cost += cu * short + co * stock                   # 缺货成本 + 持有成本
        stockouts += short > 0
    return dict(total_cost=cost, stockout_rate=stockouts / len(demand))

# 比较：按点预测均值补货 vs 按 P80 分位数补货，看总成本与缺货率
tau = cu / (cu + co)                                      # 临界比率 0.8
```

## 把预测融入业务流程

| 要点           | 做法                                                                                           |
| ------------ | -------------------------------------------------------------------------------------------- |
| **提供不确定性**   | 给决策者区间/情景，而不是单个数；说明置信度含义                                                                     |
| **可解释**      | 驱动因素（促销、节假日）与对比基线，增加信任，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)   |
| **约束与优化**    | 预测 → 优化器（线性规划/随机规划），而非人工拍脑袋                                                                  |
| **人机协同**     | 允许人工覆盖，但**记录并评估覆盖的价值**（FVA）                                                                  |
| **时效与频率**    | 预测产出时间要早于决策时刻；更新频率与决策节奏一致，见 [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md) |
| **反馈闭环**     | 决策结果（缺货/积压）反馈训练：学习**被截断的需求**（缺货时观测销量小于真实需求，需用删失建模）                                           |
| **监控业务 KPI** | 与预测指标并排展示，见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)                  |
| **回退**       | 预测系统异常时有安全的默认策略                                                                              |

**需求删失（censoring）**：缺货时观测销量 = 库存 \<
真实需求，若直接把销量当需求训练，会**系统性低估需求**并造成更多缺货的恶性循环；应把缺货期标记为删失（用
Tobit/生存模型）或排除，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

## 实务建议

1.  **先问决策是什么、成本如何**，再选预测形态与损失函数；
2.  多数补货/容量决策应使用**分位数/分布预测**，训练 $\\tau$ 与临界比率一致；
3.  以**仿真回放**评估预测对决策的影响，不要只看 MAPE；
4.  度量每个环节的 FVA，去除无价值环节；
5.  对决策者透明说明**不确定性与假设**；
6.  持续监控业务指标并与预测质量联动，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；
7.  场景细节：[零售与供应链需求预测](1199_ML_Tasks_TimeSeries_Scenario_Retail.md)、[能源负荷与新能源预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)。

## Reference

  - [Silver, Pyke, Peterson, Inventory Management and Production
    Planning and Scheduling
    (Wiley, 1998)](https://www.wiley.com/en-us/Inventory+Management+and+Production+Planning+and+Scheduling%2C+3rd+Edition-p-9780471119474)
  - [Petropoulos et al., Forecasting: theory and practice (IJF, 2022,
    arXiv 2012.03854)](https://arxiv.org/abs/2012.03854)
  - [Fildes, Goodwin, Lawrence, The design features of forecasting
    support systems and their effectiveness (Decision Support
    Systems, 2006)](https://doi.org/10.1016/j.dss.2005.01.003)
  - [Hyndman & Athanasopoulos, Forecasting: Principles and
    Practice](https://otexts.com/fpp3/)
  - [Ban & Rudin, The Big Data Newsvendor: Practical Insights from
    Machine Learning (Operations
    Research, 2019)](https://doi.org/10.1287/opre.2018.1757)
