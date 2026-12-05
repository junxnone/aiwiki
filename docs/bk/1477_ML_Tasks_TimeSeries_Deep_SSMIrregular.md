-----

| Title     | ML Tasks TimeSeries Deep SSMIrregular                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:49:40Z`                                 |
| Updated @ | `2026-12-05T04:49:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1477) |

-----

# SSM 的不规则采样

状态空间模型原本是**连续时间**系统，离散化时需要一个步长
$\\Delta$。如果数据**不规则采样**（传感器掉线、临床随访、事件驱动），就不能假设等间隔。SSM
的好处是：**步长 $\\Delta\_t$ 可以随观测间隔变化**，因此天然适合不规则采样——这也是 S4/S5
在医疗、气象类任务里受青睐的原因之一。连续时间的另一条路线见 [Neural ODE
与 Neural CDE](1437_ML_Tasks_TimeSeries_Deep_NeuralODECDE.md)。

## 离散化与可变步长

连续系统 $\\dot h(t)=Ah(t)+Bx(t)$ 的零阶保持（ZOH）离散化：

$$ \\bar A\_t=\\exp(\\Delta\_t A),\\qquad \\bar B\_t=(\\Delta\_t
A)^{-1}\\bigl(\\exp(\\Delta\_t A)-I\\bigr)\\Delta\_t B,\\qquad
h\_t=\\bar A\_t h\_{t-1}+\\bar B\_t x\_t $$

其中：

  - $\\Delta\_t=t-t\_{\\text{prev}}$：第 $t$ 个观测与上一个观测的**真实时间间隔**
  - $\\bar A\_t,\\bar B\_t$：随 $\\Delta\_t$ 变化的离散转移矩阵；间隔越长，状态衰减越多
  - 这样同一组连续参数 $(A,B)$ 可以处理任意时间戳，不需要重采样或填充

## 做法与实践

| 问题    | 做法                                                  |
| ----- | --------------------------------------------------- |
| 间隔不等  | 把 $\\Delta\_t$ 直接作为输入，对每步计算 $\\bar A\_t,\\bar B\_t$ |
| 并行训练  | 等间隔时可用卷积；不规则时用并行扫描（associative scan），如 S5           |
| 缺失值   | 缺失处不更新 $x$，只做状态演化（只用 $\\bar A\_t$）；可同时输入观测掩码        |
| 多变量异步 | 变量各自有时间戳时，把每个观测视为 $(t,\\text{变量},\\text{值})$ 事件序列   |

## 与其他方法的对比

| 方法                       | 是否原生连续时间  | 备注                                                                  |
| ------------------------ | --------- | ------------------------------------------------------------------- |
| GRU-D / BRITS            | 否（用衰减项近似） | 见 [GRU-D 与 BRITS](1553_ML_Tasks_TimeSeries_Imputation_GRUDBRITS.md) |
| Neural ODE / CDE         | 是         | 求解器代价高                                                              |
| S5 / Mamba（可变 $\\Delta$） | 是         | 并行扫描，训练高效，见 [S5 与 LRU](1284_ML_Tasks_TimeSeries_Deep_S5LRU.md)      |
| Transformer + 时间嵌入       | 否         | 需要连续时间编码，见 [时间嵌入](1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding.md)   |

评估不规则采样模型需要注意**掩码协议**与缺失机制，见
[缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md)。

## Reference

  - Smith, Warrington & Linderman, *Simplified State Space Layers for
    Sequence Modeling (S5)*, ICLR 2023
  - Gu, Goel & Ré, *Efficiently Modeling Long Sequences with Structured
    State Spaces (S4)*, ICLR 2022
  - Che et al., *Recurrent Neural Networks for Multivariate Time Series
    with Missing Values*, Scientific Reports, 2018
