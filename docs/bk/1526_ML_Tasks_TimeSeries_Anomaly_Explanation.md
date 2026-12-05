-----

| Title     | ML Tasks TimeSeries Anomaly Explanation                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:04:08Z`                                 |
| Updated @ | `2026-12-05T05:04:08Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1526) |

-----

# 异常解释 SHAP 与规则

告警的价值取决于**可行动性**：运维人员需要知道**为什么**判定异常、**偏离了什么**。**异常解释**把检测器的黑箱得分转成人能理解的形式——**特征贡献**（SHAP）、**规则**（"CPU\>90%
且 错误率\>5%"）、**反事实**（"若延迟低于 200ms 则正常"）。归因的基础方法见
[变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)，本文重点是
SHAP 与规则化。

## SHAP

SHAP 用 Shapley 值把得分分摊到每个特征：

$$ \\phi\_i=\\sum\_{S\\subseteq
F\\setminus{i}}\\frac{|S|\!,(|F|-|S|-1)\!}{|F|\!}\\Bigl\[v(S\\cup{i})-v(S)\\Bigr\]
$$

其中：

  - $F$：全部特征集合；$S$：不含特征 $i$ 的子集；$v(S)$：只让 $S$ 中特征"在场"时模型的输出（其余用背景值替代）
  - $\\phi\_i$：特征 $i$ 的 Shapley
    值，满足**可加性**：$\\sum\_i\\phi\_i=f(x)-\\mathbb{E}\[f\]$
  - 对树模型有精确快速的 TreeSHAP；深度模型用近似（KernelSHAP/DeepSHAP），详见 [SHAP
    解释](1424_ML_Tasks_TimeSeries_ML_SHAP.md)

## 规则化解释

| 方法              | 做法                          | 优点      |
| --------------- | --------------------------- | ------- |
| 决策树代理           | 用浅层决策树拟合检测器输出，读取路径作为规则      | 直观，可审计  |
| 规则挖掘（如 Anchors） | 找到一组条件，在满足时检测器输出稳定          | 局部、高精度  |
| 反事实解释           | 找到使样本变"正常"的最小修改             | 给出可行动方向 |
| 模板文本            | 把统计量写成句子（"较过去一周同时刻高出 4.2σ"） | 一线人员易读  |

## 时序特有的问题

1.  **特征选择**：时序特征（滞后、滚动统计、周期偏差）要有业务含义，才能让解释可读；见
    [滞后/滚动/日历/傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)。
2.  **相关性**：变量强相关时 SHAP 的"背景替换"会产生不现实的样本，需要条件分布采样或按组解释。
3.  **保真度**：解释必须**忠实于模型**，可用删除/插入测试评估，见
    [变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)。
4.  **告警文案**：把解释嵌入告警，结合
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。

## Reference

  - Lundberg & Lee, *A Unified Approach to Interpreting Model
    Predictions*, NeurIPS 2017
  - Ribeiro, Singh & Guestrin, *Anchors: High-Precision Model-Agnostic
    Explanations*, AAAI 2018
  - Wachter, Mittelstadt & Russell, *Counterfactual Explanations without
    Opening the Black Box*, Harvard Journal of Law & Technology, 2018
