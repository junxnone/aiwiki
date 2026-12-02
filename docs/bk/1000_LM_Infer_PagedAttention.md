-----

| Title     | LM Infer PagedAttention                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:08:42Z`                                 |
| Updated @ | `2026-12-02T11:08:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1000) |

-----

# PagedAttention 与 vLLM

**PagedAttention** 借鉴操作系统的**虚拟内存分页**来管理 KV Cache，消除了碎片与过度预留，使 vLLM
的吞吐比传统方案高 2–4 倍。它是现代 LLM 推理引擎的基础设施。属于 [LM
RoadMap](0858_LM_RoadMap.md)，KV Cache 基础见 [LM Infer
KVCache](0838_LM_Infer_KVCache.md)。

## 传统 KV Cache 的浪费

传统做法为每个请求预留 **最大长度**的连续显存：

  - **内部碎片**：实际生成长度远短于最大长度，预留的部分白白浪费；
  - **外部碎片**：不同请求的连续块大小不一，释放后产生空洞；
  - **无法共享**：并行采样、Beam Search、公共前缀各存一份。

论文测得传统系统实际利用的 KV 显存只有 **20%–40%**，其余被浪费。

## 分页设计

把 KV Cache 切成固定大小的**块（block，如 16 个
token）**，逻辑上连续的序列映射到物理上**不连续**的块，由\*\*块表（block
table）\*\*记录映射：

``` mermaid
flowchart LR
    S["序列的逻辑块 0,1,2,3"] --> T["块表：逻辑块 → 物理块"] --> P["物理块池：7, 1, 12, 5（不必连续）"]
    P --> A["注意力 kernel 按块表间接寻址读取 K、V"]
```

图中：序列按需一次分配一块；注意力 kernel 通过块表读取非连续的 KV 块。

**收益**：

1.  **几乎无碎片**：只有最后一个块可能有少量内部浪费（\< 1 块）；
2.  **按需分配**：随生成逐块申请，不必预留最大长度；
3.  **共享与写时复制（Copy-on-Write）**：多个序列共享前缀块（并行采样、Beam
    Search、系统提示），仅在分叉写入时复制，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)、[RadixAttention](1005_LM_Infer_RadixAttention.md)；
4.  **更大批**：省下的显存装更多并发序列 → 更高吞吐，见 [批处理与吞吐](0997_LM_Infer_Batching.md)；
5.  **抢占与换出**：显存不足时可把某些序列的块换出到 CPU 或丢弃重算，见
    [长序列调度与抢占](1008_LM_Infer_Scheduling.md)、[KV Cache
    卸载与分层](1006_LM_Infer_KVOffload.md)。

块的显存大小：

$$ M\_{\\text{block}}=2\\times L\\times n\_{\\text{kv}}\\times
d\_h\\times b\_{\\text{blk}}\\times b\_{\\text{dtype}} $$

其中：$b\_{\\text{blk}}$ 是每块 token 数（默认 16）；其余符号同
[批处理与吞吐](0997_LM_Infer_Batching.md)。块太小则间接寻址开销大，太大则尾部浪费大。

## vLLM 架构概览

| 组件                                       | 作用                                                                                              |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Scheduler**                            | 每步决定哪些序列 Prefill / Decode、是否抢占；连续批，见 [Continuous Batching](1001_LM_Infer_ContinuousBatching.md) |
| **Block Manager / KV Cache Manager**     | 块分配、引用计数、前缀缓存                                                                                   |
| **Model Runner / Worker**                | 执行模型前向，含 CUDA Graph、FlashAttention / FlashInfer 后端                                              |
| **Tokenizer / Detokenizer / API Server** | OpenAI 兼容 HTTP 接口，见 [API 兼容 OpenAI 接口](1060_LM_Deploy_OpenAIAPI.md)                             |
| **分布式**                                  | 张量并行、流水线并行、专家并行；多 GPU / 多节点（Ray / 多进程）                                                          |

表中两列：组件、作用。更多见 [vLLM](1015_LM_Infer_vLLM.md)。

## 使用

``` bash
pip install vllm
vllm serve Qwen/Qwen2.5-7B-Instruct --max-model-len 8192 --gpu-memory-utilization 0.90 \
     --enable-prefix-caching --enable-chunked-prefill
curl http://localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
     -d '{"model":"Qwen/Qwen2.5-7B-Instruct","messages":[{"role":"user","content":"你好"}]}'
```

``` python
from vllm import LLM, SamplingParams
llm = LLM("Qwen/Qwen2.5-7B-Instruct", gpu_memory_utilization=0.9)
outs = llm.generate(["介绍一下 PagedAttention"], SamplingParams(temperature=0.7, max_tokens=256))
```

## 与其他方案对比

| 方案                         | KV 管理                 | 特点                                                         |
| -------------------------- | --------------------- | ---------------------------------------------------------- |
| HF Transformers `generate` | 连续预分配                 | 简单，吞吐低                                                     |
| **vLLM（PagedAttention）**   | 分页                    | 吞吐高，通用，生态广                                                 |
| **SGLang（RadixAttention）** | 分页 + 基数树前缀缓存          | 前缀复用与结构化生成强，见 [SGLang](1016_LM_Infer_SGLang.md)            |
| TensorRT-LLM               | Paged KV Cache + 编译优化 | NVIDIA 极致性能，见 [TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md) |
| llama.cpp                  | 环形 / 连续缓冲             | 端侧、CPU，见 [llama.cpp](1018_LM_Infer_LlamaCpp.md)            |

表中三列：方案、KV 管理、特点。

## 调优要点

1.  `--gpu-memory-utilization`：越高 KV 空间越大，但留够激活与碎片余量（0.85–0.92）；
2.  `--max-model-len`：不要设得过大，否则可调度的并发受限；
3.  **KV Cache 量化**（`--kv-cache-dtype fp8`）可近乎翻倍并发，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)；
4.  观察日志中的 `GPU KV cache usage` 与抢占次数（preemption）：频繁抢占说明显存不足；
5.  与 [Chunked Prefill](1004_LM_Infer_ChunkedPrefill.md) 一起使用以稳定延迟。

## Reference

  - [Efficient Memory Management for LLM Serving with
    PagedAttention](https://arxiv.org/abs/2309.06180)
  - [vLLM](https://github.com/vllm-project/vllm)
  - [vLLM 文档](https://docs.vllm.ai/)
  - [FlashInfer](https://github.com/flashinfer-ai/flashinfer)
