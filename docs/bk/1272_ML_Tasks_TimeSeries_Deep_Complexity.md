-----

| Title     | ML Tasks TimeSeries Deep Complexity                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:48:07Z`                                 |
| Updated @ | `2026-12-03T03:48:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1272) |

-----

# 复杂度对比 RNN CNN 注意力 SSM

时序深度模型的四大骨架——**RNN、CNN（TCN）、自注意力（Transformer）、状态空间模型（SSM）**——在**训练并行性、推理成本、长依赖能力、显存**上各有取舍。选骨架之前，应当先看清序列长度
$L$、批量、部署环境对这些量的约束。Transformer 基础见
[Transformer](0229_ML_Transformer.md)、[注意力机制](0210_ML_Attention.md)，RNN
见 [循环神经网络](0618_ML_Op_Recurrent.md)。

## 复杂度总表

设序列长度 $L$、隐藏维度 $d$、卷积核大小 $k$。

| 骨架                   | 训练时间/层                                | 顺序操作数（并行度）                | 推理每步                  | 推理状态/内存         | 有效依赖长度          |
| -------------------- | ------------------------------------- | ------------------------- | --------------------- | --------------- | --------------- |
| **RNN/LSTM/GRU**     | $O(L,d^2)$                            | $O(L)$（**不可并行**）          | $O(d^2)$              | $O(d)$ 隐状态      | 理论无限，实际受梯度限制    |
| **CNN / TCN（膨胀）**    | $O(k,L,d^2)$                          | $O(1)$                    | $O(k,d^2)$（需缓存 $R$ 步） | $O(R,d)$        | 感受野 $R$，随层数指数增长 |
| **自注意力 Transformer** | $O(L^2 d)$                            | $O(1)$                    | $O(L,d)$（KV 缓存）       | $O(L,d)$（KV 缓存） | 全局，$O(1)$ 路径长度  |
| **线性/稀疏注意力**         | $O(L,d)$ 至 $O(L\\log L,d)$            | $O(1)$                    | 视设计                   | 视设计             | 近似全局            |
| **SSM（S4/Mamba）**    | $O(L,d\\log L)$（卷积形式）或 $O(L,d,N)$（扫描） | 训练 $O(1)\\sim O(\\log L)$ | **$O(d,N)$ 常数**       | **$O(d,N)$ 常数** | 理论无限，靠状态记忆      |
| **MLP/线性（DLinear）**  | $O(L,H)$                              | $O(1)$                    | $O(L,H)$              | 窗口              | 窗口长度 $L$        |

其中 $N$ 为 SSM 状态维度，$H$ 为预测步长，$R$ 为 CNN 感受野。**自注意力的 $O(L^2)$** 是长序列的瓶颈，所以有
patch 化（缩短 $L$）、稀疏注意力（Informer）、线性注意力等变体，见 [Token 化 点 token patch token
变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md)。

``` mermaid
flowchart TD
    Q["我的序列有多长 部署在哪"] --> S{"长度 L"}
    S -- "短 小于 512" --> A["Transformer 或 MLP 均可"]
    S -- "中 512 至 数千" --> B["patch 化 Transformer 或 TCN"]
    S -- "很长 上万 流式" --> C["SSM Mamba 或 RNN 递归推理"]
    A --> D{"部署约束"}
    B --> D
    C --> D
    D -- "边缘端 低显存" --> E["线性 或 SSM 或 小型 CNN"]
    D -- "云端 吞吐优先" --> F["Transformer 并行训练"]
```

图中：按序列长度与部署约束的两级决策。结论：**短序列 Transformer/MLP 都行；超长或流式用
SSM/RNN；边缘端偏向线性、CNN、SSM。**

## 关键差异解读

### 并行性

  - **RNN** 必须按时间顺序计算，训练无法沿时间并行，GPU 利用率低；
  - **CNN、Transformer、MLP** 可整序列并行；
  - **SSM** 的关键贡献是**训练用卷积/并行扫描，推理用递归**，同时拥有并行训练与恒定推理成本，见
    [S4](0642_ML_Tasks_TimeSeries_Deep_S4.md)、[Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)。

### 推理

  - 递归型（RNN、SSM）：状态大小固定，**每步成本与历史长度无关**，适合在线与流式，见
    [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)；
  - Transformer：KV 缓存随长度增长，或每次重算整个窗口；
  - CNN：只需缓存最近 $R$ 个输入。

### 显存

Transformer 的注意力矩阵显存 $O(L^2)$，训练时是瓶颈；FlashAttention 可把显存降到 $O(L)$（计算仍
$O(L^2)$）。

### 长依赖

| 骨架          | 机制               | 备注                                                                    |
| ----------- | ---------------- | --------------------------------------------------------------------- |
| RNN         | 门控传递             | 梯度消失，长依赖难                                                             |
| CNN         | 膨胀卷积扩大感受野        | 感受野固定上限，见 [因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md) |
| Transformer | 注意力任意两点直接相连      | 路径长度 $O(1)$，但点 token 易受噪声                                             |
| SSM         | HiPPO 初始化的状态记忆历史 | 对超长依赖有效                                                               |

## 时序场景下的实际表现

  - **LTSF 基准**上，**线性模型与 patch 化 Transformer** 往往是最强或接近最强，说明复杂骨架不一定必要，见
    [MLP 与 Transformer
    之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)、[DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)；
  - 超长序列（高频传感器、音频）受益于 SSM/CNN；
  - 在小数据集上，参数多的 Transformer 易过拟合，见
    [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)；
  - SSM 与 Transformer 的取舍详见 [SSM 与 Transformer
    的取舍](1285_ML_Tasks_TimeSeries_Deep_SSMvsTransformer.md)。

## 估算工具

``` python
# 粗略估算每次前向的 FLOPs 与参数量（需安装 fvcore 或 thop）
import torch
from thop import profile

x = torch.randn(1, 96, 7)
flops, params = profile(model, inputs=(x,))
print(f"FLOPs {flops/1e6:.1f}M  Params {params/1e6:.2f}M")

# 推理延迟：预热后多次平均
import time
model.eval()
with torch.no_grad():
    for _ in range(10): model(x)
    t0 = time.time()
    for _ in range(100): model(x)
print("ms/forward:", (time.time() - t0) * 10)
```

## 选型建议

1.  **先用线性/MLP/小 CNN 基线**，复杂度低、速度快，常已够用；
2.  序列 $L\\le$ 数百且有多变量关系：**patch 化 Transformer**；
3.  超长序列、流式、在线：**SSM / RNN**；
4.  边缘端：线性、TCN、量化后的小模型，见 [OpenVINO
    部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)、[边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)；
5.  以**吞吐 + 精度 + 延迟**共同评估，而不是只看精度，见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)；
6.  公平比较时对齐参数量与训练预算，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。

## Reference

  - [Vaswani et al., Attention Is All You Need (NeurIPS 2017,
    arXiv 1706.03762)](https://arxiv.org/abs/1706.03762)
  - [Gu, Goel, Ré, Efficiently Modeling Long Sequences with Structured
    State Spaces (ICLR 2022,
    arXiv 2111.00396)](https://arxiv.org/abs/2111.00396)
  - [Gu & Dao, Mamba: Linear-Time Sequence Modeling with Selective State
    Spaces (2023, arXiv 2312.00752)](https://arxiv.org/abs/2312.00752)
  - [Bai, Kolter, Koltun, An Empirical Evaluation of Generic
    Convolutional and Recurrent Networks (2018,
    arXiv 1803.01271)](https://arxiv.org/abs/1803.01271)
