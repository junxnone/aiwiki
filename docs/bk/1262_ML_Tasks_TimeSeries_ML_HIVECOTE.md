-----

| Title     | ML Tasks TimeSeries ML HIVECOTE                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:44Z`                                 |
| Updated @ | `2026-12-04T03:51:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1262) |

-----

# HIVE-COTE 与区间 字典方法

时间序列分类领域的研究把方法分成几个\*\*"表示家族"**：看距离的、看区间统计的、看形状（Shapelet）的、看符号词频的（字典）、看卷积的。**HIVE-COTE**（Hierarchical
Vote Collective of Transformation-based
Ensembles）把各家族的最强分类器**集成**起来，长期占据
UCR 基准的**精度榜首\*\*。理解各家族能帮助你判断：数据里"判别信息"是什么形态。快速基线见
[ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)、[MiniRocket 与
MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)。

> **延伸阅读**：两个家族的单独详解：[区间方法 CIF 与
> DrCIF](1344_ML_Tasks_TimeSeries_ML_IntervalClassifiers.md)、[字典方法 TDE 与
> WEASEL](1345_ML_Tasks_TimeSeries_ML_DictionaryClassifiers.md)。

## 六大家族概览

``` mermaid
flowchart TD
    T["时间序列分类"] --> D["距离 Distance 1NN-DTW"]
    T --> I["区间 Interval 时间区间统计"]
    T --> S["形状 Shapelet 判别子序列"]
    T --> W["字典 Dictionary 符号词频"]
    T --> C["卷积 Convolution ROCKET 家族"]
    T --> A["架构 Deep 神经网络"]
    D --> H["HIVE-COTE 集成"]
    I --> H
    S --> H
    W --> H
    C --> H
```

图中：每个家族捕捉不同类型的判别模式，HIVE-COTE 把五个家族的代表集成。结论：**多样性**是精度的来源，不同数据集上最强的家族不同。

| 家族               | 捕捉的信号           | 代表方法                                                             | 擅长数据                                                                                   |
| ---------------- | --------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **距离**           | 整体形状 + 弹性对齐     | 1NN-DTW，见 [kNN 与 动态时间规整 DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md) | 形状整体相似                                                                                 |
| **区间**           | 某些时间区间的均值、方差、斜率 | TSF、CIF、DrCIF                                                    | 判别信息在特定时间段（如心电的 QRS 段）                                                                 |
| **形状（Shapelet）** | 局部判别子序列         | Shapelet Transform、RDST                                          | 类别由局部短模式决定，见 [Matrix Profile 与 Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md) |
| **字典**           | 符号化后的模式词频       | BOSS、WEASEL、TDE                                                  | 判别由某类子模式**出现多少**决定，见 [符号化 SAX 与 BOSS](1265_ML_Tasks_TimeSeries_ML_SAX.md)              |
| **卷积**           | 大量卷积核响应         | ROCKET、MiniRocket、MultiRocket、Hydra                              | 通用，速度快                                                                                 |
| **深度**           | 学到的特征           | InceptionTime、ResNet、FCN                                         | 数据量大                                                                                   |

## 区间方法

在序列上随机选取**多个时间区间**，对每个区间计算统计特征，再训练树集成。

| 方法                                 | 做法                                                                                       |
| ---------------------------------- | ---------------------------------------------------------------------------------------- |
| **TSF**（Time Series Forest）        | 随机区间 + 均值/标准差/斜率，随机森林                                                                    |
| **CIF**（Canonical Interval Forest） | 区间上加入 catch22 特征，见 [tsfresh 与 catch22 特征](1263_ML_Tasks_TimeSeries_ML_TsfreshCatch22.md) |
| **DrCIF**                          | 增加差分与周期图表示，更多区间                                                                          |
| 优点                                 | 可解释（哪个区间重要）；训练快；对噪声稳健                                                                    |

区间特征（一个区间 $\[s,e\]$）：

$$ \\mu=\\frac1{e-s+1}\\sum\_{t=s}^{e}x\_t,\\qquad
\\sigma^2=\\frac1{e-s}\\sum\_{t=s}^{e}(x\_t-\\mu)^2,\\qquad
\\text{slope}=\\hat\\beta\_1\\ \\text{（对 }t\\text{ 回归的斜率）} $$

其中 $x\_t$ 为序列值，$s,e$ 为区间起止；斜率为区间内对时间做线性回归的系数。

## 字典方法

把序列**符号化**为"词"，统计词频直方图，再分类（见 [符号化 SAX 与
BOSS](1265_ML_Tasks_TimeSeries_ML_SAX.md)）。

