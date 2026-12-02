-----

| Title     | LM Frontier SmallModels                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:45Z`                                 |
| Updated @ | `2026-12-02T12:52:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1176) |

-----

# 小模型新进展

**小语言模型（SLM）**在 2024–2025 年出现了质的飞跃：1B–8B 模型在许多任务上达到上一代数十 B / 百 B
模型水平，可在手机、笔记本、单卡上运行。本文总结推动这一进展的**关键技术与代表模型**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，基础见 [小模型 SLM](1031_LM_Compress_SLM.md)。

## 为什么小模型快速变强

``` mermaid
flowchart TD
    A["小模型进步"] --> B["数据：高质量 / 合成 / 过滤 / 教科书式"]
    A --> C["训练量：远超 Chinchilla 的过训练（10T–36T token）"]
    A --> D["蒸馏：大模型教小模型（logits、推理轨迹）"]
    A --> E["架构与配方：GQA、权重共享、深窄结构、QK-Norm、局部:全局注意力、MoE 小型化"]
    A --> F["后训练：SFT + 偏好优化 + RLVR 推理强化"]
    A --> G["推理时扩展：思考预算、自洽采样、工具与 RAG"]
```

图中：小模型的提升是数据、训练量、蒸馏、结构与后训练多因素叠加的结果。

### 1\. 过训练：用算力换推理成本

Chinchilla 最优训练 token 数约
$D^\*\\approx20N$。若考虑**推理成本总量**，应让**小模型训练远超此量**（总成本
= 训练 + 推理 × 请求量）：

| 模型                  | 参数      | 训练 token      | $D/N$  |
| ------------------- | ------- | ------------- | ------ |
| Chinchilla 最优       | —       | —             | ≈ 20   |
| LLaMA-2 7B          | 7B      | 2T            | ≈ 290  |
| LLaMA-3 8B          | 8B      | 15T           | ≈ 1900 |
| Qwen2.5 / Qwen3 小尺寸 | 0.5B–8B | 18T / **36T** | 数千–数万  |
| Gemma 3（1B–27B）     | —       | 2T–14T        | —      |
| SmolLM3 3B          | 3B      | 11T           | ≈ 3700 |
| Phi-4-mini          | 3.8B    | 5T            | ≈ 1300 |

表中四列：模型、参数、训练 token、$D/N$。见 [Chinchilla
最优配比](0932_LM_Train_Chinchilla.md)、[Epoch
与过训练](0934_LM_Train_Overtraining.md)。小模型到了数万 $D/N$
仍在提升（但边际递减），所以\*\*"小模型 + 极多数据"成为主流配方\*\*。

### 2\. 数据质量与合成数据

  - **Phi 系列**：**"教科书级"数据**（过滤的高教育价值网页 + LLM 合成的教科书 / 习题）使 3.8B–14B
    在推理与代码上超越大得多的模型，见 [合成数据](0923_LM_Train_SyntheticData.md)；
  - **FineWeb-Edu / DCLM / Nemotron-CC**：用**分类器筛选高教育价值网页**，同样 token
    数下显著提升基准分；
  - **SmolLM2/3**：开放配方（FineWeb-Edu、DCLM、Stack-Edu 代码、数学数据
    FineMath），多阶段混合调度（后期提高高质量数据比例）；
  - **Qwen3 的多阶段预训练**：通用 → 推理 / STEM / 代码强化 → 长上下文，见
    [数据清洗与去重](0921_LM_Train_DataCleaning.md)、[数据混合与领域适配](0965_LM_FT_DomainAdaptation.md)；
  - **合成推理数据**：用强推理模型生成长 CoT 解答，用于训练小模型（蒸馏），见
    [蒸馏式对齐](0985_LM_FT_DistillAlignment.md)。

### 3\. 蒸馏与剪枝

  - **logits 蒸馏**：**Gemma 2 / 3** 的小模型在预训练阶段即用大教师（数千亿 token
    级别）蒸馏；**Llama 3.2 1B / 3B**：从 Llama 3.1 8B 结构化剪枝 +
    8B/70B logits 蒸馏；
  - **Minitron / Nemotron-Nano**：剪枝 + 蒸馏，训练 token 降 40×；
  - **推理蒸馏**：**DeepSeek-R1-Distill-Qwen /
    Llama（1.5B–70B）**、OpenThinker、Light-R1、s1——用 R1 的长 CoT
    数据微调小模型，1.5B 在 AIME / MATH 上超过早期大模型；见
    [蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)、[层剪枝与深度压缩](1035_MO_Pruning_LLM_LayerPruning.md)。

