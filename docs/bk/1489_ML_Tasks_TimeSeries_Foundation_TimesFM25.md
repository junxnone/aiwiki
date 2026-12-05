-----

| Title     | ML Tasks TimeSeries Foundation TimesFM25               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:54:25Z`                                 |
| Updated @ | `2026-12-05T04:54:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1489) |

-----

# TimesFM 2.5

**TimesFM** 是 Google Research 的**仅解码器（decoder-only）时序基础模型**：把序列切成
patch，用类似 LLM 的下一段预测方式做**零样本预测**。**TimesFM 2.5** 是其后续版本，相比 1.0/2.0
的主要变化是**参数更少、上下文更长、支持连续分位数输出**。以下关于具体规格的描述以官方发布为准，使用前请对照模型卡。原版结构见
[TimesFM](0654_ML_Tasks_TimeSeries_Foundation_TimesFM.md)。

## 与前代的对比（概述）

| 方面    | TimesFM 1.0                      | TimesFM 2.x / 2.5  |
| ----- | -------------------------------- | ------------------ |
| 基本架构  | patch 化 decoder-only Transformer | 保持，持续精简            |
| 上下文长度 | 约 512                            | 显著增大（2.5 公开为千到万级）  |
| 输出    | 点预测 + 少量分位数头                     | 连续分位数头，可输出更长预测     |
| 频率指示  | 需要显式 frequency 输入                | 2.5 版本取消该输入，减少使用负担 |
| 协变量   | 无                                | 通过外部回归（XReg）支持协变量  |

## 预测范式

对输入 patch 序列 $p\_1,\\dots,p\_N$，模型逐个 patch 输出后续 patch，训练目标为对未来 patch
的回归与分位数损失：

$$
\\mathcal{L}=\\frac1{|\\mathcal{P}|}\\sum\_{j\\in\\mathcal{P}}\\Bigl\[\\
\\mathrm{MSE}\\bigl(\\hat
p\_{j+1},p\_{j+1}\\bigr)+\\sum\_{\\tau\\in\\mathcal{T}}\\rho\_\\tau\\bigl(p\_{j+1}-\\hat
p^{\\tau}\_{j+1}\\bigr)\\Bigr\] $$

其中：

  - $p\_j$：第 $j$ 个输入 patch（固定长度的连续点）；$\\hat p\_{j+1}$：模型对下一个 patch 的点预测
  - $\\mathcal{T}$：分位数集合；$\\rho\_\\tau(u)=\\max(\\tau
    u,(\\tau-1)u)$：分位数（pinball）损失
  - 输出 patch 比输入 patch 更长，使长期预测所需自回归步数减少

## 使用建议

1.  先在自己的数据上做零样本评估，使用
    [GIFT-Eval](1347_ML_Tasks_TimeSeries_Foundation_GIFTEval.md)
    一类基准的做法做回测，见
    [零样本评估与基准](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)。
2.  数据有强协变量（价格、促销）时，评估
    [协变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)
    的方式是否足够，必要时 [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)。
3.  警惕预训练数据与测试集重叠带来的
    [评估污染](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)。
4.  与
    [Chronos-Bolt](1495_ML_Tasks_TimeSeries_Foundation_ChronosBolt.md)、[Moirai](0657_ML_Tasks_TimeSeries_Foundation_Moirai.md)
    对比选型，见
    [选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)。

## Reference

  - Das et al., *A decoder-only foundation model for time-series
    forecasting*, ICML 2024
  - Google Research TimesFM
    官方仓库与模型卡：<https://github.com/google-research/timesfm>
