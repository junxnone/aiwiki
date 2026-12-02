-----

| Title     | LM FT PTuning                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:59Z`                                |
| Updated @ | `2026-12-02T10:52:59Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/971) |

-----

# P-Tuning

**P-Tuning** 系列用**连续的可训练提示**取代人工提示词。v1 用一个小型提示编码器（LSTM /
MLP）生成软提示；**P-Tuning v2** 把可训练提示加到**每一层**，使其在中小模型和困难 NLU
任务上也能媲美全参微调。属于 [LM RoadMap](0858_LM_RoadMap.md)，基础对照见 [Prompt
Tuning](0970_LM_FT_PromptTuning.md)。

## P-Tuning v1

在输入中插入伪 token（虚拟提示），它们的嵌入不是直接优化，而是由**提示编码器**产生：

$$ h\_i=\\text{MLP/LSTM}\\big(e\_i\\big),\\quad i=1,\\dots,l $$

其中：$e\_i$ 是第 $i$ 个虚拟 token 的可训练基础嵌入；$h\_i$ 是编码器输出的最终软提示嵌入。编码器引入虚拟 token
之间的依赖，使训练更稳定；推理时可丢弃编码器，直接保存 $h\_i$。模板可以把虚拟 token 插在输入的任意位置（前、中、后），如
`[P1][P2] 问题 [P3] 答案`。

## P-Tuning v2

把连续提示作为**每一层的前缀**加入注意力的 K、V：

$$ K^{(\\ell)}=\[P\_K^{(\\ell)};,K^{(\\ell)}*{\\text{x}}\],\\quad
V^{(\\ell)}=\[P\_V^{(\\ell)};,V^{(\\ell)}*{\\text{x}}\] $$

其中：$\\ell$ 是层号；$P\_K^{(\\ell)},P\_V^{(\\ell)}$ 是第 $\\ell$
层可训练的前缀；$K\_{\\text{x}},V\_{\\text{x}}$ 是输入产生的键值。这等价于
**Prefix Tuning / 深度提示**——深层提示对任务有更直接的控制力。

``` mermaid
flowchart LR
    subgraph v1["P-Tuning v1"]
      A["提示编码器"] --> B["仅输入层插入虚拟 token"]
    end
    subgraph v2["P-Tuning v2"]
      C["每层都有可训练前缀 K/V"]
    end
```

图中：v1 仅作用于输入层，v2 把提示扩展到所有层，容量更大。

## 关键差别与适用

| 版本              | 提示位置      | 适用              | 特点                                            |
| --------------- | --------- | --------------- | --------------------------------------------- |
| Prompt Tuning   | 输入层       | 超大模型            | 参数最少                                          |
| P-Tuning v1     | 输入层 + 编码器 | 中大型模型，NLU       | 提示可插入任意位置                                     |
| **P-Tuning v2** | **所有层**   | 各规模模型，序列标注等困难任务 | 参数约 0.1%–3%，通用                                |
| LoRA            | 权重增量      | 通用生成与对话         | 当前主流，见 [LoRA 秩与目标层选择](0972_LM_FT_LoRARank.md) |

表中四列：版本、提示位置、适用、特点。

## 使用（PEFT）

``` python
from peft import PrefixTuningConfig, PromptEncoderConfig, get_peft_model, TaskType
# P-Tuning v1（带编码器）
cfg1 = PromptEncoderConfig(task_type=TaskType.CAUSAL_LM, num_virtual_tokens=20,
                           encoder_reparameterization_type="MLP", encoder_hidden_size=128)
# P-Tuning v2 / Prefix（每层前缀）
cfg2 = PrefixTuningConfig(task_type=TaskType.CAUSAL_LM, num_virtual_tokens=30)
model = get_peft_model(base_model, cfg2)
```

ChatGLM 早期官方微调脚本就以 P-Tuning v2 为主要方案；之后社区迁移到 LoRA。

## 局限

1.  占用序列长度（虚拟 token 或前缀位置）；
2.  前缀过长会降低有效上下文并增加 KV 显存；
3.  在对话 / 指令微调上，质量通常不如 LoRA；
4.  超参敏感（学习率、前缀长度），且不如 LoRA 易合并导出；
5.  推理引擎对前缀 / 软提示的支持不如 LoRA 普遍，见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)。

## Reference

  - [GPT Understands, Too (P-Tuning)](https://arxiv.org/abs/2103.10385)
  - [P-Tuning v2](https://arxiv.org/abs/2110.07602)
  - [Prefix-Tuning](https://arxiv.org/abs/2101.00190)
  - [PEFT 文档](https://huggingface.co/docs/peft)
