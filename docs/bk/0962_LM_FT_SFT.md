-----

| Title     | LM FT SFT                                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:15Z`                                |
| Updated @ | `2026-12-02T10:52:15Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/962) |

-----

# 指令微调 SFT 实践

\*\*监督微调（SFT, Supervised
Fine-Tuning）\*\*用"指令—回答"对继续训练基座模型，使其从"续写文本"变成"遵循指令的助手"。是对齐流程的第一步。属于
[LM RoadMap](0858_LM_RoadMap.md)，数据见
[微调数据构造](0961_LM_FT_DataConstruction.md)，总览见 [LM
FT](0410_LM_FT.md)。

## 训练目标

$$
\\mathcal{L}*{\\text{SFT}}=-\\frac{1}{|\\mathcal{A}|}\\sum*{t\\in\\mathcal{A}}\\log
p\_\\theta(y\_t\\mid y\_{\<t},x) $$

其中：$x$ 是 system + user 部分（prompt）；$y$ 是 assistant 回复；$\\mathcal{A}$ 是回复
token 的位置集合——**只在回复上算交叉熵**，prompt 部分 label 设为 $-100$（忽略）。形式与预训练相同，只是数据与
mask 不同。

## 流程

``` mermaid
flowchart LR
    A["基座模型"] --> B["应用对话模板<br/>tokenize"] --> C["构造 labels<br/>屏蔽 prompt"] --> D["打包 / 动态 padding"] --> E["训练<br/>AdamW + 余弦"] --> F["评测 + 抽检"] --> G["合并导出"]
```

图中：与预训练的区别在第 2～3 步——必须使用与推理一致的对话模板，并对 prompt 部分屏蔽 loss。

## 关键细节

1.  **对话模板**：不同模型（LLaMA-3、Qwen、ChatML）特殊 token 不同。用
    `tokenizer.apply_chat_template`，别手拼；结尾必须有 EOS /
    `<|im_end|>`，否则模型停不下来；
2.  **loss mask**：多轮对话中只对 assistant 回复算 loss（或只对最后一轮）；
3.  **序列打包（packing）**：把多条短样本拼成长序列提高吞吐，但需**样本间注意力隔离**（flash-attn varlen /
    位置重置），否则交叉污染；
4.  **训练轮数**：通常 **2–3 个 epoch**，数据少时多一些；更多轮易过拟合与遗忘；
5.  **学习率**：全参 $1\\times10^{-5}$～$2\\times10^{-5}$；LoRA
    $1\\times10^{-4}$～$2\\times10^{-4}$；预热 3%–10%，余弦衰减，见
    [学习率调度与预热](0942_LM_Train_LRSchedule.md)；
6.  **批大小**：全局 64–256 条（或 0.5M–1M token），用梯度累积达到，见
    [批大小与梯度累积](0944_LM_Train_BatchSize.md)；
7.  **精度**：BF16；
8.  **最大长度**：覆盖 95% 以上样本，超长截断要避免把答案截没；
9.  **NEFTune**（嵌入噪声）可轻微提升对话质量。

## 示例（Hugging Face TRL）

``` python
from trl import SFTTrainer, SFTConfig
from datasets import load_dataset
ds = load_dataset("json", data_files="sft.jsonl")["train"]         # 每行含 messages 字段
cfg = SFTConfig(output_dir="out", num_train_epochs=3, per_device_train_batch_size=4,
                gradient_accumulation_steps=16, learning_rate=1e-5, lr_scheduler_type="cosine",
                warmup_ratio=0.05, bf16=True, max_length=4096, packing=True,
                assistant_only_loss=True, logging_steps=10, save_strategy="epoch")
SFTTrainer(model="Qwen/Qwen2.5-7B", args=cfg, train_dataset=ds).train()
```

框架对比与更多示例见 [TRL 与 Axolotl](0989_LM_FT_TRL.md)、[LLaMA-Factory 与
Unsloth](0988_LM_FT_LLaMAFactory.md)。

## 评估与诊断

  - **训练 / 验证 loss**：验证 loss 上升而训练继续下降 = 过拟合；
  - **抽检生成**：固定一批提示，每个 checkpoint 比较输出；
  - **自动评测**：IFEval、MT-Bench、AlpacaEval、领域测试集，见
    [评测总览](1145_LM_Eval_MMLU.md)；
  - **回归检查**：通用能力（MMLU 等）是否掉得过多，见 [灾难性遗忘](0964_LM_FT_Forgetting.md)；
  - 问题排查见 [微调失败排查](0991_LM_FT_Troubleshooting.md)。

## SFT 之后

SFT 教会模型**格式与基本行为**，但对"哪个回答更好"的偏好信号弱；之后常接 [DPO](0976_LM_FT_DPO.md) 或
[RLHF](0975_LM_FT_RLHF.md) / [GRPO](0977_LM_FT_GRPO.md) 做偏好对齐。

## Reference

  - [InstructGPT](https://arxiv.org/abs/2203.02155)
  - [FLAN](https://arxiv.org/abs/2210.11416)
  - [TRL SFTTrainer](https://huggingface.co/docs/trl/sft_trainer)
  - [NEFTune](https://arxiv.org/abs/2310.05914)
