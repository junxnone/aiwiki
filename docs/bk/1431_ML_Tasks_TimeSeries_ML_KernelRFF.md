-----

| Title     | ML Tasks TimeSeries ML KernelRFF                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:38:59Z`                                 |
| Updated @ | `2026-12-05T04:38:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1431) |

-----

# 核方法与随机傅里叶特征

**核方法**通过核函数 $k(x,x')$ 隐式地在高维特征空间做线性学习，典型代表是 SVR
和核岭回归。它们在时序上可以与滞后特征窗口结合，但
$n\\times n$ 核矩阵使训练代价为 $O(n^3)$。\*\*随机傅里叶特征（Random Fourier
Features，RFF）\*\*用显式的随机低维映射近似核，把核方法重新变成线性模型，从而可扩展到大规模序列。与 [岭回归与
SVR](1259_ML_Tasks_TimeSeries_ML_RidgeSVR.md) 配合阅读。

## 核心思想

**Bochner 定理**指出：平移不变的正定核是某个谱分布的傅里叶变换。因此可以从谱分布采样频率，构造特征映射：

$$
z(x)=\\sqrt{\\tfrac{2}{D}},\\bigl\[\\cos(\\omega\_1^{\\top}x+b\_1),\\dots,\\cos(\\omega\_D^{\\top}x+b\_D)\\bigr\],\\quad
k(x,x')\\approx z(x)^{\\top}z(x') $$

其中：

  - $D$：随机特征个数，越大近似越准，通常几百到几千
  - $\\omega\_i$：从核的谱分布采样的频率；RBF 核 $\\exp(-|x-x'|^2/2\\ell^2)$ 对应
    $\\omega\_i\\sim\\mathcal{N}(0,\\ell^{-2}I)$
  - $b\_i\\sim\\mathrm{Uniform}\[0,2\\pi\]$：随机相位
  - $z(x)$：显式特征，后面接岭回归即可：$O(nD^2)$ 训练

## 在时间序列中的用法

| 场景       | 做法                                                                        |
| -------- | ------------------------------------------------------------------------- |
| 滞后窗口回归   | $x\_t=(y\_{t-1},\\dots,y\_{t-L})$，经 RFF 映射后做岭回归，得到非线性自回归                  |
| 时间本身作为输入 | 对时间戳 $t$ 做 RFF，等价于带谱混合核的 GP，可拟合多周期                                        |
| 在线学习     | RFF 后用 RLS/SGD 逐点更新，适合流式预测                                                |
| 多步预测     | 直接策略（每个步长一个线性头）或递归策略，见 [多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md) |

## 注意事项

  - 需要对输入做标准化，否则单一长度尺度 $\\ell$ 不合适，可用
    [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) 或窗口内标准化。
  - RFF 对周期核同样适用，但"近似周期"需要足够大的 $D$ 才能覆盖高频。
  - 与深度模型相比，RFF + 岭回归是**训练极快的强非线性基线**，可用于快速验证特征与窗口长度。

## Reference

  - Rahimi & Recht, *Random Features for Large-Scale Kernel Machines*,
    NeurIPS 2007
  - Sutherland & Schneider, *On the Error of Random Fourier Features*,
    UAI 2015
  - Kivinen, Smola & Williamson, *Online Learning with Kernels*, IEEE
    TSP 2004
