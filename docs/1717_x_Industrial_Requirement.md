---
Title | x Industrial Requirement
-- | --
Created @ | `2026-12-07T14:35:29Z`
Updated @| `2026-12-07T14:59:52Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1717)

---
# 工业视觉需求分析：节拍、视野与精度

工业视觉项目的失败多数源于需求不清。动手选型之前，要把“检什么、多快、多准”量化成可验证的指标。整体项目流程见 [工业项目：缺陷检测](1632_CV_Practice_Defect.md)。

## 需求清单

| 类别 | 需要问清的问题 |
|---|---|
| 检测对象 | 工件尺寸、材质、表面（反光/哑光/透明）、颜色、批次差异 |
| 检测内容 | 缺陷类型与最小尺寸、测量项与公差、读码/识别内容 |
| 节拍 | 每件允许时间（秒/件）、是否在线、工件静止还是运动 |
| 精度 | 测量精度（μm / mm）、检出率/误检率要求 |
| 环境 | 振动、粉尘、环境光、空间、温度 |
| 集成 | 与 PLC / 机器人通信、触发方式、数据与报警输出 |

表中是需求调研的基本框架，关键数据（缺陷样品、公差）必须拿到实物。

## 节拍分析

总时间要分解到各环节：

$$
T_{cycle}\ \ge\ T_{trig}+T_{exp}+T_{trans}+T_{proc}+T_{out}
$$

其中：

- $T_{trig}$：触发与定位（传感器、运动到位等待）；$T_{exp}$：曝光与光源
- $T_{trans}$：图像传输（与分辨率、接口带宽有关）；$T_{proc}$：算法处理
- $T_{out}$：结果输出与剔除动作

可通过流水线并行（采图与处理重叠）使吞吐由最慢的环节决定。产线速度 $v$ 与相机视野方向长度 $L$、帧率 $f$ 的关系：连续检测不漏检需满足 $v\le f\cdot L\cdot(1-\text{重叠率})$。相机的触发与低延迟见 [低延迟](0037_Media_Image_Camera_LowLatency.md)、[定拍 vs 飞拍](0038_Media_Image_Camera_定拍飞拍.md)。

## 视野与精度计算

```mermaid
flowchart LR
    A["最小缺陷尺寸 d"] --> B["需覆盖像素数 n (通常 >= 3-5)"]
    B --> C["像素当量 R = d / n"]
    C --> D["视野 FOV = R x 分辨率"]
    D --> E["选相机分辨率、镜头"]
```

图中：从最小缺陷尺寸出发，决定至少占几个像素，得到像素当量，再由视野尺寸反推相机分辨率。

$$
R=\frac{\mathrm{FOV}}{N_{pix}},\qquad N_{pix}\ge\frac{\mathrm{FOV}}{d/n}
$$

其中：

- $R$：像素当量（mm/像素）；$\mathrm{FOV}$：视野边长（mm）；$N_{pix}$：该方向像素数
- $d$：需检出的最小缺陷尺寸；$n$：缺陷所需的像素数（检测通常取 3–5，测量更多）

例：视野 100 mm，要检出 0.1 mm 缺陷，取 $n=4$：$R=0.025$ mm/px，需要 $100/0.025=4000$ 像素，即约 12 MP（4000×3000）相机。

测量精度：

- 像素分辨率 = $R$；用亚像素算法（见 [亚像素边缘](1721_CV_Subpixel.md)）可达 $R/10$ 量级的重复精度。
- 经验：测量精度要求为公差的 1/10（量具与被测公差之比），所以公差 ±0.05 mm 时需要 0.01 mm 的测量精度。
- 精度不仅来自像素：镜头畸变（见 [畸变](1644_Media_Image_Camera_Distortion.md)）、标定误差、温漂、机械振动都会影响，需要预留裕量。

## 检测率与可行性判断

在可行性阶段，用样品拍摄小样验证：

1. 缺陷在图像上是否可见、对比度如何（光源是否合适，见 [光源与照明](1643_Media_Image_Camera_Lighting.md)）。
2. 良品的自然波动（纹理、颜色）是否足够小，缺陷能否与之区分。
3. 大致估计检出率与误检率，再确定是传统算法还是深度学习、是否需要多工位多角度。

## 输出

形成需求规格书：缺陷/测量清单与判定标准、节拍、视野与分辨率、相机镜头光源初选、验收方法（见 [验收指标](1720_x_Industrial_Acceptance.md)）。

## Reference

- [Machine Vision Resolution - Edmund Optics](https://www.edmundoptics.com/knowledge-center/application-notes/imaging/resolution/)
- [Basler - Selecting a Camera](https://www.baslerweb.com/en/learning/)


