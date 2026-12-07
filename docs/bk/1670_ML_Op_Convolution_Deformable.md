-----

| Title     | ML Op Convolution Deformable                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:19:22Z`                                 |
| Updated @ | `2026-12-07T14:19:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1670) |

-----

# 可变形卷积

标准卷积的采样位置是固定的规则网格，难以适应物体形变、尺度变化。可变形卷积（Deformable
Convolution）为每个采样点学习一个偏移量，让卷积核“贴合”目标形状。

## 公式

标准卷积：

$$ y(p\_0)=\\sum\_{p\_n\\in\\mathcal{R}}w(p\_n),x(p\_0+p\_n) $$

可变形卷积：

$$ y(p\_0)=\\sum\_{p\_n\\in\\mathcal{R}}w(p\_n),x(p\_0+p\_n+\\Delta
p\_n) $$

其中：

  - $p\_0$：输出位置；$\\mathcal{R}$：规则采样网格（如 3×3 的 9 个点）
  - $w(p\_n)$：卷积权重；$x$：输入特征图
  - $\\Delta p\_n$：学习得到的偏移量，通常为小数，由另一个卷积层根据输入特征预测

因为 $p\_0+p\_n+\\Delta p\_n$ 是小数坐标，用双线性插值取值，保证对偏移可导，从而偏移可以端到端训练。

## DCN v2：加入调制

v1 只学偏移，容易采到无关区域。v2 再为每个采样点学习一个调制标量 $\\Delta m\_n\\in\[0,1\]$：

$$ y(p\_0)=\\sum\_{n}w(p\_n),x(p\_0+p\_n+\\Delta p\_n),\\Delta m\_n $$

其中 $\\Delta m\_n$
表示该采样点的重要性，可以抑制无关的采样点。v3（InternImage）进一步引入共享权重、分组与归一化，扩展到大模型规模。

## 结构

``` mermaid
flowchart LR
    X[输入特征 x] --> O["偏移卷积 (输出 2K^2 通道)"]
    X --> M["调制卷积 (输出 K^2 通道, 仅 v2)"]
    O --> D[可变形采样 + 卷积]
    M --> D
    X --> D
    D --> Y[输出]
```

图中：并行的一条分支根据输入预测每个采样点的偏移（x、y 各一个，故 $2K^2$ 个通道），v2
还预测调制系数；它们与输入一起送入可变形卷积层。

## 应用

  - 目标检测、分割：对形变、尺度变化大的目标有明显收益，如 Deformable ConvNets 在 COCO 上提升明显。
  - [Deformable
    DETR](0484_paper_DeformableDETR.md)：把“可变形采样”思想用于注意力，每个查询只关注少数几个采样点，大幅降低计算量、加快收敛。
  - [DINO](0483_paper_DINO.md) 等 DETR 变体也使用可变形注意力。
  - 视频对齐（EDVR 等）、超分中用于对齐相邻帧特征。

## 工程注意

| 问题  | 说明                                                                              |
| --- | ------------------------------------------------------------------------------- |
| 实现  | `torchvision.ops.deform_conv2d` / `DeformConv2d`；mmcv 有 `ModulatedDeformConv2d` |
| 速度  | 不规则访存，比标准卷积慢，GPU 上也不如 cuDNN 优化                                                  |
| 部署  | ONNX、TensorRT、OpenVINO 支持有限，常需要自定义算子或改用其他结构                                     |
| 初始化 | 偏移卷积初始化为 0，使训练初期等价于标准卷积                                                         |

表中列出的部署和性能问题，是实际项目中是否采用 DCN 的主要权衡点。

## Reference

  - [Dai et al., Deformable Convolutional
    Networks](https://arxiv.org/abs/1703.06211)
  - [Zhu et al., Deformable ConvNets
    v2](https://arxiv.org/abs/1811.11168)
  - [Wang et al., InternImage](https://arxiv.org/abs/2211.05778)
