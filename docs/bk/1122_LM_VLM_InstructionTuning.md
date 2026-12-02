-----

| Title     | LM VLM InstructionTuning                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:13:10Z`                                 |
| Updated @ | `2026-12-02T12:13:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1122) |

-----

# 多模态对齐与指令

预训练得到的 VLM
能"看图说话"，但还不会**遵循多样的多模态指令**，也容易**幻觉**、**违背人类偏好**。**多模态对齐**包括：视觉—语言特征对齐、**视觉指令微调**、**偏好优化
/ RL**。属于 [LM RoadMap](0858_LM_RoadMap.md)，文本对齐见 [指令微调 SFT
实践](0962_LM_FT_SFT.md)。

## 对齐的三个层次

``` mermaid
flowchart LR
    A["1 模态对齐：视觉特征 ↔ 语言空间（连接器预训练）"] --> B["2 指令对齐：视觉指令微调 SFT（会按指令做任务）"] --> C["3 偏好对齐：DPO / RLHF / RLVR（减幻觉、更有用、更安全）"]
```

图中：先让视觉能进入语言空间，再学会遵循指令，最后与人类偏好 / 可验证目标对齐。

### 1\. 模态对齐

用图文对（描述）训练投影层（冻结 ViT 与 LLM），见 [视觉编码器与投影层](1116_LM_VLM_VisionEncoder.md)。

### 2\. 视觉指令微调（Visual Instruction Tuning）

数据格式（图 + 多轮对话）：

``` json
{"image": "chart_001.png", "conversations": [
  {"from": "human", "value": "<image>\n2023 年哪个季度营收最高？"},
  {"from": "gpt", "value": "第三季度营收最高，约 4.2 亿元，较第二季度增长 12%。"}]}
```

**数据来源**：

| 方式                   | 说明                                             | 例子                                      |
| -------------------- | ---------------------------------------------- | --------------------------------------- |
| **LLM 合成（以文本标注为输入）** | GPT-4 基于 caption / 框生成对话、描述、推理                 | LLaVA-Instruct（158K）                    |
| **强 VLM 蒸馏**         | GPT-4V / Gemini / Claude / Qwen-VL 直接对图生成指令与回答 | ShareGPT4V、ALLaVA、LVIS-Instruct4V       |
| **学术数据集转指令**         | 把 VQA / OCR / 图表 / 数学数据集统一成指令格式                | The Cauldron、M3IT、MMInstruct、LLaVA-665K |
| **人工标注**             | 高质量、成本高                                        | 专家 / 众包                                 |
| **任务合成**             | 渲染合成（图表、文档、网页），答案可精确计算                         | ChartQA 合成、Chart2Code                   |
| **多图 / 视频 / 交错指令**   | 多图比较、故事、视频问答                                   | LLaVA-OneVision-Data、LLaVA-Video-178K   |

表中三列：方式、说明、例子。

**关键经验**：

  - **数据多样性与质量 \> 规模**：混合 VQA、OCR、图表、推理、对话、文本；
  - **响应格式提示**：学术 VQA 要求"单词 / 短语回答"，与对话风格冲突——LLaVA-1.5
    通过**在提示中显式声明格式**解决；
  - **混入纯文本指令**，防止语言能力退化，见 [灾难性遗忘](0964_LM_FT_Forgetting.md)；
  - **长 / 复杂回答与推理链**能提升推理能力；
  - **训练细节**：多数在 SFT 阶段**解冻 LLM**（有时也解冻 ViT 并用较小学习率）；只对**回答 token**
    算损失；2–3 个 epoch 以内；
  - 数据需要**去污染**，见 [多模态预训练数据](1121_LM_VLM_PretrainData.md)。

### 3\. 偏好对齐：减少幻觉与提升有用性

**多模态幻觉**：描述图中不存在的物体 / 属性 / 关系 / 文字，是 VLM 的核心问题，见
[多模态评测](1125_LM_VLM_Benchmarks.md)（POPE、HallusionBench、MMHal-Bench）。

