-----

| Title     | ML Tasks TimeSeries Data PeriodDetection               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:53:24Z`                                 |
| Updated @ | `2026-12-04T09:53:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1391) |

-----

# 周期检测与季节长度估计

季节周期 $m$ 是时序建模的关键输入：ETS/SARIMA 需要 $m$，STL 需要 $m$，傅里叶特征需要周期，季节朴素基线需要
$m$，patch 长度与回看窗口也依赖周期。大多数时候周期来自业务常识（日 24、周
7），但**未知周期、多重周期、周期随时间漂移、周期非整数**的情况也常出现。本文介绍**周期检测**的方法：自相关、周期图（FFT）、Lomb-Scargle、倒谱、基于模型的方法，以及**多周期与不稳定周期**的处理与验证。

## 方法一：自相关函数（ACF）

对周期为 $m$ 的序列，ACF 在滞后 $m,2m,\\dots$ 处出现峰值：

$$ \\hat\\rho(k)=\\frac{\\sum\_{t=k+1}^{T}(y\_t-\\bar y)(y\_{t-k}-\\bar
y)}{\\sum\_{t=1}^{T}(y\_t-\\bar y)^{2}} $$

其中 $k$ 为滞后。**做法**：先**去趋势**（或差分），再找 ACF
的显著局部极大，第一个显著峰的滞后即周期估计。**优点**直观；**缺点**：趋势会抬高所有滞后的
ACF；多周期叠加时峰值复杂；峰宽取决于噪声。见
[自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)。

## 方法二：周期图与 FFT

对序列做 DFT，周期图 $I(f\_j)=\\frac1T\\lvert\\sum\_t y\_te^{-i2\\pi
f\_jt}\\rvert^2$。**主频率**对应周期 $m=1/f\_{\\max}$：

$$ \\hat m=\\frac{1}{\\hat f^{\\ast}},\\qquad \\hat
f^{\\ast}=\\arg\\max\_{f\_j\\in(0,0.5\]}I(f\_j) $$

其中 $f\_j=j/T$，频率分辨率
$1/T$，因此**周期分辨率有限**：长周期（接近序列长度的一半）估计粗糙。提高精度：补零插值、使用窗函数减少泄漏、对数据去趋势。显著性检验：Fisher
g 检验（最大峰是否显著高于白噪声）。见
[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。

## 方法三：不规则采样——Lomb-Scargle

时间戳不规则时 FFT 不适用。**Lomb-Scargle 周期图**对不均匀采样拟合正弦：

$$
P(\\omega)=\\frac{1}{2}\\Biggl\[\\frac{\\bigl(\\sum\_ty\_t\\cos\\omega(t-\\tau)\\bigr)^{2}}{\\sum\_t\\cos^{2}\\omega(t-\\tau)}+\\frac{\\bigl(\\sum\_ty\_t\\sin\\omega(t-\\tau)\\bigr)^{2}}{\\sum\_t\\sin^{2}\\omega(t-\\tau)}\\Biggr\]
$$

其中 $\\tau$ 由 $\\tan(2\\omega\\tau)=\\dfrac{\\sum\\sin2\\omega
t}{\\sum\\cos2\\omega t}$
确定，使结果等价于最小二乘拟合正弦。**应用**：天文光变曲线、事件序列、缺失多的传感器数据。

## 方法四：基于模型与信息准则

| 方法             | 做法                                                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **试验-验证**      | 对候选 $m$ 拟合季节模型（如 STL 季节强度或傅里叶回归），选 AIC/交叉验证最优                                                                                  |
| **季节强度**       | STL 分解后 $F\_S=\\max(0,1-\\text{Var}(R)/\\text{Var}(S+R))$，取使 $F\_S$ 最大的 $m$，见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md) |
| **自动选择**       | `find_frequency` 类函数结合 ACF/周期图                                                                                                 |
| **倒谱/平方差函数**   | 基音检测式的方法（AMDF）：$D(k)=\\sum\_t(y\_t-y\_{t-k})^2$ 的极小点                                                                           |
| **Autoperiod** | 周期图候选 + ACF 验证，抑制伪峰                                                                                                            |
| **多周期**        | 依次拟合并去除最强周期，再检测下一个（类似 MSTL，见 [X-13 与 MSTL 分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md)）                                       |

