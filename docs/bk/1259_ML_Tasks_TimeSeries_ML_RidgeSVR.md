-----

| Title     | ML Tasks TimeSeries ML RidgeSVR                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:27Z`                                 |
| Updated @ | `2026-12-03T03:40:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1259) |

-----

# 岭回归与 SVR

在 GBDT 与深度学习占据舞台之前，**线性模型与核方法**是机器学习预测的基础。今天它们仍然有价值：**岭回归 / Lasso /
ElasticNet** 训练极快、可外推、可解释，是很强的基线（LTSF 论文中的 DLinear
本质上就是线性模型）；\*\*支持向量回归（SVR）\*\*则在小样本、非线性的场景里有不错的表现。它们都把序列改写为滑窗监督问题，见
[滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)。

## 线性自回归与正则化

用最近 $L$ 个观测线性预测下一步：

$$ \\hat y\_{t+1}=\\mathbf w^{\\top}\\mathbf x\_t+b,\\qquad \\mathbf
x\_t=(y\_t,\\dots,y\_{t-L+1}) $$

其中 $\\mathbf w$ 为权重，$b$ 为偏置。直接最小二乘（OLS）在 $L$ 大或特征共线时方差很大；加入正则化：

$$ \\text{Ridge:}\\ \\min\_{\\mathbf w}\\sum\_t\\bigl(y\_{t+1}-\\mathbf
w^{\\top}\\mathbf x\_t\\bigr)^2+\\lambda\\lVert\\mathbf
w\\rVert\_2^2,\\qquad \\text{Lasso:}\\ +\\lambda\\lVert\\mathbf
w\\rVert\_1 $$

其中：

  - $\\lambda\>0$：正则化强度，由时序交叉验证选择，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
  - **Ridge**（$L\_2$）：把权重向 0 收缩，稳定共线特征，解有闭式 $\\mathbf
    w=(X^{\\top}X+\\lambda I)^{-1}X^{\\top}\\mathbf y$；
  - **Lasso**（$L\_1$）：产生**稀疏**权重，自动选择滞后；
  - **ElasticNet**：二者混合。

| 模型           | 特点            | 适用                                                          |
| ------------ | ------------- | ----------------------------------------------------------- |
| OLS          | 无正则，易过拟合      | 特征少时                                                        |
| **Ridge**    | 稳定、快、闭式解      | 长回看窗口，多协变量                                                  |
| **Lasso**    | 稀疏，选滞后        | 想知道哪些滞后重要                                                   |
| ElasticNet   | 折中            | 共线 + 稀疏                                                     |
| 线性模型 + 傅里叶特征 | 多季节、**可外推趋势** | 见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md) |

## 线性模型为什么强

  - **可外推**：趋势项可延续，不像树模型被"天花板"限制，见
    [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)；
  - **极快**：几万条序列也可秒级拟合，适合超大规模基线；
  - **可解释**：权重就是各滞后/特征的贡献；
  - LTSF 里的 **DLinear/NLinear** 就是（分解 +）单层线性映射，在长期预测基准上击败许多复杂的
    Transformer，见 [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)；
  - 与 AR/ARIMA 的关系：线性自回归即 AR 模型的正则化版本，见
    [ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)。

## 支持向量回归（SVR）

SVR 用 **$\\epsilon$-不敏感损失**：误差在 $\\epsilon$ 以内不惩罚，以外线性惩罚，并最大化"间隔"（等价于最小化
$\\lVert\\mathbf w\\rVert^2$）：

$$ \\min\_{\\mathbf w,b,\\xi,\\xi^*}\\ \\frac12\\lVert\\mathbf
w\\rVert^2+C\\sum\_{t}(\\xi\_t+\\xi\_t^*)\\quad\\text{s.t.}\\ \\ \\lvert
y\_t-\\mathbf w^{\\top}\\phi(\\mathbf
x\_t)-b\\rvert\\le\\epsilon+\\xi\_t $$

