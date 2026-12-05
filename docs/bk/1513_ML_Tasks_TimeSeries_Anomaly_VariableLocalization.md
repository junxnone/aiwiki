-----

| Title     | ML Tasks TimeSeries Anomaly VariableLocalization       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:00:32Z`                                 |
| Updated @ | `2026-12-05T05:00:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1513) |

-----

# 多变量异常的变量定位

多变量系统（服务器集群、工业产线、卫星遥测）发生异常时，只知道"**某个时刻异常**"远远不够，运维人员需要知道**是哪几个变量出了问题**，才能快速定位故障。**变量定位**（也称异常诊断、维度归因）回答："异常得分主要由哪些变量贡献？"它是检测之后的第二步，与
[变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)、[因果异常传播](1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation.md)
相连。

## 基本思路

对重构类或预测类检测器，异常得分可以按变量分解：

$$ s\_t=\\sum\_{c=1}^{C}s\_{t,c},\\qquad s\_{t,c}=\\bigl(x\_{t,c}-\\hat
x\_{t,c}\\bigr)^2,\\qquad \\text{rank}*c=\\arg\\mathrm{sort}*{c}\\
\\tilde s\_{t,c} $$

其中：

  - $C$：变量数；$x\_{t,c}$：变量 $c$ 在时刻 $t$ 的观测；$\\hat x\_{t,c}$：模型重构/预测值
  - $s\_{t,c}$：变量 $c$ 的残差平方，即它对总异常得分 $s\_t$ 的贡献
  - $\\tilde s\_{t,c}$：用该变量在正常期的残差标准差做**标准化**后的得分，避免噪声大的变量总是排名靠前

## 常见方法

| 方法                                                   | 做法                                                                            | 局限                    |
| ---------------------------------------------------- | ----------------------------------------------------------------------------- | --------------------- |
| 残差贡献排序                                               | 如上式，对重构/预测残差排序                                                                | 变量相关时，**传播**的变量也会有大残差 |
| 梯度/重构贡献（如 MSCRED、OmniAnomaly 的 interpretation score） | 用重构概率或梯度衡量变量贡献                                                                | 依赖模型可解释性              |
| 图模型                                                  | 在变量图上看偏离最大的节点，见 [图异常检测 GDN](1514_ML_Tasks_TimeSeries_Anomaly_GDN.md)          | 需要学图                  |
| 单变量检测 + 聚合                                           | 先对每个变量独立检测，再看谁先报警                                                             | 忽略变量间关系               |
| 因果方法                                                 | 区分根因与被传播的变量，见 [因果异常传播](1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation.md) | 需要因果结构                |

## 评估指标

没有变量级标签就无法评估。有标注时常用 **HitRate@P%**：

$$ \\mathrm{HR@}P%=\\frac{|\\ \\text{预测的前 }\\lceil P%\\cdot
g\\rceil\\text{ 个变量}\\cap\\text{真实异常变量}\\ |}{g},\\qquad
g=|\\text{真实异常变量}| $$

其中：

  - $g$：该次异常中真实出问题的变量数；$P$：容许的"额外猜测"比例（如 100、150）
  - 数值越接近 1，说明真实根因变量越多地出现在排名靠前的位置

## 实践建议

1.  变量先**标准化**，并按正常期的误差分布归一化，再排序。
2.  对强相关变量先分组（物理/拓扑关系），在组内做定位。
3.  变量定位的结果要和告警一起展示，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)；检测器本身见
    [重构类异常检测](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)。

## Reference

  - Su et al., *Robust Anomaly Detection for Multivariate Time Series
    through Stochastic Recurrent Neural Network (OmniAnomaly)*, KDD 2019
  - Zhang et al., *A Deep Neural Network for Unsupervised Anomaly
    Detection and Diagnosis in Multivariate Time Series Data (MSCRED)*,
    AAAI 2019
  - Deng & Hooi, *Graph Neural Network-Based Anomaly Detection in
    Multivariate Time Series (GDN)*, AAAI 2021
