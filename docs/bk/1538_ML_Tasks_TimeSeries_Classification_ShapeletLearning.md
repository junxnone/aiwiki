-----

| Title     | ML Tasks TimeSeries Classification ShapeletLearning    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:08:13Z`                                 |
| Updated @ | `2026-12-05T05:08:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1538) |

-----

# Shapelet 学习

**Shapelet** 是时间序列中**最能区分类别的子序列**：例如心电里某个特定形状的波段，只在某一类出现。分类时，计算序列与
shapelet 的**最小距离**，作为判别特征。Shapelet
的魅力在于**可解释**——能直接指出"哪一段形状决定了类别"。早期方法**枚举搜索**候选子序列（慢），后来的**Shapelet
学习**把 shapelet 当作**可学习参数**，用梯度下降直接优化。

## Shapelet 变换

对长度为 $L$ 的 shapelet $s$ 与序列 $x$，距离为所有滑窗的最小欧氏距离：

$$ d(x,s)=\\min\_{1\\le j\\le T-L+1}\\
\\frac1L\\sum\_{l=1}^{L}\\bigl(x\_{j+l-1}-s\_l\\bigr)^2 $$

其中：

  - $T$：序列长度；$L$：shapelet 长度；$s\_l$：shapelet 第 $l$ 个点
  - $d(x,s)$：序列中与 shapelet 最相似的那个片段的平均平方误差；越小说明该序列"包含"此形状
  - 用 $K$ 个 shapelet 得到 $K$ 维特征 $\[d(x,s\_1),\\dots,d(x,s\_K)\]$，再接分类器

## Shapelet 学习（LTS）

把 $\\min$ 用**软最小**（soft-min）近似使其可微，并联合优化 shapelet 与分类器：

$$ \\hat M\_{k}=\\frac{\\sum\_{j}D\_{k,j},e^{\\alpha
D\_{k,j}}}{\\sum\_{j}e^{\\alpha D\_{k,j}}},\\qquad \\min\_{S,W}\\
\\sum\_{i}\\ell\\Bigl(y\_i,\\ \\sigma\\bigl(W^{\\top}\\hat
M(x\_i)\\bigr)\\Bigr)+\\lambda|W|^2 $$

其中：

  - $D\_{k,j}$：shapelet $k$ 与窗口 $j$ 的距离；$\\alpha\<0$
    时指数加权使其逼近最小值（$\\alpha\\to-\\infty$ 即硬最小）
  - $\\hat M\_k$：软最小特征；$S={s\_k}$：待学习的 shapelet
    集合；$W$：线性分类器权重；$\\ell$：逻辑损失
  - 这样可对 shapelet 直接做反向传播，避免耗时的枚举

## 方法对比

| 方法                               | 如何得到 shapelet       | 特点                                                                     |
| -------------------------------- | ------------------- | ---------------------------------------------------------------------- |
| 枚举 + 信息增益                        | 穷举所有子序列，按信息增益排序     | 精确但慢 $O(N^2T^4)$                                                       |
| 随机 shapelet / Shapelet Transform | 随机抽样候选再筛选           | 较快，可配分类器                                                               |
| Learning Shapelets               | 梯度下降学习              | 可扩展，形状可解释                                                              |
| 深度模型（如 CNN 的卷积核）                 | 卷积核可看作 shapelet 的泛化 | 精度高但解释弱，见 [CAM 与关键子序列](1543_ML_Tasks_TimeSeries_Classification_CAM.md) |

## 实践

1.  **可解释性**是 shapelet
    的主要价值；若只追求精度，[ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)
    家族更强，见 [Hydra 与 ROCKET
    变体](1537_ML_Tasks_TimeSeries_Classification_HydraRocketVariants.md)。
2.  shapelet 长度与数量是关键超参数，可多种长度并用。
3.  与 [Matrix Profile 与
    Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md)
    里的子序列思想相通，也可用于无监督模式发现。

## Reference

  - Ye & Keogh, *Time Series Shapelets: A New Primitive for Data
    Mining*, KDD 2009
  - Grabocka et al., *Learning Time-series Shapelets*, KDD 2014
  - Hills et al., *Classification of time series by shapelet
    transformation*, Data Mining and Knowledge Discovery, 2014
