-----

| Title     | ML Tasks TimeSeries ML DictionaryClassifiers           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:45:09Z`                                 |
| Updated @ | `2026-12-04T03:45:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1345) |

-----

# 字典方法 TDE 与 WEASEL

**字典（dictionary）方法**把时间序列转成**离散的"词"**，统计每个词出现的频率，再对词频直方图分类——类似文本分类里的词袋。它对**判别信息是"某种局部模式出现多少次"**的数据特别有效，并且对**噪声与相位偏移**不敏感。[符号化
SAX 与 BOSS](1265_ML_Tasks_TimeSeries_ML_SAX.md) 介绍了 SAX 与 BOSS
的基础；本文讲这条线上的两个强方法：**WEASEL**（词 + bigram + 特征选择 +
线性分类器）与 **TDE**（BOSS 变体的集成，HIVE-COTE 2 的字典组件）。

## 词袋的构造回顾

``` mermaid
flowchart LR
    S["序列"] --> W["滑动窗口 长度 w"]
    W --> F["DFT 保留前几个系数"]
    F --> Q["系数分箱 离散化 得到 词"]
    Q --> H["词频直方图"]
    H --> C["分类器"]
```

图中：窗口 → 傅里叶 → 离散化为字母 → 词 → 词频。结论：低频系数保留形状、丢弃噪声，**"词"表示的是一种局部形状的粗粒度类别**。

关键参数：

| 参数        | 含义         | 影响           |
| --------- | ---------- | ------------ |
| 窗口长度 $w$  | 局部模式的时间尺度  | 过短抓不到形状，过长稀释 |
| 词长 $l$    | 保留的傅里叶系数个数 | 越长越精细，词表越大   |
| 字母表大小 $c$ | 每个系数的分箱数   | 越大越精细        |
| 数值缩减      | 连续相同词只计一次  | 避免缓慢变化主导     |

## WEASEL

**WEASEL**（Word ExtrAction for time SEries cLassification，Schäfer &
Leser, 2017）的步骤：

1.  **多窗口**：对一组窗口长度 $w\\in W$ 分别提取词；
2.  **监督分箱**（SFA）：用**信息增益**选择分箱边界（BOSS 用等深分箱），使词更具判别力；
3.  **Bigram**：把相邻两个词也作为特征，保留**词的顺序**信息；
4.  **特征选择**：对词频特征做**卡方检验**，只保留与类别显著相关的词；
5.  **线性分类器**：对保留的稀疏词频向量训练逻辑回归。

卡方统计量衡量某个词 $j$ 与类别的关联：

$$
\\chi^2\_j=\\sum\_{c}\\frac{\\bigl(O\_{jc}-E\_{jc}\\bigr)^2}{E\_{jc}},\\qquad
E\_{jc}=\\frac{n\_j,n\_c}{n} $$

其中 $O\_{jc}$ 为类别 $c$ 中词 $j$ 的观测词频总数，$E\_{jc}$ 为独立假设下的期望，$n\_j$ 为词 $j$
的总词频，$n\_c$ 为类别 $c$ 的样本数，$n$ 为总数；$\\chi^2$ 大表示该词对类别区分度高，保留 top-$K$
即可大幅降低维度。

| 特点  | 说明                                 |
| --- | ---------------------------------- |
| 速度  | 比 BOSS 集成快很多                       |
| 精度  | 在 UCR 上与 HIVE-COTE 1.0 相当          |
| 多变量 | **WEASEL-MUSE**：对每个通道提取词并加上通道与差分信息 |
| 可解释 | 可列出最判别的词及其出现位置                     |
| 局限  | 窗口集合与参数需要搜索；对非常长的序列词表较大            |

## TDE：时间字典集成

**TDE**（Temporal Dictionary Ensemble，Middlehurst et al., 2021）综合了 BOSS 与
WEASEL 的优点，并用**随机化与自适应**提高效率：

| 机制                         | 说明                                         |
| -------------------------- | ------------------------------------------ |
| **多个 BOSS 成员**             | 每个成员有自己的窗口长度、词长、字母表与是否标准化，作为集成             |
| **空间金字塔（spatial pyramid）** | 把序列切成时间上的 1、2、4 段，分别统计词频后拼接，**保留词出现的大致位置** |
| **bigram**                 | 相邻词对                                       |
| **高斯过程回归选择参数**             | 用代理模型在参数空间内更高效地搜索，而非网格                     |
| **距离度量**                   | 对词频直方图用**直方图交叉距离**做 1NN（成员预测）；成员按交叉验证精度加权  |
| 复杂度                        | 显著低于 BOSS 集成，可处理中等规模数据                     |

TDE 的预测是成员的**加权投票**；在 HIVE-COTE 2 中它承担"字典"这一族的代表，见 [HIVE-COTE 与区间
字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md)。

## 与区间、形状、卷积方法的比较

| 家族     | 判别信息         | 位置信息               | 噪声/相位鲁棒 | 代表                                                                     |
| ------ | ------------ | ------------------ | ------- | ---------------------------------------------------------------------- |
| **字典** | 局部模式**出现次数** | 不记位置（TDE 用空间金字塔近似） | **强**   | WEASEL、TDE                                                             |
| 区间     | 固定时间段的统计量    | 显式位置               | 中，要求对齐  | [区间方法 CIF 与 DrCIF](1344_ML_Tasks_TimeSeries_ML_IntervalClassifiers.md) |
| 形状     | 局部判别子序列      | 隐含位置无关             | 中       | Shapelet                                                               |
| 卷积     | 大量核响应        | 位置无关（PPV 池化）       | 强       | MiniRocket 等                                                           |

表后说明：如果判别依据是"这种波形**出现多少次**"（如心律失常中异常搏动的数量），字典方法天然合适；如果是"**固定时刻**的数值"，区间方法更合适。

## 使用建议

1.  样本量中等、序列较长、含噪声或有相位偏移的分类问题，先试 **WEASEL（及 WEASEL-MUSE 多变量）**；
2.  想要字典家族的最高精度并接受较慢训练，用 TDE，或直接用 HC2；
3.  作为速度/精度基线，仍先跑 MiniRocket，见 [MiniRocket 与
    MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)；
4.  对词频特征做 **TF-IDF** 或卡方选择常能提升线性分类器；
5.  评估用重复交叉验证与临界差异图，见 [UCR 与 UEA
    分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)；
6.  字典方法也可用于**异常检测**（稀有词）与**检索**，见 [符号化 SAX 与
    BOSS](1265_ML_Tasks_TimeSeries_ML_SAX.md)。

## Reference

  - [Schäfer & Leser, Fast and Accurate Time Series Classification with
    WEASEL (CIKM 2017,
    arXiv 1701.07681)](https://arxiv.org/abs/1701.07681)
  - [Schäfer, The BOSS is concerned with time series classification in
    the presence of noise
    (DMKD, 2015)](https://doi.org/10.1007/s10618-014-0377-7)
  - [Middlehurst, Vickers, Bagnall, Scalable Dictionary Classifiers for
    Time Series Classification
    (IDEAL 2019)](https://doi.org/10.1007/978-3-030-33607-3_2)
  - [Middlehurst et al., HIVE-COTE 2.0 (Machine Learning, 2021,
    arXiv 2104.07551)](https://arxiv.org/abs/2104.07551)
  - [Schäfer & Leser, Multivariate Time Series Classification with
    WEASEL+MUSE (2017,
    arXiv 1711.11343)](https://arxiv.org/abs/1711.11343)
