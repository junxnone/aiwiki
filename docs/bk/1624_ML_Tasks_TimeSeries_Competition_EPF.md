-----

| Title     | ML Tasks TimeSeries Competition EPF                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:35:51Z`                                 |
| Updated @ | `2026-12-05T05:35:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1624) |

-----

# 电价预测 EPF

**电价预测（Electricity Price
Forecasting，EPF）**通常指**日前市场**（day-ahead）的**小时电价**预测：每天在竞价截止前，预测次日
24
个小时的价格。电价是**最难预测的时序之一**：**强多季节（日、周、年）、剧烈尖峰（包括负电价）、波动聚集、受负荷/风光/燃料价格/跨区联络线影响**。Lago
等人 2021 年的综述与**开放基准**，系统比较了统计与深度方法，并给出了一个**简单而强的基线**。

## 数据与任务

| 项目  | 内容                                                 |
| --- | -------------------------------------------------- |
| 目标  | 次日 24 小时价格（多输出）                                    |
| 协变量 | 预测负荷、预测风电/光伏、燃料价格（天然气、煤、碳）、历史价格                    |
| 难点  | **尖峰与负价**、结构性变化（能源危机、新能源渗透）、跨市场耦合                  |
| 评估  | MAE、RMSE、sMAPE、**MASE（相对季节朴素）**，概率预测用 pinball/CRPS |

## 经典强基线：LEAR 与 DNN

\*\*LEAR（Lasso 估计的 ARX）\*\*对每个小时单独拟合带 **Lasso 正则**的线性自回归外生模型：

$$
p\_{d,h}=\\sum\_{i\\in\\mathcal{I}}\\beta\_{h,i},p\_{d-i,\\cdot}+\\sum\_{j}\\gamma\_{h,j},x\_{d,\\cdot}^{(j)}+\\sum\_{k}\\delta\_{h,k},\\mathrm{DoW}*k+\\varepsilon*{d,h},\\qquad
\\hat\\beta=\\arg\\min|y-X\\beta|^2+\\lambda|\\beta|\_1 $$

其中：

  - $p\_{d,h}$：第 $d$ 天第 $h$ 小时的价格；$\\mathcal{I}$：用到的价格滞后（如前 1、2、3 天、前 7
    天同一小时，以及前一天的最高/最低价）
  - $x^{(j)}$：外生变量（如预测负荷、风电），$\\mathrm{DoW}\_k$：星期虚拟变量；$\\beta,\\gamma,\\delta$：系数
  - $\\lambda$：Lasso 惩罚，通过**校准窗口**选择；$\\ell\_1$ 惩罚使大量滞后/变量系数为
    0，起到**自动变量选择**作用

**DNN 基线**：用多层前馈网络，同时输出 24 个小时（多输出），输入同样是滞后价格与外生变量，并对超参数与特征做**自动选择**（如用
Hyperopt）。

## 研究结论（概述）

| 结论       | 说明                                                                                  |
| -------- | ----------------------------------------------------------------------------------- |
| 简单模型很强   | 调好的 LEAR 与 DNN 在多个市场上**与复杂模型相当甚至更好**，计算成本低                                          |
| 外生变量最关键  | 预测负荷、风光、燃料价格带来最大增益，见 [协变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)     |
| 校准窗口与再估计 | **滚动重估计**与窗口长度对精度影响显著                                                               |
| 组合       | 多个模型/多个校准窗口的**平均**提升稳健性，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md) |
| 评估要多市场   | 单一市场/单一时期的结论不可靠                                                                     |

## 实践要点

1.  **价格变换**：电价有负值与尖峰，常用**反双曲正弦（asinh）**或**稳健标准化**，而不能直接取对数，见
    [差分与对数变换](1228_ML_Tasks_TimeSeries_Data_Transform.md)。
2.  **信息可得性**：日前预测时，次日的负荷、风光预测是**已知的未来协变量**，但要用**当时发布的预报**而非事后实测，否则泄漏，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
3.  **概率预测**：交易与风险管理需要分布，见 [GEFCom
    能源预测](1623_ML_Tasks_TimeSeries_Competition_GEFCom.md) 与
    [共形预测](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)。
4.  **显著性**：比较模型用 Diebold-Mariano 检验（对 24 个小时分别或多变量版本），见
    [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。
5.  开源基准与工具：`epftoolbox`（含 LEAR、DNN 与评估函数）。能源基础模型见
    [电力与能源基础模型](1502_ML_Tasks_TimeSeries_Foundation_EnergyFM.md)。

## Reference

  - Lago, Marcjasz, De Schutter & Weron, *Forecasting day-ahead
    electricity prices: A review of state-of-the-art algorithms, best
    practices and an open-access benchmark*, Applied Energy, 2021
  - Weron, *Electricity price forecasting: A review of the
    state-of-the-art with a look into the future*, International Journal
    of Forecasting, 2014
  - Uniejewski, Weron & Ziel, *Variance Stabilizing Transformations for
    Electricity Spot Price Forecasting*, IEEE Transactions on Power
    Systems, 2018
