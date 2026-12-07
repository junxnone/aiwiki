-----

| Title     | CV Segmentation Watershed                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:17:48Z`                                 |
| Updated @ | `2026-12-07T14:17:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1662) |

-----

# 分水岭算法

分水岭把灰度图想成地形：亮度高处是山峰，低处是盆地。从盆地向上“注水”，不同盆地的水位上涨相遇处筑起堤坝，这些堤坝就是分割边界。适合分割相互接触的物体，如粘连的细胞、硬币。传统分割总览见
[传统图像分割](0158_CV_TIS.md)。

## 基本思路

  - 输入的“高度图”通常是梯度幅值图（边缘处为山脊）或距离变换图的反图（物体中心为盆地）。
  - 每个局部极小值是一个盆地，水从这里开始上涨。
  - 当两个盆地的水即将汇合时，在汇合处建立分水线。

## 过分割问题

直接对梯度图做分水岭，噪声会造成大量局部极小值，导致图像被碎成成千上万的小块。解决办法是标记控制（marker-controlled）：人为（或自动）指定哪些区域是确定的前景、确定的背景，只允许从这些标记开始注水。

## OpenCV 的标记控制流程

``` mermaid
flowchart TD
    A[灰度图] --> B[Otsu 二值化]
    B --> C[开运算去噪]
    C --> D[膨胀得到确定背景]
    C --> E[距离变换 + 阈值得到确定前景]
    D --> F[未知区域 = 背景 - 前景]
    E --> F
    E --> G[连通域标记前景种子]
    F --> H[watershed]
    G --> H
```

图中：先用二值化与形态学得到粗略前景，膨胀得到确定背景，距离变换阈值化得到确定前景；两者之差就是未知区域，由分水岭去决定归属。

``` python
ret, bin_img = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY_INV + cv2.THRESH_OTSU)
kernel = np.ones((3, 3), np.uint8)
opening = cv2.morphologyEx(bin_img, cv2.MORPH_OPEN, kernel, iterations=2)
sure_bg = cv2.dilate(opening, kernel, iterations=3)
dist = cv2.distanceTransform(opening, cv2.DIST_L2, 5)
_, sure_fg = cv2.threshold(dist, 0.5 * dist.max(), 255, 0)
sure_fg = np.uint8(sure_fg)
unknown = cv2.subtract(sure_bg, sure_fg)
_, markers = cv2.connectedComponents(sure_fg)
markers = markers + 1            # 背景为 1，而不是 0
markers[unknown == 255] = 0      # 未知区域标 0
markers = cv2.watershed(img_bgr, markers)
img_bgr[markers == -1] = (0, 0, 255)   # 分水线标为 -1
```

要点：

  - `markers` 中 0 表示未知，正整数表示各个种子区域，结果里边界为 -1。
  - 距离变换的阈值（如 0.5 倍最大值）决定粘连物体能否分开：阈值太小则仍粘连，太大则小物体丢失。见
    [distanceTransform](0346_OpenCV_IP_misc_distanceTransform.md)、[二值化](0099_CV_BIN.md)、[形态学](0344_OpenCV_IP_Filter_morphology.md)。

## 优缺点

| 优点        | 缺点              |
| --------- | --------------- |
| 边界闭合、位置精确 | 对噪声和纹理敏感，需要标记控制 |
| 能分开粘连物体   | 种子选取依赖前处理，参数需要调 |
| 实现简单      | 复杂语义场景下不如深度分割   |

表中为分水岭的典型取舍。需要精细语义时改用
[语义分割](0159_ML_Tasks_Image_Segmentation.md)；对粘连物体分割，也可用
[实例分割](0167_ML_Tasks_Image_Segmentation_Instance.md)。

## Reference

  - [OpenCV Image Segmentation with
    Watershed](https://docs.opencv.org/4.x/d3/db4/tutorial_py_watershed.html)
  - [Beucher & Meyer, The Morphological Approach to Segmentation: The
    Watershed
    Transformation](https://people.cmm.minesparis.psl.eu/users/beucher/wtshed.html)
