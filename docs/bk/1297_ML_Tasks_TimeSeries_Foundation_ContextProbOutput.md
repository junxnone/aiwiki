-----

| Title     | ML Tasks TimeSeries Foundation ContextProbOutput       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:07:04Z`                                 |
| Updated @ | `2026-12-04T03:51:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1297) |

-----

# 上下文长度与概率输出

> **概率预测系列**：[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)（概念）→
> [分位数回归与
> NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)（GBDT）→
> [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)（深度模型）→
> [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)（基础模型）→
> [分位数损失 覆盖率 与
> CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)（实用指标）→
> [概率预测评估
> CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)（评分规则）→
> [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)（校准）。

使用时序基础模型时有两个直接影响效果与成本的问题：**给模型多长的历史（上下文长度）**，以及**模型如何输出不确定性（概率输出）**。上下文长度关系到精度、延迟与显存；概率输出决定你得到的是点预测、分位数还是样本路径，进而影响决策（库存、容量）。两者在不同模型之间设计各异。回看窗口的通用讨论见
[回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)，输出头设计见
[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

## 上下文长度

**上下文长度**（context length）：模型输入的历史长度。基础模型预训练时有固定或最大上下文：

| 模型                | 最大上下文（约）           | 输入形式         |
| ----------------- | ------------------ | ------------ |
| Chronos（T5）       | 512 个 token（量化后的点） | 每点一个 token   |
| Chronos-Bolt      | 2048               | patch        |
| TimesFM 1.0 / 2.0 | 512 / 2048         | patch（长度 32） |
| Moirai            | 可变，数千              | patch（多种大小）  |
| MOMENT            | 512                | patch（长度 8）  |
| Lag-Llama         | 可配置（滞后特征）          | 滞后向量         |
| Toto              | 长（数千）              | patch        |

（以上为大致量级，具体以模型版本为准。）

### 更长的上下文一定更好吗

| 因素        | 说明                                                                                                                            |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **收益递减**  | 覆盖若干季节周期后，再加长提升有限；过长引入过时的、已漂移的数据                                                                                              |
| **成本**    | 注意力 $O(L^2)$，延迟与显存随 $L$ 增长；patch 化可缓解，见 [Token 化 点 token patch token 变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md) |
| **分布外风险** | 超出预训练长度的上下文，模型可能退化                                                                                                            |
| **对不同序列** | 强季节序列需要至少 1\~2 个周期；平稳/噪声序列更短即可                                                                                                |
| **漂移**    | 结构性变化后，旧数据是噪声，需**截断**到变化点之后，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)                                          |

选择流程：

``` mermaid
flowchart TD
    A["确定主要周期 如 日 周 年"] --> B["上下文 至少 1 至 2 个周期"]
    B --> C{"精度是否仍提升"}
    C -- "是 且 成本可接受" --> D["增加上下文 到 模型上限"]
    C -- "否" --> E["保持较短 降低延迟"]
    D --> F["检查漂移 必要时 截断旧数据"]
    E --> F
```

图中：先按周期确定下限，再通过回测看是否继续增益，并结合漂移截断。结论：**用回测曲线决定上下文长度**，不凭经验设最大。

