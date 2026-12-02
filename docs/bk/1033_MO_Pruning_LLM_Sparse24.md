-----

| Title     | MO Pruning LLM Sparse24                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:21Z`                                 |
| Updated @ | `2026-12-02T11:24:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1033) |

-----

# 2:4 稀疏推理

**2:4 结构化稀疏**：在每连续 4 个权重中**恰好 2 个为 0**（50% 稀疏）。NVIDIA Ampere 及之后的
**Sparse Tensor Core** 对这种模式提供硬件加速，理论算力 **2×**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，剪枝方法见 [SparseGPT 与
Wanda](1034_MO_Pruning_LLM_SparseGPTWanda.md)。

## 硬件原理

``` mermaid
flowchart LR
    A["稠密权重 4 个数：a b c d"] --> B["剪枝：保留 2 个（如 a、c）"] --> C["压缩存储：2 个值 + 2 个 2-bit 索引"] --> D["Sparse Tensor Core：按索引取激活，只做 2 次乘加"]
```

图中：每 4 个权重只存 2 个非零值与它们的位置索引（每个 2 bit），硬件按索引选取对应激活做乘加，乘加数量减半。

存储：非零值 $2\\times16$ bit + 索引 $2\\times2$ bit = 36 bit，相对稠密 64 bit 压缩约
**44%**（元数据开销约 12.5%）。理论上 GEMM 吞吐 2×，但**端到端加速通常 1.2–1.8×**（受访存、非 GEMM
算子、kernel 效率限制）。

## 流程

1.  **剪枝**：把预训练模型每 4 个一组保留幅度最大 / 最重要的 2 个；
2.  **恢复精度**：50% 稀疏会有损，需要**微调 / 蒸馏**（SFT、SparseGPT 的重建、继续预训练）；
3.  **压缩 + 部署**：转为 2:4
    压缩格式（`torch.sparse.to_sparse_semi_structured`、cuSPARSELt、TensorRT-LLM、vLLM）。

<!-- end list -->

``` python
# PyTorch 示例：对线性层应用 2:4 半结构化稀疏
import torch
from torch.sparse import to_sparse_semi_structured, SparseSemiStructuredTensor
# 1) 已用 2:4 掩码把权重置零后：
lin.weight = torch.nn.Parameter(to_sparse_semi_structured(lin.weight.half()))   # 压缩为稀疏张量
y = lin(x.half())                                                                 # 走 Sparse Tensor Core
```

LLM 上更常用的是 **llm-compressor** 的 `SparseGPTModifier(sparsity=0.5,
mask_structure="2:4")`，输出可被 vLLM 直接加载（compressed-tensors 格式）。

## 精度与收益

  - **LLaMA 系列**：SparseGPT / Wanda 2:4 在 7B–70B 上 PPL 增加有限，**配合少量微调 /
    蒸馏**可恢复到接近稠密（例如 Neural Magic 的稀疏 LLaMA 3.1 8B 恢复到 ≈99% 精度）；
  - **与量化结合**：**2:4 稀疏 + INT4 / FP8** 联合压缩——权重体积降到稠密 BF16 的约
    1/6–1/8，且二者的加速可叠加；
  - **加速**：在 A100 / H100 上，Decode（带宽受限）加速主要来自读取字节减少，Prefill（算力受限）来自
    Sparse Tensor Core；常见端到端 **1.3–1.7×**；
  - **小模型 / 小批**：加速不明显甚至为负（kernel 启动、元数据开销）。

## 对比其他稀疏

| 类型                    | 描述                | 硬件加速                                  | 精度保持                                                 |
| --------------------- | ----------------- | ------------------------------------- | ---------------------------------------------------- |
| **非结构化稀疏**            | 任意位置置零，可到 50%–90% | 通用 GPU 几乎无加速（需 CPU 稀疏引擎，如 DeepSparse） | 最好                                                   |
| **2:4 半结构化**          | 每 4 个 2 个         | **Ampere+ Sparse TC**                 | 较好（需恢复）                                              |
| **N:M（如 1:4、4:8）**    | 更灵活               | 多数硬件不支持（4:8 在某些加速器）                   | 4:8 优于 2:4                                           |
| **结构化剪枝（整行 / 头 / 层）** | 删除整个结构            | 稠密硬件直接受益                              | 最差，见 [层剪枝与深度压缩](1035_MO_Pruning_LLM_LayerPruning.md) |

表中四列：类型、描述、硬件加速、精度保持。

## 实践建议

1.  **先量化还是先稀疏**：通常**先剪枝（+恢复微调）再量化**，并评估联合损失；
2.  确保推理引擎支持（vLLM、TensorRT-LLM 的 2:4 + FP8 / INT4 kernel）；
3.  **GPU 需 Ampere 及以上**（A100、H100、RTX 30/40，Orin）；
4.  恢复训练的数据量大约 **几十亿 token** 级（视模型而定）；
5.  评测要覆盖推理、代码、长上下文，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
6.  实测端到端吞吐，见 [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)；
7.  与 [小模型
    SLM](1031_LM_Compress_SLM.md)、[蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)
    比较：**直接用小模型往往比"稀疏化的大模型"更简单**。

## 现状

2:4 稀疏在 LLM 部署中**使用面不如量化广**：精度恢复需要额外训练，端到端加速有限，且软件栈支持不如 FP8 / AWQ 成熟。但在
**"稀疏 + 低比特"极致压缩**与特定硬件上仍有价值。Blackwell 对稀疏的支持与 FP4 组合也值得关注。

## Reference

  - [Accelerating Sparse Deep Neural Networks
    (NVIDIA 2:4)](https://arxiv.org/abs/2104.08378)
  - [SparseGPT](https://arxiv.org/abs/2301.00774)
  - [Sparse Llama 3.1 8B (Neural
    Magic)](https://neuralmagic.com/blog/24-sparse-llama-smaller-models-for-efficient-gpu-inference/)
  - [PyTorch semi-structured
    sparsity](https://pytorch.org/tutorials/prototype/semi_structured_sparse.html)
  - [llm-compressor
    sparsity](https://github.com/vllm-project/llm-compressor)
