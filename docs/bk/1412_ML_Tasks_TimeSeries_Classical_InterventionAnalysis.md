-----

| Title     | ML Tasks TimeSeries Classical InterventionAnalysis     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:23Z`                                 |
| Updated @ | `2026-12-04T10:07:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1412) |

-----

# 干预分析与传递函数模型

**干预分析（intervention
analysis）**回答：**某个已知事件（政策、促销、改版、故障、法规）是否改变了序列？改变多大、持续多久？**Box
与 Tiao（1975）把它纳入 ARIMA 框架：在 ARIMA
噪声模型上加一个由**干预变量**驱动的**传递函数**，描述冲击如何在时间上传播（立即、渐进、永久、脉冲）。它是\*\*中断时间序列（ITS）\*\*的经典形式，也是
CausalImpact、DiD 之前最基础的时序因果分析工具。因果背景见 [因果推断基础
潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md)。

## 模型

$$ y\_t=\\frac{\\omega(B)}{\\delta(B)},B^{b},I\_t+N\_t,\\qquad
N\_t\\sim\\text{ARIMA}(p,d,q) $$

其中：

  - $I\_t$：**干预变量**（确定性输入序列）；
  - $\\dfrac{\\omega(B)}{\\delta(B)}$：**传递函数**（有理分布滞后），$\\omega(B)=\\omega\_0-\\omega\_1B-\\dots$，$\\delta(B)=1-\\delta\_1B-\\dots$；
  - $B^{b}$：干预起效的**延迟** $b$ 期；
  - $N\_t$：无干预时的**噪声/基线过程**（用 ARIMA 描述，包含趋势、季节、自相关）。

先在干预**之前**的数据上识别 $N\_t$ 的 ARIMA 结构，再估计干预效应参数。

## 常见干预变量与响应

| 干预类型        | $I\_t$                          | 效应形态    |
| ----------- | ------------------------------- | ------- |
| **阶跃（持续）**  | $S\_t=\\mathbb 1\[t\\ge T\_0\]$ | 永久性水平变化 |
| **脉冲（一次性）** | $P\_t=\\mathbb 1\[t=T\_0\]$     | 一次冲击    |
| **斜坡**      | $R\_t=\\max(0,t-T\_0+1)$        | 趋势斜率变化  |
| 季节性脉冲/节假日   | 周期出现的脉冲                         | 节假日效应   |

配合不同传递函数得到的响应：

| 传递函数                                    | 对**阶跃** $S\_t$ 的响应                    | 对**脉冲** $P\_t$ 的响应           | 含义              |
| --------------------------------------- | ------------------------------------- | ---------------------------- | --------------- |
| $\\omega\_0$                            | 立即永久跳升 $\\omega\_0$                   | 仅当期 $\\omega\_0$             | 瞬时、永久/一次        |
| $\\dfrac{\\omega\_0}{1-\\delta B}$      | 渐进接近 $\\dfrac{\\omega\_0}{1-\\delta}$ | 指数衰减 $\\omega\_0\\delta^{k}$ | **渐进**起效 / 逐渐消退 |
| $\\dfrac{\\omega\_0}{1-B}$（$\\delta=1$） | 线性增长（累积）                              | 永久水平变化                       | 脉冲导致永久改变        |
| $\\omega\_0-\\omega\_1B$                | 先升后回（初始冲击，后部分抵消）                      | 两期效应                         | 过冲或补偿           |

``` mermaid
flowchart LR
    A["干预前数据 识别 ARIMA 基线"] --> B["设定 干预变量 阶跃 脉冲 斜坡"]
    B --> C["选 传递函数 形式 立即 渐进 永久"]
    C --> D["联合估计 ARIMA 与 干预参数"]
    D --> E["诊断 残差 白噪声 效应显著性"]
    E --> F["解释 效应大小 持续期 反事实预测"]
```

图中：从基线识别到干预建模、估计与诊断的完整流程。结论：**先建好基线再加干预**，并用残差诊断检验。

## 估计与诊断

