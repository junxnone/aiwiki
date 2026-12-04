-----

| Title     | ML Tasks TimeSeries Classical CausalImpact             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:28Z`                                 |
| Updated @ | `2026-12-04T10:07:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1413) |

-----

# CausalImpact 与合成控制

评估一次干预（营销活动、政策、功能上线）对**一个地区/一个产品**的影响，常常没有随机对照组——只有一条处理序列和若干**未受干预的对照序列**。**合成控制（Synthetic
Control）**与
**CausalImpact（BSTS）**用对照序列**构造处理单元的反事实**（"如果没有干预，会怎样"），再与实际值比较得到效应。两者思想相通：用干预**前**的数据学习"目标与对照的关系"，外推到干预**后**。因果框架见
[因果推断基础 潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md)，模型基础见
[贝叶斯结构时间序列
BSTS](1410_ML_Tasks_TimeSeries_Classical_BayesianStructuralTS.md)。

## 合成控制

设有 1 个处理单元与 $J$ 个对照单元（donor pool），干预在 $T\_0$ 之后。合成控制用**非负且和为 1** 的权重
$\\mathbf w$ 组合对照单元，使其在干预前尽量匹配处理单元：

$$ \\hat{\\mathbf w}=\\arg\\min\_{\\mathbf w}\\ \\sum\_{t\\le
T\_0}\\Bigl(y\_{1,t}-\\sum\_{j=2}^{J+1}w\_j,y\_{j,t}\\Bigr)^{2}\\quad\\text{s.t.}\\
w\_j\\ge0,\\ \\sum\_jw\_j=1 $$

其中 $y\_{1,t}$ 为处理单元，$y\_{j,t}$ 为第 $j$ 个对照单元（也可匹配预测变量而不仅是结果）。**反事实与效应**：

$$ \\hat y^{(0)}*{1,t}=\\sum\_j\\hat w\_jy*{j,t},\\qquad
\\hat\\tau\_t=y\_{1,t}-\\hat y^{(0)}\_{1,t},\\ \\ t\>T\_0 $$

非负且和为 1 的约束使合成单元落在对照单元的**凸包**内，**避免外推**，权重稀疏可解释（"合成的加州 = 0.4 犹他 + 0.3
内华达 + …"）。

## 推断：安慰剂（置换）检验

没有随机性，不能直接用标准误。**安慰剂检验**：对每个对照单元**假装**它被处理，重复整个流程得到"安慰剂效应"，看真实效应在分布中的位置：