做法：对同一批序列，扫描上下文长度 ${64,128,256,512,\\dots}$，在滚动起点回测上画误差曲线，见 [滚动起点回测
expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

### 序列长于上下文时

  - **截取最近**的 $L\_{\\max}$ 步（最常用）；
  - **下采样/聚合**远期数据，保留低分辨率长期信息（多尺度输入）；
  - 对超长序列分段处理，再用外部逻辑融合；
  - 季节性强时，附加"去年同期"值作为额外通道或特征。

### 序列短于上下文时

  - 模型会**补零/掩码**；一般可用，但极短（\< 10 点）时零样本也不可靠；
  - 冷启动序列借助同类序列的先验（全局模型），见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

## 概率输出

基础模型提供不同形式的概率预测：

| 输出形式            | 代表                            | 说明                                                                                                                                                |
| --------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **样本路径**（自回归采样） | Chronos（交叉熵 token → 采样）       | 可得任意分位数与多步联合分布；需多次采样，**慢**                                                                                                                        |
| **固定分位数**       | TimesFM、Chronos-Bolt、Moirai-2 | 直接输出 $\\tau\\in{0.1,\\dots,0.9}$，**快**，不能得路径                                                                                                      |
| **参数分布混合**      | Moirai                        | 输出 Student-t、负二项、对数正态、低方差正态的**混合**的参数                                                                                                             |
| **分布头 NLL**     | Lag-Llama（Student-t）          | 单一分布头                                                                                                                                             |
| **点预测**         | MOMENT（默认）                    | 需外部方法加区间                                                                                                                                          |
| **生成模型头**       | 扩散/流匹配头                       | 见 [扩散模型 TSDiff 与 DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md)、[流匹配与时间序列](1291_ML_Tasks_TimeSeries_Generative_FlowMatching.md) |

### 离散 token 的分位数

Chronos 把值缩放+量化为 token，模型输出每个位置的类别分布，采样 $M$ 条路径后，分位数取样本分位：

$$ \\hat q\_\\tau=\\text{Quantile}\_\\tau\\bigl(\\hat
y^{(1)},\\dots,\\hat y^{(M)}\\bigr),\\qquad \\hat
y^{(m)}\\sim\\text{模型自回归采样} $$

其中 $\\hat y^{(m)}$ 为第 $m$ 条采样路径的反量化值；$M$ 越大分位数越稳（通常 20\~100），但推理成本线性增加。

### 点预测如何选

| 取法               | 适用                 |
| ---------------- | ------------------ |
| 中位数（$\\tau=0.5$） | 优化 MAE / MASE      |
| 样本均值             | 优化 MSE；偏态分布下与中位数不同 |
| 特定分位             | 业务关心上/下界（P90 库存）   |

## 概率输出的校准

基础模型的区间**未必校准**（尤其分布外数据）：

1.  检查**覆盖率**与 PIT 直方图，见 [概率预测评估
    CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)；
2.  欠覆盖 → 用共形预测在最近一段校准集上放宽区间，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
3.  微调分位数头，见 [微调 全参数 LoRA
    线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)；
4.  分位数交叉要后处理排序。

## 代码

``` python
import numpy as np, torch
from chronos import ChronosPipeline

pipe = ChronosPipeline.from_pretrained("amazon/chronos-t5-small", torch_dtype=torch.bfloat16)

def forecast_with_context(history, H, ctx_len, num_samples=50):
    ctx = torch.tensor(history[-ctx_len:], dtype=torch.float32)          # 截取最近 ctx_len 步
    s = pipe.predict(ctx, prediction_length=H, num_samples=num_samples)   # (1, num_samples, H)
    return np.quantile(s[0].numpy(), [0.1, 0.5, 0.9], axis=0)

# 扫描上下文长度，在回测折上评估
for L in [64, 128, 256, 512]:
    err = backtest(lambda h, H: forecast_with_context(h, H, L)[1])        # 取中位数评估 MASE
    print(L, err)
```

## 实务建议

1.  上下文长度用**回测曲线**确定，多数业务 256\~512 已足够；
2.  概率预测需求高时优先选**直接输出分位数**的模型（快），需要路径时选采样型；
3.  先用零样本评估覆盖率，不达标用共形校准；
4.  上线评估延迟与吞吐，见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)；
5.  注意**未来已知协变量**对上下文的影响，见
    [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)。

## Reference

  - [Ansari et al., Chronos: Learning the Language of Time Series (2024,
    arXiv 2403.07815)](https://arxiv.org/abs/2403.07815)
  - [Das et al., A decoder-only foundation model for time-series
    forecasting (TimesFM, ICML 2024,
    arXiv 2310.10688)](https://arxiv.org/abs/2310.10688)
  - [Woo et al., Unified Training of Universal Time Series Forecasting
    Transformers (Moirai, ICML 2024,
    arXiv 2402.02592)](https://arxiv.org/abs/2402.02592)
  - [Rasul et al., Lag-Llama: Towards Foundation Models for
    Probabilistic Time Series Forecasting (2023,
    arXiv 2310.08278)](https://arxiv.org/abs/2310.08278)
