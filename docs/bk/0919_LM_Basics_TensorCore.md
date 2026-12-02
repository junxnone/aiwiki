-----

| Title     | LM Basics TensorCore                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:27:10Z`                                |
| Updated @ | `2026-12-02T10:27:10Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/919) |

-----

# Tensor Core 与算力单位

**Tensor Core** 是 NVIDIA GPU 中专门做**小矩阵乘加**的硬件单元：一次指令完成 $D=A\\times
B+C$（如 $16\\times16$ 块）。它让 GPU 在低精度（FP16 / BF16 / FP8 / INT8）下的算力比普通
CUDA Core 高一个数量级，是大模型训练与推理速度的来源。属于 [LM RoadMap](0858_LM_RoadMap.md)，前置见
[CUDA 与 GPU 架构入门](0918_LM_Basics_CUDA.md)。

## 工作方式

大模型的核心运算是矩阵乘（GEMM）：$C=AB$。Tensor Core 以**块**为单位：

$$ D\_{m\\times n}=A\_{m\\times k},B\_{k\\times n}+C\_{m\\times n} $$

其中：$A,B$ 用低精度输入（如 BF16），**累加与输出用更高精度**（FP32 累加）；一个 warp 协作完成一个 $m\\times
n\\times k$ 小块（如 $16\\times8\\times16$），指令（`mma.sync`、Hopper 的
`wgmma`）一次完成成百上千次乘加。

对比：同样的 H100，FP32 CUDA Core 约 67 TFLOPS，BF16 Tensor Core 约 990
TFLOPS（稠密）——**15 倍**差距。所以让计算落到 Tensor Core 上是性能的前提。

## 各代 Tensor Core 支持的精度

| 架构            | 年份   | 代表 GPU      | 新增精度                                        |
| ------------- | ---- | ----------- | ------------------------------------------- |
| Volta         | 2017 | V100        | FP16                                        |
| Turing        | 2018 | T4、RTX 20   | INT8 / INT4                                 |
| **Ampere**    | 2020 | A100、RTX 30 | **BF16、TF32**、结构化稀疏 2:4                     |
| **Hopper**    | 2022 | H100、H200   | **FP8**（E4M3 / E5M2）、Transformer Engine、TMA |
| Ada Lovelace  | 2022 | RTX 40、L40S | FP8                                         |
| **Blackwell** | 2024 | B200、RTX 50 | **FP4 / FP6**、微缩放格式（MX）                     |

表中四列：架构、年份、代表 GPU、新增精度。格式含义见 [混合精度 FP16
BF16](0916_LM_Basics_MixedPrecision.md)、[量化数据类型（FP8/MX/NF4）](0700_MO_Quantization_DataType.md)。

## 算力单位

| 单位              | 含义                                                           |
| --------------- | ------------------------------------------------------------ |
| FLOP            | 一次浮点运算（加或乘）；一次乘加（FMA）算 2 FLOP                                |
| FLOPS           | 每秒浮点运算次数                                                     |
| TFLOPS / PFLOPS | $10^{12}$ / $10^{15}$ FLOPS                                  |
| **TOPS**        | 每秒整数运算（INT8 / INT4），NPU 常用；"INT8 TOPS" 与 "FP16 TFLOPS" 不能直接比 |
| **稠密 vs 稀疏**    | 厂商常标"稀疏 2:4"算力，是稠密的 **2 倍**，需模型满足结构化稀疏；规格表要看清标注              |
| **峰值 vs 实际**    | 峰值是理论上限；实际用 MFU 衡量，见 [训练吞吐 MFU](0944_LM_Train_MFU.md)        |

表中两列：单位、含义。**比较算力要同精度、同稀疏口径**。

不同精度的相对算力（H100 SXM 稠密，约值）：

| 精度          | TFLOPS     |
| ----------- | ---------- |
| FP64 Tensor | 67         |
| TF32        | 495        |
| BF16 / FP16 | 990        |
| FP8         | 1980       |
| INT8        | 1980（TOPS） |

表中两列：精度、TFLOPS；精度每减半，算力约翻倍。

## 如何用上 Tensor Core

1.  **用支持的数据类型**：BF16 / FP16 / FP8 / TF32，PyTorch 中
    `torch.autocast`；FP32 矩阵乘可开
    TF32：`torch.backends.cuda.matmul.allow_tf32=True` 或
    `torch.set_float32_matmul_precision("high")`；
2.  **维度对齐**：矩阵维度取 **8 的倍数（FP16/BF16）或 16 的倍数（FP8 / INT8）**，最好 64/128
    的倍数，否则回退到慢路径或浪费；这也是为什么词表常设成 64 / 128 的倍数（如 32064、128256）；
3.  **足够大的矩阵**：小矩阵无法填满，利用率低；批处理合并；
4.  **用库**：cuBLAS / CUTLASS / cuDNN / FlashAttention / Transformer
    Engine 已充分利用；
5.  **避免频繁精度转换**与小算子，见 [算子融合与 Triton](1029_MO_Compile_Triton.md)。

<!-- end list -->

``` python
import torch
torch.set_float32_matmul_precision("high")             # 允许 TF32，FP32 矩阵乘走 Tensor Core
a = torch.randn(8192, 8192, device="cuda", dtype=torch.bfloat16); b = a.clone()
import time; torch.cuda.synchronize(); t = time.time()
for _ in range(50): c = a @ b
torch.cuda.synchronize(); dt = (time.time() - t) / 50
print(f"{2 * 8192**3 / dt / 1e12:.0f} TFLOPS")           # 2·m·n·k / 时间，对比规格表的峰值
```

## 在推理中的意义

  - **Prefill**（大矩阵乘）能吃满 Tensor Core，算力受限；
  - **Decode**（小批矩阵向量乘）算力远用不满，**访存受限**，所以 FP8 / INT4 的收益主要来自**读更少的数据**，见
    [HBM 带宽与 Roofline](0920_LM_Basics_Roofline.md)；
  - **结构化稀疏 2:4**：Ampere 起支持 2:4 稀疏 Tensor Core，理论 2×，见 [2:4
    稀疏推理](1022_MO_Pruning_LLM_Sparse24.md)。

## 其他厂商

  - **AMD**：Matrix Core（MI300 的 MFMA 指令），ROCm；
  - **Google TPU**：脉动阵列 MXU，BF16 原生；
  - **Intel**：AMX（CPU 上的矩阵扩展，BF16 / INT8）、Gaudi 的 MME、Xe-core XMX（Arc /
    Data Center GPU Max），OpenVINO 利用，见 [Infer
    CPU](0841_LM_Infer_CPU.md)；
  - **国产 NPU**：华为昇腾 Cube、寒武纪等，同样是矩阵乘加专用单元。

## Reference

  - [NVIDIA Tensor
    Cores](https://www.nvidia.com/en-us/data-center/tensor-cores/)
  - [NVIDIA H100
    Whitepaper](https://resources.nvidia.com/en-us-tensor-core)
  - [Tensor Core Programming -
    CUTLASS](https://github.com/NVIDIA/cutlass)
