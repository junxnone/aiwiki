---
Title | Media Image Compression JPEG
-- | --
Created @ | `2026-12-07T14:10:53Z`
Updated @| `2026-12-07T14:10:53Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1637)

---
# JPEG 压缩

JPEG 是最常见的有损图像压缩格式。它利用人眼对高频和色度不敏感的特性，通过分块 DCT、量化和熵编码丢弃信息。格式总览见 [Image Format](0782_Media_Image_Format.md)。

## 编码流程

```mermaid
flowchart LR
    A[RGB] --> B[转 YCbCr]
    B --> C[色度下采样 4:2:0]
    C --> D[8x8 分块]
    D --> E[DCT]
    E --> F[量化]
    F --> G[Zigzag + 熵编码]
```

图中：先转到亮度/色度空间并对色度下采样（见 [YUV](0121_Media_Image_Color_Model_YUV.md)），再对 8×8 块做 DCT，量化是唯一造成信息损失的主要步骤，最后做无损熵编码。

## DCT 与量化

8×8 块的二维 DCT：

$$
F(u,v)=\frac{1}{4}C(u)C(v)\sum_{x=0}^{7}\sum_{y=0}^{7} f(x,y)\cos\frac{(2x+1)u\pi}{16}\cos\frac{(2y+1)v\pi}{16}
$$

其中：

- $f(x,y)$：块内像素值（先减 128 居中）
- $F(u,v)$：DCT 系数，$(0,0)$ 为直流分量，越往右下频率越高
- $C(0)=1/\sqrt2$，其余 $C=1$：归一化系数

量化：

$$
F_q(u,v)=\mathrm{round}\!\left(\frac{F(u,v)}{Q(u,v)}\right)
$$

其中：

- $Q(u,v)$：量化表，高频位置的值更大，因此高频系数更容易被量化为 0
- 质量因子（quality）实质上是对 $Q$ 整体缩放；质量越低，$Q$ 越大，丢弃越多

DCT 本身可逆，信息损失全部发生在量化的取整上；大量高频系数变为 0 后，Zigzag 扫描产生长串 0，熵编码极为高效。

## 压缩伪影

| 伪影 | 成因 | 表现 |
|---|---|---|
| 块效应 | 各 8×8 块独立量化，块边界不连续 | 低质量时出现方格 |
| 振铃 | 高频被截断 | 强边缘周围出现波纹 |
| 色度渗出 | 色度下采样 + 量化 | 颜色边界模糊溢出 |
| 蚊式噪声 | 边缘附近量化误差 | 文字周围噪点 |

表中四行是常见伪影及其成因。

## 对模型精度的影响

- 训练与推理的压缩质量不一致会引入分布偏移：训练用高质量图，推理遇到低质量 JPEG，分类和检测精度都会下降。
- 小目标、细纹理（缺陷、文字）受影响最大，因为它们依赖高频。
- 经验做法：训练时随机加入 JPEG 压缩增强；工业场景直接用无损或高质量采集；多次重复压缩会累积伪影，应避免。

## Reference

- [JPEG - Wikipedia](https://en.wikipedia.org/wiki/JPEG)
- [ITU-T T.81 JPEG Standard](https://www.w3.org/Graphics/JPEG/itu-t81.pdf)

