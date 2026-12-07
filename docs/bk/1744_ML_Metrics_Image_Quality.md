-----

| Title     | ML Metrics Image Quality                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:45:06Z`                                 |
| Updated @ | `2026-12-07T15:01:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1744) |

-----

# 图像质量指标：PSNR、SSIM、LPIPS 与 FID

超分、去噪、去模糊、压缩、生成等任务需要量化输出图像的质量。指标分两类：逐像素/结构保真（PSNR、SSIM），以及更接近人眼的感知指标（LPIPS、FID）。使用场景见
[图像超分](1707_ML_Tasks_Image_SuperResolution.md)、[深度去噪](1708_ML_Tasks_Image_Denoise.md)。

## PSNR

峰值信噪比，基于均方误差：

$$ \\mathrm{MSE}=\\frac1{HW}\\sum\_{i,j}\\big(I(i,j)-\\hat
I(i,j)\\big)^2,\\qquad
\\mathrm{PSNR}=10\\log\_{10}\\frac{\\mathrm{MAX}^2}{\\mathrm{MSE}} $$

其中：

  - $I$：参考（真值）图像；$\\hat I$：待评价图像；$H,W$：图像高宽
  - $\\mathrm{MAX}$：像素最大值（8 位图为 255，归一化到 0–1 时为 1）；单位 dB，越高越好

经验：超分与去噪中 30 dB 以上通常质量较好，每提升 1 dB 有可见改善；压缩中 35–40 dB 视觉上接近无损。

优缺点：计算简单、可微；但与人眼感知相关性差：均匀的小偏移与局部严重失真可能得到相同的 PSNR；平滑模糊的结果往往 PSNR
很高，但看起来不真实。

## SSIM

结构相似性，从亮度、对比度、结构三个方面比较局部窗口（常用 11×11 高斯窗）：

$$
\\mathrm{SSIM}(x,y)=\\frac{(2\\mu\_x\\mu\_y+C\_1)(2\\sigma\_{xy}+C\_2)}{(\\mu\_x^2+\\mu\_y^2+C\_1)(\\sigma\_x^2+\\sigma\_y^2+C\_2)}
$$

其中：

  - $\\mu\_x,\\mu\_y$：两个窗口的均值（亮度）；$\\sigma\_x^2,\\sigma\_y^2$：方差（对比度）；$\\sigma\_{xy}$：协方差（结构相关）
  - $C\_1=(0.01L)^2,\\ C\_2=(0.03L)^2$：防止分母为零的稳定常数，$L$ 为动态范围
  - 取值范围约 $\[-1,1\]$，越接近 1 越相似；整图 SSIM 为各窗口 SSIM 的均值（MSSIM），多尺度版本为
    MS-SSIM

SSIM 对结构（边缘、纹理）变化更敏感，比 PSNR 更贴近感知，但对平移、旋转敏感，对严重模糊的惩罚有限。

``` python
from skimage.metrics import peak_signal_noise_ratio as psnr, structural_similarity as ssim
p = psnr(gt, pred, data_range=255)
s = ssim(gt, pred, channel_axis=2, data_range=255)
```

## LPIPS

学习感知图像块相似度（Zhang 等，2018）：用预训练深度网络（AlexNet / VGG /
SqueezeNet）提取多层特征，对各层特征的差异加权求平均：

$$ d(x,x\_0)=\\sum\_{l}\\frac1{H\_lW\_l}\\sum\_{h,w}\\big\\lVert
w\_l\\odot(\\hat y^{l}*{hw}-\\hat y^{l}*{0hw})\\big\\rVert\_2^2 $$

其中：

  - $\\hat y^{l}$：第 $l$ 层特征（沿通道维度单位归一化）；$w\_l$：在人类感知数据集（2AFC）上学到的通道权重
  - 值越小越相似；与人类主观判断的一致性远高于 PSNR/SSIM，也是评估 GAN 超分和图像生成的主流感知指标

<!-- end list -->

``` python
import lpips, torch
loss_fn = lpips.LPIPS(net="alex")
d = loss_fn(img0, img1)       # 输入 [-1, 1] 的张量 (N,3,H,W)
```

## FID

FID（Fréchet Inception Distance）比较“两组图像的分布”而不是单图对：把真实图像集与生成图像集分别送入
Inception-v3 取池化层特征（2048 维），用高斯拟合后计算距离：

$$
\\mathrm{FID}=\\lVert\\mu\_r-\\mu\_g\\rVert\_2^2+\\mathrm{Tr}\\Big(\\Sigma\_r+\\Sigma\_g-2(\\Sigma\_r\\Sigma\_g)^{1/2}\\Big)
$$

其中：

  - $\\mu\_r,\\Sigma\_r$：真实图像特征的均值与协方差；$\\mu\_g,\\Sigma\_g$：生成图像特征的均值与协方差
  - 越低越好；0 表示分布一致

注意：

  - 样本量要足够（通常至少 1 万，常用 5 万），小样本有偏；
  - 对图像预处理（缩放、JPEG 压缩）和实现（TensorFlow 版与 PyTorch 版）敏感，比较时要用同一实现，推荐
    `clean-fid`；
  - 衡量“分布整体接近”，不能说明单张图的保真，也不检测过拟合（记忆训练样本）；
  - 替代：KID（无偏、适合小样本）、精度/召回（Precision & Recall）、CLIP-FID、FD-DINOv2。

## 对比与选择

| 指标                     | 需要参考图    | 衡量           | 与感知相关性 | 典型用途           |
| ---------------------- | -------- | ------------ | ------ | -------------- |
| PSNR                   | 是        | 像素误差         | 低      | 压缩、去噪、超分基线     |
| SSIM                   | 是        | 结构相似         | 中      | 同上，更重视结构       |
| LPIPS                  | 是        | 深度特征距离       | 高      | GAN 超分、风格迁移、修复 |
| FID                    | 否（分布对分布） | 分布距离         | 高（整体）  | 图像生成           |
| NIQE / BRISQUE / MUSIQ | 否（无参考）   | 自然图像统计或学习质量分 | 中–高    | 无真值时的质量评价      |

表中从上到下由保真到感知。感知-失真权衡（见
[图像超分](1707_ML_Tasks_Image_SuperResolution.md)）意味着：同一个模型很难同时在
PSNR 与 LPIPS
上最好，应按应用选择指标：测量、医学重保真（PSNR/SSIM），娱乐与观感重感知（LPIPS/FID），并配合人工主观评测。

## 实践建议

1.  报告时同时给出保真与感知指标，说明颜色空间（RGB 还是 Y 通道）、裁边（超分常去掉边缘 $s$ 像素）、数据范围；
2.  PSNR 计算在 Y 通道（YCbCr）是超分论文的惯例，见
    [YUV](0121_Media_Image_Color_Model_YUV.md)；
3.  对下游任务（检测、OCR）有影响的场景，直接比较下游任务精度往往比图像指标更有意义。

## Reference

  - [Wang et al., Image Quality Assessment: From Error Visibility to
    Structural Similarity](https://ieeexplore.ieee.org/document/1284395)
  - [Zhang et al., The Unreasonable Effectiveness of Deep Features as a
    Perceptual Metric (LPIPS)](https://arxiv.org/abs/1801.03924)
  - [Heusel et al., GANs Trained by a Two Time-Scale Update Rule
    (FID)](https://arxiv.org/abs/1706.08500)
  - [Parmar et al., On Aliased Resizing and Surprising Subtleties in GAN
    Evaluation (clean-fid)](https://arxiv.org/abs/2104.11222)
