-----

| Title     | ML Tasks TimeSeries Generative LinearProbe             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:51:42Z`                                 |
| Updated @ | `2026-12-05T04:51:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1482) |

-----

# 表示评估 线性探测

表示学习的好坏不能只看预训练损失，需要在**下游任务**上检验。**线性探测（Linear
Probing）**是最常用的协议：**冻结预训练编码器**，只在其输出的表示上训练一个线性分类/回归头。如果线性头就能取得好结果，说明表示里已经**线性可分地**包含了任务信息，比较公平地反映编码器本身的质量。

## 协议

$$ z=f\_{\\theta^{\*}}(x)\\ \\ (\\text{冻结}),\\qquad \\hat
y=\\mathrm{softmax}(Wz+b),\\qquad \\min\_{W,b}\\
\\frac1n\\sum\_{i}\\ell\\bigl(y\_i,\\hat y\_i\\bigr)+\\lambda|W|^2 $$

其中：

  - $f\_{\\theta^{*}}$：预训练好的编码器，参数 $\\theta^{*}$ 在评估时**不更新**；$z$：表示向量
  - $W,b$：线性头参数；$\\lambda$：正则系数（岭/逻辑回归）
  - 回归任务用岭回归；分类用逻辑回归或线性 SVM

## 评估协议对比

| 协议     | 做法          | 衡量什么            |
| ------ | ----------- | --------------- |
| 线性探测   | 冻结编码器 + 线性头 | 表示的线性可分性        |
| kNN 评估 | 冻结 + 最近邻    | 表示的度量结构，无需训练    |
| 部分微调   | 解冻最后几层      | 表示的可适应性         |
| 全量微调   | 全部更新        | 初始化质量（与随机初始化对比） |
| 少标签评估  | 1%、10% 标签   | 标签效率            |

## 注意事项

1.  **划分要避免泄漏**：预训练与评估数据的时间切分一致；同一对象（受试者）不要同时出现在训练与测试，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
2.  与**随机初始化编码器 + 线性头**对比（随机特征基线）；表示必须明显优于它。
3.  报告多个任务与多个种子，见
    [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)；分类用
    [UCR UEA
    评估协议](1531_ML_Tasks_TimeSeries_Classification_UCRUEAProtocol.md)。
4.  线性探测偏爱"线性可分"的表示，可能低估对比学习之外方法的价值，故宜与部分微调并用。

## Reference

  - Alain & Bengio, *Understanding intermediate layers using linear
    classifier probes*, 2016
  - Yue et al., *TS2Vec: Towards Universal Representation of Time
    Series*, AAAI 2022
  - Kornblith, Shlens & Le, *Do Better ImageNet Models Transfer
    Better?*, CVPR 2019
