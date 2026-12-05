-----

| Title     | ML Tasks TimeSeries Maintenance CMAPSSRepro            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:24:33Z`                                 |
| Updated @ | `2026-12-05T05:24:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1594) |

-----

# C-MAPSS 基准复现

**C-MAPSS**（Commercial Modular Aero-Propulsion System Simulation）是 NASA
发布的**涡扇发动机退化仿真数据集**，是 RUL 预测**最常用的基准**。它包含四个子集 FD001 到
FD004，覆盖**单/多工况、单/多故障模式**。由于预处理与评估口径差异大，**论文间的数字常不可直接比较**，复现时必须明确这些细节。数据介绍见
[C-MAPSS 数据](1380_ML_Tasks_TimeSeries_Data_CMAPSS.md)。

## 数据集概览

| 子集    | 工况数 | 故障模式数 | 训练发动机数 | 测试发动机数 |
| ----- | --- | ----- | ------ | ------ |
| FD001 | 1   | 1     | 100    | 100    |
| FD002 | 6   | 1     | 260    | 259    |
| FD003 | 1   | 2     | 100    | 100    |
| FD004 | 6   | 2     | 249    | 248    |

每条数据含 3 个运行设置 + 21 个传感器读数；**训练集给出完整的运行至失效轨迹**，**测试集轨迹在失效前被截断**，并提供真实
RUL（每台发动机一个值）。

## 复现要点（各环节需统一）

| 环节     | 常见选择                                        | 影响                                                      |
| ------ | ------------------------------------------- | ------------------------------------------------------- |
| 传感器选择  | 剔除近乎恒定的传感器（FD001 常保留 14 个）                  | 减少噪声，不同论文选择不同                                           |
| 归一化    | 按**工况聚类**后分别标准化（FD002/FD004 必需），或全局 min-max | 多工况下不分工况归一化效果差                                          |
| 窗口长度   | 30 到 50（部分设备较短，需填充）                         | 影响精度与样本数                                                |
| RUL 上限 | 分段线性，$R\_{\\max}=125$ 或 130                 | 影响所有数值                                                  |
| 评估     | **仅在每台测试发动机的最后一个窗口**评估 RMSE 与 Score         | 若在所有窗口评估会显著不同                                           |
| 验证划分   | **按发动机**划分，不要按窗口随机                          | 否则泄漏，见 [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md) |

## 评估指标

$$ \\mathrm{RMSE}=\\sqrt{\\frac1N\\sum\_{i=1}^{N}d\_i^2},\\qquad
\\mathrm{Score}=\\sum\_{i=1}^{N}\\bigl(e^{,|d\_i|/a\_i}-1\\bigr),\\quad
a\_i=\\begin{cases}13,\&d\_i\<0\\10,\&d\_i\\ge0\\end{cases} $$

其中：

  - $d\_i=\\hat y\_i-y\_i$：第 $i$ 台测试发动机的 RUL 误差（正值为高估）；$N$：测试发动机数
  - $a\_i$：高估（晚预测）时取 10，惩罚更重；低估取 13；Score 随 $|d\_i|$ **指数**增长，少数大误差会主导总分
  - 因此 Score 方差很大，应报告**多个随机种子**的均值与标准差，见
    [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)

## 复现清单

1.  固定数据划分（官方 train/test）+ **按发动机的验证集**；
2.  记录：选用的传感器、归一化方式、窗口长度、$R\_{\\max}$、优化器与种子；
3.  同时跑强基线：线性/GBDT 在**手工窗口特征**上的结果，见
    [滞后/滚动/日历/傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
4.  报告 **FD001 到 FD004 全部**子集，而不只是最好的那个；
5.  模型对比见 [深度 RUL
    预测](1592_ML_Tasks_TimeSeries_Maintenance_RULDeep.md)，经典方法见
    [RUL
    经典模型](1591_ML_Tasks_TimeSeries_Maintenance_RULClassical.md)，不确定性见
    [RUL 不确定性](1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty.md)。

## 局限

C-MAPSS 是**仿真数据**：退化平滑、噪声较简单；现场数据有传感器漂移、工况突变、右删失，**C-MAPSS
上的领先不保证现场有效**。可补充 N-CMAPSS（含更真实飞行工况）或实际设备数据。

## Reference

  - Saxena, Goebel, Simon & Eklund, *Damage Propagation Modeling for
    Aircraft Engine Run-to-Failure Simulation*, PHM 2008
  - Arias Chao et al., *Aircraft Engine Run-to-Failure Dataset under
    Real Flight Conditions for Prognostics and Diagnostics (N-CMAPSS)*,
    Data, 2021
  - Ramasso & Saxena, *Performance Benchmarking and Analysis of
    Prognostic Methods for CMAPSS Datasets*, International Journal of
    Prognostics and Health Management, 2014
