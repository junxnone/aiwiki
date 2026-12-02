-----

| Title     | LM Train Monitoring                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:09Z`                                |
| Updated @ | `2026-12-02T10:46:09Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/952) |

-----

# 训练监控与排错

大模型训练昂贵且漫长，**问题发现得越早越省钱**。完善的监控体系应覆盖：**训练指标、数值健康、系统性能、数据管线、硬件状态**，并配套告警与排错手册。属于
[LM RoadMap](0858_LM_RoadMap.md)，曲线解读见
[损失曲线解读](0947_LM_Train_LossCurve.md)。

## 监控分层

| 层         | 指标                                                            | 工具                                                   |
| --------- | ------------------------------------------------------------- | ---------------------------------------------------- |
| **训练进展**  | loss、验证 loss、学习率、已见 token、吞吐（tokens/s）、MFU                    | W\&B、TensorBoard、MLflow、Aim                          |
| **数值健康**  | 全局梯度范数、梯度 / 激活的 NaN/Inf 计数、参数范数、logits 最大值、loss scale         | 自定义钩子、日志                                             |
| **数据管线**  | 数据加载等待时间、各来源采样计数、批内长度分布、坏样本过滤数                                | 日志 + 指标                                              |
| **系统性能**  | GPU 利用率、显存、SM 活跃度、功耗 / 温度 / 频率、PCIe / NVLink / IB 流量、CPU / IO | `nvidia-smi dmon`、DCGM exporter、Prometheus + Grafana |
| **通信**    | NCCL 集合通信耗时、各 rank 到达时间差（慢卡 / straggler）                      | NCCL 日志、PyTorch profiler、flight recorder             |
| **集群与作业** | 节点健康、Xid 错误、ECC 错误、作业重启次数                                     | 调度器、DCGM、故障检测服务                                      |
| **下游评测**  | 周期性基准评测（每 N 步 / N token）                                      | lm-evaluation-harness 钩子                             |

表中三列：层、指标、工具。

## 必看的"黄金指标"

1.  **loss（训练 + 验证）**；
2.  **梯度范数**（裁剪前）：突增 → spike 预警；持续接近 0 → 没学习；
3.  **吞吐与 MFU**：突然下降说明有慢节点、数据加载瓶颈或网络问题，见 [训练吞吐
    MFU](0955_LM_Train_MFU.md)；
4.  **学习率**；
5.  **GPU 温度 / 功耗 / 降频**：热降频导致个别卡变慢，拖慢全局（木桶效应）。

## 在 PyTorch 中记录

``` python
import torch, wandb
wandb.init(project="pretrain", config=cfg)

def global_grad_norm(model):
    total = torch.norm(torch.stack([p.grad.detach().float().norm() for p in model.parameters() if p.grad is not None]))
    return total.item()

for step, batch in enumerate(loader):
    loss = model(**batch).loss; loss.backward()
    gn = torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)            # 返回裁剪前的全局范数
    opt.step(); sched.step(); opt.zero_grad(set_to_none=True)
    if step % 10 == 0:
        wandb.log({"loss": loss.item(), "grad_norm": gn.item(), "lr": sched.get_last_lr()[0],
                   "tokens": step * tokens_per_step, "tok_per_s": tps, "gpu_mem_gb": torch.cuda.max_memory_allocated() / 1e9})
    if not torch.isfinite(loss): raise RuntimeError(f"非有限 loss @ step {step}")        # 尽早失败并保留现场
```

多卡时只在 rank 0 打印，但**某些指标需要跨卡汇总**（如各卡数据等待时间的最大值）。

## 告警规则建议

| 条件                             | 动作                                                         |
| ------------------------------ | ---------------------------------------------------------- |
| loss 为 NaN / inf               | 立即停止并保存状态，通知                                               |
| 梯度范数 \> 历史 EMA 的 5–10 倍        | 告警；连续多次则自动回滚，见 [Loss Spike 排查](0954_LM_Train_LossSpike.md) |
| loss 在 N 步内无下降 / 上升            | 告警                                                         |
| 吞吐下降 \> 20% 持续 5 分钟            | 查慢节点、网络、数据                                                 |
| 任一 rank 无心跳 / NCCL 超时          | 故障处置，见 [断点续训与容错](0951_LM_Train_Checkpoint.md)              |
| GPU 温度 \> 85°C、Xid 错误、ECC 不可纠错 | 隔离节点                                                       |
| 验证 loss 或基准显著下降                | 检查数据 / 回滚                                                  |
| 磁盘剩余 \< 10%                    | 清理 / 扩容                                                    |

