-----

| Title     | CV Feature ORB                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:15:25Z`                                 |
| Updated @ | `2026-12-07T14:55:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1654) |

-----

# FAST、BRIEF 与 ORB

[SIFT](0069_CV_Feature_SIFT.md)、[SURF](1653_CV_Feature_SURF.md)
使用浮点描述子，计算和匹配都比较慢。ORB 把 FAST 检测、BRIEF
描述子结合并补上旋转与尺度不变性，免费且速度快，是 SLAM
和实时应用的主力。

## FAST 角点

以候选像素 $p$ 为圆心，取半径 3 的 Bresenham 圆上的 16 个像素：若其中有连续 $N$ 个（通常 $N=9$ 或 12）都比
$I\_p+t$ 更亮，或都比 $I\_p-t$ 更暗，则 $p$ 为角点。

其中：

  - $I\_p$：中心像素灰度；$t$：阈值
  - 先检查第 1、5、9、13 四个点即可快速排除大部分非角点，所以速度极快

FAST 不提供方向与尺度，也没有角点响应度量；ORB 用 Harris 响应给 FAST 点排序，保留最强的 $K$ 个。对比
[Harris](0067_CV_Feature_Harris.md)、[Moravec](0066_CV_Feature_Moravec.md)。

## BRIEF 二进制描述子

在关键点周围的平滑图像块内，预先随机选 $n$ 对点 $(p\_i,q\_i)$，比较灰度：

$$ \\tau(p;x,y)=\\begin{cases}1 &
I(x)\<I(y)\\0&\\text{otherwise}\\end{cases},\\qquad
f\_n(p)=\\sum\_{i=1}^{n}2^{i-1}\\tau(p;x\_i,y\_i) $$

其中：

  - $I(x)$：点 $x$ 处平滑后的灰度
  - $n$：描述子位数，常取 128、256、512，对应 16/32/64 字节
  - 描述子是一串 0/1，匹配时用汉明距离（异或后统计 1 的个数），在 CPU 上极快

缺点：BRIEF 不具备旋转不变性，图像一旋转就失效。

## ORB

ORB = oFAST + rBRIEF。

| 问题     | ORB 的做法                                                           |
| ------ | ----------------------------------------------------------------- |
| 尺度不变   | 构建图像金字塔，各层分别检测 FAST                                               |
| 旋转不变   | 用灰度质心确定主方向 $\\theta=\\mathrm{atan2}(m\_{01},m\_{10})$，把采样点对旋转到该方向 |
| 描述子区分度 | 用学习方法选出相关性低的点对，称为 rBRIEF                                          |

其中矩 $m\_{pq}=\\sum x^p y^q I(x,y)$，质心方向 $\\theta$ 指向块内灰度重心。

``` python
orb = cv2.ORB_create(nfeatures=1000)
kp, des = orb.detectAndCompute(gray, None)
bf = cv2.BFMatcher(cv2.NORM_HAMMING, crossCheck=True)
matches = bf.match(des1, des2)
```

注意二进制描述子必须使用 `NORM_HAMMING`，不能用 L2。

## 对比

| 特征    | 描述子      | 尺度不变 | 旋转不变 | 速度 | 许可                                 |
| ----- | -------- | ---- | ---- | -- | ---------------------------------- |
| SIFT  | 128 维浮点  | 是    | 是    | 慢  | 专利已过期                              |
| SURF  | 64 维浮点   | 是    | 是    | 中  | 受专利限制                              |
| ORB   | 256 位二进制 | 是    | 是    | 快  | 自由                                 |
| BRISK | 二进制      | 是    | 是    | 快  | 自由，见 [BRISK](0348_OpenCV_Brisk.md) |

表中从精度看 SIFT 更好，从速度和部署看 ORB 更优。匹配与后续几何校验见 [特征匹配](1656_CV_Matching.md)。

## Reference

  - [Rublee et al., ORB: An efficient alternative to SIFT or
    SURF](https://www.willowgarage.com/sites/default/files/orb_final.pdf)
  - [Rosten & Drummond, Machine learning for high-speed corner
    detection](https://www.edwardrosten.com/work/rosten_2006_machine.pdf)
  - [Calonder et al.,
    BRIEF](https://www.cs.ubc.ca/~lowe/525/papers/calonder_eccv10.pdf)