其中：

  - $\\phi(\\cdot)$：由**核函数**隐式定义的特征映射，常用 RBF 核 $k(\\mathbf x,\\mathbf
    x')=\\exp(-\\gamma\\lVert\\mathbf x-\\mathbf x'\\rVert^2)$；
  - $\\epsilon$：不敏感带宽度；$\\xi\_t,\\xi\_t^\*$：超出带的松弛量；
  - $C$：松弛惩罚（越大拟合越紧）；$\\gamma$：RBF 带宽参数；
  - 解只由**支持向量**（落在带边界上或之外的样本）决定，对异常值较稳健。

| 方面 | 说明                                                                          |
| -- | --------------------------------------------------------------------------- |
| 优点 | 小样本表现好；核技巧处理非线性；对异常值较稳健                                                     |
| 缺点 | 训练 $O(N^2\\sim N^3)$，**样本多时很慢**；需缩放特征；超参数 $(C,\\epsilon,\\gamma)$ 敏感；不直接给概率 |
| 要点 | **必须标准化输入**；用时序 CV 调 $C,\\gamma,\\epsilon$                                  |
| 外推 | RBF 核远离训练点时回归到偏置，**也不外推趋势**                                                 |

## 其他传统机器学习模型

| 模型                | 说明                                                                |
| ----------------- | ----------------------------------------------------------------- |
| kNN               | 找历史相似窗口，取其后续的均值，见 [kNN 与 DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md) |
| 随机森林 / ExtraTrees | 树集成，鲁棒，同样不外推                                                      |
| 高斯过程              | 小数据上给出不确定性，核设计即先验（周期核、RBF 核）                                      |
| 浅层 MLP            | 非线性自回归，需归一化                                                       |

## 代码

``` python
import numpy as np
from sklearn.linear_model import RidgeCV, LassoCV
from sklearn.svm import SVR
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.model_selection import TimeSeriesSplit, GridSearchCV

# 滑窗数据 X (N, L), y (N,)
tscv = TimeSeriesSplit(n_splits=5)

ridge = make_pipeline(StandardScaler(), RidgeCV(alphas=np.logspace(-3, 3, 13), cv=tscv)).fit(Xtr, ytr)
lasso = make_pipeline(StandardScaler(), LassoCV(cv=tscv)).fit(Xtr, ytr)
selected_lags = np.flatnonzero(lasso[-1].coef_)                 # Lasso 选出的滞后

svr = GridSearchCV(
    make_pipeline(StandardScaler(), SVR(kernel="rbf")),
    {"svr__C": [1, 10, 100], "svr__gamma": ["scale", 0.01, 0.1], "svr__epsilon": [0.01, 0.1]},
    cv=tscv, scoring="neg_mean_absolute_error",
).fit(Xtr, ytr)

# 趋势 + 季节：线性回归 + 傅里叶特征，可直接外推
```

## 实务建议

1.  把 **Ridge + 傅里叶/日历特征**作为"强线性基线"，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
2.  序列分别做**标准化/差分**，见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
3.  回看窗口 $L$ 过大且数据少时，用 Lasso/Ridge 控制过拟合；
4.  SVR 只在**小规模**数据上考虑；大规模换 LightGBM，见 [LightGBM
    全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)；
5.  线性模型也能做分位数回归（`QuantReg`），见 [分位数回归与
    NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)；
6.  在 LTSF 基准上，先拿线性模型当对照，再评估复杂模型是否值得，见 [长期预测基准协议 与 Drop-last
    陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

## Reference

  - [Hoerl & Kennard, Ridge regression: biased estimation for
    nonorthogonal problems
    (Technometrics, 1970)](https://doi.org/10.1080/00401706.1970.10488634)
  - [Drucker et al., Support Vector Regression Machines
    (NeurIPS 1996)](https://papers.nips.cc/paper/1996/hash/d38901788c533e8286cb6400b40b386d-Abstract.html)
  - [Zeng et al., Are Transformers Effective for Time Series
    Forecasting? (AAAI 2023,
    arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)
  - [scikit-learn Linear
    Models](https://scikit-learn.org/stable/modules/linear_model.html)
