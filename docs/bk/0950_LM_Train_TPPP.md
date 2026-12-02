-----

| Title     | LM Train TPPP                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:03Z`                                |
| Updated @ | `2026-12-02T10:46:03Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/950) |

-----

# 张量并行与流水线并行

当模型大到连 ZeRO-3 的分片也难以高效训练（千亿参数以上）时，需要把**模型本身切开**：**张量并行（TP）**
把单个层的矩阵切到多卡；**流水线并行（PP）** 把不同层分给不同卡。再与数据并行组合成
**3D 并行**。属于 [LM RoadMap](0858_LM_RoadMap.md)，数据并行见 [数据并行与 ZeRO
FSDP](0949_LM_Train_ZeROFSDP.md)，框架见 [DeepSpeed 与
Megatron](0956_LM_Train_DeepSpeedMegatron.md)。

## 张量并行（Tensor Parallelism）

Megatron-LM 的做法：把线性层的权重**按列或按行切分**，各卡计算一部分，再用集合通信拼起来。

**MLP 块**（$Y=\\text{GeLU}(XA),B$）：

  - 第一个线性 $A$ **按列切分**：$A=\[A\_1,A\_2\]$，每卡算
    $\\text{GeLU}(XA\_i)$——**无需通信**（激活是逐元素的）；
  - 第二个线性 $B$ **按行切分**：$B=\[B\_1;B\_2\]$，每卡算
    $Y\_i=\\text{GeLU}(XA\_i)B\_i$，最后对各卡结果做 **AllReduce 求和**：

$$ Y=\\sum\_{i=1}^{t}Y\_i=\\sum\_{i=1}^{t}\\text{GeLU}(XA\_i),B\_i $$

其中：$t$ 是张量并行度；$A\_i$ 是 $A$ 的第 $i$ 列块；$B\_i$ 是 $B$ 的第 $i$ 行块。

**注意力块**：按**头**切分——每卡负责 $h/t$ 个头，Q、K、V 投影按列切，输出投影按行切，末尾 AllReduce。（GQA
时要求 KV 头数 $\\ge t$ 或复制。）

``` mermaid
flowchart LR
    X["输入 X（各卡相同）"] --> A1["GPU0: X·A1 → GeLU → ·B1"] --> R["AllReduce 求和"]
    X --> A2["GPU1: X·A2 → GeLU → ·B2"] --> R
    R --> Y["输出 Y"]
```

图中：每个 Transformer 层的前向有 2 次 AllReduce（注意力后、MLP 后），反向再各 2
次。通信发生在**每一层、关键路径上**，所以 TP 需要**节点内
NVLink**（数百 GB/s）才高效，**通常 TP 度 ≤ 8（单节点）**。

**序列并行（SP）**：LayerNorm、Dropout 等不被 TP 切分的部分按**序列维度**切分，把 AllReduce 变为
ReduceScatter + AllGather，节省激活显存。**Context Parallelism（CP）**
则在注意力里按序列切分（Ring Attention），用于超长上下文。

## 流水线并行（Pipeline Parallelism）

把 $L$ 层模型按层切成 $p$ 个**阶段（stage）**，每个阶段放在不同 GPU（通常跨节点），数据像流水线一样流过。

``` mermaid
flowchart LR
    S0["Stage 0：层 1-8"] --> S1["Stage 1：层 9-16"] --> S2["Stage 2：层 17-24"] --> S3["Stage 3：层 25-32 + 损失"]
```

图中：前向时激活逐阶段传递，反向时梯度反向传递。**朴素实现一次只有一个阶段在工作**，其他空闲。

**微批流水线（GPipe / 1F1B）**：把全局批拆成 $m$ 个**微批**，让多个微批在不同阶段并行：

$$ \\text{气泡比例}=\\frac{p-1}{m+p-1}\\approx\\frac{p-1}{m} $$

其中：$p$ 是流水线阶段数；$m$ 是微批数；分子是流水线填充 / 排空期间的空闲时间。$m\\gg p$ 时气泡可忽略。

