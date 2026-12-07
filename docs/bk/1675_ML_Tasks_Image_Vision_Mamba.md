-----

| Title     | ML Tasks Image Vision Mamba                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:20:46Z`                                 |
| Updated @ | `2026-12-07T14:56:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1675) |

-----

# 状态空间模型用于视觉

自注意力的计算量随序列长度平方增长，处理高分辨率图像代价巨大。状态空间模型（SSM，尤其是
Mamba）以线性复杂度建模长程依赖，被引入视觉领域作为
Transformer 的替代。

## 状态空间模型基础

连续系统：

$$ h'(t)=A,h(t)+B,x(t),\\qquad y(t)=C,h(t) $$

其中：

  - $x(t)$：输入信号；$y(t)$：输出信号；$h(t)$：隐状态
  - $A,B,C$：系统矩阵（可学习）

用步长 $\\Delta$ 离散化（零阶保持）后得到递推形式：

$$ h\_t=\\bar A,h\_{t-1}+\\bar B,x\_t,\\qquad y\_t=C,h\_t,\\qquad \\bar
A=e^{\\Delta A},\\ \\bar B=(\\Delta A)^{-1}(e^{\\Delta A}-I)\\Delta B $$

其中：

  - $\\bar A,\\bar B$：离散化后的参数；$\\Delta$：时间步长，控制记忆长短
  - 递推形式推理为 $O(L)$、状态大小固定；同一个线性系统也可以展开成长卷积，训练时用并行（S4）

## Mamba 的改进

S4 的参数与输入无关（线性时不变）。Mamba 让 $B,C,\\Delta$
随输入变化（选择性机制），能够依据内容选择性地记住或忘记信息，同时用硬件感知的并行扫描（parallel
scan）保持高效。

| 模型          | 复杂度      | 全局建模 | 特点       |
| ----------- | -------- | ---- | -------- |
| CNN         | $O(L)$   | 靠堆叠  | 局部性强     |
| Transformer | $O(L^2)$ | 直接   | 强但贵      |
| Mamba       | $O(L)$   | 递推状态 | 线性、长序列友好 |

表中对比三类结构：Mamba 在序列长度很大时优势明显。

## 视觉中的难点与方案

SSM 是一维因果序列模型，而图像是二维的，没有天然顺序。

  - Vision Mamba（Vim）：把图像分 patch 后展平，并同时做前向与后向扫描（双向 SSM），加入位置编码。
  - VMamba：提出交叉扫描（Cross-Scan），沿四个方向（左上→右下、右下→左上等）展开 patch 序列分别用 SSM
    处理，再合并，使每个位置都能接收来自各方向的信息，称为 SS2D 模块。
  - 下游：Mamba 也被用于分割（U-Mamba）、遥感、医学图像、点云、视频等长序列场景。

<!-- end list -->

``` mermaid
flowchart LR
    I[图像 patch] --> S1[→ 扫描]
    I --> S2[← 扫描]
    I --> S3[↓ 扫描]
    I --> S4[↑ 扫描]
    S1 --> M[合并]
    S2 --> M
    S3 --> M
    S4 --> M
    M --> O[输出特征]
```

图中：四个方向的扫描分别由共享或独立的 SSM 处理，最后融合，用来弥补一维模型缺少二维邻域关系的问题。

## 现状与评价

  - 在 ImageNet 分类、COCO 检测、ADE20K 分割上，VMamba 等达到与
    [Swin](1674_ML_Transformer_Swin.md) 相近甚至更好的精度，且在高分辨率输入下吞吐更高。
  - 但在训练效率、精度上限、生态与部署支持方面尚不及成熟的 CNN / Transformer；有研究指出对于分类任务，Mamba
    并非必要。
  - 适用建议：输入分辨率高、序列长（遥感、医学、视频）时值得尝试；一般场景优先成熟骨干。

## Reference

  - [Gu & Dao, Mamba: Linear-Time Sequence Modeling with Selective State
    Spaces](https://arxiv.org/abs/2312.00752)
  - [Zhu et al., Vision Mamba](https://arxiv.org/abs/2401.09417)
  - [Liu et al., VMamba](https://arxiv.org/abs/2401.10166)
