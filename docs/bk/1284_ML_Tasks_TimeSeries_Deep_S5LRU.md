-----

| Title     | ML Tasks TimeSeries Deep S5LRU                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:54:06Z`                                 |
| Updated @ | `2026-12-04T03:50:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1284) |

-----

# S5 与 LRU

**S4** 展示了状态空间模型（SSM）能高效建模超长依赖，但它的结构化参数化（HiPPO、NPLR、Cauchy
核）复杂，实现不易。随后出现了一批**简化 SSM** 的工作：**S5**（Smith
et al., ICLR 2023）把多个单输入单输出的 SSM 换成**一个多输入多输出（MIMO）**的
SSM，并用**并行扫描**计算；**LRU**（Orvieto et al., ICML
2023）则表明，只要对**线性 RNN** 做**对角化、复数、稳定指数参数化与归一化**，就能达到 S4 的性能。它们是
Mamba 之前的重要过渡，见
[S4](0642_ML_Tasks_TimeSeries_Deep_S4.md)、[Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)。

> **延伸阅读**：LRU 的五个设计步骤与稳定参数化，见 [LRU
> 线性循环单元](1348_ML_Tasks_TimeSeries_Deep_LRU.md)。

## 线性状态空间回顾

连续时间 SSM：

$$ \\dot{\\mathbf x}(t)=A\\mathbf x(t)+B\\mathbf u(t),\\qquad \\mathbf
y(t)=C\\mathbf x(t)+D\\mathbf u(t) $$

离散化（步长 $\\Delta$，零阶保持）得到线性递归：

$$ \\mathbf x\_k=\\bar A\\mathbf x\_{k-1}+\\bar B\\mathbf u\_k,\\qquad
\\mathbf y\_k=C\\mathbf x\_k+D\\mathbf u\_k,\\qquad \\bar A=e^{\\Delta
A},\\ \\ \\bar B=A^{-1}\\bigl(\\bar A-I\\bigr)B $$

其中：

  - $\\mathbf u\_k$：输入；$\\mathbf x\_k$：状态（维度 $N$）；$\\mathbf y\_k$：输出；
  - $A,B,C,D$：系统矩阵；$\\bar A,\\bar B$：离散化后的矩阵；$\\Delta$：时间步长（可学习）；
  - 线性递归可写成**卷积形式**（并行训练）：$\\mathbf y=\\bar{\\mathbf K}\*\\mathbf
    u$，$\\bar K\_k=C\\bar A^{k}\\bar B$；也可用**递归形式**（推理 $O(1)$ 每步）；
  - 线性递归**可并行扫描**（关联运算），见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)。

## S5

| 与 S4 的区别 | S4                            | S5                                                  |
| -------- | ----------------------------- | --------------------------------------------------- |
| 结构       | $H$ 个独立的 **SISO** SSM（每个通道一个） | **一个 MIMO SSM**，所有通道共享状态                            |
| 状态矩阵     | NPLR（正规 + 低秩）                 | **对角化**（复对角），HiPPO 初始化经对角化                          |
| 计算       | FFT 卷积（需要计算核）                 | **并行扫描**（parallel scan），$O(L,N)$ 时间 $O(\\log L)$ 深度 |
| 实现复杂度    | 高                             | **低**（核心几十行）                                        |
| 不规则采样    | 不便                            | **容易**：$\\Delta$ 可随时间步变化                            |
| 性能       | LRA 基准 SOTA                   | 相当或略更好，且更简洁                                         |

对角化 $A=V\\Lambda V^{-1}$ 后状态各分量独立演化，**$\\bar A=e^{\\Delta\\Lambda}$
是对角阵**，只需逐元素运算；并行扫描利用关联性（把递归 $\\mathbf x\_k=a\_k\\mathbf
x\_{k-1}+b\_k$ 写成对 $(a,b)$ 的结合运算）把 $L$ 步串行变成 $O(\\log L)$ 层并行。

