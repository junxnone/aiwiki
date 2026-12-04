-----

| Title     | ML Tasks TimeSeries Data RevIN                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:19:10Z`                                 |
| Updated @ | `2026-12-04T03:50:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1229) |

-----

# RevIN 可逆实例归一化

深度时间序列模型有一个顽固问题：**分布漂移**（distribution
shift）。训练集与测试集的均值、方差往往不同（序列非平稳），用训练集统计量做全局标准化，测试期输入的尺度就会偏离，模型表现下降。**RevIN**（Reversible
Instance Normalization，Kim et al., ICLR
2022）的做法很简单：**对每个输入窗口自己做归一化**（减自己的均值、除自己的标准差），模型在"去掉水平与尺度"的空间里预测，最后再把统计量**还原**到输出上。它几乎已经成为长序列预测模型的标配组件，被
[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)、[DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)
变体等广泛使用。

## 算法

对一个输入窗口 $\\mathbf x^{(i)}\\in\\mathbb R^{L}$（第 $i$ 个样本的某个变量，长度 $L$）：

$$ \\mu^{(i)}=\\frac1L\\sum\_{t=1}^{L}x^{(i)}*t,\\qquad
\\sigma^{(i)}=\\sqrt{\\frac1L\\sum*{t=1}^{L}\\bigl(x^{(i)}\_t-\\mu^{(i)}\\bigr)^2+\\epsilon}
$$

$$ \\tilde
x^{(i)}\_t=\\gamma\\cdot\\frac{x^{(i)}\_t-\\mu^{(i)}}{\\sigma^{(i)}}+\\beta
$$

其中：

  - $\\mu^{(i)}$、$\\sigma^{(i)}$：该窗口、该变量**自己的**均值与标准差（"实例"统计量，不是全数据的）；
  - $\\epsilon$：防止除零的小常数；
  - $\\gamma,\\beta$：可学习的仿射参数（逐变量），让模型可以微调归一化后的分布；
  - $\\tilde x$：归一化后喂给模型的输入。

模型输出 $\\tilde y$ 后，**反归一化**还原到原尺度：

$$ \\hat y^{(i)}\_t=\\sigma^{(i)}\\cdot\\frac{\\tilde
y^{(i)}\_t-\\beta}{\\gamma}+\\mu^{(i)} $$

其中 $\\hat y^{(i)}\_t$ 是最终预测；$\\tilde y^{(i)}\_t$
是模型在归一化空间的输出；还原时**用输入窗口的同一组统计量**。

``` mermaid
flowchart LR
    X["输入窗口 x"] --> N["归一化 减均值 除标准差 再仿射"]
    N --> M["预测模型 在归一化空间工作"]
    M --> D["反归一化 乘标准差 加均值"]
    D --> Y["预测 y"]
    X -.->|"保存 均值 与 标准差"| D
```

图中：归一化和反归一化成对出现，**输入窗口的统计量被保存并用于还原输出**。结论：模型看到的永远是"零均值单位方差"的窗口，水平和尺度的变化（漂移）被分离出去了。

## 为什么有效

  - 非平稳序列里，训练期与测试期的**均值/方差漂移**是误差的重要来源；RevIN 让每个窗口的输入分布大致一致；
  - 对**多条尺度悬殊**的序列（全局模型），省去了手工尺度处理；
  - 可逆性保证最终预测回到真实尺度，**不丢信息**（统计量并没有被丢弃，只是被暂时挪走）；
  - 与全局标准化的差别：全局标准化用训练集常数，**无法适应测试期漂移**。

对比：

| 方法                     | 统计量来源       | 能否适应漂移 | 代价        |
| ---------------------- | ----------- | ------ | --------- |
| 全局标准化（z-score）         | 训练集         | 否      | 无         |
| 窗口内标准化（RevIN）          | **每个输入窗口**  | 是      | 几乎为零      |
| 去趋势/差分                 | 时间差         | 部分     | 丢失水平，需逆变换 |
| 滑动窗口自适应（如 Dish-TS、SAN） | 分别估计输入/输出分布 | 更强     | 更多参数      |

## 实现

``` python
import torch, torch.nn as nn

class RevIN(nn.Module):
    def __init__(self, num_features, eps=1e-5, affine=True):
        super().__init__()
        self.eps, self.affine = eps, affine
        if affine:
            self.gamma = nn.Parameter(torch.ones(num_features))
            self.beta = nn.Parameter(torch.zeros(num_features))

    def forward(self, x, mode):                        # x: (B, L, C)
        if mode == "norm":
            self.mean = x.mean(dim=1, keepdim=True).detach()
            self.std = torch.sqrt(x.var(dim=1, keepdim=True, unbiased=False) + self.eps).detach()
            x = (x - self.mean) / self.std
            if self.affine: x = x * self.gamma + self.beta
            return x
        else:                                          # "denorm"：x 是模型输出 (B, H, C)
            if self.affine: x = (x - self.beta) / (self.gamma + self.eps * self.eps)
            return x * self.std + self.mean

# 使用：
# rev = RevIN(C);  x = rev(x_in, "norm");  y = model(x);  y = rev(y, "denorm")
```