调度策略：

  - **GPipe**：所有微批先前向再反向，激活显存随 $m$ 增长；
  - **1F1B**（PipeDream-Flush）：前向一个、反向一个交替，激活只保留约 $p$ 个微批，**显存更省**；
  - **Interleaved 1F1B（虚拟流水线）**：每张卡负责多个不连续的小段，气泡降为 $\\frac{p-1}{vm}$（$v$
    为每卡段数），但通信增加；
  - **Zero-bubble /
    DualPipe**（DeepSeek-V3）：把反向拆成输入梯度与权重梯度，进一步填满气泡，并与通信重叠。

流水线通信只在相邻阶段传递激活（点对点，量小），**对带宽要求低，适合跨节点**。缺点：负载均衡（各阶段计算要相近，Embedding /
输出头阶段更重）、气泡、调度复杂。

## 3D 并行与组合

``` mermaid
flowchart TB
    A["总 GPU = DP × TP × PP（× CP × EP）"] --> B["节点内：TP（NVLink，最频繁通信）"]
    A --> C["跨节点：PP（点对点，量小）"]
    A --> D["最外层：DP / FSDP（梯度同步，可重叠）"]
```

图中：通信最频繁的 TP 放在带宽最高的节点内；PP 放跨节点；DP 在最外层。MoE 模型再加**专家并行（EP）**，见 [Train
MoE](0828_LM_Train_MoE.md)。

| 维度               | 切什么     | 通信                          | 适用位置        |
| ---------------- | ------- | --------------------------- | ----------- |
| DP / ZeRO / FSDP | 数据（及状态） | 梯度 AllReduce / 参数 AllGather | 任意          |
| **TP**           | 层内矩阵    | 每层 2 次 AllReduce            | 节点内（NVLink） |
| **PP**           | 层间      | 相邻阶段激活传递                    | 跨节点         |
| SP / CP          | 序列      | AllGather / Ring            | 长序列         |
| EP               | 专家      | All-to-All                  | MoE         |

表中四列：维度、切什么、通信、适用位置。

例：训练 405B 的 LLaMA-3：16K 张 H100，TP=8、CP=1–16、PP=16、DP=128（FSDP）。

## 选择经验

1.  单卡放得下：只用 DP（DDP / ZeRO-2）；
2.  放不下但在单节点内：FSDP 或 TP=2–8；
3.  超出单节点：TP（节点内）+ PP（节点间）+ DP；
4.  用 PP 时保证微批数 $m\\ge4p$；
5.  **TP 度 ≤ 注意力头数 / KV 头数**，且整除；
6.  先用 FSDP，再逐步引入 TP / PP——简单优先；
7.  调试用小规模等价配置验证**损失曲线与单卡一致**，见 [损失曲线解读](0947_LM_Train_LossCurve.md)。

## 框架支持

| 框架                                     | 并行支持                                                                                               |
| -------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Megatron-LM / NeMo / Megatron-Core** | TP、PP、SP、CP、EP、DP，性能最强                                                                             |
| **DeepSpeed**                          | ZeRO、PP、TP（与 Megatron 集成）                                                                          |
| **PyTorch 原生**                         | FSDP2、`DeviceMesh`、`parallelize_module`（TP）、`torch.distributed.pipelining`（PP）、**TorchTitan** 参考实现 |
| **Colossal-AI、veScale、Alpa**           | 自动并行                                                                                               |
| **JAX / TPU**                          | `pjit` / GSPMD 自动切分                                                                                |

## 推理中的并行

推理同样用 TP（降低单请求延迟）与 PP（容纳更大模型），见 [Infer
Parallel](0836_LM_Infer_Parallel.md)。

## Reference

  - [Megatron-LM: Training Multi-Billion Parameter Language Models Using
    Model Parallelism](https://arxiv.org/abs/1909.08053)
  - [Efficient Large-Scale Language Model Training on GPU Clusters (3D
    并行)](https://arxiv.org/abs/2104.04473)
  - [GPipe](https://arxiv.org/abs/1811.06965) /
    [PipeDream](https://arxiv.org/abs/1806.03377)
  - [TorchTitan](https://github.com/pytorch/torchtitan)
