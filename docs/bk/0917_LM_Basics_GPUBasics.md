-----

| Title     | LM Basics GPUBasics                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:27:03Z`                                |
| Updated @ | `2026-12-02T10:27:03Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/917) |

-----

# GPU 显存与算力基础

大模型的训练与推理几乎都跑在 GPU 上。理解 GPU 的**算力、显存容量、显存带宽、互联**这四个指标，才能判断瓶颈在哪、该选什么卡。属于
[LM RoadMap](0858_LM_RoadMap.md)，进阶见 [CUDA 与 GPU
架构入门](0918_LM_Basics_CUDA.md)、[Tensor Core
与算力单位](0919_LM_Basics_TensorCore.md)、[HBM 带宽与
Roofline](0920_LM_Basics_Roofline.md)。

## 四个核心指标

| 指标                    | 含义                                         | 影响                  |
| --------------------- | ------------------------------------------ | ------------------- |
| **算力**（TFLOPS）        | 每秒浮点运算次数，分精度（FP32/BF16/FP8…）               | 训练速度、Prefill 速度     |
| **显存容量**（GB）          | 能放下权重、KV Cache、激活的总量                       | 能否装下模型、并发数          |
| **显存带宽**（GB/s 或 TB/s） | 每秒能从显存读写的数据量                               | **Decode 速度**（访存受限） |
| **互联带宽**              | GPU 之间 / 到 CPU 的带宽（NVLink、PCIe、InfiniBand） | 多卡训练与张量并行效率         |

表中三列：指标、含义、影响。

## 常见数据中心 GPU（稠密算力约值）

| GPU                  | 显存                     | 带宽              | BF16 算力                   | 互联              |
| -------------------- | ---------------------- | --------------- | ------------------------- | --------------- |
| V100                 | 16/32 GB HBM2          | 900 GB/s        | 无 BF16（FP16 约 125 TFLOPS） | NVLink 300 GB/s |
| A100                 | 40/80 GB HBM2e         | 1.6–2.0 TB/s    | 312 TFLOPS                | NVLink 600 GB/s |
| H100 SXM             | 80 GB HBM3             | 3.35 TB/s       | 约 990 TFLOPS（FP8 约 1980）  | NVLink 900 GB/s |
| H200                 | 141 GB HBM3e           | 4.8 TB/s        | 同 H100                    | NVLink 900 GB/s |
| B200                 | 约 180–192 GB HBM3e     | 约 8 TB/s        | 约 2250 TFLOPS             | NVLink 1.8 TB/s |
| L40S / RTX 4090（消费级） | 48 GB / 24 GB GDDR6(X) | 864 / 1008 GB/s | 约 360 / 165 TFLOPS        | PCIe            |
| AMD MI300X           | 192 GB HBM3            | 5.3 TB/s        | 约 1300 TFLOPS             | Infinity Fabric |

表中五列：GPU、显存、带宽、BF16 算力、互联；数值为官方规格的量级，以厂商资料为准。

## 显存里放什么

``` mermaid
flowchart TB
    subgraph VRAM[GPU 显存]
      W["模型权重"]
      K["KV Cache（推理）"]
      A["激活（训练 / Prefill）"]
      O["梯度与优化器状态（训练）"]
      B["CUDA 上下文 / 临时缓冲 / 碎片"]
    end
```

图中：推理主要是权重 + KV Cache；训练还要梯度、优化器状态与激活，占用约为权重的 8 倍以上，估算见
[显存占用估算](0913_LM_Basics_MemoryEstimate.md)。

## 存储层次与速度

