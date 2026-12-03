-----

| Title     | ML Tasks TimeSeries Deep MLPvsTransformer              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:53:50Z`                                 |
| Updated @ | `2026-12-03T03:53:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1281) |

-----

# MLP 与 Transformer 之争

2021\~2023 年，时间序列预测领域上演了一场耐人寻味的"论战"：Informer、Autoformer、FEDformer
等**越来越复杂的 Transformer** 不断刷新 LTSF 榜单，直到 **DLinear**（Zeng et
al., AAAI 2023）用**一层线性网络**在多数基准上击败了它们，质疑"Transformer 真的适合时间序列吗？"。随后
**PatchTST、iTransformer、TSMixer、TimeMixer** 等通过**改变 token 化方式**让
Transformer/MLP 都回到前列。这场争论的结论远比"谁赢"重要：**设计选择（token、归一化、通道策略、窗口）比骨架更关键**。

## 时间线

``` mermaid
flowchart LR
    A["2021 Informer 稀疏注意力"] --> B["2021 Autoformer 自相关"]
    B --> C["2022 FEDformer 频域"]
    C --> D["2023 DLinear 线性击败 Transformer"]
    D --> E["2023 PatchTST patch 与 通道独立"]
    E --> F["2023 iTransformer 变量 token"]
    D --> G["2023 TSMixer TimeMixer MLP 混合"]
    F --> H["2024 基础模型 Chronos TimesFM Moirai"]
```

图中：从复杂 Transformer，到线性模型的反击，再到改进 token 化的 Transformer 与 MLP
的复兴，最后到基础模型。结论：每一次进步都来自**输入表示与归一化的修正**，而不是更复杂的注意力。

## 为什么早期 Transformer 不如线性

DLinear 的论文指出：

| 观察                                     | 解释                                                                                       |
| -------------------------------------- | ---------------------------------------------------------------------------------------- |
| 增大回看窗口，Transformer 误差**不降反升**，线性模型持续下降 | 点 token 的注意力被噪声主导，难以利用长历史，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md) |
| 打乱输入顺序，Transformer 性能**几乎不变**          | 注意力是**排列不变**的，位置编码不足以保留时间顺序信息                                                            |
| 线性层按时间维度权重共享，直接保留顺序                    | 对时序的单调、周期性是**强归纳偏置**                                                                     |
| 基准数据集上趋势季节简单，且数据量有限                    | 复杂模型的容量没用上，反而过拟合，见 [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)                 |

线性模型本质：

$$ \\hat{\\mathbf y}=W\\mathbf x+\\mathbf b,\\qquad W\\in\\mathbb
R^{H\\times L} $$

其中 $\\mathbf x\\in\\mathbb R^{L}$ 为单个通道的回看序列，$\\hat{\\mathbf
y}\\in\\mathbb R^{H}$ 为预测，$W$ 为跨时间的权重（所有通道共享，即通道独立）。**DLinear**
先把序列分解为趋势与季节两部分，再各用一个线性层；**NLinear**
先减去最后一个值再线性、最后加回，用于处理分布漂移，见
[DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)。

## 后续的"修复"

| 模型                           | 修复点                                      | 骨架                                                                          |
| ---------------------------- | ---------------------------------------- | --------------------------------------------------------------------------- |
| **PatchTST**                 | **patch 化**（局部语义，缩短序列）+ **通道独立** + RevIN | Transformer，见 [PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)         |
| **iTransformer**             | **变量作 token**，注意力建模变量间关系，FFN 建模时间        | Transformer，见 [iTransformer](0639_ML_Tasks_TimeSeries_Deep_iTransformer.md) |
| **TSMixer**                  | 时间混合 MLP + 特征混合 MLP                      | 纯 MLP                                                                       |
| **TimeMixer / SOFTS / FITS** | 多尺度、低秩、频域参数极少                            | MLP / 线性                                                                    |
| **RevIN**                    | 实例归一化消除分布漂移                              | 通用，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)                    |
| **TimesNet**                 | 周期折叠成二维，用 2D 卷积                          | CNN，见 [TimesNet](0631_ML_Tasks_TimeSeries_Deep_TimesNet.md)                 |

