-----

| Title     | ML Tasks TimeSeries Classification HydraRocketVariants |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:06:47Z`                                 |
| Updated @ | `2026-12-05T05:06:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1537) |

-----

# Hydra 与 ROCKET 变体

**ROCKET**
系列用**大量随机卷积核**提取特征再接线性分类器，**训练极快、精度极高**。后续变体不断在**速度、精度、多变量支持**上改进：**MiniRocket**（确定性核，更快）、**MultiRocket**（多种池化特征）、**Hydra**（把随机卷积核分成"组"，在组内**竞争**，计数每组中最匹配核的次数）。**Hydra-MultiROCKET**
是两类特征的组合，在 UCR/UEA 上达到与 HIVE-COTE 2 相当的精度，而计算代价低得多。

## 演进

| 方法                                                        | 核                     | 池化特征                             | 特点                    |
| --------------------------------------------------------- | --------------------- | -------------------------------- | --------------------- |
| ROCKET                                                    | 随机核（长度、权重、膨胀、偏置随机）    | PPV（正值比例）、最大值                    | 开创性，快                 |
| [MiniRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)   | 固定的少数核 + 确定的膨胀        | 仅 PPV                            | 约快 75 倍，几乎无精度损失       |
| [MultiRocket](1346_ML_Tasks_TimeSeries_ML_MultiRocket.md) | 同 MiniRocket 核        | 4 种池化：PPV、MPV、MIPV、LSPV；并用一阶差分表示 | 精度更高                  |
| **Hydra**                                                 | 随机核分成 $g$ 组，每组 $k$ 个核 | 组内**竞争计数**（最匹配/最不匹配）             | 与"字典方法"思想相近，补充 ROCKET |
| Hydra-MultiROCKET                                         | 两者特征拼接                | 综合                               | 精度最好之一，仍很快            |

## Hydra 的"竞争计数"

对每个输入位置，在每组内找到响应最大的核，统计"各核赢得多少次"：

$$ c\_{j}^{(g)}=\\sum\_{t}\\mathbb{1}\\Bigl\[\\ j=\\arg\\max\_{j'}\\
\\bigl(W\_{j'}^{(g)}\\ast x\\bigr)\_t\\ \\Bigr\] $$

其中：

  - $g$：核组编号；$j$：组内核编号；$W\_j^{(g)}$：第 $g$ 组第 $j$ 个随机卷积核；$\\ast$：卷积
  - $(W\_{j'}^{(g)}\\ast x)\_t$：该核在位置 $t$ 的响应；$\\arg\\max$ 选出该位置赢家
  - $c\_j^{(g)}$：核 $j$ 在整条序列上赢得的位置数，作为特征；另外也统计"最小响应"的赢家，二者共同构成特征向量

## 使用建议

| 点   | 说明                                                                                                                                                                                                                               |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 分类器 | 岭回归分类器（`RidgeClassifierCV`）或逻辑回归；特征要标准化                                                                                                                                                                                          |
| 多变量 | MultiRocket 与 Hydra 均支持，核随机选择变量子集                                                                                                                                                                                                |
| 速度  | 在 CPU 上数分钟训练整个 UCR 档案（视设备而定）                                                                                                                                                                                                     |
| 选择  | 默认先用 MiniRocket/MultiRocket 建立强基线，再试 Hydra-MultiROCKET                                                                                                                                                                           |
| 对比  | 与 [InceptionTime 与 ResNet](1535_ML_Tasks_TimeSeries_Classification_InceptionResNet.md)、[HIVE-COTE](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) 在统一协议下比较，见 [UCR UEA 评估协议](1531_ML_Tasks_TimeSeries_Classification_UCRUEAProtocol.md) |

## Reference

  - Dempster, Petitjean & Webb, *ROCKET: Exceptionally fast and accurate
    time series classification using random convolutional kernels*, Data
    Mining and Knowledge Discovery, 2020
  - Dempster, Schmidt & Webb, *MiniRocket*, KDD 2021
  - Tan, Dempster, Bergmeir & Webb, *MultiRocket: Multiple pooling
    operators and transformations for fast and effective time series
    classification*, Data Mining and Knowledge Discovery, 2022
  - Dempster, Schmidt & Webb, *Hydra: Competing convolutional kernels
    for fast and accurate time series classification*, Data Mining and
    Knowledge Discovery, 2023
