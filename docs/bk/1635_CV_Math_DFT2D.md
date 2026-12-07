-----

| Title     | CV Math DFT2D                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:10:13Z`                                 |
| Updated @ | `2026-12-07T14:54:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1635) |

-----

# 二维 DFT 与频域滤波

二维离散傅里叶变换（DFT）把图像从空间域转到频率域：低频对应缓变的整体亮度，高频对应边缘和细节。理解频谱，才能理解滤波、压缩与混叠。前置知识见
[采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理) 和
[滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)。

## 定义

$$ F(u,v) = \\sum\_{x=0}^{M-1}\\sum\_{y=0}^{N-1} f(x,y),
e^{-j2\\pi\\left(\\frac{ux}{M}+\\frac{vy}{N}\\right)} $$

其中：

  - $f(x,y)$：大小为 $M\\times N$ 的空间域图像
  - $F(u,v)$：频率域系数（复数），$(u,v)$ 为水平、垂直方向的频率索引
  - $j$：虚数单位；指数项是不同频率的复正弦基

幅度谱 $|F|$ 表示各频率成分的强弱，相位谱 $\\arg F$ 表示这些成分的位置信息（对图像结构至关重要）。

## 如何读频谱

  - 通常把零频移到图中央（`fftshift`），并取对数显示，否则直流分量会压住其他成分。
  - 中心亮点：直流分量（图像平均亮度）。
  - 沿某方向的亮线：图像中垂直于该方向的强边缘或周期纹理。
  - 规则分布的亮点：周期性噪声或网格纹理。
  - 能量集中在中心：图像平滑；向外扩散：细节丰富。

## 卷积定理

$$ \\mathcal{F}{f \* h} = \\mathcal{F}{f}\\cdot\\mathcal{F}{h} $$

其中：

  - $f$：输入图像；$h$：滤波核（空域脉冲响应）
  - $\\mathcal{F}$：傅里叶变换；右侧为逐点相乘

由此，空域卷积与频域相乘等价：

| 空域          | 频域              |
| ----------- | --------------- |
| 与高斯核卷积      | 乘以高斯低通          |
| 与 Sobel 核卷积 | 乘以带方向的高通        |
| 大核卷积（计算量大）  | FFT 后相乘再反变换（更快） |

表中左列为空域操作，右列为对应的频域操作。核较小（如 3×3）时空域直接算更快；核很大时用 FFT 更划算。

频域滤波的步骤：对图像做 DFT → 乘以滤波器传递函数 → 反变换。设计滤波器时要避免过陡的截止（会引起振铃），常用高斯或巴特沃斯形状，见
[频域滤波](1651_CV_FrequencyFilter.md)。

## 注意

  - DFT 隐含周期延拓，图像边缘不连续会产生十字亮线；可加窗函数（如汉宁窗）抑制。
  - 滤波核需补零到与图像同尺寸，否则得到的是循环卷积。

## Reference

  - [OpenCV Discrete Fourier
    Transform](https://docs.opencv.org/4.x/d8/d01/tutorial_discrete_fourier_transform.html)
  - [Fourier Transform -
    Wikipedia](https://en.wikipedia.org/wiki/Discrete_Fourier_transform)
