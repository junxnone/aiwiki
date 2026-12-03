-----

| Title     | ML Tasks TimeSeries Anomaly LLMZeroShot                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:13:57Z`                                 |
| Updated @ | `2026-12-03T04:13:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1305) |

-----

# LLM 零样本异常检测

大语言模型（LLM）与时序基础模型的出现，带来一个诱人的想法：**不训练、不调参，直接用预训练模型检测时序异常**。已有两条路线：①把时间序列**转成文本**，让通用
LLM（GPT-4、Llama）在提示里找异常（如 **SigLLM**、LLMTime
的衍生用法）；②用**时序基础模型**（Chronos、TimesFM、MOMENT）做零样本**预测/重构**，再以误差为异常分数。它们的卖点是**零样本、免训练、快速试验**；但在严格评估下，**效果常不如简单的统计基线**，需要谨慎看待。方法总览见
[时间序列异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md)。

## 路线一：通用 LLM + 文本化序列

**SigLLM**（Alnegheimish et al., 2024）提出两种管线：

``` mermaid
flowchart TD
    S["时间序列"] --> T["文本化 数值 缩放取整 转 字符串"]
    T --> P1["Prompter 直接提问 哪些位置异常"]
    T --> P2["Detector 让 LLM 预测下一值 以预测误差检测"]
    P1 --> O1["LLM 输出异常区间 文本"]
    P2 --> O2["预测与实际的残差 作为分数"]
    O1 --> E["评估"]
    O2 --> E
```

图中：序列先文本化，再用"提示直接找异常"（Prompter）或"让 LLM
做预测并用残差"（Detector）两条管线。结论：**Detector
路线更稳**，因为 LLM 在生成数字上比在"定位异常"上更可靠。

| 管线                | 做法                                      | 优点            | 缺点                        |
| ----------------- | --------------------------------------- | ------------- | ------------------------- |
| **Prompter**      | 把序列作为文本，提示"列出异常的时间点/区间"                 | 零样本、零代码、可附带解释 | 输出不稳定，幻觉，定位不精确，长序列受上下文限制  |
| **Detector（预测式）** | 用 LLMTime 方式让 LLM 续写序列，分布/样本给出预测，以误差为分数 | 数值上稳定，可用概率分数  | 推理慢，贵（逐 token 生成），长序列需窗口化 |

**文本化**：缩放后保留若干位有效数字，数字之间用空格分隔，避免分词器把数字合并，如 `0 . 1 2 3, 0 . 1 2 5,
...`（LLMTime 的做法）。常见"提示"要求模型输出异常索引列表，并要求明确 JSON 格式。

## 路线二：时序基础模型的零样本检测

| 做法               | 说明                                                                                                                         |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **预测误差**         | Chronos/TimesFM 对每个窗口做**一步或多步预测**，误差/负对数似然作异常分数，见 [预测类 与 对比学习类](1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive.md) |
| **分位数越界**        | 实际值落在预测区间（如 99%）之外即异常，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)                             |
| **重构误差（MOMENT）** | MOMENT 的掩码重构任务可零样本重构窗口，误差作分数，见 [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)                                     |
| **表示 + 简单检测器**   | 用基础模型嵌入 + kNN/孤立森林，见 [距离与密度方法 LOF kNN](1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity.md)                                |
| 微调               | 少量标注或正常数据微调，见 [微调 全参数 LoRA 线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)                                        |

预测式零样本检测的分数：

$$ s\_t=-\\log p\_\\theta\\bigl(x\_t\\mid
x\_{t-m:t-1}\\bigr)\\quad\\text{或}\\quad s\_t=\\frac{\\lvert x\_t-\\hat
x\_t\\rvert}{\\hat\\sigma\_t} $$

其中 $p\_\\theta$ 是预训练模型的预测分布，$\\hat x\_t,\\hat\\sigma\_t$
为预测均值与标准差；分数越大越异常。

## 评估结论（需谨慎）