可见：**真正让 Transformer 变好的是 token 化 + 归一化 + 通道策略**，见 [Token 化 点 token
patch token 变量
token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md)、[通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)。

## 公平比较的陷阱

| 陷阱            | 说明                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------- |
| **回看窗口不统一**   | 有的论文给自己的模型 512，给基线 96，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)                    |
| **Drop-last** | 测试集丢最后一批，使不同 batch 大小得到不同测试集，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| **超参数预算不均**   | 自家模型调参，基线用默认                                                                                            |
| **只看均值**      | 缺少多种子标准差与显著性检验，见 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)        |
| **基准过简单**     | ETT、Weather 等数据的趋势季节显著、噪声低，线性就够；不代表真实复杂场景                                                               |
| **指标在归一化空间**  | MSE/MAE 在 z-score 空间，掩盖了尺度问题，见 [MAE MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)         |
| **缺少强统计基线**   | 没有 ETS/Theta/季节朴素对比                                                                                     |

在统一实现与统一协议下，**TFB / TSLib** 等基准的结果显示：在大多数 LTSF 数据集上线性、patch Transformer
和 MLP 的差距**很小**，差异常小于种子方差，见 [Time-Series-Library
复现](1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary.md)。

## 对实践的启示

1.  **先做强简单基线**：季节朴素、线性、全局 GBDT，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)、[岭回归与
    SVR](1259_ML_Tasks_TimeSeries_ML_RidgeSVR.md)；
2.  **骨架不是第一位**：输入表示（patch/变量）、归一化、通道策略、窗口长度、训练协议更关键；
3.  模型复杂度应与**数据量与任务难度**匹配，见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)；
4.  需要**协变量/多变量依赖/零样本**时，Transformer 与基础模型的优势才真正显现，见
    [基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)；
5.  报告所有模型使用**相同协议、多种子、统计检验**，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
6.  对数据集的复杂度（趋势/季节强度、漂移）做画像，避免被过简单的基准误导，见 [时间序列的数学性质
    噪声](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)。

## 代码

``` python
import torch, torch.nn as nn

class DLinearLite(nn.Module):
    """趋势（移动平均）+ 季节（残差）各一层线性，通道共享。"""
    def __init__(self, L, H, k=25):
        super().__init__()
        self.k = k
        self.trend, self.seasonal = nn.Linear(L, H), nn.Linear(L, H)
    def forward(self, x):                                   # x: (B, L, C)
        pad = x[:, :1].repeat(1, (self.k - 1) // 2, 1), x[:, -1:].repeat(1, (self.k - 1) // 2, 1)
        xp = torch.cat([pad[0], x, pad[1]], 1)
        trend = xp.unfold(1, self.k, 1).mean(-1)            # 移动平均 (B, L, C)
        seas = x - trend
        y = self.trend(trend.permute(0, 2, 1)) + self.seasonal(seas.permute(0, 2, 1))
        return y.permute(0, 2, 1)                           # (B, H, C)
```

## Reference

  - [Zeng, Chen, Zhang, Xu, Are Transformers Effective for Time Series
    Forecasting? (AAAI 2023,
    arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)
  - [Nie et al., A Time Series is Worth 64 Words (ICLR 2023,
    arXiv 2211.14730)](https://arxiv.org/abs/2211.14730)
  - [Chen et al., TSMixer (TMLR 2023,
    arXiv 2303.06053)](https://arxiv.org/abs/2303.06053)
  - [Qiu et al., TFB: Towards Comprehensive and Fair Benchmarking of
    Time Series Forecasting Methods (VLDB 2024,
    arXiv 2403.20150)](https://arxiv.org/abs/2403.20150)
