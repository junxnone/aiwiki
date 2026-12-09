-----

| Title     | OpenCV Photo Stitching                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:48:32Z`                                 |
| Updated @ | `2026-12-09T09:26:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1820) |

-----

# 计算摄影与拼接：photo 模块与 Stitcher 流水线

`photo` 模块（去噪、修复、HDR）与 `stitching`
模块（全景拼接）都是**多阶段流水线**：每一阶段是一个可替换的组件。读它们的源码，不只是为了了解算法，更是为了学习
OpenCV 里「**把一条长流水线拆成可替换组件**」的接口设计。本文基于 4.15-dev
源码（`modules/photo/src/denoising.cpp`、`fast_nlmeans_denoising_invoker.hpp`、`inpaint.cpp`、`merge.cpp`、`calibrate.cpp`、`tonemap.cpp`、`modules/stitching/src/stitcher.cpp`
等），讲 photo 的去噪、inpaint、HDR 实现，以及 Stitcher 流水线与各阶段可替换设计。用法见
[图像拼接](1659_CV_Stitching.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 去噪 inpaint 与 HDR 的实现

### 非局部均值去噪

`fastNlMeansDenoising`（灰度）、`fastNlMeansDenoisingColored`、`fastNlMeansDenoisingMulti`（视频多帧）实现
**非局部均值（NLM）**：对每个像素，在一个较大的**搜索窗口**内寻找与它所在**小模板窗口**相似的区域，以相似度为权重做加权平均：

$$ \\hat{I}(p) = \\frac{\\sum\_{q \\in S(p)} w(p, q), I(q)}{\\sum\_{q
\\in S(p)} w(p, q)}, \\qquad w(p, q) = \\exp\\left( -
\\frac{\\max\\left(d^2(p, q) - 2\\sigma^2, 0\\right)}{h^2} \\right) $$

其中：$S(p)$ 为搜索窗口（`searchWindowSize`，默认 21），$d^2(p, q)$ 为以 $p$、$q$
为中心的模板块（`templateWindowSize`，默认 7）的均方差，$\\sigma$
为噪声标准差，$h$ 为滤波强度（参数 `h`，默认 3）。朴素实现每个像素要比较搜索窗口里的所有候选，复杂度是
$O(N \\cdot S^2 \\cdot T^2)$（$N$ 像素数，$S$ 搜索窗口边长，$T$ 模板边长）。

OpenCV 的「fast」实现的技巧（`fast_nlmeans_denoising_invoker.hpp`）：

  - **滑动窗口求块距离**：相邻像素的模板块距离可由前一像素的距离加上新进入列与离开列的差得到，每个像素每个搜索偏移只需 $O(1)$（与
    `templateWindowSize` 无关），源码里用
    `dist_sums`、`col_dist_sums`、`up_col_dist_sums` 等缓冲保存列累计；
  - **权重查表**：块距离是整数，预先算一张 `almost_dist2weight` 表，把距离直接映射成定点权重，避免逐点调用
    `exp`；
  - **整数运算**：8 位输入在整数域计算，用 `IT`、`UIT` 等整型的累加类型，最后一次除法；
  - **并行**：`FastNlMeansDenoisingInvoker` 按行并行（`parallel_for_(Range(0,
    src.rows), ...)`），按像素类型（1、2、3、4 通道，不同距离类型 `ABS`、`L2`）实例化多个模板版本；
  - **OpenCL**：`fast_nlmeans_denoising_opencl.hpp`，输入是 `UMat` 时用 GPU；
  - 彩色图的 `fastNlMeansDenoisingColored` 先转到 Lab 色彩空间，亮度与色度分别用不同的 `h`（`h`
    与 `hColor`），避免彩色噪声被亮度的权重放大；
  - 多帧版本把时间邻域并入搜索（`temporalWindowSize`），对视频去噪效果更好。

### inpaint（图像修复）

`cv::inpaint(src, mask, dst, radius, flags)` 用周围已知像素填充 `mask`
标记的缺损区域，`flags` 选 `INPAINT_TELEA`（Telea 2004）或
`INPAINT_NS`（Navier-Stokes）。实现（`inpaint.cpp`）基于**快速行进法（Fast Marching
Method）**：

1.  把缺损区域的边界像素放进**优先队列**（源码里 `CvPriorityQueueFloat`，按「到已知区域的距离」排序）；
2.  反复取出距离最小的像素，用它半径 `radius` 内的已知像素估计它的值（Telea
    用**距离、方向、水平集**三个因子加权，`inpaintTeleaPixel`；NS
    用流体方程的思想沿等照度线传播），标为已知，并更新邻居的距离入队；
3.  所以修复是从区域边界向内**逐层推进**，复杂度近似 $O(N \\log N)$（$N$ 为缺损像素数）。

适用范围：小的划痕、水印、文字覆盖（修复半径 3 到 5 像素），不适合大面积缺失与复杂纹理的补全（那种需要基于块或深度学习的方法）。

### HDR

`photo` 里的 HDR 流水线分为**对齐、标定、合成、色调映射**四步，每一步一个类（都继承 `Algorithm`，有
`create` 工厂）：

| 步骤   | 类                                                                    | 说明                                                                                                                                 |
| ---- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 对齐   | `AlignMTB`                                                           | Median Threshold Bitmap：把图像转为中值阈值位图，在金字塔上用位运算搜索平移，快且对曝光差异稳健                                                                        |
| 标定   | `CalibrateDebevec`、`CalibrateRobertson`                              | 估计**相机响应曲线**（把像素值映射到场景辐照度的非线性函数），Debevec 解一个带平滑项的线性最小二乘（用 `solve`，见 [数值算法：矩阵运算、DFT 与 kmeans PCA RNG](1802_OpenCV_Core_Numeric.md)） |
| 合成   | `MergeDebevec`、`MergeRobertson`、`MergeMertens`                       | 把多张不同曝光的 LDR 合成一张 32 位浮点 HDR；`MergeMertens` 是**曝光融合**，直接得到可显示的 LDR，不需要曝光时间和响应曲线                                                    |
| 色调映射 | `TonemapDrago`、`TonemapReinhard`、`TonemapMantiuk`（及基类 `Tonemap` 的伽马） | 把高动态范围压到 8 位显示范围，保持局部对比                                                                                                            |

实现里大量使用 `parallel_for_` 与逐像素的浮点运算；`MergeMertens`
里用拉普拉斯金字塔融合（`buildPyramid` 一类函数），所以它的速度受金字塔层数影响。

## Stitcher 流水线与各阶段可替换设计

`Stitcher`（`stitching.hpp`、`stitcher.cpp`）把全景拼接拆成两大阶段：**估计变换**（`estimateTransform`）与**合成全景**（`composePanorama`），一次性接口
`stitch(images, pano)` 把它们串起来。

### 流水线阶段

| 阶段         | 做什么                                                     | 组件（`Stitcher` 的 setter）             | 默认（`PANORAMA` 模式）                                                                                             |
| ---------- | ------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 1\. 特征     | 对每幅图提取特征点与描述子（在配准分辨率 `registr_resol`，默认 0.6 Mpx 的缩小图上做） | `setFeaturesFinder(Ptr<Feature2D>)` | `ORB::create()`；可换成 `SIFT`、`AKAZE` 等，见 [特征点内部：FAST、ORB、SIFT 与 Feature2D 接口](1811_OpenCV_Features_Detector.md) |
| 2\. 匹配     | 两两图像匹配，计算置信度                                            | `setFeaturesMatcher`                | `BestOf2NearestMatcher`（2-近邻比率检验加单应 RANSAC，见 [RANSAC 与 USAC 框架实现](1813_OpenCV_Geometry_RANSAC.md)）            |
| 3\. 估计初始位姿 | 由两两匹配得到各相机的初始焦距与旋转                                      | `setEstimator`                      | `HomographyBasedEstimator`                                                                                    |
| 4\. 光束法平差  | 全局联合优化所有相机的参数，最小化重投影误差                                  | `setBundleAdjuster`                 | `BundleAdjusterRay`（射线距离误差）                                                                                   |
| 5\. 波形校正   | 让水平线保持水平，防止全景整体弯曲                                       | `setWaveCorrection(bool)`           | 开                                                                                                             |
| 6\. 投影     | 把各图 warp 到公共的投影面                                        | `setWarper(Ptr<WarperCreator>)`     | `SphericalWarper`（球面）                                                                                         |
| 7\. 曝光补偿   | 平衡各图亮度差                                                 | `setExposureCompensator`            | `BlocksGainCompensator`                                                                                       |
| 8\. 缝合线    | 在重叠区寻找最优拼缝，避免重影                                         | `setSeamFinder`                     | `GraphCutSeamFinder`（颜色代价图割）                                                                                  |
| 9\. 融合     | 沿缝合线融合                                                  | `setBlender`                        | `MultiBandBlender`（多频带融合，拉普拉斯金字塔）                                                                             |

`SCANS`
模式（扫描文档、航拍等仿射变换场景）换成：`AffineBasedEstimator`、`AffineBestOf2NearestMatcher`、`BundleAdjusterAffinePartial`、`AffineWarper`，因为扫描图之间只有平移、旋转、缩放，不需要全景的球面模型。

### 设计要点：可替换组件

1.  **每个阶段是一个抽象基类 +
    若干实现**：`detail::FeaturesMatcher`、`detail::Estimator`、`detail::BundleAdjusterBase`、`detail::ExposureCompensator`、`detail::SeamFinder`、`detail::Blender`
    以及 `WarperCreator`。`Stitcher` 只持有基类指针，通过 setter 注入；
2.  **工厂创建默认配置**：`Stitcher::create(mode)` 在 `stitcher.cpp`
    里按模式装配一套默认组件，使用者不改就能用，改任意一个只需一次 setter；
3.  **两阶段接口**：`estimateTransform` 只算相机参数并保存在内部；之后可多次
    `composePanorama`（例如换分辨率重新渲染）；`composePanorama(images, pano)`
    还能用新的图像（同样的相机配置）重新合成，适用于固定多相机阵列的重复拼接；
4.  **多分辨率策略**：配准用低分辨率（`setRegistrationResol`），缝合线估计用中分辨率（`setSeamEstimationResol`），最终合成用全分辨率（`setCompositingResol`），平衡速度与质量；
5.  **`detail` 命名空间**：全部低层组件放在 `cv::detail`，可以脱离 `Stitcher` 单独使用，自己写
    `stitching_detailed` 式的流水线；
6.  **性能热点**：特征提取与匹配（占大头，可换更快的特征或限制匹配对数）、光束法平差（迭代优化）、缝合线图割、多频带融合（金字塔）。每个热点都能通过换组件或调分辨率来处理，见
    [性能分析方法](1805_OpenCV_Profile_Method.md)。

**自定义一个组件的步骤**：继承相应基类，实现纯虚函数（如
`Blender::feed`、`Blender::blend`；`SeamFinder::find`），在业务代码里
`stitcher->setBlender(makePtr<MyBlender>())`。状态码
`Stitcher::Status`（`OK`、`ERR_NEED_MORE_IMGS`、`ERR_HOMOGRAPHY_EST_FAIL`、`ERR_CAMERA_PARAMS_ADJUST_FAIL`）要逐步检查，失败多半是匹配点不足或重叠太小。

## Reference

  - OpenCV
    源码：`modules/photo/src/denoising.cpp`、`fast_nlmeans_denoising_invoker.hpp`、`inpaint.cpp`、`merge.cpp`、`calibrate.cpp`、`tonemap.cpp`、`modules/stitching/include/opencv2/stitching.hpp`、`modules/stitching/src/stitcher.cpp`
  - Buades et al., *A non-local algorithm for image denoising*, CVPR
    2005；Telea, *An Image Inpainting Technique Based on the Fast
    Marching Method*, 2004；Debevec & Malik, *Recovering High Dynamic
    Range Radiance Maps from Photographs*, SIGGRAPH 1997；Mertens et al.,
    *Exposure Fusion*, 2007；Brown & Lowe, *Automatic Panoramic Image
    Stitching using Invariant Features*, IJCV 2007
