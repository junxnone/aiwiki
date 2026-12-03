-----

| Title     | ML Tasks TimeSeries Classical DynamicFactor            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:33:45Z`                                 |
| Updated @ | `2026-12-03T03:33:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1246) |

-----

# 动态因子模型

当变量很多（几十到几百个宏观指标、数百个传感器、几千个门店）时，[VAR
向量自回归](1244_ML_Tasks_TimeSeries_Classical_VAR.md) 的参数个数 $K^2p$
会爆炸。**动态因子模型**（Dynamic Factor Model,
DFM）的思路是：**大量序列的共同波动其实由少数几个不可观测的"因子"驱动**——比如几百个经济指标背后是少数几个"经济景气"因子。先把高维数据压缩成低维因子，再让因子按
VAR 演化，既**降维**又**去噪**，是宏观"nowcasting"（即时预测）与高维时序预测的经典工具。

## 模型

观测 $K$ 个序列 $\\mathbf y\_t$，用 $r$ 个共同因子 $\\mathbf f\_t$（$r\\ll K$）表示：

$$ \\mathbf y\_t=\\boldsymbol\\Lambda,\\mathbf
f\_t+\\boldsymbol\\varepsilon\_t,\\qquad \\mathbf
f\_t=\\sum\_{i=1}^{p}\\mathbf A\_i,\\mathbf
f\_{t-i}+\\boldsymbol\\eta\_t $$

其中：

  - $\\mathbf y\_t\\in\\mathbb R^{K}$：观测（可标准化）；$\\mathbf
    f\_t\\in\\mathbb R^{r}$：潜在公共因子；
  - $\\boldsymbol\\Lambda\\in\\mathbb R^{K\\times
    r}$：**因子载荷**（每个观测序列对各因子的敏感度）；
  - $\\boldsymbol\\varepsilon\_t$：**特异成分**（idiosyncratic），每个序列自己的噪声（可含自相关）；
  - $\\mathbf A\_i$：因子的 VAR 系数，$\\boldsymbol\\eta\_t$ 因子的创新；
  - "动态"指因子**随时间有自相关/滞后依赖**，区别于静态因子分析。

这是一个**状态空间模型**：因子是状态，载荷是观测矩阵，所以可以用 Kalman 滤波估计与预测，天然处理缺失与**混合频率**，见
[状态空间与 Kalman
滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)。

``` mermaid
flowchart TD
    F["少数公共因子 f 例如 景气 通胀"] -->|"载荷 Lambda"| Y1["指标 1"]
    F --> Y2["指标 2"]
    F --> Y3["指标 3"]
    F --> Yk["指标 K"]
    E1["特异噪声"] --> Y1
    E2["特异噪声"] --> Y2
    F -->|"VAR 动态"| F
```

图中：多个观测指标共享少量因子（箭头带载荷），再各自叠加特异噪声；因子本身按 VAR
随时间演化。结论：高维数据的**主要变动**浓缩到几个因子里，预测只需预测因子再映射回各指标。

## 估计方法

| 方法                                                              | 做法                            | 特点                                                                        |
| --------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------- |
| **主成分（PCA）两步法**（Stock & Watson, 2002）                           | 对标准化数据做 PCA 得到因子，再对因子建 VAR/AR | 简单、可处理成百上千变量；一致估计；不处理缺失/混合频率，见 [PCA](0731_ML_OML_PCA.md)                  |
| **最大似然 + Kalman 滤波**（Doz, Giannone, Reichlin；Bańbura & Modugno） | 状态空间 + EM 算法                  | 处理缺失、混合频率、不规则发布时间；统计上更有效                                                  |
| 贝叶斯 DFM                                                         | 先验正则化                         | 小样本稳健                                                                     |
| 非平稳因子模型                                                         | 因子含单位根（共同趋势）                  | 与协整关系密切，见 [协整与 VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md) |

因子个数 $r$ 的选择：Bai & Ng（2002）信息准则、碎石图（scree plot，特征值拐点）、累计方差解释比例、交叉验证。

