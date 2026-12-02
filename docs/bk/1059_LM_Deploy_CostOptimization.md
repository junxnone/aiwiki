-----

| Title     | LM Deploy CostOptimization                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:36:26Z`                                 |
| Updated @ | `2026-12-02T11:36:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1059) |

-----

# 成本优化与削峰

LLM 的 GPU 成本很高。降低成本不是单一技巧，而是一个**组合拳**：模型层、推理层、调度层、业务层、采购层逐层优化。属于 [LM
RoadMap](0858_LM_RoadMap.md)，成本估算见
[推理成本估算](1014_LM_Infer_CostEstimate.md)。

## 成本公式拆解

$$ \\text{单位成本}=\\frac{\\text{GPU
小时价}}{3600\\times\\text{有效吞吐}\\times\\text{利用率}} $$

其中：**有效吞吐**是满足 SLO 的 token/s；**利用率**是 GPU 实际被有效使用的比例。降成本 = 提高有效吞吐 ×
提高利用率 × 降低小时价 × 减少所需 token 数。

``` mermaid
flowchart LR
    A["成本优化"] --> B["减少 token：提示压缩、缓存、结构化输出"]
    A --> C["提高吞吐：量化、批处理、投机解码、更好引擎"]
    A --> D["提高利用率：弹性伸缩、削峰填谷、共享"]
    A --> E["降低单价：Spot、预留、选对 GPU"]
    A --> F["用对模型：路由、小模型、蒸馏"]
```

图中：从"少用 token、算得快、不闲置、买得便宜、用小模型"五个方向降低成本。

## 1\. 减少 token

  - **提示压缩 / 精简**：删冗余指令与示例，见
    [提示压缩与长文本](1071_LM_Prompt_Compression.md)、[上下文压缩](1013_LM_Infer_ContextCompression.md)；
  - **缓存**：前缀缓存（系统提示、文档）、语义缓存、云厂商提示缓存（命中折扣 50%–90%），见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)、[语义缓存](1052_LM_Deploy_SemanticCache.md)；
  - **限制输出**：`max_tokens`、要求简洁、结构化输出（JSON 比自然语言短）；
  - **RAG 精确检索**：只送相关片段而非整篇文档；
  - **对话历史摘要**，见 [Agent 记忆](1088_LM_Agent_Memory.md)；
  - **推理模型预算**：对简单请求关闭思考或限制思维 token 预算。

## 2\. 提高吞吐（同样 GPU 算得更多）

| 手段                                 | 收益（量级）                                                                     |
| ---------------------------------- | -------------------------------------------------------------------------- |
| **量化（FP8 / INT4 / KV FP8）**        | 吞吐 1.3–2×，显存省 50%–75%，见 [FP8 与 FP4 推理](1025_MO_Quantization_LLM_FP8FP4.md) |
| **连续批 + 更大批**                      | 数倍，见 [Continuous Batching](1001_LM_Infer_ContinuousBatching.md)            |
| **Prefix Cache / Chunked Prefill** | 降 Prefill 成本，稳定延迟                                                          |
| **投机解码**                           | 低并发 TPOT 1.5–3×，见 [投机解码 Medusa EAGLE](1009_LM_Infer_MedusaEAGLE.md)        |
| **PD 分离**                          | 严格 SLO 下 goodput 数倍，见 [Prefill Decode 分离](1003_LM_Infer_Disaggregation.md) |
| **优化 kernel / 编译**                 | 10%–50%，见 [编译优化 torch.compile](1039_MO_Compile_TorchCompile.md)            |
| **选择高效引擎**                         | 见 [推理引擎选型](1021_LM_Infer_EngineSelection.md)                               |

表中两列：手段、收益（量级）。

## 3\. 提高利用率与削峰填谷

