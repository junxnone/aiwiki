-----

| Title     | LM Infer KVOffload                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:09:04Z`                                 |
| Updated @ | `2026-12-02T11:09:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1006) |

-----

# KV Cache 卸载与分层

GPU 显存有限，长上下文与大批会使 **KV Cache** 成为容量瓶颈。**KV Cache 卸载与分层存储**把暂时不用或可共享的 KV
块放到**更便宜的存储层**（CPU 内存、本地 NVMe、远程缓存），需要时再取回。属于 [LM
RoadMap](0858_LM_RoadMap.md)，KV 基础见 [LM Infer
KVCache](0838_LM_Infer_KVCache.md)。

## 为什么需要分层

KV 显存随 $B\\times s$ 线性增长：

$$
M\_{\\text{KV}}=2,L,n\_{\\text{kv}},d\_h,b\_{\\text{dtype}}\\times\\sum\_i
s\_i $$

其中：$\\sum\_i s\_i$ 是所有并发序列的总 token 数；其余同
[批处理与吞吐](0997_LM_Infer_Batching.md)。128K 上下文下单请求可占数十
GB。同时，**前缀缓存**希望保留尽可能多的历史 KV 以便复用，GPU 显存装不下。

## 存储层级

| 层级                        | 容量           | 带宽（量级）                                      | 延迟 | 用途       |
| ------------------------- | ------------ | ------------------------------------------- | -- | -------- |
| **GPU HBM**               | 80–192 GB    | 3–8 TB/s                                    | 最低 | 活跃序列的 KV |
| **CPU DRAM**              | 数百 GB – 数 TB | 经 PCIe 约 25–60 GB/s（NVLink-C2C 可达 450 GB/s） | 低  | 暂存、热前缀   |
| **本地 NVMe SSD**           | 数 TB – 数十 TB | 数 – 十几 GB/s                                 | 中  | 冷前缀、长会话  |
| **远程 / 分布式缓存**（RDMA、对象存储） | PB 级         | 取决于网络（50 GB/s 级 RDMA）                       | 较高 | 跨实例共享前缀  |

表中五列：层级、容量、带宽、延迟、用途。

## 典型策略

``` mermaid
flowchart LR
    A["GPU：活跃 KV"] -- "显存紧张时换出" --> B["CPU：热 / 暖 KV"]
    B -- "再被命中时换入" --> A
    B -- "冷却后下沉" --> C["SSD / 远程缓存：冷 KV"]
    C -- "命中前缀时加载" --> B
```

图中：KV 块在 GPU、CPU、SSD / 远程之间按热度流动，类似 CPU 的多级缓存。

1.  **抢占换出（swap）**：显存不足时，把低优先级序列的 KV 换出到 CPU，之后再换入继续，而非丢弃重算，见
    [长序列调度与抢占](1008_LM_Infer_Scheduling.md)；
2.  **前缀缓存的二级缓存**：被 GPU 淘汰的前缀块写到 CPU / SSD，再命中时读回，比重新 Prefill 快得多，见
    [Prefix Cache](1002_LM_Infer_PrefixCache.md)；
3.  **分层预取**：按计算进度逐层预取下一层 KV，与计算重叠；
4.  **跨实例共享**：多个推理实例共享一个全局 KV 池（Mooncake Store、LMCache），Prefill
    实例写入，Decode 实例读取，配合 [Prefill Decode
    分离](1003_LM_Infer_Disaggregation.md)；
5.  **选择性保留 / 稀疏化**：只保留重要 token 的 KV（H2O、StreamingLLM、SnapKV），属于 KV 压缩，见
    [KV Cache 压缩](1028_MO_Quantization_LLM_KVCompression.md)。

## 何时换入更划算

换入 KV 的时间 vs 重新 Prefill 的时间：

$$
T\_{\\text{load}}=\\frac{M\_{\\text{KV}}(n)}{\\text{BW}*{\\text{link}}}\\
\\ \\text{vs}\\ \\
T*{\\text{recompute}}\\approx\\frac{2Nn}{P\_{\\text{eff}}} $$

其中：$M\_{\\text{KV}}(n)$ 是该前缀的 KV 字节；$\\text{BW}*{\\text{link}}$ 是存储到 GPU
的有效带宽；$N$ 是参数量；$P*{\\text{eff}}$ 是有效算力。**KV 越长，重算越贵（$n$ 线性），而加载与 KV
字节成正比**，对长前缀加载通常更划算；对很短的前缀或慢存储（HDD / 远程低带宽）重算反而更快。

## 工具与实现

  - **vLLM**：`--swap-space`（抢占换出到 CPU）；KV Connector 接口接 LMCache /
    Mooncake / NIXL；CPU offload（`--kv-offloading-size`，视版本）；
  - **LMCache**：多级（GPU / CPU / 磁盘 / 远程）KV 缓存层，与 vLLM、SGLang 集成；
  - **Mooncake**：以 KV 为中心的分布式缓存池，RDMA 传输；
  - **TensorRT-LLM**：KV Cache host offload、跨请求重用；
  - **NVIDIA Dynamo**：KV-aware 路由 + 分层管理；
  - **llama.cpp**：`--no-kv-offload` 控制 KV 是否放在 GPU。

## 注意事项

1.  **PCIe 带宽成为瓶颈**：换入换出占满链路会影响 Decode，需限流并与计算重叠；
2.  **一致性与失效**：模型权重 / LoRA 变化后缓存必须失效，缓存键含模型与适配器版本；
3.  **安全与隔离**：持久化的 KV 可能包含敏感内容，需加密与租户隔离；
4.  **淘汰策略**：LRU、按重用频率 / 重算代价（成本感知）；
5.  **监控**：各层命中率、换入换出带宽、延迟，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## Reference

  - [Mooncake: A KVCache-centric Disaggregated
    Architecture](https://arxiv.org/abs/2407.00079)
  - [LMCache](https://github.com/LMCache/LMCache)
  - [CachedAttention (AttentionStore)](https://arxiv.org/abs/2403.19708)
  - [InfiniGen](https://arxiv.org/abs/2406.19707)
  - [vLLM KV
    connectors](https://docs.vllm.ai/en/latest/features/disagg_prefill.html)
