-----

| Title     | ML Tasks TimeSeries Deep ModernTCN                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:44:56Z`                                 |
| Updated @ | `2026-12-05T04:44:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1451) |

-----

# ModernTCN

**ModernTCN** 把近年视觉里的"现代卷积"思想（大核深度可分离卷积，如
ConvNeXt、RepLKNet）引入时序：用**大卷积核**扩大有效感受野，同时把时间混合与通道（变量）混合解耦。它表明**纯卷积模型在长期预测上可以与
Transformer 竞争**，复兴了卷积路线。与传统膨胀卷积见
[TCN](0626_ML_Tasks_TimeSeries_Deep_TCN.md)。

## 核心设计

| 设计          | 说明                                 |
| ----------- | ---------------------------------- |
| Patchify    | 与 PatchTST 类似，把序列切成 patch，降低长度     |
| 大核深度卷积      | 每个变量的特征用大核（如 51）做时间混合，感受野等价于很长的回看  |
| 解耦的 ConvFFN | 两个 ConvFFN：一个混合**特征维**，一个混合**变量维** |
| 重参数化        | 训练时并联小核分支，推理时合并为单个大核，提高训练稳定性       |

## 感受野

一个核长为 $K$、堆叠 $L$ 层的卷积，有效感受野约为：

$$ R\\approx 1+L,(K-1) $$

其中：

  - $K$：卷积核长度（ModernTCN 取较大值）；$L$：层数
  - 膨胀卷积通过增大膨胀率 $d$ 得到 $R\\approx 1+(K-1)\\sum d\_\\ell$，而大核直接增大
    $K$，**不需要空洞**，避免网格效应

## 与其他模型对比

| 模型        | 时间混合        | 变量处理                                                                     |
| --------- | ----------- | ------------------------------------------------------------------------ |
| TCN       | 膨胀因果卷积      | 通道共享                                                                     |
| PatchTST  | 自注意力（patch） | 通道独立，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md) |
| ModernTCN | 大核深度卷积      | 单独的变量混合层                                                                 |

在 ETT、Weather 等长期预测基准上取得有竞争力的结果；但是否领先取决于评估协议，见
[长期预测基准协议](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

## Reference

  - Luo & Wang, *ModernTCN: A Modern Pure Convolution Structure for
    General Time Series Analysis*, ICLR 2024
  - Liu et al., *A ConvNet for the 2020s (ConvNeXt)*, CVPR 2022
  - Ding et al., *Scaling Up Your Kernels to 31x31 (RepLKNet)*, CVPR
    2022
