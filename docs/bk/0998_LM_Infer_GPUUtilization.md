-----

| Title     | LM Infer GPUUtilization                               |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:08:34Z`                                |
| Updated @ | `2026-12-02T11:08:34Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/998) |

-----

# GPU 利用率分析

`nvidia-smi` 里 "GPU-Util 100%" 并不意味着 GPU 跑满了。本文说明怎样**正确度量**推理时的 GPU
利用率，并定位瓶颈。属于 [LM RoadMap](0858_LM_RoadMap.md)，理论基础见 [Roofline
与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## "GPU-Util" 的误区

`nvidia-smi` 的 `GPU-Util` 只表示"采样周期内**至少有一个 kernel 在运行**的时间占比"，不反映 SM
有多少在工作。一个只占用 1 个 SM 的 kernel 一直跑，也会显示 100%。

| 指标                                 | 真实含义                  |
| ---------------------------------- | --------------------- |
| `GPU-Util`                         | 有 kernel 在跑的时间比例（粗糙）  |
| **SM Active / SM Occupancy**       | SM 上有 warp 驻留的比例      |
| **Tensor Active（Tensor Core 利用率）** | Tensor Core 实际工作的时间比例 |
| **DRAM Active / 显存带宽利用率**          | 显存带宽使用比例              |
| **MFU / MBU**                      | 模型算力 / 带宽利用率（见下）      |
| **功耗**                             | 间接反映负载强度（满负载接近 TDP）   |

表中两列：指标、真实含义。

## MFU 与 MBU

推理里用两个"效率"指标：

$$
\\text{MBU}=\\frac{\\text{实际访存带宽}}{\\text{峰值带宽}}\\approx\\frac{(W+B\\bar
K)\\times\\text{steps/s}}{\\text{BW}*{\\text{peak}}},\\qquad
\\text{MFU}=\\frac{2N\\cdot\\text{tokens/s}}{P*{\\text{peak}}} $$

其中：$W$ 是权重字节；$B\\bar K$ 是批内 KV 字节；steps/s 是每秒解码步数；tokens/s 是每秒生成 token
数；$N$ 是（激活）参数量。**Decode 阶段主要看 MBU**（成熟引擎在大批时可达 60%–80%），Prefill 主要看
MFU。MFU 的训练版本见 [训练吞吐 MFU](0955_LM_Train_MFU.md)。

## 观测工具

``` bash
nvidia-smi dmon -s pucvmet -d 1            # 逐秒：功耗、SM 利用率、显存带宽、温度、时钟
dcgmi dmon -e 1002,1003,1004,1005,1006    # DCGM：SM Active / SM Occupancy / Tensor Active / DRAM Active
nsys profile -o prof --trace=cuda,nvtx python bench.py        # Nsight Systems：时间线（kernel / 通信 / CPU 空闲）
ncu --set full -k regex:gemm ./app         # Nsight Compute：单个 kernel 的 Roofline 与瓶颈
```

PyTorch：`torch.profiler` 导出 trace，在 TensorBoard / Perfetto 里查看；vLLM 提供
`--profiler` 相关开关与 `/start_profile` 接口。Prometheus + DCGM Exporter
做长期监控，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)。

## 诊断流程

``` mermaid
flowchart TD
    A["吞吐低 / 延迟高"] --> B{"GPU 经常空闲（时间线有空洞）？"}
    B -- "是" --> C["CPU 瓶颈：调度 / 分词 / Python 开销 / 数据传输；上 CUDA Graph、异步调度、多进程"]
    B -- "否" --> D{"SM Active 与 Tensor Active 低？"}
    D -- "是" --> E["批太小 / kernel 太碎：增大批、算子融合"]
    D -- "否" --> F{"DRAM Active 高？"}
    F -- "是" --> G["带宽受限：量化、GQA、KV 压缩、增大批"]
    F -- "否" --> H["算力受限：FP8、更好的 kernel、并行策略"]
```

图中：先看是否空转，再看 SM / Tensor Core，再看带宽，逐步判断是 CPU、批小、带宽还是算力瓶颈。

## 典型问题与对策

| 症状               | 可能原因                 | 对策                                                                         |
| ---------------- | -------------------- | -------------------------------------------------------------------------- |
| GPU-Util 高但吞吐低   | kernel 小而碎、批小        | 增大批；融合；CUDA Graph                                                          |
| 时间线里 GPU 有大量空隙   | CPU 侧调度 / 采样慢；同步点    | 异步调度、减少 `.cpu()` / `.item()`；多线程分词；服务与引擎分进程                                |
| TPOT 抖动          | Prefill 插入 / GC / 通信 | Chunked Prefill；检查 NCCL                                                    |
| 多卡利用率不均          | TP 切分不均、通信等待         | 检查拓扑，见 [通信 NCCL 与拓扑](0957_LM_Train_NCCL.md)                                |
| 显存带宽已高仍慢         | 权重 / KV 太大           | 量化、KV 压缩，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)                |
| Tensor Core 利用率低 | 数据类型 / 形状不对齐         | BF16 / FP8，维度对齐 8 / 64，见 [Tensor Core 与算力单位](0919_LM_Basics_TensorCore.md) |

表中三列：症状、可能原因、对策。

## 实践建议

1.  先用**时间线**看整体，再用 `ncu` 深挖单个热点 kernel；
2.  长期监控 **tokens/s、GPU 功耗、SM Active、DRAM Active、KV Cache 使用率**；
3.  每次优化前后在**同一负载**下对比；
4.  与理论上限（权重字节 / 带宽）对比，判断剩余空间，见 [TTFT 与
    TPOT](0995_LM_Infer_TTFTTPOT.md)。

## Reference

  - [NVIDIA DCGM
    metrics](https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/dcgm-api-field-ids.html)
  - [Nsight Systems](https://developer.nvidia.com/nsight-systems) /
    [Nsight Compute](https://developer.nvidia.com/nsight-compute)
  - [Databricks: LLM Inference Performance
    (MBU)](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices)
  - [PyTorch
    Profiler](https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)
