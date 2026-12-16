-----

| Title     | 3D Algos 3DGS                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:39:19Z`                                 |
| Updated @ | `2026-12-16T09:23:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1730) |

-----

# 3D 高斯泼溅

  - 高斯泼溅 Gaussian Splatting

3DGS（Kerbl 等，SIGGRAPH 2023）用数百万个三维高斯椭球显式表示场景，通过可微的光栅化（splatting）渲染，既能达到
NeRF 级别的质量，又能做到 1080p 实时渲染（≥ 100 FPS），训练仅需几十分钟。对比隐式方法见
[NeRF](1729_3D_Algos_NeRF.md)。

## 场景表示

场景由一组三维高斯组成，每个高斯有：

| 属性                                    | 含义                                |
| ------------------------------------- | --------------------------------- |
| 位置 $\\boldsymbol\\mu\\in\\mathbb R^3$ | 中心                                |
| 协方差 $\\Sigma$                         | 形状与朝向（通过缩放 $S$ 和旋转 $R$ 参数化，保证半正定） |
| 不透明度 $\\alpha\\in\[0,1\]$             | 透明度                               |
| 球谐系数 SH                               | 与视角相关的颜色（通常 3 阶，每通道 16 个系数）       |

表中是每个高斯的可学习参数。三维高斯的形式：

$$ G(\\mathbf x)=\\exp\!\\Big(-\\tfrac12(\\mathbf
x-\\boldsymbol\\mu)^{\\top}\\Sigma^{-1}(\\mathbf
x-\\boldsymbol\\mu)\\Big),\\qquad \\Sigma=R,S,S^{\\top}R^{\\top} $$

其中：

  - $\\mathbf x$：三维空间中的点；$\\boldsymbol\\mu$：高斯中心
  - $R$：由四元数表示的旋转矩阵（见 [旋转表示](1723_3D_Rotation.md)）；$S$：三轴缩放的对角矩阵
  - 用 $R,S$ 参数化是为了在梯度下降中始终保持 $\\Sigma$ 为合法的协方差矩阵

## 渲染：投影与 α 混合

1.  **投影**：把三维高斯投影到图像平面，得到二维高斯（椭圆），其协方差：

$$ \\Sigma'=J,W,\\Sigma,W^{\\top}J^{\\top} $$

其中：

  - $W$：从世界到相机坐标的视图变换；$J$：透视投影在高斯中心处的仿射近似（雅可比矩阵）
  - $\\Sigma'$ 取 $2\\times2$ 的子块作为屏幕空间椭圆的形状

<!-- end list -->

2.  **分块排序**：把屏幕划分为 16×16 的 tile，每个高斯分配到它覆盖的 tile，按深度排序（GPU 基数排序）。
3.  **α 混合**：对每个像素按从前到后的顺序合成：

$$ C=\\sum\_{i\\in\\mathcal
N}c\_i,\\alpha\_i\\prod\_{j=1}^{i-1}(1-\\alpha\_j),\\qquad
\\alpha\_i=o\_i\\cdot G\_i'(\\mathbf p) $$

其中：

  - $\\mathcal N$：覆盖该像素、按深度排序的高斯集合；$c\_i$：由 SH 与视角方向计算出的颜色
  - $o\_i$：第 $i$ 个高斯的不透明度；$G\_i'(\\mathbf p)$：该高斯在像素 $\\mathbf p$
    处的二维高斯值
  - 此式与 NeRF 离散体渲染的形式相同，只是这里是显式地对排序后的高斯累积，没有对每条光线做大量 MLP 查询，因此快得多

整个光栅化过程可微，梯度回传到所有高斯的属性。

## 训练流程

``` mermaid
flowchart TD
    A["多视角图像 + COLMAP 位姿和稀疏点云"] --> B["用稀疏点初始化高斯"]
    B --> C["随机选一个训练视角, 可微渲染"]
    C --> D["损失: L1 + D-SSIM"]
    D --> E["反向传播, Adam 更新"]
    E --> F{"每 100 次迭代: 密度控制"}
    F --> G["克隆/分裂/剪枝"]
    G --> C
    F --> C
```

图中：用 SfM 稀疏点云初始化高斯，反复随机选视角渲染、与真实图像比较、更新参数，并周期性地增加或删除高斯（自适应密度控制）。

损失：

$$ \\mathcal L=(1-\\lambda),\\mathcal L\_1+\\lambda,\\mathcal
L\_{\\text{D-SSIM}},\\quad\\lambda=0.2 $$

其中 $\\mathcal L\_1$ 为渲染图与真值的 L1 误差，$\\mathcal L\_{\\text{D-SSIM}}$
为结构相似性损失，$\\lambda$ 为两者权重。

自适应密度控制：

| 操作     | 触发条件              | 做法                      |
| ------ | ----------------- | ----------------------- |
| 克隆     | 位置梯度大、且高斯较小（欠重建）  | 复制一份并沿梯度方向移动            |
| 分裂     | 位置梯度大、且高斯较大（过度覆盖） | 分裂为两个更小的高斯              |
| 剪枝     | 不透明度低于阈值          | 删除                      |
| 不透明度重置 | 每隔数千次迭代           | 把不透明度压低，让没用的高斯被剪掉，消除漂浮物 |

表中列出了密度控制的四种机制，使高斯数量与分布适应场景几何。

使用（官方实现）：

``` bash
python train.py -s data/scene          # data/scene 含 images/ 与 sparse/ (COLMAP)
python render.py -m output/xxxx
```

初始化依赖 SfM（见 [SfM](1727_3D_Algos_SfM.md)）；若没有 COLMAP 结果，可用 DUSt3R、VGGT
等估计。

## 优缺点与扩展

| 方面        | 说明                                             |
| --------- | ---------------------------------------------- |
| 优点        | 训练快、渲染实时、显式表示便于编辑与导出                           |
| 缺点        | 内存占用大（数百万高斯，数百 MB 到 GB）；几何表面不精确，有漂浮物；视角稀疏时易过拟合 |
| 表面重建      | 2DGS、SuGaR、GOF：把高斯约束为面片以提取网格                   |
| 压缩        | 量化、剪枝、哈希编码（Compact3D、LightGaussian）            |
| 动态场景      | 4DGS、Deformable 3DGS                           |
| SLAM / 生成 | SplaTAM、GS-SLAM；DreamGaussian 等文本/图像到三维        |

应用：新视角合成、数字孪生、AR/VR、机器人场景表示、与 [SLAM](1728_3D_Algos_SLAM.md) 结合做稠密建图。

## Reference

  - [Kerbl et al., 3D Gaussian Splatting for Real-Time Radiance Field
    Rendering](https://arxiv.org/abs/2308.04079)
  - [graphdeco-inria/gaussian-splatting](https://github.com/graphdeco-inria/gaussian-splatting)
  - [Huang et al., 2D Gaussian
    Splatting](https://arxiv.org/abs/2403.17888)
