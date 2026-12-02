-----

| Title     | LM Train DeepSpeedMegatron                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:22Z`                                |
| Updated @ | `2026-12-02T10:46:22Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/956) |

-----

# DeepSpeed 与 Megatron

**DeepSpeed**（微软）与 **Megatron-LM**（NVIDIA）是训练大模型最常用的两套框架。DeepSpeed 以
**ZeRO** 显存优化和易用性见长；Megatron 以 **3D
并行**与极致吞吐见长；两者也常**组合使用**（Megatron-DeepSpeed）。属于
[LM RoadMap](0858_LM_RoadMap.md)，并行原理见 [数据并行与 ZeRO
FSDP](0949_LM_Train_ZeROFSDP.md)、[张量并行与流水线并行](0950_LM_Train_TPPP.md)。

## 对比

| 维度   | DeepSpeed                                                                                     | Megatron-LM / Megatron-Core                                               |
| ---- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| 开发方  | Microsoft                                                                                     | NVIDIA                                                                    |
| 核心能力 | **ZeRO 1/2/3**、Offload / Infinity、1-bit Adam、MoE、推理（DeepSpeed-Inference）、RLHF（DeepSpeed-Chat） | **TP / PP / SP / CP / EP / DP**、分布式优化器、FP8（Transformer Engine）、高性能 kernel |
| 上手难度 | **低**：包装现有 PyTorch / HF 模型即可，JSON 配置                                                          | **较高**：模型需用其并行层实现或经 Megatron-Bridge / NeMo 转换                             |
| 扩展性  | 中到大规模；ZeRO-3 通信较多                                                                             | **超大规模最强**（千亿–万亿，万卡）                                                      |
| MFU  | 一般较低                                                                                          | 通常更高（38%–55%）                                                             |
| 生态   | HuggingFace Trainer / Accelerate / TRL / LLaMA-Factory 集成                                     | NeMo、NeMo-Aligner；多个公司内部框架基于它                                             |
| 适合   | 微调、中小规模预训练、显存受限                                                                               | 大规模预训练、追求吞吐                                                               |

表中三列：维度、DeepSpeed、Megatron。

## DeepSpeed

### 基本用法（HF Trainer）

``` json
// ds_zero3.json
{
  "bf16": {"enabled": true},
  "zero_optimization": {
    "stage": 3,
    "overlap_comm": true,
    "contiguous_gradients": true,
    "stage3_gather_16bit_weights_on_model_save": true,
    "offload_optimizer": {"device": "none"},
    "offload_param": {"device": "none"}
  },
  "gradient_accumulation_steps": "auto",
  "gradient_clipping": 1.0,
  "train_micro_batch_size_per_gpu": "auto",
  "train_batch_size": "auto"
}
```

``` bash
deepspeed --num_gpus 8 train.py --deepspeed ds_zero3.json ...
# 或 accelerate launch --config_file ds_config.yaml train.py
```

主要特性：

  - **ZeRO-1/2/3**：分片优化器 / 梯度 / 参数；
  - **ZeRO-Offload / ZeRO-Infinity**：卸载到 CPU / NVMe，使单机训练超大模型（吞吐低）；
  - **混合精度、梯度检查点、梯度累积**；
  - **DeepSpeed-MoE**、**Ulysses 序列并行**（长序列注意力）、**ZeRO++**（量化通信，减少跨节点流量）；
  - **DeepSpeed-Chat**：RLHF 流水线；**DeepSpeed-Inference**：张量并行推理与 kernel
    注入；
  - 工具：`zero_to_fp32.py` 把分片检查点合并为完整权重，见
    [检查点格式转换](0958_LM_Train_CheckpointConvert.md)。

## Megatron-LM

核心理念：**把模型按张量 / 流水线 / 序列 / 专家维度切分**，配合高度优化的 CUDA kernel（融合的
LayerNorm、Softmax、RoPE、SwiGLU）与分布式优化器。

典型启动（节选）：

``` bash
torchrun --nproc_per_node 8 --nnodes 16 pretrain_gpt.py \
  --tensor-model-parallel-size 8 --pipeline-model-parallel-size 4 \
  --num-layers 80 --hidden-size 8192 --num-attention-heads 64 --group-query-attention --num-query-groups 8 \
  --seq-length 4096 --max-position-embeddings 4096 --position-embedding-type rope --swiglu --normalization RMSNorm \
  --micro-batch-size 1 --global-batch-size 1024 --lr 1.5e-4 --min-lr 1.5e-5 --lr-decay-style cosine --lr-warmup-iters 2000 \
  --bf16 --use-distributed-optimizer --overlap-grad-reduce --overlap-param-gather \
  --recompute-activations --sequence-parallel --use-flash-attn \
  --data-path /data/gpt_text_document --tokenizer-type HuggingFaceTokenizer --tokenizer-model /models/llama3
```

