-----

| Title     | LM Frontier RWKV                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:35Z`                                 |
| Updated @ | `2026-12-02T12:52:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1173) |

-----

# RWKV 与 RetNet

**RWKV**（"RwaKuv"，彭博）和 **RetNet**（微软）都是**同时拥有 Transformer 式并行训练与 RNN 式
$O(1)$ 推理**的架构，属于线性递归 / 线性注意力家族。RWKV 是**开源社区驱动**、已扩展到数十亿—数百亿参数的"RNN
复兴"代表。属于 [LM RoadMap](0858_LM_RoadMap.md)，对照
[线性注意力](1171_LM_Frontier_LinearAttention.md)、[Mamba
与状态空间模型](1169_LM_Frontier_Mamba.md)。

## RWKV

### 名称含义与核心

RWKV
的四个字母是模型中的核心向量：**R**eceptance（接受度，门控）、**W**eight（时间衰减）、**K**ey、**V**alue。它用**线性注意力的递归形式**取代
softmax 注意力，称 **WKV 机制**。

早期（RWKV-4）的 WKV 递归（逐通道）：

$$
\\text{wkv}*t=\\frac{\\sum*{i\<t}e^{-(t-1-i)w+k\_i},v\_i+e^{u+k\_t},v\_t}{\\sum\_{i\<t}e^{-(t-1-i)w+k\_i}+e^{u+k\_t}},\\qquad
o\_t=W\_o\\big(\\sigma(r\_t)\\odot\\text{wkv}\_t\\big) $$

其中：$w$ 是**可学习的时间衰减**（越远的 token 权重按指数衰减）；$u$ 是对当前 token
的额外"加成"（bonus）；$k\_t,v\_t,r\_t$
由输入线性投影得到；$\\sigma(r\_t)$ 是接受度门。该式可用**分子 /
分母两个递归累加器**逐 token 更新，**推理常数内存、常数时间**；训练时可沿时间维并行（类似
Linear Attention 的并行扫描 / 分块）。

### 版本演进

| 版本                     | 代号    | 关键改进                                                                                                                                              |
| ---------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RWKV-4（2023）**       | Dove  | 标准 WKV（逐通道衰减），首个大规模（至 14B）验证；Token Shift（与前一 token 混合）+ Channel Mixing                                                                            |
| **RWKV-5（Eagle）**      | Eagle | **矩阵值状态**（多头，状态由向量变为矩阵 $d\_k\\times d\_v$），表达力更强                                                                                                  |
| **RWKV-6（Finch）**      | Finch | **数据依赖的衰减与 token shift**（动态递归，类似 Mamba 的选择性），LoRA 式低秩生成时变参数                                                                                       |
| **RWKV-7（Goose，2025）** | Goose | **广义 Delta 规则（动态状态演化）**：向量化的上下文学习率 + 状态衰减，**超越 TC⁰ 表达能力**（可做状态跟踪、识别所有正则语言），在同规模 3B 级模型上多语言与长上下文表现强，见 [线性注意力](1171_LM_Frontier_LinearAttention.md) |
| **RWKV-8（ROSA 等）**     | —     | 持续研究中                                                                                                                                             |

表中三列：版本、代号、关键改进。

### 特点与现状

  - **无 KV Cache**：每层维护固定大小状态，**显存与上下文长度无关**，适合超长上下文与端侧；
  - **纯 RNN 推理**：易在 CPU / 边缘 / 手机上高效运行（`rwkv.cpp`、llama.cpp 支持、WebGPU
    版本）；
  - **多语言友好**：RWKV World 系列词表与训练数据偏重多语言（含中文），是社区强项；
  - **规模**：已有 0.1B–14B（RWKV-6/7）开源模型，另有 **RWKV-7 G1 推理模型**；**QRWKV /
    RWKV-in-Llama**：把 Qwen / Llama 的注意力转换为 RWKV 层（以较少 token 蒸馏）；
  - **开放社区 + Linux Foundation 项目**，生态包含
    Runner、Ai00、RWKV-Runner、微调工具（RWKV-PEFT）。

## RetNet（Retentive Network）

微软 2023 年提出，目标是"**训练并行、低成本推理、良好性能**"（"不可能三角"）。

**保留（Retention）机制**：在注意力里用**指数衰减**替代 softmax，并保留位置相关性（xPos 旋转式）：

$$ \\text{Retention}(X)=\\big(QK^\\top\\odot D\\big)V,\\qquad
D\_{nm}=\\begin{cases}\\gamma^{,n-m}\&n\\ge m\\0\&n\<m\\end{cases} $$

其中：$Q,K,V$ 是查询 / 键 / 值；$D$ 是**因果 + 指数衰减掩码**（$\\gamma\\in(0,1)$
每个头不同，多尺度衰减）；去掉 softmax。三种等价计算形式：

| 形式                  | 公式                                                          | 用途                        |
| ------------------- | ----------------------------------------------------------- | ------------------------- |
| **并行（Parallel）**    | 上式                                                          | **训练**，类似注意力，GPU 友好       |
| **递归（Recurrent）**   | $S\_n=\\gamma S\_{n-1}+k\_n^\\top v\_n,\\ \\ o\_n=q\_nS\_n$ | **推理**：$O(1)$ 内存 / 步      |
| **分块递归（Chunkwise）** | 块内并行 + 块间递归                                                 | **长序列训练 / Prefill**，线性复杂度 |

