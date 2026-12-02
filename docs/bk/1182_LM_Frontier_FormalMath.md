-----

| Title     | LM Frontier FormalMath                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:01:52Z`                                 |
| Updated @ | `2026-12-02T13:01:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1182) |

-----

# 数学证明与形式化

数学是检验推理能力的"纯净试验场"：答案可严格验证。LLM
在**数值答案**数学（GSM8K、MATH、AIME）上已很强，但**证明**要求每一步都**严格正确**。**形式化数学**用
**Lean / Isabelle / Coq** 等证明助手把定理与证明写成机器可检验的代码，使 AI 生成的证明**可被 100%
验证**。属于 [LM RoadMap](0858_LM_RoadMap.md)，数值型评测见
[代码与数学评测](1146_LM_Eval_CodeMath.md)。

## 两条路线

``` mermaid
flowchart TD
    A["AI 数学证明"] --> B["自然语言证明：LLM 直接写 LaTeX / 文字证明（推理模型），靠人 / LLM 评审判断对错"]
    A --> C["形式化证明：生成 Lean / Isabelle 代码，由证明内核验证（零幻觉）"]
    B --> D["优点：灵活、可读、利用大量文本；缺点：难以自动验证、可能有细微错误"]
    C --> E["优点：严格可验证，可用作 RL 的可靠奖励；缺点：形式化数据少、证明冗长、需与自然语言桥接"]
```

图中：自然语言证明灵活但验证困难；形式化证明严格可验证但门槛高。二者正在融合（**自动形式化**：自然语言 ↔ 形式语言）。

## 形式化证明基础

**交互式定理证明器（ITP）**：

| 系统                               | 说明                                                       |
| -------------------------------- | -------------------------------------------------------- |
| **Lean 4 + Mathlib**             | 当前 AI 数学的**主流平台**；Mathlib 是庞大的形式化数学库（数十万定理）；函数式编程语言兼证明语言 |
| **Isabelle/HOL**                 | 经典；Sledgehammer 自动化强；用于软件验证与部分 AI 研究（PISA 数据集）           |
| **Coq / Rocq**                   | 四色定理、CompCert 编译器验证                                      |
| **HOL Light / Metamath / Mizar** | 其他系统                                                     |

表中两列：系统、说明。

一个 Lean 4 例子（定理 + 战术证明）：

``` lean
theorem add_comm_example (a b : ℕ) : a + b = b + a := by
  induction a with
  | zero => simp
  | succ n ih => omega

-- 证明由"战术（tactic）"逐步将目标化简为已知事实；内核最终检查整个证明项，错误则报错
```

证明状态（goal）是模型的"观察"：

$$ \\text{状态 }s=\\big(\\Gamma\\vdash G\\big)\\ \\xrightarrow{\\
\\text{tactic }a\\ }\\ s'=\\big(\\Gamma'\\vdash G'\\big)\\ \\cdots\\
\\to\\ \\text{no goals} $$

其中：$\\Gamma$ 是当前假设（上下文）；$G$ 是待证目标；tactic（如
`simp`、`omega`、`induction`、`apply`、`rw`）把目标转化为更简单的子目标；当所有目标被解决，证明完成并由**内核**检验。这使证明搜索成为**带可靠环境反馈的序列决策问题**——非常适合
RL。

## 方法演进

| 阶段                           | 代表                                                                                                                                                                                          | 方法                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **早期神经证明器**                  | **GPT-f（OpenAI，2020）**、PACT、HTPS（树搜索）、**Lean-GPT / LeanDojo（ReProver：检索增强的前提选择）**                                                                                                           | 语言模型生成 tactic + 最佳优先搜索；**前提检索**（从 Mathlib 找相关引理）是关键                            |
| **专家迭代 / 自改进**               | **Expert Iteration、DeepSeek-Prover V1/V1.5（RMaxTS：蒙特卡洛树搜索）、InternLM-Math、Lean-STaR（先写自然语言思路再写 tactic）**                                                                                     | 用生成的成功证明再训练，循环增强                                                               |
| **整证明生成（Whole-proof）**       | **DeepSeek-Prover V1.5、Goedel-Prover、Kimina-Prover（长 CoT + RL）、DeepSeek-Prover-V2（671B，递归子目标分解 + RL）、Seed-Prover（字节）、StepFun-Prover**                                                       | 一次生成完整 Lean 证明；用**证明内核反馈作可验证奖励**做 RL（GRPO），见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md) |
| **自动形式化（Autoformalization）** | Draft-Sketch-Prove（DSP）、Autoformalization with LLMs（Wu et al. 2022）、**Herald、Kimina-Autoformalizer**                                                                                        | 自然语言题 / 证明 → 形式语句 / 证明；是**扩大训练数据**的关键                                          |
| **几何**                       | **AlphaGeometry（2024）/ AlphaGeometry 2**：神经符号（LM 提辅助构造 + 符号推理引擎 DD+AR）；合成 1 亿条几何证明数据                                                                                                        | IMO 几何题接近金牌水平                                                                  |
| **IMO 系统**                   | **AlphaProof + AlphaGeometry 2（IMO 2024 银牌，28/42）**；**Gemini Deep Think / OpenAI 实验模型（IMO 2025 金牌水平，自然语言证明，35/42）**；Harmonic **Aristotle（Lean 形式化，IMO 2025 金牌）**、Seed-Prover（字节，形式化解 5/6 题） | 竞赛级证明已达顶尖水平                                                                    |

