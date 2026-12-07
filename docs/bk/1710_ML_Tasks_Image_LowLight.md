-----

| Title     | ML Tasks Image LowLight                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:31:45Z`                                 |
| Updated @ | `2026-12-07T14:59:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1710) |

-----

# 低光图像增强：Retinex 与深度方法

低光（夜间、弱光）图像亮度低、噪声大、色彩失真。低光增强（Low-Light Enhancement,
LLE）既要提亮，又要抑制噪声、保持颜色。简单的提亮方法见
[Gamma](0783_Media_Image_Color_Gamma.md)、[直方图均衡](0100_CV_HE.md)、[CLAHE](0341_OpenCV_CLAHE.md)，它们会同时放大噪声。

## Retinex 理论

Retinex 认为：人眼感知的颜色由物体反射属性决定，与光照无关。图像可分解为：

$$ I(x,y)=R(x,y)\\cdot L(x,y) $$

其中：

  - $I$：观察到的图像；$R$：反射分量（物体固有的颜色与纹理，与光照无关）
  - $L$：光照分量（场景的照明，通常平滑变化）；$\\cdot$：逐像素相乘

在对数域变成相加：$\\log I=\\log R+\\log L$，估计出 $L$ 后：

$$ R=\\exp\\big(\\log I-\\log L\\big)=I/L $$

低光增强的思路：估计光照 $L$，去除不均匀光照得到 $R$，或调整 $L$（如 gamma 提亮）后再与 $R$ 相乘重新合成。

传统实现：

| 方法      | 光照估计                         |
| ------- | ---------------------------- |
| 单尺度 SSR | 用大尺度高斯模糊 $L=G\_\\sigma \* I$ |
| 多尺度 MSR | 多个尺度的 SSR 加权平均               |
| MSRCR   | 加入颜色恢复因子，解决颜色失真              |
| LIME    | 取三通道最大值作为初始光照，再用结构先验优化       |

表中从上到下逐步增强，缺点：易产生光晕、噪声放大，参数手调。

``` python
def ssr(img, sigma=80):
    img = img.astype(np.float32) + 1
    blur = cv2.GaussianBlur(img, (0, 0), sigma)
    r = np.log(img) - np.log(blur)
    return cv2.normalize(r, None, 0, 255, cv2.NORM_MINMAX).astype(np.uint8)
```

## 深度低光增强

| 方法                        | 思路                                    | 数据需求              |
| ------------------------- | ------------------------------------- | ----------------- |
| RetinexNet                | 用网络分解 $R$、$L$，增强 $L$ 并去噪              | 成对低/正常光图（LOL 数据集） |
| KinD / URetinex-Net       | 分解 + 带去噪的恢复，展开优化的网络                   | 成对                |
| Zero-DCE                  | 估计像素级曲线参数，迭代应用曲线调整，无需配对图，轻量（约 10 万参数） | 无配对、无参考损失         |
| EnlightenGAN              | 无配对的 GAN，注意力引导                        | 无配对               |
| SCI / RUAS                | 自校准或神经架构搜索，面向低功耗                      | 无配对               |
| Restormer / Retinexformer | Transformer，对光照引导的注意力建模               | 成对                |
| 基于 RAW 的方法（SID）           | 在 RAW 域直接从极暗的 RAW 重建 sRGB，效果最好        | RAW 成对            |

表中说明方法与数据需求；Zero-DCE 的曲线调整：

$$ LE\_n(x)=LE\_{n-1}(x)+A\_n(x),LE\_{n-1}(x)\\big(1-LE\_{n-1}(x)\\big)
$$

其中：

  - $LE\_{n-1}(x)$：第 $n-1$ 次迭代后的像素值（归一化到 0–1）
  - $A\_n(x)\\in\[-1,1\]$：网络预测的第 $n$ 次迭代中该像素的调整系数；该二次曲线保证输出仍在 0–1 范围内且单调

## 与去噪的关系

低光图像噪声（见 [噪声模型](1648_CV_Noise.md)）强，单纯提亮会把噪声一起放大。实践中：

1.  先降噪再提亮（或联合训练），见 [深度去噪](1708_ML_Tasks_Image_Denoise.md)。
2.  最有效的方式是成像端优化：增大曝光时间、提高增益前先看 SNR、补光、使用大像元传感器，参见
    [Sensor](0788_Media_Image_Camera_Sensor.md)。
3.  极暗场景可使用多帧融合（burst photography）。

## 评价与下游

PSNR、SSIM、LPIPS；无参考指标
NIQE、LOE。更重要的是对下游任务（检测、识别）的影响：低光增强有时会降低检测性能，需要用下游精度验证，或直接在低光数据上训练检测模型。

## Reference

  - [Land & McCann, Lightness and Retinex
    Theory](https://doi.org/10.1364/JOSA.61.000001)
  - [Wei et al., Deep Retinex Decomposition for Low-Light Enhancement
    (RetinexNet)](https://arxiv.org/abs/1808.04560)
  - [Guo et al., Zero-Reference Deep Curve Estimation for Low-Light
    Image Enhancement](https://arxiv.org/abs/2001.06826)
  - [Chen et al., Learning to See in the
    Dark](https://arxiv.org/abs/1805.01934)
