-----

| Title     | 3D Camera Stereo Disparity                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:37:14Z`                                 |
| Updated @ | `2026-12-07T15:00:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1725) |

-----

# 双目视差、深度与 SGM

双目视觉用两个已标定的相机从不同位置同时拍摄，通过比较同一点在两幅图中的位置差（视差）恢复深度。设备与原理见
[双目](0307_3D_Camera_双目.md)，一般的多视图几何见
[对极几何](1658_CV_Geometry_Epipolar.md)。

## 视差与深度的关系

假设两相机已经校正（极线平行且水平对齐），基线为 $B$，焦距（像素）为 $f$：

$$ Z=\\frac{f,B}{d},\\qquad d=x\_L-x\_R $$

其中：

  - $Z$：点到相机的深度；$f$：焦距（以像素为单位）；$B$：两相机光心间距（基线）
  - $d$：视差 = 同一点在左右图中的水平坐标之差；视差越大，点越近

深度误差：对视差求导，视差误差 $\\Delta d$ 引起的深度误差：

$$ \\Delta Z\\approx\\frac{Z^2}{fB},\\Delta d $$

其中：

  - 深度误差与 $Z^2$ 成正比，所以越远误差越大；增大基线 $B$ 或焦距 $f$ 可降低误差
  - 基线越大，近距离盲区越大、匹配越难（遮挡增多），需折中

## 立体校正

匹配前必须做立体校正（rectification），把左右图变换到使对应点在同一行：

1.  分别标定两个相机（内参、畸变）和相对位姿（$R,\\mathbf{t}$），见 [Calibration
    标定](0787_Media_Image_Camera_Calibration.md)；
2.  `cv2.stereoRectify` 计算校正变换，`cv2.initUndistortRectifyMap` +
    `cv2.remap` 得到校正图；
3.  在校正后的图像上沿同一行搜索匹配，把二维搜索降为一维。

## 视差计算流程

``` mermaid
flowchart LR
    A[校正后的左右图] --> B["匹配代价计算: 每像素、每视差"]
    B --> C["代价聚合"]
    C --> D["视差选择 WTA"]
    D --> E["视差精化: 左右一致性、亚像素、滤波"]
    E --> F[视差图 -> 深度]
```

图中：先为每个像素在各候选视差下计算匹配代价，然后聚合邻域信息抑制噪声，选取代价最小的视差，再精化。

匹配代价：SAD、SSD、NCC，Census 变换（对光照变化稳健）、深度特征。局部方法（块匹配
BM）只在窗口内聚合，速度快，但弱纹理和边界处效果差；全局方法（图割、置信传播）通过平滑约束优化整张图，精度高但慢。

## SGM 半全局匹配

SGM（Semi-Global Matching，Hirschmüller 2008）在精度与速度间取得平衡，是工业界与
OpenCV（`StereoSGBM`）的主流方法。

能量函数：

$$ E(D)=\\sum\_{p}\\Big(C(p,D\_p)+\\sum\_{q\\in
N\_p}P\_1,\[|D\_p-D\_q|=1\]+\\sum\_{q\\in
N\_p}P\_2,\[|D\_p-D\_q|\>1\]\\Big) $$

其中：

  - $C(p,D\_p)$：像素 $p$ 取视差 $D\_p$ 的匹配代价；$N\_p$：邻域
  - $P\_1$：视差相差 1 的小惩罚（允许倾斜表面）；$P\_2$：视差跳变较大的大惩罚（保持平滑，但在边缘可降低，使 $P\_2$
    随图像梯度自适应）

二维全局优化是 NP 难，SGM 沿 8（或 16）个方向做一维动态规划，再对各方向代价求和：

$$ L\_r(p,d)=C(p,d)+\\min\!\\Big(L\_r(p-r,d),\\ L\_r(p-r,d\\pm1)+P\_1,\\
\\min\_i L\_r(p-r,i)+P\_2\\Big)-\\min\_k L\_r(p-r,k) $$

其中：

  - $r$：路径方向；$L\_r(p,d)$：沿方向 $r$ 到达像素 $p$ 且视差为 $d$ 的最小累积代价
  - 最后一项减去上一像素的最小代价，防止数值无限增长
  - 总代价 $S(p,d)=\\sum\_rL\_r(p,d)$，取 $\\arg\\min\_d S(p,d)$ 作为视差

后处理：左右一致性检查（剔除遮挡区域）、唯一性检查、中值滤波、亚像素插值（抛物线拟合）、空洞填充。

``` python
sgbm = cv2.StereoSGBM_create(minDisparity=0, numDisparities=128, blockSize=5,
        P1=8*3*5**2, P2=32*3*5**2, uniquenessRatio=10, mode=cv2.STEREO_SGBM_MODE_SGBM_3WAY)
disp = sgbm.compute(left, right).astype(np.float32) / 16.0
```

OpenCV 返回的视差是 16 倍定点数（4 位小数）。

## 方法对比

| 方法                                                                          | 精度 | 速度               | 弱纹理 |
| --------------------------------------------------------------------------- | -- | ---------------- | --- |
| 块匹配 BM                                                                      | 低  | 很快               | 差   |
| SGM / SGBM                                                                  | 较好 | 快（可 FPGA/GPU 加速） | 较好  |
| 深度学习（PSMNet、RAFT-Stereo、[FoundationStereo](0542_paper_FoundationStereo.md)） | 最高 | GPU 下可实时         | 好   |

表中从上到下精度提升。深度学习方法泛化性与精度更强，但需要算力；SGM 仍因确定性强、延迟低，广泛用于嵌入式与工业。

## Reference

  - [Hirschmüller, Stereo Processing by Semiglobal Matching and Mutual
    Information](https://ieeexplore.ieee.org/document/4359315)
  - [OpenCV
    StereoSGBM](https://docs.opencv.org/4.x/d2/d85/classcv_1_1StereoSGBM.html)
  - [Lipson et al., RAFT-Stereo](https://arxiv.org/abs/2109.07547)
