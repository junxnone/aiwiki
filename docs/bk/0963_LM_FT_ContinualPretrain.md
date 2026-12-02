-----

| Title     | LM FT ContinualPretrain                               |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:18Z`                                |
| Updated @ | `2026-12-02T10:52:18Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/963) |

-----

# 持续预训练

**持续预训练（Continual / Continued Pre-training,
CPT）**在已有基座模型上，用**大规模无标注领域语料**继续做语言建模训练，向模型**注入新知识、新语言或新领域能力**。属于
[LM RoadMap](0858_LM_RoadMap.md)，与指令微调的区别见下。

## 何时需要 CPT

``` mermaid
flowchart TD
    A["要适配领域"] --> B{"模型是否缺少领域知识 / 语言?"}
    B -- "缺（医疗、法律、代码、小语种）" --> C["持续预训练 CPT"]
    B -- "不缺，只需格式 / 行为" --> D["SFT 或 LoRA"]
    C --> E["再做 SFT 与对齐"]
```

图中：知识缺口用 CPT 补，行为与格式缺口用 SFT 补；CPT 之后一般仍需 [SFT](0962_LM_FT_SFT.md)。

| 维度 | CPT                  | SFT      |
| -- | -------------------- | -------- |
| 数据 | 大量无标注文本（数十亿 token 起） | 少量指令—回答对 |
| 目标 | 全部 token 的下一词预测      | 仅回复部分    |
| 作用 | 注入知识 / 语言            | 教行为 / 格式 |
| 成本 | 高                    | 低        |

表中三列：维度、CPT、SFT。

## 核心挑战：稳定性与遗忘

CPT 面临**学习率重启（re-warming）**带来的损失升高与**灾难性遗忘**，见
[灾难性遗忘](0964_LM_FT_Forgetting.md)。常用对策：

1.  **较小学习率**：峰值取预训练峰值的 $1/10$～$1/3$（如
    $1\\times10^{-5}$～$5\\times10^{-5}$），预热后余弦衰减；
2.  **回放（replay）**：混入 **5%–30% 原预训练分布数据**（通用网页、代码、数学），维持通用能力；
3.  **数据混合配比**：领域:通用 常见 7:3 到 5:5，见
    [数据混合与领域适配](0965_LM_FT_DomainAdaptation.md)；
4.  **模型合并**：训练后与原基座权重插值 / 合并，折中新旧能力；
5.  **监控**：同时跟踪领域验证 loss 与通用基准（MMLU、HellaSwag）。

## 流程

1.  **收集领域语料**：书籍、论文、专利、法规、代码、内部文档；
2.  **清洗去重**：同预训练，见
    [数据清洗与去重](0921_LM_Train_DataCleaning.md)、[质量过滤](0924_LM_Train_DataQuality.md)；
3.  **（可选）扩词表**：新语言 / 专业术语切分过碎时扩充，见
    [词表扩展与中文化](0968_LM_FT_VocabExtension.md)；
4.  **配比与打包**：混合回放数据，按序列长度打包，见 [数据 Tokenize
    与打包](0930_LM_Train_DataPacking.md)；
5.  **训练**：全参数（效果最好）或 LoRA + 可训练嵌入层；使用与预训练一致的框架，见 [DeepSpeed 与
    Megatron](0956_LM_Train_DeepSpeedMegatron.md)；
6.  **评测**：领域任务 + 通用任务；
7.  **SFT 与对齐**：恢复对话能力。

## 数据量参考

  - 单个新语言（如把英文模型扩到中文）：约 **10B–100B token**；
  - 专业领域（医疗 / 法律）：**1B–50B token** 即有明显增益；
  - 小于 1B token 时 CPT 收益有限，不如直接 SFT / RAG，见 [RAG
    与微调的选择](0461_LM_RAG.md)。

训练 token 数与算力估算：$C\\approx6ND$（见 [训练 FLOPs
估算](0912_LM_Basics_TrainFLOPs.md)），7B 模型 20B token 约
$8.4\\times10^{20}$ FLOPs。

## 注意事项

  - 必须使用**与基座相同的 Tokenizer**（除非扩词表并初始化新嵌入）；
  - 不要拿 Instruct 模型做 CPT（对话能力会受损），优先用 Base；
  - 数据**时间与版权**：注意知识时效与许可；
  - 评测前对领域测试集去重，防止泄漏；
  - 长文档领域（法律、论文）可同时做长度扩展，见 [长上下文微调](0967_LM_FT_LongContext.md)。

## Reference

  - [Don't Stop Pretraining](https://arxiv.org/abs/2004.10964)
  - [Simple and Scalable Strategies to Continually Pre-train
    LLMs](https://arxiv.org/abs/2403.08763)
  - [Continual Pre-training of Language
    Models](https://arxiv.org/abs/2302.03241)
