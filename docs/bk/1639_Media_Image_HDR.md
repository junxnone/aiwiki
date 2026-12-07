-----

| Title     | Media Image HDR                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:11:02Z`                                 |
| Updated @ | `2026-12-07T14:11:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1639) |

-----

# 位深、动态范围与 HDR

位深决定一个像素能表示多少级亮度；动态范围描述场景或传感器能同时容纳的最亮与最暗之比。当场景动态范围超过单次曝光能力时，需要 HDR
合成。传感器与曝光见
[Sensor](0788_Media_Image_Camera_Sensor.md)、[Exposure](0789_Media_Image_Camera_Exposure.md)。

## 位深

  - 8 位：每通道 256 级，常见显示与 JPEG。
  - 10/12/14/16 位：工业相机、RAW 常用，保留更多暗部细节。
  - 位深越高，量化噪声越小，后期调整（如拉伸对比度、[Gamma](0783_Media_Image_Color_Gamma.md)）越不易出现色带。

## 动态范围

$$ \\mathrm{DR}*{dB}=20\\log*{10}\\frac{I\_{max}}{I\_{min}} $$

其中：

  - $I\_{max}$：传感器不饱和的最大信号（满阱容量）
  - $I\_{min}$：可分辨的最小信号（通常取读出噪声水平）
  - 单位 dB；每增加 6 dB 约为 2 倍

普通传感器约 60–70 dB，人眼与真实场景可达 100 dB 以上。逆光、焊接、车灯场景常超出单次曝光能力。

## HDR 合成

思路：用不同曝光时间拍摄多张图，合成高动态范围的辐照度图。

1.  对齐多张曝光图（手持时需配准）。
2.  估计相机响应曲线（如 Debevec 方法）。
3.  对每个像素按曝光加权融合，得到辐照度图 $E$：

$$ \\ln E\_i = \\frac{\\sum\_j w(Z\_{ij}),(g(Z\_{ij}) - \\ln \\Delta
t\_j)}{\\sum\_j w(Z\_{ij})} $$

其中：

  - $Z\_{ij}$：第 $j$ 张图第 $i$ 个像素的值；$g$：相机响应曲线的对数
  - $\\Delta t\_j$：第 $j$ 张图的曝光时间；$w$：权重函数，对过暗和过曝像素给低权重

OpenCV 提供 `createMergeDebevec`；若不需要真实辐照度，只想得到好看的结果，可直接用 Mertens
曝光融合（`createMergeMertens`），无需估计响应曲线。

## 色调映射

HDR 图的动态范围远超显示器，需要色调映射压缩到 8 位：

| 方法                    | 特点                |
| --------------------- | ----------------- |
| 全局（Reinhard 全局、Drago） | 同一映射曲线，速度快，对比度易损失 |
| 局部（Durand、Mantiuk）    | 按局部自适应，细节好，易出现光晕  |

表中对比两类色调映射。工业测量一般不做色调映射，而是调整曝光或用 HDR 传感器直接得到高位深数据。

## Reference

  - [OpenCV HDR
    Imaging](https://docs.opencv.org/4.x/d2/df0/tutorial_py_hdr.html)
  - [Debevec & Malik, Recovering High Dynamic Range Radiance
    Maps](https://www.pauldebevec.com/Research/HDR/)
