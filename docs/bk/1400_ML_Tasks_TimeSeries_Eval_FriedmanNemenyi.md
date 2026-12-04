-----

| Title     | ML Tasks TimeSeries Eval FriedmanNemenyi               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:00:44Z`                                 |
| Updated @ | `2026-12-04T10:00:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1400) |

-----

# Friedman Nemenyi 与 CD 图

在**多个数据集**上比较**多个模型**时，不能只比平均误差：不同数据集误差量纲不同，且少数数据集会主导平均。标准做法是用**排名**：每个数据集上对模型排名，比较**平均排名**，并用
**Friedman 检验**判断"是否存在差异"、**Nemenyi 事后检验**判断"哪些模型两两有差异"，最后用\*\*临界差异图（CD
图）\*\*可视化。该方法由 Demšar（2006）推荐，已成为时序分类（UCR/UEA）、预测基准的标准报告方式。相关见
[基线对比与显著性检验
Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## 为什么用排名与非参数检验

| 问题              | 解决                 |
| --------------- | ------------------ |
| 不同数据集误差尺度不同     | 排名消除量纲             |
| 误差分布非正态、少数异常数据集 | 非参数，对异常值稳健         |
| 数据集数量有限（几十个）    | Friedman 的无分布假设更合适 |
| 数据集彼此独立         | 每个数据集作为一个"区组"      |

前提：数据集**独立**（同一来源的多个相似数据集会夸大显著性）；每个模型在每个数据集上有**同一评估协议**的结果。

## Friedman 检验

设 $k$ 个模型，$N$ 个数据集。在每个数据集上按性能给模型排名（最好为
1，并列取平均秩），$R\_j=\\frac1N\\sum\_{i}r\_{ij}$ 为模型 $j$
的平均排名。原假设：**所有模型等价**（平均排名应都等于 $(k+1)/2$）。统计量：

$$
\\chi\_F^{2}=\\frac{12N}{k(k+1)}\\Bigl\[\\sum\_{j=1}^{k}R\_j^{2}-\\frac{k(k+1)^{2}}{4}\\Bigr\]
$$

其中 $R\_j$ 为模型 $j$ 的平均排名；在原假设下 $\\chi\_F^2$ 近似服从自由度 $k-1$ 的卡方分布。更常用的
**Iman-Davenport 修正**：

$$ F\_F=\\frac{(N-1)\\chi\_F^{2}}{N(k-1)-\\chi\_F^{2}}\\ \\sim\\
F\\bigl(k-1,\\ (k-1)(N-1)\\bigr) $$

其中 $F\_F$ 比原统计量更保守、更准确。拒绝原假设后，才进行事后比较。

## Nemenyi 事后检验与 CD

当 Friedman 拒绝，用 **Nemenyi 检验**比较所有模型对：若两个模型平均排名之差超过**临界差异（CD）**，则认为差异显著：

$$ \\text{CD}=q\_\\alpha\\sqrt{\\frac{k(k+1)}{6N}} $$

其中 $q\_\\alpha$ 为 Studentized range 统计量的临界值除以 $\\sqrt2$（随 $k$ 与显著水平
$\\alpha$ 变化，Demšar 给出了表），$k$ 为模型数，$N$ 为数据集数。**CD 越小，区分能力越强**：增加数据集数 $N$
使 CD 缩小。

``` mermaid
flowchart LR
    A["各数据集 各模型 性能"] --> B["逐数据集排名"]
    B --> C["平均排名 R_j"]
    C --> D["Friedman 检验 存在差异吗"]
    D -- "是" --> E["Nemenyi 或 Holm 事后检验"]
    E --> F["CD 图 平均排名轴 未显著差异的模型用横线连接"]
```

图中：从性能到排名，再到检验与 CD 图。结论：CD 图中**用横线连接的模型组之间没有显著差异**。

### 读 CD 图

CD 图是一条水平的平均排名轴（左边最好），每个模型一个刻度，旁边标注名称；**CD
线段**示意临界差异长度；一条粗横线连接的一组模型意味着它们**两两平均排名之差小于
CD，无显著差异**。例：若 A、B、C 被一条线连接而 D 在线外，则 A/B/C 之间无法区分，但 D 显著劣于它们（或优于，视位置）。

## 更强的事后方法

Nemenyi 较**保守**（所有成对比较都校正）。其他选择：

| 方法                                             | 说明                                         |
| ---------------------------------------------- | ------------------------------------------ |
| **与对照模型比较**（Bonferroni-Dunn）                   | 只比较"各模型 vs 一个对照"，功效更高；CD 更小                |
| **Holm / Hochberg / Finner**                   | 逐步法，比 Bonferroni 更有力                       |
| **Wilcoxon 符号秩检验 + Holm 校正**                   | 成对、利用差值大小（比纯排名信息多），Benavoli 等建议用于成对比较      |
| **贝叶斯方法（Bayesian signed-rank / hierarchical）** | 给出"模型 A 更好的概率"与"实用等价区间"（ROPE），避免对 p 值的二元解读 |
| **Wilcoxon-Holm 版 CD 图**（`autorank`、`aeon` 绘图） | 近年分类基准 CD 图常用，更有力                          |

注意：Benavoli 等指出 Friedman + Nemenyi
的结论会**依赖于被比较的模型集合**（加入/删除一个模型可能改变两个其他模型的结论）；成对检验
+ 校正更稳定。

## 使用要点

1.  **数据集要多**：通常至少 10 个，最好 20\~100，$N$ 太小 CD 过大，无法区分；
2.  **数据集要多样且独立**：避免来源高度重复；
3.  **同一协议**：数据划分、预处理、调参预算一致，见 [UCR UEA 评估协议与 CD
    图](1531_ML_Tasks_TimeSeries_Classification_EvalProtocol.md)、[消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
4.  **指标选择**：预测用 MASE/WQL，分类用准确率/宏 F1；平局取平均秩；
5.  **报告平均排名与平均指标两者**：排名忽略差距大小；
6.  **多次重采样/种子**：每个数据集内先对多次运行取均值，再排名；
7.  配合**单数据集的 DM/MCS 检验**：Friedman 解决"跨数据集"，DM/MCS 解决"单序列/单数据集"，见 [模型置信集
    MCS](1399_ML_Tasks_TimeSeries_Eval_ModelConfidenceSet.md)；
8.  不要对每个数据集的结果做"多数投票式"结论，而要看总体检验。

## 示例（数值说明）

$k=5$ 个模型、$N=30$ 个数据集，$\\alpha=0.05$ 时 $q\_{0.05}\\approx2.728$，则

$$
\\text{CD}=2.728\\sqrt{\\frac{5\\times6}{6\\times30}}=2.728\\times0.408\\approx1.11
$$

含义：两个模型平均排名之差需超过约 1.11 才被认为显著不同。若模型 A、B 的平均排名分别为 1.8、3.2，差 1.4 \>
1.11，显著；若 B、C 为 3.2、3.9，差 0.7，无显著差异。

## 局限

  - 排名忽略差异大小（0.1% 与 10% 的差距同样是一个名次）；
  - 对模型集合敏感（Nemenyi）；
  - 假设数据集独立、可交换；
  - 低功效（数据集少时）；
  - 不适用于单个数据集上的序列相关误差，需使用时序方法。

## Reference

  - [Demšar, Statistical Comparisons of Classifiers over Multiple Data
    Sets (JMLR, 2006)](https://jmlr.org/papers/v7/demsar06a.html)
  - [García & Herrera, An Extension on "Statistical Comparisons of
    Classifiers over Multiple Data Sets" for all Pairwise Comparisons
    (JMLR, 2008)](https://jmlr.org/papers/v9/garcia08a.html)
  - [Benavoli, Corani, Mangili, Should We Really Use Post-Hoc Tests
    Based on Mean-Ranks?
    (JMLR, 2016)](https://jmlr.org/papers/v17/benavoli16a.html)
  - [Ismail Fawaz et al., Deep learning for time series classification:
    a review (DMKD, 2019,
    arXiv 1809.04356)](https://arxiv.org/abs/1809.04356)