## 使用

``` python
import statsmodels.api as sm

# 动态因子：2 个因子，因子服从 VAR(2)，特异项各自 AR(1)
mod = sm.tsa.DynamicFactor(df_std, k_factors=2, factor_order=2, error_order=1)
res = mod.fit(maxiter=500, disp=False)
print(res.summary())
factors = res.factors.smoothed                       # 平滑后的因子估计（离线分析）
fc = res.forecast(steps=6)                           # 对全部序列的预测

# 更大规模：DynamicFactorMQ（混合频率、EM 算法）
from statsmodels.tsa.statespace.dynamic_factor_mq import DynamicFactorMQ
mod_mq = DynamicFactorMQ(monthly_df, factors=2, factor_orders=2)
res_mq = mod_mq.fit()

# PCA 两步法
from sklearn.decomposition import PCA
F = PCA(n_components=3).fit_transform(df_std)        # 因子；之后对 F 建 VAR
```

## 典型应用

| 应用                   | 说明                                                                                           |
| -------------------- | -------------------------------------------------------------------------------------------- |
| **Nowcasting（即时预测）** | 央行/机构用数百个月度指标估计**当季 GDP**：指标发布时间不一、含缺失与混合频率，DFM 通过 Kalman 滤波随新数据到来持续更新（纽约联储 Nowcast 即基于此类方法） |
| 宏观预测                 | 用因子作为预测变量（Stock-Watson diffusion index）                                                      |
| 金融                   | 资产收益的因子结构（APT）、风险模型                                                                          |
| 能源/气象                | 大量站点/用户的共同模式，见 [能源负荷与新能源出力预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)                   |
| 大批量时序                | 用因子作为全局特征，辅助 GBDT/深度模型                                                                       |
| 去噪与填补                | 因子重构给出缺失值估计，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)                          |

## 与其他方法对比

| 方法                                               | 变量数        | 说明                                                                   |
| ------------------------------------------------ | ---------- | -------------------------------------------------------------------- |
| [VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md) | 小（\< 10）   | 参数多，直接建模变量间关系                                                        |
| 贝叶斯 VAR（BVAR）                                    | 中（10\~100） | 收缩先验降低方差                                                             |
| **DFM**                                          | 大（几十\~数百+） | 低秩结构：少数因子驱动                                                          |
| 全局深度/GBDT                                        | 数千+        | 共享参数，无显式因子，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md) |
| 矩阵/张量分解                                          | 大          | 低秩与 DFM 同源，用于填补与预测                                                   |

深度时序里的"通道混合"与"变量 token 间注意力"（如 iTransformer）也在利用变量间的低秩共同结构，见
[通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)、[iTransformer](0639_ML_Tasks_TimeSeries_Deep_iTransformer.md)。

## 局限与注意

1.  **因子无标签含义**：旋转不唯一，解释靠载荷模式；
2.  **因子个数的选择**对结果敏感；
3.  **线性高斯假设**：对强非线性、重尾数据不足；
4.  **结构不稳定**：载荷随时间变化时需要时变载荷（TVP-DFM）；
5.  **样本要标准化**，否则方差大的变量主导因子；
6.  PCA 因子是**两阶段**估计，因子估计误差会传入预测，样本内拟合好不代表样本外好，需回测，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
7.  异常值与突变会污染因子，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)。

## Reference

  - [Stock & Watson, Forecasting using principal components from a large
    number of predictors
    (JASA, 2002)](https://doi.org/10.1198/016214502388618960)
  - [Bańbura & Modugno, Maximum likelihood estimation of factor models
    on datasets with arbitrary pattern of missing data (J. Applied
    Econometrics, 2014)](https://doi.org/10.1002/jae.2306)
  - [Bai & Ng, Determining the number of factors in approximate factor
    models
    (Econometrica, 2002)](https://doi.org/10.1111/1468-0262.00273)
  - [statsmodels - DynamicFactor /
    DynamicFactorMQ](https://www.statsmodels.org/stable/statespace.html)
