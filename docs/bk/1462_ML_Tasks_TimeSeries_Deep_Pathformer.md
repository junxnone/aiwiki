-----

| Title     | ML Tasks TimeSeries Deep Pathformer                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:48:17Z`                                 |
| Updated @ | `2026-12-05T04:48:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1462) |

-----

# Pathformer 多尺度

**Pathformer** 是面向时序预测的**多尺度
Transformer**：同一条序列在不同时间尺度上呈现不同模式（日内波动、周周期、长期趋势），Pathformer
把序列切成**多种 patch 大小**，并用\*\*自适应路径（adaptive
pathways）\*\*为每个输入选择最合适的尺度组合。它是
[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md) 单一 patch 大小的多尺度推广。

## 两个核心模块

| 模块                | 作用                                                                  |
| ----------------- | ------------------------------------------------------------------- |
| 多尺度 Transformer 块 | 对不同 patch 大小分别做 \*\*patch 间（粗粒度）与 patch 内（细粒度）\*\*两级注意力，同时覆盖全局与局部依赖 |
| 自适应路径             | 路由器根据输入的趋势与季节特征，选出 Top-K 个 patch 大小，并输出权重，对多个尺度的结果加权聚合              |

路径聚合可以写成稀疏的混合专家形式：

$$ y=\\sum\_{k\\in\\mathrm{Top}\\text{-}K(g(x))}
g\_k(x),\\mathrm{Block}\_{p\_k}(x) $$

其中：

  - $p\_k$：第 $k$ 个候选 patch 大小；$\\mathrm{Block}\_{p\_k}$：使用该 patch 大小的多尺度
    Transformer 块
  - $g(x)$：路由器输出的门控分数，$g\_k(x)$ 是被选中尺度的权重；只激活 Top-K 以节省计算
  - 这与 [MoE](1170_LM_Frontier_MoE.md) 的稀疏路由思想一致，只是"专家"是不同时间尺度

## 设计意义

1.  **不同序列、不同窗口适合不同粒度**：自适应选择比手工调 patch 大小更稳。
2.  多尺度同时提升精度与泛化，论文报告了跨数据集的稳定提升。
3.  局限：路由与多分支增加训练复杂度；必须在统一回看窗口、归一化协议下比较，见
    [长期预测基准协议](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

相关：多尺度混合还有 [TimeMixer](0633_ML_Tasks_TimeSeries_Deep_TimeMixer.md)，周期解耦见
[PDF 周期解耦](1464_ML_Tasks_TimeSeries_Deep_PDF.md)。

## Reference

  - Chen et al., *Pathformer: Multi-scale Transformers with Adaptive
    Pathways for Time Series Forecasting*, ICLR 2024
  - Shazeer et al., *Outrageously Large Neural Networks: The
    Sparsely-Gated Mixture-of-Experts Layer*, ICLR 2017
