-----

| Title     | ML Tasks TimeSeries Causal DecompositionInterpretable  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:17:09Z`                                 |
| Updated @ | `2026-12-05T05:17:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1572) |

-----

# 分解式可解释预测

与其事后解释黑箱，不如**让模型本身由可解释的部件组成**。**分解式预测**把序列写成**趋势 + 季节 + （协变量效应）+
残差**，各部件单独建模与展示，业务人员可以直接看"**趋势涨了多少、周周期贡献多少、促销贡献多少**"。经典方法有
STL、Prophet；深度方法有 **N-BEATS（可解释版）**、**TFT**、**Autoformer 的序列分解**等。

## 可加分解

$$
y\_t=\\underbrace{g(t)}*{\\text{趋势}}+\\underbrace{s(t)}*{\\text{季节}}+\\underbrace{h(t)}*{\\text{节假日/事件}}+\\underbrace{\\beta^{\\top}x\_t}*{\\text{协变量}}+\\varepsilon\_t
$$

其中：

  - $g(t)$：趋势（分段线性/逻辑增长）；$s(t)$：周期成分（傅里叶级数表示）；$h(t)$：节假日或事件效应
  - $x\_t$：外生协变量；$\\beta$：对应系数，可直接解读为"协变量每增加 1
    单位的影响"；$\\varepsilon\_t$：噪声
  - 每一项可单独画图，**加性**使贡献可相加、可比较；乘法形式取对数后同样变成加法

## 代表方法

| 方法                   | 分解方式                 | 可解释性来源                                                                                                |
| -------------------- | -------------------- | ----------------------------------------------------------------------------------------------------- |
| STL / X-13           | 趋势 + 季节 + 余项         | 见 [STL](1230_ML_Tasks_TimeSeries_Data_STL.md)、[X-13 与 MSTL](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md) |
| Prophet              | 趋势 + 傅里叶季节 + 节假日     | 见 [Prophet 与可加模型](1242_ML_Tasks_TimeSeries_Classical_Prophet.md)                                      |
| N-BEATS-I            | 趋势块（多项式基）+ 季节块（傅里叶基） | 每个块输出对应成分，见 [N-BEATS](0628_ML_Tasks_TimeSeries_Deep_NBEATS.md)                                        |
| Autoformer / DLinear | 序列分解模块（移动平均）         | 趋势与季节分别预测，见 [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)                                       |
| TFT                  | 变量选择权重 + 时间注意力       | 给出变量重要性，见 [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)                                                 |
| GAM / 可加神经网络（NAM）    | 每个特征一个子网络，求和         | 每个特征的**形状函数**可直接可视化                                                                                   |

## N-BEATS 可解释版的基

趋势与季节分别用固定基展开，系数由网络预测：

$$ \\hat
y^{\\text{trend}}=\\sum\_{i=0}^{p}\\theta\_i,\\Bigl(\\tfrac{t}{H}\\Bigr)^{i},\\qquad
\\hat
y^{\\text{seas}}=\\sum\_{k=1}^{K}\\Bigl\[\\theta\_k^{c}\\cos\\tfrac{2\\pi
kt}{H}+\\theta\_k^{s}\\sin\\tfrac{2\\pi kt}{H}\\Bigr\] $$

其中：

  - $p$：多项式次数（低次保证趋势平滑）；$H$：预测长度；$t$：预测窗口内的步索引
  - $\\theta$：由网络输出的系数；$K$：傅里叶谐波数
  - 由于基是**固定且有物理含义**的，每个堆栈的输出就是对应成分的预测

## 取舍与实践

1.  **可解释 vs 精度**：可加结构限制了表达力；复杂交互（如价格 × 节假日）需要显式加入交互项。
2.  **可解释≠因果**：协变量系数反映相关性，见
    [干预效应与反事实预测](1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual.md)。
3.  分解本身要稳定：趋势/季节混淆时可能不唯一，对结果做稳健性检查。
4.  业务展示：把成分图 + 数字表放进报告，见
    [预测报告自动生成](1512_ML_Tasks_TimeSeries_Foundation_ReportGeneration.md)；事后归因见
    [特征归因 IG 与 SHAP
    时序](1570_ML_Tasks_TimeSeries_Causal_FeatureAttribution.md)。

## Reference

  - Oreshkin et al., *N-BEATS: Neural basis expansion analysis for
    interpretable time series forecasting*, ICLR 2020
  - Taylor & Letham, *Forecasting at Scale (Prophet)*, The American
    Statistician, 2018
  - Agarwal et al., *Neural Additive Models: Interpretable Machine
    Learning with Neural Nets*, NeurIPS 2021
  - Lim et al., *Temporal Fusion Transformers for Interpretable
    Multi-horizon Time Series Forecasting*, International Journal of
    Forecasting, 2021
