-----

| Title     | CV Denoise NLMBM3D                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:14:24Z`                                 |
| Updated @ | `2026-12-07T14:54:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1649) |

-----

# 非局部均值（NLM）与 BM3D

局部滤波（高斯、双边）只用邻域像素，边缘和纹理容易被抹平。非局部方法利用图像的自相似性：在整幅图中寻找相似的块来共同去噪。噪声背景见
[图像噪声模型](1648_CV_Noise.md)，局部方法见
[双边滤波](0317_OpenCV_IP_Filter_bilateralFilter.md)。

## 非局部均值 NLM

用与当前像素邻域相似的所有像素的加权平均作为输出：

$$ \\hat f(p)=\\frac{1}{Z(p)}\\sum\_{q\\in\\Omega} w(p,q), f(q),\\qquad
w(p,q)=\\exp\!\\left(-\\frac{\\lVert P\_p-P\_q\\rVert\_2^2}{h^2}\\right)
$$

其中：

  - $p$：当前像素；$q$：搜索窗口 $\\Omega$ 内的任一像素
  - $P\_p,P\_q$：分别以 $p,q$ 为中心的图像块（patch）
  - $h$：滤波强度参数，越大越平滑
  - $Z(p)=\\sum\_q w(p,q)$：权重归一化

特点：块相似才有大权重，所以边缘不会被模糊；缺点是复杂度高 $O(N\\cdot|\\Omega|\\cdot|P|)$。

OpenCV：`cv2.fastNlMeansDenoising`（灰度）、`fastNlMeansDenoisingColored`（彩色）；关键参数：`h`、块大小（默认
7）、搜索窗口（默认 21）。

## BM3D

Block-Matching and 3D filtering，经典方法中去噪质量最高的之一。

``` mermaid
flowchart LR
    A[含噪图] --> B[块匹配: 找相似块并堆叠成 3D 组]
    B --> C[3D 变换 + 硬阈值收缩]
    C --> D[逆变换 + 聚合得到基础估计]
    D --> E[用基础估计再次匹配]
    E --> F[3D 变换 + 维纳滤波]
    F --> G[最终结果]
```

图中：两阶段结构。第一阶段用硬阈值得到基础估计，第二阶段用基础估计重新选块并做维纳滤波，进一步提升质量。

  - 把相似块堆叠成三维数组后，三维变换使信号能量集中在少数系数上，噪声分散在许多小系数里，因此阈值收缩可以保留信号、去除噪声。
  - 同一像素被多个块覆盖，聚合时加权平均，减轻块效应。

## 对比

| 方法      | 利用的信息       | 质量         | 速度     |
| ------- | ----------- | ---------- | ------ |
| 高斯 / 中值 | 局部邻域        | 低，边缘模糊     | 很快     |
| 双边      | 局部 + 灰度相似   | 中          | 快      |
| NLM     | 全局相似块       | 较高         | 慢      |
| BM3D    | 相似块 + 变换域稀疏 | 很高（传统方法最佳） | 更慢     |
| 深度网络    | 数据驱动        | 最高         | GPU 下快 |

表中从上到下去噪质量和计算量逐步增加；深度学习方法见 [深度去噪](1708_ML_Tasks_Image_Denoise.md)。BM3D
常作为深度去噪方法的对照基线。

## Reference

  - [Buades et al., A non-local algorithm for image
    denoising](https://www.iro.umontreal.ca/~mignotte/IFT6150/Articles/Buades-NonLocal.pdf)
  - [Dabov et al., Image denoising by sparse 3-D transform-domain
    collaborative filtering](https://webpages.tuni.fi/foi/GCF-BM3D/)
  - [OpenCV Image
    Denoising](https://docs.opencv.org/4.x/d5/d69/tutorial_py_non_local_means.html)
