-----

| Title     | LM Eval LongContext                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:32:14Z`                                 |
| Updated @ | `2026-12-02T12:32:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1148) |

-----

# 长上下文评测

模型宣称支持 128K、1M
上下文，不等于**真的能用好**。**长上下文评测**检验模型在长输入中**检索、推理、聚合、遵循指令**的真实能力。属于
[LM RoadMap](0858_LM_RoadMap.md)，推理侧见
[长上下文推理](1012_LM_Infer_LongContext.md)，扩展方法见
[长上下文微调](0967_LM_FT_LongContext.md)。

## 能力层次

``` mermaid
flowchart TD
    A["长上下文能力"] --> B["1 检索：在长文中找到特定信息（针）"]
    B --> C["2 多信息检索 / 追踪：多个针、变量追踪、多跳"]
    C --> D["3 聚合 / 统计：汇总、计数、排序（需要全文）"]
    D --> E["4 长文理解与推理：摘要、问答、跨文档推理"]
    E --> F["5 长输出与长任务：长文生成、多轮、Agent 长轨迹"]
```

图中：从简单的"大海捞针"到需要全局理解与推理，难度逐级上升；仅通过第一层并不代表具备真正的长上下文能力。

## 基准

### 合成任务（可控长度与位置）

| 基准                                            | 内容                                                                                                                     |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Needle In A Haystack（NIAH）**                | 在长无关文本中插入一句事实（"针"），在不同**长度 × 深度**网格上测召回，输出热力图；**单针检索已基本饱和**                                                            |
| **RULER（NVIDIA）**                             | 扩展 NIAH：**多针 / 多值 / 多查询**、**变量追踪（Variable Tracking）**、**常见词提取（聚合）**、**QA**；13 个任务，可调长度；常用"**有效上下文长度**"（性能降到阈值以下前的最大长度） |
| **Needle-Bench / NoLiMa**                     | **NoLiMa**：针与问题**无词面重叠**（需要语义推理才能匹配），显著比字面匹配难——多数模型在 32K 就大幅下降                                                         |
| **Multi-needle / Sequential-NIAH / BABILong** | **BABILong**：把 bAbI 推理事实散布在极长背景文本中（可到千万 token）                                                                         |
| **Passkey Retrieval**                         | 早期简单检索测试                                                                                                               |
| **Counting Stars / LongBench-Needle**         | 多针计数                                                                                                                   |

### 真实任务

| 基准                                                              | 内容                                                            |
| --------------------------------------------------------------- | ------------------------------------------------------------- |
| **LongBench / LongBench v2**                                    | 多任务（单 / 多文档 QA、摘要、少样本、代码、合成），中英；v2 含 8K–2M 的**难题**，人类专家也需较长时间 |
| **L-Eval / ∞Bench（InfiniteBench）**                              | 长文理解（\> 100K），含数学 / 代码 / 对话                                   |
| **HELMET**                                                      | 多样应用任务（RAG、重排、引用、ICL、摘要、长文问答），与下游相关性更好                        |
| **LOFT**                                                        | 用长上下文**替代检索 / RAG / SQL**的任务（百万 token 语料）                     |
| **Loong / DocFinQA / NovelQA / NarrativeQA / QuALITY / Qasper** | 长文档问答、金融报告、小说                                                 |
| **LongCite / LongBench-Cite**                                   | 长文本回答的**引用准确性**                                               |
| **MRCR / OpenAI-MRCR / Graphwalks**                             | 多轮 / 图遍历式上下文推理（OpenAI 发布）                                     |
| **Fiction.LiveBench**                                           | 长篇小说理解（保持细节一致）                                                |
| **长输出：LongWriter-Bench / LongGenBench**                         | 生成长文的连贯与长度遵循                                                  |
| **长 ICL：Many-shot ICL、LongICLBench**                            | 数百示例上下文学习                                                     |
| **长代码 / 仓库：RepoQA、LongCodeBench**                               | 仓库级理解                                                         |

表中两列：基准、内容。

## 关键现象

1.  **"针"检索 ≠ 长上下文能力**：模型可在 128K 内完美找到字面匹配的针，但在需要聚合 / 推理 /
    语义匹配的任务上快速退化（RULER、NoLiMa）；
