---
Title | CV FrequencyFilter
-- | --
Created @ | `2026-12-07T14:14:32Z`
Updated @| `2026-12-07T14:54:51Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1651)

---
# 频域滤波器

在频域中直接设计传递函数，可以精确地保留或抑制某些频率。基础见 [二维 DFT 与频域滤波](1635_CV_Math_DFT2D.md)，滤波器理论见 [滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)。

## 基本流程

```mermaid
flowchart LR
    A[图像 f] --> B[DFT + fftshift]
    B --> C["乘以 H(u,v)"]
    C --> D[ifftshift + 逆 DFT]
    D --> E[取实部 g]
```

图中：频域滤波就是在频谱上乘一个传递函数 $H(u,v)$，再变换回空间域。

## 低通、高通、带阻

设 $D(u,v)$ 为频率点到频谱中心的距离，$D_0$ 为截止频率。

| 滤波器 | 理想 | 巴特沃斯（阶数 $n$） | 高斯 |
|---|---|---|---|
| 低通 | $H=1\ (D\le D_0)$，否则 0 | $H=\dfrac{1}{1+(D/D_0)^{2n}}$ | $H=e^{-D^2/2D_0^2}$ |
| 高通 | $1-H_{lp}$ | $1-H_{lp}$ | $1-H_{lp}$ |

其中：

- $D(u,v)=\sqrt{(u-M/2)^2+(v-N/2)^2}$：到中心的距离
- $D_0$：截止频率，越小则保留的低频越少
- $n$：巴特沃斯阶数，越大越接近理想滤波器

表中高通由低通取补得到。三者的差别：

- 理想滤波器边缘陡峭，在空间域产生振铃（吉布斯现象），一般不用。
- 巴特沃斯可通过阶数在平滑与锐利间折中。
- 高斯滤波器没有振铃，空间域也是高斯核，最常用。

带阻滤波器抑制某一环形频带 $[D_0-W/2,\ D_0+W/2]$ 内的频率，带通则相反（保留该频带）。

## 陷波滤波

周期性噪声（如扫描线、网纹、摩尔纹）在频谱上表现为成对的亮点，位置对称于中心。陷波滤波器在这些点附近挖去一小块：

$$
H_{notch}(u,v)=\prod_k H_k(u,v)\,H_{-k}(u,v)
$$

其中：

- $H_k$：以第 $k$ 个噪声亮点 $(u_k,v_k)$ 为中心的高通陷波（在该点附近为 0，远处为 1）
- $H_{-k}$：以其中心对称点为中心的陷波，因为实图像的频谱共轭对称，亮点必须成对处理

步骤：显示对数幅度谱 → 找出异常亮点 → 在这些点放置陷波 → 反变换。亮点之外的频率完全保留，因此对图像正常内容几乎无损，这比直接空域平滑效果好得多。

## 实现提示

- 滤波器尺寸要与（补零后的）频谱一致，否则会出现循环卷积造成的边缘混叠。
- 使用 `cv2.dft`（带 `DFT_COMPLEX_OUTPUT`）或 `numpy.fft`；图像尺寸取 `cv2.getOptimalDFTSize` 可显著提速。
- 空域低通/高通（如 [GaussianBlur](0320_OpenCV_IP_Filter_GaussianBlur.md)）与频域结果等价，核小时空域更快。

## Reference

- [OpenCV Discrete Fourier Transform](https://docs.opencv.org/4.x/d8/d01/tutorial_discrete_fourier_transform.html)
- [Gonzalez & Woods, Digital Image Processing, Ch.4](https://www.imageprocessingplace.com/)


