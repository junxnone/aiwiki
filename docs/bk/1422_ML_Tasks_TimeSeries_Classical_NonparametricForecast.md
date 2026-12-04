-----

| Title     | ML Tasks TimeSeries Classical NonparametricForecast    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:14:40Z`                                 |
| Updated @ | `2026-12-04T10:14:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1422) |

-----

# 非参数预测 核回归与 LOESS

参数模型（ARIMA、ETS）假设了**特定的函数形式**。当动态**非线性**、形式未知，或数据足够但没有合适的参数模型时，可以用**非参数预测**：让数据自己决定"过去如何映射到未来"。核心思路是**局部平均**：在历史中找与当前状态**相似**的情形，用它们的后续结果加权平均作为预测。本文介绍**非线性自回归的核回归/局部多项式预测**、**类比法（analog
/ 最近邻预测）**、**函数型方法**，以及它们的偏差-方差、维数灾难与适用场景。基础见 [非参数核回归与
LOESS](1366_ML_Tasks_TimeSeries_Math_KernelRegressionLOESS.md)。

## 非线性自回归（NAR）

假设 $y\_{t+1}=m(\\mathbf x\_t)+\\varepsilon\_{t+1}$，其中 $\\mathbf
x\_t=(y\_t,y\_{t-1},\\dots,y\_{t-p+1})$ 为**嵌入向量**（滞后窗口），$m(\\cdot)$ 未知。用
**Nadaraya-Watson 核估计**：

$$ \\hat m\_h(\\mathbf
x)=\\frac{\\sum\_{s=p}^{T-1}K\!\\bigl(\\lVert\\mathbf x-\\mathbf
x\_s\\rVert/h\\bigr),y\_{s+1}}{\\sum\_{s=p}^{T-1}K\!\\bigl(\\lVert\\mathbf
x-\\mathbf x\_s\\rVert/h\\bigr)} $$

其中 $K$ 为核函数，$h$ 为带宽，$\\mathbf x\_s$ 为历史嵌入向量，$y\_{s+1}$ 为其**后继值**。含义：当前状态
$\\mathbf x$ 与哪些历史状态相似，就用它们后继的加权平均做预测。**局部线性/局部二次**版本在边界更稳。

``` mermaid
flowchart LR
    A["当前窗口 嵌入向量 x"] --> B["与历史窗口 计算 距离"]
    B --> C["核权重 越近越大"]
    C --> D["对 历史窗口的 后继值 加权平均"]
    D --> E["预测 下一步 或 多步"]
```

图中：把当前状态与历史相似状态比较，加权其后续。结论：这是 kNN 预测的**平滑版本**，本质是"历史重演"。

## 类比法与最近邻预测

**类比法（analogue forecasting）**：取与当前窗口最相似的 $k$ 个历史窗口（欧氏距离、DTW
或相关），用其后继（可调整水平）的均值/中位数：

$$ \\hat
y\_{t+h}=\\frac1k\\sum\_{j=1}^{k}\\bigl(y\_{s\_j+h}+(y\_t-y\_{s\_j})\\bigr)
$$

其中 $s\_1,\\dots,s\_k$ 为最相似窗口的末端时刻，括号内第二项把历史后继**平移到当前水平**（类比 +
水平对齐）。常用于气象（天气类比）、电力负荷、需求，见 [kNN 与
DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)、[KNN](0724_ML_OML_KNN.md)。

| 类比法要点    | 说明                     |
| -------- | ---------------------- |
| 窗口长度 $p$ | 覆盖相关动态（≥ 一个周期）         |
| 相似度      | 欧氏、DTW、相关；先归一化（去水平/尺度） |
| $k$      | 越大越平滑，越小越方差大           |
| 加权       | 距离加权（核）                |
| 多步       | 直接取后继的 $h$ 步（直接策略）     |
| 水平处理     | 去均值或对齐，防止"水平不同但形状相似"错配 |

## 函数型数据方法

当把每个周期（一天、一周）视为一个**函数/曲线**（如日负荷曲线 24 点），可做**函数型预测**：

