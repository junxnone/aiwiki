-----

| Title     | ML Tasks TimeSeries ML GPR                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:38:53Z`                                 |
| Updated @ | `2026-12-05T04:38:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1430) |

-----

# 高斯过程回归预测

**高斯过程回归（Gaussian Process
Regression，GPR）**把预测函数本身当作随机变量：先验是一个由核函数刻画的高斯过程，观测到数据后得到**后验分布**。对时间序列而言，它的价值在于同时给出**点预测与校准良好的不确定性**，且核函数可以直接编码趋势、周期、平滑度等先验。代价是精确推断复杂度为
$O(n^3)$，只适合中小规模序列。理论基础见
[高斯过程进阶](https://junxnone.github.io/math/#/0020_概率论_随机过程初步_高斯过程进阶)。

## 模型与预测公式

设训练输入为时间点 $\\mathbf{t}$，观测
$\\mathbf{y}=f(\\mathbf{t})+\\boldsymbol{\\epsilon}$，先验
$f\\sim\\mathcal{GP}(0,k)$。在新时间点 $t\_\*$ 的后验为：

$$ \\mu\_\* = \\mathbf{k}*\*^{\\top}(K+\\sigma\_n^2
I)^{-1}\\mathbf{y},\\qquad \\sigma**^2 =
k(t\_*,t\_*)-\\mathbf{k}\_*^{\\top}(K+\\sigma\_n^2
I)^{-1}\\mathbf{k}\_\* $$

其中：

  - $K$：训练点之间的核矩阵，$K\_{ij}=k(t\_i,t\_j)$
  - $\\mathbf{k}\_\*$：测试点与训练点的核向量
  - $\\sigma\_n^2$：观测噪声方差
  - $\\mu\_*,\\sigma\_*^2$：预测均值与方差；预测区间可由 $\\mu\_*\\pm 1.96,\\sigma\_*$
    得到

超参数（长度尺度、周期、方差等）通过最大化对数边际似然来学习。

## 时序常用核

| 核         | 形式（简记）                                  | 刻画的结构                       |
| --------- | --------------------------------------- | --------------------------- |
| RBF       | $\\exp(-\\tau^2/2\\ell^2)$              | 平滑变化，$\\ell$ 为相关长度          |
| 周期核       | $\\exp(-2\\sin^2(\\pi\\tau/p)/\\ell^2)$ | 周期为 $p$ 的季节性                |
| Matérn    | 有限可微                                    | 比 RBF 更粗糙的趋势                |
| 线性核       | $\\sigma^2 t t'$                        | 线性趋势                        |
| 加法 / 乘法组合 | $k\_1+k\_2$，$k\_1\\cdot k\_2$           | 趋势 + 周期；周期随时间缓慢漂移（周期 × RBF） |

表中 $\\tau=|t-t'|$。**组合核**是 GPR 做时序的精髓：例如"线性 + 周期×RBF +
噪声"可以复现经典的趋势—季节—噪声分解，并且每个成分的超参数都有可解释含义。

## 优缺点与扩展

| 方面  | 说明                                                                                  |
| --- | ----------------------------------------------------------------------------------- |
| 优点  | 自带不确定性；小样本表现好；核可解释；可与 [状态空间](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md) 形式互转 |
| 缺点  | $O(n^3)$ 时间、$O(n^2)$ 内存；核选择依赖经验；长期外推会回归先验均值                                         |
| 加速  | 稀疏诱导点（SVGP）、结构化核插值（KISS-GP）、**把 Matérn 类核转成状态空间用卡尔曼滤波，复杂度降到 $O(n)$**                |
| 常用库 | GPyTorch、GPflow、scikit-learn `GaussianProcessRegressor`                             |

## Reference

  - Rasmussen & Williams, *Gaussian Processes for Machine Learning*, MIT
    Press, 2006
  - Roberts et al., *Gaussian Processes for Time-series Modelling*,
    Phil. Trans. R. Soc. A, 2013
  - Duvenaud, *Automatic Model Construction with Gaussian
    Processes*（核组合结构搜索）, PhD thesis, 2014
