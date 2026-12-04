-----

| Title     | ML Tasks TimeSeries ML SHAP                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:14:50Z`                                 |
| Updated @ | `2026-12-04T10:14:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1424) |

-----

# SHAP 与时序可解释

预测模型（尤其 GBDT）在业务中常被追问："这个预测**为什么**是这个值？哪些特征推高/拉低了它？"**SHAP（SHapley
Additive exPlanations）**基于博弈论的 **Shapley
值**，给每个特征分配对**某一次预测**的贡献，满足一组公理（效率性、对称性、可加性、虚拟性），既能做**单点解释**也能汇总成**全局重要性**。它是目前表格化时序预测（滞后/滚动特征
+ GBDT）最常用的解释方法。本文说明原理、TreeSHAP、在时序上的用法与陷阱。对解释质量的评估见
[可解释性评估](1404_ML_Tasks_TimeSeries_Eval_ExplainabilityEval.md)。

## Shapley 值

把模型预测 $f(\\mathbf x)$ 视为"特征联盟"的收益。特征 $j$ 的 Shapley
值是它加入各子集时**边际贡献**的加权平均：

$$ \\phi\_j=\\sum\_{S\\subseteq F\\setminus{j}}\\frac{\\lvert
S\\rvert\!,(\\lvert F\\rvert-\\lvert S\\rvert-1)\!}{\\lvert
F\\rvert\!}\\Bigl\[v\\bigl(S\\cup{j}\\bigr)-v(S)\\Bigr\] $$

其中 $F$ 为全部特征，$v(S)$ 为仅使用特征子集 $S$ 时的期望预测（对其余特征取条件/边际期望）。**可加性（效率性）**：

$$ f(\\mathbf x)=\\phi\_0+\\sum\_{j=1}^{M}\\phi\_j,\\qquad
\\phi\_0=\\mathbb E\[f(\\mathbf X)\] $$

其中 $\\phi\_0$ 为基线（平均预测），各 $\\phi\_j$
之和恰好等于该样本预测与基线的差，因此可画**瀑布图**解释"从平均预测到当前预测，每个特征推了多少"。

## 计算方法

| 方法                      | 适用                         | 复杂度          |
| ----------------------- | -------------------------- | ------------ |
| 精确枚举                    | 特征极少                       | $O(2^M)$     |
| **KernelSHAP**          | 任意模型，加权线性回归近似              | 慢            |
| **TreeSHAP**            | 树模型（GBDT/随机森林），多项式时间**精确** | $O(TLD^2)$，快 |
| DeepSHAP / GradientSHAP | 神经网络近似                     | 中            |
| Sampling / Permutation  | 任意模型蒙特卡洛                   | 中            |

对 GBDT 预测，**TreeSHAP** 几乎是首选：精确、快、支持交互值。

## 时序场景的使用

时序的特征常是**滞后、滚动统计、日历、协变量**，SHAP 可以回答：

| 问题         | 做法                                                                                       |
| ---------- | ---------------------------------------------------------------------------------------- |
| 某次预测由什么推动  | 单样本瀑布图/力图：滞后 7 的销量推高、节假日特征拉低等                                                            |
| 全局重要性      | $\\text{mean}\\lvert\\phi\_j\\rvert$，按特征分组（所有滞后合并、所有日历合并）                                |
| 特征效应形状     | 依赖图（dependence plot）：$\\phi\_j$ 随特征值的变化，看"价格越高贡献越负"                                      |
| 交互         | SHAP 交互值（如促销×节假日）                                                                        |
| **随时间的变化** | 对不同时间段的 SHAP 汇总，看重要性是否漂移，见 [特征选择与滚动重要性](1423_ML_Tasks_TimeSeries_ML_FeatureSelection.md) |
| 异常诊断       | 误差大的样本的 SHAP，找出"被什么误导"                                                                   |
| 监控         | SHAP 分布漂移作为模型输入漂移信号，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)        |

**分组 SHAP**：滞后特征 $y\_{t-1},\\dots,y\_{t-28}$
相关性高，单个特征重要性被分摊；把同类特征**求和**得到组贡献：

$$ \\phi\_{G}=\\sum\_{j\\in G}\\phi\_j $$

