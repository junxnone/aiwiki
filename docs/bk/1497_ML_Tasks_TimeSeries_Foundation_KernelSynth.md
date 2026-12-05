-----

| Title     | ML Tasks TimeSeries Foundation KernelSynth             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:55:13Z`                                 |
| Updated @ | `2026-12-05T04:55:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1497) |

-----

# KernelSynth 合成预训练

真实时序数据稀缺且分布窄，因此**合成数据**成为基础模型预训练的重要补充。**KernelSynth** 是 Chronos
提出的合成方法：准备一个**核库（KernelBank）**，随机抽取并**用加法或乘法组合**成一个复合核，再从对应的**高斯过程先验**采样出一条合成序列。这样可以以极低成本生成**形态多样的趋势、季节与噪声组合**。

## 流程

``` mermaid
flowchart LR
    KB["核库 线性 周期 RBF Matern 有理二次"] --> S["随机抽取 j 个核"]
    S --> C["随机 加 或 乘 组合"]
    C --> G["高斯过程先验 采样一条序列"]
    G --> D["合成序列 加入预训练集"]
```

图中：从核库随机抽 $j$
个核，两两随机用加法或乘法合并，得到复合核，再从该核定义的高斯过程中采样。结论：不同的核组合对应不同的"形状先验"，采样即得到风格各异的序列。

## 组合与采样

$$ k\_{\\text{comp}}=k\_1\\ \\circ\_1\\ k\_2\\ \\circ\_2\\ \\cdots\\
\\circ\_{j-1}\\ k\_j,\\quad \\circ\\in{+,\\times},\\qquad
x\\sim\\mathcal{GP}\\bigl(0,\\ k\_{\\text{comp}}\\bigr) $$

其中：

  - $k\_i$：从 KernelBank 抽取的基础核（线性核→趋势，周期核→季节，RBF/Matérn→平滑起伏，有理二次→多尺度）
  - $\\circ$：加法表示成分叠加；乘法表示**调制**（如周期幅度随趋势变化）
  - GP 采样即在给定时间网格上对多元高斯 $\\mathcal{N}(0,K)$ 采样；核超参数（周期、长度尺度）也随机

## 作用与限制

| 方面               | 说明                                                                                                                     |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 作用               | 增加预训练多样性；提升零样本的泛化，特别是对季节/趋势结构                                                                                          |
| 与 ForecastPFN 区别 | KernelSynth 是 GP 采样，ForecastPFN 是手工设定的趋势 + 季节 + 噪声，见 [ForecastPFN](1494_ML_Tasks_TimeSeries_Foundation_ForecastPFN.md) |
| 限制               | GP 先验偏平滑，缺少**尖峰、突变、间歇、重尾**；因此要与真实数据混合                                                                                  |
| 混合比例             | 合成数据占比需要实验确定；Chronos 将其作为训练集的一部分，而非全部                                                                                  |

对核的更多理论背景见 [高斯过程回归预测](1430_ML_Tasks_TimeSeries_ML_GPR.md)；扩展律与数据配比见
[时序基础模型扩展律](1498_ML_Tasks_TimeSeries_Foundation_ScalingLaw.md)。

## Reference

  - Ansari et al., *Chronos: Learning the Language of Time Series*, TMLR
    2024
  - Duvenaud et al., *Structure Discovery in Nonparametric Regression
    through Compositional Kernel Search*, ICML 2013
