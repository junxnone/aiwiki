-----

| Title     | LM FT PRM                                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:34Z`                                |
| Updated @ | `2026-12-02T11:00:34Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/984) |

-----

# 过程奖励 PRM

**过程奖励模型（Process Reward Model,
PRM）**对推理链的**每一步**打分，而不是只对最终答案打分的**结果奖励模型（ORM）**。它能指出"哪一步错了"，用于训练、重排序与搜索。属于
[LM RoadMap](0858_LM_RoadMap.md)，对照见 [奖励模型](0978_LM_FT_RewardModel.md)。

## ORM 与 PRM

``` mermaid
flowchart LR
    subgraph ORM["结果奖励 ORM"]
      A1["步骤1"] --> A2["步骤2"] --> A3["步骤3"] --> AF["最终答案 → 一个分数"]
    end
    subgraph PRM["过程奖励 PRM"]
      B1["步骤1 → 分数"] --> B2["步骤2 → 分数"] --> B3["步骤3 → 分数"]
    end
```

图中：ORM 只在终点给一个分数；PRM 在每步给分，信用分配更精确。

| 维度      | ORM            | PRM                      |
| ------- | -------------- | ------------------------ |
| 监督粒度    | 整条回答           | 每个推理步骤                   |
| 标注成本    | 低（只需对错）        | 高（逐步标注）或需自动构造            |
| 信用分配    | 粗（步骤对错混在一起）    | 细                        |
| 抗"歪打正着" | 弱（错误过程得对答案也得分） | 强                        |
| 主要用途    | 重排序、RL 奖励      | Best-of-N 重排、树搜索、过程监督 RL |

表中三列：维度、ORM、PRM。OpenAI 的 *Let's Verify Step by Step* 表明：在 MATH 上，过程监督训练的
PRM 优于结果监督。

## 训练 PRM

把推理拆成步骤（换行或特殊分隔符），每个步骤结尾位置预测"正确 / 错误"的概率：

$$ \\mathcal{L}*{\\text{PRM}}=-\\sum*{k=1}^{K}\\Big\[y\_k\\log
p\_\\phi(s\_k)+(1-y\_k)\\log\\big(1-p\_\\phi(s\_k)\\big)\\Big\] $$

其中：$K$ 是步骤数；$s\_k$ 是前 $k$ 步构成的前缀；$y\_k\\in{0,1}$ 是第 $k$
步标签；$p\_\\phi(s\_k)$ 是 PRM 预测"该步正确"的概率。

### 标注来源

1.  **人工逐步标注**：PRM800K（80 万步骤标签），质量高、成本高；
2.  **蒙特卡洛估计（Math-Shepherd）**：从第 $k$ 步出发多次采样续写，**最终答案正确的比例**即该步的价值估计
    $\\hat
    v\_k=\\frac1M\\sum\_m\\mathbb{1}\[\\text{答案}\_m\\text{正确}\]$——自动、可扩展，但有噪声；
3.  **强模型 / LLM-as-Judge 打分**，见
    [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
4.  **隐式 PRM**：用结果标签训练的 DPO 式对数似然比间接得到步骤奖励，免步骤标注。

## 如何使用

  - **Best-of-N 重排**：采样 $N$ 条推理，用 PRM 聚合步骤分（取**最小值**或乘积）选最优，见
    [长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)；
  - **树搜索 / Beam Search**：在每步用 PRM 剪枝，引导 MCTS 或束搜索；
  - **RL 的稠密奖励**：把步骤分作为 token / 步骤级奖励，缓解稀疏奖励，见 [GRPO 与
    RLVR](0977_LM_FT_GRPO.md)；
  - **错误定位**：用于数据清洗与教学（指出第一个错误步骤）。

## 争议与现状

  - DeepSeek-R1 等报告：PRM 的**步骤定义模糊、标注困难、易被黑客**（模型钻 PRM 漏洞），在大规模 RL
    中收益不如简单的**规则结果奖励**，因此 R1 未采用 PRM；
  - 但在**搜索与重排序**、较小模型与难题上，PRM 仍有价值；
  - 研究方向：更好的自动标注、**生成式验证器（GenRM / 让验证器先思考再判断）**、Process Advantage
    Verifiers；
  - 与[奖励黑客](0983_LM_FT_RewardHacking.md)的关系：过程奖励若不够鲁棒，同样会被过优化。

## 评估

  - **ProcessBench**：识别推理链中第一个错误步骤；
  - **PRM Best-of-N 准确率**随 $N$ 的增长曲线；
  - 跨领域泛化（数学 → 代码 / 科学）。

## Reference

  - [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050)
  - [Math-Shepherd](https://arxiv.org/abs/2312.08935)
  - [ProcessBench](https://arxiv.org/abs/2412.06559)
  - [Generative Verifiers](https://arxiv.org/abs/2408.15240)
  - [Free Process Rewards without Process
    Labels](https://arxiv.org/abs/2412.01981)
