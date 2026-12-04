-----

| Title     | ML Tasks TimeSeries Project TrafficForecast            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:27:36Z`                                 |
| Updated @ | `2026-12-04T09:27:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1351) |

-----

# 项目 交通流量时空预测

本项目用路网传感器数据（如
METR-LA、PEMS）做**时空预测**：既要建模每个传感器的时间动态，又要利用路网上相邻传感器的空间相关。目标是预测未来
15/30/60 分钟的速度或流量，并比较**简单基线、STGNN、简单 MLP+嵌入**三类方法，体会"空间结构"到底带来多少增益。数据说明见
[时空数据集 METR-LA 与
PEMS](1381_ML_Tasks_TimeSeries_Data_METRLAPEMS.md)，模型背景见
[图时空模型 STGCN 与 Graph
WaveNet](1283_ML_Tasks_TimeSeries_Deep_STGNN.md)。

## 项目目标

| 项  | 内容                                                |
| -- | ------------------------------------------------- |
| 任务 | 多变量（节点）短期预测，预测步长 3/6/12 步（5 分钟一步）                 |
| 数据 | 速度/流量矩阵（时间 × 节点）、节点坐标、路网邻接                        |
| 指标 | MAE、RMSE、MAPE（带缺失掩码）；按步长分别汇报                      |
| 对照 | 历史平均、季节朴素（同一时刻前一周）、DCRNN/Graph WaveNet、STID 类 MLP |
| 交付 | 对比表、误差随步长曲线、典型时段（高峰/事故）案例分析                       |

## 分步流程

``` mermaid
flowchart LR
    A["数据 速度矩阵 与 缺失掩码"] --> B["预处理 标准化 缺失 时间特征"]
    B --> C["基线 历史平均 季节朴素"]
    C --> D["时空模型 图卷积 加 时间卷积"]
    C --> E["简单模型 MLP 加 节点嵌入 时间嵌入"]
    D --> F["评估 按步长 按时段 按节点"]
    E --> F
```

图中：同一份数据走两条模型路线，最终在相同协议下比较。结论：**很多交通基准上"节点身份 +
时间嵌入"已解释大部分结构**，复杂图模型的增益需要用实验验证。

| 步骤   | 要点                                                                                    |
| ---- | ------------------------------------------------------------------------------------- |
| 数据划分 | 按时间 7:1:2；统计量只用训练期                                                                    |
| 缺失处理 | 传感器故障值为 0 或缺失，训练与评估均用**掩码损失**，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md) |
| 图构建  | 距离高斯核邻接；或学习式自适应邻接                                                                     |
| 时间特征 | 时刻（一天中第几个 5 分钟）、星期；做嵌入                                                                |
| 评估   | 对 3/6/12 步分别汇报；高峰期与夜间分别汇报                                                             |
| 消融   | 去掉图结构、去掉时间嵌入，量化各自贡献                                                                   |

## 关键设计

**空间依赖**：图卷积聚合邻居信息，公式见 [图时空模型 STGCN 与 Graph
WaveNet](1283_ML_Tasks_TimeSeries_Deep_STGNN.md)；自适应邻接 $\\tilde
A=\\text{softmax}(\\text{ReLU}(E\_1E\_2^{\\top}))$ 允许数据发现隐含关联。

**时间依赖**：膨胀因果卷积（见
[因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md)）或
RNN，覆盖一小时到一天的历史。

**掩码损失**：

$$ \\mathcal L=\\frac{\\sum\_{i,t}m\_{i,t},\\lvert\\hat
y\_{i,t}-y\_{i,t}\\rvert}{\\sum\_{i,t}m\_{i,t}} $$

其中 $m\_{i,t}\\in{0,1}$ 表示观测是否有效；只在有效点上计算误差，避免把传感器故障当真实值。

## 预期结果与诊断

| 现象              | 可能原因        | 处理                  |
| --------------- | ----------- | ------------------- |
| 步长越长误差越大且趋近历史平均 | 可预测性随步长衰减   | 属于正常，对比季节朴素判断是否仍有增益 |
| 图模型不比 MLP+嵌入好   | 图先验不准或数据量足够 | 检查邻接质量；增加消融         |
| 高峰期误差明显更大       | 拥堵成因复杂      | 增加事件/天气特征，单独汇报      |
| 部分节点极差          | 传感器质量差或位置特殊 | 按节点分析，必要时剔除         |
| 评估时误差异常低        | 掩码使用不当或泄漏   | 检查划分与归一化            |

表后说明：先看误差随步长曲线，再看按时段与节点的分解，比只看总体 MAE 更能定位问题。

## 扩展方向

  - 加入天气、事件与节假日协变量，见
    [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)；
  - 预测不确定性：分位数输出，见
    [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)；
  - 新增传感器的冷启动：利用图结构的归纳能力；
  - 与 [时空数据基础](1574_ML_Tasks_TimeSeries_SpatioTemporal_Basics.md)
    中的方法对照。

## Reference

  - [Li et al., Diffusion Convolutional Recurrent Neural Network:
    Data-Driven Traffic Forecasting (ICLR 2018,
    arXiv 1707.01926)](https://arxiv.org/abs/1707.01926)
  - [Wu et al., Graph WaveNet for Deep Spatial-Temporal Graph Modeling
    (IJCAI 2019, arXiv 1906.00121)](https://arxiv.org/abs/1906.00121)
  - [Shao et al., Spatial-Temporal Identity: A Simple yet Effective
    Baseline for Multivariate Time Series Forecasting (CIKM 2022,
    arXiv 2208.05233)](https://arxiv.org/abs/2208.05233)
