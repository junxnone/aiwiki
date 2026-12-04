---
Title | ML Tasks TimeSeries ML FeatureSelection
-- | --
Created @ | `2026-12-04T10:14:45Z`
Updated @| `2026-12-04T10:14:45Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1423)

---
# 特征选择与滚动重要性

时序预测的特征空间会迅速膨胀：多个滞后、多种窗口的滚动统计、日历、协变量及其交互，轻易达到几百上千列。特征过多带来**过拟合、训练慢、线上维护成本高、泄漏风险**；特征选择能提升稳健性与可解释性。时序场景的特殊要求是：**选择过程本身必须尊重时间顺序**，否则选择偏差会让验证集虚高。本文介绍**过滤法、包裹法、嵌入法**、**滚动重要性**（随时间评估重要性稳定性）以及时序里的防泄漏要点。特征构造见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)。

## 三类方法

| 类型 | 做法 | 优缺点 |
| -- | -- | -- |
| **过滤法（filter）** | 按与目标的相关性/互信息/ANOVA 等打分，取 top-$K$ | 快，与模型无关；忽略特征交互与冗余 |
| **包裹法（wrapper）** | 用模型性能评估特征子集（前向/后向选择、RFE） | 准但贵，**易过拟合验证集** |
| **嵌入法（embedded）** | 模型训练中自带选择（Lasso、树的重要性） | 平衡效率与效果 |

### 过滤法的时序版本

| 指标 | 说明 |
| -- | -- |
| **互相关/偏自相关** | 对滞后选择，见 [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md) |
| **互信息** | 捕捉非线性，见 [信息论 熵与互信息](1361_ML_Tasks_TimeSeries_Math_InformationTheory.md) |
| **格兰杰检验** | 协变量是否有增量预测力，见 [格兰杰因果检验](1364_ML_Tasks_TimeSeries_Math_GrangerTest.md) |
| **方差阈值** | 去掉几乎常数特征 |
| **相关性聚类去冗余** | 高度相关特征只留一个（滞后之间常高度相关） |

### 嵌入法

| 方法 | 说明 |
| -- | -- |
| **Lasso / 弹性网** | 稀疏系数，见 [稀疏表示与 Lasso 路径](1374_ML_Tasks_TimeSeries_Math_SparseLasso.md) |
| **树模型重要性** | 增益（gain）、分裂次数；**偏向高基数/连续特征** |
| **排列重要性（permutation）** | 打乱某特征，看性能下降；模型无关，更可靠 |
| **SHAP 重要性** | 平均绝对 SHAP 值，见 [SHAP 与时序可解释](1424_ML_Tasks_TimeSeries_ML_SHAP.md) |

## 滚动重要性

单次拟合得到的重要性只反映**某一段数据**。在非平稳序列上，**重要性随时间变化**：节假日特征只在特定月份重要，价格特征在促销期重要。**滚动重要性**在多个**滚动窗口/起点**上重复计算：

$$
\text{Imp}_j(k)=\frac{1}{B}\sum_{b}\Bigl[L\bigl(f_k,\ \mathbf X^{(\pi_j)}_{\text{val},k}\bigr)-L\bigl(f_k,\ \mathbf X_{\text{val},k}\bigr)\Bigr]
$$

其中 $k$ 为第 $k$ 个回测折，$f_k$ 为在该折训练集上拟合的模型，$\mathbf X^{(\pi_j)}_{\text{val},k}$ 表示把验证集的特征 $j$ **随机置换**（$B$ 次重复取平均），$L$ 为验证损失。$\text{Imp}_j(k)$ 越大，特征 $j$ 越重要。

判断标准：

| 指标 | 含义 |
| -- | -- |
| **平均重要性** | 总体贡献 |
| **跨折稳定性**（变异系数、排名相关） | 重要性是否稳定；不稳定的特征可能是噪声或只在特定情形有用 |
| **符号一致性** | 对线性模型：系数符号是否稳定 |
| **负重要性** | 打乱后性能反而更好 → 特征有害/噪声 |

```mermaid
flowchart LR
    A["回测折 1 到 K 滚动起点"] --> B["每折 拟合模型 在验证集 计算排列重要性"]
    B --> C["汇总 平均与稳定性"]
    C --> D["保留 重要且稳定 的特征"]
    D --> E["最终 在 新折 上验证 选择 是否有效"]
```

图中：对每个回测折计算重要性并汇总，选择稳定特征，再用新数据验证。结论：**稳定性筛选**优于单次重要性，能减少过拟合与伪特征。

## 时序里的防泄漏

特征选择**本身会泄漏**：如果在全数据上用与目标的相关性选特征，再切分训练/验证，验证性能被高估（"选择偏差"）。

| 做法 | 说明 |
| -- | -- |
| **嵌套在回测折内** | 每个折**只用该折训练部分**做选择，再在验证部分评估，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md) |
| 选择 + 最终测试分离 | 最终测试集只评估一次 |
| 不用未来信息 | 候选特征都要满足因果（先 shift 再滚动），见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md) |
| 避免用"过强"特征 | 与目标近乎一致的特征往往是泄漏信号 |
| 记录选择流程 | 可复现 |

## 具体建议

1. **先去冗余，再做选择**：滞后特征彼此高度相关，先聚类，再选代表；
2. 对树模型用**排列重要性或 SHAP**而非默认的 gain；
3. 目标是稳健性：保留一个**较大的稳定特征集**，比极致精简更可靠；
4. 对线上成本敏感的特征（昂贵的外部数据、复杂滚动）单独评估其**边际增益**；
5. 做**消融**：移除一类特征（如所有价格相关），看性能变化，见 [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
6. 特征集随时间**定期复核**，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)；
7. 自动选择工具：Boruta（影子特征比较）、RFECV（带时序 CV）、稳定性选择。

## 注意

- 重要性高不等于因果，也不等于"必须保留"（可能被相关特征替代）；
- 重要性受**特征尺度/基数**影响（树的 gain）；
- 相关特征之间重要性被**分摊**，单个排列重要性会低估；用分组排列；
- 小数据上选择不稳定，结论需要多个折确认。

## Reference

- [Guyon & Elisseeff, An Introduction to Variable and Feature Selection (JMLR, 2003)](https://jmlr.org/papers/v3/guyon03a.html)
- [Breiman, Random Forests (Machine Learning, 2001)](https://doi.org/10.1023/A:1010933404324)
- [Kursa & Rudnicki, Feature Selection with the Boruta Package (JSS, 2010)](https://doi.org/10.18637/jss.v036.i11)
- [Meinshausen & Bühlmann, Stability Selection (JRSS B, 2010)](https://doi.org/10.1111/j.1467-9868.2010.00740.x)
- [Ambroise & McLachlan, Selection bias in gene extraction on the basis of microarray gene-expression data (PNAS, 2002)](https://doi.org/10.1073/pnas.102102699)

