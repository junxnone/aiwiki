-----

| Title     | MO Quantization LLM Evaluation                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:48Z`                                 |
| Updated @ | `2026-12-02T11:18:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1029) |

-----

# 量化精度评估

量化后"看起来能用"不代表真的没退化。本文给出**系统评估量化精度**的方法：指标、数据集、陷阱与流程。属于 [LM
RoadMap](0858_LM_RoadMap.md)，方法见 [GPTQ 与
AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)、[FP8 与 FP4
推理](1025_MO_Quantization_LLM_FP8FP4.md)。

## 评估的层次

``` mermaid
flowchart TD
    A["量化模型"] --> B["1 数值层：权重 / 激活误差、层输出误差"]
    B --> C["2 分布层：PPL、KL 散度、Top-k 一致率"]
    C --> D["3 任务层：学术基准（MMLU、GSM8K、HumanEval…）"]
    D --> E["4 业务层：自有测试集、人工评审、A/B"]
```

图中：由底向上，成本递增、与真实体验越接近；通常 2–4 层必做，1 层用于诊断。

## 1\. 数值层（诊断用）

  - **逐层输出相对误差**：$\\dfrac{\\lVert Y-\\hat Y\\rVert\_F}{\\lVert
    Y\\rVert\_F}$，定位哪些层最敏感（常见是首尾层、`down_proj`、含离群激活的层）；
  - **SQNR**（信号量化噪声比）：$10\\log\_{10}\\dfrac{\\lVert W\\rVert^2}{\\lVert
    W-\\hat W\\rVert^2}$；
  - 用于**混合精度**：敏感层保留更高比特，见
    [混合精度量化](0705_MO_Quantization_MixedPrecision.md)。

## 2\. 分布层：PPL 与 KL

**困惑度**：

$$ \\text{PPL}=\\exp\\Big(-\\frac1N\\sum\_{t=1}^{N}\\log p(x\_t\\mid
x\_{\<t})\\Big) $$

其中：$N$ 是评测 token 数；$p$ 是模型概率。常用 WikiText-2、C4 的测试集（上下文长度如 2048 / 4096
滑窗，需固定设置才可比）。**量化前后 PPL 增量**（$\\Delta$PPL）越小越好；$\\Delta\<0.1$–0.3
通常算几乎无损（视模型而定）。

**KL 散度**（更敏感）：

$$ D\_{\\text{KL}}(P\_{\\text{fp}}\\Vert
P\_{\\text{q}})=\\mathbb{E}*{x}\\Big\[\\sum\_v
p*{\\text{fp}}(v)\\log\\frac{p\_{\\text{fp}}(v)}{p\_{\\text{q}}(v)}\\Big\]
$$

其中：$P\_{\\text{fp}}$ 是原模型对下一 token 的分布；$P\_{\\text{q}}$ 是量化模型的分布。KL
直接衡量**输出分布偏移**，比 PPL 更能发现小的退化；llama.cpp 提供
`--kl-divergence`。另可统计 **Top-1 一致率**（量化与原模型选同一 token
的比例）与"翻转率"（flips）。

**注意**：PPL 不能反映推理、数学、长上下文、指令遵循等能力的退化——低比特量化常出现"PPL 变化不大，但 GSM8K /
代码明显掉点"。

## 3\. 任务层基准

| 类别          | 基准                               | 说明                                                                    |
| ----------- | -------------------------------- | --------------------------------------------------------------------- |
| 知识          | MMLU、C-Eval、CMMLU                | 选择题，多为 log-likelihood 评测，见 [基准测试 MMLU 与 C-Eval](1145_LM_Eval_MMLU.md) |
| 常识推理        | HellaSwag、ARC、WinoGrande、PIQA    |                                                                       |
| **数学 / 推理** | **GSM8K、MATH、AIME**              | **对量化最敏感**，需生成式评测                                                     |
| **代码**      | **HumanEval、MBPP、LiveCodeBench** | 敏感                                                                    |
| 指令遵循        | IFEval、MT-Bench、AlpacaEval       |                                                                       |
| 长上下文        | RULER、LongBench、NIAH             | KV / 激活量化后关键，见 [长上下文评测](1148_LM_Eval_LongContext.md)                  |
| 多语言         | MGSM、XNLI                        | 低资源语言更易退化                                                             |
| 安全          | 拒答 / 越狱测试                        | 量化可能轻微削弱对齐，见 [安全评测基准](1159_LM_Safety_Benchmarks.md)                   |