低利用率是自建成本高的首要原因。

  - **弹性伸缩**：按负载增减副本，见 [弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)；
  - **削峰**：非实时任务（评测、数据合成、批量摘要、嵌入）**异步排队**，错开在线高峰，见
    [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)；
  - **填谷**：在线低谷时段跑离线批任务，用优先级 + 抢占让在线请求优先，见
    [长序列调度与抢占](1008_LM_Infer_Scheduling.md)；
  - **Batch API**：云厂商批量接口通常 **5 折**，24 小时内完成；
  - **多模型 / 多租户共享 GPU**：小流量模型共卡（MIG / MPS / 动态换入换出）、多 LoRA 共基座，见 [LoRA
    动态加载](1007_LM_Infer_DynamicLoRA.md)；
  - **时区与跨区调度**：把离线任务调度到电价 / GPU 空闲的区域；
  - **训练与推理混部**：夜间推理低谷用于微调或评测。

## 4\. 降低单价

  - **预留 / 承诺折扣**覆盖稳定基线（便宜 40%–60%），**按需**覆盖峰值，**Spot** 覆盖可容错批任务（便宜
    60%–80%），见 [GPU 云服务选择](1044_LM_Deploy_CloudGPU.md)；
  - **合适的 GPU**：不必所有负载上 H100；7B 量化模型 L40S / 4090 的每 token 成本可能更低，见 [GPU
    选型与成本](1042_LM_Deploy_GPUSelection.md)；
  - **多供应商比价**与议价；
  - **自建 vs API**：达到一定持续流量再自建，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md)；
  - 电力、托管、折旧的 TCO 计算。

## 5\. 用对模型

  - **多模型路由 / 级联**：简单请求走小模型，难请求才用大模型，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - **小模型 + 微调 / 蒸馏**替代大模型：垂直任务微调后的 3B–8B 往往足够，见 [小模型
    SLM](1031_LM_Compress_SLM.md)、[蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)；
  - **MoE 模型**：激活参数少，同质量下推理便宜（但需大显存），见 [MoE
    压缩](1038_LM_Compress_MoE.md)；
  - **按任务选模型**：嵌入 / 重排用专用小模型，不用大 LLM。

## 6\. 成本治理

  - **成本归因**：按租户 / 功能 / 模型 / 版本统计 token 与美元，见
    [计费与限流](1053_LM_Deploy_RateLimit.md)；
  - **预算与告警**：日预算、异常增长告警（失控 Agent 循环、被滥用的 Key）；
  - **配额**：每租户 TPM / 并发上限；
  - **成本看板**：每百万 token 成本、GPU 利用率、缓存命中率、平均 token/请求；
  - **FinOps 评审**：定期复盘、下架低价值功能；
  - **指标联动**：每次优化记录"成本 vs 质量 vs 延迟"，防止盲目降本损伤质量，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)。

## 优化优先级（投入产出比）

1.  **缓存与提示精简**（几乎零成本，立即见效）；
2.  **量化（FP8 / INT4）+ 合适批大小**；
3.  **路由 / 小模型**处理简单请求；
4.  **异步化与削峰**非实时任务；
5.  **预留 + Spot 采购组合**；
6.  更深入：PD 分离、自定义 kernel、蒸馏专用模型。

## 常见陷阱

1.  只追求单价，忽略质量与 SLO；
2.  为削峰引入的排队让用户体验变差；
3.  Spot 用于关键在线服务；
4.  忽略数据传输、存储、日志成本；
5.  无成本归因，不知道谁在花钱；
6.  缓存不当导致错误答案，见 [语义缓存](1052_LM_Deploy_SemanticCache.md)。

## Reference

  - [FrugalGPT](https://arxiv.org/abs/2305.05176)
  - [OpenAI Batch API](https://platform.openai.com/docs/guides/batch)
  - [FinOps Foundation](https://www.finops.org/)
  - [LLM Inference Cost Trends (Epoch
    AI)](https://epoch.ai/data-insights/llm-inference-price-trends)
