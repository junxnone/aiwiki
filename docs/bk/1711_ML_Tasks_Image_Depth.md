-----

| Title     | ML Tasks Image Depth                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:32:47Z`                                 |
| Updated @ | `2026-12-07T14:59:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1711) |

-----

# 单目深度估计

从单张 RGB
图像预测每个像素到相机的距离。单目深度本质上是病态的（尺度歧义），但深度网络可以利用物体大小、遮挡、透视等线索推断。双目、结构光等主动测量见
[3D Camera](0040_3D_Camera.md)、[双目](0307_3D_Camera_双目.md)。

## 相对深度与绝对深度

| 类型       | 输出                     | 含义            | 难点                  |
| -------- | ---------------------- | ------------- | ------------------- |
| 度量（绝对）深度 | 真实米数                   | 可直接用于机器人、自动驾驶 | 依赖相机内参与场景尺度，跨数据集泛化差 |
| 相对深度     | 与真实深度相差一个未知的尺度（和平移）的深度 | 只保证远近关系       | 缺少真实尺度，无法直接测量       |
| 逆深度 / 视差 | 与深度成反比                 | 近处分辨率高        | 需要转换                |

表中区分三种输出。相对深度的评价需要先对齐尺度与平移：

$$ (s^{*},t^{*})=\\arg\\min\_{s,t}\\sum\_i\\big(s,\\hat
d\_i+t-d\_i\\big)^2 $$

其中：

  - $\\hat d\_i$：预测的相对深度（或视差）；$d\_i$：真值
  - $s,t$：对每张图单独拟合的尺度与平移，对齐后再计算 AbsRel 等误差

指标：AbsRel $=\\frac1N\\sum\\frac{|\\hat
d-d|}{d}$、RMSE、$\\delta\_1$（预测值与真值比例在 1.25 以内的像素比例）。

## 尺度不变损失

训练时需要抵抗尺度歧义，MiDaS 与 Eigen 等使用尺度与平移不变的损失；Eigen 的尺度不变对数损失：

$$ \\mathcal{L}=\\frac1n\\sum\_i
e\_i^2-\\frac{\\lambda}{n^2}\\Big(\\sum\_i e\_i\\Big)^2,\\qquad
e\_i=\\log\\hat d\_i-\\log d\_i $$

其中：

  - $e\_i$：第 $i$ 个像素的对数深度误差；$n$：像素数
  - $\\lambda\\in\[0,1\]$：为 1 时完全尺度不变（整体平移 $\\log d$ 不会改变损失），为 0
    时变成普通的对数 MSE

## 零样本相对深度：MiDaS 与 Depth Anything

  - **MiDaS**：混合多个异构数据集（不同深度来源、尺度）训练，使用尺度平移不变损失，实现跨场景零样本相对深度估计。后续 DPT 使用
    ViT 骨干。
  - **Depth Anything（v1, 2024）**：采用 [DINOv2](1679_ML_SSL_DINOv2.md)
    作为编码器 + DPT 解码器；利用约 6200
    万未标注图像，通过教师模型生成伪标签进行自训练，并加入强扰动（颜色、CutMix）与保持语义特征对齐（用
    DINOv2 特征作辅助监督），显著提升泛化与细节。
  - **Depth Anything
    V2**：用高质量合成数据训练教师模型（合成数据标签精确，边界细节好），再用教师的伪标签训练学生；提供小到大多种尺寸（Small
    约 25M 参数）。
  - **度量深度**：Depth Pro、Metric3D、UniDepth 等通过输入相机内参或联合估计焦距得到绝对尺度；也可以对
    Depth Anything 在特定场景（室内 NYU、室外 KITTI）上微调得到度量版本。

<!-- end list -->

``` python
from transformers import pipeline
depth = pipeline("depth-estimation", model="depth-anything/Depth-Anything-V2-Small-hf")
out = depth(pil_img)["depth"]     # 相对深度图（越亮越近）
```

## 从深度图到三维

已知内参 $K$ 与度量深度 $d(u,v)$，可反投影为点云：

$$ \\mathbf{X}=d(u,v),K^{-1}\\begin{bmatrix}u\\v\\1\\end{bmatrix} $$

其中：

  - $(u,v)$：像素坐标；$K$：相机内参矩阵，见 [相机内参](0547_Media_Image_Camera_相机内参.md)
  - $\\mathbf{X}$：相机坐标系下的三维点；之后可以用 [点云](0423_3D_Cloud.md) 方法处理

对相对深度需要先估计尺度（例如用已知尺寸的物体或稀疏的激光点校正）才能得到真实三维。

## 应用与局限

| 应用                   | 说明                                       |
| -------------------- | ---------------------------------------- |
| 背景虚化、重对焦             | 相对深度即可                                   |
| 三维照片、AR 遮挡           | 相对深度即可                                   |
| 条件生成（ControlNet 深度图） | 见 [ControlNet](0407_paper_ControlNet.md) |
| 机器人避障、自动驾驶           | 需要度量深度，精度和稳定性要求高                         |

局限：透明、镜面、纯色（无纹理）表面易失败；边界处细节模糊；单目度量深度的误差通常在百分之几到十几，不能替代测量级传感器；视频逐帧推理会闪烁，需要时序一致性方法（Video
Depth Anything）。

## Reference

  - [Ranftl et al., Towards Robust Monocular Depth Estimation: Mixing
    Datasets for Zero-shot Cross-dataset Transfer
    (MiDaS)](https://arxiv.org/abs/1907.01341)
  - [Yang et al., Depth Anything](https://arxiv.org/abs/2401.10891)
  - [Yang et al., Depth Anything V2](https://arxiv.org/abs/2406.09414)
  - [Eigen et al., Depth Map Prediction from a Single Image using a
    Multi-Scale Deep Network](https://arxiv.org/abs/1406.2283)
