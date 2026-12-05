-----

| Title     | ML Tasks TimeSeries Generative DPSynthetic             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:52:10Z`                                 |
| Updated @ | `2026-12-05T04:52:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1487) |

-----

# 差分隐私合成

时序数据（医疗监护、智能电表、手机传感器）往往涉及隐私，无法直接共享。**差分隐私（Differential
Privacy，DP）合成**训练一个生成模型，并**保证**其输出不会泄露任何单个个体的存在与否，再用合成数据代替真实数据共享与建模。它把"生成合成数据"升级为带**数学隐私保证**的流程，对应
[合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md) 的隐私版本。

## 差分隐私定义

随机算法 $\\mathcal{M}$ 满足 $(\\varepsilon,\\delta)$-差分隐私，若对任意相差一条记录的数据集
$D,D'$ 与任意输出集合 $S$：

$$ \\Pr\[\\mathcal{M}(D)\\in S\]\\ \\le\\
e^{\\varepsilon},\\Pr\[\\mathcal{M}(D')\\in S\]+\\delta $$

其中：

  - $\\varepsilon$：隐私预算，**越小越隐私**；常见取值 1 到 10
  - $\\delta$：失败概率，一般设为远小于 $1/n$ 的值
  - 相邻数据集指相差一个**个体**；时序里"个体"应当定义为**整条序列（一个人/一台设备）**，而不是单个时间点，否则保证被削弱

## 常用做法

| 方法            | 说明                    | 取舍            |
| ------------- | --------------------- | ------------- |
| DP-SGD 训练生成模型 | 对每个样本梯度裁剪并加噪，再更新参数    | 通用，需要大量数据抵消噪声 |
| PATE-GAN      | 多个教师投票 + 噪声，学生判别器     | 隐私计算清晰        |
| DP 统计量 + 合成   | 先 DP 地估计边缘/相关统计，再按其生成 | 稳定、信息有限       |

DP-SGD 的单步更新：

$$ \\tilde
g=\\frac1B\\Bigl(\\sum\_{i=1}^{B}\\mathrm{clip}(g\_i,C)+\\mathcal{N}(0,\\sigma^2C^2I)\\Bigr),\\qquad
\\mathrm{clip}(g,C)=g\\cdot\\min\\Bigl(1,\\tfrac{C}{|g|}\\Bigr) $$

其中：

  - $g\_i$：第 $i$ 个样本的梯度；$C$：裁剪范数（限制单样本影响）；$\\sigma$：噪声倍数（越大越隐私）
  - $B$：批大小；累计的 $(\\varepsilon,\\delta)$ 由训练步数、采样率与 $\\sigma$
    通过会计方法（RDP/moments accountant）计算

## 评估与风险

1.  **隐私—效用权衡**：$\\varepsilon$ 越小，合成数据的预测效用越低，用
    [TSTR](1488_ML_Tasks_TimeSeries_Generative_TSTR.md) 衡量。
2.  时序有**强自相关与唯一的轨迹形态**，非 DP 的生成模型容易**记忆**训练序列，可以做成员推断来检验，见
    [联邦学习与时序](1616_ML_Tasks_TimeSeries_Engineering_Federated.md)、[差分隐私与时序](1617_ML_Tasks_TimeSeries_Engineering_DPTimeSeries.md)。
3.  数据合规的整体要求见
    [数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_Compliance.md)。

## Reference

  - Dwork & Roth, *The Algorithmic Foundations of Differential Privacy*,
    2014
  - Abadi et al., *Deep Learning with Differential Privacy*, CCS 2016
  - Yoon, Jordon & van der Schaar, *PATE-GAN: Generating Synthetic Data
    with Differential Privacy Guarantees*, ICLR 2019
