-----

| Title     | ML Tasks TimeSeries Deep CycleNet                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:36Z`                                 |
| Updated @ | `2026-12-05T04:45:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1458) |

-----

# CycleNet 周期建模

**CycleNet** 提出**残差周期预测（Residual Cycle
Forecasting，RCF）**：用一组**可学习的周期参数**显式建模序列中稳定的周期成分，先从输入中减去周期、对**残差**做预测，再把周期加回去。这样骨干网络（线性层或浅层
MLP）只需处理去周期后的残差，能以很少参数达到强结果。思路与经典的 [STL
分解](1230_ML_Tasks_TimeSeries_Data_STL.md) 和
[季节朴素基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)
一脉相承。

## 机制

设周期长度为 $W$，可学习周期矩阵 $Q\\in\\mathbb{R}^{W\\times C}$（$C$ 为通道数），时刻 $t$
对应的相位为 $t \\bmod W$：

$$ \\tilde{x}*t=x\_t-Q*{t \\bmod W},\\qquad
\\hat{\\tilde{y}}=f\_\\theta(\\tilde{x}*{t-L+1:t}),\\qquad \\hat
y*{t+h}=\\hat{\\tilde y}*{t+h}+Q*{(t+h) \\bmod W} $$

其中：

  - $W$：周期长度（需要预先指定，如 24、168）；$Q$：每个相位、每个通道的可学习周期值，随训练全局更新
  - $f\_\\theta$：骨干预测器（单层线性或双层 MLP）
  - 周期按**绝对相位**对齐，所以同一周期参数可在整个训练与测试集中复用

## 为什么有效

| 点        | 说明                          |
| -------- | --------------------------- |
| 显式分离     | 周期是跨样本共享的"全局"信息，不必由每个窗口重复推断 |
| 去周期后更平稳  | 残差更接近平稳，线性模型就够用             |
| 参数极少     | $Q$ 只有 $W\\times C$ 个参数     |
| 可迁移到别的骨干 | RCF 可作为插件加到任意预测模型上          |

## 局限

  - 需要稳定、已知的周期；周期漂移（如节假日）靠单一 $Q$ 难以覆盖，可与
    [时间嵌入](1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding.md) 联合。
  - 与 [SparseTSF](1457_ML_Tasks_TimeSeries_Deep_SparseTSF.md)
    的区别：SparseTSF 把周期用于重排，CycleNet 把周期当作可学习的参考曲线并做残差预测。
  - 同 [RLinear 与
    NLinear](1459_ML_Tasks_TimeSeries_Deep_RLinearNLinear.md)
    一样，需要结合归一化处理分布漂移，见
    [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。

## Reference

  - Lin et al., *CycleNet: Enhancing Time Series Forecasting through
    Modeling Periodic Patterns*, NeurIPS 2024
  - Cleveland et al., *STL: A Seasonal-Trend Decomposition Procedure
    Based on Loess*, Journal of Official Statistics, 1990
