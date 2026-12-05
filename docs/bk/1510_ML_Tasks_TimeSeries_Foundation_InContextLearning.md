-----

| Title     | ML Tasks TimeSeries Foundation InContextLearning       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:58:28Z`                                 |
| Updated @ | `2026-12-05T04:58:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1510) |

-----

# 上下文学习与时序

**上下文学习（In-Context
Learning，ICL）**指模型**不更新参数**，仅靠输入里给出的示例或历史完成新任务。时序基础模型天然具备一种
ICL：**输入的历史窗口就是"上下文"**，模型据此推断序列的模式并外推。更进一步，可以在上下文里放入**相关的示例序列**（同类序列、同序列的更早周期、检索到的相似片段），让模型借鉴其模式——这与
[检索增强时序预测](1443_ML_Tasks_TimeSeries_Deep_RetrievalAugmented.md) 相通。

## 两种上下文

| 上下文                       | 内容              | 例子                                                                                                                                                           |
| ------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 目标序列自身历史                  | 待预测序列的回看窗口      | 所有零样本预测模型                                                                                                                                                    |
| 额外示例（in-context examples） | 其他相关序列的（历史，未来）对 | Chronos-2 的组内上下文、TabPFN 式的训练集上下文，见 [Chronos-2](0682_ML_Tasks_TimeSeries_Foundation_Chronos2.md)、[TabPFN-TS](1493_ML_Tasks_TimeSeries_Foundation_TabPFNTS.md) |

## 形式化

$$ \\hat y\_{t+1:t+H}=f\_\\theta\\Bigl(x\_{t-L+1:t},\\
\\underbrace{{(x^{(j)}*{\\text{hist}},\\
x^{(j)}*{\\text{fut}})}*{j=1}^{m}}*{\\text{in-context 示例}}\\Bigr) $$

其中：

  - $f\_\\theta$：参数固定的预训练模型；$x\_{t-L+1:t}$：目标序列的回看窗口（长度 $L$）
  - $m$：上下文中的示例对数目；每对包含一条相关序列的历史与其后续
  - 对 $m=0$ 退化为普通零样本；$m\>0$ 时模型可以利用示例学到"这一类序列历史如何映射到未来"

## 能力与限制

| 方面    | 说明                                                                                              |
| ----- | ----------------------------------------------------------------------------------------------- |
| 能力    | 无需微调即可适应新分布；对少样本和冷启动有帮助                                                                         |
| 依赖训练  | 模型必须在预训练中**见过这种多序列上下文格式**（如 Chronos-2 的 group attention），否则示例反而干扰                               |
| 上下文长度 | 示例越多，token 越多；受限于上下文窗口，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md) |
| 选择示例  | 示例的相关性比数量更重要，可用相似度检索挑选                                                                          |

## 实践建议

1.  优先使用**模型原生支持的上下文格式**，如协变量与多序列联合输入，见
    [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)。
2.  对比三种适配方式：**零样本、上下文示例、微调**，在小样本上 ICL 往往足够，数据足够时微调更稳，见
    [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)。
3.  文本化 LLM 上的 ICL 见
    [提示设计与数值文本化](1509_ML_Tasks_TimeSeries_Foundation_PromptDesign.md)。

## Reference

  - Brown et al., *Language Models are Few-Shot Learners*, NeurIPS 2020
  - Ansari et al., *Chronos-2: From Univariate to Universal
    Forecasting*, 2025
  - Hoo et al., *From Tables to Time Series: Repurposing TabPFN for
    Forecasting*, 2025
