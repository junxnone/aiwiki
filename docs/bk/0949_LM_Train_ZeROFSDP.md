-----

| Title     | LM Train ZeROFSDP                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:59Z`                                |
| Updated @ | `2026-12-02T10:45:59Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/949) |

-----

# 数据并行与 ZeRO FSDP

模型大到单卡放不下，数据多到单卡训不完，就需要**分布式训练**。最基础的是**数据并行（DP）**：每张卡存一份完整模型，处理不同数据。其显存冗余问题由
**ZeRO / FSDP** 通过**分片**解决。属于 [LM RoadMap](0858_LM_RoadMap.md)，总览见
[Train Distributed](0825_LM_Train_Distributed.md)，并行的其他维度见
[张量并行与流水线并行](0950_LM_Train_TPPP.md)。

## 数据并行（DDP）

``` mermaid
flowchart LR
    D["全局批次"] --> S1["GPU 0：完整模型副本 + 数据片 1"] --> A["AllReduce 平均梯度"]
    D --> S2["GPU 1：完整模型副本 + 数据片 2"] --> A
    D --> S3["GPU N-1：完整模型副本 + 数据片 N"] --> A
    A --> U["各卡用相同梯度更新自己的副本（保持一致）"]
```

图中：每卡独立前向 / 反向，随后对梯度做 **AllReduce**（求平均），各卡再用同样的梯度更新，使副本保持一致。通信量约
$2\\Psi$（$\\Psi$ 为参数字节数）每步（环形 AllReduce）。**问题**：每张卡都保存完整的参数、梯度、优化器状态——约
$16N$ 字节（混合精度 + Adam），内存冗余，见 [显存占用估算](0913_LM_Basics_MemoryEstimate.md)。

## ZeRO：分片消除冗余

**ZeRO**（Zero Redundancy
Optimizer，DeepSpeed）把这些状态**切分到各个数据并行卡上**，而不是每卡一份：

| 阶段         | 分片内容            | 每卡显存（$N\_d$ 为 DP 度）         | 通信量                                                |
| ---------- | --------------- | --------------------------- | -------------------------------------------------- |
| 基线 DP      | 无               | $2\\Psi+2\\Psi+K\\Psi$      | $2\\Psi$（AllReduce 梯度）                             |
| **ZeRO-1** | 优化器状态           | $2\\Psi+2\\Psi+K\\Psi/N\_d$ | 同基线                                                |
| **ZeRO-2** | 优化器状态 + 梯度      | $2\\Psi+(2+K)\\Psi/N\_d$    | 同基线（ReduceScatter）                                 |
| **ZeRO-3** | 优化器状态 + 梯度 + 参数 | $(2+2+K)\\Psi/N\_d$         | 约 $3\\Psi$（前向、反向各 AllGather 参数 + ReduceScatter 梯度） |

表中四列：阶段、分片内容、每卡显存、通信量。其中 $\\Psi$ 是参数量，$K$ 是优化器状态系数（Adam 混合精度为 12：FP32
主权重 4 + 动量 4 + 方差 4）。ZeRO-3 把状态降到 $1/N\_d$，使 **7B 模型在 8 张 24GB
卡上也可训练**；代价是多约 50% 的通信。

**ZeRO-3 的执行**：每层前向前，各卡 **AllGather** 出完整参数 → 计算 → **释放**；反向同理，再对梯度做
**ReduceScatter**，各卡只更新自己负责的那一份参数分片。

## FSDP（PyTorch 原生）

**FSDP**（Fully Sharded Data Parallel）是 PyTorch 对 ZeRO-3 思想的原生实现：

``` python
import torch
from torch.distributed.fsdp import FullyShardedDataParallel as FSDP, MixedPrecision, ShardingStrategy
from torch.distributed.fsdp.wrap import transformer_auto_wrap_policy
from functools import partial

mp = MixedPrecision(param_dtype=torch.bfloat16, reduce_dtype=torch.float32, buffer_dtype=torch.bfloat16)
model = FSDP(
    model,
    sharding_strategy=ShardingStrategy.FULL_SHARD,                      # ≈ ZeRO-3；SHARD_GRAD_OP ≈ ZeRO-2；HYBRID_SHARD：节点内分片、节点间复制
    auto_wrap_policy=partial(transformer_auto_wrap_policy, transformer_layer_cls={LlamaDecoderLayer}),   # 以每个 Transformer 层为分片单元
    mixed_precision=mp, device_id=torch.cuda.current_device(),
    use_orig_params=True,
)
# 启动： torchrun --nproc_per_node=8 train.py
```

