-----

| Title     | ML Tasks TimeSeries Causal SyntheticControl            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:15:28Z`                                 |
| Updated @ | `2026-12-05T05:15:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1567) |

-----

# 合成控制进阶

**合成控制法（Synthetic Control
Method，SCM）**用一组**未受干预的对照单元**的**加权组合**，构造"**处理单元若未受干预**"的反事实轨迹。例如评估某城市出台新政的效果：用其他城市按权重"合成"一个与该城市政策前走势高度吻合的"孪生城市"，政策后二者的差距就是效应估计。它在**少数处理单元、较长的政策前时间序列**时尤其适用。基础见
[干预效应与反事实预测](1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual.md)。

## 模型与权重

设有 $J$ 个对照单元，权重 $w=(w\_1,\\dots,w\_J)$ 在单纯形上：

$$ \\hat w=\\arg\\min\_{w}\\ \\bigl|X\_1-X\_0w\\bigr|*V^2,\\quad
\\text{s.t. }\\ w\_j\\ge0,\\ \\sum\_jw\_j=1;\\qquad
\\hat\\tau\_t=Y*{1t}-\\sum\_{j}\\hat w\_jY\_{jt}\\quad(t\>T\_0) $$

其中：

  - $X\_1$：处理单元在政策前的特征（含政策前结果的若干滞后值与协变量）；$X\_0$：对照单元的对应矩阵；$V$：特征权重矩阵（常通过交叉验证选）
  - $w\_j\\ge0,\\sum w\_j=1$：**凸组合**约束，避免外推，使合成单元落在对照单元的"凸包"内
  - $T\_0$：干预时点；$\\hat\\tau\_t$：干预后每期的效应估计 = 实际值 − 合成值

## 进阶方法

| 方法                    | 改进                                                                                 | 解决的问题        |
| --------------------- | ---------------------------------------------------------------------------------- | ------------ |
| 增强合成控制（Augmented SCM） | 在 SCM 上加岭回归修正偏差                                                                    | 政策前拟合不完美时的偏差 |
| 合成双重差分（SDID）          | 结合 SCM 的单元权重与 DiD 的时间权重                                                            | 更稳健，兼具两者优点   |
| 矩阵补全（MC-NNM）          | 把反事实视为矩阵补全问题，见 [低秩与矩阵补全](1551_ML_Tasks_TimeSeries_Imputation_LowRankCompletion.md) | 多单元、多时点、交错处理 |
| 贝叶斯结构时序               | 见 [CausalImpact](1413_ML_Tasks_TimeSeries_Classical_CausalImpact.md)               | 给出后验区间       |
| 回归/正则化权重              | 允许负权重（带正则）                                                                         | 凸包条件不满足      |

## 推断：安慰剂检验

SCM 没有标准的抽样分布，用**置换/安慰剂**推断：对每个对照单元**假装**它受了处理，得到一批"安慰剂效应"，比较真实效应在其中的位置：

$$ p=\\frac{1}{J+1}\\sum\_{j=0}^{J}\\mathbb{1}\\Bigl\[\\
\\mathrm{RMSPE}^{\\text{post}}\_j/\\mathrm{RMSPE}^{\\text{pre}}\_j\\
\\ge\\
\\mathrm{RMSPE}^{\\text{post}}\_0/\\mathrm{RMSPE}^{\\text{pre}}\_0\\Bigr\]
$$

其中：

  - $j=0$ 表示真实处理单元；$\\mathrm{RMSPE}^{\\text{pre/post}}$：政策前/后的均方根预测误差
  - 用"政策后/政策前"的比值，惩罚政策前拟合本来就差的单元；$p$ 是真实效应排名的比例

## 注意事项

1.  **政策前拟合要好**：拟合差则结果不可信；政策前时期需足够长。
2.  **溢出效应**：对照单元若受到干预间接影响，会破坏有效性（SUTVA）。
3.  **别用受冲击的对照**：与处理单元同时受其他冲击的单元要剔除。
4.  常配合**留一法稳健性检验**（逐个剔除权重大的对照单元）。
5.  与 [DiD](1414_ML_Tasks_TimeSeries_Classical_DiffInDiff.md) 对比：DiD
    依赖平行趋势，SCM 通过合成匹配趋势；多个处理时点见
    [时变处理效应](1568_ML_Tasks_TimeSeries_Causal_TimeVaryingTreatment.md)。

## Reference

  - Abadie & Gardeazabal, *The Economic Costs of Conflict: A Case Study
    of the Basque Country*, American Economic Review, 2003
  - Abadie, Diamond & Hainmueller, *Synthetic Control Methods for
    Comparative Case Studies*, JASA, 2010
  - Arkhangelsky et al., *Synthetic Difference-in-Differences*, American
    Economic Review, 2021
  - Ben-Michael, Feller & Rothstein, *The Augmented Synthetic Control
    Method*, JASA, 2021
