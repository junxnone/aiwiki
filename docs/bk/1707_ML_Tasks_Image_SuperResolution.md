-----

| Title     | ML Tasks Image SuperResolution                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:31:33Z`                                 |
| Updated @ | `2026-12-07T14:59:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1707) |

-----

# 图像超分辨率

超分辨率（Super-Resolution, SR）从低分辨率（LR）图像恢复高分辨率（HR）图像。它是病态问题：一张 LR 对应多个可能的
HR。

## 退化模型

$$ y=(x\\otimes k)\\downarrow\_s+n $$

其中：

  - $x$：高分辨率图像；$y$：低分辨率图像；$k$：模糊核；$\\otimes$：卷积
  - $\\downarrow\_s$：缩小 $s$ 倍的下采样；$n$：噪声

经典设定（bicubic SR）假设退化是固定的双三次下采样，这是最早的研究设定；真实场景退化未知，复杂得多。

## 从 SRCNN 到 ESRGAN

| 模型             | 年份      | 关键思想                                                                                            |
| -------------- | ------- | ----------------------------------------------------------------------------------------------- |
| SRCNN          | 2014    | 首个 CNN 超分：先双三次插值放大，再用 3 层卷积（特征提取、非线性映射、重建）                                                      |
| FSRCNN / ESPCN | 2016    | 在低分辨率空间计算，末端用转置卷积/亚像素卷积（PixelShuffle）上采样，速度快，见 [转置卷积与上采样](1669_ML_Op_Convolution_Transposed.md) |
| VDSR / EDSR    | 2016–17 | 更深网络与残差学习，EDSR 去掉 BN 并加大宽度                                                                      |
| RCAN / SwinIR  | 2018–21 | 通道注意力、Swin Transformer 骨干                                                                       |
| SRGAN          | 2017    | 引入对抗损失与感知损失，生成更真实的纹理                                                                            |
| ESRGAN         | 2018    | 改进 SRGAN：RRDB 结构、去 BN、相对判别器、更强的感知损失（激活前特征）                                                      |

表中从上到下由追求 PSNR 转向追求感知质量。

### 损失函数与“感知-失真权衡”

  - L1 / L2 像素损失：提升 PSNR，但结果平滑模糊。
  - 感知损失：在预训练 VGG 特征空间比较：

$$ \\mathcal{L}\_{perc}=\\lVert\\phi\_j(\\hat y)-\\phi\_j(y)\\rVert\_2^2
$$

其中 $\\phi\_j$ 是预训练 VGG 第 $j$ 层的特征，$\\hat y$ 为生成图，$y$ 为真值图。

  - 对抗损失：判别器区分真假，使纹理细节逼真。
  - Blau & Michaeli
    指出：感知质量与失真（PSNR）存在根本权衡，二者不可兼得；选择取决于应用——医学、测量重视保真，娱乐、老照片修复重视观感。

ESRGAN
的总损失：$\\mathcal{L}=\\mathcal{L}*{perc}+\\lambda\\mathcal{L}*{G}+\\eta\\mathcal{L}\_1$（$\\lambda,\\eta$
为权重）。

## 真实场景超分

用 bicubic 合成数据训练的模型，遇到真实照片（噪声、压缩、未知模糊）往往效果很差。

  - **Real-ESRGAN**：用高阶退化模型合成训练数据——对 HR 图像多次随机应用模糊、缩放、噪声、JPEG 压缩（见
    [JPEG](1637_Media_Image_Compression_JPEG.md)），并加入 sinc 滤波模拟振铃；判别器改用
    U-Net 判别器 + 谱归一化；只用纯合成数据训练，却能很好地处理真实图像。
  - **BSRGAN**：随机打乱退化顺序的实用退化模型。
  - **盲超分**：先估计模糊核再超分（IKC、DAN），或隐式学习退化表示（DASR）。
  - **扩散模型超分**：SR3、StableSR、SUPIR、DiffBIR
    等利用扩散先验生成更自然的细节，代价是速度慢且可能“幻觉”出不存在的内容。
  - **参考图 / 视频超分**：EDVR、BasicVSR 利用相邻帧的信息对齐融合。

## 评价指标

PSNR、SSIM（保真度）；LPIPS、NIQE、FID（感知质量）；无参考指标 MUSIQ、MANIQA。详见
[图像质量指标](1744_ML_Metrics_Image_Quality.md)。

## 使用

``` python
from realesrgan import RealESRGANer
upsampler = RealESRGANer(scale=4, model_path="RealESRGAN_x4plus.pth", model=model, tile=400)
output, _ = upsampler.enhance(img, outscale=4)
```

注意事项：大图用 `tile` 分块防止显存不足；GAN 超分不适合用于测量、OCR 取证等需要保真的场景，以免产生虚假细节。

## Reference

  - [Dong et al., Image Super-Resolution Using Deep Convolutional
    Networks (SRCNN)](https://arxiv.org/abs/1501.00092)
  - [Wang et al., ESRGAN](https://arxiv.org/abs/1809.00219)
  - [Wang et al., Real-ESRGAN](https://arxiv.org/abs/2107.10833)
  - [Liang et al., SwinIR](https://arxiv.org/abs/2108.10257)
