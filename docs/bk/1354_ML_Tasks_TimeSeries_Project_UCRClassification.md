-----

| Title     | ML Tasks TimeSeries Project UCRClassification          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:27:52Z`                                 |
| Updated @ | `2026-12-04T09:27:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1354) |

-----

# 项目 时序分类 UCR 基准

本项目在 **UCR/UEA 时间序列分类档案**上复现经典方法对比：从 1NN-DTW 到
MiniRocket/MultiRocket，再到区间、字典方法与 HIVE-COTE
2，学习**正确的评估协议**（固定的训练/测试划分、重采样、临界差异图）。数据见
[UCR 与 UEA 分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)，方法背景见 [kNN 与
DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)、[MiniRocket 与
MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)、[HIVE-COTE 与区间
字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md)。

## 项目目标

| 项  | 内容                                                                        |
| -- | ------------------------------------------------------------------------- |
| 任务 | 在若干 UCR 数据集（建议 20\~30 个，覆盖不同长度与类别数）上做单变量分类                                |
| 方法 | 1NN-ED、1NN-DTW（带窗口）、MiniRocket、MultiRocket、DrCIF、WEASEL/TDE、InceptionTime |
| 评估 | 准确率、平均排名、**临界差异图**；训练/推理时间                                                |
| 协议 | 使用档案提供的默认划分；另做多次重采样（保持类别比例）                                               |
| 交付 | 汇总表、CD 图、时间-精度散点图、方法选型结论                                                  |

## 分步流程

| 步骤     | 内容                                         | 要点                                                                                                                                                 |
| ------ | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 数据   | 下载数据集；检查长度、类别数、训练样本数                       | 注意**样本很少**的数据集方差大                                                                                                                                  |
| 2 预处理  | 逐序列 z 归一化（部分数据已归一化）；不等长序列补齐或使用支持变长的方法      | 不要用测试集统计量                                                                                                                                          |
| 3 基线   | 1NN-ED 与 1NN-DTW；DTW 窗口用训练集留一交叉验证选择        | 见 [DTW 算法与约束](1337_ML_Tasks_TimeSeries_ML_DTWAlgorithm.md)                                                                                         |
| 4 主方法  | MiniRocket、MultiRocket 作为速度/精度基线           | 线性分类器正则强度做交叉验证                                                                                                                                     |
| 5 对比方法 | 区间（DrCIF）、字典（WEASEL/TDE）、深度（InceptionTime） | 见 [区间方法 CIF 与 DrCIF](1344_ML_Tasks_TimeSeries_ML_IntervalClassifiers.md)、[字典方法 TDE 与 WEASEL](1345_ML_Tasks_TimeSeries_ML_DictionaryClassifiers.md) |
| 6 汇总   | 各数据集准确率 → 平均排名 → 统计检验                      | 见 [UCR UEA 评估协议与 CD 图](1531_ML_Tasks_TimeSeries_Classification_EvalProtocol.md)                                                                    |
| 7 成本   | 记录训练/推理时间与内存                               | 时间-精度折中                                                                                                                                            |

## 统计比较

多数据集、多方法的标准做法是 **Friedman 检验 + 事后检验**，并用 **CD 图**可视化：

$$ \\text{CD}=q\_\\alpha\\sqrt{\\frac{k(k+1)}{6N}} $$

其中 $k$ 为方法数，$N$ 为数据集数，$q\_\\alpha$ 为 Nemenyi 检验的临界值；平均排名之差超过 CD
的方法对被认为差异显著（Demšar 2006）。实践中也常用 Wilcoxon-Holm 的成对检验，详见
[Friedman Nemenyi 与 CD
图](1400_ML_Tasks_TimeSeries_Eval_FriedmanNemenyi.md)。

## 预期结果

| 观察                         | 解读           |
| -------------------------- | ------------ |
| 1NN-DTW 是强基线，但被 ROCKET 系超越 | 卷积特征比整体距离更通用 |
| MiniRocket 速度极快且排名靠前       | 默认首选基线       |
| HC2 精度最高但训练最慢              | 成本-精度折中      |
| 深度模型在小数据集上不稳定              | 样本少时容易过拟合    |
| 个别数据集上区间/字典方法领先            | 判别信息形态不同     |

## 常见坑

1.  用测试集选超参数或窗口；
2.  只报告平均准确率，不做排名与检验；
3.  忽略不同数据集样本数差异，直接把准确率平均；
4.  重采样时没有保持类别比例；
5.  不同方法使用不同预处理。

## Reference

  - [Dau et al., The UCR Time Series Archive (2018,
    arXiv 1810.07758)](https://arxiv.org/abs/1810.07758)
  - [Middlehurst et al., HIVE-COTE 2.0 (Machine Learning, 2021,
    arXiv 2104.07551)](https://arxiv.org/abs/2104.07551)
  - [Dempster, Schmidt, Webb, MiniRocket (KDD 2021,
    arXiv 2012.08791)](https://arxiv.org/abs/2012.08791)
  - [Demšar, Statistical Comparisons of Classifiers over Multiple Data
    Sets (JMLR, 2006)](https://jmlr.org/papers/v7/demsar06a.html)
