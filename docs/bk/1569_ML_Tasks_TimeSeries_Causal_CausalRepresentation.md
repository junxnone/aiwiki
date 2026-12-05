-----

| Title     | ML Tasks TimeSeries Causal CausalRepresentation        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:16:52Z`                                 |
| Updated @ | `2026-12-05T05:16:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1569) |

-----

# 因果表示与不变性

预测模型常**抓住环境相关的伪相关**（如"医院 A
的设备总伴随某类标签"），换环境就失效。**因果表示学习与不变性**的思路：真正的**因果机制**在不同环境下**保持不变**，而伪相关会变。通过让模型依赖**跨环境稳定的特征**，获得更好的**分布外（OOD）泛化**。这与时序里的**分布漂移**问题直接相关，见
[概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## 不变风险最小化（IRM）

假设有多个环境 $e\\in\\mathcal{E}$（如不同医院、不同时间段、不同站点），希望表示 $\\Phi$
上的**最优分类器在所有环境都相同**：

$$ \\min\_{\\Phi,w}\\ \\sum\_{e\\in\\mathcal{E}}R^e(w\\circ\\Phi)\\ +\\
\\lambda\\sum\_{e}\\bigl|\\nabla\_{w\\mid
w=1.0}R^e(w\\cdot\\Phi)\\bigr|^2 $$

其中：

  - $R^e$：环境 $e$ 的风险（损失）；$\\Phi$：特征表示；$w$：线性分类器（固定哑变量 $w=1.0$）
  - 第二项是 **IRMv1 惩罚**：若在每个环境里，对分类器尺度的梯度都为 0（即 $w=1$ 已是各环境的最优），则表示
    $\\Phi$ 对所有环境"共享同一最优预测器"
  - $\\lambda$：惩罚权重；不变性越强，对环境特有的伪相关越不敏感

## 时序里的环境与方法

| 环境划分  | 例子        | 对应方法                         |
| ----- | --------- | ---------------------------- |
| 时间段   | 不同年份/季节   | 时序域泛化，要求表示跨时间稳定              |
| 个体/站点 | 不同病人、不同设备 | 域泛化（DG）：IRM、GroupDRO、对抗域不变特征 |
| 机制变化  | 不同工况      | 因果发现 + 不变预测（ICP）             |

\*\*不变因果预测（ICP）\*\*的直觉：因果父节点集合 $S^{\*}$ 使得残差分布在各环境一致：

$$ Y^e=\\beta\_{S^{*}}^{\\top}X^e\_{S^{*}}+\\varepsilon^e,\\qquad
\\varepsilon^e\\sim F\_\\varepsilon\\ \\ \\text{对所有环境相同} $$

其中：

  - $X^e\_{S^\*}$：环境 $e$ 下因果父节点；$\\varepsilon^e$：噪声，其分布在各环境不变
  - 若选了非因果特征集，残差分布通常会随环境改变，据此可**检验并筛掉**伪相关特征

## 现状与注意

1.  **环境标签需要提供**：没有环境划分，不变性无从谈起；时序里常按时间切段，但**漂移是连续的**，分段会很粗。
2.  **实证表现不稳定**：一些大规模基准显示，在合理调参下，**ERM（普通经验风险最小化）常与 IRM 等持平**；不应预期总有提升。
3.  需要足够的环境多样性，且环境间因果机制确实不变。
4.  与归一化类方法的关系：RevIN 等**实例归一化**处理水平/尺度漂移，是一种简单的"不变性"工程手段，见
    [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。
5.  因果发现见 [PCMCI](1562_ML_Tasks_TimeSeries_Causal_PCMCI.md)；评估 OOD
    泛化时的留出要**按环境留出**，见 [评估框架
    鲁棒性](1401_ML_Tasks_TimeSeries_Eval_Robustness.md)。

## Reference

  - Arjovsky, Bottou, Gulrajani & Lopez-Paz, *Invariant Risk
    Minimization*, 2019
  - Peters, Bühlmann & Meinshausen, *Causal inference by using invariant
    prediction*, JRSS B, 2016
  - Gulrajani & Lopez-Paz, *In Search of Lost Domain Generalization*,
    ICLR 2021