表中三列：阶段、代表、方法。

**AlphaProof 的做法**：把数学命题**自动形式化**成数百万 Lean 问题；用 **AlphaZero 式 RL**（搜索 +
自博弈）训练，在**测试时对每个题继续做 RL（TTRL，针对问题的变体）**——体现测试时计算扩展，见
[长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)。

## 基准

| 基准                                                         | 内容                                                                  | 说明                                          |
| ---------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------- |
| **miniF2F**                                                | 488 道奥赛 / 高中题（AMC、AIME、IMO）的形式化，含 Lean / Isabelle / Metamath 版本     | 经典；顶级证明器已 **\> 90%**（miniF2F-test）接近饱和      |
| **ProofNet**                                               | 本科数学（分析、代数）形式化                                                      | 更接近真实课程                                     |
| **PutnamBench**                                            | Putnam 竞赛题的 Lean 形式化（600+ 题）                                        | 难度高，早期通过率个位数，Seed-Prover / Aristotle 等已大幅突破 |
| **FormalMATH、CombiBench（组合）、ProverBench**                  | 更大规模 / 更多领域                                                         | 抗污染                                         |
| **FrontierMath**                                           | 研究级**数值答案**题（隐藏集）                                                   | 非形式化，见 [代码与数学评测](1146_LM_Eval_CodeMath.md)  |
| **IMO / USAMO（自然语言证明）评审**                                  | 人工 / LLM 评分；**MathArena**（USAMO 2025：多数推理模型 \< 5%，2025 年下半年快速提升到金牌） | 证明评估需严格评分标准                                 |
| **Lean 工具链评测：LeanDojo Benchmark、CoqGym、PISA、Isabelle 数据集** | 定理证明数据与交互环境                                                         | —                                           |

表中三列：基准、内容、说明。

## 自然语言证明 vs 形式证明

| 维度       | 自然语言证明（推理模型）                | 形式化证明                                     |
| -------- | --------------------------- | ----------------------------------------- |
| **验证**   | 难：需专家 / LLM 评审，可能有"看似合理的错误" | **严格**：内核检查，无误才算                          |
| **可读性**  | 好                           | 差（冗长的 tactic）                             |
| **训练信号** | 稀疏、难自动化                     | **可靠的可验证奖励**，适合大规模 RL                     |
| **数据**   | 海量文本                        | 形式化库规模小（Mathlib 数十万定理）→ 靠**自动形式化 + 合成**扩充 |
| **覆盖**   | 全数学                         | 形式化库未覆盖的领域难以表达                            |
| **应用**   | 教学、辅助思考                     | 验证关键定理、软件 / 硬件验证、可信 AI                    |

表中三列：维度、自然语言证明、形式化证明。

LLM
的自然语言证明常见\*\*"伪证明"\*\*：跳步、循环论证、对不成立的命题"证明"成功、虚构引理。**把自然语言推理与形式验证结合**（先写思路再形式化并验证；用验证结果过滤
/ 训练）是趋势。

## 技术要点

### 1\. 前提选择（Premise Selection）

Mathlib 有数十万引理，**找对用哪条**至关重要：

  - **检索**：用嵌入 / 稀疏检索从库中取相关引理（ReProver / LeanDojo 检索器）；
  - **LLM 直接记忆**大模型已记住常用引理名；
  - 与 RAG 类似，见 [LM RAG](0461_LM_RAG.md)。

### 2\. 搜索与采样

  - **最佳优先搜索 / MCTS（树搜索）**：按模型对状态的价值与策略概率展开；
  - **整证明采样 + pass@k**：大量采样（如 pass@8192 /
    32）直到内核验证通过——**验证器完美，故并行采样效果极佳**，见
    [长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)；
  - **子目标分解（DeepSeek-Prover-V2）**：用强推理模型（DeepSeek-V3）把定理分解为子目标 + 形式化草图 →
    小模型逐个证明 → 合成"链式思考 + 形式证明"冷启动数据。