AMDF 判据：周期 $m$ 使 $D(m)$ 接近 0，$D(k)=\\frac1{T-k}\\sum\_{t=k+1}^{T}\\lvert
y\_t-y\_{t-k}\\rvert$ 在 $k=m,2m,\\dots$ 出现谷。

``` mermaid
flowchart TD
    A["序列"] --> B["去趋势 或 差分"]
    B --> C["周期图 FFT 或 Lomb-Scargle 候选周期"]
    B --> D["ACF 或 AMDF 验证"]
    C --> E["交叉确认 保留一致候选"]
    D --> E
    E --> F["用 季节强度 或 回测 验证"]
    F --> G["确定 周期 可为 多个"]
```

图中：先用频域给候选，再用时域（ACF/AMDF）确认，最后以季节强度或回测验证。结论：**多种方法交叉确认**比单一方法可靠。

## 常见难点

| 难点          | 表现                      | 处理                                                                             |
| ----------- | ----------------------- | ------------------------------------------------------------------------------ |
| **非整数周期**   | 如年周期 365.25 天、月 30.44 天 | 用傅里叶项（允许实数周期），见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；或重采样 |
| **多重季节**    | 日 24 + 周 168 + 年 8766   | 逐一检测并联合建模，见 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)          |
| **周期漂移**    | 周期长度随时间缓慢变化（太阳黑子约 11 年） | 滑动窗口检测，或状态空间                                                                   |
| **振幅变化**    | 季节强度时变                  | 乘性/时变季节                                                                        |
| **弱周期**     | 噪声大，峰不显著                | 增加数据长度；Fisher 检验；业务先验                                                          |
| **谐波与亚谐波**  | 周期图出现 $m/2,m/3$ 的峰      | 区分基频与谐波，基频是最长的显著周期                                                             |
| **趋势与周期混淆** | 低频能量淹没                  | 去趋势                                                                            |
| **采样导致混叠**  | 真实高频被误判为低频              | 提高采样率，见 [采样率转换与抗混叠](1385_ML_Tasks_TimeSeries_Data_SampleRateConversion.md)     |
| **有限样本**    | 周期数少于 2\~3 个时不可靠        | 至少观测 2\~3 个完整周期                                                                |

## 周期与模型设置

  - 季节朴素的滞后 $=m$；
  - 回看窗口至少覆盖 $m$（建议 $2m\\sim4m$），见
    [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)；
  - patch 长度常取周期的因数；
  - 周期不确定时，**让模型学习**（傅里叶特征 + 回归）或使用对周期稳健的方法（Theta、全局模型）；
  - 检出的周期要用**回测**验证对预测的实际收益，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 实务建议

1.  先用业务常识与日历确定候选，再用数据确认；
2.  周期检测只用训练期数据，防止泄漏；
3.  报告周期置信度（峰显著性），而不是只给点估计；
4.  对每条序列检测周期可能不稳，**同类序列取共同周期**更稳。

## Reference

  - [Lomb, Least-squares frequency analysis of unequally spaced data
    (Astrophysics and Space
    Science, 1976)](https://doi.org/10.1007/BF00648343)
  - [Vlachos, Yu, Castelli, On Periodicity Detection and Structural
    Periodic Similarity
    (SDM 2005)](https://doi.org/10.1137/1.9781611972757.40)
  - [Fisher, Tests of significance in harmonic analysis (Proc. Royal
    Society A, 1929)](https://doi.org/10.1098/rspa.1929.0151)
  - [Hyndman & Athanasopoulos, FPP3 - Seasonal
    periods](https://otexts.com/fpp3/seasonal-periods.html)
