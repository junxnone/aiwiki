-----

| Title     | ML Tasks TimeSeries Classical DiffInDiff               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:34Z`                                 |
| Updated @ | `2026-12-04T10:07:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1414) |

-----

# 双重差分 DiD 与事件研究

**双重差分（Difference-in-Differences，DiD）**是评估政策/干预效应最常用的准实验方法：比较**处理组与对照组在干预前后的变化之差**，用对照组的变化作为处理组"若无干预"的反事实变化。它依赖**平行趋势假设**，并扩展出\*\*事件研究（event
study）\*\*以检验假设与描绘效应动态。在时序业务中，DiD 常用于：全量不能随机的上线、区域政策、门店改造、限购/补贴。因果框架见
[因果推断基础
潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md)；单序列版本见
[干预分析与传递函数模型](1412_ML_Tasks_TimeSeries_Classical_InterventionAnalysis.md)。

## 基本 2×2 DiD

两组（处理 $D\_i=1$ / 对照 $D\_i=0$）、两期（干预前/后，$Post\_t$）：

$$ \\hat\\tau\_{\\text{DiD}}=\\bigl(\\bar Y\_{\\text{处理,后}}-\\bar
Y\_{\\text{处理,前}}\\bigr)-\\bigl(\\bar Y\_{\\text{对照,后}}-\\bar
Y\_{\\text{对照,前}}\\bigr) $$

其中 $\\bar Y$ 为各组各期均值。回归形式（便于加协变量与聚类标准误）：

$$ Y\_{it}=\\alpha+\\beta\_1D\_i+\\beta\_2Post\_t+\\tau,(D\_i\\cdot
Post\_t)+\\varepsilon\_{it} $$

其中 $\\tau$ 即 DiD 估计量（ATT）。含义：用对照组**随时间的变化** $\\beta\_2$
扣除"共同趋势"，剩下的差异归因于处理。

## 平行趋势假设

**假设**：若没有干预，处理组与对照组的**结果变化趋势平行**（水平可以不同，趋势相同）：

$$ \\mathbb E\\bigl\[Y\_{i,t}(0)-Y\_{i,t-1}(0)\\mid
D\_i=1\\bigr\]=\\mathbb E\\bigl\[Y\_{i,t}(0)-Y\_{i,t-1}(0)\\mid
D\_i=0\\bigr\] $$

其中 $Y(0)$
为无处理的潜在结果。这是**不可直接检验**的反事实假设，只能通过**干预前多期**数据**间接检验**（事件研究的"干预前系数"是否为
0）。

``` mermaid
flowchart TD
    A["处理组 前后变化"] --> C["减 对照组 前后变化 得 DiD"]
    B["对照组 前后变化 反事实趋势"] --> C
    C --> D["检验 平行趋势 干预前多期 系数接近 0"]
    D --> E["解释 平均处理效应 ATT"]
```

图中：对照组的变化代表处理组反事实趋势。结论：DiD 的可信度完全取决于**平行趋势是否成立**。

## 事件研究（动态 DiD）

对多个干预前后时期估计**逐期效应**：

$$
Y\_{it}=\\alpha\_i+\\lambda\_t+\\sum\_{k\\ne-1}\\tau\_k,\\bigl(D\_i\\cdot\\mathbb
1\[t-T\_0=k\]\\bigr)+\\varepsilon\_{it} $$

其中 $\\alpha\_i$ 为个体固定效应，$\\lambda\_t$ 为时间固定效应，$k=t-T\_0$ 为相对干预时点的期数，以
$k=-1$ 为基准（系数设 0），$\\tau\_k$ 为第 $k$ 期效应。**读图**：

| 部分              | 应观察到                  |
| --------------- | --------------------- |
| 干预前（$k\<0$）系数   | **接近 0 且无趋势**——支持平行趋势 |
| 干预后（$k\\ge0$）系数 | 效应的**动态**：立即/渐进/衰减/持续 |
| 置信带             | 逐期的不确定性               |

干预前系数显著异于 0 或呈趋势，说明平行趋势**可能不成立**（或存在预期效应）。

## 双向固定效应与交错处理

