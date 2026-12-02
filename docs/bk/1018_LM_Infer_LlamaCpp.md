-----

| Title     | LM Infer LlamaCpp                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:13:19Z`                                 |
| Updated @ | `2026-12-02T11:13:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1018) |

-----

# llama.cpp

**llama.cpp** 是用 C/C++ 编写的轻量 LLM 推理引擎，以 **GGUF** 格式和**多级量化**为特色，可在
CPU、苹果芯片、消费级 GPU 乃至手机上高效运行。**Ollama**、LM Studio 等工具的底层即是它。属于 [LM
RoadMap](0858_LM_RoadMap.md)，格式与量化见 [GGUF 与
llama.cpp](1024_MO_Quantization_LLM_GGUF.md)。

## 特点

| 特性                  | 说明                                                                                  |
| ------------------- | ----------------------------------------------------------------------------------- |
| **零依赖、跨平台**         | 纯 C/C++，Windows / Linux / macOS / Android / iOS / WebAssembly                       |
| **多后端**             | CPU（AVX2 / AVX-512 / NEON）、Metal、CUDA、HIP、Vulkan、SYCL（Intel）、CANN、OpenCL            |
| **GGUF 格式**         | 单文件含权重、量化信息、tokenizer、超参，见 [模型文件格式 safetensors GGUF](1047_LM_Deploy_FileFormats.md) |
| **丰富量化**            | Q8\_0、Q6\_K、Q5\_K\_M、Q4\_K\_M、Q3\_K、Q2\_K、IQ 系列（重要性矩阵量化）                            |
| **CPU+GPU 混合推理**    | `-ngl` 指定放到 GPU 的层数，其余在 CPU，显存不够也能跑                                                 |
| **内存映射（mmap）**      | 快速加载，按需分页                                                                           |
| **多模态**             | LLaVA、Qwen-VL 等（`llama-mtmd-cli`）                                                   |
| **服务器**             | `llama-server`：OpenAI 兼容 API、连续批、前缀缓存、grammar 约束                                    |
| **投机解码、LoRA、嵌入、重排** | 均支持                                                                                 |

表中两列：特性、说明。

## 使用流程

``` bash
# 1 获取与编译（以 CUDA 为例）
git clone https://github.com/ggerganov/llama.cpp && cd llama.cpp
cmake -B build -DGGML_CUDA=ON && cmake --build build -j

# 2 转换并量化（也可直接下载他人转好的 GGUF）
python convert_hf_to_gguf.py /models/Qwen2.5-7B-Instruct --outfile qwen7b-f16.gguf
./build/bin/llama-quantize qwen7b-f16.gguf qwen7b-Q4_K_M.gguf Q4_K_M

# 3 命令行对话
./build/bin/llama-cli -m qwen7b-Q4_K_M.gguf -ngl 99 -c 8192 -cnv

# 4 OpenAI 兼容服务器
./build/bin/llama-server -m qwen7b-Q4_K_M.gguf -ngl 99 -c 16384 -np 4 --cont-batching --port 8080
```

关键参数：`-ngl`（GPU 层数）、`-c`（上下文）、`-np`（并行槽位）、`-t`（线程数）、`-b/-ub`（批 /
微批大小）、`--flash-attn`、`--cache-type-k/v`（KV 量化，如
`q8_0`）、`--mlock`、`--lora`。

## 量化选择

| 量化           | 每权重约 bit | 7B 大小      | 质量          |
| ------------ | -------- | ---------- | ----------- |
| F16 / BF16   | 16       | \~14 GB    | 基准          |
| Q8\_0        | 8.5      | \~7.2 GB   | 几乎无损        |
| Q6\_K        | 6.6      | \~5.5 GB   | 极接近原模型      |
| **Q5\_K\_M** | 5.7      | \~4.8 GB   | 很好          |
| **Q4\_K\_M** | 4.8      | \~4.1 GB   | **常用折中**    |
| Q3\_K\_M     | 3.9      | \~3.3 GB   | 有可感知损失      |
| IQ2 / Q2\_K  | \~2–3    | \~2–2.7 GB | 明显损失，仅极端受限时 |

表中四列：量化、每权重约 bit、7B 大小、质量。K 系列（K-quants）按块分组并混合精度；\*\*IQ 系列配合
imatrix（重要性矩阵）\*\*在低比特下保精度更好。精度评估见
[量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)。

## 性能影响因素

  - **内存带宽决定 Decode 速度**：苹果 M 系列统一内存带宽高（M2 Ultra 800 GB/s），CPU 的 DDR
    带宽是主要限制，见 [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)；
  - 量化越低，读取字节越少，生成越快；
  - **Prefill** 在 CPU 上较慢，GPU offload 明显改善；
  - 线程数不是越多越好（通常设为物理核心数）；
  - KV 量化与 Flash Attention 可降低显存。

## 与其他引擎的定位

| 场景                    | 推荐                                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------------------ |
| 笔记本 / 台式机 / 边缘设备本地运行  | **llama.cpp / Ollama**                                                                                       |
| 苹果芯片                  | llama.cpp（Metal）、MLX                                                                                         |
| CPU-only 服务器、低并发      | llama.cpp                                                                                                    |
| 数据中心 GPU、高并发          | [vLLM](1015_LM_Infer_vLLM.md)、[SGLang](1016_LM_Infer_SGLang.md)、[TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md) |
| Intel CPU / GPU / NPU | [OpenVINO GenAI](1019_LM_Infer_OpenVINOGenAI.md) 或 llama.cpp SYCL                                            |

表中两列：场景、推荐。端侧部署详见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)。

## 周边生态

  - **Ollama**：包装 llama.cpp，提供 `ollama run`、模型库与 REST API，使用 Modelfile
    定制模板；
  - **LM Studio / Jan / GPT4All**：图形界面；
  - 各语言绑定：`llama-cpp-python`、Go / Rust / Node 绑定；
  - **GGUF 模型**可在 Hugging Face 大量获取（Unsloth、bartowski 等转换）。

## 常见问题

1.  **输出乱码 / 不停**：聊天模板不匹配，使用 `--jinja` 或正确的 `--chat-template`；
2.  **显存不足**：减小 `-ngl`、`-c`，或用更低量化与 KV 量化；
3.  **速度慢**：确认使用了 GPU 后端（日志显示 offloaded 层数）、线程数；
4.  **新模型不支持**：升级 llama.cpp 到最新；
5.  **并发低**：`llama-server` 面向轻量并发，高吞吐场景改用 vLLM；
6.  长上下文需调整 `--rope-scaling` / `--rope-freq-base`。

## Reference

  - [llama.cpp GitHub](https://github.com/ggerganov/llama.cpp)
  - [GGUF
    规范](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md)
  - [llama.cpp
    量化类型](https://github.com/ggerganov/llama.cpp/blob/master/examples/quantize/README.md)
  - [Ollama](https://ollama.com/)
