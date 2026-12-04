-----

| Title     | ML Tasks TimeSeries Math PotentialOutcomes             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:34:05Z`                                 |
| Updated @ | `2026-12-04T09:34:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1365) |

-----

# 因果推断基础 潜在结果

预测问"会发生什么"，因果推断问"如果**我做了某件事**，会发生什么"。促销能提升销量多少？扩容能降低延迟多少？新功能上线对留存有无影响？这类**干预效应**无法从纯预测模型得到，需要因果推断框架。本文介绍
**Rubin
潜在结果框架**：基本定义、识别假设、随机实验与观察研究的区别，以及在时间序列场景（只有一条时间线、处理发生一次）里的特殊难点。具体方法见
[CausalImpact
与合成控制](1413_ML_Tasks_TimeSeries_Classical_CausalImpact.md)、[双重差分
DiD 与事件研究](1414_ML_Tasks_TimeSeries_Classical_DiffInDiff.md)。

## 潜在结果与处理效应

对单元 $i$（用户、门店、地区），处理 $W\_i\\in{0,1}$（是否受干预）。每个单元有两个**潜在结果**
$Y\_i(1),Y\_i(0)$，但**只能观测到一个**：

$$ Y\_i=W\_i,Y\_i(1)+(1-W\_i),Y\_i(0) $$

其中 $Y\_i(1)$ 是受处理时的结果，$Y\_i(0)$ 是未受处理时的结果。个体处理效应
$\\tau\_i=Y\_i(1)-Y\_i(0)$ 永远观察不到，这就是**因果推断的根本问题**（缺失的反事实）。常用估计目标：

| 估计量      | 定义                                 | 含义             |
| -------- | ---------------------------------- | -------------- |
| **ATE**  | $\\mathbb E\[Y(1)-Y(0)\]$          | 对全体的平均处理效应     |
| **ATT**  | $\\mathbb E\[Y(1)-Y(0)\\mid W=1\]$ | 对被处理者的平均效应     |
| **CATE** | $\\mathbb E\[Y(1)-Y(0)\\mid X=x\]$ | 给定特征的条件效应（个性化） |

## 识别：何时能从数据估计因果效应

**随机对照实验（RCT）**：随机分配使 $W\\perp{Y(0),Y(1)}$，于是简单的均值差就是 ATE。观察数据中则需要假设：

| 假设                 | 含义                                                 | 违反的后果          |
| ------------------ | -------------------------------------------------- | -------------- |
| **可忽略性（无混杂）**      | 给定协变量 $X$，处理分配与潜在结果独立：${Y(0),Y(1)}\\perp W\\mid X$ | 混杂偏差           |
| **重叠性（正性）**        | $0\<P(W=1\\mid X)\<1$                              | 某些人群无对照可比      |
| **SUTVA（稳定单元处理值）** | 一个单元的结果不受他人处理影响，且处理版本唯一                            | 溢出/干扰（网络、市场均衡） |
| **一致性**            | 观测结果等于所受处理对应的潜在结果                                  | 处理定义含混         |

在可忽略性下，用**倾向得分** $e(x)=P(W=1\\mid X=x)$ 做匹配/加权/分层：

$$
\\hat\\tau\_{\\text{IPW}}=\\frac1n\\sum\_{i=1}^{n}\\Bigl\[\\frac{W\_iY\_i}{e(X\_i)}-\\frac{(1-W\_i)Y\_i}{1-e(X\_i)}\\Bigr\]
$$

其中 $e(X\_i)$ 为估计的倾向得分；逆概率加权使被处理组与对照组在协变量分布上"平衡"。

## 时间序列场景的特殊性

``` mermaid
flowchart LR
    A["干预前 序列"] --> B["干预时点"]
    B --> C["干预后 序列"]
    A --> D["外推 反事实 若无干预会怎样"]
    D --> E["效应 实际 减 反事实"]
    C --> E
```

图中：用干预前数据预测干预后的反事实，与实际对比得到效应。结论：时序因果的核心是**构造可信的反事实**。

| 挑战                  | 说明               | 常见方法             |
| ------------------- | ---------------- | ---------------- |
| 只有**一条时间线**，处理只发生一次 | 无法重复实验           | 用对照序列/模型外推构造反事实  |
| **时间混杂**            | 趋势、季节、同期事件同时影响结果 | 控制季节与趋势，选对照单元    |
| **预期效应与滞后效应**       | 效应不是瞬时的          | 事件研究（效应随时间的曲线）   |
| **溢出**              | 对一个地区的干预影响邻近地区   | 选远离的对照；模型化溢出     |
| **自相关**             | 误差序列相关，标准误被低估    | HAC 标准误、置换/安慰剂检验 |
| **处理时间选择内生**        | 在"情况变差时"才干预      | 工具变量、断点设计        |

## 主要方法一览

| 方法                     | 需要的数据         | 核心假设                 | 本站文章                                                                      |
| ---------------------- | ------------- | -------------------- | ------------------------------------------------------------------------- |
| 随机实验 / A/B             | 随机分配          | 无干扰                  | [因果评估 A/B 与 Uplift](1403_ML_Tasks_TimeSeries_Eval_ABTestUplift.md)        |
| **双重差分 DiD**           | 处理组与对照组，前后期   | **平行趋势**             | [双重差分 DiD 与事件研究](1414_ML_Tasks_TimeSeries_Classical_DiffInDiff.md)        |
| **合成控制**               | 一个处理单元，多个对照单元 | 对照的加权组合能复现处理单元的干预前轨迹 | [CausalImpact 与合成控制](1413_ML_Tasks_TimeSeries_Classical_CausalImpact.md)  |
| **CausalImpact（BSTS）** | 目标 + 对照序列     | 对照不受干预影响，关系稳定        | 同上                                                                        |
| 中断时间序列（ITS）            | 干预前后一条序列      | 无同期事件，趋势外推有效         | [干预分析与传递函数模型](1412_ML_Tasks_TimeSeries_Classical_InterventionAnalysis.md) |
| 回归断点                   | 按阈值分配         | 阈值附近可比               | —                                                                         |
| 工具变量                   | 工具变量          | 相关性 + 排他性            | —                                                                         |

## 常见错误

1.  把**预测模型的特征重要性**当因果效应；
2.  用事后选择的对照单元；
3.  忽略**安慰剂检验**（在假想的干预时点上重复分析，不应得出显著效应）；
4.  干预前拟合差就报告效应；
5.  把相关性（促销期销量高）解释为促销效应，而不考虑促销是在需求旺季安排的。

## Reference

  - [Rubin, Estimating causal effects of treatments in randomized and
    nonrandomized studies (Journal of Educational
    Psychology, 1974)](https://doi.org/10.1037/h0037350)
  - [Imbens & Rubin, Causal Inference for Statistics, Social, and
    Biomedical Sciences
    (Cambridge, 2015)](https://doi.org/10.1017/CBO9781139025751)
  - [Brodersen et al., Inferring causal impact using Bayesian structural
    time-series models (Annals of Applied
    Statistics, 2015)](https://doi.org/10.1214/14-AOAS788)
  - [Abadie, Diamond, Hainmueller, Synthetic Control Methods for
    Comparative Case Studies
    (JASA, 2010)](https://doi.org/10.1198/jasa.2009.ap08746)
  - [Pearl, Causality
    (Cambridge, 2009)](https://doi.org/10.1017/CBO9780511803161)
