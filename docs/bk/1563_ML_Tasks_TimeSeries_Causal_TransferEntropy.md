-----

| Title     | ML Tasks TimeSeries Causal TransferEntropy             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:15:05Z`                                 |
| Updated @ | `2026-12-05T05:15:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1563) |

-----

# 传递熵

**传递熵（Transfer Entropy，TE）**由 Schreiber（2000）提出，是**信息论版本的格兰杰因果**：度量**知道
$X$ 的过去后，$Y$ 的未来不确定性减少了多少**，且**不假设线性**。当序列服从线性高斯模型时，传递熵与格兰杰因果**等价**（相差因子
2）。它的优势是可检测**非线性**依赖，劣势是**估计需要大量数据**，且对参数敏感。

## 定义

$$ T\_{X\\to Y}=\\sum
p\\bigl(y\_{t+1},y\_t^{(k)},x\_t^{(l)}\\bigr)\\log\\frac{p\\bigl(y\_{t+1}\\mid
y\_t^{(k)},x\_t^{(l)}\\bigr)}{p\\bigl(y\_{t+1}\\mid y\_t^{(k)}\\bigr)}
=I\\bigl(Y\_{t+1};X\_t^{(l)}\\mid Y\_t^{(k)}\\bigr) $$

其中：

  - $y\_t^{(k)}=(y\_t,\\dots,y\_{t-k+1})$：$Y$ 的 $k$ 步历史；$x\_t^{(l)}$：$X$
    的 $l$ 步历史
  - 分子是**知道 $X$ 历史**时的预测分布，分母是**只用 $Y$ 历史**时的预测分布；$T\_{X\\to Y}$ 是它们的 KL
    散度均值，即**条件互信息**
  - $T\_{X\\to Y}\\ge0$，且**不对称**：$T\_{X\\to Y}\\ne T\_{Y\\to
    X}$，不对称性提示信息流方向
  - 与高斯情形的关系：$T\_{X\\to Y}=\\tfrac12,\\mathcal{F}\_{X\\to
    Y}$，$\\mathcal{F}$ 为格兰杰因果的对数方差比

## 估计方法

| 方法          | 说明          | 适用              |
| ----------- | ----------- | --------------- |
| 分箱（直方图）     | 离散化后计数估计    | 简单，对数据量和分箱敏感，有偏 |
| k 近邻估计（KSG） | 基于近邻距离估计互信息 | 连续变量常用，偏差较小     |
| 核密度估计       | 平滑概率密度      | 高维时受维数灾难影响      |
| 符号化（排列）     | 把序列转为序数模式   | 对噪声稳健，适合短序列     |
| 高斯近似        | 用线性模型       | 退化为格兰杰因果        |

## 显著性与实践

1.  **替代数据检验**：打乱 $X$（保持其自身结构的**替代序列**）重复计算 $T$，用经验分布得到 $p$
    值，而不是直接用大小判断。
2.  历史长度 $k,l$ 与**时滞** $u$（用 $x\_{t+1-u}$）需要选择，可对时滞扫描：

$$ u^{\*}=\\arg\\max\_{u}\\ T\_{X\\to Y}(u) $$

其中：

  - $T\_{X\\to Y}(u)$：以时滞 $u$ 计算的传递熵；峰值对应的 $u^{\*}$ 反映信息从 $X$ 传到 $Y$
    的典型延迟

<!-- end list -->

3.  **有限样本偏差**：估计总为正；务必配合替代数据校正。
4.  **混淆与间接路径**：二元传递熵无法区分直接/间接影响，需用**条件传递熵**或 [PCMCI 与
    tigramite](1562_ML_Tasks_TimeSeries_Causal_PCMCI.md)。
5.  与其他方法的关系：线性情形见
    [格兰杰因果进阶](1561_ML_Tasks_TimeSeries_Causal_GrangerAdvanced.md)；信息论基础见
    [信息论](1361_ML_Tasks_TimeSeries_Math_InformationTheory.md)。

## Reference

  - Schreiber, *Measuring Information Transfer*, Physical Review
    Letters, 2000
  - Barnett, Barrett & Seth, *Granger Causality and Transfer Entropy Are
    Equivalent for Gaussian Variables*, Physical Review Letters, 2009
  - Kraskov, Stögbauer & Grassberger, *Estimating mutual information*,
    Physical Review E, 2004