| 发现                        | 说明                                                                                                 |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| **LLM Prompter 基线弱**      | 在公开基准上通常**显著低于**统计/深度基线，F1 低且不稳定                                                                   |
| **Detector 路线较好但仍弱于经典方法** | 能超越随机，但常不如 ARIMA 残差、Matrix Profile 或简单阈值                                                           |
| **成本高**                   | LLM 调用 token 多、延迟大，不适合高频、大规模监控                                                                     |
| **基础模型零样本**               | 预测式用法**有竞争力**，在部分基准上接近专用模型，但无一致优势，见 [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md) |
| **评估偏差**                  | 若用点调整（PA）指标，所有方法都会被高估，见 [点调整 PA 的陷阱与 VUS 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)      |
| **有价值之处**                 | **可解释**（自然语言描述异常）、**多模态上下文**（带日志/告警文本一起判断）、快速原型                                                    |

## 适用场景与建议

| 场景                 | 建议                                                                                                       |
| ------------------ | -------------------------------------------------------------------------------------------------------- |
| 无训练数据、需要快速原型       | 基础模型零样本预测 + 分位数越界                                                                                        |
| 规模大、延迟敏感           | 统计/轻量模型（控制图、Matrix Profile、孤立森林），见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) |
| 需要解释报警             | LLM 辅助**事后解释**：输入报警上下文（指标、日志）生成原因假设，见 [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)    |
| 多源信息（指标 + 日志 + 变更） | LLM 作为**推理/汇总层**，而不是检测器本体                                                                                |
| 高可靠场景              | LLM 输出只作辅助，不单独触发告警                                                                                       |

## 代码（Detector 路线，基础模型零样本）

``` python
import numpy as np, torch
from chronos import ChronosPipeline

pipe = ChronosPipeline.from_pretrained("amazon/chronos-t5-small", torch_dtype=torch.bfloat16)

def zero_shot_scores(x, ctx=256, H=1, num_samples=50, q=(0.005, 0.995)):
    scores = np.zeros(len(x)); flags = np.zeros(len(x), bool)
    for t in range(ctx, len(x)):
        c = torch.tensor(x[t - ctx:t], dtype=torch.float32)
        s = pipe.predict(c, prediction_length=H, num_samples=num_samples)[0, :, 0].numpy()
        lo, hi = np.quantile(s, q)
        flags[t] = (x[t] < lo) or (x[t] > hi)                 # 越界即异常
        scores[t] = abs(x[t] - np.median(s)) / (s.std() + 1e-8)
    return scores, flags

# 通用 LLM 文本化提示（示意）
def to_text(x, digits=2):
    return " ".join(f"{v:.{digits}f}".replace(".", " . ") for v in x)
prompt = f"以下为按时间排序的传感器读数，请找出异常值的位置（索引从 0 开始），只输出 JSON 列表：\n{to_text(x[:200])}"
```

## 实务建议

1.  **先做强基线**：控制图、Matrix Profile、孤立森林、PCA；LLM 方法必须与它们同台比较，见 [基准 TSB-AD
    与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)；
2.  评估一律用事件/区间级与 VUS 指标，**不要用 PA**；
3.  对 LLM 的输出做**结构化约束**与自一致性（多次采样取交集）；
4.  成本核算：每次调用的 token 与延迟，见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)；
5.  可作为"**第二意见**"或解释层：先用传统检测器出候选，再让 LLM 结合上下文判断是否值得告警；
6.  安全与隐私：不要把敏感运维数据发给外部 API，见 [OpenVINO
    部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)
    中的本地化部署思路。

## Reference

  - [Alnegheimish, He, Reimherr, Veeramachaneni, Large language models
    can be zero-shot anomaly detectors for time series? (SigLLM, 2024,
    arXiv 2405.14755)](https://arxiv.org/abs/2405.14755)
  - [Gruver et al., Large Language Models Are Zero-Shot Time Series
    Forecasters (LLMTime, NeurIPS 2023,
    arXiv 2310.07820)](https://arxiv.org/abs/2310.07820)
  - [Dong et al., Can LLMs Serve As Time Series Anomaly Detectors?
    (2024, arXiv 2408.03475)](https://arxiv.org/abs/2408.03475)
  - [Goswami et al., MOMENT (ICML 2024,
    arXiv 2402.03885)](https://arxiv.org/abs/2402.03885)
