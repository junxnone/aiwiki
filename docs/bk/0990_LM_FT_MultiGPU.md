-----

| Title     | LM FT MultiGPU                                        |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:55Z`                                |
| Updated @ | `2026-12-02T11:00:55Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/990) |

-----

# 多卡微调 DeepSpeed

单卡放不下或太慢时，需要**多卡微调**。常用组合：**Accelerate + DeepSpeed ZeRO** 或 **PyTorch
FSDP**。本文给出配置与排错要点。属于 [LM RoadMap](0858_LM_RoadMap.md)，原理见 [数据并行与 ZeRO
FSDP](0949_LM_Train_ZeROFSDP.md)。

## 选择 ZeRO 阶段

| 阶段               | 分片内容          | 每卡显存 | 通信      | 何时选                |
| ---------------- | ------------- | ---- | ------- | ------------------ |
| **DDP**          | 无（每卡完整副本）     | 最高   | 最小      | 模型小，放得下            |
| **ZeRO-1**       | 优化器状态         | 中高   | 同 DDP   | 想省一点，几乎无代价         |
| **ZeRO-2**       | 优化器 + 梯度      | 中    | 同 DDP   | **LoRA / 7B 全参首选** |
| **ZeRO-3**       | 优化器 + 梯度 + 参数 | 最低   | 约 1.5 倍 | 模型放不下（13B+ 全参、70B） |
| **ZeRO-Offload** | 以上 + 卸载到 CPU  | 更低   | 慢       | 显存极限、可接受速度         |

表中五列：阶段、分片内容、每卡显存、通信、何时选。**LoRA 微调通常用 ZeRO-2 即可**（可训练参数少，ZeRO-3
的收益小而通信代价大）。

## 启动方式

### Accelerate + DeepSpeed

``` bash
accelerate config                      # 交互式生成 config（选择 DeepSpeed、ZeRO stage、卡数、bf16）
accelerate launch --config_file ds_zero2.yaml train.py ...
```

``` yaml
# ds_zero2.yaml
compute_environment: LOCAL_MACHINE
distributed_type: DEEPSPEED
deepspeed_config:
  zero_stage: 2
  gradient_accumulation_steps: 8
  offload_optimizer_device: none
  zero3_init_flag: false
mixed_precision: bf16
num_processes: 4
```

### DeepSpeed 配置（JSON，HF Trainer 的 `--deepspeed`）

``` json
{
  "bf16": {"enabled": true},
  "zero_optimization": {"stage": 3, "overlap_comm": true, "contiguous_gradients": true,
                        "stage3_gather_16bit_weights_on_model_save": true},
  "gradient_accumulation_steps": "auto",
  "gradient_clipping": 1.0,
  "train_micro_batch_size_per_gpu": "auto",
  "train_batch_size": "auto"
}
```

`"auto"` 会由 Trainer 的参数自动填入，避免冲突。更多配置见 [DeepSpeed 与
Megatron](0956_LM_Train_DeepSpeedMegatron.md)。

### 在 LLaMA-Factory / Axolotl 中

只需在 YAML 中指向配置：`deepspeed:
examples/deepspeed/ds_z3_config.json`（LLaMA-Factory）或 `deepspeed:
deepspeed_configs/zero3_bf16.json`（Axolotl），见 [LLaMA-Factory 与
Unsloth](0988_LM_FT_LLaMAFactory.md)。

### FSDP 替代方案

``` yaml
distributed_type: FSDP
fsdp_config:
  fsdp_sharding_strategy: FULL_SHARD            # 对应 ZeRO-3
  fsdp_auto_wrap_policy: TRANSFORMER_BASED_WRAP
  fsdp_state_dict_type: SHARDED_STATE_DICT
  fsdp_offload_params: false
```

DeepSpeed 与 FSDP 选其一，**不要同时启用**。

## 批大小与吞吐

全局批大小：

$$ B\_{\\text{global}}=b\_{\\text{micro}}\\times n\_{\\text{GPU}}\\times
g\_{\\text{acc}} $$

其中：$b\_{\\text{micro}}$ 是每卡微批；$n\_{\\text{GPU}}$ 是卡数；$g\_{\\text{acc}}$
是梯度累积步数。增加卡数时，保持 $B\_{\\text{global}}$ 不变应相应减小
$g\_{\\text{acc}}$；学习率与全局批的关系见
[批大小与梯度累积](0944_LM_Train_BatchSize.md)。

## 常见问题

1.  **ZeRO-3 + LoRA 保存的适配器为空 / 模型不全**：需要
    `stage3_gather_16bit_weights_on_model_save` 或使用
    `accelerator.get_state_dict`；
2.  **ZeRO-3 + 梯度检查点 + `use_reentrant`** 报错：设置
    `gradient_checkpointing_kwargs={"use_reentrant": False}`；
3.  **多机训练 hang**：检查 NCCL、网卡、`MASTER_ADDR/PORT`，见 [通信 NCCL
    与拓扑](0957_LM_Train_NCCL.md)；
4.  **显存仍不足**：开启 CPU offload、降低 `max_seq_len`、8 bit 优化器、减小微批；
5.  **速度慢**：ZeRO-3 通信大，尽量用 ZeRO-2；确认使用 NVLink / IB；加大微批提高利用率；
6.  **QLoRA 与 ZeRO-3 兼容**：需特定版本（bitsandbytes ≥ 0.43、accelerate 新版）；
7.  **加载大模型时 CPU 内存爆**：使用 `zero3_init_flag` / `device_map` 与低 CPU 内存加载；
8.  **loss 与单卡不一致**：核对全局批、学习率、梯度累积的平均方式。

## 调试顺序

1.  单卡小模型验证数据与损失；
2.  2 卡 DDP / ZeRO-2 验证多卡一致；
3.  再放大到目标卡数与 ZeRO-3；
4.  每步记录吞吐与 MFU，见 [训练吞吐 MFU](0955_LM_Train_MFU.md)；
5.  问题排查见 [微调失败排查](0991_LM_FT_Troubleshooting.md)。

## Reference

  - [DeepSpeed 配置文档](https://www.deepspeed.ai/docs/config-json/)
  - [Hugging Face Accelerate:
    DeepSpeed](https://huggingface.co/docs/accelerate/usage_guides/deepspeed)
  - [PyTorch FSDP](https://pytorch.org/docs/stable/fsdp.html)
  - [ZeRO](https://arxiv.org/abs/1910.02054)
