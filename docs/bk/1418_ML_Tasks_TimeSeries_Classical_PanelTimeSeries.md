-----

| Title     | ML Tasks TimeSeries Classical PanelTimeSeries          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:56Z`                                 |
| Updated @ | `2026-12-04T10:07:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1418) |

-----

# 面板时间序列

**面板（panel）数据**同时有**横截面维度**（$N$ 个个体：公司、门店、地区、设备）和**时间维度**（$T$
期）。面板时序分析的核心矛盾：**既要利用个体间的共性**（借力，减少估计方差），**又要保留个体差异**（异质性）。传统计量经济学发展出一套面板方法（固定效应、随机效应、动态面板、面板单位根/协整），现代预测里它对应**全局模型
+ 个体效应**。本文给出面板模型谱系、动态面板的偏误与估计、面板单位根与协整检验、预测的使用，并与全局模型的关系。

## 数据结构与基本模型

$$ y\_{it}=\\alpha\_i+\\mathbf
x\_{it}^{\\top}\\boldsymbol\\beta+\\varepsilon\_{it},\\qquad
i=1,\\dots,N,\\ t=1,\\dots,T $$

其中 $\\alpha\_i$ 为**个体效应**（不随时间变的个体特征，如门店位置），$\\boldsymbol\\beta$
为共同斜率，$\\varepsilon\_{it}$ 为误差。

| 模型                  | 对 $\\alpha\_i$ 的处理                          | 要点                                                              |
| ------------------- | ------------------------------------------- | --------------------------------------------------------------- |
| **混合 OLS**          | 所有个体共用截距                                    | 忽略异质性，有偏                                                        |
| **固定效应（FE）**        | $\\alpha\_i$ 为每个个体的参数（组内去均值或加虚拟变量）          | 一致，**吸收不随时间变的个体差异**，但无法估计时不变变量的系数                               |
| **随机效应（RE）**        | $\\alpha\_i$ 为随机变量，与 $\\mathbf x\_{it}$ 不相关 | 更有效，要求外生性；用 **Hausman 检验**比较 FE/RE                              |
| **双向固定效应**          | 个体 + 时间固定效应 $\\lambda\_t$                   | 控制共同冲击（如宏观周期）                                                   |
| **混合均值组（MG）/ 异质斜率** | 每个个体各自估计 $\\beta\_i$，再平均                    | 允许斜率异质，$T$ 要足够大                                                 |
| **混合 / 池化均值组（PMG）** | 长期系数共同、短期系数个体                               | 协整面板                                                            |
| **层次/贝叶斯面板**        | $\\alpha\_i,\\beta\_i$ 来自共同先验（部分池化）         | 见 [贝叶斯层次模型](1363_ML_Tasks_TimeSeries_Math_BayesHierarchical.md) |

## 动态面板与 Nickell 偏误

加入滞后因变量：

$$ y\_{it}=\\rho,y\_{i,t-1}+\\mathbf
x\_{it}^{\\top}\\boldsymbol\\beta+\\alpha\_i+\\varepsilon\_{it} $$

固定效应（组内去均值）估计 $\\rho$ 在**小 $T$** 时存在 **Nickell
偏误**：去均值后的滞后项与去均值后的误差相关，偏误量级约
$-\\dfrac{1+\\rho}{T-1}$（对 $\\rho\>0$ 向下偏）。当 $T$ 较小（如 \<20）而 $N$
较大时必须修正。

| 估计量                       | 思路                                       | 适用          |
| ------------------------- | ---------------------------------------- | ----------- |
| **Anderson-Hsiao**        | 一阶差分消除 $\\alpha\_i$，用 $y\_{i,t-2}$ 作工具变量 | 简单，效率低      |
| **Arellano-Bond（差分 GMM）** | 用更多滞后水平作工具                               | $N$ 大 $T$ 小 |
| **Blundell-Bond（系统 GMM）** | 同时用差分与水平方程                               | 对持续性强的序列更好  |
| **偏误修正 FE**               | 解析/自助修正 Nickell 偏误                       | $T$ 中等      |
| 异质斜率 MG                   | 对每个体单独估计                                 | $T$ 大       |

GMM 的**工具数过多**会过拟合，需限制滞后并用 **Hansen/Sargan 过度识别检验**与 AR(2) 检验诊断。

## 面板单位根与协整

当 $T$ 较大时需要检验平稳性。个体单位根检验功效低，面板版本**汇总多个体信息**以提升功效：

