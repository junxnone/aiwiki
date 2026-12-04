-----

| Title     | ML Tasks TimeSeries Classical StructuralBreakTests     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:01:17Z`                                 |
| Updated @ | `2026-12-04T10:01:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1406) |

-----

# 结构突变检验 Chow 与 Bai-Perron

经济与业务序列常发生**结构突变**：政策调整、产品换代、疫情冲击、统计口径变更，使模型参数（均值、趋势斜率、回归系数、方差）在某时点前后不同。如果忽视突变，用一个固定参数模型拟合全样本，会**偏差大、预测差、假设检验失真**。**结构突变检验**提供统计推断：\*\*突变是否存在？发生在何时？有几个？\*\*本文介绍
**Chow 检验**（已知断点）、**CUSUM/MOSUM 与 sup-F**（未知断点）、**Bai-Perron
多重断点**，以及与变点检测算法的区别。算法类方法见 [变点检测 PELT 与
BOCPD](1405_ML_Tasks_TimeSeries_Classical_ChangePoint.md)。

## 模型设定

回归模型带断点：

$$ y\_t=\\mathbf x\_t^{\\top}\\boldsymbol\\beta\_j+\\epsilon\_t,\\qquad
t=T\_{j-1}+1,\\dots,T\_j,\\quad j=1,\\dots,m+1 $$

其中 $\\mathbf x\_t$ 为回归元（常数、趋势、滞后值、协变量），$\\boldsymbol\\beta\_j$ 为第 $j$
段的系数，$T\_1\<\\dots\<T\_m$
为断点（$T\_0=0,T\_{m+1}=T$）。检验原假设：**无断点**（$\\boldsymbol\\beta\_1=\\dots=\\boldsymbol\\beta\_{m+1}$）。

## Chow 检验（已知断点）

若断点 $T\_1$ 已知（如政策实施日），比较**受限模型**（全样本一组系数）与**非受限模型**（两段各自系数）：

$$
F=\\frac{(\\text{RSS}\_R-\\text{RSS}\_1-\\text{RSS}\_2)/k}{(\\text{RSS}\_1+\\text{RSS}\_2)/(T-2k)}\\
\\sim\\ F(k,\\ T-2k) $$

其中 $\\text{RSS}\_R$ 为全样本回归的残差平方和，$\\text{RSS}\_1,\\text{RSS}\_2$
为两段各自的残差平方和，$k$ 为每段参数个数，$T$
为样本数。**拒绝**原假设表示两段系数显著不同。**局限**：必须事先知道断点；若断点是看了数据后选的，检验会过度拒绝。

## 未知断点：sup-F（Quandt-Andrews）

对一切可能的断点位置计算 Chow 的 $F$ 统计量并取**最大值**：

$$
\\text{sup-}F=\\sup\_{\\lambda\\in\[\\lambda\_0,1-\\lambda\_0\]}F(\\lambda),\\qquad
\\lambda=T\_1/T $$

其中 $\\lambda\_0$（常取 0.15）为**修剪比例**——排除两端，避免极端位置的估计不稳。sup-F **不服从**标准 $F$
分布，临界值由 Andrews（1993）给出；也可用 exp-F、ave-F。最大 $F$ 出现的位置就是断点的估计。

## 基于累积残差的检验

| 检验                  | 统计量                | 特点                |
| ------------------- | ------------------ | ----------------- |
| **CUSUM（递归残差）**     | 累积递归残差，检验是否越出边界    | 对**渐变/缓慢**的参数变化敏感 |
| CUSUM of squares    | 累积平方残差             | 方差变化              |
| **MOSUM**           | 滑动窗口残差和            | 对局部突变灵敏           |
| 经验波动过程（Zeileis）     | 一般化的 M-fluctuation | 灵活，可定位            |
| Nyblom / Hansen 稳定性 | 参数随机游走的备择          | 缓变参数              |

CUSUM 的思想：若模型稳定，累积的预测误差像随机游走且不越界；一旦参数变化，累积和会漂离。

## Bai-Perron：多重断点

Bai & Perron（1998，2003）解决**多个未知断点**：

