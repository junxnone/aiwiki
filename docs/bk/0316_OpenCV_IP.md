-----

| Title     | OpenCV IP                                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2022-11-28T06:22:43Z`                                |
| Updated @ | `2026-11-29T12:15:15Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/316) |

-----

# Image Processing

`imgproc` 是 OpenCV 里图像处理的主模块，包含滤波、几何变换、颜色处理、形态学、特征与分割等。

  - Image Filtering
  - Geometric Image Transformations
  - Miscellaneous Image Transformations
  - Drawing Functions
  - Color Space Conversions
  - ColorMaps in OpenCV
  - Planar Subdivision
  - Histograms
  - Structural Analysis and Shape Descriptors
  - Motion Analysis and Object Tracking
  - Feature Detection
  - Object Detection
  - Image Segmentation
  - C API
  - Hardware Acceleration Layer

## 各部分说明与相关文章

| 部分                                  | 内容              | 相关文章                                                                                                                                      |
| ----------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Image Filtering                     | 平滑、边缘等滤波        | [Image Filtering](0363_OpenCV_IP_Filter.md)、[GaussianBlur](0320_OpenCV_IP_Filter_GaussianBlur.md)、[Sobel](0443_OpenCV_IP_Filter_Sobel.md) |
| Geometric Image Transformations     | 缩放、旋转、仿射、透视     |                                                                                                                                           |
| Miscellaneous Image Transformations | 阈值、距离变换、积分图等    | [distanceTransform](0346_OpenCV_IP_misc_distanceTransform.md)、[Thresholding](0099_CV_BIN.md)                                              |
| Color Space Conversions             | 颜色空间转换          | [Color Space 转换](0120_Media_Image_Color_Space_Transform.md)                                                                               |
| ColorMaps in OpenCV                 | 伪彩色             | [ColorMaps](0349_OpenCV_IP_Colormaps.md)                                                                                                  |
| Feature Detection                   | 边缘、直线、圆、角点      | [Hough](0340_OpenCV_IP_Feature_Hough.md)                                                                                                  |
| Hardware Acceleration Layer         | SIMD、OpenCL 等加速 | [HAL](0435_OpenCV_HAL.md)                                                                                                                 |

表中：对比结论：处理一般流程为「读取 → 滤波去噪 → 颜色或几何变换 → 特征 / 分割」，各部分文章可在上表中按需查阅。
