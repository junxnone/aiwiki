-----

| Title     | CV Motion Background                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:16:36Z`                                 |
| Updated @ | `2026-12-07T14:55:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1660) |

-----

# 运动检测：帧差法、背景建模与后处理

固定相机下检测运动目标的经典做法：把“静止的背景”建模出来，与当前帧比较得到前景。算法层面的任务介绍见
[运动侦测](0243_ML_Tasks_MD.md)，光流方法见 [光流](0559_CV_OpticalFlow.md)。

## 帧差法

$$
D\_t(x,y)=\\begin{cases}1&|I\_t(x,y)-I\_{t-1}(x,y)|\>T\\0&\\text{otherwise}\\end{cases}
$$

其中：

  - $I\_t,I\_{t-1}$：当前帧与前一帧灰度；$T$：阈值

特点：计算极快、对光照缓变不敏感；缺点：目标内部均匀区域差分为 0
会出现空洞，目标停下来就消失，且运动物体产生双影。改进：三帧差（两个差分取交集）。

## 高斯混合背景模型 MOG2

对每个像素用 $K$ 个高斯的混合建模它的历史取值：

$$
P(I\_t)=\\sum\_{k=1}^{K}\\omega\_k,\\mathcal{N}(I\_t;\\mu\_k,\\sigma\_k^2)
$$

其中：

  - $\\omega\_k$：第 $k$ 个高斯的权重，反映该颜色出现的频率
  - $\\mu\_k,\\sigma\_k^2$：第 $k$ 个高斯的均值与方差
  - 权重大且方差小的高斯被视为背景；新像素若与背景高斯偏差超过阈值（通常 2.5σ 到 3σ），则判为前景

每帧按学习率 $\\alpha$ 更新参数，因此能适应缓慢变化的光照、摇曳的树叶等多模态背景。OpenCV MOG2
还能自适应选择每像素的高斯个数，并能检测阴影：

``` python
mog = cv2.createBackgroundSubtractorMOG2(history=500, varThreshold=16, detectShadows=True)
fg = mog.apply(frame)   # 前景 255，阴影 127，背景 0
```

关键参数：

  - `history`：参考的历史帧数，越小适应越快，但静止目标会被吸收进背景
  - `varThreshold`：判别前景的马氏距离平方阈值，越大越不敏感
  - `detectShadows`：阴影标为 127，需要二值化去掉

另有 KNN 背景减除（`createBackgroundSubtractorKNN`），对前景像素比例较高时更稳。

## 前景后处理

原始前景掩码含大量噪点和空洞，一般的处理顺序：

1.  阈值化，去掉阴影值（127）。
2.  形态学：开运算去小噪点，闭运算填补空洞，见 [形态学](0344_OpenCV_IP_Filter_morphology.md)。
3.  [连通域分析](1650_CV_ConnectedComponents.md)，按面积过滤小块，输出外接框。
4.  时间平滑：多帧投票或卡尔曼滤波，减少闪烁。

<!-- end list -->

``` python
fg = cv2.threshold(fg, 200, 255, cv2.THRESH_BINARY)[1]
fg = cv2.morphologyEx(fg, cv2.MORPH_OPEN, np.ones((3, 3), np.uint8))
fg = cv2.dilate(fg, np.ones((5, 5), np.uint8), iterations=2)
```

## 方法选择

| 方法         | 适用           | 不足         |
| ---------- | ------------ | ---------- |
| 帧差         | 实时、低算力       | 空洞、静止目标丢失  |
| MOG2 / KNN | 固定相机、背景有轻微变化 | 相机运动失效、需调参 |
| 光流         | 需要运动方向与速度    | 计算较重       |
| 深度检测       | 需识别类别、场景复杂   | 需要训练数据与算力  |

表中右列指出各自的局限；相机本身运动时不能直接用背景建模，需要先做运动补偿或改用检测加跟踪。

## Reference

  - [OpenCV Background
    Subtraction](https://docs.opencv.org/4.x/d1/dc5/tutorial_background_subtraction.html)
  - [Zivkovic, Improved Adaptive Gaussian Mixture Model for Background
    Subtraction](https://www.zoranz.net/Publications/zivkovic2004ICPR.pdf)
