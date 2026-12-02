-----

| Title     | LM Compress SLM                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:15Z`                                 |
| Updated @ | `2026-12-02T11:24:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1031) |

-----

# 小模型 SLM

\*\*小语言模型（SLM, Small Language Model）\*\*通常指 0.1B–10B 参数、可在单卡 /
端侧运行的模型。随着训练数据质量与配方的进步，小模型在许多任务上已逼近几年前的大模型。属于 [LM
RoadMap](0858_LM_RoadMap.md)，前沿进展见
[小模型新进展](1176_LM_Frontier_SmallModels.md)。

## 为什么要用小模型

| 维度     | 小模型优势                                                     |
| ------ | --------------------------------------------------------- |
| 成本     | 单请求算力与显存少一个数量级，见 [推理成本估算](1014_LM_Infer_CostEstimate.md)  |
| 延迟     | TPOT 低（读取字节少）、TTFT 低                                      |
| 部署     | 单卡 / CPU / 手机 / 浏览器，见 [端侧与手机部署](1043_LM_Deploy_Mobile.md) |
| 隐私     | 数据不出设备                                                    |
| 可定制    | 微调成本低，见 [LM FT](0410_LM_FT.md)                            |
| **组合** | 作为路由前置、投机解码草稿、Agent 子任务执行者                                |

表中两列：维度、小模型优势。

## 代表模型（量级）

| 系列                      | 参数       | 特点                                                      |
| ----------------------- | -------- | ------------------------------------------------------- |
| Phi-3 / 3.5 / 4 mini    | 3.8B–14B | "教科书式"高质量 / 合成数据，推理强                                    |
| Qwen2.5 / Qwen3 小尺寸     | 0.5B–8B  | 多语言、代码、数学，生态完善                                          |
| Gemma 2 / 3             | 1B–27B   | 蒸馏训练，轻量                                                 |
| Llama 3.2               | 1B / 3B  | 端侧、剪枝 + 蒸馏                                              |
| SmolLM2 / SmolLM3       | 135M–3B  | 开放数据与配方，见 [预训练复现与小模型实验](0959_LM_Train_SmallPretrain.md) |
| MiniCPM                 | 1B–4B    | 面向端侧                                                    |
| DeepSeek-R1-Distill 小尺寸 | 1.5B–14B | 推理蒸馏，见 [蒸馏式对齐](0985_LM_FT_DistillAlignment.md)          |

表中三列：系列、参数、特点。

## 小模型强在哪里：配方

1.  **更多更好的数据（过训练）**：Chinchilla 最优只考虑训练算力，**推理成本敏感时应让小模型训练远超最优 token
    数**（LLaMA-3 8B 用 15T token，约 $D/N\\approx1900$），见 [Chinchilla
    最优配比](0932_LM_Train_Chinchilla.md)、[Epoch
    与过训练](0934_LM_Train_Overtraining.md)；
2.  **数据质量**：教育价值过滤、合成数据（Phi）、见 [合成数据](0923_LM_Train_SyntheticData.md)；
3.  **蒸馏**：用大模型 logits / 生成数据训练（Gemma、Llama 3.2），见
    [蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)；
4.  **剪枝 + 蒸馏**：从大模型结构化剪枝再蒸馏恢复（Minitron、Llama 3.2 1B/3B），见
    [层剪枝与深度压缩](1035_MO_Pruning_LLM_LayerPruning.md)；
5.  **架构细节**：GQA、SwiGLU、词表共享嵌入（权重绑定）、深而窄 vs 浅而宽的取舍；
6.  **后训练**：高质量 SFT + 偏好优化 + 针对性 RL（数学 / 代码），见 [GRPO 与
    RLVR](0977_LM_FT_GRPO.md)。

## 能力边界

| 任务类型                | 小模型表现                      |
| ------------------- | -------------------------- |
| 分类 / 抽取 / 改写 / 简单问答 | 微调后可达甚至超过大模型               |
| 工具调用 / 路由           | 良好（微调后）                    |
| 代码补全、短函数            | 中上                         |
| 数学 / 推理             | 蒸馏后的小推理模型进步显著，但难题仍落后       |
| **世界知识 / 事实记忆**     | **弱**（参数容量限制，易幻觉），需 RAG 补充 |
| 长上下文、复杂多步规划         | 较弱                         |
| 多语言（低资源）            | 较弱                         |

表中两列：任务类型、小模型表现。核心规律：**小模型擅长"能力"（语言、推理套路），不擅长"记忆"（知识）**——用检索补知识，见 [LM
RAG](0461_LM_RAG.md)。

## 使用模式

``` mermaid
flowchart LR
    Q["请求"] --> R{"路由 / 难度判断"}
    R -- "简单" --> S["小模型直接回答"]
    R -- "复杂" --> L["大模型"]
    S --> C{"置信度够？"}
    C -- "否" --> L
```

图中：先用小模型处理大部分简单请求，难题或低置信度升级到大模型，整体成本显著下降，见
[多模型路由](1055_LM_Deploy_ModelRouting.md)。

  - **专用微调**：针对单一任务微调 1–3B 模型，常能击败通用大模型；
  - **端侧助手**：本地摘要、改写、语音指令；
  - **投机解码草稿**：同系列小模型加速大模型，见 [投机解码 Medusa
    EAGLE](1009_LM_Infer_MedusaEAGLE.md)；
  - **Agent 工具层**：参数填充、分类、校验由小模型完成；
  - **数据处理**：打标、过滤、嵌入。

## 选型与评估

1.  先用目标任务**真实数据**评测几个候选（0.5B / 3B / 8B），找到"够用的最小模型"；
2.  微调后重新评测，见 [领域模型构建流程](0969_LM_FT_DomainModel.md)；
3.  结合量化（INT4）在端侧部署，见 [GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)；
4.  注意**小模型对量化更敏感**，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
5.  监控幻觉与拒答，设置回退到大模型的机制。

## Reference

  - [Phi-3 Technical Report](https://arxiv.org/abs/2404.14219)
  - [SmolLM2](https://arxiv.org/abs/2502.02737)
  - [Compact Language Models via Pruning and Knowledge Distillation
    (Minitron)](https://arxiv.org/abs/2407.14679)
  - [Small Language Models: Survey, Measurements, and
    Insights](https://arxiv.org/abs/2409.15790)
  - [MiniCPM](https://arxiv.org/abs/2404.06395)
