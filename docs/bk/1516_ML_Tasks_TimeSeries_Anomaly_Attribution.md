-----

| Title     | ML Tasks TimeSeries Anomaly Attribution                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:00:51Z`                                 |
| Updated @ | `2026-12-05T05:00:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1516) |

-----

# 变量级归因

**变量级归因**回答："**检测器给这段时间打了高异常分，是哪些变量、哪些时间点的哪些值导致的？**"它面向**模型解释**：把一个异常分数分解为各输入变量/时间点的贡献，帮助人判断告警是否可信。与
[多变量异常的变量定位](1513_ML_Tasks_TimeSeries_Anomaly_VariableLocalization.md)（侧重**系统层面的故障定位**）不同，归因侧重**忠实地解释所用模型的决策**。

## 梯度类方法

对异常分数 $S(x)$，\*\*积分梯度（Integrated Gradients，IG）\*\*相对基线 $x'$ 定义每个输入的归因：

$$ \\mathrm{IG}\_i(x)=(x\_i-x'*i)\\int*{0}^{1}\\frac{\\partial
S\\bigl(x'+\\alpha(x-x')\\bigr)}{\\partial x\_i},d\\alpha $$

其中：

  - $S(\\cdot)$：异常得分函数（如重构误差）；$x$：被解释的窗口；$x'$：基线（如正常期均值或全零）
  - $x\_i$：窗口里第 $i$ 个输入元素（某变量在某时间点）；$\\alpha$：从基线到输入的插值系数
  - 满足**完备性**：$\\sum\_i\\mathrm{IG}\_i(x)=S(x)-S(x')$，即归因之和等于得分差

## 其他方法

| 方法        | 原理            | 说明                                                                              |
| --------- | ------------- | ------------------------------------------------------------------------------- |
| SHAP / 扰动 | 把变量置为基线，看得分下降 | 通用，成本高，见 [异常解释 SHAP 与规则](1526_ML_Tasks_TimeSeries_Anomaly_Explanation.md)       |
| 重构贡献      | 各变量重构误差占比     | 简单，受变量相关影响                                                                      |
| 注意力权重     | 取注意力作解释       | **不一定忠实**，见 [注意力解释的局限](1571_ML_Tasks_TimeSeries_Causal_AttentionExplanation.md) |
| 反事实       | 找最小修改使其"变正常"  | 直观，需要优化                                                                         |

## 评估归因

没有真值时可以用**删除测试（Deletion）**：按归因从大到小依次把元素置为基线，观察异常分下降的速度：

$$
\\mathrm{DelAUC}=\\frac1n\\sum\_{k=1}^{n}S\\bigl(x\_{\\setminus\\text{top-}k}\\bigr)
$$

其中：

  - $x\_{\\setminus\\text{top-}k}$：把归因最高的 $k$ 个元素替换为基线后的输入；$n$：元素总数
  - DelAUC **越小越好**：说明归因最高的元素确实是决定异常分的关键

## 使用建议

1.  基线的选择影响很大，用"正常期统计量"通常比全零合理。
2.  时序里相邻点高度相关，**单点归因噪声大**，宜按时间段或变量聚合。
3.  归因 ≠ 因果：高归因变量可能只是被传播影响的变量，见
    [因果异常传播](1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation.md)。
4.  通用方法参见 [SHAP 解释](1424_ML_Tasks_TimeSeries_ML_SHAP.md)、[特征归因 IG 与
    SHAP 时序](1570_ML_Tasks_TimeSeries_Causal_FeatureAttribution.md)。

## Reference

  - Sundararajan, Taly & Yan, *Axiomatic Attribution for Deep Networks
    (Integrated Gradients)*, ICML 2017
  - Lundberg & Lee, *A Unified Approach to Interpreting Model
    Predictions (SHAP)*, NeurIPS 2017
  - Petsiuk et al., *RISE: Randomized Input Sampling for Explanation of
    Black-box Models*, BMVC 2018（删除/插入指标）
