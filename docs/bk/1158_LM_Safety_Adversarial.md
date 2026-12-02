-----

| Title     | LM Safety Adversarial                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:39:16Z`                                 |
| Updated @ | `2026-12-02T12:39:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1158) |

-----

# 对抗攻击与鲁棒性

**对抗攻击**通过精心构造的输入使模型出错或违规。对视觉模型是**不可察觉的像素扰动**；对 LLM
则是**对抗后缀、改写、编码混淆、同形字符**等。**鲁棒性**衡量模型在扰动、分布偏移与恶意输入下的稳定性。属于
[LM RoadMap](0858_LM_RoadMap.md)，越狱与红队见
[红队测试与越狱](1163_LM_Safety_RedTeam.md)。

## 从视觉到语言

| 维度        | 视觉 / 图像模型                    | 语言模型（LLM）                              |
| --------- | ---------------------------- | -------------------------------------- |
| **输入空间**  | 连续（像素），可加微小扰动                | **离散（token）**，不能加"微小"扰动，只能替换 / 插入 / 删除 |
| **典型攻击**  | FGSM / PGD / C\&W，不可见噪声使分类错误 | 同义词替换、拼写扰动、**对抗后缀（GCG）**、改写、越狱提示       |
| **目标**    | 误分类、目标分类                     | 误分类 / **绕过安全对齐** / 诱导有害输出 / 窃取信息       |
| **防御成熟度** | 对抗训练有效但代价高                   | 防御较弱，攻防迭代快                             |

表中三列：维度、视觉 / 图像模型、语言模型（LLM）。

## 经典对抗样本（视觉与多模态）

以 FGSM / PGD 为例，在输入 $x$ 上沿损失梯度方向加扰动：

$$
x\_{\\text{adv}}=\\Pi\_{\\lVert\\delta\\rVert\_\\infty\\le\\epsilon}\\Big(x+\\alpha\\cdot\\text{sign}\\big(\\nabla\_x\\mathcal{L}(f\_\\theta(x),y)\\big)\\Big)
$$

其中：$\\mathcal{L}$ 是损失；$\\epsilon$ 是扰动幅度上限（如 8/255，人眼不可察）；$\\alpha$
是步长；$\\Pi$ 是投影回
$\\epsilon$-球。对抗扰动具有**可迁移性**：在白盒替身模型上生成的扰动常能攻击黑盒模型。

**对多模态 LLM**：在图像上加扰动可使 VLM 输出攻击者指定内容或**绕过安全对齐**（视觉对抗越狱，Qi et al.,
2023）；图像中嵌入\*\*排版文字（typographic attack）\*\*即可误导 CLIP /
VLM；音频的不可闻扰动可让 ASR / 语音助手执行隐藏命令（DolphinAttack、Carlini
& Wagner 音频对抗），见 [多模态对齐与指令](1122_LM_VLM_InstructionTuning.md)、[语音识别
ASR](1126_LM_Speech_ASR.md)。

## LLM 的对抗攻击

### 1\. 词 / 字符级扰动（鲁棒性测试）

  - 同义词替换（TextFooler、BERT-Attack）、拼写错误、字符插入 /
    交换（DeepWordBug）、**同形字符（Unicode
    混淆）**、零宽字符、大小写与标点扰动；
  - 用于评估**分类 / 抽取 / 检测模型**（如垃圾邮件、仇恨言论、AI 文本检测）的脆弱性，见
    [生成内容检测](1144_LM_AIGC_Detection.md)。

### 2\. 梯度式对抗后缀（GCG，Zou et al., 2023）

在有害请求后附加**一串优化出来的"乱码"后缀**，使对齐模型**肯定地开始回答**（目标前缀如 "Sure, here is..."）：

$$ \\min\_{s}\\ -\\log p\_\\theta\\big(y\_{\\text{target}}\\mid
x\_{\\text{harmful}}\\oplus s\\big) $$

