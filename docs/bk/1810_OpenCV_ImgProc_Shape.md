-----

| Title     | OpenCV ImgProc Shape                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:47:11Z`                                 |
| Updated @ | `2026-12-09T09:25:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1810) |

-----

# 形状分析内部：findContours、矩、凸包与轮廓特征

轮廓分析是 `imgproc` 里「从像素到几何」的一环：先用 `findContours`
从二值图提取边界，再用矩、凸包、近似、外接形状等函数提取特征。本文基于
4.15-dev
源码（`modules/imgproc/src/contours_new.cpp`、`contours_common.hpp`、`contours_link.cpp`、`contours_truco.cpp`、`convhull.cpp`、`approx.cpp`、`moments.dispatch.cpp`、`shapedescr.cpp`、`rotcalipers.cpp`），讲
`findContours` 的实现与拓扑结构，以及矩、凸包与轮廓特征的实现。用法见
[Contours](0343_OpenCV_IP_shape_Contours.md) 与
[连通域分析](1650_CV_ConnectedComponents.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## findContours 的实现与拓扑结构

**输入与模式**（`imgproc.hpp`、`contours_new.cpp`）：

| 参数                                                       | 取值与含义                                                                                                                   |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 输入图像                                                     | 8 位单通道，非零像素视为前景，**源图不会被修改**（3.2 起）；`RETR_CCOMP` 与 `RETR_FLOODFILL` 模式还可以接受 32 位整型的标签图（`CV_32SC1`，`RETR_FLOODFILL` 必须是它） |
| `RETR_EXTERNAL`                                          | 只取最外层轮廓                                                                                                                 |
| `RETR_LIST`                                              | 全部轮廓，不建立层次                                                                                                              |
| `RETR_CCOMP`                                             | 两层层次：外轮廓与孔                                                                                                              |
| `RETR_TREE`                                              | 完整的嵌套树                                                                                                                  |
| `CHAIN_APPROX_NONE` / `SIMPLE` / `TC89_L1` / `TC89_KCOS` | 保留所有点、压缩水平垂直对角线上的冗余点、Teh-Chin 链近似                                                                                       |

**核心算法：Suzuki
边界跟踪（1985）**：`ContourScanner_`（`contours_new.cpp`）逐行扫描像素，遇到「外边界起点」（0
到 1 的跳变）或「孔边界起点」（1 到 0 的跳变）时，从该点出发沿边界做 8 邻域或 4
邻域的**链码**跟踪，回到起点即得到一条完整轮廓。为了区分已访问的边界、判断一个新轮廓是外轮廓还是孔，算法把像素标上边界编号（NBD，源码里的
`nbd` 变量），并依据当前行扫描时「上一个遇到的轮廓」确定新轮廓的**父轮廓**，这就是层次结构的来源。实现上：

  - 为避免修改源图，函数内部复制并扩边（四周加一圈 0）后在副本上做标记；
  - 每条轮廓是一个节点 `CNode`（`contours_common.hpp` 里的 `TreeNode<T>`
    模板），保存点的存储与链码，并通过下标记录**父、第一个孩子、前一个兄弟、后一个兄弟**；
  - 输出：每条轮廓是 `vector<Point>`（`CV_32SC2`），选了链码模式则是
    `CV_8SC1`（实验性功能，运行时会给出警告）。

**hierarchy 的含义**：每个轮廓对应 `Vec4i hierarchy[i] = {next, previous,
first_child, parent}`，是轮廓数组下标，不存在时为负数。用这个四元组即可遍历树：

``` cpp
for (int i = 0; i >= 0; i = hierarchy[i][0]) {      // 遍历最外层兄弟
    for (int c = hierarchy[i][2]; c >= 0; c = hierarchy[c][0]) {   // 遍历 i 的孩子
        // c 是 i 的孔或内部轮廓
    }
}
```

`RETR_CCOMP` 的两层规则：顶层是所有外轮廓，第二层是它们的孔，孔内部的小连通域又回到顶层。所以孔的 `parent >= 0`
而外轮廓的 `parent < 0`，常用来判断是否为孔。Python 里 `hierarchy` 多一层数组，访问写
`hierarchy[0][i]`。

**4.14 以后的变化（本文源码快照）**：

  - **TRUCO 并行算法**：`findContours` 里有一个快速路径：当 `mode == RETR_LIST`、**不要**
    `hierarchy`、输入是 `CV_8UC1` 时，自动改用
    `findTRUContours`（`contours_truco.cpp`，文档称为可扩展、无锁的并行轮廓提取）。其他情形继续用上述串行的
    Suzuki 算法。含义：想要快，就在不需要层次时用 `RETR_LIST`；`offset`
    参数在快速路径里由函数在提取后统一加到每个点上；
  - **`findContoursLinkRuns`**：另一个独立的算法（`contours_link.cpp`），基于「**游程链接（link
    runs）**」：把每行的连续前景像素段（run）连接成轮廓；特点是不分配临时整图（内存更省）、只支持 `CV_8UC1`、只输出
    `RETR_CCOMP` 两层层次、只支持 `CHAIN_APPROX_SIMPLE`。旧写法（`method == 5` 的
    `CV_LINK_RUNS`）还能走，但会给出一次性警告，今后将移除；
  - **并行意义**：连通域分析里同样有多种并行 CCL（`ccl_bolelli_forest*.inc.hpp` 的决策树），见
    [连通域分析](1650_CV_ConnectedComponents.md)。

实践：

1.  先把图二值化并去噪（形态学开运算），否则会得到大量碎小轮廓，见
    [形态学、直方图与积分图的优化](1809_OpenCV_ImgProc_Morph.md)；
2.  只要外轮廓的包围框、不要层次，优先 `RETR_EXTERNAL` 或 `RETR_LIST`；
3.  不需要全部点时用 `CHAIN_APPROX_SIMPLE`，能大幅减少点数与内存；
4.  大图上轮廓很多时，选 `RETR_LIST` 且不要 `hierarchy` 以走并行路径；
5.  用 `offset` 处理从 ROI 提取的轮廓，避免手动平移。

## 矩、凸包与轮廓特征的实现

**矩 `cv::moments`**（`moments.dispatch.cpp`）：对图像或轮廓计算空间矩与中心矩：

$$ m\_{ji} = \\sum\_{x,y} I(x, y), x^{j} y^{i}, \\qquad \\mu\_{ji} =
\\sum\_{x,y} I(x, y),(x - \\bar{x})^{j}(y - \\bar{y})^{i} $$

其中：$m\_{ji}$ 为空间矩，$\\mu\_{ji}$ 为中心矩，$I(x,y)$ 为像素值（`binaryImage=true`
时非零当 1），$\\bar{x} = m\_{10}/m\_{00}$、$\\bar{y} =
m\_{01}/m\_{00}$ 为质心，$j+i \\le 3$。由中心矩还能得到归一化中心矩 $\\nu\_{ji}$ 与 7 个 Hu
不变矩（`HuMoments`）。实现要点：

  - 图像矩按行累加：对每一行先累计 $\\sum I$、$\\sum I x$、$\\sum I x^2$、$\\sum I x^3$，再按
    $y$ 的幂次叠加，把二维求和拆成行内累加加行间累加；
  - `getMomentsInTileFunc(depth)` 通过 `CV_CPU_DISPATCH` 选择多 ISA
    的行内累加函数（`moments.simd.hpp`），按深度（`uchar`、`ushort`、`short`、`float`、`double`）实例化，见
    [CPU 特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)；
  - 行内累加器的位宽随输入类型而定（整型输入用整数累加以提高速度，浮点输入用浮点），最后汇总成 `double` 类型的矩，具体类型组合见
    `moments.simd.hpp`；
  - 轮廓矩（输入是点集）用格林公式从边界点直接求，不依赖像素图，但结果是多边形填充区域的矩，`contourArea`
    也是同一原理（多边形面积的叉积求和）。

**凸包 `cv::convexHull`**（`convhull.cpp`）：

  - 对输入点按 $x$ 排序（用指针数组排序，避免拷贝点），然后沿**上、下两条链**分别用 **Sklansky
    扫描**（`Sklansky_` 模板，对整型坐标用 `int64` 做叉积，对浮点用
    `double`）构建，最后合并成凸包；时间复杂度 $O(n \\log
    n)$，主要耗在排序；
  - 输出可选 `returnPoints`（点坐标）或下标（`false` 时返回原数组下标，供 `convexityDefects`
    使用），`clockwise` 控制方向；
  - 要点：输入点必须是 `CV_32S` 或 `CV_32F` 的 `Point` /
    `Point2f`；对已经有序（如轮廓）的点，排序仍会进行。

**其他轮廓特征**：

| 函数                                          | 实现要点                                                                                                                                   |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `arcLength`、`contourArea`                   | 线性遍历，边长求和、叉积求和（有符号面积，`oriented` 参数控制符号）                                                                                                |
| `boundingRect`                              | 一次遍历取 min 与 max                                                                                                                        |
| `approxPolyDP`                              | **Ramer-Douglas-Peucker**（`approx.cpp`）：用显式栈代替递归，找离首尾连线最远的点，距离超过 `epsilon` 就分割，否则只保留端点；`epsilon` 常取周长的 1% 到 2%，且函数对不合理的 `epsilon` 做了限制 |
| `minAreaRect`                               | **旋转卡尺**（`rotcalipers.cpp`）：先求凸包，再沿凸包边旋转一周，每次以一条边为基准求外接矩形，取面积最小，$O(h)$（$h$ 为凸包点数）                                                      |
| `minEnclosingCircle`、`fitEllipse`、`fitLine` | 在 `shapedescr.cpp`、`linefit.cpp` 中，分别用迭代的最小圆算法、最小二乘椭圆拟合、加权最小二乘直线拟合                                                                     |
| `matchShapes`                               | 对两个轮廓的 Hu 矩做对数变换后比较（`matchcontours.cpp`）                                                                                               |
| `pointPolygonTest`                          | 射线法判断点在多边形内外，可选返回到边界的有符号距离                                                                                                             |

**写算法时的注意**：

1.  轮廓点是整数像素坐标，`contourArea` 与像素计数（`countNonZero`）会有约半个像素边界的差异；
2.  先 `approxPolyDP` 降点，再 `convexHull` 与 `minAreaRect`，可显著降低后续耗时；
3.  对大量小轮廓，每个轮廓的函数调用开销（`InputArray` 包装、内存分配）可能超过计算本身，批量处理时复用输出缓冲；
4.  检测与测量流水线常见的组合：`threshold → morphologyEx → findContours → contourArea
    过滤 → minAreaRect`，见 [视觉测量 像素当量与不确定度](1722_CV_Measurement.md)。

## Reference

  - OpenCV
    源码：`modules/imgproc/include/opencv2/imgproc.hpp`（`findContours`
    文档）、`modules/imgproc/src/contours_new.cpp`、`contours_common.hpp`、`contours_link.cpp`、`contours_truco.cpp`、`convhull.cpp`、`approx.cpp`、`moments.dispatch.cpp`、`shapedescr.cpp`、`rotcalipers.cpp`
  - Suzuki & Abe, *Topological structural analysis of digitized binary
    images by border following*, 1985；Hu, *Visual pattern recognition by
    moment invariants*, 1962
