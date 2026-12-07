-----

| Title     | CV Segmentation GrabCut                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:17:52Z`                                 |
| Updated @ | `2026-12-07T14:55:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1663) |

-----

# GrabCut 与图割

图割（Graph Cut）把分割写成能量最小化问题，用最小割求全局最优解。GrabCut
在此基础上，用户只需画一个矩形框，就能提取前景。传统分割总览见
[传统图像分割](0158_CV_TIS.md)。

## 能量模型

给每个像素一个标签 $\\alpha\_p\\in{0,1}$（背景 / 前景），最小化：

$$
E(\\alpha)=\\sum\_{p}D\_p(\\alpha\_p)+\\lambda\\sum\_{(p,q)\\in\\mathcal{N}}V\_{pq}(\\alpha\_p,\\alpha\_q)
$$

其中：

  - $D\_p$：数据项，像素 $p$ 取该标签的代价，由前景/背景颜色模型给出（越像该类代价越低）
  - $V\_{pq}$：平滑项，邻域像素标签不同的惩罚，$V\_{pq}=\[\\alpha\_p\\ne\\alpha\_q\]\\exp(-\\beta\\lVert
    I\_p-I\_q\\rVert^2)$，颜色差异越大惩罚越小，所以边界倾向落在边缘处
  - $\\mathcal{N}$：像素邻接关系（4 或 8 邻域）；$\\lambda$：平滑权重

## 图与最小割

构图：每个像素是一个节点，另加源点 $S$（前景）与汇点 $T$（背景）。

``` mermaid
flowchart LR
    S((S 前景)) -->|数据项| P1((像素 p))
    S -->|数据项| P2((像素 q))
    P1 -->|平滑项| P2
    P1 -->|数据项| T((T 背景))
    P2 -->|数据项| T
```

图中：像素与源汇点之间的边权为数据项，像素之间的边权为平滑项；最小割把节点划分成与 $S$ 连通和与 $T$
连通两部分，被割断的边的权重和正是能量
$E$，因此最小割等价于能量最小化，可用最大流算法求解。

## GrabCut 迭代

GrabCut 不要求给出完整的前景/背景种子，而是用颜色模型自己学习：

1.  用户画矩形：框外为确定背景，框内为“可能前景”。
2.  用高斯混合模型（GMM，各 5 个分量）分别建模前景与背景的颜色分布，作为数据项。
3.  构图并做图割，得到新的前景/背景划分。
4.  用新划分重新估计 GMM，回到第 3 步，迭代直至收敛（通常 5 次左右）。
5.  可选：用户用笔刷补充确定前景/背景，修正错误。

<!-- end list -->

``` python
mask = np.zeros(img.shape[:2], np.uint8)
bgd = np.zeros((1, 65), np.float64); fgd = np.zeros((1, 65), np.float64)
cv2.grabCut(img, mask, rect, bgd, fgd, 5, cv2.GC_INIT_WITH_RECT)
fg = np.where((mask == 1) | (mask == 3), 255, 0).astype(np.uint8)
```

其中 mask 取值：0 确定背景、1 确定前景、2 可能背景、3 可能前景。

## 特点

| 优点        | 缺点                |
| --------- | ----------------- |
| 交互少，一个框即可 | 前景背景颜色相近时失败       |
| 边界贴合边缘    | 每次需迭代，较慢（几百毫秒到秒级） |
| 可用笔刷逐步修正  | 非语义，不知道物体是什么      |

表中说明利弊。现在交互式分割多使用 [SAM](0414_LM_VLM_SAM.md) 这类基础模型，但 GrabCut
因无需训练、可解释，仍用于快速标注与抠图预处理，也和
[抠图](1695_ML_Tasks_Image_Matting.md) 中的 Trimap 生成相关。

## Reference

  - [Rother et al., GrabCut: Interactive Foreground Extraction using
    Iterated Graph
    Cuts](https://www.microsoft.com/en-us/research/publication/grabcut-interactive-foreground-extraction-using-iterated-graph-cuts/)
  - [Boykov & Jolly, Interactive Graph
    Cuts](https://www.csd.uwo.ca/~yuri/Papers/iccv01.pdf)
  - [OpenCV
    GrabCut](https://docs.opencv.org/4.x/d8/d83/tutorial_py_grabcut.html)