| 方法                               | 思路                                                                                                                          |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **RLHF-V**                       | 人类对细粒度（片段级）幻觉做纠正标注，用 DPO 训练                                                                                                 |
| **LLaVA-RLHF**                   | 人类偏好 + 事实增强奖励模型（Fact-RLHF）                                                                                                  |
| **POVID / HA-DPO / SIMA / mDPO** | 自动构造偏好对：把图像加噪 / 故意引入幻觉的回答作为 rejected；mDPO 额外加入**图像条件偏好**，避免只依赖语言偏好                                                          |
| **RLAIF-V / MM-RLHF**            | 用开源 VLM 做 AI 反馈，可扩展，见 [RLAIF 与 Constitutional AI](0980_LM_FT_RLAIF.md)                                                      |
| **MPO（InternVL）**                | 偏好 + 质量 + 生成损失联合                                                                                                            |
| **RLVR / GRPO 视觉推理**             | 对可验证任务（数学、计数、定位、图表）用规则奖励训练：**Vision-R1、R1-V、VLM-R1、MM-Eureka、Visual-RFT、Perception-R1**，见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md) |
| **对比解码（训练无关）**                   | **VCD、OPERA、DoLa 视觉版**：推理时对比有 / 无图像（或失真图像）的分布以抑制语言先验                                                                        |

表中两列：方法、思路。

**推理时幻觉抑制**：低温度、要求"仅描述可见内容、不确定就说不确定"、让模型先列出观察再回答（visual
CoT）、事后核查（让模型验证关键事实）、用目标检测 / OCR 工具交叉验证。

## 安全对齐

  - 多模态越狱：**图像中嵌入有害指令 / 排版攻击 / 对抗扰动**绕过文本护栏；
  - 需要多模态安全数据与护栏（Llama Guard Vision、ShieldGemma 2），见
    [内容安全与护栏](1164_LM_Safety_Guardrails.md)、[红队测试与越狱](1163_LM_Safety_RedTeam.md)；
  - 隐私：拒绝识别真人身份（人脸识别）、定位私人照片拍摄地点等。

## 评估对齐效果

| 维度                | 基准 / 方法                                                   |
| ----------------- | --------------------------------------------------------- |
| **综合能力**          | MMBench、MME、MMMU、MMStar、SEED-Bench                        |
| **幻觉**            | POPE、HallusionBench、MMHal-Bench、AMBER、Object HalBench     |
| **指令遵循 / 对话**     | LLaVA-Bench（in-the-wild）、MIA-Bench、WildVision-Arena（人类偏好） |
| **OCR / 文档 / 图表** | DocVQA、ChartQA、OCRBench、TextVQA                           |
| **数学 / 推理**       | MathVista、MathVerse、MMMU-Pro                              |
| **安全**            | MM-SafetyBench、VLGuard                                    |

表中两列：维度、基准 / 方法。详见 [多模态评测](1125_LM_VLM_Benchmarks.md)，以及通用方法
[评测总览](1145_LM_Eval_MMLU.md)。

## 实践配方（开源 VLM 微调）

1.  选基座：Qwen2.5-VL / InternVL / LLaVA-OneVision（见 [Qwen-VL 与
    InternVL](1119_LM_VLM_QwenVLInternVL.md)）；
2.  准备领域指令数据（真实 + 强模型合成，**专家抽检**），混入通用多模态与文本数据；
3.  **LoRA SFT**（LLM 全线性层，ViT 冻结或小 LR LoRA），见 [LoRA
    秩与目标层选择](0972_LM_FT_LoRARank.md)、[微调框架对比](0986_LM_FT_Frameworks.md)；
4.  评测：领域集 + 通用基准回归 + 幻觉集；
5.  如需降幻觉 / 提升推理：构造偏好对做 **DPO**，或在可验证任务上做 **GRPO**；
6.  部署与监控，见
    [vLLM](1015_LM_Infer_vLLM.md)、[应用评测与观测](1102_LM_App_Observability.md)。

## Reference

  - [Visual Instruction Tuning](https://arxiv.org/abs/2304.08485)
  - [RLHF-V](https://arxiv.org/abs/2312.00849)
  - [Aligning Large Multimodal Models with Factually Augmented
    RLHF](https://arxiv.org/abs/2309.14525)
  - [mDPO](https://arxiv.org/abs/2406.11839)
  - [Vision-R1](https://arxiv.org/abs/2503.06749)
  - [POPE](https://arxiv.org/abs/2305.10355) / [Visual Contrastive
    Decoding](https://arxiv.org/abs/2311.16922)
