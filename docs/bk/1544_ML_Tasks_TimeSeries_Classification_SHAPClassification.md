-----

| Title     | ML Tasks TimeSeries Classification SHAPClassification  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:08:49Z`                                 |
| Updated @ | `2026-12-05T05:08:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1544) |

-----

# SHAP 分类解释

**SHAP** 基于博弈论的 Shapley
值，把一个分类器对某样本的输出，**分摊**到各个输入特征上，是最通用的**模型无关**解释方法。用于时序分类时，"特征"可以是**时间点、时间段、变量、或手工特征**（如统计量、频域特征），选择不同粒度会得到不同解释。公式与性质见
[异常解释 SHAP
与规则](1526_ML_Tasks_TimeSeries_Anomaly_Explanation.md)，本文关注**时序分类**的具体用法。

## 选择"特征"的粒度

| 粒度          | 做法                    | 优缺点                                                             |
| ----------- | --------------------- | --------------------------------------------------------------- |
| 逐点          | 每个时间点一个特征             | 细，但高维、相邻点强相关，解释噪声大                                              |
| 分段（segment） | 把序列切成若干段，每段一个"特征"     | 稳定、易读，推荐                                                        |
| 逐变量         | 每个变量一个特征（多变量）         | 回答"哪个传感器重要"                                                     |
| 手工特征        | 先提取统计/频域特征，再对特征做 SHAP | 与领域语义对齐，树模型时可精确计算，见 [SHAP](1424_ML_Tasks_TimeSeries_ML_SHAP.md) |

## 基线与"关闭特征"

SHAP 需要定义"某特征不在场"的含义，即**背景/基线**：

$$ v(S)=\\mathbb{E}*{x*{\\bar
S}\\sim\\mathcal{B}}\\Bigl\[f\\bigl(x\_S,\\ x\_{\\bar
S}\\bigr)\\Bigr\],\\qquad
\\sum\_{i}\\phi\_i=f(x)-\\mathbb{E}\_{\\mathcal{B}}\[f\] $$

其中：

  - $S$：保留真实值的特征子集；$\\bar S$：被"关闭"的特征，其值从背景分布 $\\mathcal{B}$ 中采样替换
  - $v(S)$：只保留 $S$ 时的期望输出；$\\phi\_i$：特征 $i$ 的 Shapley 值，满足可加性
  - 时序里常用的背景：**同类训练样本均值、训练集全体均值、线性插值、全零**；选择会明显影响解释，要说明并做敏感性测试

## 实践要点

1.  **相关性问题**：独立替换会产生不真实的序列（如打断周期性）；用分段并选择**条件合理的背景**，或在手工特征上做 SHAP。
2.  **计算成本**：深度模型用 DeepSHAP/GradientSHAP 近似；KernelSHAP
    的采样次数随特征数增长，分段能显著降低。
3.  **验证**：用删除/插入测试检验解释是否忠实，见
    [变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)。
4.  **与 CAM 对比**：CAM 便宜但限定结构；SHAP 通用但昂贵，见 [CAM
    与关键子序列](1543_ML_Tasks_TimeSeries_Classification_CAM.md)。
5.  面向业务的解释要给出\*\*"这一类的典型形状 vs 当前样本"\*\*的对照，必要时配
    [反事实解释](1545_ML_Tasks_TimeSeries_Classification_Counterfactual.md)。

## Reference

  - Lundberg & Lee, *A Unified Approach to Interpreting Model
    Predictions*, NeurIPS 2017
  - Schlegel, Arnout, El-Assady, Oelke & Keim, *Towards a Rigorous
    Evaluation of XAI Methods on Time Series*, ICCV Workshops 2019
  - Lundberg et al., *From local explanations to global understanding
    with explainable AI for trees*, Nature Machine Intelligence, 2020
