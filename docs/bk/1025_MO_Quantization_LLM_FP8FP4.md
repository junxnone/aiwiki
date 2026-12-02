-----

| Title     | MO Quantization LLM FP8FP4                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:35Z`                                 |
| Updated @ | `2026-12-02T11:18:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1025) |

-----

# FP8 与 FP4 推理

NVIDIA Hopper（H100）引入 **FP8** Tensor Core，Blackwell（B200）引入 **FP4（NVFP4
/ MXFP4）**。浮点低精度格式用**指数位**提供比 INT 更大的动态范围，更适合含离群值的 LLM；同时算力成倍增长。属于 [LM
RoadMap](0858_LM_RoadMap.md)，INT 方案对照见
[SmoothQuant](1023_MO_Quantization_LLM_SmoothQuant.md)。

## 格式

| 格式           | 位宽 | 符号 / 指数 / 尾数                          | 动态范围                | 说明                      |
| ------------ | -- | ------------------------------------- | ------------------- | ----------------------- |
| FP16         | 16 | 1 / 5 / 10                            | \~$6\\times10^{4}$  |                         |
| BF16         | 16 | 1 / 8 / 7                             | \~$3\\times10^{38}$ | 训练常用，范围同 FP32           |
| **FP8 E4M3** | 8  | 1 / 4 / 3                             | ±448                | 精度较高，用于权重 / 激活（前向）      |
| **FP8 E5M2** | 8  | 1 / 5 / 2                             | ±57344              | 范围大，用于梯度（训练反向）          |
| **MXFP4**    | 4  | E2M1 + 共享 8 bit 缩放（块 32）              | —                   | OCP 微缩放格式               |
| **NVFP4**    | 4  | E2M1 + FP8(E4M3) 块缩放（块 16）+ FP32 张量缩放 | —                   | Blackwell 原生，精度优于 MXFP4 |

表中五列：格式、位宽、符号 / 指数 / 尾数、动态范围、说明。FP4（E2M1）只有 16
个取值（${0,\\pm0.5,\\pm1,\\pm1.5,\\pm2,\\pm3,\\pm4,\\pm6}$），必须依赖**细粒度块缩放**。

## 量化公式

$$ \\hat
x=s\\cdot\\text{cast}*{\\text{FP8}}\!\\Big(\\frac{x}{s}\\Big),\\qquad
s=\\frac{\\max|x|}{x*{\\max}^{\\text{FP8}}} $$

其中：$s$ 是缩放因子（逐张量 / 逐通道 / 逐 token / 逐块）；$x^{\\text{FP8}}\_{\\max}$ 是 FP8
可表示的最大值（E4M3 为 448）；$\\text{cast}$ 把缩放后的值舍入为
FP8。**静态**缩放用校准集预先确定；**动态**缩放按每个 token /
张量实时计算 $\\max$。

## 收益

  - **算力**：H100 FP8 稠密约 **1979 TFLOPS**（BF16 的 2×）；B200 FP4 约 BF16 的 4×；
  - **显存与带宽**：权重 / KV 减半（FP8）或降为 1/4（FP4），Decode 加速，见 [Roofline
    与访存瓶颈](0996_LM_Infer_MemoryBound.md)；
  - **精度**：W8A8-FP8 在多数模型上**近乎无损**（常 \< 1% 指标下降），无需 SmoothQuant 之类的复杂平滑；
  - **工程简便**：对 Hopper 以上，FP8 是**默认首选的 8 bit 方案**。

## 使用

### 在线 FP8 动态量化（vLLM，零成本尝试）

``` bash
vllm serve meta-llama/Llama-3.1-8B-Instruct --quantization fp8 --kv-cache-dtype fp8
```

加载时把 BF16 权重逐张量量化为 FP8，激活动态量化；无需校准。

### 离线 FP8（含静态激活缩放、更高精度）

``` python
from llmcompressor.modifiers.quantization import QuantizationModifier
from llmcompressor import oneshot
recipe = QuantizationModifier(targets="Linear", scheme="FP8_DYNAMIC", ignore=["lm_head"])   # 权重逐通道，激活逐 token 动态
oneshot(model="meta-llama/Llama-3.1-8B-Instruct", recipe=recipe, output_dir="llama8b-fp8")
```

### FP4（Blackwell）

NVIDIA **TensorRT Model Optimizer**（ModelOpt）导出 NVFP4 检查点，在 TensorRT-LLM
/ vLLM 的 Blackwell 内核上运行，见
[TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md)。DeepSeek-V3 / R1、LLaMA
3.x 等已有官方 / 社区 FP8 或 FP4 版本。

## 训练中的 FP8

  - **Transformer Engine** 提供 FP8 训练：前向 E4M3、反向梯度 E5M2，逐张量动态缩放（延迟缩放 /
    当前缩放）；
  - DeepSeek-V3 使用 **FP8 混合精度训练**：细粒度（1×128 tile 激活、128×128 block
    权重）缩放，并周期性提升累加精度，见
    [DeepSeek-V3](https://arxiv.org/abs/2412.19437)；
  - 训练侧见 [混合精度 FP16 BF16](0916_LM_Basics_MixedPrecision.md)。

## 注意事项

1.  **硬件要求**：FP8 Tensor Core 需 Hopper（H100 / H200）/ Ada（L40S / 4090）/
    Blackwell；Ampere（A100）**不原生支持**，只能"仅权重 FP8 + 反量化为 BF16 计算"（W8A16）；
2.  **精度敏感层**：`lm_head`、嵌入、部分 MoE 门控、小模型的注意力层可保留 BF16；
3.  **KV Cache FP8**：显存减半、并发翻倍，对长上下文精度影响需评估，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)；
4.  **缩放粒度**：逐张量最快、逐通道 / 逐 token / 块缩放更准；
5.  **FP4 精度**：NVFP4 配合后训练量化（含 QAT / SmoothQuant 式旋转）可接近 FP8，但需评估具体任务；
6.  **评测**：对推理 / 数学 / 代码等敏感任务做回归，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
7.  实测加速见 [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)。

## 选择建议

| 场景                      | 方案                                                                          |
| ----------------------- | --------------------------------------------------------------------------- |
| H100 / H200 / L40S，在线服务 | **FP8（W8A8）+ FP8 KV**                                                       |
| B200 / GB200            | FP8 稳妥；NVFP4 追求极致吞吐（评测后）                                                    |
| A100 及更老                | W4A16（AWQ / GPTQ）或 INT8，见 [GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md) |
| 显存紧张的消费卡                | GGUF / AWQ，见 [GGUF 与 llama.cpp](1024_MO_Quantization_LLM_GGUF.md)           |

表中两列：场景、方案。

## Reference

  - [FP8 Formats for Deep Learning](https://arxiv.org/abs/2209.05433)
  - [OCP Microscaling Formats (MX)](https://arxiv.org/abs/2310.10537)
  - [NVIDIA: Introducing
    NVFP4](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/)
  - [NVIDIA Transformer
    Engine](https://github.com/NVIDIA/TransformerEngine)
  - [vLLM
    FP8](https://docs.vllm.ai/en/latest/features/quantization/fp8.html)
