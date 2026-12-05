-----

| Title     | ML Tasks TimeSeries Classification UCRUEAProtocol      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:06:11Z`                                 |
| Updated @ | `2026-12-05T05:06:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1531) |

-----

# UCR UEA 评估协议与 CD 图

**UCR**（单变量，128 个数据集）与 **UEA**（多变量，30
个数据集）是时序分类的标准档案。**评估协议**决定了不同论文的结果能否比较：**固定的训练/测试划分**、**多次重采样**、以及**如何汇总多个数据集上的结果**。汇总与显著性检验常用**平均排名**与**临界差图（Critical
Difference diagram，CD 图）**。数据集介绍见 [UCR 与 UEA
分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)。

## 协议要点

| 项目  | 做法                                 | 原因                |
| --- | ---------------------------------- | ----------------- |
| 划分  | 使用档案**提供的默认划分**；另做 30 次重采样（保持类别比例） | 默认划分可能偏乐观，多次重采样更稳 |
| 超参数 | 只在**训练集**内交叉验证选择                   | 不得用测试集调参          |
| 指标  | 准确率为主，辅以 F1、AUROC、对数损失             | 类别不平衡时单看准确率不够     |
| 归一化 | 档案多数已 z-normalize；多变量需统一处理         | 避免预处理差异导致不公平      |
| 报告  | 每个数据集的结果 + 平均排名 + 显著性检验            | 可复现               |

## 平均排名与 Friedman 检验

对 $N$ 个数据集、$k$ 个分类器，令 $R\_{ij}$ 为分类器 $j$ 在数据集 $i$ 上的排名，平均排名与 Friedman
统计量为：

$$ \\bar R\_j=\\frac1N\\sum\_{i=1}^{N}R\_{ij},\\qquad
\\chi\_F^2=\\frac{12N}{k(k+1)}\\Bigl\[\\sum\_{j=1}^{k}\\bar
R\_j^{,2}-\\frac{k(k+1)^2}{4}\\Bigr\] $$

其中：

  - $\\bar R\_j$：分类器 $j$ 的平均排名，越小越好；并列时取平均名次
  - $\\chi\_F^2$：近似服从自由度 $k-1$ 的卡方分布，用于检验"所有分类器等价"的原假设
  - 拒绝原假设后，再做**事后检验**（如 Nemenyi 或带 Holm 校正的 Wilcoxon
    配对检验）找出哪些分类器之间存在显著差异

## CD 图

CD 图把分类器按平均排名排列在数轴上，**用粗线连接**那些"差异不显著"的分类器；Nemenyi 的临界差为：

$$ \\mathrm{CD}=q\_\\alpha\\sqrt{\\frac{k(k+1)}{6N}} $$

其中：

  - $q\_\\alpha$：Studentized range 分位数（取决于 $k$ 与显著性水平
    $\\alpha$）；两分类器平均排名之差小于 CD 则视为无显著差异
  - 近年更推荐使用**Wilcoxon-Holm**检验替代 Nemenyi，因为前者对成对比较更有功效；见 [Friedman
    Nemenyi 与 CD 图](1400_ML_Tasks_TimeSeries_Eval_FriedmanNemenyi.md)

## 实践建议

1.  报告**均值 ± 标准差**与多种子结果，见
    [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)。
2.  数据集数量少（$N\<10$）时显著性检验功效很低，不要过度解读。
3.  不要只报告在某些数据集上"赢"的子集。
4.  评估预训练表示请用
    [线性探测](1482_ML_Tasks_TimeSeries_Generative_LinearProbe.md)；多变量基准见
    [多变量分类数据与基准](1532_ML_Tasks_TimeSeries_Classification_MultivariateBenchmarks.md)。

## Reference

  - Dau et al., *The UCR Time Series Archive*, IEEE/CAA Journal of
    Automatica Sinica, 2019
  - Bagnall et al., *The UEA multivariate time series classification
    archive, 2018*, arXiv:1811.00075
  - Demšar, *Statistical Comparisons of Classifiers over Multiple Data
    Sets*, JMLR, 2006
  - Ismail Fawaz et al., *Deep learning for time series classification:
    a review*, Data Mining and Knowledge Discovery, 2019