| 检验                       | 备择假设                        | 特点                            |
| ------------------------ | --------------------------- | ----------------------------- |
| **LLC（Levin-Lin-Chu）**   | 所有个体**同质**平稳（共同 $\\rho$）    | 假设同质                          |
| **IPS（Im-Pesaran-Shin）** | **部分**个体平稳（允许异质 $\\rho\_i$） | 对个体 ADF 取平均                   |
| Fisher 型                 | 合并个体 p 值                    | 非平衡面板                         |
| **横截面相关**                | 个体间存在共同冲击使检验失真              | **CIPS（Pesaran）**、Bai-Ng 因子方法 |
| 面板 KPSS                  | 原假设平稳                       |                               |

**面板协整**：Pedroni、Kao、Westerlund 检验长期关系；估计用
**FMOLS、DOLS、PMG**。**横截面相关**（共同因子）是面板时序的重要问题：忽略它会使检验与标准误失真，需用\*\*共同相关效应（CCE，Pesaran
2006）\*\*或因子模型，见
[动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md)。

``` mermaid
flowchart TD
    A["面板 N 个体 T 期"] --> B{"T 相对 N"}
    B -- "T 小 N 大" --> C["动态面板 GMM 或 FE 偏误修正"]
    B -- "T 大" --> D["各个体时序模型 加 均值组 MG PMG"]
    D --> E["检验 单位根 协整 横截面相关"]
    C --> F["诊断 工具有效 AR 2 检验"]
    E --> F
```

图中：按 $T$ 与 $N$ 的相对大小选方法。结论：**大 $N$ 小 $T$ 与大 $T$ 的面板是不同的世界**，方法不可混用。

## 面板预测

| 方法           | 说明                                                                                      |
| ------------ | --------------------------------------------------------------------------------------- |
| FE/动态面板预测    | 用估计的 $\\alpha\_i,\\rho,\\beta$ 递推；注意 $\\alpha\_i$ 的估计在小 $T$ 时噪声大                        |
| 层次贝叶斯        | 对短序列向总体收缩，见 [贝叶斯层次模型](1363_ML_Tasks_TimeSeries_Math_BayesHierarchical.md)               |
| **全局机器学习模型** | 把个体 ID/静态特征与滞后值一起喂给 GBDT/神经网络，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md) |
| 预测组合         | 个体模型与池化模型取平均，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)                |
| 评估           | 按个体汇报，跨个体用缩放误差汇总，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)      |

经验结论：**面板池化预测**（共享信息）通常优于逐个体独立预测，尤其当个体序列短、个体间同质性较强时；个体异质性极强时加入个体特征或分组。

## 与全局模型的对应

| 计量面板                | 机器学习全局模型           |
| ------------------- | ------------------ |
| 个体固定效应 $\\alpha\_i$ | 个体 ID 嵌入 / 静态特征    |
| 共同斜率 $\\beta$       | 共享参数               |
| 随机斜率                | 条件嵌入、分层            |
| 时间效应 $\\lambda\_t$  | 日历特征、共同因子          |
| 横截面相关               | 变量间依赖（通道混合）        |
| Nickell 偏误          | 全局模型一般不存在（但要防窗口泄漏） |

## 实务建议

1.  先画**个体序列**与**横截面分布**，判断异质性与共同冲击；
2.  $T$ 小且有滞后因变量时，**不要直接用 FE**；
3.  检验与估计都要**聚类稳健标准误**（按个体）；
4.  预测评估用**时间切分**，同一时间 cutoff 切所有个体，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
5.  先用简单池化基线（季节朴素、全局 GBDT），再上复杂的面板计量。

## Reference

  - [Baltagi, Econometric Analysis of Panel Data (6th ed.,
    Springer, 2021)](https://doi.org/10.1007/978-3-030-53953-5)
  - [Nickell, Biases in Dynamic Models with Fixed Effects
    (Econometrica, 1981)](https://doi.org/10.2307/1911408)
  - [Arellano & Bond, Some Tests of Specification for Panel Data (Review
    of Economic Studies, 1991)](https://doi.org/10.2307/2297968)
  - [Im, Pesaran, Shin, Testing for unit roots in heterogeneous panels
    (Journal of
    Econometrics, 2003)](https://doi.org/10.1016/S0304-4076%2803%2900092-7)
  - [Pesaran, Estimation and Inference in Large Heterogeneous Panels
    with a Multifactor Error Structure
    (Econometrica, 2006)](https://doi.org/10.1111/j.1468-0262.2006.00692.x)
