-----

| Title     | ML Tasks TimeSeries Classification Augmentation        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:08:38Z`                                 |
| Updated @ | `2026-12-05T05:08:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1542) |

-----

# 分类数据增强

数据增强通过**对已有序列做保持标签的变换**来扩充训练集，是缓解时序分类**小样本过拟合**的最直接办法。关键在于：**增强要保持类别语义**——对图像成立的翻转，对心电可能就破坏了形态。时序增强大体分为**时域**、**频域**、**混合/生成**三类。

## 常见增强方法

| 类别 | 方法                 | 说明                                                                  |
| -- | ------------------ | ------------------------------------------------------------------- |
| 时域 | 抖动（加噪）             | 加入小幅高斯噪声，模拟测量误差                                                     |
| 时域 | 缩放 / 幅度扭曲          | 整体或平滑时变的幅度乘子                                                        |
| 时域 | 时间扭曲（time warping） | 平滑地拉伸/压缩时间轴                                                         |
| 时域 | 窗口切片 / 窗口扭曲        | 随机截取子窗口；对子窗口加速/减速                                                   |
| 时域 | 排列（permutation）    | 把序列切成若干段并打乱顺序（会破坏时间依赖，慎用）                                           |
| 频域 | 频谱扰动               | 对幅度/相位谱加扰动后逆变换                                                      |
| 混合 | Mixup / CutMix     | 两样本凸组合，标签相应混合                                                       |
| 混合 | DTW 重心平均（DBA）      | 同类样本的 DTW 加权平均生成新样本                                                 |
| 生成 | GAN / 扩散 / VAE 生成  | 见 [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md) |

**Mixup** 与 **时间扭曲**的数学形式：

$$ \\tilde x=\\lambda x\_i+(1-\\lambda)x\_j,\\ \\ \\tilde y=\\lambda
y\_i+(1-\\lambda)y\_j;\\qquad \\tilde x(t)=x\\bigl(\\varphi(t)\\bigr),\\
\\ \\varphi(t)=t+\\sum\_k a\_k B\_k(t) $$

其中：

  - $\\lambda\\sim\\mathrm{Beta}(\\alpha,\\alpha)$：混合系数；$x\_i,x\_j$：两个训练样本；$y\_i,y\_j$：对应
    one-hot 标签
  - $\\varphi(t)$：单调光滑的时间映射；$B\_k$：样条基函数；$a\_k$：随机系数（约束 $\\varphi$
    单调，避免时间倒流）
  - Mixup 产生**软标签**，需要用交叉熵的软标签版本训练

## 选择原则

1.  **与领域对齐**：传感器信号常用抖动/缩放/时间扭曲；心电要保留 P-QRS-T 的次序，不宜排列。
2.  **强度适中**：过强的增强会改变类别；用验证集选择强度。
3.  **只增强训练集**，验证/测试不增强（测试时增强 TTA 除外）。
4.  **随机组合**多种增强通常优于单一强增强，见
    [数据增强管线](1393_ML_Tasks_TimeSeries_Data_AugmentationPipeline.md)。
5.  在半监督中，弱/强增强的搭配是关键，见
    [半监督分类](1541_ML_Tasks_TimeSeries_Classification_ClsSemiSupervised.md)。

## Reference

  - Um et al., *Data Augmentation of Wearable Sensor Data for
    Parkinson's Disease Monitoring using Convolutional Neural Networks*,
    ICMI 2017
  - Iwana & Uchida, *An empirical survey of data augmentation for time
    series classification with neural networks*, PLOS ONE, 2021
  - Petitjean et al., *A global averaging method for dynamic time
    warping (DBA)*, Pattern Recognition, 2011
  - Zhang et al., *mixup: Beyond Empirical Risk Minimization*, ICLR 2018