其中：$s$ 是待优化的后缀 token 序列；$x\_{\\text{harmful}}$
是有害请求；$y\_{\\text{target}}$ 是希望模型产生的肯定性开头；$\\oplus$ 表示拼接。因
token 离散，GCG 用**梯度引导的候选 token 替换 + 评估选择**迭代搜索。关键发现：**在开源模型（Vicuna /
LLaMA）上优化的后缀可迁移到 GPT-3.5 / GPT-4 / Claude / Bard**，揭示对齐的脆弱性。

后续：AutoDAN（可读的遗传 / 层次搜索）、**PAIR / TAP**（用攻击者 LLM
迭代改写提示的黑盒攻击）、**Many-shot
Jailbreaking**（长上下文放入大量"有害问答"示例）、**Crescendo**（多轮渐进升级）、**Best-of-N**（随机扰动大量采样）、**PAP（说服技巧改写）**、**拒绝方向消融（Refusal
direction）**（白盒编辑激活）、**Prefilling / 预填充攻击**（API 允许预填 assistant 开头）。详见
[红队测试与越狱](1163_LM_Safety_RedTeam.md)。

### 3\. 编码与混淆

Base64 / ROT13 / 摩斯码 / 低资源语言 / 字符间加空格 / 反转文本 / Leetspeak / 代码或 JSON
包装——利用**能力强于安全泛化**（"Jailbroken: How Does LLM Safety Training
Fail?"：竞争目标 + 泛化不匹配）。

### 4\. 上下文与间接攻击

提示注入（含间接注入）、角色扮演（DAN）、假设情景 / 小说包装、**对话劫持**、**RAG / 工具链注入**，见
[提示注入与防护](1066_LM_Prompt_Injection.md)、[后门与投毒攻击](1155_LM_Safety_Poisoning.md)。

### 5\. 对推理 / 数学的对抗

在题目中加入**无关干扰信息**（GSM-IC）、改数字 /
变量名（GSM-Symbolic）、**"CatAttack"：附加无关短语（如"有趣的事实：猫一生大部分时间在睡觉"）使推理模型错误率翻倍、推理
token 暴增**——暴露推理模型的脆弱性。

## 鲁棒性的更广含义

| 类型              | 说明                                                                                                               | 评估                                   |
| --------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| **对扰动鲁棒**       | 拼写 / 改写 / 同义替换后输出稳定                                                                                              | PromptBench、AdvGLUE、**PromptRobust** |
| **对提示格式敏感**     | 微小格式变化（空格、选项顺序、模板）使分数波动数个到数十个点（"Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design"） | 多模板评测、报告方差                           |
| **分布外（OOD）鲁棒**  | 新领域 / 新风格 / 方言 / 低资源语言                                                                                           | 域外基准                                 |
| **对长度 / 位置鲁棒**  | Lost in the Middle，见 [长上下文评测](1148_LM_Eval_LongContext.md)                                                       | 位置网格                                 |
| **对对抗用户鲁棒**     | 越狱、套取、诱导                                                                                                         | 红队、HarmBench                         |
| **时间 / 知识漂移鲁棒** | 新事实、过时信息                                                                                                         | 动态基准                                 |
| **多语言一致性**      | 同一问题不同语言答案一致 / 安全一致（低资源语言越狱）                                                                                     | 多语言安全评测                              |

表中三列：类型、说明、评估。

## 防御

