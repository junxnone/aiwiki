-----

| Title     | ML Tasks Image Detection OBB                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:25:27Z`                                 |
| Updated @ | `2026-12-07T14:57:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1690) |

-----

# 旋转框检测

遥感、文字、货架、传送带上的目标常有任意朝向，用水平框会包含大量背景，且相邻目标的框重叠严重。旋转框（Oriented Bounding
Box, OBB）能紧密包围目标并给出方向。

## 旋转框表示

| 表示                      | 参数                              | 特点                             |
| ----------------------- | ------------------------------- | ------------------------------ |
| 五参数 $(x,y,w,h,\\theta)$ | 中心、宽高、角度                        | 最常用，角度范围与定义（OpenCV 长边/短边）易混淆   |
| 八参数（四个顶点）               | $(x\_1,y\_1,\\ldots,x\_4,y\_4)$ | 无角度歧义，但顶点顺序有歧义，不保证为矩形          |
| 高斯分布表示                  | 均值 + 协方差                        | 连续无歧义，可用 KLD / Wasserstein 作损失 |

表中三种表示各有利弊。

### 角度周期性问题

角度在 $\\theta$ 与 $\\theta\\pm\\pi/2$（交换宽高）、$\\pm\\pi$
处存在周期性：数值差很大但框几乎相同，直接对 $\\theta$
做 L1 回归会产生损失跳变。边界处的预测在“边界问题”上学习困难。

解决方法：

  - 把角度回归转成分类（CSL，环形平滑标签）。
  - 用高斯分布表示（GWD、KLD），把框转为二维高斯，损失连续：

$$
\\Sigma=R,\\mathrm{diag}\!\\left(\\tfrac{w^2}{4},\\tfrac{h^2}{4}\\right)R^{\\top},\\quad
R=\\begin{bmatrix}\\cos\\theta&-\\sin\\theta\\\\sin\\theta&\\cos\\theta\\end{bmatrix}
$$

其中：

  - $R$：旋转矩阵；$w,h$：框的宽高；$\\Sigma$：对应二维高斯的协方差矩阵（均值为框中心）

两个框的相似度即两个高斯分布的距离，对 $\\theta$ 周期性天然不敏感。

## 旋转 IoU 与损失

旋转 IoU 为两个旋转矩形交集面积与并集面积之比，需要求凸多边形交集（Sutherland-Hodgman 裁剪），不可直接导出梯度。方案：

| 方案          | 说明                                                |
| ----------- | ------------------------------------------------- |
| 直接可导的旋转 IoU | 如 mmcv / Detectron 提供的 CUDA 实现，计算开销大              |
| 近似 IoU 损失   | 如 PIoU、ProbIoU，把框视为高斯，用 Bhattacharyya 距离计算相似度，可求导 |
| GWD / KLD   | 高斯 Wasserstein 距离、KL 散度，转化为可微回归损失                 |

表中是旋转回归损失的几类方案。以 ProbIoU 为例，两个高斯 $\\mathcal{N}\_1,\\mathcal{N}\_2$ 的
Bhattacharyya 距离：

$$
D\_B=\\tfrac18(\\mu\_1-\\mu\_2)^{\\top}\\Sigma^{-1}(\\mu\_1-\\mu\_2)+\\tfrac12\\ln\\frac{\\det\\Sigma}{\\sqrt{\\det\\Sigma\_1\\det\\Sigma\_2}},\\quad
\\Sigma=\\tfrac{\\Sigma\_1+\\Sigma\_2}{2} $$

其中：

  - $\\mu\_i$：第 $i$ 个框的中心；$\\Sigma\_i$：协方差；$\\Sigma$：两者平均
  - 取 $\\mathrm{ProbIoU}=1-\\sqrt{1-e^{-D\_B}}$ 作为相似度，值在 0–1，类似 IoU，见
    [IoU](0383_ML_Metrics_Detection_IoU.md)

## 常见检测器与使用

  - 两阶段：RoI Transformer、Oriented R-CNN；单阶段：R3Det、S2A-Net、Rotated
    RetinaNet / FCOS。
  - Ultralytics YOLO 的 OBB 版本：`yolo11n-obb.pt`，训练标注格式为四个顶点的归一化坐标 `class
    x1 y1 x2 y2 x3 y3 x4 y4`，见 [Ultralytics](1681_Tools_Ultralytics.md)。
  - 数据集：DOTA、HRSC2016、DIOR-R；评估使用旋转 IoU 的 mAP。
  - 水平框 NMS 要替换为旋转 NMS，见 [NMS](1692_ML_Tasks_Image_Detection_NMS.md)。

## 选型

目标朝向任意、密集排列时用旋转框；目标近似水平或只需粗定位时用水平框，标注与推理更简单。

## Reference

  - [Yang et al., Rethinking Rotated Object Detection with Gaussian
    Wasserstein Distance Loss](https://arxiv.org/abs/2101.11952)
  - [Llerena et al., Gaussian Bounding Boxes and Probabilistic
    Intersection-over-Union](https://arxiv.org/abs/2106.06072)
  - [DOTA Dataset](https://captain-whu.github.io/DOTA/)
