-----

| Title     | LM Frontier TimeSeries                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:09:56Z`                                 |
| Updated @ | `2026-12-02T13:09:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1188) |

-----

# 时序基础模型

**时间序列**（销量、电力负荷、股价、设备传感器、医疗信号）预测传统上要**为每条序列 /
每个数据集训练单独的模型**（ARIMA、Prophet、LightGBM、DeepAR、N-BEATS、PatchTST）。**时序基础模型（Time
Series Foundation Models, TSFM）**借鉴 LLM，在**海量多领域时序数据**上预训练，实现**零样本 /
少样本预测**。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 为什么需要时序基础模型

| 痛点              | 基础模型的价值           |
| --------------- | ----------------- |
| 每个序列单独建模、调参成本高  | **一个预训练模型零样本直接用** |
| 冷启动：新品 / 新设备历史短 | 借助跨序列模式迁移         |
| 需要多领域专家         | 通用先验（季节性、趋势、突发）   |
| 模型维护负担          | 统一服务与更新           |

## 核心方法

``` mermaid
flowchart LR
    A["时间序列（连续值）"] --> B["分词 / 分块：patch、量化、缩放归一化"] --> C["Transformer / 其他骨干"] --> D["输出：下一 patch 的点预测 / 分位数 / 离散 token 分布"] --> E["自回归 / 一次性多步预测"]
```

图中：时序模型的关键是把连续数值序列转为模型可处理的 token / patch，再预测未来。

### 1\. 分词策略

| 方法              | 说明                                                          | 代表                                                                                                                                                          |
| --------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **量化为离散 token** | 对序列缩放归一后，**分桶量化为有限词表**（如 4096 个 bin），当作语言建模，用交叉熵训练；采样得到概率预测 | **Chronos（Amazon，T5 架构，词表约 4096）**、Chronos-Bolt（直接多步分位数，快 250×）                                                                                             |
| **Patch（块）嵌入**  | 连续值切成固定长度 patch（如 32 / 64），线性嵌入为 token（类似 ViT / PatchTST）   | **TimesFM（Google，decoder-only，输入 patch 32 → 输出 patch 128）**、**Moirai（Salesforce，多 patch 尺寸 + 任意变量）**、**Timer / Sundial / Time-MoE / TimeMoE、Toto（Datadog）** |
| **连续值 + 分布头**   | 输出参数化分布 / 分位数（Student-t 混合等）                                | Lag-Llama（以滞后特征为协变量）、Moirai（混合分布）、TimesFM（分位数头）                                                                                                             |
| **LLM 复用（文本化）** | 把数值序列转为文本 / 重编程输入到冻结 LLM                                    | **LLMTime（把数值当字符串让 GPT 外推）**、**Time-LLM（重编程）、GPT4TS（OFA）**——效果多不如专用 TSFM                                                                                    |

表中三列：方法、说明、代表。

### 2\. 预训练数据

  - **真实数据**：Monash Time Series Archive、LOTSA（Moirai 的 27B 观测）、能源 / 交通 /
    天气 / 零售 / 金融 / 网络指标（如 Google Trends、Wiki 页面流量）；
  - **合成数据**：**KernelSynth（高斯过程核组合）**、ARMA、季节 + 趋势组合、TSMixup /
    数据增强——对覆盖多样模式、提升零样本很关键（Chronos 用合成数据补充）；
  - 规模：从数十亿到数千亿时间点（TimesFM 约 100B；Moirai LOTSA 27B；Toto 2T）。

### 3\. 归一化与分辨率

  - \*\*实例归一化（RevIN / 缩放均值绝对值）\*\*消除量纲；
  - **多粒度与频率**：秒 / 分 / 时 / 日 / 周；频率嵌入或多 patch 尺寸；
  - **变量处理**：单变量为主；多变量（通道独立 vs 通道混合）、协变量（节假日、促销、天气）、**Moirai 的
    Any-variate attention**、**TimesFM 2.5 / Chronos-2 的协变量支持**。

## 代表模型（概览）

