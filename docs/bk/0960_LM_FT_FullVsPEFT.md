-----

| Title     | LM FT FullVsPEFT                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:09Z`                                |
| Updated @ | `2026-12-02T10:52:09Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/960) |

-----

# 全参数微调与参数高效微调

预训练模型要适配具体任务，有两大路线：\*\*全参数微调（Full Fine-tuning,
FFT）\*\*更新所有权重；\*\*参数高效微调（PEFT）\*\*冻结大部分权重，只训练少量新增或选定的参数。属于
[LM RoadMap](0858_LM_RoadMap.md)，总览见 [LM FT](0410_LM_FT.md)。

## 两条路线

``` mermaid
flowchart LR
    B["预训练模型"] --> F["全参数微调：更新全部参数"]
    B --> P["PEFT：冻结主干，只训练少量参数"]
    P --> L["LoRA / QLoRA / DoRA：低秩增量"]
    P --> A["Adapter：插入小模块"]
    P --> T["Prompt / Prefix / P-Tuning：学习虚拟 token"]
    P --> S["选择性：BitFit、只训最后几层"]
```

图中：PEFT 又分低秩增量、适配器、软提示、选择性更新四类；LoRA 系列是目前最主流的选择。

## 对比

| 维度    | 全参数微调                                        | PEFT（以 LoRA 为例）                                            |
| ----- | -------------------------------------------- | ---------------------------------------------------------- |
| 可训练参数 | 100%                                         | 通常 0.1%–2%                                                 |
| 显存    | 权重 + 梯度 + 优化器状态，约 $16N$ 字节                   | 冻结权重只需前向，约 $2N$ + 少量；QLoRA 约 $0.5N$ + 少量                   |
| 效果上限  | 通常更高，尤其是**学习新知识、大分布偏移**                      | 多数指令 / 风格 / 任务适配接近全参；知识注入较弱                                |
| 遗忘    | 更容易灾难性遗忘，见 [灾难性遗忘](0964_LM_FT_Forgetting.md) | 遗忘更少（"学得少，忘得少"）                                            |
| 存储    | 每个任务一份完整模型                                   | 每个任务只存几十 MB 适配器，可热插拔                                       |
| 训练速度  | 慢                                            | 反向传播不需要为冻结权重计算权重梯度，略快                                      |
| 多任务服务 | 需多份模型                                        | 一个基座 + 多个适配器，见 [多 LoRA 服务](0572_LM_FT_MultiLoRAServing.md) |
| 超参    | 学习率小（$10^{-5}$ 量级）                           | 学习率大（$10^{-4}$ 量级）                                         |

表中三列：维度、全参数微调、PEFT。其中 $N$ 为参数量。

## 怎么选

1.  **显存与成本受限** → PEFT（QLoRA 可在单张 24GB 卡微调 7B–13B，见
    [微调显存估算](0987_LM_FT_MemoryEstimate.md)）；
2.  **数据少（几百到几万条）、做风格 / 格式 / 指令适配** → LoRA 足够，全参易过拟合；
3.  **数据多（百万级以上）、需要注入大量新知识 / 新语言** →
    全参数或[持续预训练](0963_LM_FT_ContinualPretrain.md)；
4.  **多租户 / 多任务共用基座** → LoRA 适配器；
5.  **追求极致效果且资源充足** → 全参数，必要时配合 ZeRO / FSDP，见 [数据并行与 ZeRO
    FSDP](0949_LM_Train_ZeROFSDP.md)。

经验结论（"LoRA Learns Less and Forgets Less"）：在代码与数学等需要大量新知识的领域，LoRA
明显弱于全参；在指令遵循类任务上差距很小。

## 折中方案

  - **LoRA 加大秩 / 覆盖全部线性层**：逼近全参效果，见 [LoRA
    秩与目标层选择](0972_LM_FT_LoRARank.md)；
  - **部分层全参**：只解冻最后若干层与输出头；
  - **GaLore / 低秩梯度投影**：全参数训练但优化器状态低秩压缩；
  - **8-bit / 分页优化器**：降低全参优化器显存；
  - **LoRA 之后再合并**：见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)。

## Reference

  - [Parameter-Efficient Fine-Tuning
    survey](https://arxiv.org/abs/2403.14608)
  - [LoRA Learns Less and Forgets
    Less](https://arxiv.org/abs/2405.09673)
  - [Hugging Face PEFT](https://huggingface.co/docs/peft)
