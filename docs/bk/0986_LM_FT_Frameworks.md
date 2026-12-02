-----

| Title     | LM FT Frameworks                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:40Z`                                |
| Updated @ | `2026-12-02T11:00:40Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/986) |

-----

# 微调框架对比

大模型微调有许多框架可选：从**开箱即用的 UI /
配置驱动**到**高度可定制的库**，再到**大规模分布式训练框架**。本文帮助按场景选型。属于
[LM RoadMap](0858_LM_RoadMap.md)。

## 框架一览

| 框架                       | 定位                 | 特点                                                            | 适合                                                                        |
| ------------------------ | ------------------ | ------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **LLaMA-Factory**        | 一站式微调（CLI + WebUI） | 支持上百种模型，SFT / DPO / PPO / KTO，LoRA / QLoRA / 全参；YAML 配置       | 快速上手、中文社区，见 [LLaMA-Factory 与 Unsloth](0988_LM_FT_LLaMAFactory.md)         |
| **Unsloth**              | 单卡高效微调             | 自定义 Triton kernel，**提速约 2 倍、省显存 \~70%**                       | 单卡 / 消费级 GPU                                                              |
| **Axolotl**              | 配置驱动微调             | YAML、多种数据格式、样本打包、多 GPU，对前沿方法跟进快                               | 工程化流水线，见 [TRL 与 Axolotl](0989_LM_FT_TRL.md)                               |
| **TRL（Hugging Face）**    | RLHF / 偏好优化库       | SFT / DPO / KTO / ORPO / GRPO / PPO Trainer，与 Transformers 无缝 | 自定义训练、研究                                                                  |
| **PEFT（Hugging Face）**   | PEFT 方法库           | LoRA、DoRA、Prefix、IA3 等，与 Trainer 集成                           | 任何基于 HF 的微调                                                               |
| **torchtune（PyTorch）**   | PyTorch 原生微调       | 简洁的 recipe 与配置，FSDP2，QLoRA                                    | PyTorch 用户                                                                |
| **DeepSpeed / FSDP**     | 分布式引擎              | ZeRO 分片、offload                                               | 多卡 / 大模型，见 [多卡微调 DeepSpeed](0990_LM_FT_MultiGPU.md)                       |
| **Megatron / NeMo**      | 大规模训练              | TP/PP/EP，高 MFU                                                | 大规模 SFT / RL，见 [DeepSpeed 与 Megatron](0956_LM_Train_DeepSpeedMegatron.md) |
| **OpenRLHF / veRL**      | 大规模 RLHF / GRPO    | Ray + vLLM，把 rollout 与训练分离                                    | PPO / GRPO 大规模训练                                                          |
| **ms-swift（ModelScope）** | 魔搭一站式              | 覆盖 LLM / 多模态，含 RLHF、部署                                        | 国内生态与多模态                                                                  |
| **Tinker 等托管服务**         | 云端微调 API           | 无需管集群，按用量付费                                                   | 不想管基础设施                                                                   |

表中四列：框架、定位、特点、适合。

## 选型流程

``` mermaid
flowchart TD
    A["微调需求"] --> B{"硬件？"}
    B -- "单卡 / 消费级" --> C["Unsloth 或 LLaMA-Factory（QLoRA）"]
    B -- "单机多卡" --> D{"想写代码还是配置？"}
    D -- "配置 / UI" --> E["LLaMA-Factory / Axolotl / ms-swift"]
    D -- "代码灵活" --> F["TRL + PEFT + Accelerate"]
    B -- "多机 / 超大模型" --> G["DeepSpeed ZeRO-3 / FSDP2；更大规模 Megatron / NeMo"]
    A --> H{"强化学习（PPO / GRPO）？"}
    H -- "是" --> I["TRL（小规模）/ OpenRLHF / veRL（大规模）"]
```

图中：先看硬件，再看配置驱动还是代码驱动，RL 场景另行选择。

## 对比维度

1.  **功能覆盖**：支持的模型、方法（SFT / DPO / GRPO / 多模态）、量化；
2.  **速度与显存**：Unsloth、Liger Kernel、FlashAttention、序列打包的差异显著，见
    [微调显存估算](0987_LM_FT_MemoryEstimate.md)；
3.  **易用性**：配置 vs 代码，文档与示例；
4.  **可扩展性**：多卡 / 多机、并行策略；
5.  **生态与社区**：更新速度、对新模型的首日支持；
6.  **可复现与可观测**：日志、W\&B、检查点管理；
7.  **导出与部署**：合并 LoRA、导出 GGUF / vLLM 友好格式，见
    [微调后的合并与导出](0992_LM_FT_ExportMerge.md)；
8.  **许可证与稳定性**。

## 常用的加速组件

  - **FlashAttention-2/3**、**Liger Kernel**（融合 RMSNorm / RoPE /
    交叉熵，省显存）；
  - **序列打包 + varlen attention**；
  - **梯度检查点**、**8-bit / 分页优化器**；
  - **torch.compile**；
  - **vLLM 采样**（RL 场景）。

## 建议

  - **新手 / 快速验证**：LLaMA-Factory 或 Unsloth（Colab / 单卡）；
  - **生产流水线**：Axolotl 或 TRL + Accelerate，配置与代码进版本库；
  - **大规模**：确认 DeepSpeed / FSDP / Megatron 与模型的兼容；
  - 不论框架，**先用小数据 + 小模型跑通全流程**（训练 → 合并 → 推理 → 评测）；
  - 遇到问题先看 [微调失败排查](0991_LM_FT_Troubleshooting.md)。

## Reference

  - [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)
  - [Unsloth](https://github.com/unslothai/unsloth)
  - [Axolotl](https://github.com/axolotl-ai-cloud/axolotl)
  - [TRL](https://github.com/huggingface/trl)
  - [torchtune](https://github.com/pytorch/torchtune)
  - [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) /
    [veRL](https://github.com/volcengine/verl)
  - [ms-swift](https://github.com/modelscope/ms-swift)
