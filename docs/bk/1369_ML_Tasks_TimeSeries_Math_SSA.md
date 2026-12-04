-----

| Title     | ML Tasks TimeSeries Math SSA                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:34:35Z`                                 |
| Updated @ | `2026-12-04T09:34:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1369) |

-----

# 奇异谱分析 SSA

**奇异谱分析（Singular Spectrum
Analysis，SSA）**是一种**无参数、基于矩阵分解**的时间序列分析方法：把序列嵌入成一个
**Hankel
轨迹矩阵**，做奇异值分解（SVD），再把分量**对角平均**回时间序列，得到趋势、周期、噪声等可解释成分。它不需要预先假设模型，能提取非线性趋势和多个振荡，并可用于**去噪、缺失插补与预测**。SSA
在气候、经济、生物信号中广泛使用，也是 [动态模态分解 DMD 与 Koopman
视角](1218_ML_Tasks_TimeSeries_Math_DMDKoopman.md) 与
[低秩近似与张量分解](1373_ML_Tasks_TimeSeries_Math_LowRankTensor.md)
的近亲。

## 算法四步

设序列 $y\_1,\\dots,y\_N$，窗口长度 $L$（$2\\le L\\le N/2$），$K=N-L+1$。

**1. 嵌入**：构造 **Hankel 轨迹矩阵** $\\mathbf X\\in\\mathbb R^{L\\times K}$：

$$ \\mathbf
X=\\begin{pmatrix}y\_1\&y\_2&\\cdots\&y\_K\\y\_2\&y\_3&\\cdots\&y\_{K+1}\\\\vdots&\\vdots&&\\vdots\\y\_L\&y\_{L+1}&\\cdots\&y\_N\\end{pmatrix}
$$

其中每一列是一段长度为 $L$ 的窗口，**反对角线上元素相等**（Hankel 结构）。

**2. 分解**：对 $\\mathbf X$ 做 SVD：$\\mathbf
X=\\sum\_{i=1}^{d}\\sqrt{\\lambda\_i},\\mathbf U\_i\\mathbf
V\_i^{\\top}$，其中 $\\lambda\_1\\ge\\dots\\ge\\lambda\_d$ 是 $\\mathbf
X\\mathbf X^{\\top}$ 的特征值（**奇异谱**），$\\mathbf U\_i$
为经验正交函数（EOF，时间模式），$\\mathbf V\_i$ 为主成分。

**3. 分组**：把 $d$ 个基本矩阵 $\\mathbf X\_i=\\sqrt{\\lambda\_i}\\mathbf
U\_i\\mathbf V\_i^{\\top}$ 分成若干组（趋势、各振荡、噪声）。

**4. 对角平均**：把每组矩阵 $\\mathbf X\_I=\\sum\_{i\\in I}\\mathbf X\_i$
沿反对角线平均，还原成长度 $N$ 的序列：

$$ \\tilde y\_t=\\frac{1}{\\lvert\\mathcal
A\_t\\rvert}\\sum\_{(i,j)\\in\\mathcal A\_t}\[\\mathbf
X\_I\]\_{ij},\\qquad \\mathcal A\_t={(i,j):\\ i+j-1=t} $$

其中 $\\mathcal A\_t$ 为第 $t$ 条反对角线的位置集合。所有分组序列相加等于原序列（完全重构）。

``` mermaid
flowchart LR
    Y["序列 y 长度 N"] --> E["嵌入 Hankel 矩阵 L 乘 K"]
    E --> S["SVD 奇异谱 与 EOF"]
    S --> G["分组 趋势 周期 噪声"]
    G --> D["对角平均 还原 序列"]
    D --> R["重构 成分 或 去噪 序列"]
```

图中：四步流水线。结论：SSA 的"模型"就是**奇异值的大小与分组**，由数据给出，几乎没有分布假设。

## 如何读奇异谱

| 奇异谱特征               | 含义                          |
| ------------------- | --------------------------- |
| 前几个很大的奇异值           | 趋势或主要振荡                     |
| **成对近似相等的奇异值**      | 一个**正弦/余弦振荡**（两个分量相位相差 90°） |
| 缓慢衰减的"尾部"           | 噪声底，可截断去噪                   |
| 单个很大且对应近似常数/斜线的 EOF | 趋势                          |

