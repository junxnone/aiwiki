-----

| Title     | ML Tasks TimeSeries ML IntervalClassifiers             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:45:04Z`                                 |
| Updated @ | `2026-12-04T03:45:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1344) |

-----

# 区间方法 CIF 与 DrCIF

时间序列分类里，**区间（interval）家族**的核心思想是：判别信息往往只藏在序列的**某几个时间段**里——心电图里的 QRS
复合波、振动信号里的冲击段、传感器里的启动阶段。与其在整条序列上取特征，不如**随机选取许多时间区间，在区间上计算统计特征，再用树集成分类**。这一家族包括
**TSF、CIF、DrCIF**，是 [HIVE-COTE
2](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md)
的一个组件，也是少有的**可解释**（能指出"哪一段重要"）的强分类器。

## 基本思路

``` mermaid
flowchart TD
    S["序列 及其 变换表示"] --> R["随机选 多个 区间 起点与长度"]
    R --> F["区间上 计算 特征 均值 标准差 斜率 catch22"]
    F --> C["拼接成 特征向量"]
    C --> T["决策树 在该特征 子集 上训练"]
    T --> E["森林 多数投票"]
```

图中：对每棵树，随机抽取一组区间，计算区间特征，训练一棵树；多棵树组成森林。结论：**随机区间 + 区间统计 +
树集成**，既能定位判别区间，又有随机森林的稳健性。

## TSF：时间序列森林

**TSF**（Time Series Forest，Deng et al., 2013）：

1.  对每棵树，随机选 $\\sqrt{m}$ 个区间（$m$ 为序列长度），起点与长度随机；
2.  每个区间计算三个特征：**均值、标准差、斜率**：

$$ \\mu=\\frac1{e-s+1}\\sum\_{t=s}^{e}x\_t,\\qquad
\\sigma^2=\\frac1{e-s}\\sum\_{t=s}^{e}(x\_t-\\mu)^2,\\qquad
\\text{slope}=\\frac{\\sum\_{t}(t-\\bar
t)(x\_t-\\mu)}{\\sum\_{t}(t-\\bar t)^2} $$

其中 $\[s,e\]$ 为区间起止，$\\bar t$ 为区间内时间的均值，斜率即对时间的最小二乘回归系数； 3. 训练一棵树；多棵树投票。

TSF 的特点：简单、快、可解释（可汇总各区间/特征的重要性得分，画出"哪段时间、哪个统计量"最重要）。

## CIF：加入 catch22

**CIF**（Canonical Interval Forest，Middlehurst et al., 2020）在 TSF
基础上，把区间特征扩展为 **catch22** 的 22 个特征 + 均值、标准差、斜率（共 25
个），再**随机抽取**其中一部分：

| 改进                       | 说明                                                                                                       |
| ------------------------ | -------------------------------------------------------------------------------------------------------- |
| 更丰富的区间特征                 | catch22 覆盖分布形状、线性/非线性自相关、熵、尺度性质等，见 [tsfresh 与 catch22 特征](1263_ML_Tasks_TimeSeries_ML_TsfreshCatch22.md) |
| 每棵树随机抽 **特征种类** 与 **区间** | 增加树间多样性                                                                                                  |
| 结果                       | 精度明显高于 TSF，是区间家族的主力                                                                                      |

## DrCIF：多表示的 CIF

**DrCIF**（Diverse representation CIF）进一步增加**多种序列表示**，在每种表示上都取区间特征：

| 表示           | 作用                                                          |
| ------------ | ----------------------------------------------------------- |
| 原序列          | 时域信息                                                        |
| **一阶差分**     | 去趋势，强调变化                                                    |
| **周期图（功率谱）** | 频域信息，见 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) |
| 自相关表示        | 时间依赖结构                                                      |

在三类表示上取区间并计算特征，使 DrCIF 同时利用时域、变化量与频域。它在 UEA 多变量数据上也表现很强（多变量版本在各通道上取区间）。

## 重要性与可解释

每棵树的分裂都落在某个"表示-区间-特征"上，可汇总：

$$
\\text{Imp}(r,s,e,f)=\\sum\_{\\text{树}}\\sum\_{\\text{分裂节点}\\in(r,s,e,f)}\\Delta\\text{Gini}
$$

其中 $r$ 为表示（原序列、差分、周期图…），$\[s,e\]$ 为区间，$f$ 为特征，$\\Delta\\text{Gini}$
为该分裂带来的基尼不纯度下降。把结果画成"时间轴上的重要性热图"，即可看出判别信息在序列的**哪一段**。

## 与其他家族比较

| 家族           | 判别信息的形态      | 代表                                                                                   | 可解释   |
| ------------ | ------------ | ------------------------------------------------------------------------------------ | ----- |
| 距离           | 整体形状         | 1NN-DTW                                                                              | 中     |
| **区间**       | **某段时间的统计量** | TSF、CIF、DrCIF                                                                        | **高** |
| 形状（Shapelet） | 局部判别子序列      | Shapelet Transform                                                                   | 高     |
| 字典           | 局部模式的出现次数    | BOSS、TDE，见 [字典方法 TDE 与 WEASEL](1345_ML_Tasks_TimeSeries_ML_DictionaryClassifiers.md) | 中     |
| 卷积           | 大量卷积特征       | ROCKET 家族                                                                            | 低     |

## 适用场景与注意

| 适合                                    | 不太适合                                 |
| ------------------------------------- | ------------------------------------ |
| 判别信息集中在**固定时间段**的数据（心电、起停过程、步态周期内的相位） | 判别信息是**局部形状**且位置不固定（用 Shapelet/卷积更好） |
| 序列**对齐**良好                            | 序列未对齐、起点随机                           |
| 需要可解释                                 | 追求最高精度且不要求解释（用 ROCKET 家族或 HC2）       |

要点：区间方法**对序列对齐敏感**，预处理要保证各样本的起点有可比性；样本很少时区间特征估计不稳；随机森林的数量（树数）与区间数需要通过交叉验证选择，见
[时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)。

## 实务建议

1.  先用 MiniRocket 做速度/精度基线，再用 DrCIF 看区间重要性，见 [MiniRocket 与
    MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)；
2.  想知道**哪一段时间**导致判别，直接画区间重要性；
3.  在 UCR/UEA 基准上用临界差异图比较，见 [UCR 与 UEA
    分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)；
4.  区间特征也可以作为深度模型的输入或在异常检测里使用，见
    [时序分类与回归](1194_ML_Tasks_TimeSeries_RoadMap.md)。

## Reference

  - [Deng, Runger, Tuv, Vladimir, A time series forest for
    classification and feature extraction (Information Sciences, 2013,
    arXiv 1302.2277)](https://arxiv.org/abs/1302.2277)
  - [Middlehurst, Large, Bagnall, The Canonical Interval Forest (CIF)
    Classifier for Time Series Classification (2020,
    arXiv 2008.09172)](https://arxiv.org/abs/2008.09172)
  - [Middlehurst et al., HIVE-COTE 2.0 (Machine Learning, 2021,
    arXiv 2104.07551)](https://arxiv.org/abs/2104.07551)
  - [Lubba et al., catch22 (DMKD, 2019,
    arXiv 1901.10200)](https://arxiv.org/abs/1901.10200)
