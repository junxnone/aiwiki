-----

| Title     | ML Tasks TimeSeries Causal TimeVaryingTreatment        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:16:47Z`                                 |
| Updated @ | `2026-12-05T05:16:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1568) |

-----

# 时变处理效应

很多干预是**随时间反复发生**的：每天是否打折、每周是否调整剂量、每月是否做设备维护。**时变处理（time-varying
treatment）**下，当前处理既受**过去结果**影响，又会影响**未来结果**——于是出现**时变混淆**：某个变量既是**过去处理的结果**，又是**未来处理的原因**。普通回归（直接对该变量调整）会**阻断部分因果路径并引入偏差**，需要
**g 方法**（g-formula、边际结构模型 MSM、g-估计）。

## 问题结构

``` mermaid
flowchart LR
    A0["处理 A0"] --> L1["协变量 L1 如库存 销量"]
    L1 --> A1["处理 A1"]
    A0 --> Y["结果 Y"]
    A1 --> Y
    L1 --> Y
    U["未观测"] --> L1
    U --> Y
```

图中：$L\_1$ 受前一期处理 $A\_0$ 影响，同时又影响下一期处理 $A\_1$ 和最终结果 $Y$。结论：若在回归中调整
$L\_1$，会切断 $A\_0\\to L\_1\\to Y$ 的中介路径；若不调整，又存在 $L\_1\\to A\_1,Y$
的混淆，因此需要专门方法。

## 边际结构模型与逆概率加权

MSM 估计"**一直处理**"与"**一直不处理**"的结果差，用**稳定化逆概率权重**调整时变混淆：

$$ sw\_i=\\prod\_{t=0}^{K}\\frac{P\\bigl(A\_t=a\_{it}\\mid \\bar
A\_{t-1}=\\bar a\_{i,t-1}\\bigr)}{P\\bigl(A\_t=a\_{it}\\mid \\bar
A\_{t-1}=\\bar a\_{i,t-1},\\ \\bar L\_t=\\bar l\_{it}\\bigr)},\\qquad
\\mathbb{E}\\bigl\[Y^{\\bar
a}\\bigr\]=\\beta\_0+\\beta\_1,\\mathrm{cum}(\\bar a) $$

其中：

  - $\\bar A\_{t-1}$：到 $t-1$ 的处理历史；$\\bar L\_t$：到 $t$ 的协变量历史；$K$：总期数
  - 分母是**给定协变量历史**的处理概率（倾向得分），分子是仅给定处理历史的概率；比值用来"重加权"使处理与协变量在加权样本中**独立**
  - $\\mathrm{cum}(\\bar a)$：累计处理量；权重过大时方差爆炸，需截断

## 方法对比

| 方法           | 思路                              | 备注            |
| ------------ | ------------------------------- | ------------- |
| g-formula    | 对协变量动态与结果建模，**模拟**不同处理策略下的结果    | 模型依赖强，可评估动态策略 |
| MSM + IPW    | 重加权构造伪总体                        | 倾向模型正确性关键     |
| g-估计（结构嵌套模型） | 估计各期处理的**瞬时效应**                 | 可处理效应修饰       |
| 深度方法         | CRN、Causal Transformer 等，学习平衡表示 | 面向个体、多步反事实预测  |

## 实践要点

1.  **识别条件**：序贯可忽略性（给定历史无未观测混淆）、重叠（每个历史下各处理都有概率 \> 0）、一致性。
2.  **重叠不足**是常见问题：某些历史下总是处理，则无法估计；检查权重分布与截断。
3.  与单次干预相比，评估要**区分策略**：静态（总是/从不）与动态（"若库存低则促销"）策略，见
    [干预效应与反事实预测](1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual.md)。
4.  结果序列的建模可与 [状态空间模型](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)
    结合；交错采用（不同单元不同时点开始）见
    [合成控制进阶](1567_ML_Tasks_TimeSeries_Causal_SyntheticControl.md)、[DiD](1414_ML_Tasks_TimeSeries_Classical_DiffInDiff.md)。

## Reference

  - Robins, Hernán & Brumback, *Marginal Structural Models and Causal
    Inference in Epidemiology*, Epidemiology, 2000
  - Robins, *A new approach to causal inference in mortality studies
    with a sustained exposure period*, Mathematical Modelling, 1986
  - Melnychuk, Frauen & Feuerriegel, *Causal Transformer for Estimating
    Counterfactual Outcomes*, ICML 2022
  - Bica et al., *Estimating Counterfactual Treatment Outcomes over Time
    Through Adversarially Balanced Representations*, ICLR 2020