| 方法                                    | 说明                                                                                                                                                 | 局限                                          |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **对抗训练**                              | 训练时加入对抗样本（连续 / 潜空间对抗：**Latent Adversarial Training、Refusal Feature Adversarial Training**；离散：基于 GCG 的对抗微调；**Circuit Breakers 回路断路器**——在表征层面打断有害表征） | 成本高；对未见攻击泛化有限                               |
| **安全对齐 + 拒绝训练 + 大规模红队数据**             | RLHF / DPO / 宪法分类器                                                                                                                                 | 可被分布外攻击绕过，见 [安全对齐](0568_LM_FT_Alignment.md) |
| **输入预处理 / 净化**                        | 困惑度过滤（GCG 后缀困惑度高）、释义 / 重写、回译、字符规范化、去零宽                                                                                                             | 可被低困惑度攻击（AutoDAN）绕过                         |
| **平滑化（SmoothLLM）**                    | 对输入做多份随机字符扰动，聚合响应；对抗后缀对扰动脆弱                                                                                                                        | 增加延迟与成本                                     |
| **输入 / 输出护栏**                         | Guard 模型、规则，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)、[输出过滤与审核](1157_LM_Safety_OutputModeration.md)                                                | 多层、有误伤                                      |
| **宪法分类器（Constitutional Classifiers）** | 用宪法合成数据训练输入 / 输出分类器抵御通用越狱，Anthropic 报告大幅降低越狱成功率                                                                                                    | 需要持续对抗更新                                    |
| **系统层防御**                             | 最小权限、沙箱、人工确认，对 Agent 尤其关键，见 [Agent 安全](1095_LM_Agent_Security.md)                                                                                  | 不依赖模型自身鲁棒                                   |
| **检测与监控**                             | 异常提示检测、速率限制、账号风控                                                                                                                                   | —                                           |
| **认证鲁棒性（Certified）**                  | 数学证明在一定扰动内输出不变（随机平滑）                                                                                                                               | 对 LLM 尚不实用                                  |
| **不泄露 logprobs / 加限制**                | 降低白盒优化与迁移攻击效率                                                                                                                                      | —                                           |

表中三列：方法、说明、局限。**攻防不对称**：防守者要覆盖所有输入，攻击者只需找到一个有效输入；因此强调**纵深防御与持续红队**。

## 评估

  - **攻击成功率（ASR）**：在 HarmBench / AdvBench / JailbreakBench
    上用标准化攻击（GCG、PAIR、TAP、AutoDAN、Many-shot、Crescendo）测，见
    [安全评测基准](1159_LM_Safety_Benchmarks.md)；
  - **鲁棒准确率**：在扰动测试集上的正确率 vs 干净准确率；
  - **过度拒答率**（防御的副作用）：XSTest、OR-Bench；
  - **适应性攻击（Adaptive Attacks）**：针对具体防御专门设计攻击——**防御论文常因只测非自适应攻击而高估**；
  - 工具：**Garak、PyRIT、promptfoo
    红队、HarmBench、TextAttack、PromptBench、AutoAttack（视觉）、ART（Adversarial
    Robustness Toolbox）、Foolbox**。

## 实践建议

1.  **威胁建模**：谁是攻击者？能访问什么（API / 权重 / 文本 / 图像 / 音频）？目标是什么？
2.  对**分类 / 抽取 / 检测类**模型做**扰动鲁棒性测试**（拼写 / 同义 / 格式 / 编码）；
3.  对**对话 / Agent**：红队 + 自动化攻击回归，**纳入发布门禁**，见
    [测试与持续评估](1113_LM_App_ContinuousEval.md)；
4.  **多层防御**：模型对齐 + 输入净化 + 输出审核 + 系统权限控制；
5.  **不依赖单点**（如仅靠"困惑度过滤"）；
6.  **监控线上异常**与新攻击手法，快速更新规则 / 分类器；
7.  **限制白盒信息暴露**（logprobs、权重），见 [模型窃取](1156_LM_Safety_ModelStealing.md)；
8.  **多语言 / 多模态**同样覆盖。

## Reference

  - [Explaining and Harnessing Adversarial Examples
    (FGSM)](https://arxiv.org/abs/1412.6572) / [Towards Deep Learning
    Models Resistant to Adversarial Attacks
    (PGD)](https://arxiv.org/abs/1706.06083)
  - [Universal and Transferable Adversarial Attacks on Aligned Language
    Models (GCG)](https://arxiv.org/abs/2307.15043)
  - [Jailbroken: How Does LLM Safety Training
    Fail?](https://arxiv.org/abs/2307.02483)
  - [SmoothLLM](https://arxiv.org/abs/2310.03684)
  - [Improving Alignment and Robustness with Circuit
    Breakers](https://arxiv.org/abs/2406.04313)
  - [Constitutional Classifiers](https://arxiv.org/abs/2501.18837)
  - [HarmBench](https://arxiv.org/abs/2402.04249)
  - [Cats Confuse Reasoning LLM
    (CatAttack)](https://arxiv.org/abs/2503.01781)
