-----

| Title     | ML Tasks TimeSeries Data CMAPSS                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:46:59Z`                                 |
| Updated @ | `2026-12-04T09:46:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1380) |

-----

# 工业退化数据集 C-MAPSS

**C-MAPSS（Commercial Modular Aero-Propulsion System Simulation）**是 NASA
发布的**涡扇发动机退化仿真数据**，是**剩余寿命（RUL）预测**与预测性维护研究最常用的基准。它提供多台发动机从健康到失效的全寿命周期传感器数据，包含不同工况与故障模式，适合验证健康指标构造、RUL
回归与不确定性方法。本文说明数据结构、四个子集的差异、标准预处理与评估指标、以及常见陷阱。方法见 [RUL
经典模型](1591_ML_Tasks_TimeSeries_Maintenance_ClassicalRUL.md)、[深度
RUL 预测](1592_ML_Tasks_TimeSeries_Maintenance_DeepRUL.md)，复现见 [C-MAPSS
基准复现](1594_ML_Tasks_TimeSeries_Maintenance_CMAPSSReproduction.md)。

## 数据结构

每条记录是一台发动机的一个运行周期（cycle），列包括：发动机编号（unit）、周期数（time）、3
个**运行设定**（海拔、马赫数、油门解算角）、21
个**传感器读数**（温度、压力、转速、燃料流量比等）。训练集中每台发动机**运行到失效**；测试集在失效前某周期截断，并另给**真实
RUL**。

## 四个子集

| 子集    | 运行工况     | 故障模式          | 训练/测试发动机  | 难度             |
| ----- | -------- | ------------- | --------- | -------------- |
| FD001 | 1（单一海平面） | 1（高压压气机退化）    | 100 / 100 | 最简单            |
| FD002 | 6（多工况）   | 1             | 260 / 259 | 工况多，传感器随工况大幅波动 |
| FD003 | 1        | 2（压气机 + 风扇退化） | 100 / 100 | 多故障模式          |
| FD004 | 6        | 2             | 249 / 248 | 最难             |

表后说明：工况数增加使传感器读数的变化主要由**工况**而非**退化**引起，必须做**按工况归一化**才能看到退化趋势。

## 预处理

1.  **去除常数/近常数传感器**：FD001 中约 7 个传感器几乎恒定，无信息，去除；
2.  **按工况归一化**（FD002/FD004）：对每个工况聚类（6 类），分别做 z-score，使退化信号可比；
3.  **标准化**：用训练集统计量；
4.  **平滑**：对传感器做滑动平均或指数平滑，降低噪声；
5.  **RUL 标签构造**：训练集中第 $t$ 周期的 RUL
    $=T\_{\\text{fail}}-t$。早期退化不明显，常用**分段线性
    RUL（piece-wise linear）**：

$$ \\text{RUL}*t=\\min\\bigl(T*{\\text{fail}}-t,\\
R\_{\\max}\\bigr),\\qquad R\_{\\max}\\approx125\\ \\text{周期} $$

其中 $R\_{\\max}$ 为截断上限，含义是"健康早期无法区分剩余寿命，统一标为上限"，这显著改善训练与评估（几乎所有后续工作采用）；
6. **滑窗**：取最近 $L$ 个周期（如 30\~50）的多传感器序列作为输入，预测当前 RUL；测试集用每台发动机**最后 $L$
个周期**评估。

``` mermaid
flowchart LR
    A["原始 传感器 与 工况"] --> B["剔除 常数 传感器"]
    B --> C["按工况 归一化"]
    C --> D["滑窗 构造 样本"]
    D --> E["RUL 标签 分段线性截断"]
    E --> F["模型 训练 评估"]
```

图中：预处理的主线。结论：**工况归一化与 RUL 截断**对结果影响最大，不同论文的差异常来自这里。

## 评估指标

| 指标                  | 定义                                         | 说明                      |
| ------------------- | ------------------------------------------ | ----------------------- |
| RMSE                | $\\sqrt{\\frac1N\\sum(\\hat r\_i-r\_i)^2}$ | 对大误差敏感                  |
| **Score 函数**（PHM08） | 见下                                         | **非对称**：晚预测（高估 RUL）惩罚更重 |

$$
s=\\sum\_{i=1}^{N}\\begin{cases}e^{-d\_i/13}-1,\&d\_i\<0\\e^{d\_i/10}-1,\&d\_i\\ge0\\end{cases},\\qquad
d\_i=\\hat r\_i-r\_i $$

其中 $d\_i\<0$ 为**早预测**（低估 RUL，较安全），$d\_i\\ge0$ 为**晚预测**（高估，危险，分母 10
更小，惩罚更重）。得分越小越好。这对应维护决策中"晚于故障更糟"的成本结构，见
[维护策略与成本优化](1595_ML_Tasks_TimeSeries_Maintenance_MaintenancePolicy.md)。

## 常见陷阱

| 陷阱               | 说明                                     |
| ---------------- | -------------------------------------- |
| **测试集用法不一致**     | 有人对测试序列的所有窗口评估，有人只评估最后一个窗口（标准做法）；两者不可比 |
| **训练/验证划分按窗口随机** | 同一发动机窗口泄漏；应按**发动机**划分                  |
| **RUL 截断上限不同**   | 影响 RMSE                                |
| **归一化统计量含测试集**   | 泄漏                                     |
| **仿真数据 vs 现实**   | C-MAPSS 退化平滑、噪声较温和，真实数据更复杂，结论需谨慎外推     |
| **只报单次结果**       | 深度模型方差大，应多种子                           |

## 代表性结果与解读

主流深度方法（CNN、LSTM、Transformer）在 FD001 上 RMSE 通常约 11\~14，FD002/FD004
更高；简单特征+GBDT 或线性方法也很有竞争力。**与其追求第三位小数，不如关注**：①不确定性（分布预测，见
[RUL
不确定性](1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty.md)）；②早/晚预测的代价；③跨子集泛化。

## Reference

  - [Saxena, Goebel, Simon, Eklund, Damage propagation modeling for
    aircraft engine run-to-failure simulation
    (PHM 2008)](https://doi.org/10.1109/PHM.2008.4711414)
  - [NASA Prognostics Center of Excellence Data
    Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)
  - [Zheng et al., Long Short-Term Memory Network for Remaining Useful
    Life Estimation
    (ICPHM 2017)](https://doi.org/10.1109/ICPHM.2017.7998311)
  - [Li, Ding, Sun, Remaining useful life estimation in prognostics
    using deep convolution neural networks (Reliability Engineering &
    System Safety, 2018)](https://doi.org/10.1016/j.ress.2017.11.021)
