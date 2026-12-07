-----

| Title     | ML Tasks Image Deblur                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:31:41Z`                                 |
| Updated @ | `2026-12-07T14:59:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1709) |

-----

# 运动模糊与去模糊

相机曝光期间相机或物体运动，会使图像出现运动模糊。去模糊（Deblurring）从模糊图像恢复清晰图像。成因与曝光时间的关系见
[Exposure](0789_Media_Image_Camera_Exposure.md)。

## 模糊模型

$$ y=x\\otimes k+n $$

其中：

  - $y$：模糊图像；$x$：清晰图像；$k$：模糊核（点扩散函数 PSF）；$n$：噪声
  - 运动模糊时 $k$ 是沿运动轨迹的线状核，线长对应运动距离，方向对应运动方向

若 $k$ 已知，称为非盲去卷积；$k$
未知，称为盲去卷积，难度大得多。真实场景中，模糊核往往随位置变化（不同物体运动不同、相机旋转引起空间变化），更难。

## 传统方法

**维纳滤波**：频域中的最优线性去卷积（已知核时）：

$$ \\hat X(u,v)=\\frac{H^{\*}(u,v)}{|H(u,v)|^2+K},Y(u,v) $$

其中：

  - $Y,\\hat X$：模糊图与恢复图的傅里叶变换；$H$：模糊核的频率响应，$H^{\*}$ 为其共轭
  - $K$：噪声与信号功率比的估计，防止在 $H$ 接近 0 处放大噪声；$K=0$ 即反滤波，会严重放大噪声

频域知识见 [二维
DFT](1635_CV_Math_DFT2D.md)。其他：Richardson-Lucy（迭代，适合泊松噪声）、基于稀疏先验与正则的盲去卷积（交替估计
$k$ 和 $x$）。缺点：核估计困难，易产生振铃伪影，难以处理复杂真实模糊。

## 深度去模糊

端到端学习，不需要显式估计核：

| 方法                 | 特点                       |
| ------------------ | ------------------------ |
| DeepDeblur         | 多尺度（由粗到细）CNN，GoPro 数据集   |
| SRN-DeblurNet      | 尺度递归网络，参数共享              |
| DeblurGAN / v2     | 条件 GAN，更锐利的细节，速度快        |
| MPRNet             | 多阶段渐进，跨阶段信息交换            |
| Restormer / NAFNet | Transformer / 简化结构，当前精度强 |
| 基于扩散               | 生成更自然的纹理                 |
| 基于事件相机             | 利用高时间分辨率的事件流辅助           |

表中从上到下大致按发布时间排序。训练数据：GoPro（高速相机拍摄清晰帧，平均多帧合成模糊图）、RealBlur（真实模糊配对数据）、REDS
等。

## 合成模糊数据

``` python
import cv2, numpy as np
def motion_kernel(length=15, angle=30):
    k = np.zeros((length, length), np.float32)
    k[length // 2, :] = 1
    M = cv2.getRotationMatrix2D((length / 2 - 0.5, length / 2 - 0.5), angle, 1)
    k = cv2.warpAffine(k, M, (length, length))
    return k / k.sum()
blur = cv2.filter2D(img, -1, motion_kernel(21, 45))
```

重要：只用单一线性核合成的数据训练的模型，对真实模糊泛化差；应混合多种核、噪声、压缩伪影，或使用多帧平均合成。

## 工程上的优先级

1.  **先避免模糊**：缩短曝光时间、增加光源（频闪，见
    [光源与照明](1643_Media_Image_Camera_Lighting.md)）、使用全局快门、同步触发。相比后期恢复，在成像端解决成本更低、更可靠。
2.  必须软件处理时：选择与场景接近的深度模型，评估对下游任务（OCR、缺陷检测）的实际增益。
3.  评估：PSNR / SSIM，下游任务精度；去模糊可能产生“看起来清晰但不真实”的细节，不适用于需要取证和精确测量的场景。

## Reference

  - [Nah et al., Deep Multi-scale Convolutional Neural Network for
    Dynamic Scene Deblurring](https://arxiv.org/abs/1612.02177)
  - [Kupyn et al., DeblurGAN-v2](https://arxiv.org/abs/1908.03826)
  - [Zamir et al., Multi-Stage Progressive Image Restoration
    (MPRNet)](https://arxiv.org/abs/2102.02808)
  - [Chen et al., Simple Baselines for Image Restoration
    (NAFNet)](https://arxiv.org/abs/2204.04676)
