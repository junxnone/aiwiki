-----

| Title     | ML Tasks TimeSeries Generative ImagingGAFRP            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:51:36Z`                                 |
| Updated @ | `2026-12-05T04:51:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1481) |

-----

# 时序图像化 GAF 与 RP

**时序图像化**把一维序列变成二维图像，再套用成熟的**图像
CNN/ViT**。经典编码有：**格拉姆角场（GAF）**、**递归图（Recurrence
Plot，RP）**、**马尔可夫转移场（MTF）**，以及频域的**谱图/小波尺度图**。动机是借用图像模型的归纳偏置与预训练权重；风险是**图像化本身可能引入冗余**，是否真的优于直接用一维模型需要实验验证。

## 常见编码

| 编码             | 构造                              | 保留的信息                                                                          |
| -------------- | ------------------------------- | ------------------------------------------------------------------------------ |
| GAF（GASF/GADF） | 序列归一化到 $\[-1,1\]$，用角度的和/差余弦构成矩阵 | 时间相关性，可近似还原序列                                                                  |
| RP             | 状态两两距离小于阈值则为 1                  | 递归结构、周期与确定性                                                                    |
| MTF            | 对分位数分箱后的转移概率                    | 状态转移动态                                                                         |
| 谱图 / 小波        | STFT 或小波变换                      | 频率随时间变化，见 [短时傅里叶与小波](https://junxnone.github.io/math/#/0105_信号与傅里叶变换_短时傅里叶与小波) |

## 公式

GAF 把归一化序列 $\\tilde x\_i\\in\[-1,1\]$ 映射为极坐标角度 $\\phi\_i=\\arccos\\tilde
x\_i$：

$$ \\mathrm{GASF}*{ij}=\\cos(\\phi\_i+\\phi\_j),\\qquad
\\mathrm{GADF}*{ij}=\\sin(\\phi\_i-\\phi\_j),\\qquad
\\mathrm{RP}\_{ij}=\\Theta\\bigl(\\varepsilon-|\\mathbf{s}\_i-\\mathbf{s}\_j|\\bigr)
$$

其中：

  - $\\tilde x\_i$：第 $i$ 个点归一化后的值；$\\phi\_i$：对应角度
  - $\\mathrm{GASF}$：和形式的格拉姆场，对角线含原值信息；$\\mathrm{GADF}$：差形式
  - $\\mathbf{s}\_i$：相空间重构后的状态向量；$\\varepsilon$：阈值；$\\Theta$：阶跃函数，距离近为 1

## 何时值得用

1.  **分类任务**且想借用图像预训练模型；对预测任务通常得不偿失。
2.  序列较短（$n\\le$ 几百），图像尺寸 $n\\times n$ 可控；长序列需分段或降采样。
3.  一定要与
    [InceptionTime](1450_ML_Tasks_TimeSeries_Deep_InceptionTime.md)、[ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)
    这类**一维强基线**对比，见 [UCR UEA
    评估协议](1531_ML_Tasks_TimeSeries_Classification_UCRUEAProtocol.md)。

## Reference

  - Wang & Oates, *Imaging Time-Series to Improve Classification and
    Imputation*, IJCAI 2015
  - Eckmann, Kamphorst & Ruelle, *Recurrence Plots of Dynamical
    Systems*, Europhysics Letters, 1987
  - Hatami, Gavet & Debayle, *Classification of time-series images using
    deep convolutional neural networks*, ICMV 2017
