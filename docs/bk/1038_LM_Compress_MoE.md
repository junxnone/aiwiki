-----

| Title     | LM Compress MoE                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:38Z`                                 |
| Updated @ | `2026-12-02T11:24:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1038) |

-----

# MoE 压缩

**MoE（Mixture of Experts，混合专家）**模型用稀疏激活换取更大的总参数：DeepSeek-V3（671B 总参数，37B
激活）、Mixtral 8x7B 等。问题是**总参数必须全部放进显存**，部署成本很高。**MoE 压缩**降低其存储与通信开销。属于 [LM
RoadMap](0858_LM_RoadMap.md)，MoE 基础见 [Train
MoE](0828_LM_Train_MoE.md)，新进展见 [MoE
新进展](1170_LM_Frontier_MoE.md)。

## MoE 的部署难点

| 难点            | 说明                                                           |
| ------------- | ------------------------------------------------------------ |
| **显存**        | 全部专家权重常驻（671B BF16 ≈ 1.3 TB），而每个 token 只用约 5%                |
| **Decode 带宽** | 小批时不同 token 命中不同专家，要读取的专家集合并集很大，访存效率低                        |
| **通信**        | 专家并行（EP）需要 All-to-All，见 [通信 NCCL 与拓扑](0957_LM_Train_NCCL.md) |
| **负载不均**      | 热门专家成为瓶颈                                                     |
| **量化敏感度**     | 专家权重分布各异，门控网络精度敏感                                            |

表中两列：难点、说明。

## 压缩路线

``` mermaid
flowchart TD
    A["MoE 压缩"] --> B["减少专家数量：剪枝 / 合并"]
    A --> C["降低专家精度：量化（低比特）"]
    A --> D["低秩 / 共享：专家间共享、delta 压缩"]
    A --> E["减少激活：Top-k 降低 / 动态路由"]
    A --> F["卸载：冷专家放 CPU / SSD，按需加载"]
```

图中：从"少存专家""低比特存专家""共享参数""少激活""分层存放"五个方向压缩。

### 1\. 专家剪枝（Expert Pruning）

  - 按**路由频率**或对输出的贡献度，**删除低频专家**（如 Mixtral 8 个删 2 个）；
  - 评估指标：专家被选中的次数、对 loss 的影响、专家间相似度；
  - 方法：**NAEE**（逐层选择专家子集 + 动态跳过）、**MoE-Pruner**（权重 × 路由 ×
    激活）、**REAP**（路由加权专家激活剪枝，面向大 MoE）；
  - 风险：删掉"专精专家"会损伤特定能力（代码 / 多语言），需用多领域校准数据与回归评测；
  - 常需轻量微调 / 蒸馏恢复。

### 2\. 专家合并（Expert Merging）

  - **相似专家权重平均 / 对齐后合并**（MC-SMoE：按路由频率与相似度分组合并，再压缩残差）；
  - **HC-SMoE**：层次聚类合并，无需训练；
  - 合并后路由器要相应重映射；
  - 比纯删除更保能力，但合并误差需评估。

### 3\. 专家量化

  - 专家参数占 MoE 总参数 \> 90%，**对专家权重做低比特量化**收益最大；
  - **QMoE**：把 1.6T 的 SwitchTransformer 压到 \< 1 bit/参数（亚 1 bit，借助码本 +
    稀疏熵编码）；
  - 实践中 W4A16（AWQ / GPTQ）、**FP8**、混合精度：**门控 / 路由器 / 共享专家 /
    注意力保留高精度**，路由专家用低比特，见 [GPTQ 与
    AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)、[FP8 与 FP4
    推理](1025_MO_Quantization_LLM_FP8FP4.md)；
  - DeepSeek-V3 原生 **FP8 训练 + FP8 部署**；GGUF 的 **IQ1 / IQ2 动态量化**（Unsloth
    对 DeepSeek-R1 的 1.58 bit 动态量化：仅压缩 MoE 专家层、关键层保持高精度）使 671B 能在单机 CPU +
    GPU 混合运行，见 [GGUF 与 llama.cpp](1024_MO_Quantization_LLM_GGUF.md)。

### 4\. 低秩 / 共享 / Delta 压缩

  - 专家 = 共享基底 + 各自的低秩 delta（**MoE-I²、D²-MoE、DeltaMoE**）；
  - 专家间权重共享（部分层）；
  - **模型结构层面**：DeepSeekMoE 的**细粒度专家 + 共享专家**使冗余更低（见 [MoE
    新进展](1170_LM_Frontier_MoE.md)）。

### 5\. 动态 Top-k 与跳过

  - 对简单 token 减少激活专家数（Top-2 → Top-1），或**跳过**低置信专家（NAEE 的动态跳过）；
  - 与 [早退出与动态计算](1037_LM_Compress_EarlyExit.md) 思路相近。

### 6\. 卸载与缓存（系统层）

  - 冷专家放 **CPU 内存 / NVMe**，热专家驻
    GPU，**预测下一层路由并预取**（Mixtral-offloading、MoE-Infinity、Fiddler：CPU
    直接算冷专家，避免搬运）；
  - 适合**单卡 / 小批**部署大 MoE；
  - 与 [KV Cache 卸载与分层](1006_LM_Infer_KVOffload.md) 思路相同。

## 并行与通信优化（部署规模化）

  - **专家并行（EP）**：专家分布到多卡，All-to-All 分发 token；
  - **EP + DP-Attention**：注意力数据并行 + MoE 专家并行（SGLang / vLLM 对 DeepSeek
    的做法），见 [SGLang](1016_LM_Infer_SGLang.md)；
  - **EPLB（专家并行负载均衡）**：复制热门专家、重排放置；
  - **DeepEP**：高吞吐低延迟 All-to-All kernel，FP8 通信；
  - **PD 分离**：Prefill 与 Decode 分别配置 EP 规模，见 [Prefill Decode
    分离](1003_LM_Infer_Disaggregation.md)。

## 选择建议

| 场景                      | 方案                                                          |
| ----------------------- | ----------------------------------------------------------- |
| 数据中心大规模服务               | FP8 / W4 量化 + EP + EPLB + PD 分离                             |
| 单机（8×GPU）部署 600B+ 级 MoE | FP8 / INT4 量化，必要时专家剪枝                                       |
| 单卡 / 消费级 + 大 CPU 内存     | GGUF 低比特 + 专家卸载（llama.cpp 的 `--override-tensor` 把专家放 CPU）   |
| 想要小一档的模型                | 专家剪枝 / 合并 + 蒸馏，或直接选小模型，见 [小模型 SLM](1031_LM_Compress_SLM.md) |

表中两列：场景、方案。

## 评估要点

  - 多领域任务（代码、数学、多语言）回归，避免"专精专家"被剪；
  - 路由统计：专家使用分布、门控熵；
  - 真实服务吞吐 / 延迟（含通信）；
  - 见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)。

## Reference

  - [QMoE: Practical Sub-1-Bit Compression of Trillion-Parameter
    Models](https://arxiv.org/abs/2310.16795)
  - [Not All Experts are Equal (NAEE)](https://arxiv.org/abs/2402.14800)
  - [Merge, Then Compress (MC-SMoE)](https://arxiv.org/abs/2310.01334)
  - [DeepSeek-V3](https://arxiv.org/abs/2412.19437)
  - [MoE-Infinity](https://arxiv.org/abs/2401.14361)
  - [DeepEP](https://github.com/deepseek-ai/DeepEP)
