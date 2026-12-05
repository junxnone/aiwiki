-----

| Title     | ML Tasks TimeSeries Deep Mamba2SSD                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:49:12Z`                                 |
| Updated @ | `2026-12-05T04:49:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1472) |

-----

# Mamba-2 与 SSD

**Mamba-2** 的核心是**状态空间对偶（State Space
Duality，SSD）**：证明一类**结构化状态空间模型（SSM）**与**带结构掩码的线性注意力**在数学上等价，因此同一计算既可以写成**循环形式**（推理
$O(1)$ 每步），又可以写成**矩阵/块形式**（训练时用矩阵乘法并行，充分利用 GPU）。它让 SSM 既保留线性复杂度，又比
Mamba-1 训练更快，并能使用更大的状态维度。

## 对偶关系

SSM 的循环形式与展开成矩阵的形式：

$$ h\_t=a\_t,h\_{t-1}+B\_t,x\_t,\\quad y\_t=C\_t^{\\top}h\_t \\ \\
\\Longleftrightarrow\\   
y=\\bigl(L\\odot (C B^{\\top})\\bigr),x,\\quad
L\_{ij}=\\prod\_{k=j+1}^{i}a\_k\\ (i\\ge j) $$

其中：

  - $h\_t$：隐状态；$a\_t\\in(0,1)$：**标量**衰减（Mamba-2 将 $A$
    限制为标量乘单位阵，这是对偶成立的关键）；$B\_t,C\_t$：输入相关的投影
  - $L$：下三角的**半可分（semiseparable）掩码**，$L\_{ij}$ 是从 $j$ 到 $i$
    的累计衰减，相当于线性注意力里的"带衰减的因果掩码"
  - 右式正是**掩码线性注意力**：$C B^{\\top}$ 对应 $QK^{\\top}$，$x$ 对应 $V$

## 与 Mamba-1 对比

| 项目      | Mamba-1     | Mamba-2             |
| ------- | ----------- | ------------------- |
| $A$ 的结构 | 对角矩阵        | 标量 × 单位阵            |
| 训练算法    | 选择性扫描（定制内核） | 分块矩阵乘（SSD）          |
| 状态维度    | 较小（如 16）    | 可更大（64 到 256）       |
| 速度      | 基准          | 训练约 2 到 8 倍加速（论文报告） |
| 多头结构    | 无           | 类似多头注意力，更易张量并行      |

## 在时序里的意义

  - 为长序列、高频信号提供**线性复杂度**的骨干；基础模型与
    [Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)、[S-Mamba](0644_ML_Tasks_TimeSeries_Deep_SMamba.md)
    系列可以更换为 SSD 层。
  - 与 [混合 SSM 与注意力](1475_ML_Tasks_TimeSeries_Deep_HybridSSMAttention.md)
    结合，是当前大模型的趋势。
  - 对时序最关键的仍是 **patch 化、归一化与回看窗口**，见 [SSM 与 Transformer
    的取舍](1285_ML_Tasks_TimeSeries_Deep_SSMvsTransformer.md)。

## Reference

  - Dao & Gu, *Transformers are SSMs: Generalized Models and Efficient
    Algorithms Through Structured State Space Duality*, ICML 2024
  - Gu & Dao, *Mamba: Linear-Time Sequence Modeling with Selective State
    Spaces*, 2023
