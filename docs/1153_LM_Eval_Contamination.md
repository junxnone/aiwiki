---
Title | LM Eval Contamination
-- | --
Created @ | `2026-12-02T12:32:32Z`
Updated @| `2026-12-02T12:32:32Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1153)

---
# 评测集污染

**评测集污染（Benchmark Contamination / Data Leakage）**：评测题目或答案**出现在模型的训练数据中**，使分数虚高，不再反映真实泛化能力。随着训练语料达到数十万亿 token、基准长期公开，污染几乎不可避免。属于 [LM RoadMap](0858_LM_RoadMap.md)，数据处理见 [数据清洗与去重](0921_LM_Train_DataCleaning.md)。

## 污染的类型与来源

类型 | 说明 | 例子
-- | -- | --
**直接泄漏** | 评测题 + 答案原文在训练语料中 | 基准数据集在 GitHub / HF / 论坛 / 博客被爬入网页语料
**近重复 / 改写泄漏** | 训练集含题目的改写、翻译、变体 | 同一题的多语言版本、题库网站（Quizlet、Chegg）
**答案泄漏（仅标签）** | 只出现答案或解析，不含题干 | 解答帖、教程
**训练数据构造时的泄漏** | 合成数据（用强模型生成）间接带入基准内容；SFT 数据集中混入测试题 | 用含基准内容的模型生成训练数据
**评测集作为微调数据（刻意刷榜）** | 直接拿测试集或同分布数据微调 | "benchmark-maxing" 模型
**间接污染（时间 / 分布）** | 基准发布早于训练截止日期，被广泛讨论 | 经典基准（MMLU、GSM8K、HumanEval）
**提示 / 少样本示例泄漏** | few-shot 示例来自测试集 | 配置错误
**模型合并 / 蒸馏继承污染** | 继承带污染模型的能力 | 开源榜上的 merge 模型

表中三列：类型、说明、例子。

## 为什么重要

- **分数虚高**，误导选型与研究结论（"提升"其实是记忆）；
- 污染程度各模型不同，**排名不公平**；
- 导致"基准饱和"假象，掩盖真实短板；
- 对**可验证任务（数学 / 代码）**的 RLVR 训练同样需要避免污染训练集与评测集重叠，见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md)；
- 影响科学可信度与监管 / 合规评估（安全评测被污染 → 低估风险）。

## 检测方法

方法 | 原理 | 需要什么
-- | -- | --
**N-gram 重叠** | 训练语料与评测集做 n-gram（13-gram 常用，GPT-3 方案）精确匹配 | **需要训练数据**（闭源模型不可得）
**嵌入 / 语义近邻** | 向量近邻查找近重复与改写 | 训练数据
**困惑度 / 记忆探测** | 模型对评测题的 PPL 异常低；**逐 token 概率**；最小 k% 概率（Min-K% Prob）比较成员与非成员 | 只需模型 logprobs（黑盒可用于开源模型）
**补全 / 复述测试** | 给题目前半截，看模型能否逐字续写后半（"猜下一个选项"，Golchin & Surdeanu 的 guided prompting） | 只需生成接口
**顺序 / 选项排列敏感性** | 打乱选项顺序，若性能大降或"记得原顺序" → 记忆（Contamination detection via ordering） | 黑盒
**时间切分对比** | 对比模型在**截止日期前 / 后**发布题目上的表现差（LiveCodeBench、LiveBench） | 黑盒
**变体 / 扰动对比** | 改数字、换变量名、重写题干（GSM-Symbolic、GSM1k、MMLU-CF），若性能显著下降 → 记忆而非理解 | 黑盒
**成员推断攻击（MIA）** | 判断某样本是否在训练集（Min-K%++、zlib 比值等） | logprobs；对大模型精度有限
**基准内重复检测（跨语言 / 题库）** | 检查基准题是否也出现在公开题库 | 开放数据

表中三列：方法、原理、需要什么。

Min-K% Prob（Shi et al., 2023）：取样本中**概率最低的 $k\%$ token** 的平均对数概率作为得分；**训练过的文本**中极低概率 token 更少（得分更高）：

$$
\text{Min-K\%}(x)=\frac{1}{|E|}\sum_{x_i\in E}\log p(x_i\mid x_{<i}),\quad E=\text{概率最低的 }k\%\text{ token}
$$

其中：$E$ 是样本中概率最低的 $k\%$ token 集合（常取 $k=20$）；得分高于非成员基线则怀疑是训练数据。

**注意**：检测方法**不完美**（尤其对大模型与改写污染），"未检出"≠"未污染"；多方法交叉更可靠。

## 防御：如何设计抗污染的评测

策略 | 说明 | 代表
-- | -- | --
**动态 / 持续更新基准（时间切分）** | 不断加入**训练截止日期之后**的新题；按发布日期评估 | **LiveCodeBench**（新竞赛题）、**LiveBench**（每月更新）、**MathArena**（新比赛题）、**AIME 2025**、LiveBench / Fiction.LiveBench、**LiveXiv**（新论文）
**私有 / 保留测试集** | 测试集不公开，提交模型 / 答案由主办方评测 | **HLE 部分隐藏集、FrontierMath（隐藏）、SEAL Leaderboards（Scale 私有集）、C-Eval 测试集（答案不公开）、GPQA（防爬虫声明）**
**程序化生成 / 模板变体** | 数值与名称随机化，生成无限新题 | **GSM-Symbolic、DyVal、GSM1k（同分布重做）、MMLU-CF（去污染重构）**
**防爬与 canary GUID** | 在数据中嵌入唯一标记字符串，训练前过滤含该标记的文档；用于事后检测模型是否见过 | BIG-bench canary、GPQA / SWE-bench 的 canary
**加密 / 不放在可爬取位置** | 数据压缩加密分发或 gated 访问 | 部分基准
**人工新编 / 专家出题** | 全新原创，发布后快速滚动替换 | HLE、FrontierMath
**评估"过程"而非答案** | 要求推理轨迹 / 证明，难以背诵 | 证明评审、Agent 任务
**多版本 / 多语言 / 选项洗牌** | 增加记忆难度 | Circular Eval（MMBench）
**报告污染分析** | 发布模型时公开去污染方法（如 13-gram 去重）与污染分析 | Llama / Qwen / DeepSeek 技术报告

表中三列：策略、说明、代表。

## 训练侧的去污染实践

1. **预训练数据去污染**：对所有已知基准（题干、选项、答案）做 **n-gram / 精确 + 模糊匹配**，从训练集中**移除命中文档或段落**（常用 13-gram 或 8-gram + 长度阈值）；
2. **SFT / 合成数据同样去污染**：合成管线的种子数据、提示、生成结果都要检查，见 [微调数据构造](0961_LM_FT_DataConstruction.md)、[合成数据](0923_LM_Train_SyntheticData.md)；
3. **维护基准清单**（含新发布基准）与自动化流水线；
4. **记录与公开**：去污染策略、被移除比例；
5. **保留内部私有 holdout**，不对外、不进入任何训练 / 调参；
6. 持续监控**评测分数突然跃升**（可能意味着新数据批次引入泄漏）。

## 使用者如何应对

- **读榜单时问**：基准何时发布？模型训练截止？是否披露去污染？同一模型在**新题 / 变体**上的表现是否一致？
- 优先参考**动态 / 私有 / 人类偏好**榜单（LiveBench、LMArena、SEAL）；
- 自己评估时**用自建业务评测集**（天然不在公开训练集），见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
- 对关键基准做**变体 / 扰动测试**，若分数在扰动后大跌，视为存疑；
- 对自家模型：把评测集与训练 / 提示示例**严格隔离**，评测集不要上传到公开位置（含 GitHub、公开文档、云盘链接被爬取）；
- 微调时检查你的数据是否来自某公开基准的训练 / 开发划分。

## 常见陷阱

1. 只用 n-gram 检测，漏掉**翻译 / 改写 / 语义**泄漏；
2. 以为"开发集 / 训练集没污染，测试集就干净"（测试集常在同一仓库 / 网页被一并爬取）；
3. 评测数据集作为**公开文件**放在可爬取位置；
4. 合成训练数据来自**已被污染的教师模型**；
5. 看到"模型在基准上很强"就推断其泛化强；
6. 对**多模态基准**忽略图像泄漏（图像也会被爬取），见 [多模态评测](1125_LM_VLM_Benchmarks.md)；
7. 只在发布时检查，之后数据更新没有持续检查。

## Reference

- [Language Models are Few-Shot Learners（13-gram 去污染）](https://arxiv.org/abs/2005.14165)
- [Detecting Pretraining Data from Large Language Models (Min-K% Prob)](https://arxiv.org/abs/2310.16789)
- [Time Travel in LLMs: Tracing Data Contamination](https://arxiv.org/abs/2308.08493)
- [Benchmark Data Contamination of LLMs: A Survey](https://arxiv.org/abs/2406.04244)
- [A Careful Examination of LLM Performance on Grade School Arithmetic (GSM1k)](https://arxiv.org/abs/2405.00332)
- [LiveBench](https://arxiv.org/abs/2406.19314) / [LiveCodeBench](https://arxiv.org/abs/2403.07974)
- [Rethinking Benchmark and Contamination for Language Models with Rephrased Samples](https://arxiv.org/abs/2311.04850)

