-----

| Title     | ML Tasks TimeSeries Causal AttentionExplanation        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:17:04Z`                                 |
| Updated @ | `2026-12-05T05:17:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1571) |

-----

# 注意力解释的局限

Transformer
的**注意力权重**常被直观地当作"模型关注了哪里"的解释，热力图也很好看。但研究表明：**注意力不一定忠实反映预测的原因**。在时序里这一点尤其值得警惕——大量论文用注意力图"证明"模型捕捉到了周期或关键事件，而这些结论**未必成立**。

## 为什么注意力不等于解释

| 问题       | 说明                                 |
| -------- | ---------------------------------- |
| 与梯度归因不一致 | 注意力权重与特征重要性（梯度/扰动）相关性常较弱           |
| 可构造反例    | 可以训练出**注意力分布完全不同但预测相同**的模型（对抗注意力）  |
| 多头与多层    | 单个头/层的权重只是信息混合的一部分；残差连接、FFN 也在传递信息 |
| 值向量范数    | 权重大但 value 向量范数小，实际贡献也小            |
| 位置主导     | 许多时序模型的注意力主要由**位置/相对距离**决定，而非内容    |

注意力输出 $o\_i=\\sum\_j\\alpha\_{ij}v\_j$，对输出的实际贡献应同时考虑权重与值向量：

$$ o\_i=\\sum\_{j}\\alpha\_{ij},v\_j,\\qquad
\\text{贡献}*{ij}=\\alpha*{ij},|v\_j|\\ \\ \\ \\text{(而不是仅
}\\alpha\_{ij}\\text{)} $$

其中：

  - $\\alpha\_{ij}$：位置 $i$ 对位置 $j$ 的注意力权重（softmax 后和为 1）；$v\_j$：位置 $j$
    的值向量
  - 只看 $\\alpha\_{ij}$ 忽略了
    $|v\_j|$；"注意力滚动（rollout）/流"方法把多层的混合效应也累乘起来，但仍是近似

## 更可靠的做法

| 方法       | 说明                                                                                                                                           |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 梯度类归因    | 积分梯度、Grad×Input，见 [特征归因 IG 与 SHAP 时序](1570_ML_Tasks_TimeSeries_Causal_FeatureAttribution.md)                                                 |
| 扰动/遮挡    | 删除或替换位置，度量预测变化（直接检验因果于模型）                                                                                                                    |
| 注意力 × 梯度 | 把注意力与其对输出的梯度相乘（如 Transformer Explainability）                                                                                                 |
| 内在可解释结构  | 如 TFT 的变量选择网络，见 [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)；分解模型，见 [分解式可解释预测](1572_ML_Tasks_TimeSeries_Causal_DecompositionInterpretable.md) |

## 在时序模型里的实践

1.  注意力图可以作为**诊断工具**（如发现模型只盯最近点或只看位置），但不要当作**证据**宣称"模型学到了周期"。
2.  若要声明模型利用了某因素，请做**删除/扰动实验**或**对照模型（去掉该因素）**，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。
3.  注意力图的"周期条纹"可能只是**位置编码**的产物，见 [RoPE
    与相对位置编码](1469_ML_Tasks_TimeSeries_Deep_RoPE.md)。
4.  在 [CATS](1465_ML_Tasks_TimeSeries_Deep_CATS.md)
    一类研究中，去掉自注意力后精度几乎不变，进一步说明**注意力的作用被高估**，见
    [Transformer
    预测的失败案例](1471_ML_Tasks_TimeSeries_Deep_TransformerFailure.md)。

## Reference

  - Jain & Wallace, *Attention is not Explanation*, NAACL 2019
  - Wiegreffe & Pinter, *Attention is not not Explanation*, EMNLP 2019
  - Abnar & Zuidema, *Quantifying Attention Flow in Transformers*, ACL
    2020
  - Kobayashi et al., *Attention is Not Only a Weight: Analyzing
    Transformers with Vector Norms*, EMNLP 2020
