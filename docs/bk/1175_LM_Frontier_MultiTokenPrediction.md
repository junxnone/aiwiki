-----

| Title     | LM Frontier MultiTokenPrediction                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:41Z`                                 |
| Updated @ | `2026-12-02T12:52:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1175) |

-----

# 多 Token 预测

标准语言模型的训练目标是**预测下一个 token（NTP）**。**多 Token 预测（Multi-Token Prediction,
MTP）**让模型在每个位置**同时预测未来的多个 token**。它既是**训练辅助目标**（提升样本效率与表示质量，如
DeepSeek-V3），也能作为**推理时的原生草稿**（用于投机解码，实现无损加速）。属于 [LM
RoadMap](0858_LM_RoadMap.md)，投机解码见 [投机解码 Medusa
EAGLE](1009_LM_Infer_MedusaEAGLE.md)。

## 动机

  - **NTP 的短视性**：只优化下一个 token，模型倾向于**局部、表面**预测；对需要**前瞻 /
    规划**的任务（代码结构、推理链）监督信号弱；
  - **训练效率**：每个位置只提供一个监督信号；让每个位置预测多个未来 token，**同一前向提供更多监督**；
  - **推理加速**：训练好的多 token 头可直接做**自推测解码**，不需额外草稿模型。

## Meta 的 MTP（Gloeckle et al., 2024）

在共享主干（trunk）后接 $n$ 个**独立的输出头**，第 $k$ 个头预测位置 $t+k$ 的 token：

$$ \\mathcal{L}*{\\text{MTP}}=-\\sum*{t}\\sum\_{k=1}^{n}\\log
p\_\\theta\\big(x\_{t+k}\\mid x\_{\\le t}\\big) $$

其中：$n$ 是预测的未来 token 数（如 4）；$p\_\\theta(x\_{t+k}\\mid x\_{\\le t})$ 是第
$k$ 个头基于**同一份前缀表示**的预测。各头**并行**输出（互相独立，不依赖彼此的预测）。推理时可只用第 1
个头（普通生成），或用全部头做**自推测解码**。

``` mermaid
flowchart LR
    X["前缀 x_{≤t}"] --> T["共享主干 Transformer"] --> H1["头 1：预测 x_{t+1}"]
    T --> H2["头 2：预测 x_{t+2}"]
    T --> H3["头 3：预测 x_{t+3}"]
    T --> H4["头 4：预测 x_{t+4}"]
```

图中：主干共享，多个并行输出头分别预测后续位置；为节省显存，训练时**逐头前向 / 反传**（避免同时保存 $n$ 个词表大小的
logits）。

**结果**：模型规模越大，MTP 收益越明显（13B 以上显著）；**代码任务**（HumanEval、MBPP）大幅提升（13B 模型分别
+12% / +17% 相对提升）；**归纳头与算法推理**能力增强；**推理速度提升至 3×**（用额外头做自推测解码）；且 4 token
预测在多 epoch 训练下也不易过拟合。但**在小模型和部分自然语言基准上收益不明显甚至略负**。

## DeepSeek-V3 的 MTP（顺序依赖版本）

DeepSeek-V3 的 MTP 模块与 Meta 不同——**保持因果链**：每个深度 $k$ 的 MTP
模块把**上一深度的表示**与**对应未来 token 的嵌入**拼接，再过一个轻量
Transformer 块，用**共享的嵌入层与输出头**预测：

$$ h\_i^{k}=\\text{TRM}*k\\Big(W\_k\\big\[\\text{RMSNorm}(h\_i^{k-1})\\
;\\ \\text{RMSNorm}(\\text{Emb}(x*{i+k}))\\big\]\\Big),\\qquad
\\mathcal{L}*{\\text{MTP}}=\\frac{\\lambda}{D}\\sum*{k=1}^{D}\\mathcal{L}^{k}
$$

其中：$h\_i^{k-1}$ 是第 $k-1$ 深度在位置 $i$ 的表示（$k=1$ 时为主模型输出）；$x\_{i+k}$ 是第 $k$
个未来 token；$\[,;,\]$ 表示拼接；$W\_k$ 是投影；$\\text{TRM}\_k$ 是单层 Transformer
块；$D$ 是 MTP 深度（V3 取 $D=1$，即额外预测 1 个 token）；$\\lambda$
是损失权重。**嵌入与输出头与主模型共享**，增加参数极少（V3 的 MTP 模块约
14B，推理时可丢弃）。

要点：

  - **仅用于训练**时丢弃 MTP 模块 → 主模型照常推理，零额外开销；也可**保留作为投机解码草稿**：V3 报告第二个 token
    的**接受率 85%–90%**，生成速度（TPS）约 **1.8×**；
  - **收益**：消融显示 MTP 提升多数基准表现；"增加训练信号密度"与"让表示预先规划后续 token"；
  - **顺序因果依赖**优于 Meta 的独立并行头：后一个预测可利用前一个的信息。

## 与投机解码的关系

