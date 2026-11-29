-----

| Title     | OpenCV UC                                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2022-12-27T09:18:26Z`                                |
| Updated @ | `2026-11-29T12:18:07Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/362) |

-----

# OpenCV UseCase

OpenCV 的具体用法示例合集，每篇围绕一个小任务给出函数、公式和代码。

| 任务       | 说明            | 文章                                                            |
| -------- | ------------- | ------------------------------------------------------------- |
| 计算图像平均亮度 | 用灰度均值衡量亮暗     | [brightness](0350_OpenCV_UC_brightness.md)                    |
| 运动检测     | 帧差法           | [absdiff](0353_OpenCV_Core_absdiff.md)                        |
| 掩码提取区域   | 按位与、或、非       | [bitwise\_xxx](0444_OpenCV_Core_bitwisexxx.md)                |
| 分离粘连物体   | 距离变换          | [distanceTransform](0346_OpenCV_IP_misc_distanceTransform.md) |
| 检测直线和圆   | 霍夫变换          | [Hough](0340_OpenCV_IP_Feature_Hough.md)                      |
| 伪彩色显示    | applyColorMap | [ColorMaps](0349_OpenCV_IP_Colormaps.md)                      |
| 读取网络摄像头  | RTSP 视频流      | [RTSP Camera](0351_OpenCV_IO_RTSPCamera.md)                   |

表中：对比结论：先从任务出发找对应文章；函数的详细原理见 [Image Processing](0316_OpenCV_IP.md) 和
[Core](0425_OpenCV_Core.md)。
