-----

| Title     | LM Basics TrainFLOPs                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:47Z`                                |
| Updated @ | `2026-12-02T13:21:20Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/912) |

-----

# 训练 FLOPs 估算

训练大模型要花多少算力、多少 GPU 小时、多少钱？一个简单公式 **$C\\approx 6,N,D$** 就能给出量级估计。属于 [LM
RoadMap](0858_LM_RoadMap.md)，参数量见
[参数量计算公式](0911_LM_Basics_ParamCount.md)，规模规划见 [Scaling Law
与算力预算](0931_LM_Train_ScalingLaw.md)。

## 核心公式

$$ C \\approx 6,N,D $$

其中：$C$ 是训练总浮点运算次数（FLOPs）；$N$ 是模型参数量（MoE 取**激活参数**）；$D$ 是训练 token 数；系数 6
来自：**前向每个参数每 token 约 2 FLOPs**（一次乘加），**反向约为前向的 2 倍（4 FLOPs）**，合计
$2+4=6$。

推理（只前向）：每 token 约 $2N$ FLOPs。

### 推导要点

  - 一个线性层 $y=Wx$（$W\\in\\mathbb{R}^{m\\times n}$）前向 $2mn$ FLOPs；
  - 反向要算对输入的梯度（$2mn$）和对权重的梯度（$2mn$），共 $4mn$；
  - 对 Transformer，**矩阵乘占绝大部分计算**，所以总计算 ≈ $6\\times$ 参数 $\\times$ token；
  - **注意力的 $T^2$ 项**没算进去（短上下文可忽略；长上下文需要加：每层每 token 约 $+12,T,d$ 或 $6,T,d$
    量级，见 [注意力复杂度分析](0900_LM_Basics_AttentionComplexity.md)）；
  - 激活重计算（gradient checkpointing）使前向多算一次：$C\\approx 8ND$。

## 例子

| 模型           | $N$                  | $D$                  | $C=6ND$（FLOPs）      |
| ------------ | -------------------- | -------------------- | ------------------- |
| LLaMA-2-7B   | $7\\times10^9$       | $2\\times10^{12}$    | $8.4\\times10^{22}$ |
| LLaMA-2-70B  | $7\\times10^{10}$    | $2\\times10^{12}$    | $8.4\\times10^{23}$ |
| LLaMA-3-8B   | $8\\times10^9$       | $15\\times10^{12}$   | $7.2\\times10^{23}$ |
| LLaMA-3-405B | $4.05\\times10^{11}$ | $15.6\\times10^{12}$ | $3.8\\times10^{25}$ |
| GPT-3 175B   | $1.75\\times10^{11}$ | $3\\times10^{11}$    | $3.1\\times10^{23}$ |

表中四列：模型、参数量、训练 token 数、总 FLOPs（均为量级估计）。

## 换算成 GPU 时间与成本

$$ \\text{GPU 时间}=\\frac{C}{\\text{峰值算力}\\times \\text{MFU}} $$

其中：峰值算力是单卡理论 FLOPs/s（H100 BF16 稠密约 $9.9\\times10^{14}$，A100 约
$3.12\\times10^{14}$）；**MFU**（Model FLOPs Utilization）是模型 FLOPs
利用率，大规模训练常见 **35%–55%**，见 [训练吞吐
MFU](0955_LM_Train_MFU.md)。

示例：训练 LLaMA-3-8B（$C=7.2\\times10^{23}$），H100，MFU=40%：

$$ \\frac{7.2\\times10^{23}}{9.9\\times10^{14}\\times0.4}\\approx
1.8\\times10^{9}\\ \\text{秒}\\approx 5.0\\times10^5\\ \\text{GPU 小时} $$

其中：分母是单卡有效算力约 $4\\times10^{14}$ FLOPs/s。若用 1024 张 H100，约 20 天；按每 GPU 小时
2–3 美元估计，成本约 100–150 万美元（仅算力）。（Meta 披露 LLaMA-3-8B 约 130 万 H100 小时，因 MFU
与重复实验更低。）

## 与 Scaling Law 的联系

固定算力预算 $C$ 时，Chinchilla 最优配比 $D\\approx 20N$，代入得：

$$ N^{*}\\approx\\sqrt{\\frac{C}{120}},\\qquad D^{*}\\approx 20,N^{\*}
$$

其中：由 $C=6N\\cdot20N=120N^2$ 推出。例如 $C=10^{24}$：$N^*\\approx
9\\times10^{10}$（约 90B），$D^*\\approx 1.8\\times10^{12}$（1.8T token），见
[Chinchilla
最优配比](0932_LM_Train_Chinchilla.md)。实践中为降低推理成本，会**过训练**（$D\\gg20N$），见
[Epoch 与过训练](0934_LM_Train_Overtraining.md)。

## 微调与推理的 FLOPs

  - **全参数微调**：同样 $6ND\_{\\text{ft}}$，但 $D\_{\\text{ft}}$ 小得多；
  - **LoRA**：前向仍要过全部权重（$2N$ per token），反向只对适配器求梯度，实际约 $4N$–$5N$ per
    token，省的主要是**显存**，见
    [LoRA](0406_LM_FT_LoRA.md)、[微调显存估算](0987_LM_FT_MemoryEstimate.md)；
  - **推理**：Prefill 约 $2N\\cdot T\_{\\text{prompt}}$，Decode 约 $2N$ per
    token（但受带宽限制，见 [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)）；
  - **强化学习 / 推理模型**：需要大量生成采样，推理 FLOPs 占比显著。

## 脚本

``` python
def train_flops(N, D, recompute=False):            # N 参数量，D token 数
    return (8 if recompute else 6) * N * D

def gpu_hours(C, peak=989e12, mfu=0.4):             # H100 BF16 稠密
    return C / (peak * mfu) / 3600

C = train_flops(8e9, 15e12)
print(f"{C:.2e} FLOPs, {gpu_hours(C):,.0f} H100 hours")
```

## 注意

  - **MoE**：$N$ 取激活参数；但通信开销大，MFU 通常更低；
  - **FP8 训练**：峰值算力翻倍，但 MFU 与稳定性需验证；
  - 实际 GPU 小时还包含**失败重启、实验、评测**，通常要在估算值上加 20%–50%；
  - 比较不同论文报告时，确认其算的是**有效 FLOPs（$6ND$）还是硬件 FLOPs**。

## Reference

  - [Scaling Laws for Neural Language
    Models](https://arxiv.org/abs/2001.08361)
  - [Training Compute-Optimal Large Language
    Models](https://arxiv.org/abs/2203.15556)
  - [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783)
  - [Transformer Math 101 -
    EleutherAI](https://blog.eleuther.ai/transformer-math/)
