-----

| Title     | ML Tasks Image Detection CenterNet                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:24:04Z`                                 |
| Updated @ | `2026-12-07T14:57:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1686) |

-----

# CenterNet

CenterNet（Zhou 等，2019，Objects as
Points）把目标检测变成关键点估计：每个目标用其中心点表示，网络预测中心点热图，再回归目标的尺寸等属性。无
anchor、无 NMS。

## 输出

对输入 $H\\times W$，下采样率 $R=4$，网络输出：

| 输出              | 形状                                         | 含义               |
| --------------- | ------------------------------------------ | ---------------- |
| 中心点热图 $\\hat Y$ | $\\frac{H}{R}\\times\\frac{W}{R}\\times C$ | 每类在每个位置作为目标中心的概率 |
| 尺寸 $\\hat S$    | $\\frac{H}{R}\\times\\frac{W}{R}\\times2$  | 目标的宽、高           |
| 偏移 $\\hat O$    | $\\frac{H}{R}\\times\\frac{W}{R}\\times2$  | 下采样引起的中心点量化误差    |

表中三个头共享骨干（Hourglass、DLA、ResNet），都是全卷积。扩展：再加头可输出 3D 框、人体关键点、姿态。

## 训练

真值热图：把每个目标的中心 $\\tilde p$ 用高斯核“撒”在热图上：

$$ Y\_{xyc}=\\exp\!\\left(-\\frac{(x-\\tilde p\_x)^2+(y-\\tilde
p\_y)^2}{2\\sigma\_p^2}\\right) $$

其中：

  - $\\tilde p=(\\tilde p\_x,\\tilde p\_y)$：真值中心在低分辨率图上的整数坐标
  - $\\sigma\_p$：与目标大小自适应的标准差（目标越大 $\\sigma\_p$ 越大）

热图损失采用带惩罚折减的 Focal Loss：

$$ L\_k=-\\frac{1}{N}\\sum\_{xyc}\\begin{cases}(1-\\hat
Y\_{xyc})^{\\alpha}\\log\\hat
Y\_{xyc}\&Y\_{xyc}=1\\(1-Y\_{xyc})^{\\beta}\\hat
Y\_{xyc}^{\\alpha}\\log(1-\\hat Y\_{xyc})&\\text{otherwise}\\end{cases}
$$

其中：

  - $N$：目标数；$\\alpha=2,\\beta=4$：超参数；$(1-Y)^{\\beta}$
    降低中心附近负样本的惩罚（它们接近正样本）
  - 尺寸与偏移采用 L1 损失，总损失 $L=L\_k+0.1L\_{size}+L\_{off}$

## 推理：无需 NMS

1.  在热图上做 3×3 最大池化，仅保留大于等于邻域的峰值（等价于一个轻量的 NMS，可由 GPU 池化实现）。
2.  取前 100 个峰值，读取对应位置的尺寸与偏移，得到框：

$$ \\text{box}=\\left(\\hat x+\\delta\\hat x-\\frac{\\hat w}{2},\\ \\hat
y+\\delta\\hat y-\\frac{\\hat h}{2},\\ \\hat x+\\delta\\hat
x+\\frac{\\hat w}{2},\\ \\hat y+\\delta\\hat y+\\frac{\\hat
h}{2}\\right) $$

其中 $(\\hat x,\\hat y)$ 为峰值整数位置，$(\\delta\\hat x,\\delta\\hat y)$
为预测偏移，$(\\hat w,\\hat h)$ 为预测尺寸。

## 特点与局限

| 优点                        | 局限                |
| ------------------------- | ----------------- |
| 结构简单、速度快                  | 两个同类目标中心重合时只能检出一个 |
| 无 anchor、无 NMS 后处理        | 热图下采样 4 倍，小目标定位受限 |
| 易扩展到姿态、3D、跟踪（CenterTrack） | 大目标回归尺寸较难         |

表中说明利弊。与 [FCOS](1685_ML_Tasks_Image_Detection_FCOS.md) 的区别：FCOS
对框内所有位置回归，需要 NMS；CenterNet 只用中心点，一个目标一个正样本，因此不需要
NMS。关键点热图的思想也用于 [姿态估计](1706_ML_Tasks_Image_Pose.md)。

## Reference

  - [Zhou et al., Objects as Points](https://arxiv.org/abs/1904.07850)
  - [xingyizhou/CenterNet](https://github.com/xingyizhou/CenterNet)
