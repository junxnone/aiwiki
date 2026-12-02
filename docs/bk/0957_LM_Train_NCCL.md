-----

| Title     | LM Train NCCL                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:25Z`                                |
| Updated @ | `2026-12-02T10:46:25Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/957) |

-----

# 通信 NCCL 与拓扑

分布式训练里，GPU 之间要不断交换梯度、参数、激活。通信库 **NCCL**（NVIDIA Collective Communications
Library）实现了高效的**集合通信**（AllReduce、AllGather、ReduceScatter、Broadcast、All-to-All），并根据**硬件拓扑**自动选择最优算法。通信往往是大规模训练
MFU 的头号杀手。属于 [LM RoadMap](0858_LM_RoadMap.md)，并行原理见 [数据并行与 ZeRO
FSDP](0949_LM_Train_ZeROFSDP.md)，指标见 [训练吞吐 MFU](0955_LM_Train_MFU.md)。

## 集合通信原语

| 原语                   | 作用                                   | 典型用途                       |
| -------------------- | ------------------------------------ | -------------------------- |
| **AllReduce**        | 每个 rank 贡献一份数据，**求和后所有 rank 得到相同结果** | DDP 梯度同步；TP 的层输出汇总         |
| **ReduceScatter**    | 求和后把结果**分片**到各 rank                  | FSDP / ZeRO 的梯度分片          |
| **AllGather**        | 把各 rank 的分片**拼接**到所有 rank            | FSDP / ZeRO-3 前向收集参数       |
| **Broadcast**        | 一个 rank 的数据发给所有 rank                 | 初始化权重、同步配置                 |
| **Reduce**           | 求和到一个 rank                           | 汇总指标                       |
| **All-to-All**       | 每个 rank 向每个 rank 发送不同数据              | **MoE 专家并行**、序列并行（Ulysses） |
| **Send / Recv（点对点）** | 两 rank 直接传                           | **流水线并行**的激活传递             |

表中三列：原语、作用、典型用途。恒等式：$\\text{AllReduce}=\\text{ReduceScatter}+\\text{AllGather}$。

## 算法与通信量

**环形 AllReduce（Ring）**：把数据切成 $n$ 块，沿环传递两轮（ReduceScatter + AllGather），每个
rank 的通信量：

$$ V\_{\\text{ring}}=2,\\frac{n-1}{n},S\\ \\approx\\ 2S $$

其中：$n$ 是参与的 GPU 数；$S$ 是每个 rank 的数据大小（字节）；**每卡通信量几乎与 $n$ 无关**（带宽最优），但延迟随
$n$ 线性增长（$2(n-1)$ 步）。

耗时模型（α-β）：

$$ T\\approx \\alpha\\cdot\\text{steps}+\\frac{V}{B} $$

其中：$\\alpha$ 是每步固定延迟；$V$ 是传输量；$B$ 是链路带宽。小消息受 $\\alpha$ 主导，大消息受带宽 $B$
主导。NCCL 在环（Ring）、**树（Tree）**、**NVLS（NVSwitch SHARP）**、**CollNet**
等算法中按消息大小与拓扑自动选择：跨节点多机时 **Tree** 的延迟更低（$\\log n$）。

## 带宽层级（拓扑）

| 链路                         | 带宽（量级，单向）                          | 说明                    |
| -------------------------- | ---------------------------------- | --------------------- |
| GPU 显存（HBM）                | 3–8 TB/s                           | 本地                    |
| **NVLink / NVSwitch**（节点内） | H100：450 GB/s/方向；B200：900 GB/s     | 全连接，TP 在此             |
| PCIe 5.0 x16               | 约 64 GB/s                          | 无 NVLink 的卡之间 / 到 CPU |
| **InfiniBand / RoCE**（节点间） | 单口 400 Gb/s（NDR）= 50 GB/s；每节点常 8 口 | 跨节点梯度同步               |
| 以太网（TCP）                   | 25–100 Gb/s                        | 最慢，仅小规模               |

表中三列：链路、带宽、说明。**节点内（NVLink）比节点间快约 9 倍以上**，所以并行策略要把最重的通信放在节点内，见
[张量并行与流水线并行](0950_LM_Train_TPPP.md)。

查看拓扑：

``` bash
nvidia-smi topo -m                       # GPU 间连接：NV#（NVLink 数）、PIX/PXB/PHB（PCIe）、NODE/SYS（跨 NUMA）、网卡亲和
ibstat; ibv_devinfo; ibdev2netdev        # InfiniBand 网卡状态
nvidia-smi nvlink -s                      # NVLink 状态
```

最佳实践：**GPU 与其对应的网卡在同一 PCIe 交换机 / NUMA 下**（GPUDirect RDMA，绕过 CPU 内存直接把
GPU 显存发到网卡），NCCL 自动识别，需 `nvidia-peermem` 驱动。

## 基准测试