2.  **有效长度 \< 声称长度**：多数模型有效上下文只有声称值的 1/4–1/2；
3.  **Lost in the Middle**：信息位于上下文**中间**时召回最差，开头与结尾较好（U 形曲线）；新模型有缓解但未消除；
4.  **干扰与相似内容**：相似但无关的干扰段落显著拉低准确率；
5.  **随长度单调下降**：多数任务随上下文变长准确率下降，聚合 / 多跳任务下降最快；
6.  **指令位置影响**：问题放在长文**之后**通常比之前更好；
7.  **同样 token 数，不同内容难度不同**（连贯小说 vs 随机文本）；
8.  **输出长度**：能读 1M 不代表能写 10K 连贯文本。

## 指标与报告

  - **按（长度 × 位置）网格**报告热力图，不仅是平均分；
  - **有效上下文长度**：性能 ≥ 基线（如 4K 的 85%）的最大长度；
  - **相对 4K 的退化率**；
  - 引用准确性（Citation precision / recall）；
  - 同时报告**延迟与成本**（Prefill 随长度增长），见 [TTFT 与
    TPOT](0995_LM_Infer_TTFTTPOT.md)、[推理成本估算](1014_LM_Infer_CostEstimate.md)；
  - 对**量化 / KV 压缩 / 稀疏注意力**后的模型必须重测长上下文，因为这些优化在长序列才暴露问题，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)、[量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)、[稀疏注意力](1032_LM_Compress_SparseAttention.md)。

## 自建评测方法

1.  **合成**：从自己的语料拼接长文本，插入关键事实（多针、变量追踪），按长度 × 深度网格测；
2.  **真实**：收集业务长文档（合同、报告、日志、代码库）+ 问题 + 参考答案（人工 /
    强模型生成后校对），覆盖定位、汇总、比较、跨段推理；
3.  加入**干扰与无答案**样本，测抗干扰与拒答；
4.  对比**长上下文直读 vs RAG**，见 [RAG 与微调的取舍](1084_LM_RAG_VsFineTuning.md)；
5.  统一设置：提示格式、问题位置、`max_tokens`、温度；
6.  **多次运行**取平均（长文本评测成本高）。

<!-- end list -->

``` bash
# RULER 示例流程（NVIDIA）
python prepare.py --task niah_multikey_2 --max_seq_length 65536 --tokenizer_path MODEL --num_samples 100
python pred/call_api.py --model_name_or_path MODEL --task niah_multikey_2 --seq_length 65536
python eval/evaluate.py --data_dir pred --task niah_multikey_2
```

## 工程提示

  - 长评测的 Prefill 开销大：用 vLLM / SGLang + Prefix Cache + Chunked Prefill，见
    [vLLM](1015_LM_Infer_vLLM.md)、[Chunked
    Prefill](1004_LM_Infer_ChunkedPrefill.md)；
  - 注意 **tokenizer 差异**：不同模型的 128K token 对应的字数不同（中文 token
    效率不同），跨模型比较应对齐文本长度或 token 数；
  - **位置编码外推设置**（RoPE scaling / YaRN）需与训练 / 推理一致，见 [RoPE
    位置编码](0896_LM_Basics_RoPE.md)；
  - **API 模型**的上下文窗口 ≠ 稳定可用窗口；
  - 把长上下文评测纳入**发布回归**，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## Reference

  - [RULER: What's the Real Context Size of Your Long-Context Language
    Models?](https://arxiv.org/abs/2404.06654)
  - [Lost in the Middle](https://arxiv.org/abs/2307.03172)
  - [NoLiMa](https://arxiv.org/abs/2502.05167)
  - [LongBench v2](https://arxiv.org/abs/2412.15204) /
    [LongBench](https://arxiv.org/abs/2308.14508)
  - [HELMET](https://arxiv.org/abs/2410.02694)
  - [BABILong](https://arxiv.org/abs/2406.10149)
  - [Needle In A
    Haystack](https://github.com/gkamradt/LLMTest_NeedleInAHaystack)
