-----

| Title     | LM Deploy Mobile                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:18Z`                                 |
| Updated @ | `2026-12-02T11:30:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1043) |

-----

# 端侧与手机部署

把大模型放到手机、平板、车机、笔记本等**端侧设备**上运行，可以获得**离线可用、低延迟、隐私保护、零云成本**。挑战是**内存有限、带宽低、功耗与发热**。属于
[LM RoadMap](0858_LM_RoadMap.md)，模型选择见 [小模型
SLM](1031_LM_Compress_SLM.md)。

## 端侧的资源约束

| 约束          | 典型值                                         | 影响                                  |
| ----------- | ------------------------------------------- | ----------------------------------- |
| **内存（RAM）** | 手机 8–16 GB，需与系统和其他 App 共享，单 App 可用约 3–6 GB  | 决定模型规模：INT4 的 3B ≈ 1.7 GB，7B ≈ 4 GB |
| **内存带宽**    | 手机 LPDDR5X 约 60–100 GB/s（对比 H100 3350 GB/s） | Decode 速度上限：TPOT ≥ 权重字节 / 带宽        |
| **算力**      | NPU 10–50 TOPS（INT8）、GPU、CPU                | Prefill 速度                          |
| **功耗 / 散热** | 持续高负载会降频、发烫                                 | 需限制并发、使用 NPU 低功耗                    |
| **存储**      | 模型文件几 GB，需考虑包体 / 下载                         | 压缩、按需下载                             |

表中三列：约束、典型值、影响。

**速度估算**：INT4 的 3B 模型（\~1.7 GB）在 80 GB/s 带宽下：$\\text{TPS}\\lesssim
80/1.7\\approx47$ tokens/s（实际 10–30 tok/s）；7B INT4（\~4 GB）约 20 tok/s
上限，见 [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## 技术栈

``` mermaid
flowchart LR
    A["训练好的模型"] --> B["压缩：量化 INT4 / 剪枝 / 蒸馏"] --> C["转换为端侧格式：GGUF / MLC / ONNX / Core ML / TFLite·LiteRT / ExecuTorch / QNN"] --> D["运行时：llama.cpp / MLC / MediaPipe LLM / ExecuTorch / Apple MLX·Core ML"] --> E["硬件：CPU / GPU / NPU"]
```

图中：先压缩，再转换成目标运行时格式，最后在手机 CPU / GPU / NPU 上执行。

| 平台                | 主要方案                                                                                                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **iOS / macOS**   | Core ML（Apple Neural Engine）、**MLX**、llama.cpp（Metal）、MLC LLM；Apple Intelligence 端侧模型                                                                                 |
| **Android**       | **MediaPipe LLM Inference / LiteRT-LM（Google）**、llama.cpp、MLC LLM、**ExecuTorch**、各厂商 NPU SDK：**高通 QNN / AI Engine Direct**、联发科 NeuroPilot、华为 HiAI；Gemini Nano（AICore） |
| **Windows AI PC** | ONNX Runtime GenAI（DirectML / QNN）、OpenVINO（Intel NPU）、llama.cpp，见 [CPU 与 NPU 推理](1045_LM_Deploy_CPUNPU.md)                                                           |
| **嵌入式 / 边缘**      | Jetson（TensorRT-LLM、llama.cpp）、树莓派（llama.cpp）、瑞芯微 RKNN-LLM                                                                                                            |

表中两列：平台、主要方案。引擎详见 [llama.cpp](1018_LM_Infer_LlamaCpp.md)、[MLC LLM 与 ONNX
Runtime](1020_LM_Infer_MLCONNX.md)。

## 模型与量化选择

  - **规模**：1B–4B 为主流（Gemma 3n、Phi-3.5-mini、Qwen2.5-1.5B/3B、Llama 3.2
    1B/3B、SmolLM、MiniCPM）；7B 仅旗舰设备；
  - **量化**：INT4（Q4\_K\_M / 分组 INT4）为首选；NPU 常要求**静态形状 + INT8 / INT4
    对称量化**；
  - **KV Cache**：限制上下文（2K–8K），KV 量化（INT8），见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)；
  - **词表**：大词表（10 万+）嵌入层占内存；可裁剪词表；
  - **混合专家**：端侧 MoE 受 RAM 限制，少见；
  - **多模态**：视觉编码器占内存，需分阶段加载，见 [LM VLM](0506_LM_VLM.md)。

## 端侧特有优化

1.  **内存映射（mmap）与按需加载**：权重 mmap，减少启动时间与常驻内存；
2.  **分层推理**：Prefill 用 NPU / GPU（算力），Decode 用 CPU / NPU（带宽），或 NPU 做
    Prefill；
3.  **投机解码**：小草稿模型加速，见 [投机解码 Medusa
    EAGLE](1009_LM_Infer_MedusaEAGLE.md)；
4.  **Prefix / KV 缓存复用**：系统提示 KV 持久化到磁盘；
5.  **功耗管理**：限制线程数、降低批、监控温度，必要时降频；
6.  **预热与常驻**：首次加载数秒，建议后台预热；
7.  **LoRA 适配器切换**：一个基座 + 多个小适配器（个性化 / 任务），见 [LoRA
    动态加载](1007_LM_Infer_DynamicLoRA.md)；
8.  **云端协同**：简单请求本地、复杂请求回退云端，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)。

## 示例：Android 上用 llama.cpp / MLC

``` bash
# 在设备上（Termux）直接运行 llama.cpp
./llama-cli -m qwen2.5-1.5b-instruct-q4_k_m.gguf -t 6 -c 4096 -cnv
# MLC LLM：Android 应用工程，打包模型库 + 权重，调用 MLCEngine（Kotlin / Java）
```

iOS：MLX Swift / llama.cpp Swift 包；Core ML 需把模型转为
`.mlpackage`（`coremltools`），注意 ANE 对动态形状的限制。

## 评估指标

| 指标                    | 含义                                                         |
| --------------------- | ---------------------------------------------------------- |
| **首 token 时间（TTFT）**  | 受 Prefill 与模型加载影响，用户体感                                     |
| **生成速度（tokens/s）**    | ≥ 10–20 才流畅                                                |
| **峰值内存**              | 防止被系统杀进程                                                   |
| **功耗（mW / token）与温度** | 续航 / 发热                                                    |
| **质量**                | 量化后任务指标，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md) |
| **安装包体积 / 首次下载**      | 影响转化                                                       |

表中两列：指标、含义。

## 注意事项

  - **隐私合规**：端侧不上传数据，但仍要保护模型文件（防盗用）与日志；
  - **模型许可证**：商用分发需遵守许可，见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
  - **碎片化**：Android 设备 NPU / GPU 差异巨大，需分档配置与回退；
  - **更新**：模型 OTA 更新与回滚；
  - **安全**：提示注入对端侧 Agent 同样存在，见 [提示注入与防护](1066_LM_Prompt_Injection.md)。

## Reference

  - [Apple MLX](https://github.com/ml-explore/mlx)
  - [MediaPipe LLM
    Inference](https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference)
  - [ExecuTorch](https://pytorch.org/executorch/)
  - [MLC LLM](https://llm.mlc.ai/)
  - [Qualcomm AI Hub](https://aihub.qualcomm.com/)
  - [A Survey of Resource-efficient LLM and Multimodal Foundation
    Models](https://arxiv.org/abs/2401.08092)
