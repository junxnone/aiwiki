-----

| Title     | ML Tasks TimeSeries Classification CAM                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:08:44Z`                                 |
| Updated @ | `2026-12-05T05:08:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1543) |

-----

# CAM 与关键子序列

**类激活图（Class Activation Map，CAM）**指出"网络依据输入的哪些位置做出某类判断"。对**全局平均池化（GAP）+
线性分类头**的 1D 卷积网络（如 FCN、ResNet），CAM
可以直接算出：每个**时间位置**对某一类得分的贡献。它是时序分类里最常用、最便宜的可解释手段，能定位**关键子序列**，例如心电里决定"异常"的那一段。

## 公式

设最后一个卷积层输出特征 $A\_k(t)$（通道 $k$、时间 $t$），GAP 后接权重 $w^c\_k$ 的线性层得到类别 $c$
的得分：

$$ S^c=\\sum\_{k}w^c\_k\\cdot\\frac1T\\sum\_{t}A\_k(t),\\qquad
\\mathrm{CAM}^c(t)=\\sum\_{k}w^c\_k,A\_k(t) $$

其中：

  - $A\_k(t)$：第 $k$ 个特征通道在时间位置 $t$ 的激活；$T$：特征序列长度；$w^c\_k$：通道 $k$ 对类别
    $c$ 的分类权重
  - $S^c=\\tfrac1T\\sum\_t\\mathrm{CAM}^c(t)$：CAM 沿时间平均即类别得分，因此 CAM
    在每个位置显示它对该类得分的**贡献**
  - 把 $\\mathrm{CAM}^c(t)$ 上采样回原始序列长度并叠加在原曲线上，高值区间即关键子序列

## 方法对比

| 方法          | 适用             | 特点                                                                                      |
| ----------- | -------------- | --------------------------------------------------------------------------------------- |
| CAM         | GAP + 线性头的 CNN | 简单、无需反传；结构受限                                                                            |
| Grad-CAM    | 任意 CNN         | 用梯度加权通道，适用更广                                                                            |
| 积分梯度 / SHAP | 任意模型           | 更严格的归因，成本高，见 [SHAP 分类解释](1544_ML_Tasks_TimeSeries_Classification_SHAPClassification.md) |
| Shapelet    | 可解释模型          | 直接给出形状，见 [Shapelet 学习](1538_ML_Tasks_TimeSeries_Classification_ShapeletLearning.md)     |
| 注意力权重       | Transformer    | 不一定忠实，见 [注意力解释的局限](1571_ML_Tasks_TimeSeries_Causal_AttentionExplanation.md)             |

Grad-CAM 的通道权重：

$$ \\alpha^c\_k=\\frac1T\\sum\_{t}\\frac{\\partial S^c}{\\partial
A\_k(t)},\\qquad
\\text{Grad-CAM}^c(t)=\\mathrm{ReLU}\\Bigl(\\sum\_k\\alpha^c\_kA\_k(t)\\Bigr)
$$

其中：

  - $\\alpha^c\_k$：类别得分对通道 $k$ 激活的平均梯度，表示该通道对类别 $c$ 的重要性
  - $\\mathrm{ReLU}$：只保留对类别有**正向**贡献的位置

## 注意与实践

1.  **平滑性**：CAM 分辨率受卷积下采样限制，位置较粗；用于定位"哪一段"，不要期待点级精度。
2.  **忠实性验证**：对 CAM 高分区间做**遮挡/替换**，看分类置信度是否显著下降（删除测试），见
    [变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)。
3.  多变量时 CAM 只在时间轴给出重要性，**变量重要性**需要额外手段，如对通道做 SHAP。
4.  医疗场景要让专家核对关键子序列是否与临床知识一致，见
    [医疗信号基础模型](1504_ML_Tasks_TimeSeries_Foundation_MedicalFM.md)；也可生成反事实，见
    [反事实解释](1545_ML_Tasks_TimeSeries_Classification_Counterfactual.md)。
5.  基础网络见 [InceptionTime 与 ResNet
    分类](1535_ML_Tasks_TimeSeries_Classification_InceptionResNet.md)。

## Reference

  - Zhou et al., *Learning Deep Features for Discriminative Localization
    (CAM)*, CVPR 2016
  - Selvaraju et al., *Grad-CAM: Visual Explanations from Deep Networks
    via Gradient-based Localization*, ICCV 2017
  - Wang, Yan & Oates, *Time Series Classification from Scratch with
    Deep Neural Networks*, IJCNN 2017
