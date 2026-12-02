-----

| Title     | LM FT KTOORPO                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:23Z`                                |
| Updated @ | `2026-12-02T11:00:23Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/981) |

-----

# KTO ORPO SimPO

[DPO](0976_LM_FT_DPO.md) 之后出现了一批更简单或数据要求更低的偏好优化方法：**KTO** 只需"好 /
坏"二元标签；**ORPO** 把偏好优化并入 SFT，不要参考模型；**SimPO**
去掉参考模型并做长度归一化。属于 [LM
RoadMap](0858_LM_RoadMap.md)。

## 总览

| 方法             | 数据                 | 参考模型    | 核心思想                       |
| -------------- | ------------------ | ------- | -------------------------- |
| DPO            | 偏好对                | 需要      | 隐式奖励 + Bradley–Terry       |
| **IPO**        | 偏好对                | 需要      | 平方损失，缓解 DPO 过拟合            |
| **KTO**        | **单条回答 + 好 / 坏标签** | 需要      | 前景理论的价值函数                  |
| **ORPO**       | 偏好对                | **不需要** | SFT 损失 + 赔率比惩罚             |
| **SimPO**      | 偏好对                | **不需要** | 平均对数概率作隐式奖励 + 间隔           |
| **RPO / DPOP** | 偏好对                | 需要      | DPO + chosen 的 SFT 项，防似然下降 |

表中四列：方法、数据、参考模型、核心思想。

## KTO（Kahneman–Tversky Optimization）

借鉴前景理论：人对损失比对收益更敏感。定义隐式奖励
$r\_\\theta(x,y)=\\beta\\log\\frac{\\pi\_\\theta(y\\mid
x)}{\\pi\_{\\text{ref}}(y\\mid x)}$，以及参考点 $z\_{\\text{ref}}$（KL 估计）：

$$
\\mathcal{L}*{\\text{KTO}}=\\mathbb{E}\\Big\[\\lambda\_y-v(x,y)\\Big\],\\quad
v=\\begin{cases}\\lambda\_D,\\sigma\\big(r*\\theta-z\_{\\text{ref}}\\big)\&y\\text{
为好}\\\[2pt\]\\lambda\_U,\\sigma\\big(z\_{\\text{ref}}-r\_\\theta\\big)\&y\\text{
为坏}\\end{cases} $$

其中：$\\lambda\_D,\\lambda\_U$ 是好 / 坏样本的权重（可调节类别不平衡）；$z\_{\\text{ref}}$
是用批内样本估计的参考点；$\\sigma$ 是 sigmoid。**优点**：只需二元信号（点赞 / 点踩、通过 /
失败），这种数据在业务中最容易积累；可处理好坏样本数量悬殊。

## ORPO（Odds Ratio Preference Optimization）

在 SFT 损失上加一项**赔率比**惩罚，**单阶段**同时完成指令微调与偏好对齐，无需参考模型：

$$
\\mathcal{L}*{\\text{ORPO}}=\\mathcal{L}*{\\text{SFT}}(y\_w)-\\lambda\\log\\sigma\\Big(\\log\\frac{\\text{odds}*\\theta(y\_w\\mid
x)}{\\text{odds}*\\theta(y\_l\\mid x)}\\Big),\\quad
\\text{odds}*\\theta(y\\mid x)=\\frac{P*\\theta(y\\mid
x)}{1-P\_\\theta(y\\mid x)} $$

其中：$y\_w,y\_l$ 是 chosen / rejected；$\\mathcal{L}\_{\\text{SFT}}$ 是对
chosen 的负对数似然；$\\lambda$ 是惩罚权重；赔率比项**提高 chosen 相对 rejected 的赔率**。优势：省去
SFT 阶段与参考模型，显存最省。

## SimPO（Simple Preference Optimization）

用**长度归一化的平均对数概率**作为隐式奖励，直接与生成时的评分指标一致，并引入目标间隔 $\\gamma$：

$$
\\mathcal{L}*{\\text{SimPO}}=-\\mathbb{E}\\Big\[\\log\\sigma\\Big(\\frac{\\beta}{|y\_w|}\\log\\pi*\\theta(y\_w\\mid
x)-\\frac{\\beta}{|y\_l|}\\log\\pi\_\\theta(y\_l\\mid
x)-\\gamma\\Big)\\Big\] $$

其中：$|y|$ 是回答长度（token 数），除以长度即消除长度偏置；$\\gamma\>0$ 要求 chosen 与 rejected
的奖励差至少为 $\\gamma$；无需参考模型。在 AlpacaEval 2、Arena-Hard 上报告优于
DPO。$\\beta$ 常取 2–2.5（比 DPO 大得多）。

## 如何选择

``` mermaid
flowchart TD
    A["有什么数据？"] --> B{"成对偏好？"}
    B -- "否，只有好/坏标签" --> K["KTO"]
    B -- "是" --> C{"显存紧 / 想省 SFT 阶段？"}
    C -- "是" --> D["ORPO（单阶段）"]
    C -- "否" --> E{"回答长度偏置明显？"}
    E -- "是" --> S["SimPO"]
    E -- "否" --> P["DPO（首选基线）"]
```

图中：按数据形态、资源与长度偏置情况选择；**默认先用 DPO 做基线**。

## 实践要点

  - 各方法超参差异很大（$\\beta$、$\\gamma$、学习率），**不要直接套用 DPO 的值**；
  - 学习率仍然很小（$5\\times10^{-7}$ 级全参）；
  - 效果差异小于**数据质量**的影响：先优化偏好数据，见
    [偏好数据采集与标注](0979_LM_FT_PreferenceData.md)；
  - TRL 提供 `KTOTrainer`、`ORPOTrainer`、`CPOTrainer`（含 SimPO 选项），见 [TRL 与
    Axolotl](0989_LM_FT_TRL.md)；
  - 评估：AlpacaEval、Arena-Hard、MT-Bench，并回归通用能力。

## Reference

  - [KTO](https://arxiv.org/abs/2402.01306)
  - [ORPO](https://arxiv.org/abs/2403.07691)
  - [SimPO](https://arxiv.org/abs/2405.14734)
  - [IPO](https://arxiv.org/abs/2310.12036)
  - [A General Theoretical Paradigm to Understand Learning from Human
    Preferences](https://arxiv.org/abs/2310.12036)