多个个体、多个期、**处理时点不同**（staggered adoption）时，常用**双向固定效应（TWFE）**回归
$Y\_{it}=\\alpha\_i+\\lambda\_t+\\tau
D\_{it}+\\varepsilon\_{it}$。**近年研究（Goodman-Bacon、Callaway-Sant'Anna、Sun-Abraham、de
Chaisemartin-D'Haultfœuille）指出**：处理效应**异质**或随时间变化时，TWFE 的 $\\tau$
是对不同"比较"的加权平均，权重可能为**负**，造成偏差。**稳健估计**：

| 方法                     | 思路                                                                                     |
| ---------------------- | -------------------------------------------------------------------------------------- |
| **Callaway-Sant'Anna** | 对每个"队列×时间"估计 $ATT(g,t)$，再汇总，只用"尚未处理/从未处理"做对照                                           |
| **Sun-Abraham**        | 交互加权的事件研究估计                                                                            |
| **堆叠 DiD**             | 对每个队列构造干净的 2×2 再堆叠                                                                     |
| 合成 DiD（Arkhangelsky 等） | 结合合成控制与 DiD，见 [CausalImpact 与合成控制](1413_ML_Tasks_TimeSeries_Classical_CausalImpact.md) |
| 插补法（Borusyak 等）        | 先用未处理样本估计无处理结果，再外推                                                                     |

## 推断与诊断

| 项          | 说明                                                     |
| ---------- | ------------------------------------------------------ |
| **聚类标准误**  | 按个体（或更高层级）聚类；单元少（\<30）时用**野 bootstrap** 或置换推断          |
| **自相关**    | DiD 中结果序列相关会使标准误严重偏小（Bertrand 等 2004）；聚类或先聚合到处理前/后两期   |
| **平行趋势检验** | 事件研究干预前系数联合检验；注意功效低，不显著≠成立，可做**敏感性分析**（Rambachan-Roth） |
| **安慰剂**    | 假想干预时点、假想处理组                                           |
| **预期效应**   | 干预前行为已变                                                |
| **溢出**     | 对照组被干预影响（SUTVA 违反）                                     |
| **组成变化**   | 样本进出（门店开关）改变组构成                                        |
| **对数/比例**  | 结果取对数使效应为百分比，也更接近平行趋势                                  |

## 在时序业务中的使用

| 场景       | 处理组 vs 对照组                                                                   |
| -------- | ---------------------------------------------------------------------------- |
| 区域试点上线   | 试点城市 vs 相似未试点城市                                                              |
| 门店改造     | 改造店 vs 未改造店                                                                  |
| 新预测/补货系统 | 分批上线的门店，见 [因果评估 A/B 与 Uplift](1403_ML_Tasks_TimeSeries_Eval_ABTestUplift.md) |
| 价格/政策调整  | 受影响品类 vs 未受影响品类                                                              |
| 系统变更     | 灰度集群 vs 其余                                                                   |

选择对照的原则：与处理组**干预前趋势相似**、不受干预影响、数量足够；可用匹配或合成控制改善可比性。

## 局限

  - 平行趋势无法证明；
  - 对**同时发生的其他冲击**（只影响处理组）敏感；
  - 异质效应下 TWFE 偏差；
  - 单元少时推断不稳；
  - 无法处理**随时间变化的混杂**（只控制了不随时间变的个体差异）。

## 实务建议

1.  先画**处理组与对照组的结果走势**（平均序列），目测平行趋势；
2.  做**事件研究图**作为标配；
3.  交错处理用 Callaway-Sant'Anna 等稳健方法；
4.  用聚类/置换推断；
5.  与合成控制/CausalImpact 交叉验证结论。

## Reference

  - [Card & Krueger, Minimum Wages and Employment: A Case Study of the
    Fast-Food Industry in New Jersey and Pennsylvania (American Economic
    Review, 1994)](https://www.jstor.org/stable/2118030)
  - [Bertrand, Duflo, Mullainathan, How Much Should We Trust
    Differences-in-Differences Estimates? (Quarterly Journal of
    Economics, 2004)](https://doi.org/10.1162/003355304772839588)
  - [Callaway & Sant'Anna, Difference-in-Differences with multiple time
    periods (Journal of
    Econometrics, 2021)](https://doi.org/10.1016/j.jeconom.2020.12.001)
  - [Goodman-Bacon, Difference-in-differences with variation in
    treatment timing (Journal of
    Econometrics, 2021)](https://doi.org/10.1016/j.jeconom.2021.03.014)
  - [Rambachan & Roth, A More Credible Approach to Parallel Trends
    (Review of Economic
    Studies, 2023)](https://doi.org/10.1093/restud/rdad018)
