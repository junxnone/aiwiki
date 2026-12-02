-----

| Title     | LM Train MultilingualCode                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:32:07Z`                                |
| Updated @ | `2026-12-02T13:21:59Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/929) |

-----

# 多语言与代码数据

通用大模型需要同时掌握**多种自然语言**和**编程语言**。这两类数据的构成与配比，决定了模型的多语言能力与代码 / 推理能力。属于 [LM
RoadMap](0858_LM_RoadMap.md)，配比见
[数据配比与课程学习](0922_LM_Train_DataMixing.md)。

## 多语言数据

### 来源

  - **多语言网页**：Common Crawl 按语言识别后分库，见 [网页爬取与 Common
    Crawl](0926_LM_Train_CommonCrawl.md)：mC4（101
    种）、OSCAR、CC-100、CulturaX（167 种）、HPLT、FineWeb2；
  - **维基百科 / 书籍 / 新闻**：质量较高；
  - **平行语料**（翻译对）：OPUS、WMT、CCMatrix，提高翻译与跨语言对齐；
  - **专门语种语料**：中文（WuDao、SkyPile、MAP-CC）、日韩、阿拉伯、印地语、非洲语言等；
  - **合成 / 翻译数据**：用机器翻译把高质量英文数据翻译成低资源语言，见
    [合成数据](0923_LM_Train_SyntheticData.md)。

### 挑战

| 问题                | 说明                                | 对策                                                                     |
| ----------------- | --------------------------------- | ---------------------------------------------------------------------- |
| **数据极度不均衡**       | 英语占 50%–90%，低资源语言可能不足 0.1%        | 上采样低资源语言；温度采样                                                          |
| **语言识别误差**        | 短文本、方言、代码混合文本识别不准                 | fastText LID + 置信度阈值；多模型投票                                             |
| **质量参差**          | 低资源语言网页多为机器翻译 / 垃圾                | 语言专属质量规则与分类器                                                           |
| **Tokenizer 偏英语** | 非英语 token 数多（"token 税"），上下文变短、成本高 | 训练覆盖多语言的 Tokenizer、扩大词表，见 [BPE 与 SentencePiece](0910_LM_Basics_BPE.md) |
| **"多语言诅咒"**       | 语言越多，每种语言容量被稀释                    | 增大模型 / 数据                                                              |
| **跨语言迁移**         | 英语能力可迁移到其他语言，但事实知识迁移弱             | 加入目标语言原生数据                                                             |

表中三列：问题、说明、对策。

**温度采样**：按下式平滑各语言的采样比例：

$$ p\_i=\\frac{n\_i^{,\\alpha}}{\\sum\_j n\_j^{,\\alpha}},\\qquad
\\alpha\\in(0,1\] $$

其中：$n\_i$ 是语言 $i$ 的 token 数；$\\alpha=1$ 时按原始比例；$\\alpha\<1$（如
0.3–0.7）会提高低资源语言的采样占比，同时避免过度重复它们。

### 经验

  - **中文**：词表需含常用汉字 / 词；继续预训练或词表扩展，见
    [词表扩展与中文化](0968_LM_FT_VocabExtension.md)；
  - LLaMA-3 约 5% 非英语数据（30+ 种语言），Qwen2.5 / DeepSeek 对中英更均衡；
  - 评测：C-Eval、CMMLU（中文）、MGSM、XCOPA、Flores（翻译）、Belebele，见 [基准测试 MMLU 与
    C-Eval](1145_LM_Eval_MMLU.md)；
  - 对齐阶段也需要多语言偏好数据，避免"只会用英文拒答 / 安全对齐"。

## 代码数据

代码不仅提升编程能力，还**改善逻辑推理、结构化输出、工具调用**（多个研究表明代码占比提升有益于推理）。

