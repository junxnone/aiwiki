-----

| Title     | ML Tasks TimeSeries Imputation GRUDBRITS               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:12:36Z`                                 |
| Updated @ | `2026-12-05T05:12:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1553) |

-----

# GRU-D 与 BRITS

两个模型是深度时序插补/缺失感知的奠基工作。**GRU-D**
为含缺失的多变量临床时序设计：把**缺失掩码**与**距上次观测的时间间隔**直接送入
GRU，并让**输入与隐状态随时间衰减**到经验均值。**BRITS** 则用**双向
RNN**直接**回归估计缺失值**，同时利用变量间相关性，可端到端训练。二者都不依赖"先插补再建模"的流水线。

## GRU-D：衰减机制

设 $m\_t^d\\in{0,1}$ 为变量 $d$ 在 $t$ 时刻是否观测，$\\delta\_t^d$ 为距上次观测的时间间隔：

$$ \\gamma\_t^d=\\exp\\bigl{-\\max(0,\\
w\_\\gamma^d\\delta\_t^d+b\_\\gamma^d)\\bigr},\\qquad \\hat
x\_t^d=m\_t^d
x\_t^d+(1-m\_t^d)\\bigl\[\\gamma\_{x,t}^d,x\_{t'}^d+(1-\\gamma\_{x,t}^d),\\tilde
x^d\\bigr\],\\qquad h\_{t-1}\\leftarrow\\gamma\_{h,t}\\odot h\_{t-1} $$

其中：

  - $\\gamma\\in(0,1\]$：衰减系数；间隔 $\\delta$ 越大 $\\gamma$
    越小；$w\_\\gamma,b\_\\gamma$：可学习参数
  - $x\_{t'}^d$：变量 $d$ 的**最近一次观测值**；$\\tilde x^d$：该变量的经验均值；缺失越久，输入越退回均值
  - $\\gamma\_{h,t}$：对隐状态的衰减，使"过时"的记忆被遗忘；掩码 $m\_t$ 与 $\\delta\_t$
    也作为额外输入，使模型能利用"缺失本身的信息"

## BRITS：双向回归插补

BRITS 把缺失值当作**RNN 的变量**，由前后向的状态各估一次并要求一致：

$$ \\hat x\_t=W\_x h\_{t-1}+b\_x,\\quad c\_t=m\_t\\odot
x\_t+(1-m\_t)\\odot\\hat x\_t,\\quad
\\mathcal{L}=\\underbrace{\\sum\_t\\ell\\bigl(m\_t\\odot x\_t,\\
m\_t\\odot\\hat
x\_t\\bigr)}*{\\text{观测位置重构}}+\\underbrace{\\ell*{\\text{cons}}\\bigl(\\overrightarrow{\\hat
x}\_t,\\ \\overleftarrow{\\hat x}*t\\bigr)}*{\\text{前后向一致}} $$

其中：

  - $h\_{t-1}$：RNN 隐状态；$\\hat x\_t$：对时刻 $t$
    的预测（回归）；$c\_t$：用观测值替换后的"补全向量"，作为下一步输入
  - 损失只在**观测位置**监督（缺失处没有真值）；加上前向与后向估计的一致性约束
  - 另有**特征相关**回归项，利用变量之间的关系估计缺失分量

## 对比

| 模型                                                    | 缺失处理            | 方向 | 输出                   |
| ----------------------------------------------------- | --------------- | -- | -------------------- |
| GRU-D                                                 | 衰减到均值 + 掩码/间隔输入 | 单向 | 面向**下游分类/预测**（不显式插补） |
| BRITS                                                 | 回归估计 + 双向一致     | 双向 | 显式**插补**（可同时分类）      |
| [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md) | 自注意力，掩码重构       | 双向 | 插补，并行高效              |

## 实践

1.  临床数据（如 PhysioNet 2012）上 GRU-D 是强基线；插补评估用
    [掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)。
2.  RNN 的串行计算在长序列上慢；高缺失率与长缺口下，注意力模型更稳，见
    [双向模型与填补](1454_ML_Tasks_TimeSeries_Deep_Bidirectional.md)。
3.  预测式使用见 [SSM 的不规则采样](1477_ML_Tasks_TimeSeries_Deep_SSMIrregular.md)
    的连续时间方案。

## Reference

  - Che, Purushotham, Cho, Sontag & Liu, *Recurrent Neural Networks for
    Multivariate Time Series with Missing Values*, Scientific Reports,
    2018
  - Cao et al., *BRITS: Bidirectional Recurrent Imputation for Time
    Series*, NeurIPS 2018