表中三列：类别、基准、说明。

工具：`lm-evaluation-harness`、`lighteval`、OpenCompass、`evalscope`。保证**同一提示模板、少样本设置、采样参数**，温度
0 或多次采样取均值。

``` bash
lm_eval --model vllm --model_args pretrained=./qwen7b-awq,quantization=awq,max_model_len=4096 \
        --tasks mmlu,gsm8k,hellaswag --batch_size auto --output_path results/awq
```

## 4\. 业务层

  - 用**自己的数据**（真实提问 + 标准答案 / 人工评分）；
  - **成对对比（量化 vs 原模型）**，用 LLM-as-Judge 或人工，见
    [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
  - 关键指标：事实准确、格式合规（JSON 有效率）、工具调用成功率、拒答率、输出长度分布；
  - 灰度 / A-B 测试，见 [A/B 测试](1056_LM_Deploy_ABTest.md)。

## 判定标准（经验）

| 退化程度    | 典型表现                                     | 建议                     |
| ------- | ---------------------------------------- | ---------------------- |
| **可忽略** | 基准平均下降 \< 0.5–1 个点，GSM8K / 代码下降 \< 1–2 点 | 直接上线                   |
| **可接受** | 下降 1–3 个点，主要在难任务                         | 评估业务影响，必要时对敏感层用高比特     |
| **明显**  | 下降 \> 3–5 个点，或出现重复 / 乱码 / 格式崩坏           | 换更高比特 / 更好方法（QAT、混合精度） |

表中三列：退化程度、典型表现、建议。

## 常见陷阱

1.  **只测 PPL**：漏掉推理 / 代码退化；
2.  **校准集与评测集重叠**：高估精度；
3.  **评测设置不一致**（模板、上下文长度、少样本），无法对比；
4.  **噪声**：小基准（几百题）的统计误差约 ±2–3 点，**差异小于误差不可下结论**，用置信区间 / 多次运行；
5.  **采样随机性**：数学 / 代码用 pass@1 多次平均；
6.  **只测短上下文**：KV 量化问题在长上下文才暴露；
7.  **未测真实服务路径**：评测用 Transformers、线上用 vLLM kernel，行为可能不同——**在线上引擎上评测**；
8.  **忽略安全对齐退化**。

## 流程小结

1.  固定基线（原精度）在所有指标上的结果；
2.  逐步量化（权重 → KV → 激活），**每步评测**，定位退化来源；
3.  先 PPL / KL 快速筛，再跑任务基准；
4.  自有业务集对比并人工抽检；
5.  记录配置（方法、bit、group size、校准集）与全部结果，纳入回归，见
    [测试与持续评估](1113_LM_App_ContinuousEval.md)；
6.  配合性能数据做决策，见 [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)。

## Reference

  - [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)
  - [A Comprehensive Evaluation of Quantized Instruction-Tuned
    LLMs](https://arxiv.org/abs/2409.11055)
  - ["Give Me BF16 or Give Me Death"? Accuracy-Performance Trade-Offs in
    LLM Quantization](https://arxiv.org/abs/2411.02355)
  - [Accuracy Is Not All You Need
    (flips)](https://arxiv.org/abs/2407.09141)
  - [llama.cpp perplexity /
    KL](https://github.com/ggerganov/llama.cpp/tree/master/tools/perplexity)
