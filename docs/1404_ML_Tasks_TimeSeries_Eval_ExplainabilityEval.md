---
Title | ML Tasks TimeSeries Eval ExplainabilityEval
-- | --
Created @ | `2026-12-04T10:01:05Z`
Updated @| `2026-12-04T10:01:05Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1404)

---
# 可解释性评估

时序模型的解释方法（SHAP、积分梯度、注意力、规则/概念提取，见 [特征归因 IG 与 SHAP 时序](1570_ML_Tasks_TimeSeries_Causal_FeatureAttribution.md)）层出不穷，但**解释本身是否可信**往往没有被检验：热图看起来合理，不等于它反映了模型的真实决策依据。**可解释性评估**提供定量指标：**忠实度（faithfulness）**、**稳定性**、**合理性**、**复杂度**与**对人的有用性**。本文给出评估维度、常用指标、基准做法、与时序特殊性（时间依赖、因果性、基线选择）。

## 评估什么

| 维度 | 问题 | 方法类别 |
| -- | -- | -- |
| **忠实度（Fidelity）** | 解释是否反映模型**真实使用**的信息 | 删除/插入测试、替换测试 |
| **稳定性/鲁棒性** | 相近输入、微小扰动下解释是否稳定 | 解释差异与输入差异之比 |
| **合理性（Plausibility）** | 与领域知识/人的直觉是否一致 | 人工评估、与真值归因对比 |
| **复杂度/简洁性** | 解释是否足够简洁易读 | 稀疏度、熵 |
| **一致性** | 不同方法/不同种子的解释是否一致 | 排序相关 |
| **完备性（Completeness）** | 归因之和是否等于预测差 | 公理检验 |
| **对用户的有用性** | 是否帮助决策、调试 | 用户实验 |

## 忠实度测量：删除与插入

核心思想：**如果归因认为某些时间点/变量重要，把它们"移除"后预测应大幅变化。**

**删除曲线（deletion）**：按归因重要性**从高到低**依次把输入元素置为基线值，观察预测下降：

$$
\text{Del-AUC}=\frac1n\sum_{k=1}^{n}f\bigl(x^{(-k)}\bigr),\quad x^{(-k)}\ \text{为移除前 }k\text{ 个最重要元素后的输入}
$$

其中 $f$ 为模型输出，$x^{(-k)}$ 为把归因最高的前 $k$ 个元素替换为基线的输入。**下降越快（AUC 越小）说明归因越忠实**。**插入曲线（insertion）**则从基线出发，按重要性逐步恢复元素，预测应快速上升（AUC 越大越好）。时序版本常用 **AOPC**（平均扰动后下降）：

$$
\text{AOPC}=\frac1{K+1}\sum_{k=0}^{K}\Bigl[f(x)-f\bigl(x^{(-k)}\bigr)\Bigr]
$$

其中 $K$ 为最大移除个数，AOPC 越大越好。

```mermaid
flowchart LR
    A["输入 x 与 模型 f"] --> B["解释方法 得到 归因"]
    B --> C["按重要性排序 元素"]
    C --> D["逐步替换为基线 删除曲线"]
    C --> E["从基线逐步恢复 插入曲线"]
    D --> F["AUC AOPC 忠实度"]
    E --> F
```

图中：由归因排序驱动的删除/插入测试。结论：这是**不依赖人工标注**的最常用忠实度度量。

### 时序场景的关键细节

| 问题 | 说明 |
| -- | -- |
| **基线（baseline）选择** | 把元素替换成什么？0、均值、前值、插值、季节均值？不同基线结果差异大；零值可能是"分布外"，引起虚假敏感 |
| **分布外（OOD）问题** | 删除后产生不自然的序列，模型行为不可信；可用**条件生成/插补**替换，见 [插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalProtocol.md) |
| **时间依赖** | 相邻点相关，单点删除影响小；应以**片段/窗口**为单位 |
| **因果性** | 预测只能依赖过去，归因应只在输入窗口；不应把"未来"归因 |
| **多变量** | 变量 × 时间两个维度，分别评估 |
| **尺度** | 归因幅度需要归一化后才可比较 |

## 其他指标

| 指标 | 定义 | 解读 |
| -- | -- | -- |
| **稳定性（Lipschitz 估计）** | $\max_{x'\in N(x)}\dfrac{\lVert e(x)-e(x')\rVert}{\lVert x-x'\rVert}$ | 越小越稳 |
| **随机化测试（sanity check）** | 随机化模型参数后，解释应显著变化 | 若不变，说明解释与模型无关（Adebayo 等） |
| **完备性** | $\sum_i e_i=f(x)-f(x_0)$ | IG、SHAP 满足 |
| **与真值归因对比** | 合成数据已知真实重要位置，计算 AUPRC/精确率 | 合成基准（如已知规则生成的序列） |
| **一致性** | 不同种子/方法归因排序的 Spearman 相关 | |
| **稀疏度** | 归因的基尼系数/熵 | 越稀疏越易读（但不一定越忠实） |
| **特征消融一致性（ROAR）** | 删除重要特征**并重新训练**，性能下降 | 避免"不重训导致 OOD"的混淆 |
| **人类研究** | 用户能否据解释预测模型行为/发现错误 | 最终价值 |

合成基准做法：构造序列，使标签由**已知的子序列/变量**决定，则最佳归因应落在这些位置；用 AUROC 衡量归因与真值掩码的吻合。

## 常见陷阱

1. **只看热图好看**：缺少定量检验；
2. **基线不一致**：方法间比较用不同基线；
3. **忽略 OOD**：删除后的输入超出训练分布；
4. **混淆"模型解释"与"数据因果"**：归因解释的是模型而非现实因果，见 [因果推断基础 潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md)；
5. **注意力当解释**：注意力权重不等于重要性，见 [注意力解释的局限](1571_ML_Tasks_TimeSeries_Causal_AttentionExplanation.md)；
6. **未做随机化测试**，对不依赖模型的"边缘检测式"伪解释无察觉；
7. 对高维多变量序列未控制多重比较。

## 实务建议

1. 评估一套解释时**至少报告**：忠实度（删除/插入）、稳定性、随机化测试；
2. 多个基线（零、均值、插值）下重复，看结论是否稳健；
3. 对关键应用做**领域专家评估**；
4. 选择解释方法时与模型类型匹配：树模型用 TreeSHAP，神经网络用 IG/DeepSHAP，见 [SHAP 与时序可解释](1424_ML_Tasks_TimeSeries_ML_SHAP.md)；
5. 把解释评估纳入**模型验收**，解释失败应触发复查。

## Reference

- [Adebayo et al., Sanity Checks for Saliency Maps (NeurIPS 2018, arXiv 1810.03292)](https://arxiv.org/abs/1810.03292)
- [Samek et al., Evaluating the Visualization of What a Deep Neural Network Has Learned (IEEE TNNLS, 2017, arXiv 1509.06321)](https://arxiv.org/abs/1509.06321)
- [Hooker et al., A Benchmark for Interpretability Methods in Deep Neural Networks (NeurIPS 2019, arXiv 1806.10758)](https://arxiv.org/abs/1806.10758)
- [Schlegel et al., Towards a Rigorous Evaluation of XAI Methods on Time Series (ICCV Workshops 2019, arXiv 1909.07082)](https://arxiv.org/abs/1909.07082)
- [Ismail et al., Benchmarking Deep Learning Interpretability in Time Series Predictions (NeurIPS 2020, arXiv 2010.13924)](https://arxiv.org/abs/2010.13924)

