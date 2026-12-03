-----

| Title     | ML Tasks TimeSeries ML TsfreshCatch22                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:49Z`                                 |
| Updated @ | `2026-12-03T03:40:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1263) |

-----

# tsfresh 与 catch22 特征

把每条序列（或每个窗口）压缩成一个**固定长度的特征向量**，再送入普通分类器/回归器/聚类算法——这是时间序列的"**特征工程**"路线。区别于逐步滞后特征（见
[滞后 滚动
日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)，那是预测的行级特征），这里是**对整条序列做摘要**，适用于**分类、回归、聚类与异常检测**。两个代表工具：**tsfresh**（数百\~数千个特征
+ 自动选择）与 **catch22**（精选 22 个高性价比特征）。

## 基本思想

``` mermaid
flowchart LR
    S["N 条序列 或 窗口"] --> E["特征提取 统计 谱 自相关 熵"]
    E --> M["N 行乘 F 列 特征矩阵"]
    M --> SEL["特征选择 显著性检验"]
    SEL --> MOD["分类 回归 聚类 异常检测"]
```

图中：把每条序列映射为一行特征，选择显著特征后喂给通用模型。结论：**特征提取把序列问题变成表格问题**，可直接使用 GBDT 等，见
[GBDT 预测](0658_ML_Tasks_TimeSeries_ML_GBDT.md)。

## tsfresh

**tsfresh**（Time Series FeatuRe extraction based on Scalable Hypothesis
tests，Christ et al., 2018）：

  - 内置约 **60 个特征计算器**，展开成约 **700+ 个特征**（含不同参数）；
  - 特征类别：

| 类别    | 例子                                                                         |
| ----- | -------------------------------------------------------------------------- |
| 分布统计  | 均值、方差、偏度、峰度、分位数、极值、非零个数                                                    |
| 变化与差分 | 绝对变化均值、变化的方差、过零次数                                                          |
| 峰与谷   | 峰个数、最长高于均值的段                                                               |
| 自相关   | 各滞后自相关、部分自相关，见 [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)          |
| 频域    | FFT 系数、谱熵、welch 谱密度，见 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) |
| 熵与复杂度 | 样本熵、近似熵、Lempel-Ziv 复杂度、CID                                                 |
| 趋势    | 线性趋势斜率、AR 系数、CWT 系数                                                        |
| 非线性   | 时间可逆性统计量、c3                                                                |

  - **特征选择**：对每个特征与目标做**假设检验**（分类用 Kolmogorov-Smirnov / Mann-Whitney /
    Fisher 精确检验，回归用 Kendall 检验），再用 **Benjamini-Yekutieli**
    过程控制**错误发现率（FDR）**，只保留显著特征。

控制 FDR 的意义：特征数远大于样本数时，随机相关性会产生大量"伪显著"特征；FDR 控制把"选出的特征里假阳性比例"限制在目标水平以内。

## catch22

**catch22**（CAnonical Time-series CHaracteristics，Lubba et al., 2019）从
hctsa 库的 **7000+ 个特征**中，经过聚类与分类性能筛选，保留 **22 个**性价比最高、**彼此冗余最小**的特征：

| 方面  | 说明                                                                                               |
| --- | ------------------------------------------------------------------------------------------------ |
| 特征数 | 22（可再加均值、标准差 → catch24）                                                                          |
| 内容  | 分布形状、线性自相关结构、非线性自相关、熵、局部极值、尺度/拉伸性质等                                                              |
| 速度  | 极快（C 实现），比 tsfresh 小几个数量级                                                                        |
| 精度  | 在 UCR 分类上接近全库的 98% 以上（论文）                                                                        |
| 可解释 | 每个特征有明确含义                                                                                        |
| 用途  | 快速特征 + 随机森林；区间方法 CIF/DrCIF 中的子特征，见 [HIVE-COTE 与区间 字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) |

## 对比

| 工具            | 特征数             | 速度          | 选择机制       | 适合                                                                           |
| ------------- | --------------- | ----------- | ---------- | ---------------------------------------------------------------------------- |
| **tsfresh**   | 700+            | 较慢（可并行/分布式） | 假设检验 + FDR | 探索性，特征丰富，样本量不太大                                                              |
| **catch22**   | 22              | 极快          | 预先精选       | 快速基线、大规模、嵌入式                                                                 |
| hctsa         | 7700+           | 很慢（MATLAB）  | —          | 研究与特征发现                                                                      |
| TSFEL         | 60+             | 中           | —          | 传感器/信号处理，含滤波域                                                                |
| **ROCKET 家族** | 1\~5 万（随机/固定卷积） | 快           | 线性分类器正则    | 追求精度，见 [MiniRocket 与 MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md) |

## 代码

``` python
import pandas as pd
from tsfresh import extract_features, select_features
from tsfresh.utilities.dataframe_functions import impute
from tsfresh.feature_extraction import MinimalFCParameters, EfficientFCParameters

# 长格式：id（序列编号）、time、value
X = extract_features(df_long, column_id="id", column_sort="time",
                     default_fc_parameters=EfficientFCParameters(), n_jobs=4)
impute(X)                                           # 处理 NaN/inf
X_sel = select_features(X, y, fdr_level=0.05)       # FDR 控制选择，y 为每个 id 的标签

# catch22
import pycatch22
res = pycatch22.catch22_all(series.tolist(), catch24=True)
feat = dict(zip(res["names"], res["values"]))

# 训练下游模型
from lightgbm import LGBMClassifier
clf = LGBMClassifier(n_estimators=300).fit(X_sel, y)
```

## 在预测与异常检测中的使用

  - **窗口特征**：对滑窗用 tsfresh/catch22 提特征，作为异常检测或状态分类的输入，见 [PCA
    与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md)；
  - **序列画像（meta-features）**：对每条序列提取特征，用于**模型选择/路由**（哪种序列适合哪个模型），见
    [模型选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md)；
  - **聚类**：用特征向量对序列分组，见
    [聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md)；
  - **预测里的静态特征**：序列的整体统计（季节强度、趋势强度）作为全局模型的静态特征，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

## 注意事项

1.  **防泄漏**：特征选择必须在训练集内完成，再在测试集上用同样的特征，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
2.  **序列长度**不同会影响部分特征，需统一窗口或标准化；
3.  特征取值尺度差异大，线性/距离模型需标准化；
4.  tsfresh 特征多时**内存与时间开销大**，先用 `MinimalFCParameters` 或
    `EfficientFCParameters`；
5.  选出的显著特征要结合业务**解释**，避免伪相关；
6.  特征法损失了**时间顺序细节**，对依赖精确局部形状的任务不如卷积/Shapelet。

## Reference

  - [Christ, Braun, Neuffer, Kempa-Liehr, Time Series FeatuRe Extraction
    on basis of Scalable Hypothesis tests (tsfresh)
    (Neurocomputing, 2018)](https://doi.org/10.1016/j.neucom.2018.03.067)
  - [Lubba et al., catch22: CAnonical Time-series CHaracteristics
    (DMKD, 2019, arXiv 1901.10200)](https://arxiv.org/abs/1901.10200)
  - [Fulcher & Jones, hctsa: A Computational Framework for Automated
    Time-Series Phenotyping (Cell
    Systems, 2017)](https://doi.org/10.1016/j.cels.2017.10.001)
  - [tsfresh 文档](https://tsfresh.readthedocs.io/)
