-----

| Title     | ML Tasks TimeSeries Deep TimeBridge                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:48:23Z`                                 |
| Updated @ | `2026-12-05T04:48:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1463) |

-----

# TimeBridge

**TimeBridge**
关注一个被忽视的问题：**非平稳性**。它既带来虚假的相关（短期里变量看似相关，长期里并无联系），也包含真实有用的**协整**关系。TimeBridge
把二者分开处理：**短期**用"积分注意力"去除非平稳造成的伪相关，**长期**用"协整注意力"保留真正的长期均衡关系，从而"桥接"两种时间尺度。

## 核心模块

| 模块                            | 针对尺度 | 做法                                |
| ----------------------------- | ---- | --------------------------------- |
| 积分注意力（Integrated Attention）   | 短期   | 在 patch 内/短期窗口里建模依赖，同时缓解非平稳导致的伪相关 |
| 协整注意力（Cointegrated Attention） | 长期   | 在**保持非平稳信息**的前提下，建模变量间长期均衡（协整）关系  |
| 输入—输出尺度                       | 多尺度  | 先切分小 patch 做短期，再下采样得到长期 token     |

## 背景：协整

两个非平稳序列若存在线性组合是平稳的，就称它们协整：

$$ x\_t\\sim I(1),\\ y\_t\\sim I(1),\\qquad z\_t=y\_t-\\beta x\_t\\sim
I(0) $$

其中：

  - $I(1)$：一阶单整，差分一次后平稳；$I(0)$：平稳序列
  - $\\beta$：协整系数；$z\_t$：均衡误差，围绕均值波动，使两序列"长期同步"
  - 因此对非平稳序列**不能一味做差分/归一化**，否则会抹掉协整信息，见 [协整与
    VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)

## 意义与注意

1.  这是把经典计量经济学思想（协整）接入深度模型的一例，与 [Non-stationary
    Transformer](0669_ML_Tasks_TimeSeries_Deep_NonstationaryTransformer.md)
    的"去平稳化"形成对照。
2.  使用 RevIN 等归一化时需要留意是否抹掉长期关系，见
    [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。
3.  适合多变量、变量间存在长期联动的数据（能源、经济、金融）；单变量或变量独立的数据收益有限。

## Reference

  - Liu et al., *TimeBridge: Non-Stationarity Matters for Long-term Time
    Series Forecasting*, ICML 2025
  - Engle & Granger, *Co-integration and Error Correction*,
    Econometrica, 1987
