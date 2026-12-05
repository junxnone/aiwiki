-----

| Title     | ML Tasks TimeSeries Causal ConceptRule                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:17:15Z`                                 |
| Updated @ | `2026-12-05T05:17:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1573) |

-----

# 概念与规则提取

业务人员更愿意用\*\*"概念"**和**"规则"**思考，而非"第 37 到 45
个时间点"。**概念与规则提取**把时序模型的决策转换成**高层概念\*\*（"上升趋势""周期性强""出现尖峰""波动变大"）与**可读规则**（"IF
近 7 天均值 \> 阈值 AND 周期强度 \< 0.3 THEN 预警"），便于**审计、复核、与专家知识对接**。

## 两条路线

| 路线       | 思路                   | 例子                       |
| -------- | -------------------- | ------------------------ |
| 事后：从黑箱提取 | 用概念或规则**近似**已训练模型的行为 | 概念瓶颈、TCAV、决策树/规则代理       |
| 事前：本身可解释 | 在**概念/规则空间**中建模      | 规则集、决策树、符号回归、信号时序逻辑（STL） |

## 概念特征

先把序列映射到**有语义的概念特征**（概念瓶颈模型的"瓶颈层"）：

$$ c=\\phi(x)\\in\\mathbb{R}^{m},\\qquad \\hat y=g(c);\\qquad
c\_k\\in{\\text{趋势斜率},\\ \\text{周期强度},\\ \\text{尖峰数},\\ \\text{波动率},\\
\\text{自相关},\\ \\text{缺口比例}} $$

其中：

  - $\\phi$：概念提取器（统计量、`catch22/tsfresh` 特征、或网络预测的概念分数）；$c$：概念向量，每一维有明确含义
  - $g$：从概念到预测的**简单模型**（线性、浅树）；因为输入是可读概念，决策依据可直接解读
  - 可以干预某个概念（把"周期强度"置 0）观察预测变化，实现**概念级反事实**

## 规则提取

| 方法                               | 说明                                                                                                |
| -------------------------------- | ------------------------------------------------------------------------------------------------- |
| 决策树/规则集代理                        | 在概念特征上拟合浅树，复制黑箱预测，读取路径                                                                            |
| 规则学习（RIPPER、Bayesian Rule Lists） | 直接学 IF-THEN 规则集                                                                                   |
| Shapelet 规则                      | "若包含形状 $s$ 则属于类 $k$"，见 [Shapelet 学习](1538_ML_Tasks_TimeSeries_Classification_ShapeletLearning.md) |
| 信号时序逻辑（STL）公式                    | 如 "$\\Box\_{\[0,10\]}(x\>3)$"：10 个单位内始终大于 3，形式化且可验证                                               |

规则质量的两个度量：

$$ \\mathrm{Fidelity}=\\frac1N\\sum\_{i}\\mathbb{1}\\bigl\[\\hat
y^{\\text{rule}}\_i=\\hat y^{\\text{model}}*i\\bigr\],\\qquad
\\mathrm{Coverage}=\\frac1N\\sum*{i}\\mathbb{1}\\bigl\[\\text{规则对样本
}i\\text{ 触发}\\bigr\] $$

其中：

  - Fidelity（保真度）：规则输出与**被解释模型输出**一致的比例（不是与真值一致）；Coverage（覆盖率）：规则适用的样本占比
  - 规则越短越易读，但保真度与覆盖率会下降，需要权衡

## 实践建议

1.  概念要**与领域专家共同定义**；纯统计特征（如 catch22）语义较弱。
2.  展示规则时附**支持度与置信度**，并检查规则是否因**数据泄漏或位置**而成立。
3.  与告警结合：规则化解释比 SHAP 更易写入告警文案，见 [异常解释 SHAP
    与规则](1526_ML_Tasks_TimeSeries_Anomaly_Explanation.md)。
4.  与
    [分解式可解释预测](1572_ML_Tasks_TimeSeries_Causal_DecompositionInterpretable.md)
    互补：分解给出成分，规则给出决策条件；特征基础见 [tsfresh 与 catch22
    特征](1263_ML_Tasks_TimeSeries_ML_TsfreshCatch22.md)。

## Reference

  - Koh et al., *Concept Bottleneck Models*, ICML 2020
  - Kim et al., *Interpretability Beyond Feature Attribution:
    Quantitative Testing with Concept Activation Vectors (TCAV)*, ICML
    2018
  - Bartocci et al., *Specification-based monitoring of cyber-physical
    systems: a survey on theory, tools and applications*, 2018
  - Lubba et al., *catch22: CAnonical Time-series CHaracteristics*, Data
    Mining and Knowledge Discovery, 2019
