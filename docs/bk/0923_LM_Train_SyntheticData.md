-----

| Title     | LM Train SyntheticData                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:31:46Z`                                |
| Updated @ | `2026-12-02T10:31:46Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/923) |

-----

# 合成数据

\*\*合成数据（Synthetic Data）\*\*指由模型（或规则 /
程序）生成而非人工采集的训练数据。随着高质量网络文本逐渐被用尽，以及对推理、指令、代码能力的特殊需求，合成数据已成为现代大模型（Phi、Qwen、LLaMA-3、DeepSeek）的重要组成。属于
[LM RoadMap](0858_LM_RoadMap.md)，数据总览见 [Train
Data](0821_LM_Train_Data.md)。

## 为什么需要合成数据

  - **数据墙**：高质量人类文本总量有限，预计在数年内被消耗殆尽；
  - **覆盖稀缺能力**：数学推理、复杂指令、多轮对话、工具调用、长文本，真实数据少且标注贵；
  - **可控与可扩展**：按需生成指定难度、格式、语言的数据；
  - **隐私友好**：避免使用真实用户数据；
  - **质量可超过平均网页**：教科书式内容（Phi 系列）。

## 常见生成范式

| 范式                                | 做法                                                                      | 例子                                                            |
| --------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------- |
| **教师蒸馏**                          | 强模型生成回答 / 推理过程，训练弱模型，见 [LLM 黑盒蒸馏](0697_MO_KD_LLM_BlackBox.md)           | Alpaca、Vicuna、WizardLM、DeepSeek-R1 蒸馏                         |
| **Self-Instruct / Evol-Instruct** | 用种子指令让模型生成新指令及回答，再**进化**（加约束、加深、推理化）提高复杂度                               | Self-Instruct、WizardLM                                        |
| **教科书式生成**                        | 让强模型写"教科书"、习题与解答                                                        | Phi-1/2/3（Textbooks Are All You Need）                         |
| **重写 / 改写（Rephrasing）**           | 把低质网页重写成高质量说明文或问答                                                       | WRAP、Nemotron-CC                                              |
| **拒绝采样 / 自举**                     | 模型多次采样，用验证器（单元测试、答案匹配、奖励模型）筛选正确样本再训练                                    | STaR、ReST、RFT                                                 |
| **可验证领域的程序化生成**                   | 数学题模板、代码题 + 测试、形式化证明，答案可自动验证                                            | 数学 / 代码 RL 数据（RLVR）                                           |
| **对话模拟 / 用户模拟**                   | 两个模型扮演用户与助手生成多轮对话                                                       | UltraChat                                                     |
| **偏好数据合成**                        | 强模型 / 规则对回答排序（RLAIF），见 [RLAIF 与 Constitutional AI](0969_LM_FT_RLAIF.md) | UltraFeedback                                                 |
| **多模态合成**                         | 用强 VLM 给图片写详细描述、生成图文指令                                                  | ShareGPT4V、LLaVA 数据，见 [多模态预训练数据](1110_LM_VLM_PretrainData.md) |
| **检索增强合成**                        | 基于文档生成问答对（用于 RAG 评测 / 微调）                                               | 见 [评测集构建](1138_LM_Eval_DatasetConstruction.md)                |

表中三列：范式、做法、例子。

## 典型流水线

``` mermaid
flowchart LR
    S["种子：主题 / 指令 / 文档 / 题目"] --> G["生成器（强模型 + 提示）"] --> F["过滤：规则、去重、验证器、奖励模型打分"] --> D["多样性与难度控制"] --> M["混入训练配比"] --> E["小模型消融评估"]
    E -- 反馈 --> S
```

图中：从种子出发生成候选，经过严格过滤与多样性控制后按比例混入训练，并用小规模实验验证效果，形成迭代闭环。**过滤比生成更重要**。

## 风险与对策

| 风险                       | 说明                                       | 对策                                                  |
| ------------------------ | ---------------------------------------- | --------------------------------------------------- |
| **模型坍缩（Model Collapse）** | 反复用模型自己的输出训练，分布尾部消失、质量退化（Shumailov 2024） | 保持真实数据占比、混合多源、引入新信息 / 验证                            |
| **错误与幻觉传播**              | 生成数据中含事实错误                               | 用验证器（执行代码、答案核对）、检索接地                                |
| **风格单一 / 多样性不足**         | 教师模型口吻同质                                 | 多教师、多提示、温度与主题多样化                                    |
| **能力上限受教师限制**            | 学生难超过教师                                  | 引入验证（RL）、搜索（MCTS）、更强来源                              |
| **许可证与服务条款**             | 某些闭源 API 禁止用输出训练竞品                       | 审阅条款，见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md) |
| **评测污染**                 | 合成数据可能无意包含基准题                            | 去污染，见 [评测集污染](1142_LM_Eval_Contamination.md)        |
| **偏见放大**                 | 继承教师偏见                                   | 审计与平衡                                               |

表中三列：风险、说明、对策。

## 质量控制方法

1.  **规则过滤**：格式、长度、语言、关键词；
2.  **去重**：近重复指令很多，见 [数据清洗与去重](0921_LM_Train_DataCleaning.md)；
3.  **验证器**：代码跑测试、数学对答案、事实对检索结果；
4.  **模型打分**：奖励模型或 LLM-as-Judge 评分后保留高分，见
    [LLM-as-Judge](1140_LM_Eval_LLMJudge.md)；
5.  **多样性度量**：嵌入聚类、n-gram 多样性、话题覆盖；
6.  **难度分层**：用学生模型通过率估计难度，保留"有挑战但可解"的样本；
7.  **人工抽检**。

## 实践示例

``` python
# Self-Instruct 风格：从种子指令生成新指令（示意，使用任一聊天 API）
import random, json
seeds = [...]                                  # 数十–数百条人工种子指令
def gen_instructions(client, k=5):
    ex = "\n".join(f"- {s}" for s in random.sample(seeds, 6))
    prompt = f"下面是一些任务指令示例：\n{ex}\n请再生成 {k} 条风格不同、领域多样、难度不一的新指令，每行一条。"
    out = client.chat.completions.create(model="gpt-4o-mini", messages=[{"role": "user", "content": prompt}], temperature=1.0)
    return [l.strip("- ").strip() for l in out.choices[0].message.content.splitlines() if l.strip()]
```

之后对每条指令生成回答，经过去重、打分、验证后得到 SFT 数据，见
[微调数据构造](0950_LM_FT_DataConstruction.md)。

## 在不同阶段的用法

  - **预训练**：重写网页、教科书式数据（Phi、Nemotron-CC、Cosmopedia），占比 10%–40%；
  - **SFT**：指令、对话、工具调用、推理链（占后训练的主体）；
  - **对齐**：偏好对、红队数据；
  - **推理模型**：大规模可验证题上做 RL 与拒绝采样，见 [GRPO 与 RLVR](0966_LM_FT_GRPO.md)；
  - **评测**：合成测试集，需与真实分布校准。

## Reference

  - [Textbooks Are All You Need
    (Phi-1)](https://arxiv.org/abs/2306.11644)
  - [Self-Instruct](https://arxiv.org/abs/2212.10560) / [WizardLM
    (Evol-Instruct)](https://arxiv.org/abs/2304.12244)
  - [Cosmopedia](https://huggingface.co/blog/cosmopedia)
  - [AI models collapse when trained on recursively generated
    data](https://www.nature.com/articles/s41586-024-07566-y)
  - [Best Practices and Lessons Learned on Synthetic
    Data](https://arxiv.org/abs/2404.07503)
