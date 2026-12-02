-----

| Title     | LM Prompt FewShotCoT                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:41:57Z`                                 |
| Updated @ | `2026-12-02T11:41:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1064) |

-----

# Few-shot 与 CoT

两个最经典的提示技巧：\*\*Few-shot（少样本）\*\*用几个示例教模型"怎么做"；\*\*CoT（Chain-of-Thought，思维链）\*\*让模型先写出推理过程再给答案。属于
[LM RoadMap](0858_LM_RoadMap.md)，基础见 [Prompt
工程基础](1063_LM_Prompt_Basics.md)。

## 上下文学习（In-Context Learning）

模型无需更新参数，仅靠提示中的示例就能"学会"任务：

| 范式            | 提示中含          | 适用                                              |
| ------------- | ------------- | ----------------------------------------------- |
| **Zero-shot** | 只有指令          | 任务简单、模型强                                        |
| **One-shot**  | 1 个示例         | 展示格式                                            |
| **Few-shot**  | 2–10 个示例      | 复杂格式、特定风格、边界规则                                  |
| **Many-shot** | 数十到数百示例（长上下文） | 接近微调效果，见 [长上下文推理](1012_LM_Infer_LongContext.md) |

表中三列：范式、提示中含、适用。

### 选示例的要点

1.  **代表性与多样性**：覆盖主要类别与边界情况，而不是 5 个相似样例；
2.  **格式完全一致**：输入输出的标记、分隔符、字段顺序一致；
3.  **标签平衡**：分类任务各类数量大体均衡，避免多数标签偏置；
4.  **顺序**：对结果有影响（近因偏置：最后一个示例影响更大），可随机打乱评估稳定性；
5.  **动态检索示例（kNN 选例）**：按与当前输入的嵌入相似度从示例库选最相近的 $k$ 个，通常显著优于固定示例，见
    [向量数据库](1074_LM_RAG_VectorDB.md)；
6.  **难例优先**：包含容易出错的案例；
7.  **示例质量 \> 数量**：错误示例会误导；
8.  长上下文成本：示例越多越贵，用 [Prefix Cache](1002_LM_Infer_PrefixCache.md) 缓存固定部分。

<!-- end list -->

``` text
把评论分类为 正面 / 负面 / 中性，只输出类别。

评论：物流很快，包装完好。 → 正面
评论：用了两天就坏了，客服也不理人。 → 负面
评论：和描述一致，没什么特别。 → 中性
评论：{新评论} →
```

## 思维链（CoT）

**Zero-shot CoT**：在问题后加 "让我们一步步思考"（Let's think step by step）。 **Few-shot
CoT**：示例中给出**推理过程 + 答案**。

``` text
问：食堂有 23 个苹果，用掉 20 个，又买 6 个，现在有几个？
答：原有 23 个；用掉 20 个剩 3 个；又买 6 个，3+6=9。答案：9。
问：{新问题}
答：
```

为什么有效：把复杂问题分解为多个简单步骤，每步生成的中间 token 成为后续步骤的"工作记忆"，相当于**在推理时增加了计算量**：

$$ p(a\\mid q)=\\sum\_{r}p(r\\mid q),p(a\\mid q,r) $$

其中：$q$ 是问题；$r$ 是推理链（隐变量）；$a$ 是答案。CoT 让模型显式采样 $r$ 再条件化生成
$a$，对多步算术、常识与符号推理提升显著。

### 适用与局限

  - **适用**：数学、逻辑、多步推理、复杂规划、代码调试；
  - **不适用 / 收益小**：简单事实问答、分类、检索式任务；小模型（\< 10B）CoT 收益不稳定甚至有害；
  - **成本**：输出 token 增多，延迟与费用上升；
  - **忠实性问题**：写出的推理链**不一定反映模型真实的内部计算**，可能事后合理化；
  - **推理模型**（o1、R1、Claude 扩展思考）已内置长思维链，**不再需要手写 "step by
    step"**，应让模型自主思考，见 [推理模型 o1 与
    R1](1178_LM_Frontier_ReasoningModels.md)、[长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)。

## CoT 的变体

| 变体                           | 思路                      | 参考                                              |
| ---------------------------- | ----------------------- | ----------------------------------------------- |
| **Self-Consistency**         | 多次采样推理链，对答案投票           | 见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md) |
| **Least-to-Most**            | 先分解为子问题，由易到难逐个解决        | 组合泛化                                            |
| **Plan-and-Solve**           | 先制定计划，再执行               | 减少漏步                                            |
| **Tree of Thoughts**         | 搜索多条推理路径并评估回溯           | 见 [ReAct 与思维树](1070_LM_Prompt_ReActToT.md)      |
| **ReAct**                    | 推理与工具行动交替               | 同上                                              |
| **Program-of-Thought / PAL** | 推理用代码表达，交给解释器执行         | 精确计算，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md) |
| **Auto-CoT**                 | 自动聚类问题并生成示范推理           | 免手写示例                                           |
| **Contrastive CoT**          | 同时给出正确与错误推理示例           | 学会避开典型错误                                        |
| **Chain-of-Verification**    | 起草 → 提出验证问题 → 独立回答 → 修订 | 减少幻觉                                            |

表中三列：变体、思路、参考。

## 使用建议

1.  推理类任务先试 **zero-shot CoT**，再考虑 few-shot CoT；
2.  要求把**推理与最终答案分开**（如
    `<thinking>…</thinking><answer>…</answer>`），便于解析与只展示答案；
3.  最终答案前加固定标记（"答案："），方便抽取；
4.  对关键任务结合**自我一致性**或验证器；
5.  用评测集比较"有 / 无 CoT""不同示例集"的效果，见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)；
6.  注意**推理链泄漏**：若不希望用户看到内部推理，需过滤；
7.  在微调中蒸馏 CoT 可让小模型获得推理能力，见 [蒸馏式对齐](0985_LM_FT_DistillAlignment.md)。

## Reference

  - [Language Models are Few-Shot Learners
    (GPT-3)](https://arxiv.org/abs/2005.14165)
  - [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903)
  - [Large Language Models are Zero-Shot
    Reasoners](https://arxiv.org/abs/2205.11916)
  - [Many-Shot In-Context Learning](https://arxiv.org/abs/2404.11018)
  - [Rethinking the Role of
    Demonstrations](https://arxiv.org/abs/2202.12837)
