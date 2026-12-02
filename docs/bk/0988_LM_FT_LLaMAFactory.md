-----

| Title     | LM FT LLaMAFactory                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:48Z`                                |
| Updated @ | `2026-12-02T11:00:48Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/988) |

-----

# LLaMA-Factory 与 Unsloth

**LLaMA-Factory** 是配置驱动、带 WebUI 的一站式微调框架；**Unsloth** 是以自定义 kernel
加速的单卡微调库。两者都能用很少的代码完成 LoRA / QLoRA 微调。属于 [LM
RoadMap](0858_LM_RoadMap.md)，选型见 [微调框架对比](0986_LM_FT_Frameworks.md)。

## LLaMA-Factory

### 安装与启动

``` bash
git clone https://github.com/hiyouga/LLaMA-Factory.git && cd LLaMA-Factory
pip install -e ".[torch,metrics]"
llamafactory-cli webui                              # 打开浏览器 UI，在界面中选择模型 / 数据 / 参数
llamafactory-cli train examples/train_lora/llama3_lora_sft.yaml        # 或用配置文件训练
```

### 配置示例（SFT + LoRA）

``` yaml
### model
model_name_or_path: Qwen/Qwen2.5-7B-Instruct
### method
stage: sft                      # sft / dpo / kto / ppo / rm / pt
do_train: true
finetuning_type: lora           # lora / full / freeze
lora_rank: 16
lora_target: all
### dataset
dataset: my_data                # 在 data/dataset_info.json 中注册
template: qwen
cutoff_len: 4096
packing: true
### train
per_device_train_batch_size: 2
gradient_accumulation_steps: 16
learning_rate: 1.0e-4
num_train_epochs: 3
lr_scheduler_type: cosine
warmup_ratio: 0.05
bf16: true
output_dir: saves/qwen7b-lora
### eval
val_size: 0.05
eval_strategy: steps
```

### 数据注册

`data/dataset_info.json` 中添加：

``` json
"my_data": {"file_name": "my_data.json", "formatting": "sharegpt",
            "columns": {"messages": "conversations"}}
```

支持 alpaca / sharegpt 两种格式及偏好数据（`ranking: true`）。

### 常用能力

  - **阶段**：预训练（`pt`）、SFT、奖励模型（`rm`）、PPO、DPO、KTO、ORPO、SimPO；
  - **方法**：全参、冻结、LoRA、DoRA、LoRA+、GaLore、**QLoRA（2/3/4/5/6/8 bit）**；
  - **加速**：FlashAttention-2、Unsloth、Liger Kernel、DeepSpeed ZeRO、FSDP；
  - **多模态**：LLaVA、Qwen-VL 等；
  - **导出**：`llamafactory-cli export` 合并 LoRA；`llamafactory-cli api` 起
    OpenAI 兼容服务，见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)；
  - **评测**：内置 MMLU、C-Eval 与对话评测。

## Unsloth

特点：用手写 Triton kernel 重写注意力 / RoPE / 交叉熵 / LoRA 反传，**精度无损**，常见宣称 **约 2
倍速度、省 50%–70% 显存**，使消费级 GPU（如 24GB）能微调较大模型、更长上下文。

``` python
from unsloth import FastLanguageModel
model, tok = FastLanguageModel.from_pretrained("unsloth/Qwen2.5-7B-Instruct", max_seq_length=4096,
                                               load_in_4bit=True)                 # QLoRA
model = FastLanguageModel.get_peft_model(model, r=16, lora_alpha=16,
          target_modules=["q_proj","k_proj","v_proj","o_proj","gate_proj","up_proj","down_proj"],
          use_gradient_checkpointing="unsloth")
# 之后用 TRL 的 SFTTrainer / GRPOTrainer 训练
model.save_pretrained_merged("merged", tok, save_method="merged_16bit")            # 合并导出
model.save_pretrained_gguf("gguf", tok, quantization_method="q4_k_m")              # 直接导出 GGUF
```

要点：

  - 与 TRL 紧密集成，支持 SFT、DPO、**GRPO**（低显存强化学习）；
  - 一键导出合并权重、**GGUF**（llama.cpp / Ollama，见
    [llama.cpp](1018_LM_Infer_LlamaCpp.md)）与 vLLM 格式；
  - 免费开源版**主要面向单 GPU**，多 GPU 能力有限；
  - 提供大量 Colab Notebook，入门成本低。

## 对比

| 维度  | LLaMA-Factory          | Unsloth              |
| --- | ---------------------- | -------------------- |
| 形态  | CLI + WebUI + YAML     | Python 库（+ Notebook） |
| 多卡  | 支持（DeepSpeed / FSDP）   | 免费版以单卡为主             |
| 灵活性 | 配置驱动，改动靠配置             | 代码灵活，可结合任何 TRL 流程    |
| 加速  | 可选择性集成 Unsloth / Liger | 核心卖点                 |
| 适合  | 零代码、快速实验、多种方法对比        | 单卡极致省显存、Colab        |

表中三列：维度、LLaMA-Factory、Unsloth。二者可以结合：LLaMA-Factory 里设置 `use_unsloth:
true`。

## 使用建议

1.  先用小数据 + 1 个 epoch 跑通，检查**模板**是否与推理一致；
2.  监控 loss 与验证集，见 [指令微调 SFT 实践](0962_LM_FT_SFT.md)；
3.  微调后用 `chat` / `api` 子命令快速验证效果；
4.  遇到 OOM / 不收敛，见 [微调失败排查](0991_LM_FT_Troubleshooting.md)；
5.  记录 YAML 与数据版本，便于复现。

## Reference

  - [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)
  - [LlamaFactory 论文](https://arxiv.org/abs/2403.13372)
  - [Unsloth](https://github.com/unslothai/unsloth)
  - [Unsloth 文档](https://docs.unsloth.ai/)
