-----

| Title     | ML Tasks TimeSeries Spatiotemporal NeuralWeather       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:19:25Z`                                 |
| Updated @ | `2026-12-05T05:19:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1579) |

-----

# 神经气象模型

**神经气象模型**用深度学习**取代或补充**数值天气预报（NWP）。除了中期预报的 [GraphCast 与
Pangu](1503_ML_Tasks_TimeSeries_Foundation_WeatherFM.md)，这一领域还包括**临近预报**（0
到 6 小时降水）、**次季节到季节预测**、**降尺度**（把粗分辨率预报细化为高分辨率）、**后处理**（订正 NWP
的系统误差）以及**概率/集合预报**。本文关注**共同的训练范式、评估方法与现实局限**。基础见
[时空数据基础](1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics.md)。

## 任务谱系

| 任务      | 时效       | 输入 → 输出             | 方法倾向                                                                                                         |
| ------- | -------- | ------------------- | ------------------------------------------------------------------------------------------------------------ |
| 临近预报    | 0 到 6 小时 | 雷达/卫星序列 → 未来降水      | ConvLSTM、Earthformer、**扩散/GAN 概率模型**，见 [Earthformer](1576_ML_Tasks_TimeSeries_Spatiotemporal_Earthformer.md) |
| 中期预报    | 1 到 10 天 | 全球大气状态 → 未来状态       | GraphCast、Pangu-Weather、FourCastNet                                                                          |
| 集合/概率预报 | 同上       | 一次生成多个成员            | 扩散模型（GenCast）、CRPS 训练                                                                                        |
| 降尺度     | —        | 低分辨率场 → 高分辨率场       | 超分辨率网络，见 [时间序列超分辨率](1558_ML_Tasks_TimeSeries_Imputation_SuperResolution.md)                                  |
| 后处理/订正  | —        | NWP 输出 + 观测 → 订正后预报 | 回归、分位数方法                                                                                                     |
| 次季节到季节  | 2 周到数月   | 海温等慢变量              | 统计 + 深度混合                                                                                                    |

## 训练与评估

多变量、多层的**纬度加权** RMSE（球面网格上面积不等）：

$$
\\mathrm{RMSE}(v,\\ell,k)=\\sqrt{\\frac{1}{|\\mathcal{D}|}\\sum\_{d\\in\\mathcal{D}}\\frac{\\sum\_{i,j}a\_i\\bigl(\\hat
x\_{d,i,j}-x\_{d,i,j}\\bigr)^2}{\\sum\_{i,j}a\_i}},\\qquad
a\_i=\\frac{\\cos\\varphi\_i}{\\tfrac1{N\_\\varphi}\\sum\_{i'}\\cos\\varphi\_{i'}}
$$

其中：

  - $v,\\ell$：变量与气压层；$k$：预报时效；$\\mathcal{D}$：评估的起报时间集合；$\\hat
    x,x$：预报与再分析/观测
  - $\\varphi\_i$：第 $i$ 行的纬度；$a\_i$：纬度权重（余弦加权），补偿高纬网格点面积更小
  - 还需要**异常相关系数（ACC）**，衡量相对气候态的异常是否被预报正确；极端事件用阈值技巧分数

## 现实局限

1.  **平滑与低估极端**：确定性 MSE 训练使预报随时效模糊化，台风强度、极端降水被低估；需要概率模型或专门损失。
2.  **物理一致性**：纯数据驱动不保证守恒律与平衡关系，长时间滚动可能出现不物理的漂移。
3.  **依赖再分析数据**：ERA5 本身由 NWP 同化而来，模型继承了其偏差；初始场仍需传统同化系统提供。
4.  **气候变化下的外推**：训练期以外的气候状态，模型是否可靠仍有争议。
5.  **评估公平性**：与业务 NWP 比较须使用**相同的初始场与评估口径**；与通用
    [时序基础模型](0608_ML_Tasks_TimeSeries_Foundation.md) 属不同赛道。

## Reference

  - Lam et al., *Learning skillful medium-range global weather
    forecasting*, Science, 2023
  - Bi et al., *Accurate medium-range global weather forecasting with 3D
    neural networks*, Nature, 2023
  - Ravuri et al., *Skilful precipitation nowcasting using deep
    generative models of radar*, Nature, 2021
  - Rasp et al., *WeatherBench: A Benchmark Data Set for Data-Driven
    Weather Forecasting*, Journal of Advances in Modeling Earth Systems,
    2020