主要特性：

  - **并行**：TP、PP（1F1B / interleaved）、SP、**Context Parallel**、**Expert
    Parallel**；
  - **分布式优化器**（类 ZeRO-1/2）；**通信重叠**；
  - **FP8 训练**（Transformer Engine）；
  - **Megatron-Core**：可组合的库形式（NeMo、其他框架调用）；
  - 数据：`IndexedDataset`（`.bin/.idx`），见
    [语料格式与存储](0927_LM_Train_CorpusFormat.md)；
  - 检查点：`torch_dist` 分布式格式，可重分片；提供 HF ↔ Megatron 权重转换脚本。

## 其他框架

| 框架                                    | 特点                                                                                 |
| ------------------------------------- | ---------------------------------------------------------------------------------- |
| **PyTorch FSDP2 / TorchTitan**        | 原生，易用，3D 并行参考实现                                                                    |
| **ColossalAI**                        | 多种并行 + 异构内存管理                                                                      |
| **NeMo / NeMo-Aligner**               | 基于 Megatron，覆盖预训练 / SFT / RLHF                                                     |
| **Hugging Face Accelerate / Trainer** | 统一接口，对接 DeepSpeed / FSDP                                                           |
| **LLaMA-Factory、Axolotl、Unsloth、TRL** | 微调工具，底层多用 DeepSpeed / FSDP，见 [LLaMA-Factory 与 Unsloth](0988_LM_FT_LLaMAFactory.md) |
| **JAX（MaxText、Levanter、T5X）+ TPU**    | GSPMD 自动并行                                                                         |
| **Fairscale、Alpa、veScale**            | 研究 / 自动并行                                                                          |

表中两列：框架、特点。

## 如何选择

``` mermaid
flowchart TD
    A["任务"] --> B{"规模?"}
    B -- "微调 / 7B-70B 预训练 / 显存受限" --> C["DeepSpeed ZeRO-2/3 或 PyTorch FSDP"]
    B -- "大规模预训练（≥70B，数百卡以上）" --> D["Megatron-Core / NeMo（或 TorchTitan）"]
    B -- "想最小改动、快速跑通" --> E["HF Trainer + Accelerate + DeepSpeed/FSDP"]
    B -- "MoE 大模型" --> F["Megatron-Core（EP）或 DeepSpeed-MoE"]
```

图中：按规模和需求分流——微调与中小规模首选 ZeRO / FSDP；大规模预训练用 Megatron 系；MoE 需要专家并行支持。

经验：

1.  **先用简单方案**（FSDP / ZeRO-2），不够再加 TP / PP；
2.  检查**框架与模型实现的数值一致性**：用同一小模型对比单卡与分布式的损失曲线；
3.  关注**版本兼容**（PyTorch / CUDA / NCCL / Transformer Engine）；
4.  把**权重转换**纳入流程（Megatron ↔ HF），避免发布时的麻烦；
5.  性能评估统一用 MFU，见 [训练吞吐 MFU](0955_LM_Train_MFU.md)。

## 常见问题

  - **DeepSpeed ZeRO-3 下 `model.save_pretrained` 保存不全**：需要
    `stage3_gather_16bit_weights_on_model_save` 或用 `zero_to_fp32`；
  - **Megatron 的 TP 度需整除头数 / KV 头数**；
  - **混合 DeepSpeed 与 FSDP 配置**会冲突，只选其一；
  - **启动参数多、报错信息晦涩**：用官方示例脚本修改；
  - **多机**：确认 SSH / hostfile / NCCL 环境变量，见 [通信 NCCL
    与拓扑](0957_LM_Train_NCCL.md)。

## Reference

  - [DeepSpeed](https://www.deepspeed.ai/) / [ZeRO
    论文](https://arxiv.org/abs/1910.02054)
  - [Megatron-LM](https://github.com/NVIDIA/Megatron-LM) /
    [Megatron-Core](https://docs.nvidia.com/megatron-core/developer-guide/latest/index.html)
  - [Using DeepSpeed and Megatron to Train Megatron-Turing
    NLG 530B](https://arxiv.org/abs/2201.11990)
  - [TorchTitan](https://github.com/pytorch/torchtitan)