### 3\. 训练

  - **SFT**：Mathlib 证明、合成证明、自动形式化数据；
  - **RL（GRPO / PPO / Expert Iteration）**：奖励 = 内核验证结果（通过 =
    1）；注意**奖励黑客**（利用形式化语句漏洞：如证明了与原题不等价的"弱化命题"、`sorry`、公理滥用、不一致的定义）——需严格检查**形式化语句与原题等价**，见
    [奖励黑客与过优化](0983_LM_FT_RewardHacking.md)；
  - **长 CoT + 工具反馈**：Kimina-Prover、Goedel-Prover-V2 引入模型自我验证 /
    修复（根据编译错误迭代修改）；
  - **难度课程**：从简单到难，合成变体题（AlphaProof 的数百万变体）。

### 4\. 形式化的"语句正确性"问题

自动形式化可能产生**错误的形式化命题**（缺少条件、量词错），即使被"证明"也没有意义。缓解：多模型互译回译一致性检验、人工审查、**形式化语句的等价性判别**、使用经审核的基准语句。

## 数学发现与协作

  - **AI 辅助猜想与直觉（DeepMind × 纽结理论 / 表示论，Nature 2021）**：用 ML
    发现数据中的模式引导数学家；
  - **FunSearch / AlphaEvolve**：用 LLM + 进化搜索发现**新的数学构造 / 算法**（cap set
    下界、矩阵乘法、接吻数问题改进），见 [AI for
    Science](1181_LM_Frontier_AIForScience.md)；
  - **Terence Tao 等对 Lean + AI 协作**的实践；**Equational Theories
    Project（大规模众包 + 自动证明）**；
  - **形式化大定理**：费马大定理（Lean 形式化项目进行中）、**Lean 辅助验证 AI 生成的证明**；
  - **LLM 作为数学助手**：检索文献、写草稿、检查计算，需要人类把关。

## 局限

1.  **形式化数据与库覆盖不足**：很多现代数学领域（代数几何、数论前沿）库尚不完备；
2.  **证明长度与组合爆炸**：深层证明搜索昂贵；
3.  **语句形式化错误与奖励黑客**；
4.  **从竞赛到研究的鸿沟**：IMO
    题是"巧妙的短证明"，研究数学需要新概念、长理论构建与文献积累；**FrontierMath、研究级证明**仍困难；
5.  **可读性与可解释性**：机器生成的形式证明难以让人理解；
6.  **评测污染**：竞赛题 / 公开基准泄漏，见 [评测集污染](1153_LM_Eval_Contamination.md)；
7.  **计算成本**：AlphaProof 对单个 IMO 题需**数天算力**；
8.  自然语言证明的**可靠自动评分**仍未解决。

## 实践入口

``` bash
# 使用 Lean 4 + Mathlib + 开源证明器（示意）
git clone https://github.com/leanprover-community/mathlib4 && cd mathlib4 && lake exe cache get
# 运行 DeepSeek-Prover-V2 / Goedel-Prover / Kimina-Prover 的推理脚本，对 miniF2F 语句生成证明并用 Lean 内核验证
```

  - **工具**：**LeanDojo（环境 + 检索器）、Lean Copilot（IDE 内 LLM 辅助）、LeanSearch /
    Moogle（Mathlib 搜索）、Kimina Lean Server（并行验证服务）、PyPantograph、REPL**；
  - **学习路径**：先学 Lean 4 + Mathlib 基础（《Mathematics in Lean》、Natural Number
    Game），再看 miniF2F 与开源证明器；
  - **复用 LLM 能力**：用推理模型写自然语言思路，再翻译成 Lean，并用报错迭代修复，见
    [计划与反思](1091_LM_Agent_PlanReflect.md)；
  - **验证链路**：任何 AI 生成的"证明"都应**经内核验证**才可信。

## Reference

  - [AlphaGeometry](https://www.nature.com/articles/s41586-023-06747-5)
    / [AI achieves silver-medal standard solving IMO problems
    (AlphaProof)](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/)
  - [DeepSeek-Prover-V2](https://arxiv.org/abs/2504.21801) /
    [DeepSeek-Prover-V1.5](https://arxiv.org/abs/2408.08152)
  - [Goedel-Prover](https://arxiv.org/abs/2502.07640) /
    [Kimina-Prover](https://arxiv.org/abs/2504.11354) /
    [Seed-Prover](https://arxiv.org/abs/2507.23726)
  - [LeanDojo: Theorem Proving with Retrieval-Augmented Language
    Models](https://arxiv.org/abs/2306.15626)
  - [miniF2F](https://arxiv.org/abs/2109.00110) /
    [PutnamBench](https://arxiv.org/abs/2407.11214) /
    [ProofNet](https://arxiv.org/abs/2302.12433)
  - [Generative Language Modeling for Automated Theorem Proving
    (GPT-f)](https://arxiv.org/abs/2009.03393)
  - [Mathematics in
    Lean](https://leanprover-community.github.io/mathematics_in_lean/)
