-----

| Title     | ML Tasks Image Matting                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:26:33Z`                                 |
| Updated @ | `2026-12-07T14:58:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1695) |

-----

# 图像抠图

抠图（Image Matting）与分割的区别：分割为每个像素分配二值类别（前景/背景），抠图要估计每个像素的透明度
$\\alpha\\in\[0,1\]$，能处理头发、烟雾、玻璃等半透明边缘，用于人像换背景、影视合成。

## 合成公式

$$ I=\\alpha F+(1-\\alpha)B $$

其中：

  - $I$：观察到的图像像素颜色；$F$：前景颜色；$B$：背景颜色
  - $\\alpha\\in\[0,1\]$：前景不透明度，1 为完全前景，0 为完全背景

每个像素有 7 个未知量（$\\alpha$ 1 个，$F,B$ 各 3 个）但只有 3 个已知量（$I$ 的
RGB），因此是欠定问题，需要额外约束，如 Trimap。

## Trimap 抠图

Trimap 把图像分成三个区域：

| 区域   | 取值          | 含义         |
| ---- | ----------- | ---------- |
| 确定前景 | $\\alpha=1$ | 白          |
| 确定背景 | $\\alpha=0$ | 黑          |
| 未知区域 | 待估计         | 灰，通常是边缘过渡带 |

表中三类区域；算法只需要在未知区域估计 $\\alpha$，难度大大降低。

方法演进：

  - 传统：基于采样（Bayesian Matting，从邻近已知区域采样 $F,B$）、基于传播（Closed-Form
    Matting，假设局部颜色线性，解稀疏线性方程）。
  - 深度学习：Deep Image Matting（DIM）以图像和 Trimap 拼接为输入，编码器–解码器预测
    $\\alpha$，再用小网络精修；后续有 IndexNet、GCA、MatteFormer 等。

损失：$\\alpha$ 的 L1 损失，加上合成损失（用预测 $\\alpha$ 和真值 $F,B$ 重新合成图像与原图比较）：

$$
\\mathcal{L}=\\lVert\\hat\\alpha-\\alpha\\rVert\_1+\\lVert\\hat\\alpha
F+(1-\\hat\\alpha)B-I\\rVert\_1 $$

其中 $\\hat\\alpha$ 为预测的 alpha，第二项约束合成结果与输入图像一致。

Trimap 的获得：人工绘制代价高，常用方式是先做分割，再对分割边界做膨胀与腐蚀得到未知区域（可结合
[形态学](0344_OpenCV_IP_Filter_morphology.md) 与
[GrabCut](1663_CV_Segmentation_GrabCut.md) 等）。

## 无 Trimap 抠图

目标：只给一张图像，直接输出 alpha，用于实时人像。

| 方法                   | 思路                                                              |
| -------------------- | --------------------------------------------------------------- |
| 两阶段                  | 先语义分割得到粗掩码，再作为 Trimap 做抠图                                       |
| Background Matting   | 额外输入一张背景图（无人场景）作为先验                                             |
| MODNet               | 实时人像抠图，分解为语义估计、细节预测、融合三个子任务，无需 Trimap                           |
| Robust Video Matting | 引入循环网络做时序一致，视频稳定                                                |
| 基础模型 + 抠图            | 用 [SAM](0414_LM_VLM_SAM.md) 提供粗掩码，ViTMatte、Matting Anything 等精修 |

表中从上到下对辅助信息的依赖越来越少。无 Trimap 方法对通用物体的泛化弱于有 Trimap 的方法，人像场景表现最好。

## 评估指标

在未知区域评估预测
$\\hat\\alpha$：SAD（绝对误差和）、MSE、Grad（梯度误差，衡量边缘细节）、Conn（连通性误差）。Composition-1k、AIM-500、Distinctions-646
是常用数据集。

## 选型

  - 影视、电商，追求边缘细节：Trimap 方法 + 人工/半自动 Trimap。
  - 视频会议、直播：实时无 Trimap 模型（MODNet、RVM）。
  - 通用物体：SAM 分割后接抠图精修。

## Reference

  - [Xu et al., Deep Image Matting](https://arxiv.org/abs/1703.03872)
  - [Ke et al., MODNet: Real-Time Trimap-Free Portrait
    Matting](https://arxiv.org/abs/2011.11961)
  - [Lin et al., Robust High-Resolution Video Matting with Temporal
    Guidance](https://arxiv.org/abs/2108.11515)
  - [Levin et al., A Closed-Form Solution to Natural Image
    Matting](https://ieeexplore.ieee.org/document/4359322)
