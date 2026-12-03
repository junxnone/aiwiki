-----

| Title     | ML Tasks TimeSeries Foundation Covariates              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:06:59Z`                                 |
| Updated @ | `2026-12-03T04:06:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1296) |

-----

# 协变量与多变量支持

真实业务的预测很少只依赖目标序列自身：价格、促销、天气、节假日、宏观指标……这些**协变量**往往决定预测成败。但早期的时序基础模型大多是**单变量、无协变量**的（Chronos、TimesFM
初版），使用门槛与 GBDT/TFT
相比有明显短板。近年的新模型（**Moirai、Chronos-2、TimesFM-2.x、Toto、TabPFN-TS**）开始原生支持**多变量与协变量**。理解"支持"的层次，才能选对工具。协变量的基础见
[滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)，通道设计见
[通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)。

## 协变量的分类

| 类型                   | 举例               | 预测时是否已知  | 处理                 |
| -------------------- | ---------------- | -------- | ------------------ |
| **静态协变量**            | 商品类别、门店 ID、地区    | 是（不随时间变） | 嵌入/类别编码            |
| **历史协变量**（过去已知，未来未知） | 实际天气、竞品价格、传感器读数  | 仅历史      | 作为回看输入             |
| **未来已知协变量**          | 节假日、计划促销、计划价格、日历 | 过去与未来均已知 | 作为未来输入，**对预测帮助最大** |
| **目标自身滞后**           | 过去销量             | 仅历史      | 基本输入               |

一个常见的错误：把"未来未知"的变量当"未来已知"使用（如把未来实际天气当输入），造成**泄漏**，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。必须使用**预报值**，并在回测时模拟预报的误差。

## "多变量"的三层含义

``` mermaid
flowchart TD
    A["多变量预测"] --> B["多个序列 各自预测 共享模型 全局"]
    A --> C["多个目标 联合预测 并建模变量间依赖"]
    A --> D["单目标 加 协变量 外生驱动"]
```

图中：多变量有三种常见含义。结论：**基础模型的"多变量支持"需要看清是哪一种。**

| 层次                      | 含义                      | 实现难度 | 例子                                          |
| ----------------------- | ----------------------- | ---- | ------------------------------------------- |
| **L1：多序列批量**            | 一次预测很多单变量序列，彼此无交互（通道独立） | 易    | Chronos、TimesFM（单变量）                        |
| **L2：目标 + 协变量**         | 预测一个目标，用其他变量作条件输入       | 中    | Moirai（any-variate）、Chronos-2、TabPFN-TS、TFT |
| **L3：联合预测多个目标，建模变量间依赖** | 变量之间显式交互                | 难    | iTransformer、Moirai（全通道注意力）、Chronos-2（组注意力） |

## 基础模型的协变量支持方式

| 模型               | 多变量                    | 协变量         | 机制                                                                                                                                       |
| ---------------- | ---------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Chronos（原版）**  | 否（单变量）                 | 否           | 可借助外部回归：先回归协变量、再用 Chronos 预测残差                                                                                                           |
| **TimesFM 1.0**  | 否                      | 否           | 同上；后续版本通过 XReg 对协变量做线性回归后叠加                                                                                                              |
| **Moirai**       | **任意变量数**（any-variate） | 支持          | 把多变量**展平为一条序列**，用**变量嵌入 + 多 patch 大小 + 任意变量注意力**，见 [Token 化 点 token patch token 变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md) |
| **Chronos-2**    | 是                      | 是（过去与未来协变量） | **组注意力（group attention）**：同一组内的序列（目标+协变量）相互注意；通用的多变量/协变量/多序列                                                                             |
| **TabPFN-TS**    | 是                      | 是           | 把预测当**表格回归**，用 TabPFN（表格基础模型）+ 时间特征                                                                                                      |
| **TFT / DeepAR** | 是                      | 是           | 专用架构，需从头训练，见 [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)                                                                                 |
| **MOMENT**       | 多通道独立处理                | 否           | 通道独立，见 [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)                                                                           |

## 协变量融入的常用技巧

