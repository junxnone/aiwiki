-----

| Title     | LM Eval MMLU                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:32:02Z`                                 |
| Updated @ | `2026-12-02T12:32:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1145) |

-----

# 基准测试 MMLU 与 C-Eval

**MMLU**（Massive Multitask Language Understanding）与 **C-Eval**
是衡量大模型**知识与学科推理**的经典选择题基准。理解它们的格式、评测方式与局限，才能正确读榜单。属于 [LM
RoadMap](0858_LM_RoadMap.md)，总览见 [LM Train Eval](0827_LM_Train_Eval.md)。

## 基准一览

| 基准                                            | 内容                                  | 规模           | 语言 |
| --------------------------------------------- | ----------------------------------- | ------------ | -- |
| **MMLU**                                      | 57 个学科（STEM、人文、社科、其他），本科到专业水平，4 选 1 | 约 1.4 万测试题   | 英文 |
| **MMLU-Pro**                                  | 10 选项、更多推理题、清洗噪声题                   | 约 1.2 万      | 英文 |
| **MMLU-Redux / MMLU-CF**                      | 修正标注错误 / 防污染版本                      | —            | 英文 |
| **C-Eval**                                    | 52 学科，覆盖中学到专业（含中国特色学科）              | 约 1.4 万      | 中文 |
| **CMMLU**                                     | 67 学科，中国语境                          | 约 1.2 万      | 中文 |
| **GPQA（Diamond）**                             | 博士级生物 / 物理 / 化学，"Google 搜不到"的难题     | 198（Diamond） | 英文 |
| **ARC / HellaSwag / WinoGrande / TruthfulQA** | 常识推理、真实性                            | 各数千          | 英文 |
| **AGIEval / GAOKAO-Bench**                    | 高考 / 公职考试 / 法考                      | —            | 中英 |
| **BBH / BIG-Bench Hard**                      | 23 个困难推理任务                          | —            | 英文 |
| **HLE（Humanity's Last Exam）**                 | 专家级前沿难题                             | 约 2500       | 英文 |

表中四列：基准、内容、规模、语言。

## MMLU 的评测方式

每题 = 题干 + 4 个选项（A–D）+ 答案。常见两种评测方式：

| 方式                          | 做法                                                     | 特点                                |
| --------------------------- | ------------------------------------------------------ | --------------------------------- |
| **Log-likelihood（Logprob）** | 把"题干 + 选项字母"喂给模型，比较 `A / B / C / D` 四个 token 的对数概率，取最大 | 快、确定、**适合基座模型**；与对话模型行为不一定一致      |
| **生成式**                     | 让模型生成答案（含推理），再解析最终选项                                   | 贴近真实使用，**适合对话 / 推理模型**；需答案抽取与格式处理 |
| **5-shot vs 0-shot**        | 题前给 5 个同学科示例（原始 MMLU 设定 5-shot）                        | 基座模型 5-shot 更稳；指令模型常 0-shot + CoT |

表中三列：方式、做法、特点。正确率：

$$ \\text{Acc}=\\frac{1}{N}\\sum\_{i=1}^{N}\\mathbb{1}\\big\[\\hat
y\_i=y\_i\\big\] $$

其中：$N$ 是题目数；$\\hat y\_i$ 是模型预测选项；$y\_i$ 是标准答案。随机猜测基线 25%；人类专家约
89.8%（MMLU 论文估计）。当前顶尖模型 MMLU \> 90%，已**接近饱和**。

## 示例题（格式）

``` text
以下是关于"高中生物"的单项选择题，请选出正确答案。
问题：下列哪种细胞器是蛋白质合成的场所？
A. 线粒体    B. 核糖体    C. 高尔基体    D. 溶酶体
答案：B
```

## 使用工具

``` bash
# lm-evaluation-harness：MMLU 5-shot（log-likelihood）
lm_eval --model hf --model_args pretrained=Qwen/Qwen2.5-7B --tasks mmlu --num_fewshot 5 --batch_size auto
# C-Eval / CMMLU
lm_eval --model vllm --model_args pretrained=Qwen/Qwen2.5-7B-Instruct --tasks ceval-valid,cmmlu --num_fewshot 5
# 对话模型 + 生成式 / CoT：OpenCompass、evalscope、simple-evals
```

C-Eval 的**测试集答案不公开**，需提交官方榜单获取分数；`valid` 集可本地评测。工具生态见 [HELM 与
OpenCompass](1147_LM_Eval_HELMOpenCompass.md)。

## 局限与陷阱

| 问题             | 说明                                    | 对策                                                      |
| -------------- | ------------------------------------- | ------------------------------------------------------- |
| **饱和**         | 前沿模型 \> 90%，区分度低                      | 用 MMLU-Pro、GPQA、HLE 等更难基准                               |
| **标注错误**       | MMLU 估计约 6–7% 的题有错误或歧义（MMLU-Redux 修正） | 使用修订版；注意天花板                                             |
| **数据污染**       | 题目可能进入预训练语料；"刷榜"微调                    | 污染检测、私有 / 动态基准，见 [评测集污染](1153_LM_Eval_Contamination.md) |
| **设置敏感**       | 提示模板、选项顺序、few-shot 数量、答案抽取方式会让分数波动数个点 | 固定并公布设置；选项洗牌取平均                                         |
| **只测知识 / 选择题** | 不反映生成、推理过程、指令遵循、对话与工具使用               | 搭配开放式与任务型评测，见 [评测指标选取](1150_LM_Eval_MetricSelection.md) |
| **选择题偏置**      | 模型可靠"排除法"或位置偏好得分                      | 改用无选项形式 / 增加选项数（MMLU-Pro）                               |
| **语言 / 文化偏置**  | MMLU 偏美国中心；C-Eval 偏中国考试               | 多语言版本（MMMLU、Global-MMLU）                                |
| **自报 vs 复现**   | 厂商自报设定（5-shot / CoT / maj@k）与第三方复现不同  | 同口径比较                                                   |

表中三列：问题、说明、对策。

## 如何解读榜单

  - 比较**同一设置**（shot 数、是否 CoT、评测框架）下的分数；
  - 小数点后差异（\< 1 个点）无意义，样本噪声约 ±0.5–1；
  - **基座模型**与**指令模型**评测方式不同，不要直接比；
  - 关注**与自己任务相关的子学科**而非总分；
  - 把 MMLU 当**粗筛信号**，最终以自有业务评测集为准，见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
  - 中文场景应同时看 C-Eval / CMMLU，并检查对**中文指令与长文本**的实际表现。

## Reference

  - [Measuring Massive Multitask Language Understanding
    (MMLU)](https://arxiv.org/abs/2009.03300)
  - [C-Eval](https://arxiv.org/abs/2305.08322) /
    [CMMLU](https://arxiv.org/abs/2306.09212)
  - [MMLU-Pro](https://arxiv.org/abs/2406.01574) / [Are We Done with
    MMLU? (Redux)](https://arxiv.org/abs/2406.04127)
  - [GPQA](https://arxiv.org/abs/2311.12022) / [Humanity's Last
    Exam](https://arxiv.org/abs/2501.14249)
  - [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)
