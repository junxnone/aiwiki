-----

| Title     | ML Tasks Image Classification GhostNet                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:20:37Z`                                 |
| Updated @ | `2026-12-07T14:56:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1673) |

-----

# GhostNet

GhostNet（Han 等，CVPR 2020）观察到训练好的 CNN 中，同一层的特征图存在大量相似的冗余，像彼此的“幽灵”。Ghost
模块用少量标准卷积生成“本征”特征，再用廉价的线性变换生成其余特征，大幅降低计算量。

## Ghost 模块

``` mermaid
flowchart LR
    X[输入] --> P["普通卷积: 产生 m 个本征特征图"]
    P --> I[本征特征 m]
    I --> G["廉价线性运算 Φ: 对每个本征图生成 s-1 个 ghost"]
    G --> C["拼接: m + m(s-1) = n"]
    I --> C
    C --> Y[输出 n 个特征图]
```

图中：先用普通卷积生成 $m$ 个本征特征，再对每个本征特征施加廉价线性运算（实际用 Depthwise 卷积），得到额外的 Ghost
特征，二者拼接得到完整输出。

输出通道 $n=m\\cdot s$，其中 $s$ 为扩展倍数，每个本征特征图生成 $s-1$ 个 ghost，加上自身共 $s$ 个。

## 加速比

标准卷积产生 $n$ 个输出通道需要的计算：$n\\cdot h'\\cdot w'\\cdot c\\cdot k\\cdot
k$。Ghost 模块：

$$
r\_s=\\frac{n,h'w',c,k^2}{\\frac{n}{s}h'w',c,k^2+(s-1)\\frac{n}{s}h'w',d^2}\\approx\\frac{s\\cdot
c}{s+c-1}\\approx s $$

其中：

  - $h',w'$：输出特征图尺寸；$c$：输入通道数；$k$：普通卷积核大小
  - $d$：廉价线性运算（Depthwise 卷积）的核大小，与 $k$ 同量级
  - $s$：扩展倍数；通道数 $c$ 通常远大于 $s$，所以加速比约等于 $s$

论文取 $s=2$、$d=3$，计算量约减半，参数量同样约减半。

## GhostNet 结构

  - 用 Ghost Bottleneck 替代 MobileNetV3 中的倒残差块：两个 Ghost
    模块堆叠，第一个扩张通道，第二个压缩通道；步长为 2
    时中间加 Depthwise 卷积；加入 SE 注意力。
  - ImageNet 上 GhostNet 1.0x 约 141M FLOPs，Top-1 73.9%，高于同量级的
    MobileNetV3。
  - 后续 GhostNetV2 加入硬件友好的解耦全连接注意力（DFC attention），捕捉长程依赖。

## 与其他轻量设计对比

| 方法                                             | 降低计算的方式         |
| ---------------------------------------------- | --------------- |
| [深度可分离卷积](1668_ML_Op_Convolution_Depthwise.md) | 拆分空间与通道         |
| [分组卷积 / 通道混洗](1672_ML_Op_Convolution_Group.md) | 减少通道连接          |
| Ghost 模块                                       | 利用特征冗余，廉价生成部分特征 |

表中三者降低计算量的出发点不同，实际网络常组合使用；与
[MobileNet](0045_ML_Tasks_Image_Classification_MobileNet.md) 相比，Ghost 在
FLOPs 上占优，但 GPU 上的实际延迟收益并不总是与 FLOPs 同比例，原因同 Depthwise 卷积。

## Reference

  - [Han et al., GhostNet: More Features from Cheap
    Operations](https://arxiv.org/abs/1911.11907)
  - [Tang et al., GhostNetV2](https://arxiv.org/abs/2211.12905)
