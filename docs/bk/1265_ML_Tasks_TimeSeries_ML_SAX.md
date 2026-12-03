-----

| Title     | ML Tasks TimeSeries ML SAX                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:47:29Z`                                 |
| Updated @ | `2026-12-03T03:47:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1265) |

-----

# 符号化 SAX 与 BOSS

把连续的时间序列转换成**离散符号串**（字母/词），就能借用**字符串与文本挖掘**的丰富工具：索引、模式匹配、词频统计、压缩、马尔可夫链……**SAX**（Symbolic
Aggregate
approXimation）是最经典的符号化表示；**BOSS**（Bag-of-SFA-Symbols）则把符号化与"词袋"结合，成为时间序列分类的重要方法。分类家族概览见
[HIVE-COTE 与区间 字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md)。

## SAX

SAX（Lin, Keogh et al., 2003）将长度 $n$ 的序列转换为长度 $w$ 的字母串，分三步：

``` mermaid
flowchart LR
    A["原始序列 长度 n"] --> B["z 归一化"]
    B --> C["PAA 分段聚合 均值 长度 w"]
    C --> D["按正态分位点离散化 字母表 大小 a"]
    D --> E["符号串 例如 b b c a c"]
```

图中：序列先标准化，再分段取均值（PAA），最后按分位点映射为字母。结论：SAX 把序列**降维 + 离散化**，且距离有下界保证。

1.  **z-score 归一化**：使序列均值 0、方差 1；
2.  **PAA**（Piecewise Aggregate Approximation）：把序列分成 $w$ 等长段，每段取均值：

$$ \\bar
x\_i=\\frac{w}{n}\\sum\_{j=\\frac{n}{w}(i-1)+1}^{\\frac{n}{w}i}x\_j,\\qquad
i=1,\\dots,w $$

其中 $n$ 为序列长度，$w$ 为段数，$\\bar x\_i$ 为第 $i$ 段均值；$w\\ll n$ 实现降维。

3.  **离散化**：对归一化后近似服从 $\\mathcal N(0,1)$ 的序列，选 $a-1$ 个**正态分位点**作为断点
    $\\beta\_1\<\\dots\<\\beta\_{a-1}$，使各字母**等概率**；PAA 值落在
    $\[\\beta\_{k-1},\\beta\_k)$ 即映射为第 $k$ 个字母。

| 字母表大小 $a$ | 断点（标准正态分位点）                      |
| --------- | -------------------------------- |
| 3         | $-0.43,\\ 0.43$                  |
| 4         | $-0.67,\\ 0,\\ 0.67$             |
| 5         | $-0.84,\\ -0.25,\\ 0.25,\\ 0.84$ |

**MINDIST 下界**：SAX 距离 $\\text{MINDIST}(\\hat Q,\\hat
C)=\\sqrt{\\tfrac{n}{w}}\\sqrt{\\sum\_i\\text{dist}(\\hat q\_i,\\hat
c\_i)^2}$ 是欧氏距离的**下界**（其中 $\\text{dist}(\\cdot,\\cdot)$
为字母间由断点查表的距离，相邻字母距离为 0）。下界性质使 SAX
可用于**精确**的相似性搜索（先用符号距离剪枝）。

### SAX 的用途

| 用途               | 说明                                                                                        |
| ---------------- | ----------------------------------------------------------------------------------------- |
| **相似搜索与索引**      | iSAX 可变分辨率索引，支持亿级序列                                                                       |
| **Motif 发现**     | 符号串中重复子串即重复模式，见 [Matrix Profile 与 Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md) |
| **Discord / 异常** | **HOT-SAX** 在符号空间中找最不寻常的子序列                                                               |
| **分类/聚类**        | 符号串上的编辑距离、词频，见 [聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md)                         |
| **可视化与压缩**       | 长序列概要                                                                                     |
| 规则提取             | 符号化后用语法推断（如 GrammarViz）                                                                   |

局限：参数 $w$ 与 $a$ 需选择；仅用均值，丢失 PAA 段内细节；对**趋势**序列需先去趋势；等概率假设依赖正态近似。

## BOSS

