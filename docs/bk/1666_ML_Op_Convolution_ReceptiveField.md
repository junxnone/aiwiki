-----

| Title     | ML Op Convolution ReceptiveField                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:19:06Z`                                 |
| Updated @ | `2026-12-07T14:55:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1666) |

-----

# 感受野与有效感受野

感受野（Receptive
Field）是输出特征图上一个位置所能“看到”的输入区域大小。它决定网络能否捕获足够大的上下文：检测大目标、做语义分割时，感受野不足会直接限制精度。卷积基础见
[Convolution](0009_ML_Op_Convolution.md)。

## 感受野的递推计算

逐层从输入向输出计算两个量：累积步长 $j$（相邻输出点对应的输入间距）和感受野 $r$：

$$ r\_{l}=r\_{l-1}+(k\_l-1),j\_{l-1},\\qquad j\_l=j\_{l-1},s\_l $$

其中：

  - $k\_l$：第 $l$ 层的卷积核（或池化窗口）大小；$s\_l$：该层步长
  - $r\_l$：第 $l$ 层输出的感受野；$j\_l$：第 $l$ 层输出的累积步长
  - 初始值 $r\_0=1,\\ j\_0=1$（输入像素本身）
  - 若有空洞率 $d$，则有效核大小为 $k\_{eff}=d(k-1)+1$，见
    [空洞卷积](1667_ML_Op_Convolution_Dilated.md)

例：三层 3×3 卷积、步长 1：$r=1\\to3\\to5\\to7$，等价于一个 7×7
卷积的视野，但参数更少（$3\\times9=27$ 对比 49），这是
[VGGNet](0146_ML_Tasks_Image_Classification_VGGNet.md) 采用小卷积堆叠的原因。

| 手段                | 对感受野的作用                                       |
| ----------------- | --------------------------------------------- |
| 加深网络              | 线性增长                                          |
| 下采样（步长 \> 1、池化）   | 乘性放大后续层的增长，见 [Pooling](0268_ML_Op_Pooling.md) |
| 空洞卷积              | 不降分辨率地扩大感受野                                   |
| 大核卷积              | 一步扩大，参数量大                                     |
| 注意力 / Transformer | 全局感受野，见 [ViT](0223_ML_Transformer_ViT.md)     |

表中列出扩大感受野的常用手段。

## 有效感受野

理论感受野内的像素对输出的贡献并不均等。Luo
等人（2016）发现：贡献近似服从高斯分布，中心像素影响最大，向外迅速衰减，所以有效感受野（ERF）只占理论感受野的一小部分，且随训练变化。

直观理解：输出对输入的偏导 $\\partial y/\\partial x$
是各层卷积核的“复合”；多个相同核相乘，根据中心极限定理趋向高斯，中心权重远高于边缘。

结论与影响：

  - 理论感受野远大于输入图并不代表网络用到了全图，实际可能“视野窄”。
  - 加入残差连接会让有效感受野偏小（短路径主导），而更深、非线性更强的网络有效感受野有所扩大。
  - 需要大范围上下文时，应使用空洞卷积、大核（如 RepLKNet、ConvNeXt 的 7×7）或注意力，而不是只加层数。
  - 测量方法：对中心输出点反向求梯度，画出输入梯度幅值图，观察其覆盖范围。

<!-- end list -->

``` python
x = torch.zeros(1, 3, 224, 224, requires_grad=True)
y = model(x)[0, :, y_c, x_c].sum()
y.backward()
erf = x.grad.abs().sum(1)[0]       # 对输入的梯度幅值图
```

## 实践提示

  - 检测中的目标尺度应与对应特征层的感受野匹配，这是 [FPN](0803_ML_Tasks_Image_Detection_FPN.md)
    设计多层特征的依据。
  - 分割网络如
    [Deeplab](0162_ML_Tasks_Image_Segmentation_Deeplab.md)、[PSPNet](0806_ML_Tasks_Image_Segmentation_PSPNet.md)
    用空洞卷积或金字塔池化扩大上下文。

## Reference

  - [Luo et al., Understanding the Effective Receptive Field in Deep
    Convolutional Neural Networks](https://arxiv.org/abs/1701.04128)
  - [A guide to receptive field arithmetic for
    CNNs](https://distill.pub/2019/computing-receptive-fields/)
