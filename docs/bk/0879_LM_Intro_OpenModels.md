-----

| Title     | LM Intro OpenModels                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:12Z`                                |
| Updated @ | `2026-12-02T10:12:12Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/879) |

-----

# 主流开源模型家族

开放权重模型是大模型生态的重要支柱。本文按**家族**梳理主流模型的特点与适用场景（具体版本迭代快，仅给方向）。属于 [LM
RoadMap](0858_LM_RoadMap.md)，许可证见
[模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)，国内生态见
[国产大模型概览](0869_LM_Intro_ChineseLLMs.md)。

## 家族概览

| 家族                                                      | 机构                     | 规模范围              | 特点                                             |
| ------------------------------------------------------- | ---------------------- | ----------------- | ---------------------------------------------- |
| **LLaMA**                                               | Meta                   | 1B–405B           | 开放权重的标杆，生态最丰富，见 [LLaMA](0504_LM_LLMs_LLaMA.md) |
| **Qwen**                                                | 阿里                     | 0.5B–72B+，含 MoE   | 中英双语强，系列完整（代码、数学、VL、Audio、Omni），许可友好           |
| **DeepSeek**                                            | DeepSeek               | V3 / R1（MoE，数百 B） | 高性价比、推理模型 R1、MLA 与 FP8 训练；有蒸馏小模型               |
| **Mistral / Mixtral**                                   | Mistral AI             | 7B–123B，MoE       | 小而强，Mixtral 是早期成功的开源 MoE                       |
| **Gemma**                                               | Google                 | 2B–27B            | 与 Gemini 同源技术，轻量，多模态版本                         |
| **Phi**                                                 | Microsoft              | 约 3B–14B          | 靠高质量合成数据训练的小模型，适合端侧                            |
| **GLM / ChatGLM**                                       | 智谱 / 清华                | 6B–130B           | 中文对话与工具调用                                      |
| **InternLM**                                            | 上海 AI Lab              | 7B–20B+           | 长上下文、多模态 InternVL                              |
| **Yi / Baichuan / MiniCPM**                             | 零一 / 百川 / 面壁           | 小到中               | 其中 MiniCPM 专注端侧                                |
| **Falcon / OLMo / Pythia**                              | TII / AI2 / EleutherAI | 多种                | OLMo、Pythia 等**完全开放**数据与代码，利于研究                |
| **StarCoder / CodeLlama / Qwen-Coder / DeepSeek-Coder** | 多家                     | 多种                | 代码专用                                           |

表中四列：家族、机构、规模范围、特点。

## 共同的架构趋势

绝大多数新模型沿用 LLaMA 式的 **Decoder-only Transformer**：

  - 归一化：**RMSNorm**，见 [RMSNorm](0891_LM_Basics_RMSNorm.md)；
  - 位置编码：**RoPE**，见 [RoPE 与 ALiBi](0896_LM_Basics_RoPE.md)；
  - 激活：**SwiGLU**，见 [FFN 与 SwiGLU](0889_LM_Basics_FFNSwiGLU.md)；
  - 注意力：**GQA**（或 MLA），见 [MQA 与 GQA](0897_LM_Basics_GQA.md)；
  - 新方向：**MoE**（Mixtral、DeepSeek、Qwen-MoE），见 [Train
    MoE](0828_LM_Train_MoE.md)。

## 命名与版本

名字里的后缀有固定含义：

| 后缀                                  | 含义                                     |
| ----------------------------------- | -------------------------------------- |
| `-Base`                             | 仅预训练，适合继续训练                            |
| `-Instruct` / `-Chat`               | 经 SFT + 对齐，适合直接对话                      |
| `-VL` / `-Vision`                   | 多模态（图文）                                |
| `-Coder` / `-Math`                  | 代码 / 数学专用                              |
| `-AWQ` / `-GPTQ` / `-GGUF` / `-FP8` | 量化后的权重，见 [量化](0312_MO_Quantization.md) |
| `7B` / `70B` / `8x7B`               | 参数量；`8x7B` 表示 8 个 7B 专家（MoE）           |
| `32k` / `128k`                      | 上下文长度                                  |

表中两列：后缀、含义。

## 选择建议

| 场景           | 推荐方向                                                                      |
| ------------ | ------------------------------------------------------------------------- |
| 通用对话、最大开放能力  | LLaMA 最新大版本 / Qwen 大版本 / DeepSeek                                         |
| 中文场景         | Qwen、DeepSeek、GLM、InternLM                                                |
| 推理 / 数学 / 代码 | DeepSeek-R1 系列、Qwen 推理版本、Qwen-Coder                                       |
| 端侧 / 小设备     | Phi、Gemma 小尺寸、MiniCPM、Qwen 小尺寸，见 [端侧与手机部署](1032_LM_Deploy_Mobile.md)      |
| 学术研究 / 完全开放  | OLMo、Pythia                                                               |
| RAG 向量       | BGE、GTE 等 Embedding 模型，见 [Embedding 模型选型](1067_LM_RAG_EmbeddingModels.md) |

表中两列：场景、推荐方向。

## 获取与使用

  - 在 Hugging Face / ModelScope 下载，见 [Hugging Face
    生态入门](0881_LM_Intro_HuggingFace.md)、[模型下载与缓存管理](0882_LM_Intro_ModelDownload.md)；
  - 本地快速运行：Ollama / llama.cpp，见 [本地运行大模型
    Ollama](0883_LM_Intro_Ollama.md)；
  - 生产部署：vLLM / SGLang，见 [vLLM](1004_LM_Infer_vLLM.md)。

## Reference

  - [Hugging Face Models](https://huggingface.co/models)
  - [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783)
  - [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)
  - [Qwen2.5 Technical Report](https://arxiv.org/abs/2412.15115)
