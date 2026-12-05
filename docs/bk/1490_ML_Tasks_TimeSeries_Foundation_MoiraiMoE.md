-----

| Title     | ML Tasks TimeSeries Foundation MoiraiMoE               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:54:31Z`                                 |
| Updated @ | `2026-12-05T04:54:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1490) |

-----

# Moirai-MoE 与 Moirai 2

**Moirai** 用"多频率 patch 投影"来处理不同采样频率的数据；**Moirai-MoE**
发现这种**人为按频率分流**并不理想：频率只是数据特性的粗糙代理，同一频率下也有很多不同模式。于是它去掉多个频率投影，改用**稀疏混合专家（MoE）**让
Transformer 在**token 级别自动专门化**。**Moirai 2** 是 Salesforce
后续发布的更新版本，面向更小、更快的 decoder-only 设计。原版见
[Moirai](0657_ML_Tasks_TimeSeries_Foundation_Moirai.md)。

## Moirai-MoE 的改动

| 方面   | Moirai                 | Moirai-MoE            |
| ---- | ---------------------- | --------------------- |
| 频率处理 | 多个输入/输出 patch 投影，按频率选择 | **单一**投影              |
| 专门化  | 靠频率分流                  | 靠 **MoE 层 token 级路由** |
| 前馈层  | 稠密 FFN                 | 稀疏 MoE FFN（Top-K 专家）  |
| 激活参数 | 全部                     | 仅被路由的专家，推理更省          |

## MoE 层

$$ y=\\sum\_{e\\in\\mathrm{Top}\\text{-}K(g(x))} g\_e(x),E\_e(x),\\qquad
g(x)=\\mathrm{softmax}(W\_g x) $$

其中：

  - $E\_e$：第 $e$ 个专家（一个小 FFN）；$g\_e(x)$：路由器给出的权重；只激活 Top-K 个专家
  - $W\_g$：路由矩阵；与
    [Pathformer](1462_ML_Tasks_TimeSeries_Deep_Pathformer.md)
    的路由思想类似，不过这里路由对象是 token，而不是 patch 尺度
  - 论文还观察到：浅层专家偏向低频/平滑 token，深层专家偏向高频/复杂 token（以论文分析为准）

## Moirai 2（概述）

Moirai 2 的公开信息显示其转向更精简的 **decoder-only** 结构、量化预测、并强调效率与在 GIFT-Eval
一类榜单上的表现；具体结构和规格请以官方论文与模型卡为准。

## 使用与评估

1.  同一模型家族的不同大小（small/base/large）应在自己的数据上做回测；见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)。
2.  MoE 的收益体现在**同等激活参数下更高精度**，部署时要注意总参数量与显存。
3.  预训练数据是
    [LOTSA](1496_ML_Tasks_TimeSeries_Foundation_LOTSA.md)，使用时注意测试集是否与其有重叠，见
    [评估污染](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)。

## Reference

  - Liu et al., *Moirai-MoE: Empowering Time Series Foundation Models
    with Sparse Mixture of Experts*, ICML 2025
  - Woo et al., *Unified Training of Universal Time Series Forecasting
    Transformers (Moirai)*, ICML 2024
  - Salesforce Moirai
    官方仓库：<https://github.com/SalesforceAIResearch/uni2ts>
