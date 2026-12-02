-----

| Title     | LM Infer vLLM                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:13:09Z`                                 |
| Updated @ | `2026-12-02T11:13:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1015) |

-----

# vLLM

**vLLM** 是目前使用最广的开源 LLM 推理与服务引擎，以 **PagedAttention** 和 **连续批处理**为核心，提供
OpenAI 兼容服务、丰富的并行与量化支持。属于 [LM RoadMap](0858_LM_RoadMap.md)，核心机制见
[PagedAttention 与 vLLM](1000_LM_Infer_PagedAttention.md)。

## 能力一览

| 类别       | 内容                                                                                       |
| -------- | ---------------------------------------------------------------------------------------- |
| **核心优化** | PagedAttention、连续批、Chunked Prefill、Prefix Caching、CUDA Graph、FlashAttention / FlashInfer |
| **解码加速** | 投机解码（草稿模型 / n-gram / EAGLE / MTP），见 [投机解码 Medusa EAGLE](1009_LM_Infer_MedusaEAGLE.md)    |
| **量化**   | GPTQ、AWQ、FP8、INT8、bitsandbytes、GGUF（实验）、KV Cache FP8                                     |
| **并行**   | 张量并行（TP）、流水线并行（PP）、专家并行（EP）、数据并行；多节点（Ray / 多进程）                                          |
| **模型**   | LLaMA、Qwen、DeepSeek、Mistral、Mixtral、Gemma 等；多模态（LLaVA、Qwen-VL）；Embedding、Reward、MoE      |
| **服务**   | OpenAI 兼容 API（Chat / Completions / Embeddings / Responses）、流式、批量接口                       |
| **功能**   | LoRA 多适配器、结构化输出、工具调用、Logprobs、前缀缓存、P/D 分离（实验）                                            |
| **硬件**   | NVIDIA、AMD ROCm、Intel（XPU / Gaudi）、TPU、AWS Neuron、CPU                                    |

表中两列：类别、内容。

## 快速开始

``` bash
pip install vllm
vllm serve Qwen/Qwen2.5-7B-Instruct \
    --host 0.0.0.0 --port 8000 \
    --max-model-len 16384 --gpu-memory-utilization 0.90 \
    --tensor-parallel-size 1 --enable-prefix-caching
```

``` bash
curl http://localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d '{
  "model": "Qwen/Qwen2.5-7B-Instruct",
  "messages": [{"role": "user", "content": "用一句话解释 PagedAttention"}],
  "temperature": 0.7, "max_tokens": 128, "stream": true}'
```

离线批量推理：

``` python
from vllm import LLM, SamplingParams
llm = LLM(model="Qwen/Qwen2.5-7B-Instruct", dtype="bfloat16", max_model_len=8192)
outs = llm.chat([[{"role":"user","content":"你好"}]] * 100, SamplingParams(temperature=0, max_tokens=64))
```

## 架构（V1 引擎）

``` mermaid
flowchart LR
    A["API Server（OpenAI 兼容，进程）"] --> B["EngineCore（独立进程）：Scheduler + KV Cache Manager"] --> C["Workers（每 GPU 一个进程）：模型前向、采样"]
    B -.-> D["Detokenizer / 输出处理（异步）"]
```

图中：V1 引擎把 API、调度核心、各 GPU Worker 分进程，CPU 开销（分词、调度）与 GPU 计算异步重叠，减少 GPU 空转。

V1 要点：统一的调度（无 Prefill / Decode 的硬分界，按"每请求调度 N 个 token"）、默认启用 Prefix
Caching 与 Chunked Prefill、改进的多进程架构，见 [Chunked
Prefill](1004_LM_Infer_ChunkedPrefill.md)。

## 关键参数

| 参数                                    | 作用          | 调优提示                                                           |
| ------------------------------------- | ----------- | -------------------------------------------------------------- |
| `--gpu-memory-utilization`            | 可用显存比例      | 0.85–0.92；越大 KV 越多                                             |
| `--max-model-len`                     | 最大上下文       | 按业务需要设置，勿过大                                                    |
| `--max-num-seqs`                      | 并发序列上限      | 默认 256 / 1024；影响吞吐与延迟                                          |
| `--max-num-batched-tokens`            | 每步 token 预算 | 与 Chunked Prefill 联动                                           |
| `--tensor-parallel-size`              | 张量并行度       | 单机多卡，受 NVLink 影响                                               |
| `--pipeline-parallel-size`            | 流水线并行       | 多机时使用                                                          |
| `--quantization` / `--kv-cache-dtype` | 量化 / KV 精度  | `awq`、`fp8`；见 [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md) |
| `--enable-lora --max-loras`           | LoRA 多适配器   | 见 [LoRA 动态加载](1007_LM_Infer_DynamicLoRA.md)                    |
| `--speculative-config`                | 投机解码        | 低并发时收益大                                                        |
| `--enable-expert-parallel`            | MoE 专家并行    | 大 MoE 模型                                                       |

表中三列：参数、作用、调优提示。

## 监控与基准

  - `/metrics`（Prometheus）：运行 / 等待请求数、KV Cache 使用率、TTFT / TPOT / E2E
    直方图、前缀缓存命中率、抢占数；
  - `vllm bench serve` / `vllm bench throughput`；
  - 日志里观察 `GPU KV cache usage` 与 `Running/Waiting`，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## 常见问题

1.  **启动 OOM**：降低 `--max-model-len` 或 `--gpu-memory-utilization`，或量化 /
    增加 TP；
2.  **吞吐低**：增大 `--max-num-seqs`；检查是否 CPU 瓶颈（分词、采样），启用异步调度；
3.  **TTFT 高**：开启 Chunked Prefill 与 Prefix Caching；检查排队；
4.  **首次请求慢**：CUDA Graph 捕获与编译，需预热；
5.  **多卡 hang**：NCCL 与拓扑，见 [通信 NCCL 与拓扑](0957_LM_Train_NCCL.md)；
6.  **工具调用 / 结构化输出**：需设置 `--enable-auto-tool-choice --tool-call-parser
    ...`，见 [Function Calling](1085_LM_Agent_FunctionCalling.md)；
7.  **模型不支持**：升级 vLLM 或使用 Transformers 后端（`--model-impl transformers`）。

## 适用与不适用

  - 适用：高并发在线服务、批量离线推理、RL 的 rollout（veRL、TRL 集成）；
  - 不太适用：极端端侧 / CPU 场景（用 llama.cpp，见
    [llama.cpp](1018_LM_Infer_LlamaCpp.md)）；追求 NVIDIA 极限性能可评估
    [TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md)；重度前缀复用 / 结构化程序可评估
    [SGLang](1016_LM_Infer_SGLang.md)。选型见
    [推理引擎选型](1021_LM_Infer_EngineSelection.md)。

## Reference

  - [vLLM GitHub](https://github.com/vllm-project/vllm)
  - [vLLM 文档](https://docs.vllm.ai/)
  - [PagedAttention 论文](https://arxiv.org/abs/2309.06180)
  - [vLLM V1
    blog](https://blog.vllm.ai/2025/01/27/v1-alpha-release.html)
