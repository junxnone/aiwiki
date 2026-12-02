-----

| Title     | LM Intro HardwareMatch                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:06:02Z`                                |
| Updated @ | `2026-12-02T13:19:28Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/866) |

-----

# 模型与硬件匹配

"这个模型我的机器能跑吗？"——回答它需要估算**显存（内存）容量**与**带宽**。本文给出一套速算方法，属于 [LM
RoadMap](0858_LM_RoadMap.md)；更细的公式见
[显存占用估算](0913_LM_Basics_MemoryEstimate.md) 与 [Deploy
Sizing](0844_LM_Deploy_Sizing.md)。

## 第一步：权重要多大

权重占用（字节）：

$$ M\_{\\text{weights}} = N\_{\\text{params}} \\times b $$

其中：$N\_{\\text{params}}$ 是参数个数；$b$ 是每个参数占用的字节数（FP16/BF16 为 2，INT8 为
1，INT4 约 0.5）。

| 精度          | 每参数字节     | 7B         | 13B      | 70B        |
| ----------- | --------- | ---------- | -------- | ---------- |
| FP16 / BF16 | 2         | 14 GB      | 26 GB    | 140 GB     |
| INT8 / FP8  | 1         | 7 GB       | 13 GB    | 70 GB      |
| INT4（Q4）    | 约 0.5–0.6 | 约 4–4.5 GB | 约 7–8 GB | 约 38–42 GB |

表中各列：精度、每参数字节、不同规模模型的权重占用。**先看权重**，再加上下面几项才是真实需求。

## 第二步：推理时的额外占用

  - **KV Cache**：随上下文长度与并发线性增长，见 [KV
    的内存占用计算](0901_LM_Basics_KVMemory.md)；
  - **激活与临时缓冲**：通常占权重的 5%–10%；
  - **框架开销**：CUDA 上下文、推理引擎预留（vLLM 默认 `gpu_memory_utilization=0.9`）。

经验：**总显存 ≈ 权重 × 1.2 + KV Cache**。

## 第三步：速度由带宽决定

解码阶段每生成一个 token 都要读一遍全部权重，所以是**访存受限**：

$$ \\text{tokens/s} \\approx \\frac{\\text{带宽
(GB/s)}}{M\_{\\text{weights}} \\text{ (GB)}} $$

其中：带宽是显存 / 内存的有效带宽；分母是每个 token 需要读取的权重量。例：RTX 4090（约 1000 GB/s）跑 INT4 的
7B（约 4 GB）理论上限约 250 tokens/s；双通道 DDR5 内存（约 80 GB/s）跑同一模型约 20 tokens/s。详见
[Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## 常见硬件的可跑规模（量化后单卡 / 单机）

| 硬件                                  | 显存 / 内存                   | 适合                                                                   |
| ----------------------------------- | ------------------------- | -------------------------------------------------------------------- |
| 8 GB 显卡（如 RTX 3060 Ti 8G）           | 8 GB                      | 7B Q4                                                                |
| 12–16 GB 显卡                         | 12–16 GB                  | 13B Q4，7B FP16                                                       |
| 24 GB 显卡（RTX 3090 / 4090）           | 24 GB                     | 30B Q4，13B INT8                                                      |
| 48 GB（A6000 / L40S）                 | 48 GB                     | 70B Q4（紧）                                                            |
| 80 GB（A100 / H100）                  | 80 GB                     | 70B INT8，34B FP16                                                    |
| 多卡张量并行                              | N × 单卡                    | 更大模型，见 [Infer Parallel](0836_LM_Infer_Parallel.md)                   |
| Apple Silicon 统一内存（M2/M3 Max/Ultra） | 32–192 GB，带宽 200–800 GB/s | 本地大模型，容量大但带宽低于旗舰 GPU                                                 |
| Intel Core Ultra / Arc              | 共享内存 / 8–16 GB 显存         | 小模型，OpenVINO，见 [Infer OpenVINOGenAI](1019_LM_Infer_OpenVINOGenAI.md) |
| 纯 CPU（64 GB 内存）                     | 64 GB，带宽 50–100 GB/s      | 7B–13B Q4，速度偏慢，见 [Infer CPU](0841_LM_Infer_CPU.md)                   |

表中三列：硬件、显存 / 内存、适合。

## 匹配流程

1.  确定模型参数量与目标精度 → 算权重；
2.  确定最大上下文与并发 → 算 KV Cache；
3.  加 20% 余量 → 需要的总显存；
4.  用带宽估算 tokens/s，看是否满足交互体验（通常 ≥ 10–15 tokens/s）；
5.  不够就：降精度（量化）、缩上下文、换小模型、多卡并行或卸载到 CPU（速度大降）。

## 其他注意

  - 计算能力：FP8 需要 Ada / Hopper 以上；INT4 加速依赖内核实现；
  - PCIe 带宽影响多卡张量并行，NVLink 更佳；
  - 训练 / 微调所需显存远大于推理，见 [微调显存估算](0987_LM_FT_MemoryEstimate.md)。

## Reference

  - [Transformer Inference
    Arithmetic](https://kipp.ly/transformer-inference-arithmetic/)
  - [LLM Inference Performance
    Engineering](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices)
