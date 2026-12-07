-----

| Title     | Media Image Camera Calibration Accuracy                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:13:10Z`                                 |
| Updated @ | `2026-12-07T14:54:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1646) |

-----

# 标定精度评估

标定结果好不好，不能只看程序有没有输出。需要用一组客观指标评估，并判断误差来源。流程见 [Calibration
标定](0787_Media_Image_Camera_Calibration.md)。

## 重投影误差

把标定板上的三维点用估计出的参数重新投影到图像，与检测到的角点比较：

$$ e=\\sqrt{\\frac{1}{N}\\sum\_{i=1}^{N}\\left\\lVert
\\mathbf{x}\_i-\\hat{\\mathbf{x}}\_i\\right\\rVert^2} $$

其中：

  - $\\mathbf{x}\_i$：第 $i$ 个检测到的角点像素坐标
  - $\\hat{\\mathbf{x}}\_i$：用标定参数重投影得到的像素坐标
  - $N$：所有图像中的角点总数；$e$：RMS 重投影误差（像素）

经验阈值：普通相机应小于 0.5 px，高精度测量要求小于 0.2 px。`cv2.calibrateCamera` 的返回值就是这个 RMS
值。

## 只看 RMS 不够

RMS 低可能是过拟合：参数多、图像少、姿态单一时，误差也会很小，但换新姿态就不准。

| 检查项    | 做法                                         |
| ------ | ------------------------------------------ |
| 逐图误差   | 找出误差异常大的图，通常是角点检测错误或模糊，剔除后重标               |
| 误差分布   | 画出每个角点残差向量图，系统性偏向说明模型不对（如畸变阶数不够）           |
| 参数不确定度 | `calibrateCameraExtended` 返回参数标准差，过大说明数据不足 |
| 留出验证   | 用未参与标定的图计算重投影误差                            |
| 参数合理性  | 主点接近图像中心，焦距与镜头标称值一致                        |

表中每行是一种检查方式，建议至少组合使用前三项。

## 提高精度的办法

  - 采集 15–30 张，姿态覆盖倾斜、旋转、靠近与远离，板布满图像各区域（尤其四角）。
  - 标定板平整、尺寸精确（打印板需贴平，精度要求高用玻璃/陶瓷板）。
  - 使用亚像素角点（`cornerSubPix`），见 [亚像素边缘](1721_CV_Subpixel.md)。
  - 固定对焦和光圈，避免标定后又调整镜头。
  - 图像清晰无运动模糊，照明均匀无反光。

## 绝对精度验证

标定完成后，用已知尺寸的物体（如标准块规、另一块标定板）测量长度，比较测量值与真值，得到长度误差（mm 或 px
当量）。这是对最终应用最直接的验收，见
[测量不确定度](1722_CV_Measurement.md)。

## Reference

  - [OpenCV
    calibrateCamera](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html)
  - [Zhang, A Flexible New Technique for Camera
    Calibration](https://www.microsoft.com/en-us/research/publication/a-flexible-new-technique-for-camera-calibration/)
