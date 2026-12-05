-----

| Title     | ML Tasks TimeSeries Deep VariablePE                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:49:01Z`                                 |
| Updated @ | `2026-12-05T04:49:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1470) |

-----

# 变量位置编码

多变量时序有两个轴：**时间**与**变量**。时间轴有天然顺序，**变量轴没有**——温度、湿度、气压并不存在"第几个"的先后。把多个变量展平成
token 序列（如 Moirai 的 any-variate、iTransformer 的变量
token）时，需要决定**如何让模型区分变量**，以及**如何做到对变量顺序不敏感**。这就是变量位置编码的问题。

## 常见做法

| 做法           | 说明                                                                                   | 特点                                                                             |
| ------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| 不加变量编码       | 每个变量独立处理（通道独立）                                                                       | 简单，不建模变量交互，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md) |
| 可学习变量嵌入      | 为第 $c$ 个变量学一个向量 $e\_c$                                                               | 固定变量集时有效；换变量集后失效                                                               |
| 变量 token（反转） | 把每个变量的整条序列做成一个 token，见 [iTransformer](0639_ML_Tasks_TimeSeries_Deep_iTransformer.md) | 注意力在变量间计算，需要时可去掉位置编码                                                           |
| 变量 ID 注意力偏置  | 注意力中加入"同变量/不同变量"的二值偏置                                                                | 适合任意变量数：Moirai 的 any-variate attention                                         |
| 内容驱动的变量嵌入    | 用变量名/描述的文本嵌入，或由数据统计推出                                                                | 可跨数据集泛化                                                                        |

## Moirai 的 any-variate 注意力

对展平后的 token，注意力打分加上"是否属于同一变量"的两个可学习偏置：

$$ A\_{ij}=\\frac{(R\_{m}q\_i)^{\\top}(R\_{n}k\_j)}{\\sqrt
d}+u^{(1)},\\mathbb{1}\[v\_i=v\_j\]+u^{(2)},\\mathbb{1}\[v\_i\\neq
v\_j\] $$

其中：

  - $v\_i,v\_j$：token $i,j$ 的变量编号；$\\mathbb{1}\[\\cdot\]$：指示函数
  - $u^{(1)},u^{(2)}$：可学习标量，分别奖励/调节"同变量"与"跨变量"的注意力
  - $R\_m,R\_n$：时间维度上的 RoPE，见 [RoPE
    与相对位置编码](1469_ML_Tasks_TimeSeries_Deep_RoPE.md)；因此时间用旋转编码，变量用偏置，二者分开处理，并保证变量置换不变

## 使用建议

1.  **变量集合固定**（如固定的 321 个电力用户）：可学习嵌入足够。
2.  **要在任意变量数上泛化**（基础模型、跨数据集）：用与变量**顺序无关**的方式，如 ID 偏置或不加编码。
3.  变量很多时，先用 [变量选择](1423_ML_Tasks_TimeSeries_ML_FeatureSelection.md)
    或聚类分组，减少无用的跨变量注意力。

## Reference

  - Woo et al., *Unified Training of Universal Time Series Forecasting
    Transformers (Moirai)*, ICML 2024
  - Liu et al., *iTransformer: Inverted Transformers Are Effective for
    Time Series Forecasting*, ICLR 2024
  - Zhang & Yan, *Crossformer*, ICLR 2023
