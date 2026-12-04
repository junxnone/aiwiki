-----

| Title     | ML Tasks TimeSeries Math EMDVMD                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:34:15Z`                                 |
| Updated @ | `2026-12-04T09:34:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1367) |

-----

# 经验模态分解 EMD 与 VMD

傅里叶与小波用**预先给定的基函数**分解信号。当信号**非线性、非平稳**（频率随时间变化，如机械振动、生理信号、金融价格）时，预设基难以贴合。**经验模态分解（EMD）**让数据**自适应地**分解为若干**本征模态函数（IMF）**——每个
IMF 是一个近似单频带的振荡分量；**变分模态分解（VMD）**则把分解写成**变分优化问题**，更稳健。它们常用来做**多尺度分解 +
分别预测 + 重构**，也是特征工程的工具。相关工具见
[小波变换与多分辨率分析](1368_ML_Tasks_TimeSeries_Math_Wavelet.md)、[希尔伯特变换与包络](1370_ML_Tasks_TimeSeries_Math_HilbertTransform.md)。

## EMD：筛选过程

EMD 把信号 $x(t)$ 分解为：

$$ x(t)=\\sum\_{k=1}^{K}c\_k(t)+r(t) $$

其中 $c\_k(t)$ 是第 $k$ 个 **IMF**（从高频到低频），$r(t)$ 是残余趋势。IMF
满足两个条件：①极值点个数与过零点个数相差不超过
1；②上下包络的局部均值为 0。

\*\*筛选（sifting）\*\*步骤：

1.  找出 $x(t)$ 的所有局部极大、极小值点；
2.  用三次样条分别连接，得上包络 $e\_{\\max}$ 与下包络 $e\_{\\min}$；
3.  计算均值包络 $m(t)=(e\_{\\max}+e\_{\\min})/2$；
4.  提取细节 $h(t)=x(t)-m(t)$；若 $h$ 满足 IMF 条件则 $c\_1=h$，否则以 $h$ 为新信号重复 1–4；
5.  令 $x\\leftarrow x-c\_1$，重复提取下一个 IMF，直到残余是单调函数或极值点太少。

<!-- end list -->

``` mermaid
flowchart TD
    X["信号 x"] --> E["求 极大极小 样条包络 均值 m"]
    E --> H["h 等于 x 减 m"]
    H --> Q{"满足 IMF 条件"}
    Q -- "否" --> E
    Q -- "是" --> C["IMF c_k"]
    C --> R["x 减 c_k 得新信号"]
    R --> S{"残余单调"}
    S -- "否" --> E
    S -- "是" --> F["结束 残余趋势 r"]
```

图中：嵌套的"内层筛选 + 外层剥离"。结论：EMD 从高频向低频逐层剥离振荡，完全由数据驱动，**无需选择基函数或窗口**。

### EMD 的问题与改进

| 问题       | 表现                          | 改进                                     |
| -------- | --------------------------- | -------------------------------------- |
| **模态混叠** | 一个 IMF 含多种尺度，或同一尺度分散在多个 IMF | **EEMD**（加入白噪声多次平均）、**CEEMDAN**（自适应噪声） |
| 端点效应     | 样条在边界发散                     | 镜像/外推延拓                                |
| 缺乏理论     | 无严格的数学基础，对噪声敏感              | VMD 等变分方法                              |
| 停止准则依赖经验 | 结果不稳定                       | 标准差准则等                                 |

## VMD：变分模态分解

VMD（Dragomiretskiy & Zosso, 2014）把信号分解为 $K$ 个带宽有限的模态 $u\_k$，各自围绕中心频率
$\\omega\_k$：

$$ \\min\_{{u\_k},{\\omega\_k}}\\
\\sum\_{k=1}^{K}\\Bigl\\lVert\\partial\_t\\Bigl\[\\Bigl(\\delta(t)+\\frac{j}{\\pi
t}\\Bigr)\*u\_k(t)\\Bigr\]e^{-j\\omega\_kt}\\Bigr\\rVert\_2^{2}\\quad\\text{s.t.}\\
\\sum\_{k}u\_k=x $$