| 模型                                     | 机构              | 规模        | 特点                                              |
| -------------------------------------- | --------------- | --------- | ----------------------------------------------- |
| **Chronos / Chronos-Bolt / Chronos-2** | Amazon          | 20M–710M  | T5 语言模型式分词；Bolt 快；Chronos-2 支持**多变量与协变量**的上下文学习 |
| **TimesFM 1.0 / 2.0 / 2.5**            | Google Research | 200M–500M | decoder-only + patch；长上下文（16K）；协变量与分位数          |
| **Moirai / Moirai-MoE / Moirai 2.0**   | Salesforce      | 14M–311M  | 任意变量、多频率、混合分布；MoE 版专家专精                         |
| **Lag-Llama**                          | 开源社区            | 小         | LLaMA 式 + 滞后特征，概率预测                             |
| **TimeGPT-1**                          | Nixtla          | 闭源 API    | 商业服务，易用，有微调与异常检测                                |
| **Timer / Timer-XL / Sundial**         | 清华              | 数十 M–数百 M | 生成式预训练 Transformer；Sundial 用流匹配生成式预测，万亿点预训练     |
| **Time-MoE**                           | Maple728        | 最高 2.4B   | 稀疏 MoE 时序模型                                     |
| **Toto**                               | Datadog         | 151M      | 可观测性（指标 / 监控）数据专精                               |
| **TTM（Tiny Time Mixers，IBM）**          | IBM             | **1M–5M** | MLP-Mixer 式，极小、CPU 可跑、少样本微调强                    |
| **MOMENT**                             | CMU             | 385M      | 多任务：预测、分类、异常检测、插补                               |
| **TabPFN-TS / TabPFN v2**              | PriorLabs       | —         | 把表格先验网络用于时序 / 表格（小数据强）                          |
| **GIFT-Eval 榜单领先模型**                   | ——              | ——        | 随版本快速变化，需参考最新榜单                                 |

表中四列：模型、机构、规模、特点。

## 评估

### 指标

  - **点预测**：MAE、RMSE、**MASE（相对朴素预测的缩放误差，可跨序列比较）**、sMAPE、MAPE（有零值时不稳）；
  - **概率预测**：**WQL（加权分位数损失）**、**CRPS（连续排序概率得分）**、区间覆盖率与宽度、校准；

$$ \\text{MASE}=\\frac{\\frac1H\\sum\_{h=1}^{H}|y\_{T+h}-\\hat
y\_{T+h}|}{\\frac1{T-m}\\sum\_{t=m+1}^{T}|y\_t-y\_{t-m}|} $$

其中：$H$ 是预测步长；$y$ 是真实值；$\\hat y$ 是预测；$m$
是季节周期（朴素季节预测的滞后）；分母是样本内朴素季节预测误差；**MASE
\< 1 说明优于朴素基线**。

### 基准

  - **GIFT-Eval**（Salesforce：23 个数据集、多频率、多领域、短 / 中 /
    长期，**带数据泄漏控制**，统一榜单）、**Monash / M3 /
    M4 / M5（M5 零售层级）**、**ETT / Electricity / Traffic /
    Weather（长期预测经典集）**、**fev-bench / FEV（Chronos
    评测）**、**BOOM（可观测性）**、Time-Series-Library；
  - 注意**数据泄漏**：评测集可能出现在预训练语料（尤其网络时序），GIFT-Eval 专门划分，见
    [评测集污染](1153_LM_Eval_Contamination.md)；
  - **与强基线对比**：**朴素 / 季节朴素、ETS / ARIMA（StatsForecast）、LightGBM、PatchTST
    /
    DLinear、AutoGluon-TimeSeries（集成）**——许多研究发现**简单线性模型（DLinear）与统计方法（AutoARIMA
    / ETS）在不少数据集上很强**。

## 零样本表现与现实

  - 在多数通用基准上，**TSFM 零样本可匹敌或超过逐数据集训练的专用深度模型**，且推理成本低；
  - 但：**对强领域特异数据（高频金融、非常独特的工业信号、强外生驱动因素）**，微调模型或传统方法（含协变量的 GBDT）仍可能更优；
  - **金融市场**：随机游走性质强，TSFM 的"预测能力"有限，**不要期待预测股价**；
  - **长期预测**（数百步以上）仍具挑战；
  - **缩放规律**：数据多样性与规模有帮助，但模型规模增益不如 NLP 显著；小模型（TTM 1M）也很强；
  - 概率校准与异常（突变、政策冲击）鲁棒性仍需验证。

## 使用方式与工程

``` python
# Chronos / Chronos-Bolt 零样本预测（示意）
import torch, pandas as pd
from chronos import BaseChronosPipeline
pipe = BaseChronosPipeline.from_pretrained("amazon/chronos-bolt-base", device_map="cuda", torch_dtype=torch.bfloat16)
ctx = torch.tensor(df["sales"].values, dtype=torch.float32)               # 历史序列
quantiles, mean = pipe.predict_quantiles(ctx, prediction_length=28, quantile_levels=[0.1, 0.5, 0.9])
```

