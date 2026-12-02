-----

| Title     | LM Intro Glossary                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:05:41Z`                                |
| Updated @ | `2026-12-02T10:05:41Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/863) |

-----

# 大模型术语速查

读大模型论文与文档时，缩写和术语很多。本文按主题整理常用词，属于 [LM
RoadMap](0858_LM_RoadMap.md)，每条都给出一句话解释，并指向详细文章。

## 模型与架构

| 术语                          | 解释                                                                     |
| --------------------------- | ---------------------------------------------------------------------- |
| LLM                         | Large Language Model，大语言模型                                             |
| LMM / MLLM / VLM            | 多模态大模型 / 视觉语言模型，见 [VLM](0506_LM_VLM.md)                                |
| Foundation Model            | 基础模型：在大规模数据上预训练、可适配多任务的模型                                              |
| Transformer                 | 基于自注意力的网络结构，见 [Transformer](0229_ML_Transformer.md)                    |
| Decoder-only / Encoder-only | 仅解码器（GPT 类）/ 仅编码器（BERT 类）                                              |
| MoE                         | Mixture of Experts，专家混合，见 [Train MoE](0828_LM_Train_MoE.md)            |
| Token                       | 模型处理的最小文本单位（词、子词、字节），见 [词表与 Token 化概览](0909_LM_Basics_Tokenization.md) |
| Embedding                   | 把 token / 文本映射为向量，见 [Embedding](0617_ML_Op_Embedding.md)               |
| Attention / MHA / GQA       | 注意力 / 多头注意力 / 分组查询注意力                                                  |
| Context Window              | 上下文窗口：模型一次能处理的最大 token 数                                               |
| Parameters                  | 参数量，如 7B = 70 亿，见 [LLM Parameters](0502_LM_LLMs_Parameters.md)         |

表中两列：术语、解释。

## 训练与对齐

| 术语            | 解释                                                    |
| ------------- | ----------------------------------------------------- |
| Pretraining   | 预训练：在海量无标注数据上学习语言规律                                   |
| SFT           | Supervised Fine-Tuning，有监督微调（指令微调）                    |
| PEFT / LoRA   | 参数高效微调 / 低秩适配，见 [LoRA](0406_LM_FT_LoRA.md)            |
| RLHF / RLAIF  | 基于人类 / AI 反馈的强化学习                                     |
| DPO           | Direct Preference Optimization，直接偏好优化                 |
| Reward Model  | 奖励模型：给回答打分                                            |
| Alignment     | 对齐：让模型行为符合人类意图与价值观，见 [大模型对齐](0568_LM_FT_Alignment.md) |
| Scaling Law   | 损失随参数 / 数据 / 算力的幂律关系                                  |
| Epoch / Batch | 训练轮数 / 批大小                                            |
| Checkpoint    | 训练过程保存的模型状态                                           |
| ZeRO / FSDP   | 分布式训练中对优化器状态 / 梯度 / 参数分片                              |

## 推理与部署

| 术语                        | 解释                                                            |
| ------------------------- | ------------------------------------------------------------- |
| Inference                 | 推理：用训练好的模型生成输出                                                |
| Prefill / Decode          | 预填充（并行处理提示）/ 解码（逐 token 生成）                                   |
| KV Cache                  | 缓存已计算的 K、V，避免重复计算，见 [Infer KVCache](0838_LM_Infer_KVCache.md) |
| TTFT / TPOT               | 首 token 延迟 / 每输出 token 耗时                                     |
| Throughput                | 吞吐：单位时间处理的 token 数                                            |
| Batching                  | 批处理：多个请求合并计算                                                  |
| Quantization              | 量化：用低比特表示权重 / 激活，见 [量化](0312_MO_Quantization.md)              |
| Speculative Decoding      | 投机解码：小模型起草、大模型验证                                              |
| vLLM / TGI / TensorRT-LLM | 常用推理引擎                                                        |
| GGUF                      | llama.cpp 使用的模型文件格式                                           |

## 使用与应用

| 术语                          | 解释                                                          |
| --------------------------- | ----------------------------------------------------------- |
| Prompt                      | 提示词：给模型的输入指令与上下文                                            |
| System Prompt               | 系统提示：设定角色与规则                                                |
| Few-shot / Zero-shot        | 给少量示例 / 不给示例                                                |
| CoT                         | Chain-of-Thought，思维链                                        |
| In-context Learning         | 上下文学习：仅靠提示内的示例学会任务                                          |
| RAG                         | 检索增强生成，见 [RAG](0461_LM_RAG.md)                              |
| Agent                       | 能规划、调用工具完成任务的智能体                                            |
| Function Calling / Tool Use | 模型输出结构化调用外部工具                                               |
| MCP                         | Model Context Protocol，工具 / 上下文接入协议                         |
| Hallucination               | 幻觉：生成看似合理但不真实的内容                                            |
| Temperature / Top-p         | 采样温度 / 核采样，见 [采样策略 Top-k Top-p](0905_LM_Basics_Sampling.md) |
| Guardrails                  | 护栏：输入输出的安全过滤                                                |

## 评估

| 术语            | 解释                            |
| ------------- | ----------------------------- |
| Perplexity    | 困惑度，衡量语言模型对文本的预测能力            |
| Benchmark     | 基准测试集（MMLU、GSM8K、HumanEval 等） |
| LLM-as-Judge  | 用大模型当评委                       |
| Arena         | 人类盲测对战排名                      |
| Contamination | 评测数据泄漏进训练集                    |

更多指标见 [LLMs Metrics](0503_LM_LLMs_Metrics.md)。

## Reference

  - [Hugging Face
    Glossary](https://huggingface.co/docs/transformers/glossary)
  - [A Survey of Large Language
    Models](https://arxiv.org/abs/2303.18223)