### 来源

  - **GitHub 仓库**：The Stack v1/v2（含 600+ 语言、许可证过滤）、StarCoderData、GitHub
    Archive；
  - **Q\&A / 讨论**：StackOverflow、StackExchange；
  - **文档与教程**：官方文档、博客、Jupyter Notebook；
  - **提交 / PR / Issue**：学习代码修改（CommitPack）；
  - **合成代码**：模型生成题目与解答，经测试验证（"可执行"过滤），见
    [合成数据](0923_LM_Train_SyntheticData.md)；
  - **竞赛题**（Codeforces、LeetCode）及其解答。

### 处理要点

| 步骤                          | 说明                                                                                                   |
| --------------------------- | ---------------------------------------------------------------------------------------------------- |
| **许可证过滤**                   | 保留宽松许可（MIT / Apache / BSD），排除 GPL 等强传染性（视策略），遵守 opt-out，见 [版权与数据合规](0925_LM_Train_DataCompliance.md) |
| **文件级过滤**                   | 去除自动生成、压缩 / minified、超长行、二进制、数据文件、`node_modules`                                                     |
| **质量过滤**                    | 语法解析成功、注释比例、测试文件、星标、可运行                                                                              |
| **去重**                      | 代码重复极高（fork、vendor），近重复去重收益大，见 [数据清洗与去重](0921_LM_Train_DataCleaning.md)                              |
| **PII / 密钥清理**              | 删除 API Key、密码、邮箱                                                                                     |
| **语言配比**                    | Python / JS / Java / C++ 占大头；按语言上下采样                                                                 |
| **仓库级上下文**                  | 按仓库拼接文件、依赖顺序排序，训练**跨文件补全**                                                                           |
| **FIM（Fill-in-the-Middle）** | 把代码重排为前缀 / 后缀 / 中间，学习补全，见 [语言模型的训练目标 CLM 与 MLM](0907_LM_Basics_TrainingObjective.md)                 |
| **去污染**                     | 去掉 HumanEval / MBPP 等基准的题目与解答                                                                        |

表中两列：步骤、说明。

### 配比经验

  - 通用模型：代码占 **5%–20%**（LLaMA-3 约 17%）；代码专用模型可达 60%–90%；
  - 退火阶段增加高质量代码与数学，提升推理基准；
  - 代码模型流程：通用预训练 → **代码继续预训练**（500B–1T token）→ 长上下文（16K+）→ 指令微调 → 可验证奖励的
    RL。

## 数学与推理数据（常与代码并列）

  - 数学网页（OpenWebMath、MathPile）、arXiv、教科书；
  - 解题数据：GSM8K、MATH 的训练集、NuminaMath、MetaMath 合成；
  - 形式化证明（Lean / Isabelle）；
  - 通过验证器筛选的推理链，见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md)。

## 评测

| 类别         | 基准                                                               |
| ---------- | ---------------------------------------------------------------- |
| 代码生成       | HumanEval、MBPP、LiveCodeBench、BigCodeBench、SWE-bench（真实 issue 修复） |
| 代码补全 / 多语言 | MultiPL-E、CrossCodeEval                                          |
| 数学         | GSM8K、MATH、AIME                                                  |
| 多语言        | MGSM、Flores、Belebele、C-Eval                                      |

见 [代码与数学评测](1146_LM_Eval_CodeMath.md)。

## 实用建议

1.  多语言先**保证主语言质量**，再扩展，避免平均稀释；
2.  Tokenizer 在数据确定后**一次训练好**，覆盖代码缩进与中文；
3.  代码数据**去重 + 许可证 + 执行验证**是三大关键；
4.  用小模型消融验证配比：代码比例对非代码基准的影响，见 [小模型消融实验](0939_LM_Train_Ablation.md)。

## Reference

  - [The Stack v2 / StarCoder 2](https://arxiv.org/abs/2402.19173)
  - [CulturaX](https://arxiv.org/abs/2309.09400) /
    [FineWeb2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2)
  - [To Code, or Not To Code? Exploring Impact of Code in
    Pre-training](https://arxiv.org/abs/2408.10914)
  - [OpenWebMath](https://arxiv.org/abs/2310.06786)
