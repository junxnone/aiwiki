-----

| Title     | ML Tasks TimeSeries Deep BiMambaVariableScan           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:49:23Z`                                 |
| Updated @ | `2026-12-05T04:49:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1474) |

-----

# 双向 Mamba 与变量扫描

Mamba 是**因果**的：每个位置只看左边。但时序里"序列"有时并不是时间——比如**变量维度**（多个变量没有先后）。要让 SSM
在这种"无序轴"上也能用，需要**双向扫描**，并考虑**扫描顺序**。S-Mamba 在变量 token 上用**双向
Mamba**，让每个变量既看"前面的变量"又看"后面的变量"，近似得到置换不敏感的表示。

## 双向扫描

$$ \\overrightarrow{y}=\\mathrm{Mamba}(x\_{1:N}),\\quad
\\overleftarrow{y}=\\mathrm{Flip}\\bigl(\\mathrm{Mamba}(\\mathrm{Flip}(x\_{1:N}))\\bigr),\\quad
y=W,\[\\overrightarrow{y};\\ \\overleftarrow{y}\] $$

其中：

  - $x\_{1:N}$：$N$ 个 token（可以是时间步，也可以是变量）；$\\mathrm{Flip}$：沿序列反向
  - $\\overrightarrow{y},\\overleftarrow{y}$：正向与反向扫描的输出；$W$：融合线性层
  - 双向保证每个位置融合了左右两侧信息，代价是 2 倍计算

## 变量扫描的两类问题

| 问题    | 说明                 | 做法                          |
| ----- | ------------------ | --------------------------- |
| 顺序任意性 | 变量排列本无意义，不同排列结果不同  | 双向、多顺序扫描后取平均，或按相关性对变量排序     |
| 变量很多  | $N$ 很大时，长扫描会遗忘远处变量 | 分组/聚类后分块扫描                  |
| 时间与变量 | 需要同时在两轴建模          | 先沿变量、再沿时间交替扫描（类似视觉中的 2D 扫描） |

## 对比

| 模型                                                          | 扫描轴                  | 方向           |
| ----------------------------------------------------------- | -------------------- | ------------ |
| Mamba（原始）                                                   | 时间                   | 单向因果         |
| [S-Mamba](0644_ML_Tasks_TimeSeries_Deep_SMamba.md)          | **变量**（把每个变量当 token） | 双向           |
| [TimeMachine](1473_ML_Tasks_TimeSeries_Deep_TimeMachine.md) | 时间，多尺度               | 单向 + 通道混合/独立 |
| Vision Mamba                                                | 空间                   | 多方向扫描        |

注意：双向扫描**不适用于需要严格因果的预测时间轴**，否则会泄漏未来信息；仅在变量轴或**离线填补/检测**场景使用，见
[双向模型与填补](1454_ML_Tasks_TimeSeries_Deep_Bidirectional.md)。

## Reference

  - Wang et al., *Is Mamba Effective for Time Series Forecasting?
    (S-Mamba)*, 2024
  - Zhu et al., *Vision Mamba: Efficient Visual Representation Learning
    with Bidirectional State Space Model*, ICML 2024
  - Liu et al., *VMamba: Visual State Space Model*, NeurIPS 2024
