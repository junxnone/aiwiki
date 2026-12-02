-----

| Title     | LM Deploy CPUNPU                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:25Z`                                 |
| Updated @ | `2026-12-02T11:30:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1045) |

-----

# CPU 与 NPU 推理

没有独立 GPU 时，大模型也能在 **CPU** 或 **NPU（神经网络处理器）**上运行。CPU 通用、部署简单；NPU
低功耗、适合常驻任务。理解它们的**带宽与算力约束**才能合理预期。属于 [LM
RoadMap](0858_LM_RoadMap.md)，相关见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)。

## CPU 推理

### 性能的决定因素

Decode 受**内存带宽**限制：

$$
\\text{TPS}\_{\\text{decode}}\\lesssim\\frac{\\text{内存带宽}}{\\text{模型字节数}}
$$

其中：内存带宽取决于**内存通道数 × 频率**；模型字节数随量化而降。例：双通道 DDR5-5600（约 90 GB/s）跑 INT4 的
7B（约 4 GB）：上限约 22 tok/s；8 通道 DDR5 服务器（约 300 GB/s）约 75 tok/s；苹果 M3
Max（400 GB/s）约 100 tok/s；见 [Roofline
与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

**Prefill** 受算力限制：CPU 的 AVX2 / AVX-512 / **AMX**（Intel Sapphire
Rapids+，BF16 / INT8 矩阵加速）/ ARM NEON / SVE / **I8MM、SME** 决定速度。AMX 对
Prefill 提升显著。

### 优化手段

| 手段                      | 说明                                                                                                               |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **量化**                  | INT4 / INT8（GGUF Q4\_K\_M、OpenVINO INT4、ONNX INT4），减少读取字节，见 [GGUF 与 llama.cpp](1024_MO_Quantization_LLM_GGUF.md) |
| **指令集**                 | 使用 AVX-512 / AMX / NEON dot-product 的优化 kernel（llama.cpp、oneDNN、OpenVINO、IPEX-LLM）                               |
| **线程与亲和**               | 线程数 = 物理核数；绑核（`numactl`）；避免超线程争用                                                                                 |
| **NUMA**                | 多路服务器让线程与内存同节点，或每个 NUMA 节点一个实例                                                                                   |
| **内存通道**                | 插满内存通道，决定带宽上限                                                                                                    |
| **大页（Huge Pages）、mmap** | 减少 TLB 缺失与加载时间                                                                                                   |
| **批处理**                 | CPU 上同样靠批摊薄权重读取（多并发）                                                                                             |
| **投机解码**                | 小草稿模型提速                                                                                                          |
| **KV 量化与较短上下文**         | 降低访存                                                                                                             |

表中两列：手段、说明。

### 引擎

  - **llama.cpp**：通用，CPU 优化成熟，见 [llama.cpp](1018_LM_Infer_LlamaCpp.md)；
  - **OpenVINO GenAI**：Intel CPU（含 AMX）、集显、NPU，见 [OpenVINO
    GenAI](1019_LM_Infer_OpenVINOGenAI.md)；
  - **IPEX-LLM / Intel Extension for PyTorch**；
  - **ONNX Runtime GenAI**，见 [MLC LLM 与 ONNX
    Runtime](1020_LM_Infer_MLCONNX.md)；
  - **vLLM CPU 后端**（x86 / ARM / Power），支持连续批；
  - **Ampere / Graviton（ARM 服务器）**、**苹果芯片**（MLX、llama.cpp Metal）。

## NPU 推理

NPU 为**低功耗、高能效**的 INT8 / INT4 / FP16 矩阵运算设计，常见于：

| NPU                                                   | 平台                     | 备注                                    |
| ----------------------------------------------------- | ---------------------- | ------------------------------------- |
| **Intel NPU（Meteor / Lunar / Arrow Lake，Core Ultra）** | AI PC                  | OpenVINO；常驻助手、背景任务                    |
| **AMD XDNA（Ryzen AI）**                                | AI PC                  | ONNX Runtime + Vitis AI / Ryzen AI SW |
| **Qualcomm Hexagon（骁龙 X / 8 系）**                      | Windows on Arm、Android | QNN / ONNX Runtime QNN EP             |
| **Apple Neural Engine**                               | iPhone / Mac           | Core ML                               |
| **联发科 APU、华为昇腾 / 麒麟 NPU**                             | 手机                     | 厂商 SDK                                |
| **Google TPU（Edge TPU / Tensor）**                     | Pixel                  | LiteRT                                |

表中三列：NPU、平台、备注。

### NPU 的特点与限制

1.  **能效高**：同样任务功耗约为 GPU / CPU 的 1/3–1/10，适合电池设备常开；
2.  **静态形状要求**：多数 NPU 编译器要求**固定输入形状**，LLM 需固定最大提示长度、使用静态 KV Cache、分离
    Prefill / Decode 图；
3.  **算子支持有限**：需要转换 / 替换不支持的算子；
4.  **量化要求**：偏好 INT8 / INT4 对称量化（逐通道 / 小分组）；
5.  **内存带宽仍是瓶颈**：NPU 与 CPU 共享系统内存，Decode 速度仍由带宽决定，NPU 的优势主要在 Prefill
    算力与能效，而非 Decode 速度；
6.  **模型规模**：目前适合 1B–8B 级模型；
7.  **编译时间**：首次编译可能较长，需缓存（`CACHE_DIR`）；
8.  **调试困难**：工具链成熟度不及 GPU。

典型调用（OpenVINO）：

``` python
import openvino_genai as ov_genai
pipe = ov_genai.LLMPipeline("qwen2.5-1.5b-int4-ov", "NPU")                # 需要使用 NPU 友好的导出（对称 INT4、静态形状）
print(pipe.generate("你好", max_new_tokens=64))
```

## CPU / iGPU / NPU 如何选

| 场景                     | 建议                              |
| ---------------------- | ------------------------------- |
| 服务器无 GPU，低并发           | CPU + INT4，保证内存通道与 AMX          |
| 笔记本交互式对话               | iGPU / 独显（高带宽）或 CPU；追求电池寿命用 NPU |
| **后台常驻（实时字幕、摘要、本地搜索）** | NPU（低功耗）                        |
| 需要最高速度的 Prefill        | GPU \> NPU \> CPU               |
| 苹果设备                   | MLX（GPU）/ Core ML（ANE）          |
| 多任务混合                  | 异构：NPU 跑小模型 / 嵌入，GPU 跑大模型       |

表中两列：场景、建议。

## 评估

  - 指标：TTFT、tokens/s、内存占用、**功耗（W）与能效（tokens/J）**；
  - 测试需在**稳态**（散热降频后）与**电池 / 插电**两种模式；
  - 量化后质量评估，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
  - 与云端部署比较成本与隐私，见 [推理成本估算](1014_LM_Infer_CostEstimate.md)。

## Reference

  - [llama.cpp CPU
    性能讨论](https://github.com/ggerganov/llama.cpp/discussions/4167)
  - [OpenVINO GenAI on
    NPU](https://docs.openvino.ai/2025/openvino-workflow-generative/inference-with-genai/inference-with-genai-on-npu.html)
  - [Intel
    AMX](https://www.intel.com/content/www/us/en/products/docs/accelerator-engines/advanced-matrix-extensions/overview.html)
  - [vLLM
    CPU](https://docs.vllm.ai/en/latest/getting_started/installation/cpu.html)
  - [Qualcomm AI Engine
    Direct](https://www.qualcomm.com/developer/software/qualcomm-ai-engine-direct-sdk)