分组的诊断：画 EOF
与主成分的**散点图**（成对分量构成圆/椭圆说明是周期分量）、**加权相关矩阵（w-correlation）**（同组分量应高度相关，不同组应近似不相关）。

## 窗口长度 $L$ 的选择

| 目标   | 建议                           |
| ---- | ---------------------------- |
| 提取趋势 | $L$ 大（约 $N/2$）以获得好的分辨率       |
| 提取周期 | $L$ 取**周期的整数倍**，避免相位泄漏       |
| 去噪   | $L$ 适中，使信号占前几个奇异值            |
| 经验   | $L\\le N/2$，且 $L$ 与 $N$ 对称偏好 |

## 预测与插补：线性递推公式（SSA-R）

若序列可由低维子空间描述，则满足**线性递推关系（LRR）**，由所选 EOF 估计递推系数：

$$ \\hat y\_{t}=\\sum\_{j=1}^{L-1}a\_j,\\hat y\_{t-j},\\qquad \\mathbf
a=\\frac{1}{1-\\nu^{2}}\\sum\_{i\\in I}\\pi\_i,\\mathbf
U\_i^{\\nabla},\\ \\ \\nu^2=\\sum\_{i\\in I}\\pi\_i^{2} $$

其中 $\\mathbf U\_i^{\\nabla}$ 为 $\\mathbf U\_i$ 去掉最后一个分量，$\\pi\_i$ 为
$\\mathbf U\_i$ 的最后一个分量，$I$
为用于预测的分量组。含义：把信号子空间的结构外推成一个线性自回归，向前递推即可预测。另有**向量预测**（V-SSA）。**缺失值插补**：迭代
SSA（用重构值替换缺失，反复分解）。

## 与相关方法比较

| 方法      | 基函数            | 假设             | 适用                                                                            |
| ------- | -------------- | -------------- | ----------------------------------------------------------------------------- |
| 傅里叶     | 固定正弦           | 周期稳定           | 平稳周期                                                                          |
| 小波      | 固定母小波伸缩        | 局部瞬态           | 多尺度、瞬态，见 [小波变换与多分辨率分析](1368_ML_Tasks_TimeSeries_Math_Wavelet.md)              |
| EMD/VMD | 数据自适应 IMF      | 无严格模型          | 非线性非平稳，见 [经验模态分解 EMD 与 VMD](1367_ML_Tasks_TimeSeries_Math_EMDVMD.md)          |
| **SSA** | 数据自适应 EOF（SVD） | 低秩（信号可由少数分量表示） | 趋势+多周期+噪声，可预测、插补                                                              |
| STL     | LOESS 平滑       | 季节周期固定已知       | 季节分解，见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)                       |
| DMD     | 动力学模态          | 线性动力学          | 动态系统，见 [动态模态分解 DMD 与 Koopman 视角](1218_ML_Tasks_TimeSeries_Math_DMDKoopman.md) |

## 扩展

  - **多变量 SSA（MSSA）**：把多个序列的轨迹矩阵拼接，提取共同模态（如气候场的耦合振荡）；
  - **Monte Carlo SSA**：用红噪声零假设检验分量显著性；
  - **加权/稳健 SSA**：处理异常值与异方差；
  - **在线/流式 SSA**：增量更新 SVD。

## 局限

  - 窗口与分组需要判断，自动化程度有限；
  - 趋势在序列端点处的估计较差；
  - 非平稳振荡（频率/幅度快速变化）需要更大的 $L$ 或其他方法；
  - 预测的前提是"低秩/线性递推"成立；
  - 对长序列，SVD 开销 $O(NL^2)$，可用随机化 SVD。

## Reference

  - [Golyandina, Nekrutkin, Zhigljavsky, Analysis of Time Series
    Structure: SSA and Related Techniques (Chapman &
    Hall/CRC, 2001)](https://doi.org/10.1201/9781420035841)
  - [Golyandina & Zhigljavsky, Singular Spectrum Analysis for Time
    Series (Springer, 2013)](https://doi.org/10.1007/978-3-642-34913-3)
  - [Ghil et al., Advanced spectral methods for climatic time series
    (Reviews of Geophysics, 2002)](https://doi.org/10.1029/2000RG000092)
  - [Broomhead & King, Extracting qualitative dynamics from experimental
    data (Physica
    D, 1986)](https://doi.org/10.1016/0167-2789%2886%2990031-X)
