-----

| Title     | ML Tasks TimeSeries Deep PDF                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:48:28Z`                                 |
| Updated @ | `2026-12-05T04:48:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1464) |

-----

# PDF 周期解耦

**PDF（Periodicity Decoupling
Framework）**把一维序列按**周期**重排成二维：**周期内（短期变化）**与**跨周期（长期趋势）**两个方向，再分别用两个分支建模，从而把"短期变化"与"长期趋势"解耦。它与
[TimesNet](0631_ML_Tasks_TimeSeries_Deep_TimesNet.md) 的"周期 2D 化"同源，但 PDF
直接在**多周期**上并行建模，并用卷积 + 注意力分别处理两类依赖。

## 思路

``` mermaid
flowchart LR
    X["一维序列"] --> P["多周期划分 周期 p1 p2 ..."]
    P --> S["短期分支 周期内 卷积"]
    P --> L["长期分支 跨周期 注意力"]
    S --> F["融合"]
    L --> F
    F --> Y["预测"]
```

图中：序列按若干周期长度重排；短期分支关注同一周期内部的细节，长期分支关注不同周期同一相位之间的演化；两路特征融合后输出预测。结论：解耦后每个分支面对的序列更短、更单一。

## 二维重排

对周期 $p$，把长度 $L$ 的序列 reshape 为 $\\lceil L/p\\rceil\\times p$ 的矩阵：

$$ X^{(2D)}\\in\\mathbb{R}^{\\lceil L/p\\rceil\\times p},\\quad
X^{(2D)}*{i,j}=x*{(i-1)p+j} $$

其中：

  - $p$：周期长度（可以由 FFT 找到主频后得到，见
    [周期检测](1391_ML_Tasks_TimeSeries_Data_PeriodDetection.md)）
  - 行方向 $i$：周期序号，表示**跨周期的长期趋势**；列方向 $j$：周期内相位，表示**短期变化**
  - 在列方向用卷积看局部形状，在行方向用注意力看长期趋势

## 与相关模型对比

| 模型        | 周期处理                                                                  |
| --------- | --------------------------------------------------------------------- |
| TimesNet  | 多周期 2D 化后用 2D 卷积                                                      |
| SparseTSF | 按周期重排，共享线性层，见 [SparseTSF](1457_ML_Tasks_TimeSeries_Deep_SparseTSF.md) |
| CycleNet  | 学习周期参考曲线再预测残差，见 [CycleNet](1458_ML_Tasks_TimeSeries_Deep_CycleNet.md) |
| PDF       | 周期解耦为短期与长期两分支                                                         |

局限：依赖周期估计质量；弱周期数据里解耦没有明显优势。

## Reference

  - Dai et al., *Periodicity Decoupling Framework for Long-term Series
    Forecasting*, ICLR 2024
  - Wu et al., *TimesNet: Temporal 2D-Variation Modeling for General
    Time Series Analysis*, ICLR 2023
