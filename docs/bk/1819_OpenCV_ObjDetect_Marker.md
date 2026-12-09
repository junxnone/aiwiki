-----

| Title     | OpenCV ObjDetect Marker                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:48:25Z`                                 |
| Updated @ | `2026-12-09T09:26:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1819) |

-----

# 标记与人脸：QRCodeDetector、ArUco 与 FaceDetectorYN

`objdetect` 模块里除了经典的滑窗检测器，还有一组「现代」的、面向应用的检测功能：二维码检测与解码、ArUco 基准标记、基于 DNN
的人脸检测与识别。它们很少被当成算子来读，但从源码里能学到：一个完整的**检测加解码流水线**怎样组织，以及**DNN 模型怎样被封装成一个
OpenCV 的 API**。本文基于 4.15-dev
源码（`modules/objdetect/src/qrcode.cpp`、`aruco/aruco_detector.cpp`、`aruco_dictionary.cpp`、`face_detect.cpp`、`face_recognize.cpp`），讲
QRCodeDetector 与 ArUco 的实现、FaceDetectorYN 与 FaceRecognizerSF。经典检测器见
[经典检测器：Haar 与 LBP
级联、HOGDescriptor](1818_OpenCV_ObjDetect_Cascade.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## QRCodeDetector 与 ArUco 标记检测

### QRCodeDetector

`QRCodeDetector`（`qrcode.cpp`）的**检测**与**解码**是两步，对外接口也分开：`detect`（找四个角点）、`decode`（根据角点解码）、`detectAndDecode`，以及多码版本
`detectMulti`、`decodeMulti`、`detectAndDecodeMulti`。

**检测（`QRDetect`）**：

1.  二值化（自适应阈值），找轮廓；
2.  找 **定位图案（finder pattern）**：QR 码的三个角各有一个「回」字形图案，沿任意一条通过其中心的扫描线，黑白游程比为
    1:1:3:1:1。源码里通过轮廓的层次结构与面积比值识别它们（`computeTransformationPoints`），并用
    `setEpsX`、`setEpsY` 暴露的容差判断比例是否合格；
3.  由三个定位图案推出第四个角（`findPatternsVerticesPoints`），得到 QR
    码的四个角点，再据此估计单应（`getHomography`）。

**解码（`QRDecode`）**：

1.  用单应把二维码**矫正**成正面的方形图（`straight_qrcode`）；
2.  解码由内置的第三方库 **quirc**（`3rdparty/quirc`，`qrcode.cpp` 里 `#include
    "quirc.h"` 与 `quirc_code`）完成：读取格式信息、掩码、数据与纠错码（Reed-Solomon），输出字符串；
3.  编码类型（ECI）通过 `getEncoding` 获取；
4.  `decodeCurved` 处理**弯曲**表面上的二维码（先拟合形变，再解码，更慢）。

二维码**生成**用 `QRCodeEncoder`（`qrcode_encoder.cpp`）。

使用建议：先检测再解码，失败时检查光照、对比度、尺寸（码的像素边长过小解不出）；多码场景用
`detectAndDecodeMulti`；条形码用 `barcode.cpp` 里的
`BarcodeDetector`（支持 EAN-13、EAN-8，代码在 `barcode_decoder/`）。

### ArUco 标记

ArUco 是一种方形基准标记：**黑色粗边框加内部 $n \\times n$ 的二进制编码**，用来做相机位姿估计、AR、机器人定位。在
4.7 以后，ArUco 从 contrib 移入主仓库的 `objdetect`。检测器
`ArucoDetector::detectMarkers`（`aruco_detector.cpp`）的流水线：

1.  **多尺度自适应阈值**（`_detectInitialCandidates`）：用一系列窗口大小
    `adaptiveThreshWinSizeMin` 到 `adaptiveThreshWinSizeMax`（步长
    `adaptiveThreshWinSizeStep`）做自适应阈值（`_threshold`），因为标记大小未知。**并行**：尺度数个任务
    `parallel_for_(Range(0, nScales), ...)`，每个尺度独立，见
    [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)；
2.  **找候选**（`_findMarkerContours`）：对每个二值图找轮廓，用 `approxPolyDP`（精度
    `polygonalApproxAccuracyRate`，见
    [形状分析内部：findContours、矩、凸包与轮廓特征](1810_OpenCV_ImgProc_Shape.md)）近似为四边形，并按周长范围（`minMarkerPerimeterRate`、`maxMarkerPerimeterRate`）、凸性、角点最小距离筛选；
3.  **去除重复候选**（`_filterTooCloseCandidates`）：不同尺度会检出同一个标记，保留一个；
4.  **识别**（`_identifyCandidates` → `_identifyOneCandidate`）：对每个候选：
      - 用 **透视变换**把它展平成正方形图（`warpPerspective`，见
        [几何变换内部：resize、warpAffine、remap
        与定点插值表](1807_OpenCV_ImgProc_Warp.md)）；
      - 用 Otsu 二值化，按 `markerSize + 2 × 边框` 网格采样每个单元的黑白（`_extractBits`）；
      - 检查边框：边框应全黑，错误位比例超过 `maxErroneousBitsInBorderRate` 就丢弃；
      - 在**字典**（`Dictionary`）里查：把 $n \\times n$ 位转成字节串，与每个 ID 的 4
        个旋转版本比较，用**汉明距离**（`hammingDistanceToId`）；距离不超过字典的纠错能力
        `maxCorrectionBits × errorCorrectionRate` 就判定为该
        ID，并确定旋转，使四个角点按标记的方向排好；
5.  **角点精修**（`cornerRefinementMethod`）：`CORNER_REFINE_NONE`、`CORNER_REFINE_SUBPIX`（`cornerSubPix`，见
    [亚像素角点](1721_CV_Subpixel.md)）、`CORNER_REFINE_CONTOUR`（拟合轮廓直线交点，`_refineCandidateLines`）、`CORNER_REFINE_APRILTAG`（AprilTag
    的方法）；
6.  可选 **`detectInvertedMarker`**（反色标记）、**`useAruco3Detection`**（Aruco3
    方法，在低分辨率图像上检测，显著加速）。

字典（`aruco_dictionary.cpp`、`predefined_dictionaries.hpp`）有
`DICT_4X4_50`、`DICT_6X6_250`、`DICT_ARUCO_ORIGINAL` 以及 AprilTag
系列。位数越多，可用 ID
越多、纠错能力越强，但单个标记需要更多像素才能识别。位姿估计用检测到的四个角点加已知的标记边长，调用
`solvePnP`（`SOLVEPNP_IPPE_SQUARE` 最合适），见 [solvePnP 各算法 EPnP IPPE 与
迭代](1815_OpenCV_Calib_PnP.md)。多标记的 `Board` 与 ChArUco 板（棋盘格加
ArUco，`charuco_detector.cpp`）用于更稳定的标定与位姿。

## FaceDetectorYN 与 FaceRecognizerSF

这两个类展示了怎样把**预训练的 DNN 模型包装成 `cv::` 的 API**。`opencv_zoo` 提供了配套的 ONNX 模型。

### FaceDetectorYN（YuNet）

  - **接口**（`objdetect/face.hpp`）：`FaceDetectorYN::create(model, config,
    input_size, score_threshold, nms_threshold, top_k, backend_id,
    target_id)`，有文件版本与内存缓冲（framework + buffer）版本；调用 `setInputSize(size)`
    告诉输入尺寸，`detect(image, faces)`；还可设置
    `setScoreThreshold`、`setNMSThreshold`、`setTopK`；
  - **实现**（`face_detect.cpp`）：内部持有一个 `dnn::Net`（`dnn::readNet(model,
    config)`），`detect` 里把图像补边到网络需要的尺寸，`dnn::blobFromImage` 转成
    blob，`net.forward`
    得到多尺度的输出；然后**解码**：为每个尺度生成先验框（anchor/prior），把网络输出（框偏移、5
    个关键点偏移、分类与置信度）解码成框与关键点；用 `dnn::NMSBoxes` 做非极大值抑制，见 [NMS Soft-NMS 与
    WBF](1692_ML_Tasks_Image_Detection_NMS.md)；
  - **输出**：一个 $N \\times 15$ 的 `CV_32F` 矩阵，每行 15 个值：框的 $x, y, w, h$（4
    个）、5 个关键点（右眼、左眼、鼻尖、右嘴角、左嘴角）的 $x, y$（10 个）、置信度（1 个）；
  - **后端**：`backend_id`、`target_id` 取
    `dnn::DNN_BACKEND_*`、`DNN_TARGET_*`，在 CPU、OpenCL、CUDA、OpenVINO
    间切换，见 [DNN 后端 OpenCV CPU OpenCL CUDA
    的接入](1832_OpenCV_DNN_Backend.md)；
  - **要点**：输入尺寸固定时可以复用先验框，所以每次改变图像大小要 `setInputSize`；YuNet
    很轻量（几十万参数），CPU 上也能实时。

### FaceRecognizerSF（SFace）

  - 接口：`FaceRecognizerSF::create(model, config, backend_id, target_id)`；
  - `alignCrop(src_img, face_box, aligned_img)`：根据检测得到的 5
    个关键点，估计一个相似变换，把人脸**对齐并裁剪**成
    112×112（源码里 `warpAffine(..., Size(112, 112),
    INTER_LINEAR)`）；
  - `feature(aligned_img, face_feature)`：对齐后的人脸送进网络，输出一个特征向量（128 维）；
  - `match(feature1, feature2,
    dis_type)`：比较两个特征，`FR_COSINE`（余弦相似度，越大越相似）或
    `FR_NORM_L2`（欧氏距离，越小越相似）。实现里先对两个特征做 `normalize`，再算相似度；
  - 使用流程：检测 → 对齐 → 抽特征 → 匹配，阈值由应用决定（`opencv_zoo` 的文档给出了余弦 0.363、L2 1.128
    的推荐值，请以该模型的说明为准）；
  - **这是封装的范式**：`create` 读取模型，若干方法对应「预处理 → forward → 后处理」，所有 DNN
    细节（`blobFromImage`
    的均值与尺度、输出解码）被隐藏在类里，使用者只看见图像进、结果出。新增类似的封装时可参考，见
    [OpenCV DNN 模块](1755_OpenCV_DNN.md)。

## Reference

  - OpenCV
    源码：`modules/objdetect/src/qrcode.cpp`、`aruco/aruco_detector.cpp`、`aruco/aruco_dictionary.cpp`、`face_detect.cpp`、`face_recognize.cpp`、`modules/objdetect/include/opencv2/objdetect/face.hpp`、`3rdparty/quirc`
  - Garrido-Jurado et al., *Automatic generation and detection of highly
    reliable fiducial markers under occlusion*, Pattern Recognition
    2014；Wu et al., *YuNet: A Tiny Millisecond-level Face
    Detector*；opencv\_zoo：<https://github.com/opencv/opencv_zoo>