其中：

  - $\\bigl(\\delta(t)+\\tfrac{j}{\\pi t}\\bigr)\*u\_k$：$u\_k$
    的**解析信号**（希尔伯特变换），其频谱只有正频率部分；
  - $e^{-j\\omega\_kt}$：把模态频谱**搬移到基带**；
  - $\\lVert\\partial\_t\[\\cdot\]\\rVert\_2^2$：基带信号的梯度能量，表示**带宽**，越小说明模态越窄带；
  - 约束保证各模态之和等于原信号；
  - 用 \*\*ADMM（交替方向乘子法）\*\*求解，交替更新 $u\_k$、$\\omega\_k$ 与拉格朗日乘子，见 [ADMM
    与凸优化](1376_ML_Tasks_TimeSeries_Math_ADMM.md)。

VMD 的关键超参数：**模态数 $K$**、带宽约束惩罚 $\\alpha$（越大模态越窄）、收敛容差、是否强制 DC 模态。

| 比较   | EMD/EEMD/CEEMDAN | VMD           |
| ---- | ---------------- | ------------- |
| 原理   | 迭代筛选（递归式）        | 变分优化（并行估计各模态） |
| 理论基础 | 经验               | 较清晰           |
| 抗噪声  | 较差（EEMD 改善）      | 较好            |
| 模态混叠 | 常见               | 较少            |
| 模态数  | 自动               | **需要预设** $K$  |
| 计算   | 较快               | 较慢（迭代优化）      |
| 端点   | 需延拓              | 较稳            |

## 在预测中的使用与警告

**分解-预测-集成**框架：对序列分解得到 IMF，对每个 IMF 单独预测（低频用平滑模型，高频用简单模型），再把预测相加。

``` mermaid
flowchart LR
    S["序列"] --> D["EMD 或 VMD 分解"]
    D --> I1["IMF 1 高频"]
    D --> I2["IMF 2"]
    D --> IK["IMF K 与 残余趋势"]
    I1 --> P1["预测器"]
    I2 --> P2["预测器"]
    IK --> PK["预测器"]
    P1 --> SUM["求和 重构预测"]
    P2 --> SUM
    PK --> SUM
```

图中：分解后逐分量预测并求和。结论：这种做法在文献里常报告很好的精度，但**存在一个严重陷阱**。

**数据泄漏警告**：许多论文对**整条序列**（含测试期）先做分解，再切分训练与测试。EMD/VMD
的包络与端点处理会使每个时刻的分量**包含未来信息**，造成虚高的预测精度。正确做法：**每个预测起点只使用该起点之前的数据做分解**（滚动分解），并且在测试期末端处理端点效应，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)、[滚动起点回测 expanding
rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

其他用途：

| 用途   | 说明                                                                                 |
| ---- | ---------------------------------------------------------------------------------- |
| 去噪   | 丢弃高频 IMF 或阈值处理                                                                     |
| 趋势提取 | 低频 IMF + 残余                                                                        |
| 特征提取 | IMF 的能量、瞬时频率（见 [希尔伯特变换与包络](1370_ML_Tasks_TimeSeries_Math_HilbertTransform.md)）、熵   |
| 故障诊断 | 机械振动的分模态分析，见 [振动分析 包络谱](1589_ML_Tasks_TimeSeries_Maintenance_VibrationAnalysis.md) |
| 生理信号 | EEG/ECG 的多尺度分析                                                                     |

## 实务建议

1.  预测任务**务必滚动分解**，否则结论不可信；
2.  VMD 的 $K$ 用中心频率法（逐步增加直到出现模态混叠）或能量比选择；
3.  对 EMD 优先用 CEEMDAN 以缓解混叠；
4.  与 STL、小波、傅里叶回归比较，不要默认"越复杂越好"，见 [STL
    季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)；
5.  与基线（季节朴素、全局模型）比较并做显著性检验。

## Reference

  - [Huang et al., The empirical mode decomposition and the Hilbert
    spectrum for nonlinear and non-stationary time series analysis
    (Proceedings of the Royal Society
    A, 1998)](https://doi.org/10.1098/rspa.1998.0193)
  - [Wu & Huang, Ensemble Empirical Mode Decomposition: A Noise-Assisted
    Data Analysis Method (Advances in Adaptive Data
    Analysis, 2009)](https://doi.org/10.1142/S1793536909000047)
  - [Dragomiretskiy & Zosso, Variational Mode Decomposition (IEEE
    Transactions on Signal
    Processing, 2014)](https://doi.org/10.1109/TSP.2013.2288675)
  - [Torres et al., A complete ensemble empirical mode decomposition
    with adaptive noise
    (ICASSP 2011)](https://doi.org/10.1109/ICASSP.2011.5947265)
