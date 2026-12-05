-----

| Title     | ML Tasks TimeSeries Classification Counterfactual      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:08:55Z`                                 |
| Updated @ | `2026-12-05T05:08:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1545) |

-----

# 反事实解释

**反事实解释**回答："**要让这条序列被分类为另一个类别，最少需要怎样修改？**"相比"哪些位置重要"的归因，它直接给出**可行动的方向**：例如"若这段心电的
ST
段抬高幅度减小一点，模型就会判为正常"。对时序，反事实需要满足：**最小修改、接近真实分布、结果真的变类**，并且要保持**时间结构的合理性**。

## 优化形式

给定样本 $x$、分类器 $f$、目标类 $t$，寻找反事实 $x'$：

$$ x'=\\arg\\min\_{x'}\\ \\
\\lambda,\\mathcal{L}\_{\\text{pred}}\\bigl(f(x'),t\\bigr)+\\mathcal{D}(x,x')+\\beta,\\mathcal{R}(x')
$$

其中：

  - $\\mathcal{L}\_{\\text{pred}}$：让 $f(x')$ 趋向目标类 $t$ 的损失（如目标类的负对数概率）
  - $\\mathcal{D}(x,x')$：与原样本的距离，如 $\\ell\_1$ 或 DTW 距离，鼓励**稀疏/最小修改**
  - $\\mathcal{R}(x')$：合理性正则（如接近目标类的真实样本、平滑性、在数据流形上）；$\\lambda,\\beta$：权重

## 代表方法

| 方法           | 思路                               | 特点                                                                                  |
| ------------ | -------------------------------- | ----------------------------------------------------------------------------------- |
| Native-Guide | 找到目标类的**最近未标注邻居**，沿它把原序列"拉向"该邻居  | 简单、合理（用真实样本做引导）                                                                     |
| CoMTE        | 针对多变量，**替换尽可能少的变量**为目标类相似样本的对应变量 | 变量级，易解释                                                                             |
| 梯度优化         | 对 $x'$ 做梯度下降                     | 灵活，可能产生不真实的"对抗样本"                                                                   |
| 生成模型（VAE/扩散） | 在潜空间中移动再解码                       | 更合理，成本高，见 [条件生成与情景模拟](1486_ML_Tasks_TimeSeries_Generative_ConditionalGeneration.md) |

## 评价指标

| 指标  | 含义                           |
| --- | ---------------------------- |
| 有效性 | 反事实被分类为目标类的比例                |
| 近邻性 | $x'$ 与 $x$ 的距离（越小越好）         |
| 稀疏性 | 被修改的点/变量比例                   |
| 合理性 | 是否落在数据分布内（如离群分数、与真实目标类样本的距离） |
| 多样性 | 一次给出多个不同的反事实                 |

## 注意

1.  反事实**不等于因果**：它说明的是**模型**的决策边界，而不是真实世界的干预效果，见
    [干预效应与反事实预测](1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual.md)。
2.  修改后要保持物理/生理合理（如心率范围、信号连续性），必要时由领域专家审查。
3.  单纯梯度生成的反事实可能只是**对抗扰动**，务必用合理性指标检验。
4.  与归因互补：先用 [CAM](1543_ML_Tasks_TimeSeries_Classification_CAM.md) 或
    [SHAP](1544_ML_Tasks_TimeSeries_Classification_SHAPClassification.md)
    找位置，再用反事实给出"怎么改"。

## Reference

  - Delaney, Greene & Keane, *Instance-based Counterfactual Explanations
    for Time Series Classification*, ICCBR 2021
  - Ates et al., *Counterfactual Explanations for Multivariate Time
    Series*, ICAPAI 2021
  - Wachter, Mittelstadt & Russell, *Counterfactual Explanations without
    Opening the Black Box*, Harvard Journal of Law & Technology, 2018