要点：`mean`、`std` 在 `norm` 时保存（常 `detach`，不对统计量反传，也有实现选择不 detach），`denorm`
时复用。

## 使用建议与局限

| 要点          | 说明                                                                                                                                  |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 放在模型最前最后    | 作为输入输出的包装层，对任何模型都适用                                                                                                                 |
| 与全局标准化的关系   | 通常**只用 RevIN**即可；两者叠加意义不大                                                                                                           |
| 窗口太短        | 均值方差估计噪声大；回看窗口很短时效果下降                                                                                                               |
| 协变量         | 对**连续协变量**同样可归一化；类别/日历特征不需要                                                                                                         |
| 趋势明显的窗口     | 窗口内均值方差会被趋势"污染"，仍可工作，但某些方法（Dish-TS、SAN）单独建模                                                                                         |
| **"过度平稳化"** | 完全去掉每个窗口的统计量会丢失与预测相关的**非平稳信息**；[Non-stationary Transformer](0669_ML_Tasks_TimeSeries_Deep_NonstationaryTransformer.md) 指出这一点并设计补偿机制 |
| 基础模型        | 几乎都在输入端做类似的**缩放**（Chronos 的均值缩放、TimesFM、Moirai 的 patch 归一化），见 [基础模型总览](0608_ML_Tasks_TimeSeries_Foundation.md)                      |
| 基线          | 论文消融里常发现**加上 RevIN 提升明显**，应作为标配消融项，见 [论文复现与消融实验方法](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)                                  |

关于基线的两点提醒：在做模型对比时，**所有模型要么都用 RevIN，要么都不用**，否则增益可能来自归一化而不是结构本身；线性模型加
RevIN 后在长期预测基准上往往非常强，见 [MLP 与 Transformer
之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。

## 与数据泄漏的关系

RevIN 的统计量**只来自输入窗口本身**（过去的数据），不使用未来信息，因此不会产生泄漏；而全局标准化若用全数据估计均值方差则会泄漏，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)、[数据归一化](0251_ML_PreP_DataNorm.md)。

## 相关内容

  - 经典统计中的差分与 Box-Cox，见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
  - 平稳性概念，见 [平稳性](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)；
  - 通道独立设置下，每个变量单独归一化，见
    [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)；
  - 在线概念漂移应对，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## 与其他分布漂移处理方法比较

RevIN 只是处理分布漂移的一类方法。几种常见方案的对比：

| 方法                              | 做法                                | 处理的漂移         | 局限                                                                                                |
| ------------------------------- | --------------------------------- | ------------- | ------------------------------------------------------------------------------------------------- |
| **RevIN**                       | 对每个输入窗口按自身均值/方差归一，输出再还原；带可学习仿射    | 窗口间的水平与尺度差异   | 窗口内的漂移不处理；极短窗口统计不稳                                                                                |
| **Dish-TS**                     | 区分**输入内**与**输入-输出间**两类分布漂移，分别估计系数 | 输入与预测段之间的分布差异 | 增加参数；系数估计依赖数据                                                                                     |
| **Non-stationary Transformers** | 去平稳化后，在注意力里"补回"非平稳信息              | 过度平稳化造成的信息损失  | 与特定骨架绑定，见 [Non-stationary Transformer](0669_ML_Tasks_TimeSeries_Deep_NonstationaryTransformer.md) |
| **窗口差分 / NLinear 的减去末值**        | 输入减去最后一个观测，输出加回                   | 水平偏移          | 不处理尺度，见 [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)                                       |
| **全局标准化**                       | 用训练集统计量                           | 序列间尺度差异       | 对时间漂移无效                                                                                           |
| **自适应在线更新**                     | 持续更新统计量或模型                        | 缓慢漂移          | 需要在线管线，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)                              |

表后说明：RevIN 解决的是"每个窗口自己的水平和尺度"，是最便宜的一档；若漂移发生在预测段内部或有结构性切换，需要更强的方法或重训。

## 何时 RevIN 会失败

1.  **窗口太短**：均值方差估计噪声大，归一化后的表示不稳定；
2.  **窗口包含异常点/突变**：统计量被少数点主导，正常模式被压扁；
3.  **目标的绝对水平本身有信息**（如价格水平决定行为）：归一化丢掉水平，需要把水平作为额外特征；
4.  **分类任务**：去除幅度可能删除判别信息，要谨慎；
5.  **与外生变量不一致**：协变量未同步归一化，造成目标与协变量的尺度不匹配；
6.  **极端稀疏/间歇序列**：方差接近 0，除法数值不稳，需要下界保护。

## Reference

  - [Kim et al., Reversible Instance Normalization for Accurate
    Time-Series Forecasting against Distribution Shift
    (ICLR 2022)](https://openreview.net/forum?id=cGDAkQo1C0p)
  - [Liu et al., Non-stationary Transformers (NeurIPS 2022,
    arXiv 2205.14415)](https://arxiv.org/abs/2205.14415)
  - [Fan et al., Dish-TS: A General Paradigm for Alleviating
    Distribution Shift in Time Series Forecasting (AAAI 2023,
    arXiv 2302.14829)](https://arxiv.org/abs/2302.14829)
