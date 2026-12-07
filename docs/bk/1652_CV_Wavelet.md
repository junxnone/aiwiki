-----

| Title     | CV Wavelet                                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:14:36Z`                                 |
| Updated @ | `2026-12-07T14:54:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1652) |

-----

# 小波分解与去噪

傅里叶变换只给频率信息，不知道某频率出现在图像哪里。小波变换同时提供空间位置和尺度（频率）信息，适合分析边缘、纹理等局部特征。金字塔与多分辨率见
[图像金字塔](1641_Media_Image_Pyramid.md)。

## 一维离散小波分解

用一对低通滤波器 $h$ 和高通滤波器 $g$ 分解信号，并下采样：

$$ a\_{j+1}\[n\]=\\sum\_k h\[k-2n\],a\_j\[k\],\\qquad
d\_{j+1}\[n\]=\\sum\_k g\[k-2n\],a\_j\[k\] $$

其中：

  - $a\_j$：第 $j$ 层的近似系数（低频），$a\_0$ 为原信号
  - $d\_{j+1}$：第 $j+1$ 层的细节系数（高频）
  - $h,g$：小波对应的低通、高通分解滤波器，如 Haar、Daubechies（db4）
  - $2n$：下采样，每层长度减半

对近似系数 $a$ 继续递归分解，即得到多级分解，对应由粗到细的多分辨率表示。

## 二维分解

对图像先按行、再按列分别做低通/高通，得到四个子带：

``` mermaid
flowchart TB
    I[图像] --> LL[LL: 近似]
    I --> LH[LH: 水平边缘]
    I --> HL[HL: 垂直边缘]
    I --> HH[HH: 对角细节]
```

图中：LL 为低频近似图（尺寸减半），LH、HL、HH 分别包含水平、垂直、对角方向的高频细节。继续对 LL 递归分解得到多级结构。

与傅里叶对比：小波基是局部化的短波，傅里叶基是无限长的正弦；因此小波系数能反映“哪里有边缘”，且自然多分辨率。JPEG 2000
就是基于小波的压缩标准。

## 小波去噪

关键观察：真实图像的小波能量集中在少数大系数上，噪声则均匀分布在所有系数上且幅值较小。因此对小系数做收缩可以去噪。

步骤：

1.  小波分解到 $J$ 层。
2.  对细节子带的系数做阈值收缩。
3.  重构。

阈值函数：

$$ \\text{硬阈值: } \\hat d=\\begin{cases}d&|d|\>T\\0&|d|\\le
T\\end{cases},\\qquad \\text{软阈值: } \\hat
d=\\mathrm{sign}(d)\\max(|d|-T,,0) $$

其中：

  - $d$：细节系数；$T$：阈值
  - 硬阈值保留大系数原值，但会产生突变；软阈值把大系数也向零收缩，结果更平滑

通用阈值（Donoho）：$T=\\sigma\\sqrt{2\\ln N}$，$\\sigma$ 为噪声标准差（常用最细尺度 HH
子带的中位数估计：$\\sigma=\\mathrm{median}(|d|)/0.6745$），$N$ 为系数个数。

Python 示例（PyWavelets）：

``` python
import pywt
coeffs = pywt.wavedec2(img, 'db4', level=3)
coeffs = [coeffs[0]] + [tuple(pywt.threshold(c, T, 'soft') for c in lvl) for lvl in coeffs[1:]]
out = pywt.waverec2(coeffs, 'db4')
```

小波去噪速度快，但质量通常不如 [NLM 与 BM3D](1649_CV_Denoise_NLMBM3D.md)；它的价值在于思想：稀疏表示 +
收缩。

## Reference

  - [PyWavelets](https://pywavelets.readthedocs.io/)
  - [Donoho, De-noising by
    soft-thresholding](https://ieeexplore.ieee.org/document/382009)
