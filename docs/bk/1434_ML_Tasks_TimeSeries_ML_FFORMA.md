-----

| Title     | ML Tasks TimeSeries ML FFORMA                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:39:24Z`                                 |
| Updated @ | `2026-12-05T04:39:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1434) |

-----

# FFORMA 模型自动加权

**FFORMA（Feature-based FORecast Model Averaging）**是 M4
竞赛亚军方案：对每条序列提取**时间序列特征**，用 XGBoost
学习"这条序列应该给 9 个候选统计模型分别多少权重"，最终预测是各模型预测的加权平均。它的思想是**元学习 +
预测组合**：不去押注某一个最优模型，而是学习"哪类序列适合哪类模型"。竞赛背景见 [M4 M5
竞赛复盘](1317_ML_Tasks_TimeSeries_Eval_MCompetitions.md)，组合方法见
[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## 流程

``` mermaid
flowchart LR
    S["训练序列集"] --> F["提取特征 tsfeatures"]
    S --> P["各候选模型预测 与 误差"]
    F --> X["XGBoost 元学习器"]
    P --> X
    X --> W["权重 softmax"]
    W --> C["加权组合预测"]
```

图中：左侧是历史序列，分两路——一路提取特征，一路在验证期计算每个候选模型的误差；两者共同训练元学习器，推理时仅用特征输出权重，再与候选预测加权。结论：权重由特征预测，不需要对新序列重新训练候选模型之间的选择。

## 目标函数

元学习器输出 $M$ 个模型的 softmax 权重 $w\_m(x)$，直接最小化组合预测的误差：

$$ \\min \\sum\_{i=1}^{N}\\sum\_{m=1}^{M} w\_m(x\_i),L\_{i,m},\\qquad
w\_m(x)=\\frac{e^{f\_m(x)}}{\\sum\_{k}e^{f\_k(x)}} $$

其中：

  - $N$：训练序列数；$M$：候选模型数（原论文为 9
    个，如朴素、季节朴素、ETS、ARIMA、Theta、TBATS、STLM-AR、NNETAR
    等）
  - $L\_{i,m}$：模型 $m$ 在序列 $i$ 上的预测损失（M4 用 OWA）
  - $x\_i$：序列 $i$ 的特征向量（频率、季节强度、趋势强度、ACF 系数、熵、平稳性等）
  - $f\_m(x)$：XGBoost 对模型 $m$ 的打分

## 经验与扩展

| 要点           | 说明                                                                            |
| ------------ | ----------------------------------------------------------------------------- |
| 特征           | 来自 `tsfeatures`（R）/ `tsfeatures`（Python），涵盖 STL 特征、ACF/PACF、Hurst、Lumpiness 等 |
| 与 FFORMS 的区别 | FFORMS 只**选择单个**最优模型（分类），FFORMA 学**权重**（更平滑、更稳健）                              |
| 扩展           | 可把候选扩展到深度或基础模型；也可换成神经网络元学习器                                                   |
| 局限           | 依赖足够多的、与目标相似的训练序列；序列很少时元学习不可靠                                                 |

## Reference

  - Montero-Manso, Athanasopoulos, Hyndman & Talagala, *FFORMA:
    Feature-based Forecast Model Averaging*, International Journal of
    Forecasting, 2020
  - Talagala, Hyndman & Athanasopoulos, *Meta-learning how to forecast
    time series*, Monash Working Paper, 2018