| 方法               | 说明                               |
| ---------------- | -------------------------------- |
| **函数型主成分（FPCA）** | 曲线用少数主成分表示，对主成分得分建时序模型（AR），再重构曲线 |
| **函数型核回归/最近邻**   | 用相似的"前一日曲线"预测"次日曲线"              |
| **函数型 ARH**      | 曲线值的函数自回归                        |
| 应用               | 日用电曲线、日内波动、年度季节形状                |

## 偏差-方差与维数灾难

| 问题           | 说明                                                                                      |
| ------------ | --------------------------------------------------------------------------------------- |
| **带宽 $h$**   | 小 → 方差大；大 → 偏差大；用**块交叉验证**选择，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md) |
| **嵌入维数 $p$** | $p$ 大时，高维空间里"相似窗口"稀少（维数灾难），预测方差大                                                        |
| **有效样本**     | 窗口之间高度相关，真实独立信息少                                                                        |
| **非平稳**      | 历史相似状态可能来自不同时期，关系已变                                                                     |
| **边界/外推**    | 当前状态在历史范围之外（新高/新低）时，核估计无历史可借，**不外推**                                                    |
| 对异常值         | 核估计受异常后继值影响，可用中位数/稳健权重                                                                  |

非参数方法的收敛速率是 $O(n^{-4/(4+p)})$（二阶核、$p$ 维嵌入），**随维数迅速变慢**。

## 与其他方法比较

| 方法           | 非线性   | 外推                                                            | 数据需求 | 可解释                                                                       |
| ------------ | ----- | ------------------------------------------------------------- | ---- | ------------------------------------------------------------------------- |
| ARIMA/ETS    | 线性    | 能（趋势项）                                                        | 低    | 高                                                                         |
| **核回归/类比**   | 是（局部） | **否**                                                         | 中\~高 | 高（"相似历史"）                                                                 |
| GBDT 滞后特征    | 是     | 否，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md) | 中    | 中                                                                         |
| 神经网络         | 是     | 有限                                                            | 高    | 低                                                                         |
| **TAR/STAR** | 是（门限） | 视结构                                                           | 中    | 高，见 [阈值自回归 TAR 与 STAR](1408_ML_Tasks_TimeSeries_Classical_ThresholdAR.md) |
| 高斯过程         | 是     | 视核                                                            | 低\~中 | 中，见 [高斯过程回归预测](1430_ML_Tasks_TimeSeries_ML_GaussianProcess.md)            |

## 适用与建议

| 适合                                 | 不适合        |
| ---------------------------------- | ---------- |
| 动态**非线性**且有足够**重复模式**（周期性、状态重访）的序列 | 趋势强、需外推的序列 |
| 解释需求："像历史上的哪几天"                    | 数据短        |
| 作为**非线性基线**对比                      | 高维协变量      |

实务建议：

1.  **先去趋势/季节/水平**再做类比，或在对齐水平后比较形状；
2.  与 ETS/ARIMA **组合**（非参数处理残差非线性），见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)；
3.  带宽/$k$/窗口用滚动回测调；
4.  预测区间用后继值的**经验分布**（加权分位数），或 bootstrap，见 [预测区间的
    bootstrap](1421_ML_Tasks_TimeSeries_Classical_BootstrapIntervals.md)；
5.  现代版本：用学习到的**嵌入**计算相似度，再做检索式预测，见
    [检索增强时序预测](1443_ML_Tasks_TimeSeries_Deep_RetrievalAugmented.md)。

## Reference

  - [Härdle, Applied Nonparametric Regression
    (Cambridge, 1990)](https://doi.org/10.1017/CCOL0521382483)
  - [Fan & Yao, Nonlinear Time Series: Nonparametric and Parametric
    Methods (Springer, 2003)](https://doi.org/10.1007/b97702)
  - [Farmer & Sidorowich, Predicting chaotic time series (Physical
    Review Letters, 1987)](https://doi.org/10.1103/PhysRevLett.59.845)
  - [Hyndman & Ullah, Robust forecasting of mortality and fertility
    rates: A functional data approach (Computational Statistics & Data
    Analysis, 2007)](https://doi.org/10.1016/j.csda.2006.07.028)
