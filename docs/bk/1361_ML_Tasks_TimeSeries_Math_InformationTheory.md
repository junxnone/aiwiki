-----

| Title     | ML Tasks TimeSeries Math InformationTheory             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:33:42Z`                                 |
| Updated @ | `2026-12-04T09:33:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1361) |

-----

# 信息论 熵与互信息

**信息论**给时间序列提供一套不依赖线性假设的度量：**熵**度量序列的不确定性与复杂度，**互信息**度量两个变量（或序列与其滞后）之间的任意形式依赖，**传递熵**度量方向性信息流。它们用于特征选择、滞后选择、复杂度/可预测性评估、因果发现（见
[传递熵](1563_ML_Tasks_TimeSeries_Causal_TransferEntropy.md)）与异常检测。本文给出核心定义、时序版本与估计方法。

## 基本量

离散随机变量 $X$ 的**熵**：

$$ H(X)=-\\sum\_{x}p(x)\\log p(x) $$

其中 $p(x)$ 为取值概率，对数底决定单位（2 为比特、$e$ 为奈特）。熵越大越不确定；均匀分布熵最大，确定性变量熵为 0。

| 量       | 定义                                             | 含义                                      |
| ------- | ---------------------------------------------- | --------------------------------------- |
| 联合熵     | $H(X,Y)=-\\sum p(x,y)\\log p(x,y)$             | 两变量的总不确定性                               |
| 条件熵     | $H(Y\\mid X)=H(X,Y)-H(X)$                      | 已知 $X$ 后 $Y$ 剩余的不确定性                    |
| **互信息** | $I(X;Y)=H(X)+H(Y)-H(X,Y)=H(Y)-H(Y\\mid X)$     | 已知 $X$ 对 $Y$ 不确定性的减少，$\\ge0$，**独立时为 0** |
| KL 散度   | $D\_{\\text{KL}}(p\\Vert q)=\\sum p\\log(p/q)$ | 分布差异（非对称）                               |
| 交叉熵     | $H(p,q)=H(p)+D\_{\\text{KL}}(p\\Vert q)$       | 分类/语言模型的损失                              |

互信息的关键优势：**捕捉非线性依赖**。线性相关系数为 0 的两个变量互信息可以很大（如 $Y=X^2$，$X$
对称分布）。对高斯变量，互信息与相关系数 $\\rho$
一一对应：$I=-\\tfrac12\\ln(1-\\rho^2)$。

## 时间序列中的信息量

### 自互信息（滞后选择）

$$ I(k)=I\\bigl(y\_t;,y\_{t-k}\\bigr) $$

其中 $k$ 为滞后。**自互信息函数**是 ACF 的非线性推广：峰值滞后提示周期，第一个局部最小常用来**选择嵌入延迟**（相空间重构）。

### 熵率

序列的**熵率**衡量每步新增的不确定性：

$$ h=\\lim\_{n\\to\\infty}\\frac1n
H\\bigl(y\_1,\\dots,y\_n\\bigr)=\\lim\_{n\\to\\infty}H\\bigl(y\_n\\mid
y\_{n-1},\\dots,y\_1\\bigr) $$

其中 $h$ 越小说明序列越**可预测**（过去信息能大幅降低下一步不确定性）；$h$ 接近边缘熵 $H(y\_t)$ 说明几乎不可预测。

### 复杂度度量

| 度量                       | 含义                                     | 用途                                                                  |
| ------------------------ | -------------------------------------- | ------------------------------------------------------------------- |
| 近似熵 ApEn / 样本熵 SampEn    | 相似模式在更长窗口中仍相似的概率                       | 生理信号复杂度，数据量小也可                                                      |
| 排列熵（permutation entropy） | 滑窗内**序数模式**（相对大小顺序）的分布熵                | 对噪声稳健、快，适合检测动力学变化                                                   |
| 谱熵                       | 功率谱归一化后的熵                              | 频谱集中度，周期强则熵低，见 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) |
| Lempel-Ziv 复杂度           | 序列压缩难度                                 | 二值化后的不规则度                                                           |
| 可预测性上界                   | 由熵率估计的最大可预测性 $\\Pi\_{\\max}$（Fano 不等式） | 判断"理论上能预测到多好"（Song 等关于人类移动的研究）                                      |

排列熵的定义：对嵌入维数 $d$，统计 $d$ 个相邻值的**排序模式**（共 $d\!$ 种）频率 $p\_\\pi$：

$$ \\text{PE}=-\\frac{1}{\\ln d\!}\\sum\_{\\pi}p\_\\pi\\ln
p\_\\pi\\in\[0,1\] $$

其中 $\\pi$ 为某一排序模式；归一化后 0 表示完全规则，1 表示完全随机。

## 估计方法

连续变量的熵与互信息需要估计密度：

| 方法                 | 说明                | 注意                  |
| ------------------ | ----------------- | ------------------- |
| 直方图分箱              | 简单                | 对分箱宽度敏感，高维差         |
| **KSG（Kraskov 等）** | 基于 $k$ 近邻距离的互信息估计 | 低偏差，常用，$k$ 通常取 3\~5 |
| 核密度估计              | 平滑                | 带宽选择，高维差            |
| 符号化后计数             | 先离散化（SAX、排序模式）    | 简单稳健，丢信息            |
| 神经估计（MINE）         | 神经网络估计互信息下界       | 高维适用，不稳定            |

## 应用

1.  **特征/滞后选择**：按互信息排序候选滞后，替代 PACF，可捕捉非线性；见
    [特征选择与滚动重要性](1423_ML_Tasks_TimeSeries_ML_FeatureSelection.md)；
2.  **因果与信息流**：传递熵 $T\_{X\\to Y}=I\\bigl(y\_t;x\_{t-1:t-k}\\mid
    y\_{t-1:t-l}\\bigr)$，见
    [传递熵](1563_ML_Tasks_TimeSeries_Causal_TransferEntropy.md)；
3.  **可预测性评估**：熵率或排列熵给出"难度"，对比模型误差与理论上界；
4.  **异常检测**：窗口熵的突变提示动力学变化，见 [距离与密度方法 LOF
    kNN](1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity.md)；
5.  **表示学习**：对比学习的 InfoNCE 是互信息下界，见 [CoST 与
    TNC](1286_ML_Tasks_TimeSeries_Generative_CoSTTNC.md)。

## 局限

  - 估计偏差大，尤其高维与小样本；互信息显著性需要置换检验（对序列做块置换）；
  - 非平稳序列的熵随时间变化，需滑窗；
  - 熵反映随机性，**不区分有结构的随机与无结构噪声**；
  - 互信息无方向，也不区分直接与间接依赖（需条件互信息）。

## Reference

  - [Cover & Thomas, Elements of Information Theory
    (Wiley, 2006)](https://doi.org/10.1002/047174882X)
  - [Kraskov, Stögbauer, Grassberger, Estimating mutual information
    (Physical Review
    E, 2004)](https://doi.org/10.1103/PhysRevE.69.066138)
  - [Bandt & Pompe, Permutation Entropy: A Natural Complexity Measure
    for Time Series (Physical Review
    Letters, 2002)](https://doi.org/10.1103/PhysRevLett.88.174102)
  - [Song et al., Limits of Predictability in Human Mobility
    (Science, 2010)](https://doi.org/10.1126/science.1177170)