| 层级                  | 容量         | 带宽（量级）      | 说明                        |
| ------------------- | ---------- | ----------- | ------------------------- |
| 寄存器 / 共享内存（SRAM，片上） | 每 SM 数百 KB | 数十 TB/s     | 最快，FlashAttention 把数据留在这里 |
| L2 缓存               | 数十 MB      | 数 TB/s      |                           |
| HBM 显存              | 数十–百余 GB   | 2–8 TB/s    | 权重、KV Cache 所在            |
| 主机内存（DDR）           | 数百 GB–TB   | 50–100 GB/s | 通过 PCIe 访问更慢              |
| NVMe SSD            | TB 级       | 数 GB/s      | 模型加载、KV 卸载                |

表中四列：层级、容量、带宽、说明。**数据越靠近计算单元越快越小**，高效算子的目标就是减少对 HBM 的读写。

## 训练与推理分别看什么

  - **训练 / Prefill**：大矩阵乘，**算力受限**（看 TFLOPS 与 MFU），见 [训练吞吐
    MFU](0944_LM_Train_MFU.md)；
  - **Decode**：每个 token 只做小批矩阵向量乘，**带宽受限**：

$$ \\text{tokens/s}\\lesssim
\\frac{\\text{显存带宽}}{\\text{权重字节数}+\\text{KV 字节数}} $$

其中：分母是每生成一个 token 必须读取的数据量；所以**更高带宽（H200）或更低精度（量化）直接提升 Decode 速度**，见
[模型与硬件匹配](0866_LM_Intro_HardwareMatch.md)；

  - **多卡**：张量并行每层都要 AllReduce，需要 NVLink 级带宽；跨机训练依赖 InfiniBand / RoCE，见
    [通信 NCCL 与拓扑](0946_LM_Train_NCCL.md)。

## 查看与监控

``` bash
nvidia-smi                                     # 型号、显存占用、利用率、功耗、温度
nvidia-smi --query-gpu=name,memory.total,memory.used,utilization.gpu --format=csv
nvidia-smi topo -m                             # 多卡拓扑：NV#（NVLink）、PHB/PIX（PCIe）
nvidia-smi dmon -s pucm                        # 持续监控
watch -n1 nvidia-smi
python -c "import torch;p=torch.cuda.get_device_properties(0);print(p.name,p.total_memory/1e9,'GB',p.multi_processor_count,'SM')"
```

`utilization.gpu` 高不代表高效（只表示有 kernel 在跑），要看 MFU 与带宽利用，见 [GPU
利用率分析](0987_LM_Infer_GPUUtilization.md)。

## 选卡的经验

| 目标       | 优先考虑                                                          |
| -------- | ------------------------------------------------------------- |
| 本地推理小模型  | 显存容量（24 GB 4090 / 48 GB）与带宽                                   |
| 高并发线上推理  | 显存容量 + 带宽（H200 / MI300X 优势），FP8 支持                            |
| 训练 / 微调  | 算力 + 互联 + 显存；多卡 NVLink                                        |
| 性价比 / 研究 | 消费级卡 + QLoRA；云上按需租用，见 [GPU 云服务选择](1033_LM_Deploy_CloudGPU.md) |
| 非 NVIDIA | Intel Gaudi / Arc、AMD ROCm、国产 NPU（需要软件栈适配）                    |

表中两列：目标、优先考虑。

## 常见坑

1.  **显存够但还是 OOM**：碎片化、激活峰值、KV Cache 随并发增长；
2.  **卡很强但速度上不去**：数据加载 / CPU 预处理瓶颈、小 batch、通信等待；
3.  **FP8 / BF16 支持**取决于架构（Ampere 起有 BF16，Hopper / Ada 起有 FP8）；
4.  消费级卡**禁用 / 阉割**部分特性（NVLink、FP16 累加速度、ECC）；
5.  电源与散热：长期满载注意功耗墙与降频。

## Reference

  - [NVIDIA H100 Tensor Core GPU
    Architecture](https://resources.nvidia.com/en-us-tensor-core)
  - [Making Deep Learning Go Brrrr From First
    Principles](https://horace.io/brrr_intro.html)
  - [Which GPU(s) to Get for Deep Learning - Tim
    Dettmers](https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning/)
