-----

| Title     | OpenCV ObjDetect Cascade                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:48:18Z`                                 |
| Updated @ | `2026-12-09T09:26:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1818) |

-----

# 经典检测器：Haar 与 LBP 级联、HOGDescriptor

`objdetect` 里的 `CascadeClassifier`（Haar 与 LBP 特征的级联分类器，Viola-Jones 一族）和
`HOGDescriptor`（方向梯度直方图加线性
SVM）是深度学习之前的经典滑窗检测器。它们的性能经验至今仍有参考价值：**积分图、早期拒绝、多尺度并行、分块直方图**。本文基于
4.15-dev
源码（`modules/objdetect/src/cascadedetect.cpp`、`cascadedetect.hpp`、`hog.cpp`），讲
Haar 与 LBP 级联检测器、HOGDescriptor 的实现与优化。检测任务的整体背景见 [ML Tasks Image
Detection](0152_ML_Tasks_Image_Detection.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## Haar 与 LBP 级联检测器的实现

### 数据结构与流程

级联分类器的模型是 XML（新格式带 `featureType` 为 `HAAR` 或 `LBP`；旧格式可用
`cascadedetect_convert.cpp` 转换）。模型含若干
**stage（阶段）**，每个阶段由多个**弱分类器**（决策树或决策桩
`Stump`）组成。对一个检测窗口，依次评估阶段：

$$ S\_k = \\sum\_{t=1}^{T\_k} h\_t(x), \\qquad \\text{若 } S\_k \<
\\theta\_k \\text{ 则立即拒绝该窗口} $$

其中：$S\_k$ 为第 $k$ 个阶段的得分，$h\_t$ 为该阶段的第 $t$ 个弱分类器输出（叶值），$T\_k$
为弱分类器个数，$\\theta\_k$
为阶段阈值。只有通过**全部阶段**的窗口才被接受。因为绝大多数窗口在前几个阶段就被拒绝，平均每窗口只评估很少的特征，这是级联结构快的根本原因（**早期拒绝**）。

`cascadedetect.hpp`
里按模型类型提供四个评估函数：`predictOrdered`（有序特征的树）、`predictCategorical`（类别特征的树，LBP
使用）、`predictOrderedStump`、`predictCategoricalStump`（桩，树深为
1），每个函数的结构都是遍历阶段、累加叶值、`if (sum <
stage.threshold) return -stageIdx` 提前返回。

### 特征与积分图

  - **Haar 特征**（`HaarEvaluator`）：由 2 到 3
    个带权矩形组成，特征值是矩形内像素和的加权差；每个矩形和用**积分图**（见
    [形态学、直方图与积分图的优化](1809_OpenCV_ImgProc_Morph.md)）4
    次查表得到，所以特征值计算与矩形大小无关。支持**倾斜**矩形（`tilted`
    积分图，4.x 中用 `integral(img, sum, sqsum, tilted,
    ...)`）。窗口内用平方积分图算方差做**光照归一化**（特征值除以窗口标准差）；
  - **LBP 特征**（`LBPEvaluator`）：把一个 3×3 的矩形块网格中，中心块与 8 个邻块的积分和比较，得到一个 8 位
    LBP 码，用一个 256 位的位图（8 个 `int`）查表判断类别（`predictCategorical`）。只需整数比较，**比
    Haar 快数倍**，精度略低；训练也更快。

### 多尺度与并行

`detectMultiScaleNoGrouping`（`cascadedetect.cpp`）的做法：

1.  **算尺度**：从 `factor = 1` 起每次乘 `scaleFactor`（必须大于 1，默认 1.1），直到窗口超过图像或
    `maxObjectSize`；超出 `minObjectSize` 与 `maxObjectSize` 范围的尺度被丢弃（源码里有对
    `minSize == maxSize` 的特殊处理，取最接近的尺度）；
2.  **按尺度缩放图像**：`FeatureEvaluator::setImage(image, scales)`
    对每个尺度把图像缩放（`resize`）并**为每个尺度算积分图**，所有尺度的积分图存放在同一块缓冲里（`ScaleData`
    记录每个尺度的偏移 `layer_ofs` 与尺寸
    `szi`，`updateScaleData`）；这样检测窗口永远是模型的原始大小（如
    24×24），特征系数不需要缩放；
3.  **滑窗**：在每个尺度的图上以步长 `yStep` 扫描窗口（小尺度密、大尺度疏），对每个窗口调用 `runAt` 评估级联；
4.  **并行**：`CascadeClassifierInvoker`（`ParallelLoopBody`）按 `nstripes`
    切分各尺度的行区间，`parallel_for_(Range(0, nstripes), invoker)`，见
    [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)；
5.  **OpenCL**：使用 `UMat` 输入时 `CV_OCL_RUN(use_ocl,
    ocl_detectMultiScaleNoGrouping(...))` 走 GPU；
6.  **分组**：`detectMultiScale` 在 `NoGrouping` 的候选框上调用
    `groupRectangles(objects, minNeighbors, GROUP_EPS)`：把相似的框聚成簇，簇内数量少于
    `minNeighbors` 的丢弃，其余取平均，输出每簇一个框。

**参数调优**：

| 参数                  | 作用           | 取舍                 |
| ------------------- | ------------ | ------------------ |
| `scaleFactor`       | 相邻尺度比        | 越接近 1 越准，越慢（尺度数增加） |
| `minNeighbors`      | 保留候选所需的邻近检测数 | 越大误检越少，漏检越多        |
| `minSize`、`maxSize` | 目标尺寸范围       | 缩小范围能大幅提速          |
| `flags`             | 旧参数，现已忽略     | —                  |

实战提示：先降采样、转灰度再检测；对视频用上一帧位置缩小搜索范围；人脸检测在现代场景下通常改用 DNN 方案（见 [FaceDetectorYN
与 FaceRecognizerSF](1819_OpenCV_ObjDetect_Marker.md)）。

## HOGDescriptor 的实现与优化

HOG（方向梯度直方图）描述子加线性 SVM 是 Dalal-Triggs
行人检测器的核心。`HOGDescriptor`（`hog.cpp`）的参数：`winSize`（默认
64×128）、`blockSize`（16×16）、`blockStride`（8×8）、`cellSize`（8×8）、`nbins`（9）。计算步骤：

1.  **伽马校正**（可选，`gammaCorrection`，开方）；
2.  **梯度**（`computeGradient`）：用 $\[-1, 0, 1\]$
    核对每个像素求水平与垂直梯度，彩色图取三通道中**幅值最大**的通道；算幅值与方向；方向用无符号（0
    到 180°）或有符号（0 到 360°，`signedGradient`）；每个像素的方向把幅值**线性插值**投票给相邻两个方向
    bin（`qangle` 记录 bin 与权重），实现上用查表（`qangle`）避免逐像素 `atan2`；
3.  **单元直方图**：每个 cell 内，把像素的投票累加成 `nbins`
    维直方图，并在空间上做**双线性插值**（让像素按位置同时给相邻
    cell 投票），减少边界效应；
4.  **块归一化**：把一个 block 内的 4 个 cell 直方图拼成 36 维向量，用 `L2Hys` 归一化（先 L2
    归一化，截断到 `L2HysThreshold`（默认 0.2），再归一化）；块以 `blockStride`
    滑动，**块之间重叠**；
5.  **描述子**：窗口内所有块的向量拼接，默认 $7 \\times 15 \\times 36 = 3780$ 维；
6.  **检测**：`detect`/`detectMultiScale` 把窗口描述子与线性 SVM 权重 $w$ 做点积加偏置 $b$：

$$ f(x) = w^T x + b \> \\text{hitThreshold} $$

其中：$x$ 为窗口描述子，$w$、$b$ 为 SVM 的权重与偏置（`setSVMDetector` 设置，内置有
`getDefaultPeopleDetector()`、`getDaimlerPeopleDetector()`），$\\text{hitThreshold}$
为判定阈值。

**优化手段**：

  - **块缓存 `HOGCache`**：滑窗检测时相邻窗口共享大量块，`HOGCache` 预先计算每个块的**像素到 cell
    的插值权重与偏移**，避免每个窗口重算；整幅图的梯度与方向 bin
    只算一次（`computeGradient`），所有窗口共用；
  - **线性 SVM 的点积直接累加**：检测时不显式拼出 3780 维向量再点积，而是**块一算完就乘以对应段的 $w$
    并累加**，省内存与一次遍历（`HOGInvoker` 里按窗口、按块累加得分）；
  - **并行**：`HOGInvoker`（`ParallelLoopBody`）按窗口行并行；`detectMultiScale`
    的多尺度是对图像缩放（`resize`，`scale0` 默认 1.05 的尺度比 `scale`）后重复检测；
  - **OpenCL**：有完整的 GPU
    路径（`ocl_computeGradient`、`ocl_compute_hists`、`ocl_normalize_hists`、`ocl_classify_hists`、`ocl_detectMultiScale`），输入是
    `UMat` 时使用；
  - **后处理**：`groupRectangles` 或
    `useMeanshiftGrouping`（均值漂移聚类，更精准但更慢）合并重复检测，`finalThreshold`
    控制保留的邻居数；`detectROI`、`detectMultiScaleROI` 只在给定位置评估，用于二次确认。

**调参与注意**：

| 参数             | 影响                               |
| -------------- | -------------------------------- |
| `winStride`    | 窗口步长，越小越慢越准，需是 `blockStride` 的倍数 |
| `padding`      | 在图像四周补边以检测边缘目标                   |
| `scale`        | 多尺度的缩放比，越接近 1 越慢                 |
| `hitThreshold` | 越大越严格，误检越少                       |

HOG 的特点是对光照与小形变稳健，但对遮挡与大姿态变化敏感；实时性不及 LBP 级联，精度不及现代 CNN。

## Reference

  - OpenCV
    源码：`modules/objdetect/src/cascadedetect.cpp`、`cascadedetect.hpp`、`hog.cpp`、`modules/objdetect/include/opencv2/objdetect.hpp`
  - Viola & Jones, *Rapid Object Detection using a Boosted Cascade of
    Simple Features*, CVPR 2001；Lienhart & Maydt, *An Extended Set of
    Haar-like Features*, ICIP 2002；Ojala et al., *Multiresolution
    Gray-Scale and Rotation Invariant Texture Classification with
    LBP*；Dalal & Triggs, *Histograms of Oriented Gradients for Human
    Detection*, CVPR 2005
