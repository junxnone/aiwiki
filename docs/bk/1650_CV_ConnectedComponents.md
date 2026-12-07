-----

| Title     | CV ConnectedComponents                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:14:28Z`                                 |
| Updated @ | `2026-12-07T14:14:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1650) |

-----

# 连通域分析

二值化之后，需要把“一块块相连的前景”分别找出来并统计，这就是连通域（Connected
Components）分析，是缺陷计数、目标提取、OCR 切分的基础。二值化见
[二值化](0099_CV_BIN.md)。

## 连通性

  - 4 连通：只考虑上下左右。
  - 8 连通：再加上四个对角。
  - 前景用 8 连通、背景用 4 连通是一对互补的约定，能避免拓扑矛盾。

## 标记算法

### 两遍扫描（Two-Pass）

1.  第一遍：从上到下、从左到右扫描，对每个前景像素看左、上（8
    连通再看左上、右上）邻居的标签：无邻居则赋新标签；有则取最小标签，并记录这些标签等价。
2.  用并查集合并等价标签。
3.  第二遍：把每个像素替换为其等价类的代表标签。

### 其他方法

| 算法              | 思路        | 特点             |
| --------------- | --------- | -------------- |
| 种子填充 / BFS      | 从种子扩散     | 实现简单，缓存不友好     |
| 两遍 + 并查集        | 如上        | 实用，复杂度近似线性     |
| 按行游程（Run-based） | 以连续像素段为单位 | 更快             |
| Spaghetti、BBDT  | 决策树减少访存   | OpenCV 当前使用，最快 |

表中从上到下速度逐步提高。OpenCV `connectedComponents` 的实现可通过 `ccltype`
选择（SAUF、BBDT、Spaghetti 等）。

## OpenCV 使用与统计

``` python
n, labels, stats, centroids = cv2.connectedComponentsWithStats(bin_img, connectivity=8)
for i in range(1, n):          # 0 是背景
    x, y, w, h, area = stats[i]
    cx, cy = centroids[i]
```

其中返回：

  - `labels`：与图像同尺寸的标签图，背景为 0
  - `stats`：每个域的外接矩形 (x, y, w, h) 和面积
  - `centroids`：每个域的质心

## 过滤

按统计量过滤是最常见的后处理：

  - 面积过滤：去掉小于阈值的噪点，或大于阈值的大块（如背景污染）。
  - 宽高比、填充率（面积 / 外接矩形面积）：区分细长划痕与块状污点。
  - 位置：去掉靠近边缘的域。

<!-- end list -->

``` python
mask = np.zeros_like(bin_img)
for i in range(1, n):
    if stats[i, cv2.CC_STAT_AREA] >= 50:
        mask[labels == i] = 255
```

需要轮廓和形状特征时，用 [Contours](0343_OpenCV_IP_shape_Contours.md)；去除小噪点也可以用
[形态学开运算](0344_OpenCV_IP_Filter_morphology.md)。

## Reference

  - [OpenCV
    connectedComponentsWithStats](https://docs.opencv.org/4.x/d3/dc0/group__imgproc__shape.html)
  - [Spaghetti Labeling](https://github.com/prittt/YACCLAB)