``` python
# TimesFM（示意）
import timesfm
tfm = timesfm.TimesFm(hparams=timesfm.TimesFmHparams(backend="gpu", per_core_batch_size=32, horizon_len=28),
                      checkpoint=timesfm.TimesFmCheckpoint(huggingface_repo_id="google/timesfm-2.0-500m-pytorch"))
point, quant = tfm.forecast([series1, series2], freq=[0, 0])               # 批量预测多条序列
```

工程要点：

1.  **基线先行**：先跑 **季节朴素 + ETS + LightGBM + AutoGluon**，再比较 TSFM；
2.  **微调**：对关键业务用自身数据**少量微调 / LoRA**（TTM、Chronos、Moirai 支持）；
3.  **协变量与层级预测**（销量 → 品类 → 总量的一致性协调）：TSFM 的原生支持有限，可后处理 MinT / 层级协调；
4.  **概率输出**用于库存 / 容量决策（分位数 → 安全库存）；
5.  **回测（Backtesting）**：滚动起点交叉验证，避免未来信息泄漏；
6.  **效率**：TSFM 推理便宜（百万序列批量预测），但需 GPU 批处理，见
    [批处理与吞吐](0997_LM_Infer_Batching.md)；
7.  **监控**：预测误差漂移、数据分布变化、异常报警，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
8.  数据质量：缺失值、异常值、时间戳对齐、节假日 / 事件特征。

## 其他任务

  - **异常检测**：MOMENT、预测残差、Anomaly Transformer；
  - **插补、分类、表征学习**：MOMENT、TimesNet、**TS2Vec / SimMTM / TF-C（自监督）**；
  - **时序问答与推理 / LLM + 时序**：**ChatTS、Time-MQA、TimeSeriesExam、Time-R1**——让
    LLM 理解并推理时序（结合文本描述、事件）；
  - **多模态时序**：文本 + 时序（新闻 / 事件驱动）、传感器 + 视频；
  - **科学 / 气象**：天气大模型（GraphCast / Pangu / FourCastNet，属于时空场预测），见 [AI for
    Science](1181_LM_Frontier_AIForScience.md)；
  - **生理信号**：ECG / EEG 基础模型（BIOT、LaBraM）。

## 典型应用

  - **零售 / 供应链**：销量与库存预测、补货；
  - **能源**：负荷 / 风光出力预测、电价；
  - **IT / 可观测性（AIOps）**：指标预测与异常检测、容量规划（**Toto**）；
  - **金融**：风险指标、现金流预测（非价格预测）；
  - **工业 / IoT**：设备预测性维护、传感器异常；
  - **医疗**：就诊量、生命体征趋势；
  - **交通 / 物流**：客流与需求预测。

## 局限与风险

| 问题                 | 说明 / 对策                                                         |
| ------------------ | --------------------------------------------------------------- |
| **泄漏与评测偏乐观**       | 预训练语料含评测序列；用 GIFT-Eval 等受控榜单与自有留出数据                             |
| **对外生因素不敏感**       | 促销 / 政策 / 天气强驱动场景需协变量模型或微调                                      |
| **过度信任**           | 零样本可能在特殊数据上失败，需**回测与基线对照**                                      |
| **长期预测与稀疏 / 间歇需求** | 间歇性需求（大量零值）需专门处理（Croston、分位数损失）                                 |
| **可解释性**           | 难以分解趋势 / 季节；业务常需要可解释，可配合分解                                      |
| **合规与决策风险**        | 用于库存 / 定价 / 信贷时的责任与审计，见 [合规与监管概览](1160_LM_Safety_Regulation.md) |

表中两列：问题、说明 / 对策。

## Reference

  - [Chronos: Learning the Language of Time
    Series](https://arxiv.org/abs/2403.07815)
  - [A decoder-only foundation model for time-series forecasting
    (TimesFM)](https://arxiv.org/abs/2310.10688)
  - [Unified Training of Universal Time Series Forecasting Transformers
    (Moirai)](https://arxiv.org/abs/2402.02592)
  - [Tiny Time Mixers (TTM)](https://arxiv.org/abs/2401.03955)
  - [GIFT-Eval: A Benchmark for General Time Series Forecasting Model
    Evaluation](https://arxiv.org/abs/2410.10393)
  - [Are Transformers Effective for Time Series Forecasting?
    (DLinear)](https://arxiv.org/abs/2205.13504)
  - [Large Language Models Are Zero-Shot Time Series Forecasters
    (LLMTime)](https://arxiv.org/abs/2310.07820)
  - [Foundation Models for Time Series Analysis: A Tutorial and
    Survey](https://arxiv.org/abs/2403.14735)
