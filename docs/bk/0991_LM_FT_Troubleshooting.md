-----

| Title     | LM FT Troubleshooting                                 |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:59Z`                                |
| Updated @ | `2026-12-02T11:00:59Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/991) |

-----

# 微调失败排查

微调"跑不起来"或"跑完效果不对"是常态。本文按**症状 → 原因 → 对策**整理常见问题。属于 [LM
RoadMap](0858_LM_RoadMap.md)，训练监控的通用方法见
[训练监控与排错](0952_LM_Train_Monitoring.md)。

## 排查思路

``` mermaid
flowchart TD
    A["现象"] --> B{"训练能启动？"}
    B -- "否" --> C["环境 / 显存 / 配置问题"]
    B -- "是" --> D{"loss 正常下降？"}
    D -- "否（NaN / 不降 / 震荡）" --> E["数据 / 超参 / 精度问题"]
    D -- "是" --> F{"推理效果好？"}
    F -- "否" --> G["模板 / 过拟合 / 数据质量 / 评测问题"]
    F -- "是" --> H["检查回归与部署一致性"]
```

图中：按"启动 → 训练 → 推理效果"三层逐级定位，先排除便宜的原因。

## 1\. 启动与显存

| 症状                                 | 原因              | 对策                                                                                                          |
| ---------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------- |
| `CUDA out of memory`               | 批 / 序列 / 模型过大   | 减微批 + 梯度累积；缩短 `max_len`；开启梯度检查点；用 QLoRA / 8 bit 优化器；ZeRO / offload，见 [微调显存估算](0987_LM_FT_MemoryEstimate.md) |
| OOM 只在个别步                          | 超长样本 / 碎片       | 截断或过滤超长；`PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`                                                  |
| 加载模型 OOM（CPU）                      | 一次性读全权重         | `low_cpu_mem_usage`、`device_map`、safetensors 分片                                                             |
| `bitsandbytes` / `flash-attn` 编译失败 | CUDA / 驱动版本不匹配  | 对齐 PyTorch、CUDA、库版本；使用预编译 wheel                                                                             |
| 多卡 hang                            | NCCL / 网络       | `NCCL_DEBUG=INFO`，见 [通信 NCCL 与拓扑](0957_LM_Train_NCCL.md)                                                    |
| `pad_token` 缺失报错                   | Tokenizer 无 pad | `tokenizer.pad_token = tokenizer.eos_token`（注意后果，见下）                                                        |

表中三列：症状、原因、对策。

## 2\. 训练过程异常

| 症状                      | 原因                                      | 对策                                                             |
| ----------------------- | --------------------------------------- | -------------------------------------------------------------- |
| **loss = NaN / inf**    | 学习率过大；FP16 溢出；数据含异常；除零                  | 降 LR；改 BF16；检查数据；梯度裁剪，见 [梯度裁剪与数值稳定](0953_LM_Train_GradClip.md) |
| **loss 不下降**            | LR 太小 / 太大；labels 全被 mask；冻结了错误参数；数据噪声大 | 检查 labels 是否为 $-100$；先在 10 条数据上过拟合；检查可训练参数量                    |
| **loss 初始就很低（接近 0）**    | 标签泄漏 / prompt 也在算 loss 且重复              | 检查 mask 与模板                                                    |
| **loss 一开始很高（\>10）**    | 模板或 tokenizer 与模型不匹配                    | 核对对话模板、特殊 token                                                |
| **loss 震荡 / 突刺**        | LR 大、批小、脏数据                             | 减小 LR、加大批、预热；见 [Loss Spike 排查](0954_LM_Train_LossSpike.md)     |
| **训练 loss 降，验证 loss 升** | 过拟合                                     | 减 epoch / LoRA 秩、加数据、加 dropout、早停                              |
| **梯度范数异常大**             | 脏样本 / 精度                                | 裁剪；定位异常样本                                                      |
| **显存逐步上涨**              | 保留了计算图（如累加 `loss` 而非 `loss.item()`）     | 修正日志代码                                                         |

表中三列：症状、原因、对策。

## 3\. 训练 OK 但效果差

| 症状               | 原因                                  | 对策                                                             |
| ---------------- | ----------------------------------- | -------------------------------------------------------------- |
| **生成停不下来 / 重复**  | 训练时没有 EOS；`pad=eos` 导致 EOS 被 mask 掉 | 确保模板结尾有 EOS，且 EOS 参与 loss；使用独立 pad token                       |
| **输出带多余模板标记**    | 推理模板与训练不一致                          | 统一 `apply_chat_template`                                       |
| **和基座差不多 / 没学会** | LR 太小、epoch 太少、LoRA 没覆盖关键层、数据太少     | 提高 LR / 秩；覆盖所有线性层，见 [LoRA 秩与目标层选择](0972_LM_FT_LoRARank.md)     |
| **通用能力下降**       | 灾难性遗忘                               | 混入通用数据、降 LR，见 [灾难性遗忘](0964_LM_FT_Forgetting.md)                |
| **风格对但事实错 / 幻觉** | 数据含错误；微调不能可靠注入新知识                   | 清洗数据；知识类用 RAG，见 [RAG 与微调的取舍](1084_LM_RAG_VsFineTuning.md)      |
| **过度拒答 / 过度道歉**  | 数据中拒答样本过多                           | 平衡数据                                                           |
| **中文 / 多语言乱码**   | 词表覆盖不足、字节回退                         | 检查 tokenizer，必要时扩词表，见 [词表扩展与中文化](0968_LM_FT_VocabExtension.md) |
| **长文本变差**        | 训练长度短于推理长度                          | 做长上下文微调，见 [长上下文微调](0967_LM_FT_LongContext.md)                  |
| **合并后效果差异**      | LoRA 合并到量化模型 / dtype 不一致            | 先合并到 BF16 再量化，见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)         |
| **评测提升但体验不佳**    | 评测泄漏 / 指标不对                         | 人工抽检、独立评测集，见 [基准污染](1153_LM_Eval_Contamination.md)             |

表中三列：症状、原因、对策。

## 4\. 必做的体检（开训前）

1.  **看一眼真实输入**：打印 `tokenizer.decode(input_ids)` 与 `labels` 中不为 $-100$
    的部分，确认模板与 mask 正确；
2.  **过拟合小批**：用 10–50 条样本训练，loss 应迅速接近 0；
3.  **可训练参数量**：`model.print_trainable_parameters()` 是否符合预期；
4.  **学习率与批大小**：核对全局批；
5.  **dtype**：BF16 / 量化设置；
6.  **保存与加载 round-trip**：保存后重新加载，推理一致；
7.  **固定一批提示做检查点对比**。

## 5\. 记录与复现

  - 固定随机种子与依赖版本；
  - 记录配置、数据哈希、代码 commit；
  - 使用 W\&B / TensorBoard，保存 loss、梯度范数、学习率、吞吐；
  - 问题复现最小化：缩小到单卡 / 小数据 / 短序列。

## Reference

  - [Hugging Face Transformers
    Troubleshooting](https://huggingface.co/docs/transformers/troubleshooting)
  - [LLaMA-Factory FAQ](https://github.com/hiyouga/LLaMA-Factory/issues)
  - [Unsloth FAQ](https://docs.unsloth.ai/get-started/unsloth-notebooks)
  - [A Recipe for Training Neural
    Networks](https://karpathy.github.io/2019/04/25/recipe/)