| 技巧            | 说明                                                                                         |
| ------------- | ------------------------------------------------------------------------------------------ |
| **残差回归**      | 用线性/GBDT 回归协变量解释一部分，基础模型预测残差：$y\_t=f(\\mathbf x\_t)+r\_t$，其中 $f$ 为协变量回归，$r\_t$ 由基础模型预测     |
| **协变量作为额外通道** | 把协变量当作另一个序列放入多变量输入                                                                         |
| **未来协变量拼接**   | 在预测段输入已知的未来值                                                                               |
| **静态特征嵌入**    | 嵌入后加到每个 token                                                                              |
| **微调适配器**     | 增加协变量编码器并用 LoRA 微调，见 [微调 全参数 LoRA 线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md) |
| **后处理集成**     | 基础模型零样本预测与协变量 GBDT 预测加权，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)        |

残差回归的数学形式：

$$ y\_t=\\mathbf w^{\\top}\\mathbf x\_t+r\_t,\\qquad \\hat
y\_{t+h}=\\mathbf w^{\\top}\\mathbf x\_{t+h}+\\hat r\_{t+h}\\ \\ (\\hat
r\\text{ 由基础模型预测}) $$

其中 $\\mathbf x\_t$ 是协变量向量（未来已知），$\\mathbf w$ 为回归系数，$r\_t$
为去除协变量效应后的残差序列。这一做法（"动态回归 + 时间序列误差"）等价于经典的
ARIMAX 思想，见 [ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)。

## 选型建议

| 需求                  | 推荐                                                                                                                |
| ------------------- | ----------------------------------------------------------------------------------------------------------------- |
| 只有目标序列，数据少          | 单变量基础模型零样本                                                                                                        |
| **有强协变量**（促销/价格/天气） | **支持协变量的模型**（Chronos-2、Moirai、TabPFN-TS）或 GBDT / TFT，见 [LightGBM 全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md) |
| 变量之间强耦合、需联合预测       | 多变量模型（iTransformer 类）或 Moirai                                                                                     |
| 需要极高吞吐              | 单变量/通道独立模型，批量推理                                                                                                   |
| 业务有大量历史数据           | 微调或专用模型，见 [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)                                     |

## 评估要点

1.  用 [零样本评估与基准
    GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)
    中的多变量/协变量任务比较；
2.  做**协变量消融**：去掉协变量看性能下降多少，判断它是否真的被利用；
3.  协变量**未来值**用预报而非实际，回测保持"当时可得"的信息，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
4.  缺失协变量处理（缺失率高时模型是否稳健），见
    [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)；
5.  报告对不同协变量类型的敏感性。

## 代码

``` python
import numpy as np
from sklearn.linear_model import Ridge

# 残差回归 + 基础模型：先用协变量线性解释，再用基础模型预测残差
Xc_hist, Xc_fut = covariates[:T], covariates[T:T + H]        # 未来已知协变量
reg = Ridge(alpha=1.0).fit(Xc_hist, y[:T])
resid = y[:T] - reg.predict(Xc_hist)

# resid_fc = foundation_model.predict(resid, H)               # 例如 Chronos / TimesFM
y_fc = reg.predict(Xc_fut) + resid_fc

# Chronos-2 / Moirai 风格：把 (目标, 协变量...) 以多变量形式传入，参考各模型官方 API
```

## Reference

  - [Woo et al., Unified Training of Universal Time Series Forecasting
    Transformers (Moirai, ICML 2024,
    arXiv 2402.02592)](https://arxiv.org/abs/2402.02592)
  - [Ansari et al., Chronos-2: From Univariate to Universal Forecasting
    (2025, arXiv 2510.15821)](https://arxiv.org/abs/2510.15821)
  - [Lim et al., Temporal Fusion Transformers (IJF, 2021,
    arXiv 1912.09363)](https://arxiv.org/abs/1912.09363)
  - [Hoo et al., The Tabular Foundation Model TabPFN Outperforms
    Specialized Time Series Forecasting Models Based on Simple Features
    (2025, arXiv 2501.02945)](https://arxiv.org/abs/2501.02945)
