-----

| Title     | ML Tasks TimeSeries Finance HARRV                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:27:40Z`                                 |
| Updated @ | `2026-12-05T05:27:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1598) |

-----

# HAR-RV 已实现波动率

**已实现波动率（Realized
Variance，RV）**用**日内高频收益的平方和**直接**度量**当日波动率，比用日收益平方估计波动率**精确得多**。在此基础上，**HAR-RV（异质自回归模型）**用**日、周、月三个时间尺度**的
RV 平均来预测未来波动率。它**简单（线性回归）却难以被击败**，是波动率预测的强基线，也能近似刻画波动率的**长记忆**。风格化事实背景见
[收益率风格化事实](1597_ML_Tasks_TimeSeries_Finance_StylizedFacts.md)。

## 已实现方差

设一天内有 $M$ 个日内收益 $r\_{t,i}$：

$$ \\mathrm{RV}*t=\\sum*{i=1}^{M}r\_{t,i}^{2}\\
\\xrightarrow\[M\\to\\infty\]{}\\ \\int\_{t-1}^{t}\\sigma^{2}(s),ds $$

其中：

  - $r\_{t,i}$：第 $t$ 天第 $i$ 个日内间隔（如 5 分钟）的对数收益；$M$：每日间隔数
  - 在**无微观结构噪声**时，$M\\to\\infty$ 下 RV 收敛到**积分方差**（日内总波动）；实际中取 5
    分钟等较低频率平衡**噪声与精度**，见
    [高频数据与微观结构](1599_ML_Tasks_TimeSeries_Finance_HighFrequency.md)

## HAR-RV 模型

$$
\\mathrm{RV}\_{t+1}=\\beta\_0+\\beta\_d,\\mathrm{RV}\_t^{(d)}+\\beta\_w,\\mathrm{RV}\_t^{(w)}+\\beta\_m,\\mathrm{RV}*t^{(m)}+\\varepsilon*{t+1}
$$

其中：

  - $\\mathrm{RV}^{(d)}*t=\\mathrm{RV}*t$：昨日（日）；$\\mathrm{RV}^{(w)}*t=\\tfrac15\\sum*{j=0}^{4}\\mathrm{RV}*{t-j}$：近
    5
    天平均（周）；$\\mathrm{RV}^{(m)}*t=\\tfrac1{22}\\sum*{j=0}^{21}\\mathrm{RV}*{t-j}$：近
    22 天平均（月）
  - $\\beta$：用 OLS 估计；三个尺度对应**短期交易者、中期、长期投资者**的异质性行为
  - 虽然是线性模型，但多尺度叠加近似了**长记忆**，见
    [长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md)

## 常用扩展

| 扩展             | 做法                      | 动机                     |
| -------------- | ----------------------- | ---------------------- |
| 取对数            | 对 $\\ln\\mathrm{RV}$ 建模 | 波动率右偏，对数后更接近正态，且保证预测为正 |
| HAR-J / HAR-CJ | 分离**跳跃**成分（用双幂变差）       | 连续波动持续性强，跳跃持续性弱        |
| 半方差（SHAR）      | 区分上行/下行半方差              | 利用**杠杆效应**             |
| HARQ           | 用已实现四次幂变差调整测量误差         | 噪声大时降低对 RV 的权重         |
| 机器学习扩展         | 用 GBDT/神经网络加入更多特征       | 增益有限，需严格对比             |

## 评估与实践

1.  **损失函数要稳健**：波动率代理有噪声，用 **QLIKE** 或 MSE 评价，QLIKE 在代理有噪时仍能保证正确排序：

$$
\\mathrm{QLIKE}=\\frac1N\\sum\_{t}\\Bigl(\\frac{\\mathrm{RV}\_t}{\\hat
h\_t}-\\ln\\frac{\\mathrm{RV}\_t}{\\hat h\_t}-1\\Bigr) $$

其中：

  - $\\hat h\_t$：对 $t$
    日方差的预测；$\\mathrm{RV}\_t$：已实现方差作为真值代理；越小越好；对**低估**方差惩罚更重（风险管理更关心）

<!-- end list -->

2.  **滚动窗口**估计，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；用
    [Diebold-Mariano
    检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md) 比较模型。
3.  可与 [GARCH](1247_ML_Tasks_TimeSeries_Classical_GARCH.md) 对比：GARCH
    只用日收益，HAR 利用高频信息，通常更准。
4.  项目见
    [波动率与回测项目](1352_ML_Tasks_TimeSeries_Project_VolatilityBacktest.md)。

## Reference

  - Corsi, *A Simple Approximate Long-Memory Model of Realized
    Volatility*, Journal of Financial Econometrics, 2009
  - Andersen, Bollerslev, Diebold & Labys, *Modeling and Forecasting
    Realized Volatility*, Econometrica, 2003
  - Patton, *Volatility forecast comparison using imperfect volatility
    proxies*, Journal of Econometrics, 2011
