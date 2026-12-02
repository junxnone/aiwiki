-----

| Title     | MO Quantization LLM SmoothQuant                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:28Z`                                 |
| Updated @ | `2026-12-02T11:18:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1023) |

-----

# SmoothQuant

**SmoothQuant** 解决的是 **W8A8**（权重和激活都量化为 INT8）的难题：LLM
的**激活存在极端离群通道**，直接量化激活误差很大。它通过一个**数学等价变换**把激活的量化难度"迁移"到权重上。属于
[LM RoadMap](0858_LM_RoadMap.md)，LLM 的 W+A 量化见 [LLM
权重激活量化](0707_MO_Quantization_LLM_WA.md)。

## 为什么要量化激活

权重量化（W4A16）只减少**读取字节**，对 Decode 带宽受限很有效；但在 **Prefill、大批高并发**时算力受限，需要
**INT8 / FP8 Tensor Core 的 2× 算力**，这要求**激活也量化**，见 [Roofline
与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## 问题：激活离群值

6.7B 以上的 LLM 中，激活的少数**通道**（hidden 维）数值比其他通道大 **几十到上百倍**，且这些离群通道跨 token
固定。逐张量（per-tensor）INT8
量化时，离群值把量化步长撑大，其他通道的分辨率被浪费，精度崩塌。权重分布则相对平坦，易于量化。

``` mermaid
flowchart LR
    A["激活 X：个别通道极大（难量化）"] --> B["权重 W：分布平坦（易量化）"]
    B --> C["SmoothQuant：把激活的离群幅度除掉，乘到权重上"]
    C --> D["X̂ 与 Ŵ 都较平坦，都可 INT8"]
```

图中：通过逐通道缩放，把量化难度在激活与权重之间重新分配。

## 平滑变换

对线性层 $Y=XW$，引入逐输入通道的对角缩放 $\\text{diag}(s)$：

$$ Y=(X,\\text{diag}(s)^{-1})\\cdot(\\text{diag}(s),W)=\\hat X\\hat
W,\\qquad
s\_j=\\frac{\\max(|X\_j|)^{\\alpha}}{\\max(|W\_j|)^{1-\\alpha}} $$

其中：$X\_j$ 是第 $j$ 个输入通道的激活；$W\_j$ 是对应权重行；$s\_j$ 是通道 $j$
的平滑系数；$\\alpha\\in\[0,1\]$ 是迁移强度（0.5
为常用起点，激活离群更严重的模型取更大）。变换后
$\\hat X$ 的各通道幅度更均衡；$\\hat W$ 的对应行被放大。因为数学上**完全等价**，且
$\\text{diag}(s)^{-1}$ 可以**融合进前一层**（LayerNorm
的缩放参数或上一个线性层），所以**推理时没有额外计算**。

## 量化方案

  - **权重**：逐输出通道（per-channel）INT8；
  - **激活**：逐张量（per-tensor）**静态**量化（用校准集确定 scale）——硬件最高效（O1）；也可逐 token
    动态量化（O2/O3，精度更好、略慢）；
  - 对 Attention 的 BMM、残差等也可量化为 INT8。

效果（论文）：OPT-175B、BLOOM-176B、LLaMA 等在 W8A8 下精度几乎无损，推理速度提升约 1.5×，显存约减半。

## 使用与现状

``` python
# llm-compressor：SmoothQuant + GPTQ 组合，得到 W8A8-INT8，vLLM 直接加载
from llmcompressor.modifiers.smoothquant import SmoothQuantModifier
from llmcompressor.modifiers.quantization import GPTQModifier
recipe = [SmoothQuantModifier(smoothing_strength=0.8),
          GPTQModifier(targets="Linear", scheme="W8A8", ignore=["lm_head"])]
```

``` bash
vllm serve ./qwen7b-w8a8 --quantization compressed-tensors       # 使用 INT8 Tensor Core
```

要点：

  - 在 **NVIDIA Ampere 及以上**有 INT8 Tensor Core；**Hopper / Blackwell 更推荐
    FP8**，见 [FP8 与 FP4 推理](1025_MO_Quantization_LLM_FP8FP4.md)——FP8
    的动态范围天然更适应离群值，往往不需要 SmoothQuant；
  - 平滑思想被后续方法沿用：**AWQ**（权重侧缩放，见 [GPTQ 与
    AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)）、**OmniQuant、QuaRot /
    SpinQuant（旋转消除离群值）**、**Atom**、**QServe（W4A8KV4）**；
  - TensorRT-LLM、vLLM、LMDeploy 均提供 SmoothQuant / W8A8 路径，见
    [TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md)。

## 相关方法对比

| 方法                     | 量化对象        | 手段                 | 备注                                                            |
| ---------------------- | ----------- | ------------------ | ------------------------------------------------------------- |
| **SmoothQuant**        | W8A8        | 逐通道缩放迁移难度          | 经典、等价变换                                                       |
| **LLM.int8()**         | W8A8（混合）    | 离群通道用 FP16，其余 INT8 | 精度好但慢，见 [LLM.int8 与 NF4](1026_MO_Quantization_LLM_Int8NF4.md) |
| **QuaRot / SpinQuant** | W4A4 / W4A8 | 正交旋转分散离群值          | 低比特激活可行                                                       |
| **FP8**                | W8A8        | 指数位宽，动态范围大         | Hopper+ 首选                                                    |

表中四列：方法、量化对象、手段、备注。

## 注意

1.  校准集需覆盖真实分布；
2.  $\\alpha$ 需要搜索 / 调优，结果影响精度；
3.  激活量化后的**精度评估**要覆盖长上下文与特殊任务，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
4.  并非所有层都适合量化（如敏感层可跳过）；
5.  收益取决于是否处于算力受限场景（Prefill、大批）。

## Reference

  - [SmoothQuant](https://arxiv.org/abs/2211.10438)
  - [LLM.int8()](https://arxiv.org/abs/2208.07339)
  - [QuaRot](https://arxiv.org/abs/2404.00456) /
    [SpinQuant](https://arxiv.org/abs/2405.16406)
  - [QServe](https://arxiv.org/abs/2405.04532)
  - [llm-compressor](https://github.com/vllm-project/llm-compressor)