**对时间序列的意义**：$\\Delta$ 可随采样间隔取值，直接处理**不规则采样**，见
[缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

## LRU

LRU（Linear Recurrent Unit）从最简单的**线性 RNN**出发，一步步加入使其可训练的设计：

| 设计                  | 作用                                                                                            |
| ------------------- | --------------------------------------------------------------------------------------------- |
| **线性递归**（去掉非线性）     | 允许并行扫描，非线性放在层间（MLP/GLU）                                                                       |
| **对角化**             | 递归矩阵为对角，$O(N)$                                                                                |
| **复数特征值**           | 能表示振荡/周期模式                                                                                    |
| **稳定指数参数化**         | $\\lambda=\\exp\\bigl(-\\exp(\\nu)+i\\theta\\bigr)$，保证 $\\lvert\\lambda\\rvert\<1$（稳定）        |
| **环状初始化**           | 特征值初始化在单位圆内的环带 $\\lvert\\lambda\\rvert\\in\[r\_{\\min},r\_{\\max}\]$，$r\_{\\max}$ 接近 1 以保留长记忆 |
| **输入归一化** $\\gamma$ | 用 $\\gamma=\\sqrt{1-\\lvert\\lambda\\rvert^2}$ 缩放输入，控制状态方差，稳定训练                               |

递归形式：

$$ \\mathbf x\_k=\\Lambda\\mathbf x\_{k-1}+\\Gamma B,\\mathbf
u\_k,\\qquad
\\lambda\_j=\\exp\\bigl(-e^{\\nu\_j}+i\\theta\_j\\bigr),\\qquad
\\gamma\_j=\\sqrt{1-\\lvert\\lambda\_j\\rvert^{2}} $$

其中：

  - $\\Lambda=\\text{diag}(\\lambda\_j)$：对角递归矩阵，特征值为复数；
  - $\\nu\_j$：控制衰减率（模长）的参数；$\\theta\_j$：控制振荡频率（相位）；
  - $\\lvert\\lambda\_j\\rvert=\\exp(-e^{\\nu\_j})\<1$ 恒成立，保证递归稳定；越接近 1
    记忆越长；
  - $\\Gamma=\\text{diag}(\\gamma\_j)$：归一化因子，使 $\\mathbf x\_k$ 的方差不随
    $\\lvert\\lambda\\rvert\\to1$ 爆炸。

结论：**不需要 HiPPO 等复杂初始化，只要线性 + 对角 + 复数 + 稳定参数化 + 归一化就能匹配 S4**，也说明了 SSM
的本质是**带良好初始化的线性 RNN**。

## 与 Mamba 的关系

``` mermaid
flowchart LR
    S4["S4 结构化 SISO 卷积"] --> S5["S5 MIMO 对角 并行扫描"]
    S4 --> LRU["LRU 线性 RNN 对角 复数"]
    S5 --> MAMBA["Mamba 选择性 输入依赖参数"]
    LRU --> MAMBA
```

图中：从 S4 出发简化出 S5 与 LRU，二者再发展为 Mamba（参数随输入变化）。结论：S5/LRU 简化了 SSM；Mamba
通过**输入依赖的 $\\Delta,B,C$**（选择性）进一步提高表达力，代价是失去卷积形式、依赖硬件感知扫描。

| 模型        | $A$         | 输入依赖       | 计算       |
| --------- | ----------- | ---------- | -------- |
| S4        | NPLR        | 否（LTI）     | FFT 卷积   |
| S5        | 对角，MIMO     | 否          | 并行扫描     |
| LRU       | 对角（复），稳定参数化 | 否          | 并行扫描     |
| **Mamba** | 对角          | **是**（选择性） | 硬件感知并行扫描 |

## 在时间序列中的应用

| 应用        | 说明                                                                           |
| --------- | ---------------------------------------------------------------------------- |
| 超长序列预测/分类 | 万级长度，Transformer 不可行（Long Range Arena）                                       |
| 不规则采样     | S5 的 $\\Delta$ 随时间间隔变化                                                       |
| 流式/边缘     | 递归推理常数状态，见 [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md) |
| 作为预测骨架    | 与 patch 化结合（如 TimeMachine、S-Mamba 等）                                         |
| 基础模型      | Mamba 类骨架的时序预训练                                                              |

详细对比见 [SSM 与 Transformer
的取舍](1285_ML_Tasks_TimeSeries_Deep_SSMvsTransformer.md)。

## 代码

``` python
import torch, torch.nn as nn

class LRU(nn.Module):
    def __init__(self, d_in, d_state, r_min=0.9, r_max=0.999):
        super().__init__()
        u1, u2 = torch.rand(d_state), torch.rand(d_state)
        self.nu = nn.Parameter(torch.log(-0.5 * torch.log(u1 * (r_max**2 - r_min**2) + r_min**2)))
        self.theta = nn.Parameter(2 * torch.pi * u2)
        self.B = nn.Linear(d_in, d_state, bias=False)            # 复数可用实虚两部分
        self.C = nn.Linear(d_state, d_in, bias=False)
    def forward(self, u):                                         # u: (B, L, d_in)
        lam = torch.exp(-torch.exp(self.nu) + 1j * self.theta)    # |lam|<1
        gam = torch.sqrt(1 - lam.abs() ** 2)
        bu = (self.B(u).to(torch.cfloat) * gam)                   # 输入归一化
        x, outs = torch.zeros_like(bu[:, 0]), []
        for k in range(u.size(1)):                                # 教学用串行扫描；实际用并行扫描
            x = lam * x + bu[:, k]
            outs.append(x)
        return self.C(torch.stack(outs, 1).real)
```

## 实务建议

1.  大多数业务预测不需要 SSM；**长依赖/超长序列/流式**时才考虑；
2.  实现优先使用现成库（`mamba-ssm`、`s5-pytorch`、`flax` 参考实现）；
3.  对齐同等参数预算比较，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
4.  输入归一化与 RevIN 仍然重要，见 [归一化
    RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。

## Reference

  - [Smith, Warrington, Linderman, Simplified State Space Layers for
    Sequence Modeling (S5, ICLR 2023,
    arXiv 2208.04933)](https://arxiv.org/abs/2208.04933)
  - [Orvieto et al., Resurrecting Recurrent Neural Networks for Long
    Sequences (LRU, ICML 2023,
    arXiv 2303.06349)](https://arxiv.org/abs/2303.06349)
  - [Gu, Goel, Ré, Efficiently Modeling Long Sequences with Structured
    State Spaces (S4, ICLR 2022,
    arXiv 2111.00396)](https://arxiv.org/abs/2111.00396)
  - [Gu & Dao, Mamba (2023,
    arXiv 2312.00752)](https://arxiv.org/abs/2312.00752)
