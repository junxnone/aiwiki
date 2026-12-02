-----

| Title     | LM FT TRL                                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:52Z`                                |
| Updated @ | `2026-12-02T11:00:52Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/989) |

-----

# TRL 与 Axolotl

**TRL**（Transformer Reinforcement Learning，Hugging Face）提供
SFT、奖励模型、DPO、KTO、ORPO、GRPO、PPO 等
Trainer，适合写代码自定义训练；**Axolotl**
是配置驱动的微调框架，擅长数据格式、样本打包与多 GPU 流水线。属于
[LM RoadMap](0858_LM_RoadMap.md)，选型见 [微调框架对比](0986_LM_FT_Frameworks.md)。

## TRL

### 组件

| Trainer                      | 用途                 | 数据字段                              |
| ---------------------------- | ------------------ | --------------------------------- |
| `SFTTrainer`                 | 监督微调               | `messages` 或 `text`               |
| `RewardTrainer`              | 训练奖励模型             | `chosen` / `rejected`             |
| `DPOTrainer`                 | DPO                | `prompt` / `chosen` / `rejected`  |
| `KTOTrainer`                 | KTO                | `prompt` / `completion` / `label` |
| `ORPOTrainer`、`CPOTrainer`   | ORPO / SimPO / CPO | 偏好对                               |
| `PPOTrainer` / `RLOOTrainer` | 在线 RL              | prompt + 奖励函数 / 模型                |
| `GRPOTrainer`                | GRPO / RLVR        | prompt + 奖励函数                     |

表中三列：Trainer、用途、数据字段。

### SFT 示例

``` python
from datasets import load_dataset
from peft import LoraConfig
from trl import SFTTrainer, SFTConfig
ds = load_dataset("trl-lib/Capybara", split="train")
cfg = SFTConfig(output_dir="sft", per_device_train_batch_size=2, gradient_accumulation_steps=8,
                learning_rate=2e-4, num_train_epochs=2, bf16=True, packing=True, max_length=4096,
                gradient_checkpointing=True, logging_steps=10)
SFTTrainer(model="Qwen/Qwen2.5-7B", args=cfg, train_dataset=ds,
           peft_config=LoraConfig(r=16, lora_alpha=32, target_modules="all-linear", task_type="CAUSAL_LM")).train()
```

### GRPO 示例（规则奖励）

``` python
from trl import GRPOTrainer, GRPOConfig
def format_reward(completions, **kw):                                  # 奖励函数：返回每个回答的分数
    return [1.0 if "<answer>" in c else 0.0 for c in completions]
cfg = GRPOConfig(output_dir="grpo", num_generations=8, max_completion_length=512, learning_rate=1e-6,
                 use_vllm=True)                                        # 用 vLLM 加速采样
GRPOTrainer(model="Qwen/Qwen2.5-1.5B-Instruct", reward_funcs=[format_reward], args=cfg, train_dataset=ds).train()
```

### 特点

  - 与 Transformers / PEFT / Accelerate / DeepSpeed 无缝；
  - 命令行 `trl sft`、`trl dpo` 可免写代码；
  - 支持多模态（VLM）训练；
  - 新方法跟进快；
  - 适合研究与自定义训练循环，见 [DPO 与偏好优化](0976_LM_FT_DPO.md)、[GRPO 与
    RLVR](0977_LM_FT_GRPO.md)。

## Axolotl

### 配置驱动

``` yaml
base_model: meta-llama/Llama-3.1-8B
load_in_4bit: true
adapter: qlora
lora_r: 32
lora_alpha: 64
lora_target_linear: true
datasets:
  - path: my_data.jsonl
    type: chat_template          # alpaca / sharegpt / chat_template / completion ...
    field_messages: messages
sequence_len: 4096
sample_packing: true             # 样本打包
micro_batch_size: 2
gradient_accumulation_steps: 8
num_epochs: 3
learning_rate: 2e-4
lr_scheduler: cosine
optimizer: adamw_bnb_8bit
bf16: auto
flash_attention: true
gradient_checkpointing: true
deepspeed: deepspeed_configs/zero2.json      # 多卡
output_dir: ./out
```

``` bash
axolotl preprocess config.yml              # 预处理 / 检查数据
accelerate launch -m axolotl.cli.train config.yml
axolotl merge-lora config.yml              # 合并 LoRA
```

### 特点

  - 丰富的**数据集格式**与模板处理；
  - 样本打包、FlashAttention、多 GPU（DeepSpeed / FSDP）、序列并行；
  - 支持 SFT、DPO、KTO、ORPO、RM、GRPO（持续增加）；
  - 适合把**配置和数据进版本库**的工程化团队。

## 对比与选择

| 维度    | TRL                           | Axolotl     |
| ----- | ----------------------------- | ----------- |
| 使用方式  | Python 代码 / CLI               | YAML 配置     |
| 灵活度   | 高（可改训练循环、奖励函数）                | 中（靠配置选项）    |
| RL 能力 | **强**（GRPO / PPO / RLOO 等）    | 在跟进         |
| 数据处理  | 需自己准备格式                       | 内置多种格式转换    |
| 多卡    | Accelerate + DeepSpeed / FSDP | 同，封装更完整     |
| 适合    | 研究 / 自定义 / 强化学习               | 稳定的 SFT 流水线 |

表中三列：维度、TRL、Axolotl。二者并不互斥：很多 Axolotl 功能底层基于 TRL。

## 常见问题

  - **模板不匹配**导致输出不停或格式乱；显式设置 chat template；
  - **packing 污染**：确认使用 varlen attention / 隔离；
  - **DPO 参考模型占显存**：使用 PEFT 时可设 `ref_model=None`（共享基座）；
  - **版本兼容**：TRL / Transformers / PEFT 版本需匹配，固定依赖版本；
  - 其他排查见 [微调失败排查](0991_LM_FT_Troubleshooting.md)。

## Reference

  - [TRL](https://huggingface.co/docs/trl)
  - [Axolotl](https://github.com/axolotl-ai-cloud/axolotl)
  - [Axolotl 文档](https://docs.axolotl.ai/)
  - [Hugging Face PEFT](https://huggingface.co/docs/peft)
