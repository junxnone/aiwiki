-----

| Title     | LM FT PromptTuning                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:56Z`                                |
| Updated @ | `2026-12-02T10:52:56Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/970) |

-----

# Prompt Tuning

**Prompt Tuning**（Lester et al., 2021）是一种最简单的
PEFT：**冻结整个模型**，只在输入嵌入前拼接一小段**可训练的"软提示"向量**，通过梯度下降学习它们。属于
[LM RoadMap](0858_LM_RoadMap.md)，对比见
[全参数微调与参数高效微调](0960_LM_FT_FullVsPEFT.md)，类似方法见
[P-Tuning](0971_LM_FT_PTuning.md)。

## 原理

输入 token 嵌入序列为 $X\\in\\mathbb{R}^{n\\times d}$。Prompt Tuning 在前面拼接
$P\\in\\mathbb{R}^{l\\times d}$：

$$ \\tilde{X}=\[P;X\]\\in\\mathbb{R}^{(l+n)\\times d} $$

其中：$d$ 是嵌入维度；$l$ 是软提示长度（常取 20–100）；$P$ 是**唯一可训练的参数**，共 $l\\times d$
个（例：$l=50,,d=4096$ 约 20 万参数）。训练时只对 $P$ 反向传播。

``` mermaid
flowchart LR
    P["软提示 P（l×d，可训练）"] --> C["拼接"]
    X["输入 token 嵌入（冻结）"] --> C
    C --> M["冻结的 Transformer"] --> O["输出"]
```

图中：只有软提示可训练；它不对应任何真实词，是连续空间里学出来的"最佳提示"。

## 特点

  - **参数极少**：每任务仅存 $l\\times d$；
  - **多任务服务**：同一批次中不同样本可用不同软提示，共享一个冻结基座；
  - **规模效应**：模型越大，Prompt Tuning 越接近全参微调（\> 10B 时差距很小；小模型上明显较弱）；
  - **初始化**：用真实词的嵌入初始化（如类别标签词）比随机初始化更好；
  - **可解释性差**：软提示向量不是人类可读文本。

## 与相关方法对比

| 方法                | 可训练位置         | 参数量 | 特点                                                     |
| ----------------- | ------------- | --- | ------------------------------------------------------ |
| **Prompt Tuning** | 仅输入层          | 最少  | 简单，依赖模型规模                                              |
| **Prefix Tuning** | **每层** K/V 前缀 | 较少  | 更强，需重参数化（MLP）稳定训练                                      |
| **P-Tuning v2**   | 每层深度提示        | 较少  | 兼顾小模型与 NLU，见 [P-Tuning](0971_LM_FT_PTuning.md)         |
| **LoRA**          | 权重低秩增量        | 少   | 不增加序列长度，推理可合并，见 [LoRA 秩与目标层选择](0972_LM_FT_LoRARank.md) |
| **Adapter**       | 层间小模块         | 少   | 推理有额外延迟                                                |

表中四列：方法、可训练位置、参数量、特点。

## 使用示例（PEFT 库）

``` python
from peft import PromptTuningConfig, PromptTuningInit, get_peft_model, TaskType
cfg = PromptTuningConfig(task_type=TaskType.CAUSAL_LM, num_virtual_tokens=30,
                         prompt_tuning_init=PromptTuningInit.TEXT,
                         prompt_tuning_init_text="Classify the sentiment of the review:",
                         tokenizer_name_or_path="Qwen/Qwen2.5-7B")
model = get_peft_model(base_model, cfg)
model.print_trainable_parameters()          # trainable params 约 0.0x%
```

## 局限与现状

1.  **占用上下文长度**：软提示 token 占用 $l$ 个位置，减少可用输入；
2.  **训练较不稳定**：对学习率敏感（常用 0.1–0.3 这样很大的值）、收敛慢；
3.  **小模型表现差**；
4.  在实际大模型微调中，**LoRA / QLoRA 已成为主流**，Prompt Tuning 多用于超大模型的轻量任务适配或研究；
5.  与"硬提示"（人工写的提示词）相比，软提示不可移植到其他模型，见 [LM
    Prompt](1063_LM_Prompt_Basics.md)。

## Reference

  - [The Power of Scale for Parameter-Efficient Prompt
    Tuning](https://arxiv.org/abs/2104.08691)
  - [Prefix-Tuning](https://arxiv.org/abs/2101.00190)
  - [PEFT: Prompt
    tuning](https://huggingface.co/docs/peft/conceptual_guides/prompting)
