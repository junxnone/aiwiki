-----

| Title     | LM Train Checkpoint                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:06Z`                                |
| Updated @ | `2026-12-02T10:46:06Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/951) |

-----

# 断点续训与容错

大模型训练动辄数周到数月，上千张 GPU 同时运行，**故障是常态**：LLaMA-3-405B 在 54 天训练中遭遇 **466
次中断**（约每 3 小时一次，其中 78% 是硬件问题）。**检查点（Checkpoint）+
自动恢复**是训练能完成的前提。属于 [LM
RoadMap](0858_LM_RoadMap.md)，格式转换见
[检查点格式转换](0958_LM_Train_CheckpointConvert.md)。

## 检查点要保存什么

| 内容                       | 说明                                                                       |
| ------------------------ | ------------------------------------------------------------------------ |
| **模型参数**                 | 通常 BF16 / FP32 主权重                                                       |
| **优化器状态**                | Adam 的 $m,v$（体积约为权重的 2–4 倍），**续训必须保存**，否则相当于重置动量                         |
| **学习率调度器状态**             | 当前步数、预热 / 衰减位置                                                           |
| **随机数状态**                | 各卡 RNG（Dropout、采样），保证可复现                                                 |
| **数据加载器状态**              | 已消耗样本 / token 位置、打乱种子，避免重复或漏读，见 [语料格式与存储](0927_LM_Train_CorpusFormat.md) |
| **全局步数、已见 token 数**      | 用于对账                                                                     |
| **配置与代码版本**              | 复现性                                                                      |
| **混合精度 scaler 状态**（FP16） | 动态损失缩放系数                                                                 |

一个 70B 模型 + Adam 的完整检查点约 $16\\times70\\text{B}=1.1$
TB（混合精度），所以**保存本身就是性能问题**。

## 保存频率的权衡

设单次保存耗时 $T\_s$，平均故障间隔 $T\_f$（MTBF），保存间隔 $\\tau$。故障时平均损失约半个间隔 + 恢复时间：

$$ \\text{浪费率}\\approx\\frac{T\_s}{\\tau}+\\frac{\\tau/2+T\_r}{T\_f} $$

其中：$T\_s/\\tau$ 是保存开销占比；$(\\tau/2+T\_r)/T\_f$ 是故障造成的平均损失占比；$T\_r$
是重启与恢复时间。最优间隔（Young / Daly 公式）：

$$ \\tau^\*\\approx\\sqrt{2,T\_s,T\_f} $$

其中：$T\_s$ 越小（保存越快），可以越频繁地保存。例：$T\_s=60$ s、$T\_f=3$ h = 10800 s →
$\\tau^\*\\approx\\sqrt{2\\times60\\times10800}\\approx1138$ s（约 19
分钟）。实践中常用 **每 15–60 分钟**保存。

## 让保存更快：分片、异步、分层

| 方法                | 说明                                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| **分片保存（Sharded）** | 每个 rank 只保存自己的分片，**并行写**（FSDP / ZeRO 原生），避免汇聚到 rank 0                                                     |
| **异步检查点**         | 先快速拷贝到 CPU 内存（几秒），训练继续；后台线程写入磁盘 / 对象存储（PyTorch `dcp.async_save`、DeepSpeed、Megatron 异步保存、Nebula、CheckFreq） |
| **分层存储**          | 本地 NVMe（最快，频繁）→ 共享文件系统 / 对象存储（较少）；邻居内存冗余备份（Gemini 方案）                                                     |
| **增量 / 压缩**       | 只存变化的部分、量化优化器状态（有损，要评估）                                                                                   |
| **减少体积**          | 8-bit 优化器；仅保存 FP32 主权重 + 优化器，BF16 权重重算                                                                    |
| **并行文件系统调优**      | 条带化、大块顺序写                                                                                                 |