PyTorch 2.x 推出 **FSDP2**（`fully_shard`，基于
DTensor）：每个参数独立分片、更好的内存与组合性。Hugging
Face `accelerate` / `Trainer` 可通过配置文件启用 FSDP 或 DeepSpeed ZeRO，见
[DeepSpeed 与 Megatron](0956_LM_Train_DeepSpeedMegatron.md)。

## 选择与权衡

| 方案                            | 适用                  | 特点                                          |
| ----------------------------- | ------------------- | ------------------------------------------- |
| **DDP**                       | 模型能放进单卡             | 通信最少，实现最简单                                  |
| **ZeRO-1 / 2**                | 模型勉强能放下，主要省优化器 / 梯度 | 几乎无额外通信，推荐优先使用                              |
| **ZeRO-3 / FSDP FULL\_SHARD** | 模型远大于单卡显存           | 显存最省；通信增多，需要高带宽互联                           |
| **HYBRID\_SHARD（HSDP）**       | 多节点                 | 节点内 FSDP、节点间 DDP，减少跨节点通信                    |
| **ZeRO-Offload / Infinity**   | 显存极紧                | 把优化器 / 参数卸载到 CPU / NVMe，吞吐大降                |
| **+ 张量 / 流水线并行**              | 千亿级以上               | 3D 并行，见 [张量并行与流水线并行](0950_LM_Train_TPPP.md) |

表中三列：方案、适用、特点。

## 通信与性能

  - **通信 / 计算重叠**：预取下一层参数（`forward_prefetch`、`backward_prefetch`）、在反向的同时
    ReduceScatter 上一层梯度，隐藏延迟；
  - **通信带宽要求**：ZeRO-3 在节点内 NVLink 上高效，跨节点依赖 InfiniBand，见 [通信 NCCL
    与拓扑](0957_LM_Train_NCCL.md)；
  - **批大小**：更大的微批能摊薄通信，见 [批大小与梯度累积](0944_LM_Train_BatchSize.md)；
  - **激活重计算**与 ZeRO 常配合使用；
  - **参数分组 / 桶（bucket）大小**影响重叠效率；
  - 评估：看 MFU 与"通信时间占比"，见 [训练吞吐 MFU](0955_LM_Train_MFU.md)。

## 保存与加载

  - FSDP / ZeRO-3
    的检查点是分片的：`StateDictType.SHARDED_STATE_DICT`（每卡存自己的分片，快）；
  - 发布 / 推理需要**合并为完整权重**（`FULL_STATE_DICT` 或 `zero_to_fp32.py`），见
    [检查点格式转换](0958_LM_Train_CheckpointConvert.md)；
  - 恢复时可变更并行度（需要"可重分片"的检查点格式，如 DCP / torch.distributed.checkpoint）。

## 常见问题

1.  **OOM 仍然出现**：激活占主导 → 开启重计算；峰值时 AllGather 出整层参数 → 减小分片单元；
2.  **速度慢**：跨节点带宽不足、小模型用 ZeRO-3 不划算；
3.  **损失与单卡不一致**：混合精度配置、梯度裁剪（需要用 FSDP 的全局范数）；
4.  **BatchNorm / 共享参数 / 权重绑定**与分片的兼容性；
5.  **版本兼容**：FSDP API 在不同 PyTorch 版本差异较大。

## Reference

  - [ZeRO: Memory Optimizations Toward Training Trillion Parameter
    Models](https://arxiv.org/abs/1910.02054)
  - [PyTorch FSDP: Experiences on Scaling Fully Sharded Data
    Parallel](https://arxiv.org/abs/2304.11277)
  - [DeepSpeed ZeRO Tutorial](https://www.deepspeed.ai/tutorials/zero/)
  - [PyTorch FSDP
    Tutorial](https://pytorch.org/tutorials/intermediate/FSDP_tutorial.html)