| 步骤       | 内容                                                                                           |
| -------- | -------------------------------------------------------------------------------------------- |
| 1\. 估计   | 给定断点数 $m$，用**动态规划**求使总 RSS 最小的断点集合 $\\hat T\_1,\\dots,\\hat T\_m$（复杂度 $O(T^2)$）              |
| 2\. 检验   | **UDmax / WDmax**：检验"0 个断点 vs 未知个数断点（至多 $M$）"；**sup-$F(l+1\\mid l)$**：检验"$l$ 个 vs $l+1$ 个断点" |
| 3\. 选择个数 | 用 **BIC/LWZ 信息准则**，或序贯 sup-F 检验                                                              |
| 4\. 置信区间 | 断点位置的渐近置信区间                                                                                  |
| 5\. 参数   | 各段系数及其稳健标准误（HAC）                                                                             |

要点：设定**最小段长** $h$（如 $15%T$）与**最大断点数**；误差允许序列相关与异方差（用 HAC 标准误）。

``` mermaid
flowchart TD
    A["序列 与 回归设定"] --> B{"断点位置已知"}
    B -- "是" --> C["Chow 检验"]
    B -- "否 单个" --> D["sup-F Quandt-Andrews CUSUM"]
    B -- "否 多个" --> E["Bai-Perron 动态规划 加 UDmax 加 BIC"]
    C --> F["有断点 则 分段建模 或 加虚拟变量"]
    D --> F
    E --> F
```

图中：根据断点是否已知与个数选择检验。结论：**未知断点必须用 sup-F 这类修正的检验**，不能直接用 Chow。

## 与变点检测算法的区别

| 维度   | 统计检验（Chow/Bai-Perron） | 算法（PELT/BOCPD） |
| ---- | --------------------- | -------------- |
| 目标   | **显著性推断**：有没有断点，置信区间  | **定位**：在哪里分段   |
| 模型   | **回归/参数模型**，明确假设      | 通用代价/概率模型      |
| 输出   | p 值、置信区间、检验统计量        | 变点位置、概率        |
| 序列相关 | 通过 HAC/模型处理           | 视代价而定          |
| 适用   | 计量经济学、政策评估            | 监控、信号处理        |

两者可结合：用算法定位候选，再用检验确认显著性。

## 应用与注意

| 应用               | 说明                                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **政策/事件评估**      | 事件是否引起水平或趋势变化，见 [干预分析与传递函数模型](1412_ML_Tasks_TimeSeries_Classical_InterventionAnalysis.md)                                       |
| **预测前的数据处理**     | 检测到突变后只用最近段训练，或加入断点虚拟变量，见 [趋势估计与去趋势](1389_ML_Tasks_TimeSeries_Data_Detrending.md)                                               |
| **模型稳定性诊断**      | 回归/ARIMA 残差的 CUSUM                                                                                                              |
| **与单位根的混淆**      | 结构突变会使 ADF 检验偏向"有单位根"（Perron 1989）；应使用允许断点的单位根检验（Zivot-Andrews），见 [单位根检验 ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md) |
| **区制转换 vs 结构突变** | 突变是**永久**的，区制转换是**反复**切换，见 [Markov switching 区制转换](1407_ML_Tasks_TimeSeries_Classical_MarkovSwitching.md)                       |

注意事项：

1.  样本不够长或段太短时功效低；
2.  突变发生在样本**末端**时无法检测（需要后续数据），这对**预测**恰好最不利；
3.  对**离群值**敏感（单个离群点可能被当断点），先做稳健处理，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
4.  多重断点的 $p$ 值需考虑多重检验；
5.  断点位置的置信区间**可能很宽**，不要把点估计当真实日期。

## Reference

  - [Chow, Tests of Equality Between Sets of Coefficients in Two Linear
    Regressions (Econometrica, 1960)](https://doi.org/10.2307/1910133)
  - [Andrews, Tests for Parameter Instability and Structural Change With
    Unknown Change Point
    (Econometrica, 1993)](https://doi.org/10.2307/2951764)
  - [Bai & Perron, Estimating and Testing Linear Models with Multiple
    Structural Changes
    (Econometrica, 1998)](https://doi.org/10.2307/2998540)
  - [Bai & Perron, Computation and analysis of multiple structural
    change models (Journal of Applied
    Econometrics, 2003)](https://doi.org/10.1002/jae.659)
  - [Zeileis et al., strucchange: An R Package for Testing for
    Structural Change in Linear Regression Models
    (JSS, 2002)](https://doi.org/10.18637/jss.v007.i02)
