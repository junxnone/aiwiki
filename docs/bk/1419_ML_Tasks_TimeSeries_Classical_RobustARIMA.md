-----

| Title     | ML Tasks TimeSeries Classical RobustARIMA              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:08:01Z`                                 |
| Updated @ | `2026-12-04T10:08:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1419) |

-----

# 鲁棒 ARIMA 与异常值调整

ARIMA 的极大似然/最小二乘估计假设**高斯、无异常**。真实序列里有**离群点、水平突变、暂时冲击**，它们会：**扭曲参数估计**（AR
系数偏小、MA
系数偏大）、**膨胀残差方差**（预测区间过宽）、**触发错误的模型选择**（把异常当成季节/趋势）、**产生坏预测**（末端有异常时外推被带偏）。**鲁棒
ARIMA 与异常值调整**有两条思路：**显式识别并建模异常（干预式）**、**使用鲁棒估计（降低异常权重）**。这是 X-13 的
regARIMA 与 TRAMO 的核心功能之一。见 [X-13 与 MSTL
分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md)、[异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)。

## 四类典型异常（Fox 1972；Tsay 1988）

| 类型      | 英文                   | 含义                      | 效应形态           |
| ------- | -------------------- | ----------------------- | -------------- |
| **AO**  | Additive Outlier     | 仅影响单个观测（测量/录入错误）        | 单点尖峰           |
| **IO**  | Innovational Outlier | 影响**新息**，冲击沿 ARMA 动态传播  | 按 $\\psi$ 权重衰减 |
| **LS**  | Level Shift          | 水平永久性改变                 | 阶跃             |
| **TC**  | Temporary Change     | 水平暂时改变并按速度 $\\delta$ 衰减 | 衰减的阶跃          |
| （SO/RP） | 季节性异常、斜坡             | 季节水平移动 / 趋势变化           |                |

统一形式：观测 $y\_t=z\_t+\\sum\_{j}\\omega\_j,L\_j(B),I\_t^{(T\_j)}$，其中 $z\_t$
为干净的 ARIMA 过程，$I\_t^{(T\_j)}$ 为位置 $T\_j$ 的脉冲，$L\_j(B)$ 为异常类型的**动态算子**：

| 类型 | $L(B)$                                                       |
| -- | ------------------------------------------------------------ |
| AO | $1$                                                          |
| IO | $\\dfrac{\\theta(B)}{\\phi(B)(1-B)^{d}}$（ARIMA 的 $\\psi$ 权重） |
| LS | $\\dfrac{1}{1-B}$                                            |
| TC | $\\dfrac{1}{1-\\delta B}$                                    |

这正是
[干预分析与传递函数模型](1412_ML_Tasks_TimeSeries_Classical_InterventionAnalysis.md)
中的干预函数，只是这里**异常位置未知**，需要自动检测。

## 自动检测流程（Chen-Liu 1993 / Tsay）

``` mermaid
flowchart TD
    A["初始 ARIMA 拟合"] --> B["对每个时点 计算 各类型 异常 统计量 tau"]
    B --> C["最大 绝对 tau 超过 临界值"]
    C -- "是" --> D["加入 该异常 重新估计 参数"]
    D --> B
    C -- "否" --> E["检测结束"]
    E --> F["联合估计 全部 异常 效应 与 ARIMA 参数 再剔除不显著"]
    F --> G["诊断 调整后序列 预测"]
```

图中：迭代地检测—加入—重估，直到无显著异常。结论：自动流程典型临界值取 3\~4（随样本长度增大），可由用户设定。

**检验统计量**：对时点 $T$ 和类型 $k$，估计效应 $\\hat\\omega\_k(T)$ 与标准误，形成

$$
\\tau\_k(T)=\\frac{\\hat\\omega\_k(T)}{\\widehat{\\text{s.e.}}\\bigl(\\hat\\omega\_k(T)\\bigr)}
$$

其中 $\\hat\\omega\_k(T)$ 为把异常加入后的回归系数估计。取各时点与类型中最大的 $\\lvert\\tau\\rvert$
与临界值比较。

## 鲁棒估计

不显式建模异常，而是**降低异常点影响**：

| 方法                                  | 做法                                              |
| ----------------------------------- | ----------------------------------------------- |
| **M 估计（Huber 型）**                   | 把二次损失换成 Huber/Tukey 损失，对大残差线性/有界惩罚              |
| **滤波-清洗（Martin-Thomson 鲁棒 Kalman）** | 在 Kalman 滤波中对"新息"做影响函数裁剪（robust filter/cleaner） |
| **GM 估计**                           | 加权 M 估计，抑制高杠杆点                                  |
| 稳健初始值                               | 用中位数/MAD 估计尺度                                   |
| **学生 t 新息**                         | 厚尾分布使异常点贡献有限                                    |
| 最小截尾平方（LTS）                         | 剔除最大残差的比例                                       |
| 贝叶斯：混合/污染模型                         | 异常点来自宽分布                                        |

