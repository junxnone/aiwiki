-----

| Title     | LM Intro Vendors                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:06:09Z`                                |
| Updated @ | `2026-12-02T13:19:33Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/868) |

-----

# 主流厂商与模型生态

大模型生态由**模型厂商、云平台、开源社区、芯片与基础设施、应用层**构成。了解主要参与者及其产品线，有助于选型与跟进动态。属于 [LM
RoadMap](0858_LM_RoadMap.md)，国内模型见
[国产大模型概览](0869_LM_Intro_ChineseLLMs.md)。

## 模型厂商

| 厂商                                     | 代表模型                      | 特点                                            |
| -------------------------------------- | ------------------------- | --------------------------------------------- |
| OpenAI                                 | GPT-4o、o1 / o3、GPT-4.1    | 综合能力强，推理模型领先，API 生态成熟                         |
| Anthropic                              | Claude 系列                 | 长上下文、编码与 Agent 能力强，重视安全                       |
| Google                                 | Gemini、Gemma（开放权重）        | 原生多模态、超长上下文，TPU 自研                            |
| Meta                                   | LLaMA 系列                  | 开放权重的代表，生态庞大，见 [LLaMA](0504_LM_LLMs_LLaMA.md) |
| Mistral AI                             | Mistral、Mixtral、Codestral | 欧洲，高效小模型与 MoE                                 |
| xAI                                    | Grok                      | 实时信息整合                                        |
| Microsoft                              | Phi 系列                    | 高质量数据训练的小模型                                   |
| 阿里云                                    | Qwen（通义千问）                | 开放权重，多尺寸与多模态，中文强                              |
| DeepSeek                               | V3、R1                     | 低成本训练与推理模型，MoE + MLA                          |
| 智谱 / Moonshot / MiniMax / 百度 / 字节 / 腾讯 | GLM、Kimi、abab、文心、豆包、混元    | 国产主要玩家                                        |

表中三列：厂商、代表模型、特点。具体型号更新极快，以官方发布为准。

## 平台与聚合

  - **云厂商**：Azure OpenAI、AWS Bedrock、Google Vertex AI、阿里百炼、火山方舟、腾讯混元 API
    等，提供托管模型与企业合规；
  - **模型聚合 / 网关**：OpenRouter、LiteLLM、One API，统一接口调用多模型；
  - **开源社区**：Hugging Face（模型、数据集、Spaces）、ModelScope（魔搭）、Ollama 库，见
    [Hugging Face 生态入门](0881_LM_Intro_HuggingFace.md)。

## 基础设施

| 层次    | 代表                                                                                              |
| ----- | ----------------------------------------------------------------------------------------------- |
| 算力芯片  | NVIDIA（H100 / B200）、AMD（MI300）、Intel（Gaudi）、Google TPU、华为昇腾、寒武纪                                 |
| 训练框架  | PyTorch、JAX、DeepSpeed、Megatron-LM，见 [DeepSpeed 与 Megatron](0956_LM_Train_DeepSpeedMegatron.md)  |
| 推理引擎  | vLLM、SGLang、TensorRT-LLM、llama.cpp，见 [推理引擎选型](1021_LM_Infer_EngineSelection.md)                 |
| 向量数据库 | Milvus、Qdrant、pgvector、Pinecone，见 [向量数据库](1074_LM_RAG_VectorDB.md)                              |
| 应用框架  | LangChain、LlamaIndex、Dify、AutoGen，见 [LangChain 与 LlamaIndex](1099_LM_App_LangChain.md)          |
| 评测    | OpenCompass、lm-evaluation-harness、Arena，见 [HELM 与 OpenCompass](1147_LM_Eval_HELMOpenCompass.md) |

表中两列：层次、代表。

## 观察生态的方法

1.  关注**榜单与盲测**（Arena）而非单一论文数据；
2.  关注**开放权重的迭代速度**，每隔数月能力追平上一代闭源模型；
3.  关注**成本曲线**：同等能力的 API 价格持续快速下降；
4.  关注**标准化**：OpenAI 兼容 API、MCP、ONNX / GGUF，降低迁移成本。

## Reference

  - [Hugging Face Models](https://huggingface.co/models)
  - [LMSYS Chatbot Arena](https://lmarena.ai/)
  - [OpenCompass
    Leaderboard](https://opencompass.org.cn/leaderboard-llm)
