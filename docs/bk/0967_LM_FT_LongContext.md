-----

| Title     | LM FT LongContext                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:31Z`                                |
| Updated @ | `2026-12-02T10:52:31Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/967) |

-----

# 长上下文微调

预训练模型通常在 4K–8K 上下文上训练。要让它处理 32K、128K
甚至更长的输入，需要**长上下文扩展**：调整位置编码，并用长序列数据继续训练。属于
[LM RoadMap](0858_LM_RoadMap.md)，位置编码原理见 [RoPE
位置编码](0896_LM_Basics_RoPE.md)。

## 为什么不能直接外推

RoPE
在训练长度外未见过的旋转角度，直接外推会让注意力分布崩坏，困惑度骤升。扩展方法的核心是**让长序列的位置"看起来像"训练时见过的位置**。

## 位置插值与 RoPE 缩放

设训练长度 $L$，目标长度 $L'$，扩展倍数 $s=L'/L$。

**线性位置插值（PI）**：把位置压缩

$$ m'=\\frac{m}{s} $$

其中：$m$ 是实际位置索引；$m'$ 是送入 RoPE 的位置。压缩后所有位置落在训练范围内，但**高频维度的分辨率下降**，需少量微调恢复。

**NTK-aware / YaRN / LongRoPE**：不同频率维度使用不同缩放——高频少压、低频多压；YaRN
另加注意力温度修正，只需很少 token 微调。

**修改 RoPE 基底**：把 $\\theta\_{\\text{base}}$ 从 10000 增大（如
500000、1000000），等价于降低各维度旋转速度，LLaMA-3 / Qwen
系列训练长上下文时采用，常与继续训练配合。

| 方法        | 是否需微调       | 特点         |
| --------- | ----------- | ---------- |
| 直接外推      | 否           | 效果差        |
| 线性插值 PI   | 是（\~1000 步） | 简单，高频损失    |
| NTK-aware | 可零微调        | 非均匀缩放      |
| **YaRN**  | 少量微调        | 质量与效率均衡，主流 |
| LongRoPE  | 搜索 + 微调     | 可扩展到 2M    |
| 增大 base   | 需长序列继续训练    | 配合训练最稳     |

表中三列：方法、是否需微调、特点。

## 训练流程

``` mermaid
flowchart LR
    A["短上下文基座（8K）"] --> B["调整 RoPE 缩放 / base"] --> C["长序列数据继续训练<br/>逐步加长 8K→32K→128K"] --> D["长文本 SFT<br/>摘要、多文档问答、检索"] --> E["长上下文评测"]
```

图中：采用**渐进式**加长——分阶段把长度翻倍，比一步到位更稳。

关键点：

1.  **数据**：必须是**真长依赖**文本——书籍、论文、代码仓库、多文档拼接；简单拼接无关短文本学不到长程依赖；
2.  **长短混合**：混入一定比例短文本，防止短任务退化；
3.  **显存**：序列长度 $n$ 增大使注意力激活 $O(n^2)$（FlashAttention 降到
    $O(n)$）；需要**梯度检查点**、**序列并行 / Context Parallel /
    Ring Attention**，见 [张量并行与流水线并行](0950_LM_Train_TPPP.md)；
4.  **学习率**：较小（$1\\times10^{-5}$ 量级）；token 数通常 1B–20B；
5.  **长上下文 SFT**：加入长文档摘要、问答、"大海捞针"式检索任务。

## 评测

  - **大海捞针（NIAH）**：在长文本中插入一条事实并提问；
  - **RULER、LongBench、InfiniteBench**：多种长依赖任务；
  - **PPL vs 位置曲线**：应随位置保持平稳；
  - **短文本基准回归**：确认没有因扩展而退化，见 [灾难性遗忘](0964_LM_FT_Forgetting.md)；
  - "**Lost in the Middle**"：关键信息在中间位置时召回下降，是常见现象。

## 推理侧代价

长上下文使 **KV Cache** 线性增长：128K 的 70B GQA 模型单请求 KV Cache 可达数十 GB，见 [KV
Cache 管理](0838_LM_Infer_KVCache.md)。扩展上下文要同时考虑推理成本与
[长上下文替代方案：RAG](0461_LM_RAG.md)。

## Reference

  - [Extending Context Window via Position
    Interpolation](https://arxiv.org/abs/2306.15595)
  - [YaRN](https://arxiv.org/abs/2309.00071)
  - [LongRoPE](https://arxiv.org/abs/2402.13753)
  - [RULER](https://arxiv.org/abs/2404.06654)
  - [Lost in the Middle](https://arxiv.org/abs/2307.03172)
