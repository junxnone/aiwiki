-----

| Title     | ML Tasks Image OpticalFlow                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:32:52Z`                                 |
| Updated @ | `2026-12-07T14:59:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1712) |

-----

# 深度光流：FlowNet 与 RAFT

光流（Optical Flow）估计相邻两帧之间每个像素的运动向量
$(u,v)$。传统方法（Horn-Schunck、Lucas-Kanade）见
[光流](0559_CV_OpticalFlow.md)。深度方法从数据中学习，对大位移、遮挡、无纹理区域更鲁棒。

## 问题定义

给定两帧 $I\_1,I\_2$，估计稠密位移场 $\\mathbf{f}(x,y)=(u,v)$，使得：

$$ I\_1(x,y)\\approx I\_2\\big(x+u(x,y),,y+v(x,y)\\big) $$

其中：

  - $(x,y)$：第一帧的像素；$(u,v)$：该像素在水平、垂直方向的位移
  - 等式表示“亮度恒定”假设：像素运动后亮度不变

评价指标：EPE（End-Point Error，预测与真值光流向量的平均欧氏距离）；KITTI 上还用 Fl-all（错误像素比例）。

## FlowNet

FlowNet（2015）首次用 CNN 端到端预测光流：

  - **FlowNetSimple**：把两帧在通道维度拼接，送入类似 UNet 的编码器–解码器。
  - **FlowNetCorr**：两帧分别提取特征，再用相关层（correlation layer）计算特征间的匹配代价：

$$
c(\\mathbf{x}\_1,\\mathbf{x}*2)=\\sum*{\\mathbf{o}\\in\[-k,k\]^2}\\langle
f\_1(\\mathbf{x}\_1+\\mathbf{o}),,f\_2(\\mathbf{x}\_2+\\mathbf{o})\\rangle
$$

其中：

  - $f\_1,f\_2$：两帧的特征图；$\\mathbf{x}\_1,\\mathbf{x}\_2$：两帧中比较的位置
  - $k$：块半径；$\\langle\\cdot,\\cdot\\rangle$：向量内积
  - 对一定位移范围内的所有候选位置计算相关值，得到代价体

FlowNet 2.0 堆叠多个网络并加入小位移分支，大幅提升精度，但模型庞大。PWC-Net
用金字塔（Pyramid）、变形（Warping）、代价体（Cost
volume）的经典思想，显著减少参数；训练使用合成数据集
FlyingChairs、FlyingThings3D，再在 Sintel、KITTI 上微调。

## RAFT

RAFT（Recurrent All-Pairs Field Transforms，ECCV 2020 最佳论文）是里程碑：

``` mermaid
flowchart LR
    I1[帧 1] --> FE[特征编码器]
    I2[帧 2] --> FE
    FE --> CV["全对相关体 4D: H x W x H x W"]
    CV --> P["多尺度金字塔池化"]
    I1 --> CE[上下文编码器]
    CE --> GRU["GRU 更新算子 (迭代 12-32 次)"]
    P --> |"按当前流查表"| GRU
    GRU --> UP[上采样] --> F[光流]
```

图中：先为所有像素对计算 4D 相关体（只算一次）；然后用循环的 GRU
更新算子反复迭代：每次根据当前光流估计，从相关体中查表取出对应的局部代价，输出光流的残差更新。

核心设计：

  - **全对相关体**：对 $H\\times W$ 个像素，两两计算内积，得到 $H\\times W\\times H\\times
    W$ 的 4D 体，能捕获任意大小的位移；在最后两维上做平均池化得到多尺度。
  - **迭代更新**：类似优化算法的迭代细化，参数共享，可以任意设定迭代步数，在精度与速度之间折中，每一步都有监督：

$$ \\mathcal{L}=\\sum\_{i=1}^{N}\\gamma^{N-i}\\lVert
\\mathbf{f}\_{gt}-\\mathbf{f}\_i\\rVert\_1 $$

其中 $\\mathbf{f}\_i$ 为第 $i$ 次迭代的光流预测，$\\gamma\<1$（如 0.8）使后面迭代的权重更大。

  - 凸上采样：用学习的掩码对 1/8 分辨率光流做加权上采样，保持边界锐利。

结果：Sintel、KITTI 上的误差大幅低于此前方法；泛化性强。

## 后续发展

| 方法                  | 改进                     |
| ------------------- | ---------------------- |
| GMA                 | 引入全局运动聚合，处理遮挡          |
| FlowFormer / GMFlow | 用 Transformer 构建、聚合代价体 |
| SEA-RAFT、RAFT 轻量化   | 加速、减少迭代                |
| UniMatch            | 光流、立体匹配、深度统一架构         |
| 基础模型光流              | 基于大规模预训练与视频扩散特征        |

表中为 RAFT 之后的主要改进方向。

## 使用

``` python
import torch, torchvision
from torchvision.models.optical_flow import raft_large, Raft_Large_Weights
w = Raft_Large_Weights.DEFAULT
model = raft_large(weights=w).eval()
flow_list = model(img1_batch, img2_batch)    # 列表，最后一个为最终光流 (B,2,H,W)
```

可视化用 HSV 编码：色相表示方向、饱和度表示幅度（`torchvision.utils.flow_to_image`）。

## 应用

视频补帧与插帧、视频稳像、动作识别的运动特征（见
[视频理解](1705_ML_Tasks_Video_Action.md)）、跟踪、自动驾驶中的运动估计，以及场景流与
SLAM。与立体匹配的关系：立体匹配是一维（沿极线）的光流，见
[视差与深度](1725_3D_Camera_Stereo_Disparity.md)。

## Reference

  - [Dosovitskiy et al., FlowNet: Learning Optical Flow with
    Convolutional Networks](https://arxiv.org/abs/1504.06852)
  - [Sun et al., PWC-Net](https://arxiv.org/abs/1709.02371)
  - [Teed & Deng, RAFT: Recurrent All-Pairs Field Transforms for Optical
    Flow](https://arxiv.org/abs/2003.12039)
