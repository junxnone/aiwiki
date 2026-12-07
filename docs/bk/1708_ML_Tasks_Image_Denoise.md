-----

| Title     | ML Tasks Image Denoise                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:31:37Z`                                 |
| Updated @ | `2026-12-07T14:59:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1708) |

-----

# 深度图像去噪

传统去噪（见 [NLM 与
BM3D](1649_CV_Denoise_NLMBM3D.md)、[小波去噪](1652_CV_Wavelet.md)）基于手工先验。深度去噪让网络从数据中学习噪声与干净图像的映射，质量与速度都更优。噪声模型见
[噪声模型](1648_CV_Noise.md)。

## 问题设定

$$ y=x+n $$

其中：

  - $y$：含噪图像（输入）；$x$：干净图像（目标）；$n$：噪声（高斯、泊松、混合）

## 代表方法

| 方法                        | 年份      | 思想                                                                      |
| ------------------------- | ------- | ----------------------------------------------------------------------- |
| DnCNN                     | 2017    | 残差学习：网络预测噪声 $n$，再用 $y-\\hat n$ 得到干净图像；BN + 17 层卷积；可用单个模型处理多个噪声级别（盲高斯去噪） |
| FFDNet                    | 2018    | 把噪声水平图作为输入通道，一个模型适用于不同噪声强度，并可空间变化                                       |
| CBDNet                    | 2019    | 噪声估计子网络 + 非盲去噪子网络，用真实噪声模型（泊松-高斯 + ISP）训练                                |
| U-Net / RIDNet            |         | 编码器–解码器结构，利用多尺度特征                                                       |
| Restormer / SwinIR        | 2021–22 | Transformer：Restormer 用跨通道的转置注意力，高效处理高分辨率                               |
| NAFNet                    | 2022    | 简化的无激活网络，参数少、速度快                                                        |
| Diffusion（DDRM、DiffBIR 等） | 2022–   | 利用扩散先验生成更自然细节                                                           |

表中展示了从残差卷积到 Transformer 和扩散模型的演进，其中 DnCNN 的残差学习技巧最具代表性。

## 训练损失

$$ \\mathcal{L}=\\frac1N\\sum\_{i}\\lVert
f\_\\theta(y\_i)-x\_i\\rVert\_1 $$

其中：

  - $f\_\\theta$：去噪网络；$y\_i,x\_i$：第 $i$ 对含噪/干净图像
  - L1 损失比 L2 产生更清晰的结果，且对异常值更稳健

## 无需干净图像的训练

获取真实干净图像很难（相机噪声无法完全消除）。自监督方法绕开这一点：

| 方法                      | 数据要求         | 原理                                         |
| ----------------------- | ------------ | ------------------------------------------ |
| Noise2Noise             | 同一场景的两张独立含噪图 | 只要噪声零均值独立，用含噪图作目标，期望上等价于以干净图作目标            |
| Noise2Void / Blind-spot | 单张含噪图        | 盲点网络：预测像素时看不到该像素本身，噪声像素独立，所以无法被“复制”，只能学到信号 |
| Neighbor2Neighbor       | 单张含噪图        | 从同一张图下采样出两个相似的子图，充当 Noise2Noise 的数据对       |

表中从上到下对数据的要求依次降低，代价是质量略低于有监督方法。

## 真实噪声：RAW 域与合成数据

  - 真实相机噪声不是简单高斯：RAW 域主要是泊松（散粒）+ 高斯（读出）噪声，经
    ISP（去马赛克、白平衡、gamma、压缩）后变得空间相关、复杂。见
    [ISP](0785_Media_Image_ISP.md)、[Bayer](0784_Media_Image_Bayer.md)。
  - 在 RAW 域去噪效果更好（噪声分布简单），再送入 ISP。常见做法：在 RAW 域用泊松-高斯模型合成训练数据，参数从相机标定中得到。
  - 真实数据集：SIDD（智能手机）、DND、PolyU，用多张对齐图平均得到“干净”参考。
  - 视频去噪：利用时域冗余（FastDVDnet、VRT）。

## 评价与注意

PSNR、SSIM
用于评价；去噪过度会抹掉纹理，需要权衡。部署时注意：深度去噪可能引入伪影或改变细节，对测量、缺陷检测这类任务要评估对下游精度的影响。

## Reference

  - [Zhang et al., Beyond a Gaussian Denoiser: Residual Learning of Deep
    CNN for Image Denoising (DnCNN)](https://arxiv.org/abs/1608.03981)
  - [Lehtinen et al., Noise2Noise](https://arxiv.org/abs/1803.04189)
  - [Krull et al., Noise2Void](https://arxiv.org/abs/1811.10980)
  - [Zamir et al., Restormer](https://arxiv.org/abs/2111.09881)