**BOSS**（Bag-of-SFA-Symbols，Schäfer, 2015）：

  - 用 **SFA**（Symbolic Fourier
    Approximation）：对滑动子窗口做**离散傅里叶变换（DFT）**，保留前几个系数，对每个系数用**监督/无监督的分箱**（MCB，Multiple
    Coefficient Binning）离散化成字母，得到"词"；
  - **数值缩减**：连续相同的词只计一次，避免被缓慢变化主导；
  - 对整条序列统计**词频直方图**（bag of words）；
  - 用直方图距离做最近邻（BOSS 距离）或线性分类（WEASEL）。

<!-- end list -->

``` mermaid
flowchart LR
    S["序列"] --> W["滑窗 长度 l"]
    W --> F["DFT 取前几个系数"]
    F --> Q["分箱离散化为词"]
    Q --> H["词频直方图 词袋"]
    H --> C["最近邻 或 线性分类器"]
```

图中：滑窗 → 傅里叶 → 离散化为词 → 词频直方图 → 分类。结论：BOSS
把序列变成**文本**，擅长对**噪声与相位偏移**不敏感地判别"哪种模式出现得多"。

| 方法                   | 特点                                                                                     |
| -------------------- | -------------------------------------------------------------------------------------- |
| **BOSS**             | 词袋 + 最近邻，噪声鲁棒（低通：只保留低频系数）                                                              |
| **BOSS VS**          | 向量空间模型 + TF-IDF，快                                                                      |
| **WEASEL**           | 词 + bigram + 卡方特征选择 + 逻辑回归，精度高                                                         |
| **TDE**              | 集成多个 BOSS 变体，HC2 的字典组件，见 [HIVE-COTE 与区间 字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) |
| **MUSE/WEASEL-MUSE** | 多变量版本                                                                                  |

## SAX 与 BOSS 的比较

| 维度     | SAX              | BOSS             |
| ------ | ---------------- | ---------------- |
| 表示     | PAA 均值 → 字母      | 傅里叶系数 → 字母，词袋    |
| 对噪声/相位 | 对相位敏感            | 丢弃高频，对噪声、相位不敏感   |
| 典型任务   | 检索、motif、discord | 分类               |
| 监督     | 无监督              | 可监督（MCB 用类别信息分箱） |
| 距离     | MINDIST（下界）      | 直方图距离（非度量）       |

## 代码

``` python
import numpy as np
from pyts.approximation import SymbolicAggregateApproximation, PiecewiseAggregateApproximation
from pyts.transformation import BOSS

# SAX
sax = SymbolicAggregateApproximation(n_bins=4, strategy="normal")          # 字母表 a=4，正态分位点
X_sax = sax.fit_transform(X)                                                # (N, n) 的字母数组，可再 PAA 缩短
paa = PiecewiseAggregateApproximation(window_size=8)                       # 每 8 点取均值

# BOSS 词袋 + 线性分类
from pyts.classification import BOSSVS
clf = BOSSVS(word_size=4, n_bins=4, window_size=40).fit(Xtr, ytr)
print("acc:", clf.score(Xte, yte))

# sktime：from sktime.classification.dictionary_based import BOSSEnsemble, WEASEL
```

## 实务建议

1.  先对序列**去趋势/归一化**再符号化，见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
2.  参数（窗口长 $l$、词长、字母表大小 $a$）通过交叉验证选择，用时序/重复交叉验证，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
3.  判别信息在"**某种模式出现次数**"时用字典法；在"整体形状"时用距离法，见 [kNN 与 动态时间规整
    DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)；
4.  追求速度与精度的通用方案仍是 ROCKET 家族，见 [MiniRocket 与
    MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)；
5.  符号序列可作为文本输入给语言模型/序列模型，见 [Token 化 点 token patch token 变量
    token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md)。

## Reference

  - [Lin, Keogh, Wei, Lonardi, Experiencing SAX: a novel symbolic
    representation of time series
    (DMKD, 2007)](https://doi.org/10.1007/s10618-007-0064-z)
  - [Schäfer, The BOSS is concerned with time series classification in
    the presence of noise
    (DMKD, 2015)](https://doi.org/10.1007/s10618-014-0377-7)
  - [Schäfer & Leser, Fast and Accurate Time Series Classification with
    WEASEL (CIKM 2017,
    arXiv 1701.07681)](https://arxiv.org/abs/1701.07681)
  - [pyts - Python 时序分类工具箱](https://pyts.readthedocs.io/)