表中两列：条件、动作。

## 排错套路

### 1\. 先复现、再缩小

  - 能否用**小模型 / 少卡 / 单卡**复现？问题在算法还是分布式？
  - **单卡 vs 多卡**对比损失（相同种子、同全局批），验证并行实现正确；
  - 固定种子与数据顺序，二分查找出问题的步数 / 数据批。

### 2\. 数值问题

``` python
torch.autograd.set_detect_anomaly(True)                 # 定位反向中产生 NaN 的算子（慢，仅调试）
for name, p in model.named_parameters():                # 打印梯度范数 Top-N，找爆炸的层
    if p.grad is not None and not torch.isfinite(p.grad).all(): print("非有限梯度:", name)
# 为前向加钩子，检查各层输出幅值
def hook(m, i, o): 
    if not torch.isfinite(o).all(): print("NaN in", m.__class__.__name__)
```

处理：BF16、梯度裁剪、QK-Norm、降低 LR、增大 $\\epsilon$，见
[梯度裁剪与溢出](0953_LM_Train_GradClip.md)。

### 3\. 性能问题

``` bash
python -m torch.utils.bottleneck train.py
nsys profile -o prof --trace=cuda,nvtx,nccl python train.py          # 时间线：看通信、数据加载、kernel 间隙
dcgmi diag -r 3                                                      # GPU 硬件诊断
nccl-tests/build/all_reduce_perf -b 8 -e 8G -f 2 -g 8                # 通信带宽基准
```

典型根因：数据加载阻塞（`num_workers`、预取）、同步点（`.item()`、`print` 导致 CPU–GPU 同步）、慢卡 /
慢链路、小 kernel 过多、不平衡的流水线阶段、NCCL 拓扑不佳，见 [通信 NCCL
与拓扑](0957_LM_Train_NCCL.md)。

### 4\. 卡死 / 挂起（hang）

  - 设置 `NCCL_DEBUG=INFO`、`TORCH_NCCL_TRACE_BUFFER_SIZE` 使用 **flight
    recorder** 导出各 rank 最后的集合通信；
  - 常见原因：各 rank 控制流不一致（某 rank 提前退出、条件分支不同）、不同 rank 的集合通信顺序不同、网络故障、死锁；
  - `py-spy dump --pid` 查看 Python 栈；`gdb` 附加；
  - 减小问题：设置较短 `timeout` 触发报错而非无限挂起。

### 5\. 数据问题

  - 随机抽取一批解码查看内容与掩码；
  - 检查标签错位、特殊 token、padding 占比；
  - 统计各来源采样比例是否符合配置，见 [数据配比与课程学习](0922_LM_Train_DataMixing.md)；
  - 出问题的 step 对应的原始样本留档，以便复现。

## 实验管理

  - 每次运行记录：代码 commit、配置、数据版本、环境（CUDA / PyTorch / 驱动）、硬件拓扑；
  - **日志保留** + 结构化；
  - 维护**训练日记（logbook）**：记录每次干预（回滚、改 LR、换节点）与原因——OPT-175B 与 BLOOM
    的公开日志是极好的学习材料；
  - 设置**哨兵实验**：同时在小模型上跑同样数据管线，及时发现数据问题。

## Reference

  - [OPT-175B
    Logbook](https://github.com/facebookresearch/metaseq/blob/main/projects/OPT/chronicles/OPT175B_Logbook.pdf)
  - [BLOOM Training
    Chronicles](https://github.com/bigscience-workshop/bigscience/blob/master/train/tr11-176B-ml/chronicles.md)
  - [PyTorch
    Profiler](https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)
  - [NVIDIA DCGM](https://developer.nvidia.com/dcgm)