### 4\. 结构与配方的创新

  - **GQA / MQA、权重绑定（Tied embedding）**：小模型中嵌入层占比大，共享输入输出嵌入节省参数；
  - **深而窄 vs 浅而宽**：MobileLLM（\< 1B）发现**更深更窄**的结构在小规模更优；
  - **局部 : 全局注意力交错**（Gemma 3：5 : 1，滑动窗口 1024）大幅减 KV；
  - **QK-Norm、更好的初始化 / 优化器**（Muon、WSD 学习率调度）见
    [学习率调度与预热](0942_LM_Train_LRSchedule.md)；
  - **MoE 的小型化**：**Qwen3-30B-A3B（3B 激活）、gpt-oss-20b（3.6B
    激活）**、OLMoE、Granite-MoE——"小激活参数 + 大总参数"在端侧 / 单卡有优势，见 [MoE
    新进展](1170_LM_Frontier_MoE.md)；
  - **混合 / 线性架构**：Falcon-H1、Granite 4.0 Nano（Mamba 混合）、LFM2（Liquid，短卷积 +
    注意力混合，端侧优化），见 [混合架构 Jamba](1177_LM_Frontier_HybridArchitecture.md)；
  - **多 Token 预测**，见 [多 Token
    预测](1175_LM_Frontier_MultiTokenPrediction.md)；
  - **BitNet b1.58（三值权重）**、2-bit 原生训练：用 {-1,0,1} 权重在训练阶段就为低比特设计，**BitNet
    b1.58 2B4T** 开源，端侧能效极高（需从头训练），见 [AQLM 与 QuIP
    低比特](1027_MO_Quantization_LLM_AQLMQuIP.md)。

### 5\. 后训练与"小模型会推理"

  - 大规模 **SFT + DPO / 在线偏好优化**；
  - **RLVR（GRPO）**：对小模型直接做数学 / 代码强化，**Qwen3
    小尺寸、Phi-4-reasoning（14B）、Phi-4-mini-reasoning（3.8B）、SmolLM3（可切换思考模式）、DeepSeek-R1-Distill、Qwen3-4B-Thinking-2507**
    在数学 / 代码上大幅领先同尺寸前代，见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md)；
  - **混合思考 / 非思考模式切换**（Qwen3、SmolLM3）；
  - **工具调用 / Agent 能力下放**到小模型：函数调用微调、**xLAM、Hammer、ToolACE**，见 [Function
    Calling](1085_LM_Agent_FunctionCalling.md)。

## 代表模型（2025，量级）

| 系列                                                                                              | 规模                                         | 特点                                                                         |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------- |
| **Qwen3 / Qwen3-2507（0.6B–32B 稠密，MoE）**                                                         | 0.6B / 1.7B / 4B / 8B…                     | 36T token，思考 / 非思考混合，多语言 119 种，强推理与 Agent                                  |
| **Gemma 3 / 3n**                                                                                | 270M / 1B / 4B / 12B / 27B；3n：2B / 4B 有效参数 | 多模态（4B+）、128K 上下文、局部:全局注意力；**3n** 为端侧（MatFormer 嵌套 + Per-Layer Embeddings） |
| **Llama 3.2 / 3.3**                                                                             | 1B / 3B                                    | 剪枝 + 蒸馏，端侧；官方支持量化版（SpinQuant / QLoRA）                                      |
| **Phi-4 系列（mini 3.8B、14B、reasoning）**                                                           | 3.8B–14B                                   | 合成数据驱动，强推理 / 数学                                                            |
| **SmolLM3 / SmolLM2**                                                                           | 135M–3B                                    | **完全开放**数据与训练细节，双模式推理，128K                                                 |
| **OLMo 2 / OLMoE**                                                                              | 1B–32B                                     | **完全开放**（数据 / 代码 / 日志 / 检查点）                                               |
| **MiniCPM 4 / MiniCPM-V**                                                                       | 0.5B–8B                                    | 端侧优化：稀疏注意力、系统级加速，见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)                     |
| **LFM2（Liquid AI）**                                                                             | 350M–2.6B                                  | 混合短卷积 + 注意力，CPU 端侧极快                                                       |
| **Granite 4.0（IBM）**                                                                            | Nano 350M / 1B；Micro / Tiny / Small        | Mamba-2 混合 + MoE，企业友好                                                      |
| **Mistral Small / Ministral（3B / 8B）、Hunyuan 小尺寸、GLM-4-9B、InternLM3-8B、Yi、DeepSeek-R1-Distill** | —                                          | 各厂小尺寸系列                                                                    |
| **BitNet b1.58 2B4T（微软）**                                                                       | 2B                                         | 原生 1.58 bit 权重                                                             |

表中三列：系列、规模、特点。

## 能力边界（更新）