Huber 损失：

$$ \\rho\_k(e)=\\begin{cases}\\tfrac12e^{2},&\\lvert e\\rvert\\le
k\\k\\lvert e\\rvert-\\tfrac12k^{2},&\\lvert e\\rvert\>k\\end{cases} $$

其中 $k$ 为阈值（常取 $1.345\\hat\\sigma$，在正态下保持 95%
效率）；小残差二次惩罚（效率高），大残差线性惩罚（抗异常）。

## 预测中的处理

| 场景             | 建议                                                                             |
| -------------- | ------------------------------------------------------------------------------ |
| 历史中异常          | **调整后序列**估计模型（用估计的 $\\hat\\omega$ 扣除 AO/TC 等），预测起点用**调整后的**末端                  |
| **末端异常**（最后几期） | 最难判断：是真实变化还是 AO？AO/LS 在末端难以区分，保守处理或等待后续数据                                      |
| **LS**         | 保留效应（水平已变），预测基于新水平                                                             |
| 预测区间           | 用调整后的残差方差（更窄），但要计入**异常再发生**的不确定性                                               |
| 节假日/已知事件       | 用**回归变量**而非"异常"处理，见 [节假日 日历效应与特殊事件](1226_ML_Tasks_TimeSeries_Data_Calendar.md) |
| 疫情等大面积异常       | 分段、区制或大量 AO/LS/TC，标记并考虑排除期                                                     |

## 与其他方法的关系

| 方法                    | 关系                                                                                            |
| --------------------- | --------------------------------------------------------------------------------------------- |
| 预处理异常修正（Hampel、中位数滤波） | 简单，但不与模型联合估计                                                                                  |
| **regARIMA（X-13）**    | 异常（AO/LS/TC）作为回归变量与 ARIMA 误差联合估计，见 [X-13 与 MSTL 分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md) |
| 变点检测                  | 关注永久改变（LS），见 [变点检测 PELT 与 BOCPD](1405_ML_Tasks_TimeSeries_Classical_ChangePoint.md)           |
| STL 稳健选项              | 迭代降权，见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)                                       |
| 状态空间                  | 对异常的辅助残差诊断，见 [结构时间序列](1336_ML_Tasks_TimeSeries_Classical_StructuralTS.md)                     |
| 分位数/稳健机器学习            | 用 Huber/分位数损失，见 [损失函数选择 MSE MAE Huber](1446_ML_Tasks_TimeSeries_Deep_LossSelection.md)        |

## 注意事项

1.  **过度检测**：把真实结构当异常调整，损失信息；检测阈值与业务知识结合；
2.  **AO 与 LS/TC 的区分**依赖样本，末端不可靠；
3.  调整后做**模型诊断**：残差正态、白噪声；
4.  保存异常表（时间、类型、幅度、原因），保证可追溯，见
    [数据质量评分与监控](1388_ML_Tasks_TimeSeries_Data_QualityScore.md)；
5.  **评估**时测试集的异常**不应被清洗**（真实表现应包含异常），除非业务定义排除；
6.  训练期清洗，预测期线上也要有一致的异常处理策略（因果）。

## 实务建议

1.  默认使用带自动异常检测的 ARIMA（X-13/TRAMO/`tsoutliers`）；
2.  对离群严重或厚尾数据，同时试 **t 新息/鲁棒损失**；
3.  对末端数据用保守策略；
4.  回测对比"有/无异常调整"的预测精度，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

  - [Fox, Outliers in Time Series (JRSS
    B, 1972)](https://doi.org/10.1111/j.2517-6161.1972.tb00912.x)
  - [Chen & Liu, Joint Estimation of Model Parameters and Outlier
    Effects in Time Series
    (JASA, 1993)](https://doi.org/10.1080/01621459.1993.10594321)
  - [Tsay, Outliers, level shifts, and variance changes in time series
    (Journal of
    Forecasting, 1988)](https://doi.org/10.1002/for.3980070111)
  - [Maronna, Martin, Yohai, Robust Statistics: Theory and Methods
    (Wiley, 2006)](https://doi.org/10.1002/0470010940)
  - [López-de-Lacalle, tsoutliers: Detection of Outliers in Time Series
    (R package)](https://cran.r-project.org/package=tsoutliers)
