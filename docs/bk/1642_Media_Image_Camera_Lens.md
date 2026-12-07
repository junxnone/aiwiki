-----

| Title     | Media Image Camera Lens                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:12:42Z`                                 |
| Updated @ | `2026-12-07T14:12:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1642) |

-----

# 镜头选型：焦距、视场、景深与远心

镜头决定了相机“看多宽、看多清、看多深”。工业视觉里，镜头选型直接约束精度上限。传感器和曝光见
[Sensor](0788_Media_Image_Camera_Sensor.md)、[Exposure](0789_Media_Image_Camera_Exposure.md)。

## 焦距与视场角

薄透镜近似下：

$$ \\mathrm{FOV}=2\\arctan\\frac{d}{2f},\\qquad f \\approx
\\frac{WD\\cdot d}{FOV\_{mm}} $$

其中：

  - $d$：传感器对应方向的尺寸（mm），水平、垂直、对角各有不同的视场
  - $f$：镜头焦距（mm）
  - $WD$：工作距离（物到镜头）；$FOV\_{mm}$：物方需要覆盖的视野（mm）
  - 第二式为工作距离远大于焦距时的近似选型公式

示例：1/1.8" 传感器宽 7.2 mm，要在 300 mm 工作距离下覆盖 100 mm 宽，焦距约
$300\\times7.2/100\\approx21.6$ mm，选 25 mm 镜头并复核实际视野。焦距越短，视场越宽，畸变也越大。

## 光圈与景深

光圈数 $N=f/D$（$D$ 为通光孔径）。光圈越大（$N$ 越小）进光越多，但景深越浅，且像差更明显。

$$ \\mathrm{DOF}\\approx\\frac{2Nc,u^2}{f^2} $$

其中：

  - $\\mathrm{DOF}$：景深，物体在此范围内仍可接受清晰
  - $N$：光圈数；$c$：容许弥散圆直径（通常取 1–2 个像素尺寸）
  - $u$：物距；$f$：焦距

结论：缩小光圈、增大物距、减小焦距都能增加景深；但光圈过小会引入衍射，反而降低分辨率。

## 镜头分辨率与传感器匹配

  - 传感器像元越小，对镜头分辨能力要求越高。镜头标称分辨率用 MTF 曲线或 lp/mm 表示。
  - 奈奎斯特频率：$f\_N = 1/(2p)$（lp/mm），$p$ 为像元尺寸（mm）。如 3.45 μm 像元对应约 145
    lp/mm。
  - 镜头在传感器奈奎斯特频率处 MTF 应不低于 0.2–0.3，否则高像素传感器的像素数被浪费。
  - 镜头像圈（image circle）必须覆盖传感器靶面，否则出现暗角。

## 远心镜头

普通镜头近大远小，物距变化会改变放大倍率；远心镜头的主光线平行于光轴，放大倍率基本不随物距变化。

| 类型       | 特点           | 适用       |
| -------- | ------------ | -------- |
| 普通 FA 镜头 | 有透视，价格低      | 定位、读码、检测 |
| 物方远心     | 倍率不随物距变化，畸变小 | 尺寸测量     |
| 双远心      | 物方像方都远心      | 高精度测量    |

表中从上到下精度递增、体积和价格也递增；远心镜头的视野不能大于镜头口径，因此大视野测量成本很高。

## Reference

  - [Edmund Optics - Understanding Focal Length and Field of
    View](https://www.edmundoptics.com/knowledge-center/application-notes/imaging/understanding-focal-length-and-field-of-view/)
  - [Telecentric
    Lenses](https://www.edmundoptics.com/knowledge-center/application-notes/imaging/telecentricity-and-telecentric-lenses-in-machine-vision/)
