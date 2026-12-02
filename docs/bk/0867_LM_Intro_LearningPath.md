-----

| Title     | LM Intro LearningPath                                 |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:06:05Z`                                |
| Updated @ | `2026-12-02T13:19:31Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/867) |

-----

# 大模型学习路径

大模型领域内容庞杂，建议按**目标分层**学习：先"会用"，再"会做应用"，再"懂原理"，最后"能训练 / 优化"。本文给出一条路径，属于
[LM RoadMap](0858_LM_RoadMap.md)，各阶段的细节文章都能在 RoadMap 里找到。

## 路径总览

``` mermaid
flowchart LR
    A["阶段 1<br/>会用"] --> B["阶段 2<br/>做应用"]
    B --> C["阶段 3<br/>懂原理"]
    C --> D["阶段 4<br/>微调与对齐"]
    C --> E["阶段 5<br/>推理与部署优化"]
    D --> F["阶段 6<br/>预训练与前沿"]
    E --> F
```

图中：阶段 1–2 偏应用，阶段 3 是原理基础；之后按兴趣分支：偏模型（微调 → 预训练）或偏工程（推理 → 部署）。

## 阶段 1：会用（1–2 周）

目标：能熟练使用各种大模型，写出有效的提示词。

  - 体验主流模型与产品，见 [大模型相关工具](0497_LM_Tools.md)、[大模型分布图](0498_LM_map.md)；
  - 术语与概念：[大模型术语速查](0863_LM_Intro_Glossary.md)、[大模型能做什么](0873_LM_Intro_Capabilities.md)；
  - 提示词基础：[Prompt 工程基础](1063_LM_Prompt_Basics.md)；
  - 动手：[调用在线 API 入门](0885_LM_Intro_OnlineAPI.md)、[本地运行大模型
    Ollama](0883_LM_Intro_Ollama.md)。

## 阶段 2：做应用（2–4 周）

目标：做出可用的 LLM 应用。

  - RAG：[RAG](0461_LM_RAG.md)、[文档切分与
    Embedding](1073_LM_RAG_Chunking.md)；
  - Agent 与工具：[Function
    Calling](1085_LM_Agent_FunctionCalling.md)、[Agent
    架构与规划](1087_LM_Agent_Architecture.md)；
  - 项目：[入门项目 本地问答机器人](0886_LM_Intro_QAProject.md)；
  - 评测与观测：[应用评测与观测](1102_LM_App_Observability.md)。

## 阶段 3：懂原理（4–8 周）

目标：读懂模型结构与训练过程。

  - 数学与深度学习前置：[反向传播与梯度](0914_LM_Basics_Backprop.md)、[优化器 SGD 与
    Adam](0915_LM_Basics_Optimizers.md)；
  - Attention 与
    Transformer：[Attention](0210_ML_Attention.md)、[Transformer](0229_ML_Transformer.md)、[MHA
    多头注意力](0500_ML_Attention_MHA.md)；
  - 语言建模：[自回归语言建模](0902_LM_Basics_Autoregressive.md)、[词表与 Token
    化概览](0909_LM_Basics_Tokenization.md)；
  - 经典模型：[Encoder-only BERT](0893_LM_Basics_BERT.md)、[Decoder-only
    GPT](0894_LM_Basics_GPT.md)、[LLaMA](0504_LM_LLMs_LLaMA.md)；
  - 建议：用小模型从零实现一个 GPT（nanoGPT）。

## 阶段 4：微调与对齐

  - 参数高效微调：[LoRA](0406_LM_FT_LoRA.md)、[QLoRA](0567_LM_FT_QLoRA.md)、[指令微调
    SFT 实践](0962_LM_FT_SFT.md)；
  - 对齐：[大模型对齐](0568_LM_FT_Alignment.md)、[DPO 与偏好优化](0976_LM_FT_DPO.md)；
  - 工具：[LLaMA-Factory 与 Unsloth](0988_LM_FT_LLaMAFactory.md)。

## 阶段 5：推理与部署优化

  - 推理原理：[Prefill 与 Decode](0993_LM_Infer_PrefillDecode.md)、[Infer
    KVCache](0838_LM_Infer_KVCache.md)；
  - 引擎：[vLLM](1015_LM_Infer_vLLM.md)、[llama.cpp](1018_LM_Infer_LlamaCpp.md)；
  - 压缩：[量化](0312_MO_Quantization.md)、[知识蒸馏](0207_MO_KD.md)；
  - 部署：[LM Deploy](0820_LM_Deploy.md)。

## 阶段 6：预训练与前沿

  - 数据与规模：[Scaling Law
    与算力预算](0931_LM_Train_ScalingLaw.md)、[数据清洗与去重](0921_LM_Train_DataCleaning.md)；
  - 分布式训练：[数据并行与 ZeRO FSDP](0949_LM_Train_ZeROFSDP.md)、[DeepSpeed 与
    Megatron](0956_LM_Train_DeepSpeedMegatron.md)；
  - 前沿：[推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)、[Mamba
    与状态空间模型](1169_LM_Frontier_Mamba.md)。

## 学习建议

1.  **边做边学**：每个阶段都配一个小项目；
2.  **读源码**：Hugging Face Transformers、nanoGPT、vLLM；
3.  **跟进论文**：从综述入手，再读关键论文；
4.  **建立评测习惯**：任何改动都用评测集量化，见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
5.  数学补强：[Math RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)。

## Reference

  - [Andrej Karpathy - Neural Networks: Zero to
    Hero](https://karpathy.ai/zero-to-hero.html)
  - [Hugging Face NLP / LLM
    Course](https://huggingface.co/learn/llm-course)
  - [Stanford CS336 - Language Modeling from
    Scratch](https://stanford-cs336.github.io/)