$$ p=\\frac{\#{j:\\ R\_j\\ge R\_1}}{J+1},\\qquad
R\_j=\\frac{\\text{RMSPE}*{\\text{post}}(j)}{\\text{RMSPE}*{\\text{pre}}(j)}
$$

其中 $\\text{RMSPE}\_{\\text{pre/post}}$ 为干预前/后的均方根预测误差，$R\_j$
为后/前比（衡量干预后偏离相对于干预前拟合）；若处理单元的比值在所有单元中最大，则
$p=1/(J+1)$。同时要求**干预前拟合良好**，否则结论不可信。

## CausalImpact：BSTS 反事实

**CausalImpact**（Brodersen 等 2015）：在干预前，用 BSTS 拟合 $y\_t$ 对照序列 $\\mathbf
x\_t$ 与成分（水平、季节），带 **spike-and-slab** 选择有用的对照；预测干预期的**反事实分布**。输出：

| 输出       | 含义                                                                                     |
| -------- | -------------------------------------------------------------------------------------- |
| 点效应      | 每期 $y\_t-\\hat y\_t^{(0)}$                                                             |
| 累计效应     | 干预期总和，及后验区间                                                                            |
| 相对效应     | 效应占反事实的百分比                                                                             |
| 后验尾部概率   | $P(\\text{效应}\>0\\mid\\text{数据})$                                                      |
| 回归系数 PIP | 哪些对照起作用，见 [贝叶斯结构时间序列 BSTS](1410_ML_Tasks_TimeSeries_Classical_BayesianStructuralTS.md) |

``` mermaid
flowchart LR
    A["干预前 目标 与 对照序列"] --> B["学习 关系 BSTS 或 合成权重"]
    B --> C["干预后 用对照 预测 反事实"]
    D["干预后 实际观测"] --> E["效应 实际 减 反事实"]
    C --> E
    E --> F["不确定性 后验区间 或 安慰剂检验"]
```

图中：干预前学习，干预后外推反事实并比较。结论：两方法的差别在于**如何组合对照**（凸组合 vs 贝叶斯回归）与**如何做推断**。

## 对比

| 维度    | 合成控制           | CausalImpact               |
| ----- | -------------- | -------------------------- |
| 模型    | 凸组合            | 贝叶斯结构时间序列回归                |
| 对照需求  | 多个未处理单元（地区/产品） | 一个或多个相关序列（甚至外部指标）          |
| 约束    | 非负、和为 1        | 可正可负的系数（spike-and-slab 选择） |
| 季节/趋势 | 通过匹配干预前轨迹      | 显式状态成分                     |
| 推断    | 置换/安慰剂         | 后验可信区间                     |
| 外推    | 不外推（凸包内）       | 可外推                        |
| 适合    | 少数大单元（国家、州、门店） | 时间序列指标（流量、销量），对照序列丰富       |
| 扩展    | 增广合成控制、合成 DiD  | 多对照、层次                     |

## 关键假设与检验

| 假设                | 说明              | 检验/应对              |
| ----------------- | --------------- | ------------------ |
| **对照不受干预影响（无溢出）** | 对照单元独立于处理       | 选地理/市场上隔离的对照       |
| **关系稳定**          | 干预前学到的关系在干预后仍成立 | 干预前**留出期**验证拟合；稳健性 |
| **干预前拟合良好**       | 干预前 RMSPE 小     | 拟合差则不可用            |
| 无其他同时事件           | 同期事件会混淆         | 查证事件；多对照           |
| **时点外生**          | 干预时间不是由结果决定     | 论证                 |
| 对照池足够大且多样         |                 |                    |
| 无预期效应             | 干预前行为未提前改变      | 检查干预前趋势            |

## 常见错误

1.  选了**受干预影响**的对照（如邻近门店受溢出）；
2.  干预前拟合差仍报告效应；
3.  事后挑选对照以得到想要的结果（需**预先登记**）；
4.  干预前窗口过短；
5.  忽略季节性（干预恰在促销季）；
6.  只给点估计，不报告区间/安慰剂检验；
7.  把"预测关联"当因果。

## 实务建议

1.  先做**干预前留出检验**（用干预前最后一段作伪测试）；
2.  同时用两种方法交叉验证结论；
3.  在若干**安慰剂时点**重复分析；
4.  记录对照选择与先验设定，保证可复现；
5.  能随机就随机，见 [因果评估 A/B 与
    Uplift](1403_ML_Tasks_TimeSeries_Eval_ABTestUplift.md)；全量上线时用
    DiD/合成控制，见 [双重差分 DiD
    与事件研究](1414_ML_Tasks_TimeSeries_Classical_DiffInDiff.md)。

## Reference

  - [Abadie, Diamond, Hainmueller, Synthetic Control Methods for
    Comparative Case Studies
    (JASA, 2010)](https://doi.org/10.1198/jasa.2009.ap08746)
  - [Abadie & Gardeazabal, The Economic Costs of Conflict: A Case Study
    of the Basque Country (American Economic
    Review, 2003)](https://doi.org/10.1257/000282803321455188)
  - [Brodersen et al., Inferring causal impact using Bayesian structural
    time-series models (Annals of Applied
    Statistics, 2015)](https://doi.org/10.1214/14-AOAS788)
  - [Arkhangelsky et al., Synthetic Difference-in-Differences (American
    Economic Review, 2021,
    arXiv 1812.09970)](https://arxiv.org/abs/1812.09970)
