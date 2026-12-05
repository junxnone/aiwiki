-----

| Title     | ML Tasks TimeSeries Anomaly GDN                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:00:38Z`                                 |
| Updated @ | `2026-12-05T05:00:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1514) |

-----

# 图异常检测 GDN

**GDN（Graph Deviation
Network）**把多变量时序的**变量之间的关系**显式建模成图：每个变量（传感器）是一个节点，**图结构是从数据中学出来的**；然后用**图注意力**聚合邻居信息**预测下一时刻的值**，用**预测偏差**作为异常得分。同时能指出**哪个传感器偏离最大**，因此兼具检测与定位，见
[多变量异常的变量定位](1513_ML_Tasks_TimeSeries_Anomaly_VariableLocalization.md)。

## 三个组成

| 模块     | 作用                              |
| ------ | ------------------------------- |
| 传感器嵌入  | 为每个变量学习一个嵌入向量 $v\_i$，表示其"身份与特性" |
| 图结构学习  | 以嵌入相似度选出每个节点的 top-$k$ 邻居，得到有向图  |
| 图注意力预测 | 用邻居的近期窗口预测该节点下一时刻值              |

**图结构学习**用余弦相似度并取 top-$k$：

$$ e\_{ji}=\\frac{v\_i^{\\top}v\_j}{|v\_i|,|v\_j|},\\qquad
\\mathcal{N}(i)=\\mathrm{TopK}*j\\bigl(e*{ji}\\bigr) $$

其中：

  - $v\_i$：节点 $i$ 的可学习嵌入；$e\_{ji}$：节点 $j$ 与 $i$ 的相似度
  - $\\mathcal{N}(i)$：节点 $i$ 的邻居集合（相似度最高的 $k$ 个）；$k$ 控制图的稀疏程度

## 预测与异常得分

用图注意力聚合邻居，再预测下一时刻，并对每个变量计算归一化偏差：

$$ \\mathrm{Err}\_i(t)=\\bigl|x^{(t)}\_i-\\hat x^{(t)}\_i\\bigr|,\\qquad
a\_i(t)=\\frac{\\mathrm{Err}\_i(t)-\\tilde\\mu\_i}{\\tilde\\sigma\_i},\\qquad
A(t)=\\max\_i a\_i(t) $$

其中：

  - $\\hat x^{(t)}\_i$：模型对变量 $i$ 在 $t$ 时刻的预测；$\\mathrm{Err}\_i(t)$：预测误差
  - $\\tilde\\mu\_i,\\tilde\\sigma\_i$：该变量在验证集上误差的中位数与四分位距（稳健归一化）
  - $A(t)$：各变量归一化偏差的最大值作为总异常得分，超过阈值即告警；阈值选择见
    [阈值选择](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)

## 特点与局限

| 方面 | 说明                                                                            |
| -- | ----------------------------------------------------------------------------- |
| 优点 | 学习变量关系；偏差最大的节点直接给出可解释的定位                                                      |
| 局限 | 图是静态的，难以处理随工况变化的关系；对窗口与 $k$ 敏感                                                |
| 评估 | 需避免点调整（PA）虚高，见 [点调整的陷阱与 VUS](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md) |

## Reference

  - Deng & Hooi, *Graph Neural Network-Based Anomaly Detection in
    Multivariate Time Series*, AAAI 2021
  - Veličković et al., *Graph Attention Networks*, ICLR 2018
