-----

| Title     | ML Tasks TimeSeries Data QuantileTransform             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:53:18Z`                                 |
| Updated @ | `2026-12-04T09:53:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1390) |

-----

# 分位数变换与经验分布

很多模型（线性、神经网络、距离类方法）对输入分布敏感：**偏态、厚尾、异常值**会拉歪训练。**分位数变换**利用**经验分布函数（ECDF）**把任意分布的数据映射成均匀或正态分布，既鲁棒又不依赖参数假设。它也是**分位数预测、共形预测、异常阈值、校准**的共同基础。本文讲
ECDF 与分位数的定义、分位数变换（均匀/正态）、与 Box-Cox/标准化的比较、时序场景的**因果实现**与注意事项。

## 经验分布与分位数

给定样本 $x\_1,\\dots,x\_n$，**经验分布函数**与**经验分位数**：

$$ \\hat F\_n(x)=\\frac1n\\sum\_{i=1}^{n}\\mathbb 1\[x\_i\\le
x\],\\qquad \\hat F\_n^{-1}(p)=\\inf{x:\\hat F\_n(x)\\ge p} $$

其中 $\\hat F\_n(x)$ 为不超过 $x$ 的样本比例，$\\hat F\_n^{-1}$
为分位数函数。**Glivenko-Cantelli 定理**保证 $\\hat F\_n\\to F$
一致收敛。分位数的估计有多种插值方式（线性、最近秩等），样本少时差别明显。

## 分位数变换

把 $x$ 通过其 ECDF 映射：

$$ u=\\hat F\_n(x)\\in\[0,1\]\\quad(\\text{均匀})\\qquad
z=\\Phi^{-1}(u)\\quad(\\text{正态}) $$

其中 $\\Phi^{-1}$ 为标准正态分位数函数。$u$ 近似服从 $U(0,1)$（**概率积分变换，PIT**），$z$ 近似服从
$\\mathcal N(0,1)$。实现时对 $u$ 做裁剪 $\[\\epsilon,1-\\epsilon\]$ 避免
$\\pm\\infty$，并用**分段线性插值**把新数据映射到训练 ECDF。

``` mermaid
flowchart LR
    A["训练样本 排序 得到 ECDF"] --> B["新数据 x 用 ECDF 查表插值 得到 u"]
    B --> C["均匀 u 或 正态 z 等于 Phi 逆 u"]
    C --> D["下游模型"]
    D --> E["输出 逆变换 回原尺度 用分位数函数"]
```

图中：训练期拟合 ECDF，对新数据查表变换，预测后用逆变换还原。结论：变换是**非参数、单调**的，逆变换通过分位数函数完成。

## 与其他变换比较

| 变换                        | 做法                               | 优点                                                                     | 缺点                       |
| ------------------------- | -------------------------------- | ---------------------------------------------------------------------- | ------------------------ |
| z-score                   | $(x-\\mu)/\\sigma$               | 简单                                                                     | 对异常值/偏态敏感                |
| Min-Max                   | 线性缩放                             | 简单                                                                     | 受极值影响                    |
| 稳健标准化                     | $(x-\\text{median})/\\text{IQR}$ | 抗异常                                                                    | 不改变形状                    |
| **Box-Cox / Yeo-Johnson** | 幂变换，参数用似然估计                      | 平滑、可解释，见 [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md) | 只能近似正态，参数需估计             |
| **分位数变换**                 | ECDF                             | **任意分布 → 指定分布**，对异常值完全稳健                                               | 丢失间距信息，不连续、新数据超出训练范围时被截断 |
| 秩变换                       | 取秩                               | 同上                                                                     | 同上                       |

注意：分位数变换**压缩尾部**，极端值全被映射到边界，丢失"有多极端"的信息，对需要尾部信息的任务（极值预测、风险）不合适。

## 时间序列中的使用

| 场景            | 用法                                                                                                                |
| ------------- | ----------------------------------------------------------------------------------------------------------------- |
| **特征预处理**     | 偏态协变量（销量、价格、流量）变换后线性模型/神经网络更稳                                                                                     |
| **跨序列统一尺度**   | 对每个序列用**自己的** ECDF 变换，使不同尺度的序列可比（类似 RevIN 的非参数版）                                                                  |
| **概率校准**      | PIT 值检验预测分布是否校准：若预测分布正确，$F\_t(y\_t)$ 应服从均匀分布，见 [PIT 直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md) |
| **分位数预测**     | 分位数回归直接估计 $F^{-1}(\\tau\\mid x)$，见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)            |
| **共形预测**      | 校准得分的分位数决定区间宽度，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)                                   |
| **异常阈值**      | 分数取训练期的高分位数作阈值，见 [阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)                                  |
| **Copula 建模** | 先把各边缘变成均匀，再单独建依赖结构                                                                                                |
| **数据增强/合成**   | 变换到高斯空间生成，再逆变换                                                                                                    |

## 因果性与非平稳

时序里最大的问题是：**ECDF 用哪些数据拟合？**

1.  预测/线上：只用**截至当前**的历史（扩展或滑动窗口）拟合，不能用含未来的全样本，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
2.  **非平稳**序列（趋势、水平变化）上，固定的 ECDF
    会失效——新数据常落在训练范围外，被截断成边界值；应对：先**去趋势/差分**再变换，或用**滑动窗口
    ECDF**，见 [趋势估计与去趋势](1389_ML_Tasks_TimeSeries_Data_Detrending.md)；
3.  变换参数要**随训练更新**并版本化，保证线上线下一致，见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)；
4.  逆变换预测值时，分位数函数在尾部不可信，外推需要尾部模型（如 GPD），见 [极值理论 GEV 与
    GPD](1359_ML_Tasks_TimeSeries_Math_ExtremeValue.md)。

## 实务建议

1.  偏态严重、含异常值的特征用分位数变换；需要保留尾部信息时慎用；
2.  对每条序列分别变换 vs 全局变换：序列间尺度差异大时按序列变换；
3.  样本少时 ECDF 阶梯粗糙，可做平滑（核平滑 ECDF）；
4.  变换后的特征仍要做时序验证，不要用随机划分，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)。

## Reference

  - [Hyndman & Fan, Sample Quantiles in Statistical Packages (The
    American
    Statistician, 1996)](https://doi.org/10.1080/00031305.1996.10473566)
  - [Gneiting, Balabdaoui, Raftery, Probabilistic forecasts, calibration
    and sharpness (JRSS
    B, 2007)](https://doi.org/10.1111/j.1467-9868.2007.00587.x)
  - [Yeo & Johnson, A new family of power transformations to improve
    normality or symmetry
    (Biometrika, 2000)](https://doi.org/10.1093/biomet/87.4.954)
  - [scikit-learn
    QuantileTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.QuantileTransformer.html)
