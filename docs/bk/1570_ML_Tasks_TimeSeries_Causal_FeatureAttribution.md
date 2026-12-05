-----

| Title     | ML Tasks TimeSeries Causal FeatureAttribution          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:16:58Z`                                 |
| Updated @ | `2026-12-05T05:16:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1570) |

-----

# 特征归因 IG 与 SHAP 时序

**特征归因**回答"预测的结果由哪些输入贡献"。对时序**预测**模型，输入是 $L$ 个时间点 × $C$ 个变量，输出是未来 $H$
步；归因就要问：**哪些历史时间点、哪些变量**对某个未来步的预测最重要？常用方法是\*\*积分梯度（IG）\*\*与
**SHAP**。分类视角见 [SHAP
分类解释](1544_ML_Tasks_TimeSeries_Classification_SHAPClassification.md)，异常检测视角见
[变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)。

## 归因对象

| 维度      | 归因的单位  | 回答的问题              |
| ------- | ------ | ------------------ |
| 时间      | 每个回看时刻 | "预测主要依赖最近几步还是一周前？" |
| 变量      | 每个输入变量 | "哪个协变量最重要？"        |
| 时间 × 变量 | 热力图    | 两者联合               |
| 未来步     | 每个预测步  | 不同预测步依赖不同的历史       |

## 积分梯度

对预测的某个标量输出 $F$（如第 $h$ 步的预测），沿基线到输入的直线积分梯度：

$$
\\mathrm{IG}*{t,c}(x)=\\bigl(x*{t,c}-x'*{t,c}\\bigr)\\int\_0^1\\frac{\\partial
F\\bigl(x'+\\alpha(x-x')\\bigr)}{\\partial x*{t,c}},d\\alpha,\\qquad
\\sum\_{t,c}\\mathrm{IG}\_{t,c}=F(x)-F(x') $$

其中：

  - $x'$：基线序列（如全零、窗口均值或训练集均值）；$x\_{t,c}$：时刻 $t$、变量 $c$ 的输入
  - 积分实际用 Riemann 和近似（通常 20 到 300 步）；满足**完备性**：归因之和等于预测差
  - 基线很关键：对**已标准化**的序列，零基线即"平均水平"，合理；对未标准化的则不然

## SHAP 在时序预测中的用法

| 做法                            | 说明                                                             |
| ----------------------------- | -------------------------------------------------------------- |
| 对手工特征（滞后、滚动统计、日历）做 TreeSHAP   | 精确、快，常用于 GBDT 预测，见 [SHAP](1424_ML_Tasks_TimeSeries_ML_SHAP.md) |
| 对原始窗口分段后做 KernelSHAP/DeepSHAP | 把窗口切成若干段，每段一个"特征"                                              |
| 时序专用方法（如 WinTSR、TimeSHAP）     | 考虑时间依赖的扰动与窗口选择                                                 |

## 评估与风险

1.  **相邻时间点强相关**：逐点归因噪声大，应**按时间段聚合**；用扰动（遮挡）替代时要避免产生不现实的序列。
2.  **忠实性检验**：删除/插入测试——依归因顺序屏蔽输入，看预测变化，见
    [变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)。
3.  **模型本身的问题**：如果模型靠**位置/日历**记忆，归因会指向这些特征，反映模型而非世界，见
    [注意力解释的局限](1571_ML_Tasks_TimeSeries_Causal_AttentionExplanation.md)。
4.  **与因果无关**：高归因≠因果；因果问题见
    [干预效应与反事实预测](1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual.md)。
5.  可解释性评估框架见
    [可解释性评估](1404_ML_Tasks_TimeSeries_Eval_ExplainabilityEval.md)；分解式的"内在可解释"模型见
    [分解式可解释预测](1572_ML_Tasks_TimeSeries_Causal_DecompositionInterpretable.md)。

## Reference

  - Sundararajan, Taly & Yan, *Axiomatic Attribution for Deep Networks*,
    ICML 2017
  - Lundberg & Lee, *A Unified Approach to Interpreting Model
    Predictions*, NeurIPS 2017
  - Bento et al., *TimeSHAP: Explaining Recurrent Models through
    Sequence Perturbations*, KDD 2021
  - Liu et al., *Explaining Time Series via Contrastive and Locally
    Sparse Perturbations*, ICLR 2024