| 方式                                   | 说明                                                         |
| ------------------------------------ | ---------------------------------------------------------- |
| **外部小模型草稿**                          | 独立草稿模型，见 [投机解码 Medusa EAGLE](1009_LM_Infer_MedusaEAGLE.md) |
| **Medusa / EAGLE**                   | **事后**为已有模型训练额外头 / 草稿层                                     |
| **MTP 原生头**                          | **预训练时**就带有多 token 头，既当训练目标又当草稿；与目标模型**分布一致度高**，接受率高       |
| **自推测（Self-speculative）/ LayerSkip** | 用同一模型的浅层草稿，见 [早退出与动态计算](1037_LM_Compress_EarlyExit.md)     |

表中两列：方式、说明。MTP
作为草稿时，验证仍用主模型一次前向并行验证（接受规则保证与自回归分布一致，无损）。**Qwen3-Next、GLM-4.5/4.6、MiMo、DeepSeek-V3.x
等**采用 MTP 并在 vLLM / SGLang 提供原生支持。

## 变体与相关研究

  - **Better & Faster LLMs via MTP（Meta）**：开源 7B 模型；
  - **DeepSeek-V3 MTP**：深度 1，共享嵌入 / 头；
  - **MiMo（小米）**：MTP 用于推理模型的推测解码；
  - **Medusa / Hydra / EAGLE 系**：事后头，见 [投机解码 Medusa
    EAGLE](1009_LM_Infer_MedusaEAGLE.md)；
  - **Future Summary Prediction / TOP（Token Order Prediction）/
    Next-token → "belief state"**：改进的前瞻目标（预测未来 token 的摘要 / 顺序而非逐个精确
    token）；
  - **扩散语言模型**：另一种"一次预测多 token"路线，见
    [扩散语言模型](1172_LM_Frontier_DiffusionLM.md)；
  - **字节 / 块级预测（Byte Latent Transformer / patch-level 训练）**：以 patch
    为单位预测，降低序列长度；
  - **MTP 在推理 / RL 中**：为长思维链提速，见 [推理模型 o1 与
    R1](1178_LM_Frontier_ReasoningModels.md)。

## 为什么 MTP 有用（直觉与证据）

1.  **信息论视角**：序列中有些 token（"选择点"）决定后续走向，多数是"随从 token"。MTP
    让模型更关注选择点，损失更强调**对未来有影响的决策**；
2.  **表示规划**：为预测未来多个 token，隐状态需要编码更长程的信息（类似"前瞻"）；
3.  **归纳头形成更快**：提升上下文学习与算法任务；
4.  **代价**：额外头参数 / 计算（可通过共享与单层块控制）；对**小模型**，容量有限，多目标可能互相干扰。

## 训练与实现要点

  - **内存**：多头同时产生 $n$ 个 $\[B,T,V\]$ logits 开销大 → **逐头顺序前向 /
    反向**（Meta）或共享头 + 轻量块（DeepSeek）；融合交叉熵（Liger）避免物化
    logits，见 [算子融合与 Triton](1040_MO_Compile_Triton.md)；
  - **损失权重**：MTP 辅助损失权重 $\\lambda$ 常从 0.3 逐步降至 0.1（V3：前期 0.3，后期 0.1）；
  - **深度选择**：$D=1$–4；更深头预测更难、边际收益递减；
  - **与推测解码的验证**：树状草稿 + 并行验证；
  - **推理引擎**：vLLM / SGLang / TensorRT-LLM 对 MTP
    的支持（`--speculative-config` 使用模型自带的 MTP 头），见
    [vLLM](1015_LM_Infer_vLLM.md)；
  - **后训练兼容**：SFT / RL 时 MTP 头需继续训练或冻结，否则接受率会下降（分布漂移），见 [指令微调 SFT
    实践](0962_LM_FT_SFT.md)、[GRPO 与 RLVR](0977_LM_FT_GRPO.md)。

## 适用与局限

适用：

  - **大规模预训练**（尤其代码与推理数据）；
  - 需要**低延迟推理**且不想维护外部草稿模型；
  - 与 MoE / MLA / FP8 等一起构成高效训练 + 推理栈（DeepSeek-V3）。

局限：

  - 小模型 / 自然语言基准收益不稳定；
  - 独立并行头（Meta 版）对 token 间依赖建模较弱 → 接受率受限；
  - 额外训练开销与工程复杂度；
  - 微调后头与主模型漂移需要对齐维护。

## Reference

  - [Better & Faster Large Language Models via Multi-token
    Prediction](https://arxiv.org/abs/2404.19737)
  - [DeepSeek-V3 Technical Report（MTP
    章节）](https://arxiv.org/abs/2412.19437)
  - [Medusa](https://arxiv.org/abs/2401.10774) /
    [EAGLE](https://arxiv.org/abs/2401.15077)
  - [MiMo: Unlocking the Reasoning Potential of Language
    Model](https://arxiv.org/abs/2505.07608)
  - [Multi-Token Prediction Needs
    Registers](https://arxiv.org/abs/2505.10518)
  - [The Pitfalls of Next-Token
    Prediction](https://arxiv.org/abs/2403.06963)