| 步骤          | 说明                                                                                             |
| ----------- | ---------------------------------------------------------------------------------------------- |
| 估计          | 极大似然（状态空间/ARIMAX），参数含 ARIMA 系数与 $\\omega,\\delta$                                              |
| 显著性         | 干预参数的 t/Wald 检验；**注意自相关修正**（用 ARIMA 噪声模型已处理）                                                   |
| 效应大小        | 累积效应 $\\sum\_k\\text{响应}\_k$，或稳态效应 $\\omega\_0/(1-\\delta)$                                    |
| **残差诊断**    | 白噪声检验，见 [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)；残差中残留的干预效应说明传递函数形式不对         |
| **安慰剂/稳健性** | 在其他时点做"假干预"，不应显著；换基线 ARIMA 阶数                                                                  |
| **异常点处理**   | 同时处理其他异常（AO、LS、TC），否则混淆，见 [鲁棒 ARIMA 与异常值调整](1419_ML_Tasks_TimeSeries_Classical_RobustARIMA.md) |

## 反事实与效应估计

估计后，用**基线模型**外推干预期的**反事实**路径 $\\hat y\_t^{(0)}$（无干预会怎样）：

$$ \\hat\\tau\_t=y\_t-\\hat y\_t^{(0)},\\qquad
\\hat\\tau\_{\\text{cum}}=\\sum\_{t\\ge T\_0}\\hat\\tau\_t $$

其中 $\\hat\\tau\_t$ 为 $t$ 时刻的估计效应，$\\hat\\tau\_{\\text{cum}}$
为累计效应；预测区间给出效应的不确定性。这是 [CausalImpact
与合成控制](1413_ML_Tasks_TimeSeries_Classical_CausalImpact.md)
的雏形，区别在于 CausalImpact 借助**对照序列**而非仅靠单序列外推。

## 适用条件与风险

| 条件/风险           | 说明                      |
| --------------- | ----------------------- |
| **只有一条序列、没有对照** | 无法排除同期其他事件（混杂）          |
| 干预时点**外生**      | 若干预是对"情况变差"的反应（内生），识别失败 |
| **预期效应与泄漏**     | 干预前行为已改变（预告效应）          |
| 基线外推可靠性         | 趋势/季节在干预后是否延续           |
| 多个干预重叠          | 效应难分离                   |
| **季节混淆**        | 干预时点与季节性高峰重合            |
| 序列短             | 基线识别不准                  |

提升可信度：加入**对照序列**（DiD/合成控制）、使用**多个结果变量**、做**安慰剂**与**敏感性分析**，见 [双重差分 DiD
与事件研究](1414_ML_Tasks_TimeSeries_Classical_DiffInDiff.md)。

## 应用

| 场景      | 例                       |
| ------- | ----------------------- |
| 政策评估    | 税率、限购、环保政策              |
| 营销      | 一次促销/广告对销量的持续影响         |
| 产品/系统变更 | 改版、新版本发布后的留存与延迟         |
| 运维      | 扩容、配置变更对错误率的影响          |
| 公共卫生    | 防控措施对发病数的影响             |
| 数据口径变更  | 统计口径调整造成的水平突变（作为"干预"校正） |

## 实务建议

1.  画图：干预前后趋势，先判断形态（阶跃/斜坡/脉冲），再选传递函数；
2.  估计前先对干预前的基线**独立建模并检验**；
3.  用 **AIC 比较**不同传递函数形式；
4.  报告效应的**区间**与**持续期**，不只是 p 值；
5.  可对季节性强的序列使用对数变换，效应解读为百分比变化，见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
6.  能做实验时优先做随机对照，见 [因果评估 A/B 与
    Uplift](1403_ML_Tasks_TimeSeries_Eval_ABTestUplift.md)。

## Reference

  - [Box & Tiao, Intervention Analysis with Applications to Economic and
    Environmental Problems
    (JASA, 1975)](https://doi.org/10.1080/01621459.1975.10480264)
  - [Box, Jenkins, Reinsel, Ljung, Time Series Analysis: Forecasting and
    Control (5th ed.,
    Wiley, 2015)](https://www.wiley.com/en-us/Time+Series+Analysis%3A+Forecasting+and+Control%2C+5th+Edition-p-9781118675021)
  - [Bernal, Cummins, Gasparrini, Interrupted time series regression for
    the evaluation of public health interventions: a tutorial
    (International Journal of
    Epidemiology, 2017)](https://doi.org/10.1093/ije/dyw098)
  - [Hyndman & Athanasopoulos, FPP3 - Dynamic regression
    models](https://otexts.com/fpp3/dynamic.html)
