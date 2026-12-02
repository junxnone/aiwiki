-----

| Title     | LM Train Chinchilla                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:06Z`                                |
| Updated @ | `2026-12-02T13:22:07Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/932) |

-----

# Chinchilla 最优配比

**Chinchilla**（DeepMind，2022）论文《Training Compute-Optimal Large Language
Models》指出：在固定训练算力下，**参数量与训练 token 数应当同比例放大**，最优约为**每个参数配 20 个
token**。它纠正了此前"只放大模型"的做法，直接影响了 LLaMA、Mistral 等后续模型。属于 [LM
RoadMap](0858_LM_RoadMap.md)，总框架见 [Scaling Law
与算力预算](0931_LM_Train_ScalingLaw.md)。

## 核心结论

对于算力预算 $C\\approx 6ND$：

$$ N\_{\\text{opt}}(C)=G,\\Big(\\frac{C}{6}\\Big)^{a},\\qquad
D\_{\\text{opt}}(C)=G^{-1}\\Big(\\frac{C}{6}\\Big)^{b},\\qquad a\\approx
b\\approx0.5 $$

其中：$N\_{\\text{opt}}$ 是最优参数量；$D\_{\\text{opt}}$ 是最优训练 token 数；$G$
是由拟合常数决定的系数；$a,b\\approx0.5$ 说明**算力翻 4 倍时，模型和数据各翻 2
倍**。经验比例 $D\_{\\text{opt}}/N\_{\\text{opt}}\\approx20$。

三种拟合方法（论文中）：

1.  **固定模型大小，改变训练 token 数**，取损失包络线；
2.  **IsoFLOP 曲线**：固定算力，扫描不同 $N$，找最小损失；
3.  **参数化损失拟合** $L(N,D)=E+A/N^\\alpha+B/D^\\beta$，对全部实验做回归。

三种方法给出一致结论。

## 与 GPT-3 / Gopher 的对比

| 模型             | 参数      | 训练 token | $D/N$    | 说明                |
| -------------- | ------- | -------- | -------- | ----------------- |
| GPT-3          | 175B    | 300B     | 1.7      | 远低于最优（"训练不足"）     |
| Gopher         | 280B    | 300B     | 1.1      | 同上                |
| **Chinchilla** | **70B** | **1.4T** | **20**   | 同算力，下游平均好于 Gopher |
| LLaMA-1-65B    | 65B     | 1.4T     | 21.5     | 沿用 Chinchilla 配比  |
| LLaMA-2-70B    | 70B     | 2T       | 29       | 略过训练              |
| LLaMA-3-8B     | 8B      | 15T      | **1875** | 大幅过训练，为降低推理成本     |
| Qwen2.5-7B     | 7B      | 18T      | 约 2570   | 同上                |

表中五列：模型、参数、训练 token、$D/N$、说明。

## 速查表（最优配比）

| 算力预算 $C$（FLOPs） | 最优参数 $N$ | 最优 token $D$ |
| --------------- | -------- | ------------ |
| $10^{20}$       | 约 0.9B   | 约 18B        |
| $10^{21}$       | 约 2.9B   | 约 58B        |
| $10^{22}$       | 约 9B     | 约 180B       |
| $10^{23}$       | 约 29B    | 约 580B       |
| $10^{24}$       | 约 91B    | 约 1.8T       |
| $10^{25}$       | 约 290B   | 约 5.8T       |

表中三列：算力、最优参数、最优 token；由 $N=\\sqrt{C/120}$、$D=20N$ 计算的约值。

``` python
import math
def chinchilla(C):                                  # C：训练 FLOPs
    N = math.sqrt(C / 120); D = 20 * N
    return N, D
for c in [1e21, 1e23, 1e25]:
    N, D = chinchilla(c); print(f"C={c:.0e}  N={N/1e9:.1f}B  D={D/1e12:.2f}T")
```

## Chinchilla 之后的修正

1.  **推理成本**：最优配比只最小化**训练**算力，部署后推理总量巨大时，应选更小模型训练更久，见 [Epoch
    与过训练](0934_LM_Train_Overtraining.md)；
2.  **数据质量**：高质量数据让同样 token 数获得更低损失，最优 $D/N$ 会变；
3.  **数据受限**：当 $D\_{\\text{opt}}$ 超出可用高质量数据时，需要重复数据（多 epoch）或合成数据，见
    [合成数据](0923_LM_Train_SyntheticData.md)；
4.  **后续分析**：Besiroglu 等复盘指出原论文参数化拟合有数值偏差，修正后常数略变，但 $D/N\\approx20$
    量级依旧；
5.  **MoE 与不同架构**有不同的最优曲线；
6.  **损失函数外推 ≠ 下游能力**，需要实际评测。

## 如何在自己项目中使用

  - 预算有限时：估算 $N=\\sqrt{C/120}$ 作为起点，再依据**推理需求**向更小的 $N$、更大的 $D$ 偏移；
  - 数据不足时：先扩充数据质量与数量，而不是堆参数；
  - 小团队训练 1B–3B 模型：目标 token 数建议 **≥ 20–100× 参数**（如 1B 模型训练 100B–1T
    token），因为小模型过训练的收益更大；
  - 评估：监控训练损失是否按预测曲线下降，偏离说明数据 / 超参 / bug 问题，见
    [损失曲线解读](0947_LM_Train_LossCurve.md)。

## 一个小例子

团队有 256 张 A100（每张峰值 312 TFLOPS，MFU 40%）、训练 30 天：

$$ C=256\\times3.12\\times10^{14}\\times0.4\\times
30\\times86400\\approx 8.3\\times10^{22} $$

其中：$3.12\\times10^{14}$ 是单卡 BF16 峰值；$0.4$ 是 MFU；$30\\times86400$ 是训练秒数。则
Chinchilla 最优 $N\\approx\\sqrt{8.3\\times10^{22}/120}\\approx
2.6\\times10^{10}$（约 26B），$D\\approx 5.2\\times10^{11}$（520B
token）。若主要用于推理部署，改选 **8B 模型训练约 1.7T
token**（$6ND=8.3\\times10^{22}$）更合理。

## Reference

  - [Training Compute-Optimal Large Language
    Models](https://arxiv.org/abs/2203.15556)
  - [Chinchilla Scaling: A replication
    attempt](https://arxiv.org/abs/2404.10102)
  - [LLaMA](https://arxiv.org/abs/2302.13971) / [The Llama 3 Herd of
    Models](https://arxiv.org/abs/2407.21783)
  - [Beyond Chinchilla-Optimal](https://arxiv.org/abs/2401.00448)