| 方法         | 做法                            |
| ---------- | ----------------------------- |
| **BOSS**   | 滑窗 + 离散傅里叶变换 + 分箱成词，词频直方图，最近邻 |
| **WEASEL** | 词 + 卡方特征选择 + 逻辑回归；支持 bigram   |
| **TDE**    | 集成多个 BOSS 变体，加入自适应参数          |
| 优点         | 对**噪声与相位**不敏感；擅长"模式出现次数"的判别   |

## HIVE-COTE

**HIVE-COTE 1.0**（Lines et al.,
2018）：Shapelet、BOSS、RISE（区间谱特征）、TSF、EE（弹性集成）五个组件，用**CAPE**（Cross-validation
Accuracy Probabilistic Ensemble）按各组件交叉验证精度**加权投票**。缺点：训练非常慢（$O(n^2l^4)$
量级），实际难用于大数据。

**HIVE-COTE 2.0（HC2）**（Middlehurst et al., 2021）：

| 组件          | 内容                                   |
| ----------- | ------------------------------------ |
| STC         | Shapelet Transform Classifier（随机化）   |
| DrCIF       | 区间                                   |
| TDE         | 字典                                   |
| **Arsenal** | **ROCKET 的集成**（多个 ROCKET + 岭回归，概率输出） |
| 合并          | 用各组件**交叉验证/OOB 估计的精度**的幂作为权重，做概率加权   |

权重规则：

$$ w\_c=\\text{acc}\_c^{,4},\\qquad P(y=k\\mid\\mathbf
x)=\\frac{\\sum\_c w\_c,P\_c(y=k\\mid\\mathbf x)}{\\sum\_c w\_c} $$

其中：

  - $\\text{acc}\_c$：组件 $c$ 在训练集上估计的准确率（OOB 或交叉验证）；
  - 四次方使**强组件权重显著更大**；
  - $P\_c$：组件 $c$ 预测的类概率；最终取概率加权平均。

HC2 在 UCR/UEA 基准上是**当前最准**的方法之一，同时训练时间比 HC1 降低了几个数量级。

## 方法选择

| 情形             | 推荐                                                                            |
| -------------- | ----------------------------------------------------------------------------- |
| 想要最快的强基线       | MiniRocket / MultiRocket                                                      |
| 追求最高精度、算力允许    | **HIVE-COTE 2**                                                               |
| 想知道**哪个时间段**判别 | 区间方法（TSF/DrCIF）                                                               |
| 想要**可解释的局部模式** | Shapelet                                                                      |
| 形状整体相似、数据小     | 1NN-DTW                                                                       |
| 数据量大（数万条以上）    | 深度模型（InceptionTime）或 ROCKET 家族，见 [深度学习预测方法](0606_ML_Tasks_TimeSeries_Deep.md) |
| 多变量序列          | 多变量版 ROCKET、DrCIF 等                                                           |

## 代码

``` python
from sktime.classification.hybrid import HIVECOTEV2
from sktime.classification.interval_based import DrCIF
from sktime.classification.dictionary_based import TemporalDictionaryEnsemble
from sktime.datasets import load_unit_test

Xtr, ytr = load_unit_test(split="train", return_X_y=True)
Xte, yte = load_unit_test(split="test", return_X_y=True)

hc2 = HIVECOTEV2(time_limit_in_minutes=2, random_state=0)     # 限制训练时间
hc2.fit(Xtr, ytr)
print("HC2 acc:", hc2.score(Xte, yte))

drcif = DrCIF(n_estimators=100, random_state=0).fit(Xtr, ytr)
tde = TemporalDictionaryEnsemble(random_state=0).fit(Xtr, ytr)
```

## 实务建议

1.  用 UCR/UEA 数据集评估方法：[UCR UEA
    时序数据集](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)；
2.  报告时采用多次重采样的平均排名与临界差异图（critical difference diagram）；
3.  如果 HC2 与 MiniRocket 精度差距不大，生产里首选 MiniRocket（快、简单）；
4.  把分类转预测或异常检测的方法通常是改造：滑窗 + 特征 + 分类器，见
    [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)；
5.  使用时设定 `time_limit`，注意内存；
6.  关注库：`sktime`、`aeon`（专注时序分类/回归/聚类的工具包）。

## Reference

  - [Middlehurst, Large, Flynn, Lines, Bostrom, Bagnall, HIVE-COTE 2.0:
    a new meta ensemble for time series classification (Machine
    Learning, 2021, arXiv 2104.07551)](https://arxiv.org/abs/2104.07551)
  - [Bagnall et al., The Great Time Series Classification Bake Off
    (DMKD, 2017)](https://doi.org/10.1007/s10618-016-0483-9)
  - [Middlehurst, Large, Bagnall, The Canonical Interval Forest (CIF)
    classifier for time series classification (2020,
    arXiv 2008.09172)](https://arxiv.org/abs/2008.09172)
  - [aeon toolkit](https://www.aeon-toolkit.org/)