表中三列：形式、公式、用途。

RetNet 还使用**多尺度保留（Multi-Scale Retention）**（不同头不同
$\\gamma$）、GroupNorm、SwiGLU，实验显示在 7B 级别上接近 Transformer，推理吞吐 /
内存显著更优。但相较于 Mamba / RWKV / GLA 等**数据相关衰减**的后继，**固定衰减**使 RetNet
的表达力偏弱，后续社区采用较少；其思想被 **GLA / Mamba-2 / Lightning Attention（MiniMax）/
Kimi Linear** 等继承（数据依赖门控）。

## RWKV vs RetNet vs Mamba vs Transformer

| 维度     | RWKV（6/7）            | RetNet       | Mamba / Mamba-2               | Transformer     |
| ------ | -------------------- | ------------ | ----------------------------- | --------------- |
| 状态形式   | 矩阵状态（多头）+ 时间混合       | 矩阵状态，固定指数衰减  | 向量 / 矩阵隐状态（SSM）               | KV Cache（随长度增长） |
| 递归更新   | 数据依赖衰减 +（v7）Delta 规则 | 固定 $\\gamma$ | 输入相关 $\\Delta,B,C$            | 无（全局注意力）        |
| 训练并行   | 分块 / 并行扫描            | 并行 / 分块      | 并行扫描 / SSD                    | 完全并行            |
| 推理内存   | **常数**               | **常数**       | **常数**                        | 随长度线性           |
| 精确回忆能力 | 中（v7 改善）             | 较弱           | 中（需混合补足）                      | **强**           |
| 生态     | 开源社区，多语言，端侧          | 研究为主         | 学术 + 工业混合（Jamba / Nemotron-H） | 极成熟             |

表中五列：维度、RWKV、RetNet、Mamba、Transformer。

## 使用与部署

``` python
# RWKV：使用 Hugging Face（RWKV-7 World 已有 transformers 支持 / 或 rwkv 官方库）
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("RWKV/RWKV7-Goose-World3-2.9B-HF", trust_remote_code=True)
model = AutoModelForCausalLM.from_pretrained("RWKV/RWKV7-Goose-World3-2.9B-HF", trust_remote_code=True, torch_dtype="auto", device_map="auto")
print(tok.decode(model.generate(**tok("User: 介绍一下 RWKV\n\nAssistant:", return_tensors="pt").to(model.device), max_new_tokens=100)[0]))
```

  - **端侧 / CPU**：`rwkv.cpp`、llama.cpp、ncnn、MLC、WebGPU（浏览器）；RNN
    形式让**状态可序列化**（保存 / 恢复对话状态，实现"无限上下文"与快速续接），见
    [端侧与手机部署](1043_LM_Deploy_Mobile.md)；
  - **服务端**：vLLM / SGLang 逐步支持 RWKV / 线性混合架构；固定状态使**多并发显存占用低**；
  - **微调**：RWKV-PEFT（LoRA / PiSSA / State tuning——**只微调初始状态**，极轻量）；
  - **量化**：INT8 / INT4 可行，递归误差敏感，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)。

## 评估要点与选择建议

  - 评估：常规基准（MMLU、HellaSwag、ARC）+ **检索 / 回忆**（NIAH、MQAR、RULER）+
    **长度外推**，见 [长上下文评测](1148_LM_Eval_LongContext.md)；
  - 已知：RWKV 在**常识 / 多语言**上与同规模 Transformer 接近，在**需要精确长程检索 / 复杂 ICL**
    上较弱（v7 缓解）；
  - 选择：

| 场景                             | 建议                                                                            |
| ------------------------------ | ----------------------------------------------------------------------------- |
| **边缘设备、内存极受限、超长流式、多并发低显存**     | RWKV / 其他线性递归 / 混合                                                            |
| **通用高质量对话与推理（追求最强）**           | Transformer（GQA / MLA / MoE）                                                  |
| **要把已有 Transformer 低成本改成线性推理** | QRWKV / LoLCATs / 混合架构，见 [混合架构 Jamba](1177_LM_Frontier_HybridArchitecture.md) |
| **研究 / 兴趣**                    | RWKV-7 的 Delta 规则与状态跟踪表达能力是活跃方向                                               |

表中两列：场景、建议。

## Reference

  - [RWKV: Reinventing RNNs for the Transformer
    Era](https://arxiv.org/abs/2305.13048)
  - [Eagle and Finch: RWKV with Matrix-Valued States and Dynamic
    Recurrence](https://arxiv.org/abs/2404.05892)
  - [RWKV-7 "Goose" with Expressive Dynamic State
    Evolution](https://arxiv.org/abs/2503.14456)
  - [Retentive Network: A Successor to Transformer for Large Language
    Models](https://arxiv.org/abs/2307.08621)
  - [RWKV 官网](https://www.rwkv.com/) /
    [GitHub](https://github.com/BlinkDL/RWKV-LM)
  - [LoLCATs: On Low-Rank Linearizing of Large Language
    Models](https://arxiv.org/abs/2410.10254)
