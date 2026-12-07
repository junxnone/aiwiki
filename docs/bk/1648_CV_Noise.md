-----

| Title     | CV Noise                                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:14:20Z`                                 |
| Updated @ | `2026-12-07T14:54:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1648) |

-----

# 图像噪声模型

去噪算法的选择取决于噪声的统计特性。常见的三种噪声来自不同的物理过程。

## 高斯噪声

$$ g(x,y)=f(x,y)+n,\\qquad n\\sim\\mathcal{N}(0,\\sigma^2) $$

其中：

  - $f$：干净像素；$g$：含噪像素
  - $n$：零均值高斯噪声，方差 $\\sigma^2$ 决定噪声强度
  - 与信号无关，各像素独立同分布

来源：传感器热噪声、读出电路噪声。适合用
[高斯滤波](0320_OpenCV_IP_Filter_GaussianBlur.md)、NLM、BM3D 去除（见
[NLM 与 BM3D](1649_CV_Denoise_NLMBM3D.md)）。

## 椒盐噪声

随机像素被置为最小值（黑，椒）或最大值（白，盐）：

$$ g(x,y)=\\begin{cases}0 & \\text{概率 } p\_a\\255 & \\text{概率 } p\_b\\
f(x,y) & \\text{其余}\\end{cases} $$

其中：

  - $p\_a,p\_b$：椒、盐噪声出现的概率

来源：传输错误、坏点、ADC
错误。均值滤波会把噪点扩散；[medianBlur](0442_OpenCV_IP_Filter_medianBlur.md)
对它几乎是最优解。

## 泊松噪声（散粒噪声）

光子到达传感器服从泊松分布：

$$ P(k)=\\frac{\\lambda^k e^{-\\lambda}}{k\!} $$

其中：

  - $k$：实际检测到的光子数；$\\lambda$：期望光子数，与场景亮度成正比
  - 泊松分布的方差等于均值 $\\lambda$，因此信号越亮，绝对噪声越大，但信噪比（$\\sqrt{\\lambda}$）越高

暗光图像主要受泊松噪声支配，噪声与信号相关，不能用简单的加性高斯模型描述。常用 Anscombe 变换把泊松噪声近似转成方差为 1
的高斯噪声，再用高斯去噪方法处理。

## 综合对比

| 噪声 | 与信号关系       | 典型来源     | 推荐滤波            |
| -- | ----------- | -------- | --------------- |
| 高斯 | 无关          | 热噪声、读出噪声 | 高斯 / NLM / BM3D |
| 椒盐 | 脉冲          | 坏点、传输错误  | 中值滤波            |
| 泊松 | 相关（方差 = 均值） | 光子散粒噪声   | Anscombe + 高斯去噪 |

表中右列给出对应噪声的首选滤波方法。真实相机噪声是三者以及固定模式噪声的混合，因此训练深度去噪网络时常用泊松–高斯混合模型合成数据，见
[深度去噪](1708_ML_Tasks_Image_Denoise.md)。

## 生成含噪图像

``` python
import numpy as np
def add_gaussian(img, sigma=15):
    return np.clip(img + np.random.normal(0, sigma, img.shape), 0, 255).astype(np.uint8)
def add_poisson(img, scale=0.2):
    return np.clip(np.random.poisson(img * scale) / scale, 0, 255).astype(np.uint8)
```

## Reference

  - [Image noise - Wikipedia](https://en.wikipedia.org/wiki/Image_noise)
  - [OpenCV Image
    Denoising](https://docs.opencv.org/4.x/d5/d69/tutorial_py_non_local_means.html)