``` python
# PyTorch Distributed Checkpoint (DCP)：分片 + 可重分片 + 异步
import torch.distributed.checkpoint as dcp
state = {"model": model, "optim": optimizer, "step": step}      # 配合 FSDP 的 get_state_dict
fut = dcp.async_save(state, checkpoint_id=f"/ckpt/step_{step}")  # 异步写入，不阻塞训练
# 恢复（可以在不同并行度下加载）
dcp.load(state, checkpoint_id="/ckpt/step_1000")
```

## 容错体系

``` mermaid
flowchart LR
    A["监控：GPU / 网络 / 进程心跳"] --> B["故障检测：Xid 错误、ECC、NCCL 超时、节点失联"]
    B --> C["自动处置：隔离坏节点 / 用备件替换"]
    C --> D["从最近检查点重启（torchrun 弹性 / 调度器重试）"]
    D --> E["恢复校验：损失连续、数据位置正确"]
    E --> A
```

图中：持续监控硬件与通信；发现故障后隔离问题节点、用备用节点替换，从最近检查点自动重启；恢复后验证曲线连续。

关键点：

1.  **硬件健康检查**：训练前对 GPU / 网络做**烧机与带宽测试**（NCCL tests、DCGM 诊断），剔除问题节点；
2.  **NCCL 超时与卡死检测**：设置 `NCCL_TIMEOUT` /
    watchdog，避免"静默挂起"；`TORCH_NCCL_ASYNC_ERROR_HANDLING=1`；记录各
    rank 的 flight recorder 定位卡死位置；
3.  **弹性训练**：`torchrun
    --max-restarts=N`、Elastic；但变更世界大小会影响批大小与并行度，通常**保持固定规模
    + 备用节点热替换**；
4.  **静默数据损坏（SDC）**：GPU 计算悄悄出错，导致 loss spike 或模型劣化，需要校验和 / 重复计算对比；
5.  **调度器自动重提交**：Slurm `--requeue`、Kubernetes Job + Volcano / Kubeflow；
6.  **回滚策略**：loss spike 持续时回退到更早检查点并**跳过相关数据批**，见 [Loss Spike
    排查](0954_LM_Train_LossSpike.md)；
7.  **保留多个检查点**（如最近 3 个 + 每 N 步一个长期归档），防止最新检查点损坏。

## 恢复时的正确性

  - **优化器 / 调度器 / 数据位置**都要恢复；
  - **并行度变化**（节点数变了）时：用可重分片格式（DCP），并重新计算每卡的数据分片；
  - **确定性恢复**：数据加载器按（种子, 已消费样本）精确定位（MosaicML Streaming、Megatron 的
    `consumed_samples`）；
  - 验证：恢复后 **loss 应接近中断前**；对比若干步的梯度范数；
  - 保存检查点时**同步屏障**，避免部分 rank 未写完就恢复。

## 微调与小规模训练

  - Hugging Face
    Trainer：`save_steps`、`save_total_limit`、`resume_from_checkpoint=True`（会恢复优化器、调度器、RNG、步数）；
  - LoRA 微调：只需保存适配器与优化器状态，体积很小，见 [LoRA](0406_LM_FT_LoRA.md)；
  - 检查点命名包含步数与 token 数。

## 常见问题

1.  **续训损失跳高**：优化器状态没恢复 / 数据重复 / 学习率调度错位；
2.  **保存时间过长拖慢训练**：改为异步 + 分片；
3.  **磁盘写满**：设置保留策略并清理；
4.  **NFS 并发写不稳定**：使用并行文件系统或对象存储；
5.  **检查点损坏**：写临时文件后原子重命名，并记录校验和；
6.  **混用并行度恢复失败**：使用 DCP 或先转换为完整权重。

## Reference

  - [The Llama 3 Herd of
    Models（可靠性章节）](https://arxiv.org/abs/2407.21783)
  - [PyTorch Distributed
    Checkpoint](https://pytorch.org/docs/stable/distributed.checkpoint.html)
  - [CheckFreq / Gemini: Fast Failure
    Recovery](https://arxiv.org/abs/2305.19422)
  - [OPT-175B
    Logbook](https://github.com/facebookresearch/metaseq/blob/main/projects/OPT/chronicles/OPT175B_Logbook.pdf)
