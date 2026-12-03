-----

| Title     | ML Tasks TimeSeries Foundation FineTuning              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:06:54Z`                                 |
| Updated @ | `2026-12-03T04:06:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1295) |

-----

# 微调 全参数 LoRA 线性探测

预训练的时序基础模型在目标数据上**零样本**效果往往已不错，但当有一定量的领域数据时，**微调**能进一步提升精度、校准分布和适配协变量。微调有多种方式，成本与效果各异：**线性探测**（只训输出头）、**全参数微调**、**参数高效微调（LoRA、适配器）**。选择取决于数据量、算力、遗忘风险与部署形态。零样本评估见
[零样本评估与基准
GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)，模型见
[基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)。

## 三种方式

``` mermaid
flowchart TD
    M["预训练基础模型"] --> A["线性探测 冻结主干 只训新输出头"]
    M --> B["参数高效微调 LoRA 适配器 少量新增参数"]
    M --> C["全参数微调 所有权重更新"]
    A --> R["最省 最稳 提升有限"]
    B --> R2["折中 常用"]
    C --> R3["最强 但成本高 易过拟合与遗忘"]
```

图中：从左到右可训练参数递增，效果潜力递增，风险与成本也递增。结论：**数据少 → 线性探测/LoRA；数据多且分布差异大 → 全参数微调。**

| 方式             | 可训练参数         | 数据需求    | 算力   | 灾难性遗忘 | 典型提升  |
| -------------- | ------------- | ------- | ---- | ----- | ----- |
| **零样本**        | 0             | 0       | 推理   | 无     | 基线    |
| **线性探测**       | 仅输出头（占比 \<1%） | 少（数百样本） | 低    | 无     | 小     |
| **LoRA / 适配器** | 0.1%\~5%      | 中       | 低\~中 | 低     | 中\~大  |
| **全参数**        | 100%          | 多       | 高    | 高     | 大     |
| **从头训练**       | 100%          | 很多      | 很高   | —     | 取决于数据 |

## LoRA

**LoRA**（Low-Rank Adaptation，Hu et al., 2021）冻结原权重 $W\_0$，只学习**低秩增量**：

$$ W=W\_0+\\frac{\\alpha}{r},BA,\\qquad B\\in\\mathbb R^{d\\times r},\\
A\\in\\mathbb R^{r\\times k},\\ r\\ll\\min(d,k) $$

其中：

  - $W\_0$：冻结的预训练权重；$BA$：低秩更新（只训练 $A,B$）；
  - $r$：秩（常 4\~16），决定可训练参数量 $r(d+k)$ 远小于 $dk$；
  - $\\alpha$：缩放系数；$B$ 初始化为 0，使训练开始时 $W=W\_0$；
  - 推理时可把 $BA$ **合并**入 $W\_0$，不增加延迟；
  - 应用于注意力的 $Q,K,V,O$ 投影或 FFN。

LLM 的 LoRA 细节见
[LoRA](0406_LM_FT_LoRA.md)，时序基础模型（Chronos、TimesFM、Moirai、MOMENT）同样适用。

## 如何选择

| 数据情况               | 推荐                                                                                      |
| ------------------ | --------------------------------------------------------------------------------------- |
| 目标序列很少（\< 数千点）或无历史 | **零样本**                                                                                 |
| 数百\~数千样本窗口         | 线性探测 / 小秩 LoRA                                                                          |
| 数万以上样本，域差异大        | LoRA（较大秩）或全参数微调（小学习率）                                                                   |
| 需要新增协变量 / 多变量支持    | 在输入端加适配层（协变量编码器）+ LoRA，见 [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md) |
| 需要概率输出校准           | 微调分位数/分布头，或用共形校准，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)       |
| 多个业务线共享主干          | 每个业务线一份 LoRA 适配器，主干共享                                                                   |

## 微调流程与要点

1.  **数据划分**：按时间切分训练/验证/测试，验证用于早停，测试只用一次，见
    [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)；
2.  **学习率**：全参数用很小的学习率（$10^{-5}\\sim10^{-4}$），LoRA
    可稍大（$10^{-4}\\sim10^{-3}$），见
    [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md)；
3.  **上下文长度**：与预训练对齐或不超过模型支持的最大长度，见
    [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)；
4.  **归一化**：沿用模型自带的缩放（Chronos 的均值缩放、TimesFM 的 patch 归一化），不要自己再做不一致的归一化；
5.  **损失**：与模型输出头一致（分位数/NLL/交叉熵）；
6.  **防过拟合**：早停、权重衰减、数据增强，见
    [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)、[合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)；
7.  **对比基线**：微调后的基础模型必须与**同数据上训练的专用模型**（PatchTST、LightGBM）与零样本对比；
8.  **灾难性遗忘检查**：在通用留出集上确认没有严重退化（多域服务时尤其重要）。

## 代码

``` python
# LoRA 微调 Chronos（T5 骨架）示意
import torch
from peft import LoraConfig, get_peft_model
from chronos import ChronosPipeline

pipe = ChronosPipeline.from_pretrained("amazon/chronos-t5-small")
model = pipe.model.model                                    # 底层 T5
cfg = LoraConfig(r=8, lora_alpha=16, target_modules=["q", "v"], lora_dropout=0.05)
model = get_peft_model(model, cfg)
model.print_trainable_parameters()                          # 通常 <1% 可训练

opt = torch.optim.AdamW([p for p in model.parameters() if p.requires_grad], lr=1e-4)
# 对 (context, target) 窗口，按 Chronos 的 token 化，用交叉熵训练若干 epoch，验证集早停

# 线性探测：冻结主干，只训练输出头
for p in backbone.parameters(): p.requires_grad = False
head = torch.nn.Linear(d_model, horizon)
```

## 评估对比表（建议的实验设计）

| 设置               | 说明                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------ |
| 零样本              | 下限                                                                                         |
| 线性探测             | 仅头                                                                                         |
| LoRA（$r=4/8/16$） | 找到性价比点                                                                                     |
| 全参数              | 上限，注意过拟合                                                                                   |
| 专用小模型从头训练        | 对照（PatchTST、DLinear、LightGBM），见 [LightGBM 全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md) |
| 数据量曲线            | 10%/30%/100% 训练数据，看各方式的数据效率                                                                |

通常的结论：**数据很少时零样本/线性探测最稳；数据增多时微调优势拉大；数据极多时专用模型可能追平。**

## 实务建议

1.  默认顺序：**零样本 → 线性探测/LoRA → 全参数**，逐级升级，每级用回测验证收益，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
2.  LoRA 适配器体积小，便于多业务分发与回滚；
3.  记录预训练模型版本与许可证，见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)；
4.  上线后监控漂移并定期重新微调，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## Reference

  - [Hu et al., LoRA: Low-Rank Adaptation of Large Language Models
    (ICLR 2022, arXiv 2106.09685)](https://arxiv.org/abs/2106.09685)
  - [Ansari et al., Chronos: Learning the Language of Time Series (2024,
    arXiv 2403.07815)](https://arxiv.org/abs/2403.07815)
  - [Goswami et al., MOMENT: A Family of Open Time-series Foundation
    Models (ICML 2024,
    arXiv 2402.03885)](https://arxiv.org/abs/2402.03885)
  - [Das et al., A decoder-only foundation model for time-series
    forecasting (TimesFM, ICML 2024,
    arXiv 2310.10688)](https://arxiv.org/abs/2310.10688)
  - [Hugging Face PEFT](https://huggingface.co/docs/peft)