| 任务                           | 小模型（≤ 8B）现状                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **数学 / 代码（带推理）**             | **已逼近或超过早期 GPT-4 级**（MATH、AIME 经 RL / 蒸馏大幅提升）；难题与长证明仍落后                                                       |
| **指令遵循 / 对话 / 摘要 / 抽取 / 分类** | 微调后可达高水平，往往足够生产使用                                                                                             |
| **工具调用 / 简单 Agent**          | 可用，复杂多步规划弱于大模型                                                                                                |
| **多语言**                      | Qwen3 / Gemma 3 覆盖广，低资源语言仍弱                                                                                   |
| **世界知识 / 事实问答**              | **仍是短板**（参数容量决定），需 RAG；SimpleQA 等差距大，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)                             |
| **长上下文**                     | 支持 128K，但**有效使用质量**较差，见 [长上下文评测](1148_LM_Eval_LongContext.md)                                                 |
| **多模态**                      | 小 VLM（Qwen2.5-VL-3B、InternVL 1–2B、SmolVLM、Gemma 3 4B）可用，见 [Qwen-VL 与 InternVL](1119_LM_VLM_QwenVLInternVL.md) |
| **安全 / 对齐鲁棒性**               | 小模型更易被越狱，需外部护栏，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)                                                      |

表中两列：任务、小模型（≤ 8B）现状。

**核心规律**：**能力（推理 / 语言 / 格式）可以被压进小模型，知识容量不行**——因此"小模型 + 检索 / 工具"是主流部署形态。

## 端侧与系统层进展

  - **量化**：INT4（AWQ / GPTQ / GGUF Q4）、QAT（Gemma 3 QAT 版本：INT4 保持接近 BF16
    质量）、**SpinQuant**（Llama 3.2）；4B INT4 约 2.5GB，见 [GPTQ 与
    AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)、[GGUF 与
    llama.cpp](1024_MO_Quantization_LLM_GGUF.md)；
  - **端侧运行时**：llama.cpp、MLX、ExecuTorch、MediaPipe LLM /
    LiteRT-LM、MLC、ONNX Runtime GenAI、各厂商 NPU SDK，见
    [端侧与手机部署](1043_LM_Deploy_Mobile.md)、[CPU 与 NPU
    推理](1045_LM_Deploy_CPUNPU.md)；
  - **设备厂商内置**：Apple Foundation Models（约 3B 端侧）、Gemini
    Nano（AICore）、Windows Phi Silica / Copilot+ PC；
  - **投机解码 / 小草稿模型**：小模型作大模型草稿，见 [投机解码 Medusa
    EAGLE](1009_LM_Infer_MedusaEAGLE.md)；
  - **级联与路由**：端云协同，简单请求本地处理，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)。

## 选型与实践建议

1.  **先定义任务与硬件**，在候选（如 Qwen3-4B / Gemma 3 4B / Phi-4-mini / Llama 3.2 3B
    / SmolLM3）上用**自有评测集**测试，见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
2.  **垂直任务微调小模型**（LoRA / QLoRA）常能打败通用大模型，见
    [领域模型构建流程](0969_LM_FT_DomainModel.md)、[LoRA
    秩与目标层选择](0972_LM_FT_LoRARank.md)；
3.  需要知识 → **RAG**；需要推理 → 选带推理强化的小模型并设置思考预算；需要工具 → 选工具调用能力强的版本；
4.  **量化后重评**（尤其推理与长上下文），见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
5.  关注**许可证**（Apache-2.0 / MIT / Gemma 条款 / Llama 社区许可），见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
6.  **回退机制**：低置信度升级到大模型；
7.  复现 / 学习：**SmolLM3、OLMo 2** 的完全开放配方与
    [预训练复现与小模型实验](0959_LM_Train_SmallPretrain.md)。

## 趋势

  - **"能力密度"（Densing Law）**：同等能力所需参数量约每 3.5 个月减半（清华等提出的观察），小模型持续逼近大模型；
  - **更强的端侧**（NPU 算力 + 4B INT4 + 稀疏 / 混合架构）；
  - **专用小模型群 + 路由**取代单一巨型模型（"Agent 用小模型"的论点，NVIDIA *Small Language
    Models are the Future of Agentic AI*）；
  - **原生低比特 / 三值训练**与专用硬件；
  - **持续学习 / 个性化微调在端侧**。

## Reference

  - [Textbooks Are All You Need
    (phi-1)](https://arxiv.org/abs/2306.11644) / [Phi-4 Technical
    Report](https://arxiv.org/abs/2412.08905)
  - [Gemma 3 Technical Report](https://arxiv.org/abs/2503.19786)
  - [Qwen3 Technical Report](https://arxiv.org/abs/2505.09388)
  - [SmolLM2: When Smol Goes Big](https://arxiv.org/abs/2502.02737)
  - [MobileLLM](https://arxiv.org/abs/2402.14905)
  - [Densing Law of LLMs](https://arxiv.org/abs/2412.04315)
  - [Small Language Models are the Future of Agentic
    AI](https://arxiv.org/abs/2506.02153)
  - [BitNet b1.58 2B4T](https://arxiv.org/abs/2504.12285)