其中 $G$ 为一组特征（如"所有滞后值"、"所有滚动均值"、"日历"）。这样"最近历史 vs 日历 vs 价格促销"的相对贡献更直观，也满足
Shapley 的分组可加性。

``` mermaid
flowchart LR
    A["训练好的 GBDT 与 预测样本"] --> B["TreeSHAP 计算 各特征 phi_j"]
    B --> C["单样本 瀑布图"]
    B --> D["全局 mean 绝对 SHAP"]
    B --> E["分组汇总 滞后 日历 价格"]
    B --> F["依赖图 与 交互"]
```

图中：同一组 SHAP 值支持局部、全局、分组与效应形状多种视图。结论：SHAP 是**统一的解释基础设施**。

## 陷阱与局限

| 陷阱           | 说明                                         | 对策                                                                               |
| ------------ | ------------------------------------------ | -------------------------------------------------------------------------------- |
| **相关特征**     | 滞后特征强相关；边际 SHAP 会给**不现实的组合**赋值（OOD），重要性被分摊 | 分组 SHAP；使用**条件**期望版本（路径依赖 TreeSHAP）；去冗余                                          |
| **解释模型而非现实** | SHAP 说明的是**模型**的行为，不是因果                    | 不要据此"干预"特征；因果见 [因果推断基础 潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md) |
| **基线选择**     | 背景数据集（baseline）决定"相对于谁解释"                  | 选代表性的训练分布（如同一时段/同一序列）                                                            |
| **自回归的递推预测** | 多步递推中，滞后特征是**之前的预测值**，SHAP 解释的是链式依赖        | 对直接策略模型解释更清楚，见 [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)             |
| **时间与特征混淆**  | 特征是时间的函数（趋势），SHAP 可能把趋势归因到"时间索引"           | 避免绝对时间特征，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)             |
| **多序列全局模型**  | 不同序列的解释异质                                  | 按序列/分组汇总                                                                         |
| **计算成本**     | 大样本需抽样                                     | 对代表样本计算                                                                          |
| **稳定性**      | 不同模型种子下 SHAP 排序可能不同                        | 多种子平均                                                                            |
| **泄漏的识别**    | 异常大的单一特征 SHAP 常提示泄漏                        | 追溯特征，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)                     |

## 与其他解释方法的关系

| 方法          | 特点                                                                                  |
| ----------- | ----------------------------------------------------------------------------------- |
| 特征重要性（gain） | 全局、偏向高基数，不可解释单点                                                                     |
| **排列重要性**   | 全局、模型无关、受相关性影响                                                                      |
| **SHAP**    | 局部+全局，一致性好，有公理基础                                                                    |
| LIME        | 局部线性近似，不稳定                                                                          |
| **积分梯度**    | 神经网络归因，见 [特征归因 IG 与 SHAP 时序](1570_ML_Tasks_TimeSeries_Causal_FeatureAttribution.md) |
| 部分依赖/ICE    | 单特征效应曲线                                                                             |
| 注意力权重       | **不等于**归因，见 [注意力解释的局限](1571_ML_Tasks_TimeSeries_Causal_AttentionExplanation.md)     |

## 实务建议

1.  报告：**分组全局重要性 + 若干代表性单样本解释 + 关键特征依赖图**；
2.  对重要预测（大额、异常）单独做 SHAP 审阅；
3.  同时报告**稳定性**（多种子/多时段）；
4.  解释可用于**调试**：发现泄漏、冗余、反直觉符号；
5.  与业务共同校验"解释是否合理"。

## Reference

  - [Lundberg & Lee, A Unified Approach to Interpreting Model
    Predictions (NeurIPS 2017,
    arXiv 1705.07874)](https://arxiv.org/abs/1705.07874)
  - [Lundberg et al., From local explanations to global understanding
    with explainable AI for trees (Nature Machine
    Intelligence, 2020)](https://doi.org/10.1038/s42256-019-0138-9)
  - [Shapley, A value for n-person games (Contributions to the Theory of
    Games, 1953)](https://doi.org/10.1515/9781400881970-018)
  - [Aas, Jullum, Løland, Explaining individual predictions when
    features are dependent (Artificial
    Intelligence, 2021)](https://doi.org/10.1016/j.artint.2021.103502)