``` bash
git clone https://github.com/NVIDIA/nccl-tests && cd nccl-tests && make MPI=1 CUDA_HOME=/usr/local/cuda
# 单机 8 卡 AllReduce，数据量从 8B 扫到 8GB
./build/all_reduce_perf -b 8 -e 8G -f 2 -g 8
# 多机：用 mpirun / srun
mpirun -np 16 --hostfile hosts ./build/all_reduce_perf -b 1G -e 8G -f 2 -g 1
```

输出的 **busbw（总线带宽）** 应接近链路理论值（NVLink 单节点 H100 约 360–480 GB/s；IB 多机接近网卡速率
× 网卡数）；明显偏低说明拓扑 / 配置 / 硬件问题。

## 常用环境变量与调优

| 变量                                                             | 作用                                      |
| -------------------------------------------------------------- | --------------------------------------- |
| `NCCL_DEBUG=INFO`（`WARN` / `TRACE`）                            | 打印拓扑、算法、通道，诊断必备                         |
| `NCCL_DEBUG_SUBSYS=INIT,NET`                                   | 只看初始化与网络                                |
| `NCCL_SOCKET_IFNAME=eth0` / `NCCL_IB_HCA=mlx5`                 | 指定通信网卡                                  |
| `NCCL_IB_DISABLE=1`                                            | 禁用 IB，改走 TCP（排错）                        |
| `NCCL_P2P_DISABLE=1` / `NCCL_SHM_DISABLE=1`                    | 禁用 P2P / 共享内存（排错）                       |
| \`NCCL\_ALGO=Ring                                              | Tree`/`NCCL\_PROTO=Simple               |
| `NCCL_NET_GDR_LEVEL`                                           | GPUDirect RDMA 使用范围                     |
| `NCCL_IB_GID_INDEX`                                            | RoCE 常需设置（如 3）                          |
| `NCCL_MIN_NCHANNELS` / `NCCL_BUFFSIZE`                         | 通道与缓冲，影响带宽                              |
| `TORCH_NCCL_ASYNC_ERROR_HANDLING=1`、`TORCH_NCCL_BLOCKING_WAIT` | 异步错误处理与超时                               |
| `NCCL_TIMEOUT` / `init_process_group(timeout=...)`             | 集合通信超时                                  |
| `TORCH_NCCL_TRACE_BUFFER_SIZE` + dump                          | **Flight recorder**：故障时导出各 rank 的集合通信历史 |

表中两列：变量、作用。

## 通信与计算重叠

最重要的优化：**让通信和计算同时进行**：

  - DDP / FSDP 的**梯度桶**：反向算出一部分梯度就立刻启动其 AllReduce / ReduceScatter；
  - FSDP **预取**下一层参数（`forward_prefetch`、`backward_prefetch`）；
  - Megatron 的 `--overlap-grad-reduce`、`--overlap-param-gather`、TP 通信与
    GEMM 分块重叠（`--tp-comm-overlap`）；
  - 流水线并行 1F1B 的计算 / 通信交错；
  - 使用多 CUDA stream。

衡量：profiler 时间线中 NCCL kernel 是否与计算 kernel 并行；**暴露的通信时间**（不被计算掩盖的部分）才是损失。

## 减少通信量

  - **ZeRO++**：量化权重 / 梯度通信（INT8/INT4）、分层分区；
  - **梯度压缩**（1-bit Adam、PowerSGD）；
  - **BF16 / FP8 通信**；
  - **HSDP**：节点内分片、节点间复制，减少跨节点流量；
  - **本地 SGD / DiLoCo**：降低同步频率（跨数据中心训练）；
  - 增大批大小 / 梯度累积减少同步次数，见 [批大小与梯度累积](0944_LM_Train_BatchSize.md)。

## 常见问题

1.  **多机速度远低于单机**：未使用 IB / GDR，回退到 TCP；检查 `NCCL_DEBUG=INFO` 里的 "NET/IB"
    与 "GDR"；
2.  **训练挂起（hang）**：各 rank 的集合通信不匹配；网络闪断；用 flight recorder 与超时定位，见
    [训练监控与排错](0952_LM_Train_Monitoring.md)；
3.  **某一节点慢**：拖慢全局（所有 rank 等最慢者），查网卡 / 光模块 / 降频；
4.  **RoCE 丢包**：需要 PFC / ECN 配置，否则 NCCL 吞吐骤降；
5.  **端口 / 防火墙**：`MASTER_PORT`、NCCL 使用的临时端口范围；
6.  **版本不匹配**：NCCL 与驱动 / CUDA / 网卡固件；
7.  **网络拓扑感知不足**：跨交换机的"轨道优化（rail-optimized）"布线可显著提升。

## Reference

  - [NCCL
    文档](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/)
  - [nccl-tests](https://github.com/NVIDIA/nccl-tests)
  - [Bringing HPC Techniques to Deep Learning (Ring
    AllReduce)](https://andrew.gibiansky.com/blog/machine-learning/baidu-allreduce/)
  - [Collective Communication Patterns for Distributed LLM
    Training](https://arxiv.org/abs/2411.13055)
