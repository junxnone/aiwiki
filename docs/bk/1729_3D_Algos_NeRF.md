-----

| Title     | 3D Algos NeRF                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:39:15Z`                                 |
| Updated @ | `2026-12-07T15:00:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1729) |

-----

# NeRF：体渲染原理与加速

NeRF（Neural Radiance Fields，Mildenhall 等 2020）用一个 MLP
隐式表示一个三维场景：输入空间位置和视角方向，输出该点的颜色和体密度。通过可微体渲染，只用带位姿的多视角图像训练，就能合成新视角。位姿通常由
[SfM](1727_3D_Algos_SfM.md)（COLMAP）提供。

## 场景表示

$$ F\_\\Theta:\\ (\\mathbf x,\\mathbf d)\\ \\to\\ (\\mathbf c,\\sigma)
$$

其中：

  - $\\mathbf x=(x,y,z)$：空间位置；$\\mathbf d$：观察方向
  - $\\mathbf c$：该点沿 $\\mathbf d$ 方向发出的 RGB
    颜色（与视角相关，可表达高光）；$\\sigma\\ge0$：体密度（光线在此处被“阻挡”的微分概率，与视角无关）

## 体渲染

沿一条相机光线 $\\mathbf r(t)=\\mathbf o+t\\mathbf d$ 积分，得到像素颜色：

$$ C(\\mathbf r)=\\int\_{t\_n}^{t\_f}T(t),\\sigma(\\mathbf
r(t)),\\mathbf c(\\mathbf r(t),\\mathbf d),dt,\\qquad
T(t)=\\exp\!\\Big(-\\int\_{t\_n}^{t}\\sigma(\\mathbf r(s)),ds\\Big) $$

其中：

  - $t\_n,t\_f$：光线的近、远采样边界；$T(t)$：透射率，光线从 $t\_n$ 传播到 $t$ 而没有被阻挡的概率
  - $\\sigma,\\mathbf c$：该处贡献的颜色；越靠前、密度越高的点权重越大

数值离散（分层采样 $N$ 个点）：

$$ \\hat C(\\mathbf
r)=\\sum\_{i=1}^{N}T\_i\\big(1-e^{-\\sigma\_i\\delta\_i}\\big)\\mathbf
c\_i,\\qquad T\_i=\\exp\!\\Big(-\\sum\_{j\<i}\\sigma\_j\\delta\_j\\Big)
$$

其中：

  - $\\delta\_i=t\_{i+1}-t\_i$：相邻采样点间隔；$\\alpha\_i=1-e^{-\\sigma\_i\\delta\_i}$：该段的不透明度
  - 这与 alpha 合成一致：$T\_i\\alpha\_i$ 是该点的权重，权重和为不透明度，剩余部分与背景混合

训练损失：渲染像素颜色与真实像素的均方误差：

$$ \\mathcal L=\\sum\_{\\mathbf r\\in\\mathcal R}\\big\\lVert\\hat
C(\\mathbf r)-C\_{gt}(\\mathbf r)\\big\\rVert\_2^2 $$

其中 $\\mathcal R$ 为一个批次的随机光线。整个渲染过程可微，因此梯度可传回 MLP。

``` mermaid
flowchart LR
    A["相机光线 o + t d"] --> B["沿光线采样 N 个点"]
    B --> C["位置编码"]
    C --> D["MLP: (σ, c)"]
    D --> E["体渲染累积"]
    E --> F[像素颜色]
    F --> G["与真值比较的 MSE"]
```

图中：每条光线上采样点经位置编码后送入 MLP，得到密度与颜色，通过体渲染积分为像素颜色，与真实像素比较并反传梯度。

## 关键技巧

  - **位置编码**：MLP 偏向学习低频，将输入映射到高频：$\\gamma(p)=(\\sin(2^0\\pi
    p),\\cos(2^0\\pi p),\\ldots,\\sin(2^{L-1}\\pi p),\\cos(2^{L-1}\\pi
    p))$，其中 $L$ 为频带数，用于恢复细节。
  - **分层采样（粗/细网络）**：先均匀采样得到粗权重，再按权重分布重要性采样，把采样点集中在物体表面附近。
  - **视角依赖**：颜色依赖 $\\mathbf d$，密度不依赖，保证几何多视角一致。

## NeRF 的问题与加速

原始 NeRF 每个场景训练需要数小时到数天，渲染一张图需数十秒，主要因为每条光线要对大 MLP 做几百次查询。

| 方法                      | 加速思路                                 | 速度          |
| ----------------------- | ------------------------------------ | ----------- |
| Instant-NGP             | 多分辨率哈希编码 + 小 MLP + CUDA 优化，哈希表存可学习特征 | 训练秒到分钟，实时渲染 |
| Plenoxels               | 稀疏体素网格 + 球谐系数，不用神经网络                 | 训练数分钟       |
| TensoRF                 | 张量分解表示辐射场                            | 快，模型小       |
| DVGO                    | 直接体素网格优化                             | 分钟级         |
| Mip-NeRF / Mip-NeRF 360 | 抗锯齿（锥形采样）、无界场景                       | 质量高，仍较慢     |
| Nerfacto / NerfStudio   | 融合各种技巧的实用框架                          | 分钟级，易用      |

表中从上到下是不同的加速路线：把“慢的 MLP”替换成“快的显式/混合特征结构”。以 Instant-NGP
为例，哈希编码把空间划分成多个分辨率的网格，网格顶点通过哈希映射到一个固定大小的可训练特征表，对一个点在各分辨率插值得到特征后拼接再送入小
MLP；因为特征表承担了存储，MLP 可以很小，所以速度极快。

另外：

  - 空间跳跃：用占据网格（occupancy grid）跳过空区域，不在其上采样。
  - 提前终止：透射率 $T$ 小到一定程度时停止采样。

## 应用与局限

  - 新视角合成、三维重建（用 SDF 的 NeuS、VolSDF 提取表面）、数字人、机器人场景表示。
  - 局限：需要准确位姿，动态场景困难，反光/透明物体难，训练与渲染较慢（相对于
    [3DGS](1730_3D_Algos_3DGS.md)），表面质量不如显式重建。

## Reference

  - [Mildenhall et al., NeRF: Representing Scenes as Neural Radiance
    Fields for View Synthesis](https://arxiv.org/abs/2003.08934)
  - [Müller et al., Instant Neural Graphics Primitives with a
    Multiresolution Hash Encoding](https://arxiv.org/abs/2201.05989)
  - [Barron et al., Mip-NeRF 360](https://arxiv.org/abs/2111.12077)
  - [nerfstudio](https://docs.nerf.studio/)
