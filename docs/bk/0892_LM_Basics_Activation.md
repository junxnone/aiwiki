-----

| Title     | LM Basics Activation                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:17:58Z`                                |
| Updated @ | `2026-12-02T10:17:58Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/892) |

-----

# GELU Swish 激活函数

激活函数给网络引入非线性。Transformer 的 FFN 里常用的激活经历了 **ReLU → GELU → Swish /
SwiGLU** 的演进。属于 [LM RoadMap](0858_LM_RoadMap.md)，FFN 结构见 [FFN 与
SwiGLU](0889_LM_Basics_FFNSwiGLU.md)。

## 常见激活函数

| 名称             | 公式                           | 特点                               |
| -------------- | ---------------------------- | -------------------------------- |
| ReLU           | $\\max(0,x)$                 | 简单、稀疏，但负区间梯度为 0（神经元"死亡"）         |
| GELU           | $x,\\Phi(x)$                 | 平滑，按高斯分布概率"门控"，BERT / GPT-2/3 使用 |
| Swish / SiLU   | $x,\\sigma(x)$               | 平滑、非单调，LLaMA 系使用（SwiGLU 的门）      |
| Mish           | $x\\tanh(\\ln(1+e^x))$       | 平滑，视觉模型使用                        |
| Sigmoid / Tanh | $\\sigma(x)$ / $\\tanh(x)$   | 饱和，易梯度消失，现多用于门与输出                |
| Softmax        | $e^{x\_i}/\\sum\_j e^{x\_j}$ | 多分类概率、注意力权重                      |

表中三列：名称、公式、特点。

## GELU

$$ \\text{GELU}(x) = x\\cdot\\Phi(x) =
x\\cdot\\frac12\\Big\[1+\\text{erf}\!\\Big(\\frac{x}{\\sqrt2}\\Big)\\Big\]
$$

其中：$\\Phi(x)$ 是标准正态分布的累积分布函数；$\\text{erf}$ 是误差函数。直觉：**以 $\\Phi(x)$
的概率保留输入 $x$**——$x$ 越大越可能被"放行"，$x$ 很负则几乎被抑制，比 ReLU
的硬截断更平滑。常用近似：

$$ \\text{GELU}(x)\\approx
0.5,x\\Big(1+\\tanh\!\\Big\[\\sqrt{2/\\pi},(x+0.044715x^3)\\Big\]\\Big)
$$

其中：右边是 `tanh` 近似，计算比 `erf` 便宜，PyTorch 中对应 `nn.GELU(approximate="tanh")`。

## Swish / SiLU

$$ \\text{Swish}\_\\beta(x)=x\\cdot\\sigma(\\beta x),\\qquad
\\text{SiLU}(x)=x\\cdot\\sigma(x) $$

其中：$\\sigma$ 是 sigmoid；$\\beta$ 是形状参数（$\\beta=1$ 时称
SiLU）。特点：**平滑、在负区间有小幅回弹（非单调）**、无上界有下界。Google
通过自动搜索发现其在多种任务上优于 ReLU。LLaMA 等把它用作 SwiGLU 的"门"，见 [FFN 与
SwiGLU](0889_LM_Basics_FFNSwiGLU.md)。

## 曲线对比

``` mermaid
flowchart LR
    R["ReLU<br/>x<0 硬截断为 0"] --> G["GELU<br/>负区间平滑衰减，略有负值"]
    G --> S["Swish/SiLU<br/>类似 GELU，负区间回弹更明显"]
```

图中：从左到右越来越平滑；GELU 与 Swish 形状很接近（差别很小），实践中选择多取决于**模型惯例与实现便利**。

## 选择与实现

  - **GPT-2/3、BERT**：GELU；
  - **LLaMA、Qwen、Mistral、DeepSeek、PaLM**：SwiGLU（Swish 门控）；
  - **Gemma**：GeGLU（GELU 门控）；
  - **ReLU 系**（ReLU²、dReLU）：因**激活稀疏**对推理加速有利，被用于稀疏化 / 端侧 LLM 研究，见
    [稀疏注意力](1021_LM_Compress_SparseAttention.md)。

<!-- end list -->

``` python
import torch, torch.nn.functional as F
x = torch.linspace(-4, 4, 9)
print(F.relu(x))
print(F.gelu(x))                      # 精确版；approximate="tanh" 为近似
print(F.silu(x))                      # Swish(β=1)
```

## 工程注意

1.  **数值精度**：激活在 BF16 / FP16 下可能损失精度，关键算子内部用 FP32 计算；
2.  **算子融合**：把激活与前后的线性层 / 逐元素乘融合成一个
    kernel，减少显存读写（`torch.compile`、Triton），见 [算子融合与
    Triton](1029_MO_Compile_Triton.md)；
3.  **量化**：SiLU / GELU 等非线性在 INT8 / FP8 下需要特别处理（查表或分段近似），见
    [量化](0312_MO_Quantization.md)；
4.  **部署**：ONNX / OpenVINO 中 GELU、SiLU 是标准算子，不同后端可能用近似实现，导致微小数值差异。

## Reference

  - [Gaussian Error Linear Units
    (GELUs)](https://arxiv.org/abs/1606.08415)
  - [Searching for Activation Functions
    (Swish)](https://arxiv.org/abs/1710.05941)
  - [GLU Variants Improve Transformer](https://arxiv.org/abs/2002.05202)
