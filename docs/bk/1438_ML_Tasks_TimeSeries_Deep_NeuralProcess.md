-----

| Title     | ML Tasks TimeSeries Deep NeuralProcess                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:11Z`                                 |
| Updated @ | `2026-12-05T04:42:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1438) |

-----

# 神经过程 Neural Process

**神经过程（Neural
Process，NP）**把高斯过程的"从上下文点推断函数分布"的能力，用神经网络做成**摊销推断**：训练时见过很多条函数，推理时给几个观测点即可一次前向得到目标点的预测均值与方差，复杂度为
$O(n+m)$，避免了 GP 的 $O(n^3)$。适合**少样本、多条相似序列**的场景。GP 背景见
[高斯过程回归预测](1430_ML_Tasks_TimeSeries_ML_GPR.md)。

## 结构

NP 由编码器、聚合与解码器组成：

$$ r\_i=h\_\\phi(x\_i,y\_i),\\quad r=\\frac1N\\sum\_{i}r\_i,\\quad
(\\mu\_*,\\sigma\_*)=g\_\\theta(x\_\*,r) $$

其中：

  - $(x\_i,y\_i)$：上下文点（已观测的时间与取值），$x\_\*$：目标时间点
  - $r$：对所有上下文点表示取**均值**得到的置换不变表示，因此顺序无关、点数可变
  - $g\_\\theta$：解码器，输出目标点的高斯分布参数
  - \*\*条件神经过程（CNP）\*\*直接用确定性的 $r$；**神经过程（NP）**再引入全局隐变量
    $z$，可以采样出**相干的函数样本**

## 家族

| 模型      | 改进        | 解决的问题             |
| ------- | --------- | ----------------- |
| CNP     | 确定性聚合     | 简单快速，但不能采样函数      |
| NP      | 全局隐变量 $z$ | 可采样整条函数           |
| ANP     | 对上下文做注意力  | 缓解**欠拟合**，预测穿过观测点 |
| ConvCNP | 卷积 + 平移等变 | 适合平稳时序、外推更好       |

## 在时序中的位置

  - 把每条序列看作一个"函数任务"，用**多条相似序列元训练**，对新序列只给少量观测即可预测。
  - 优点：不确定性、少样本、可处理不规则采样；缺点：训练目标近似，分布校准不如精心设计的 GP 或
    [概率预测头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

## Reference

  - Garnelo et al., *Conditional Neural Processes*, ICML 2018
  - Garnelo et al., *Neural Processes*, ICML Workshop 2018
  - Kim et al., *Attentive Neural Processes*, ICLR 2019
  - Gordon et al., *Convolutional Conditional Neural Processes*, ICLR
    2020
