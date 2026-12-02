-----

| Title     | LM Basics MixedPrecision                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:27:00Z`                                |
| Updated @ | `2026-12-02T13:21:31Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/916) |

-----

# 混合精度 FP16 BF16

大模型训练和推理普遍使用**低精度数值格式**：FP16、BF16、FP8，以获得更快的计算、更少的显存与带宽。本文讲清各格式的结构、优缺点和**混合精度训练**。属于
[LM RoadMap](0858_LM_RoadMap.md)，量化数据类型见
[量化数据类型（FP8/MX/NF4）](0700_MO_Quantization_DataType.md)，Model
Precision 见 [Model Precision](0450_x_Model_Precision.md)。

## 浮点格式

| 格式                    | 总位数       | 符号 | 指数    | 尾数 | 动态范围                                    | 精度（有效十进制位） |
| --------------------- | --------- | -- | ----- | -- | --------------------------------------- | ---------- |
| FP32                  | 32        | 1  | 8     | 23 | $\\sim10^{\\pm38}$                      | 约 7        |
| **TF32**（Nvidia）      | 19（存储 32） | 1  | 8     | 10 | 同 FP32                                  | 约 3        |
| **FP16**              | 16        | 1  | 5     | 10 | $6\\times10^{-5}\\sim 6.5\\times10^{4}$ | 约 3        |
| **BF16**（Brain Float） | 16        | 1  | **8** | 7  | **同 FP32**                              | 约 2        |
| **FP8 E4M3**          | 8         | 1  | 4     | 3  | $\\pm448$                               | 更低         |
| **FP8 E5M2**          | 8         | 1  | 5     | 2  | $\\pm57344$                             | 更低         |

表中七列：格式、总位数、符号、指数、尾数、动态范围、精度。

关键差异：

  - **FP16**：尾数多（精度高）但**指数只有 5 位，范围窄**——梯度很小会**下溢为 0**，激活很大会**上溢为
    inf**，训练需要 **Loss Scaling**；
  - **BF16**：**指数位与 FP32 相同**，范围一样大，只是精度更低（7 位尾数）。训练**几乎不需要 Loss
    Scaling**，因此成为大模型训练默认格式（A100 / H100 / TPU 支持）；
  - **FP8**：Hopper / Ada / Blackwell 支持；前向用 E4M3、梯度用 E5M2，需**逐张量缩放**，见
    [FP8 与 FP4 推理](1025_MO_Quantization_LLM_FP8FP4.md)。

## 混合精度训练（AMP）

思想：**大部分计算用低精度（快、省显存），关键部分保留 FP32（保稳定）**：

``` mermaid
flowchart LR
    M["FP32 主权重 master<br/>优化器状态 FP32"] --> C["转换为 BF16 / FP16 权重副本"]
    C --> F["前向 + 反向（低精度矩阵乘，FP32 累加）"]
    F --> G["低精度梯度"]
    G --> U["转 FP32，优化器更新主权重"]
    U --> M
```

图中：主权重与优化器状态保持 FP32；每步把权重转为低精度做前向和反向（Tensor Core 内部用 FP32 累加）；梯度转回 FP32
更新主权重。**FP32 主权重避免了"小更新被舍入吞掉"**（BF16 的 7 位尾数很难表示 $10^{-5}$ 级更新）。

### Loss Scaling（FP16 需要）

FP16 梯度容易下溢。把损失乘以放大系数 $S$ 再反向，梯度也被放大 $S$ 倍，更新前再除以 $S$：

$$ \\nabla\_\\theta(S\\cdot\\mathcal L)=S\\cdot\\nabla\_\\theta\\mathcal
L,\\qquad g=\\frac{1}{S}\\nabla\_\\theta(S\\cdot\\mathcal L) $$

其中：$S$ 是损失缩放系数（动态调整：无溢出则逐步增大，检测到 inf/NaN 则减半并跳过该步）；PyTorch 的
`GradScaler` 自动完成。BF16 不需要。

``` python
import torch
model = model.cuda()
opt = torch.optim.AdamW(model.parameters(), lr=1e-4)

# BF16：最常用，无需 scaler
with torch.autocast(device_type="cuda", dtype=torch.bfloat16):
    loss = model(x, y).loss
loss.backward(); opt.step(); opt.zero_grad()

# FP16：需要 GradScaler
scaler = torch.cuda.amp.GradScaler()
with torch.autocast(device_type="cuda", dtype=torch.float16):
    loss = model(x, y).loss
scaler.scale(loss).backward(); scaler.step(opt); scaler.update(); opt.zero_grad()
```

`autocast` 会自动把矩阵乘 / 卷积放低精度，而把 softmax、归一化、损失、归约等**数值敏感算子**保持 FP32。

## 推理精度

  - 默认 **BF16 / FP16** 加载（比 FP32 省一半显存、更快），见 [Transformers
    推理入门](0884_LM_Intro_TransformersInfer.md)；
  - 部分旧模型在 FP16 下激活溢出（大 logits、T5），改用 BF16 或 FP32；
  - 进一步量化到 INT8 / FP8 / INT4，见 [量化](0312_MO_Quantization.md)；
  - 不要让 BF16 模型"回转"FP16 而不检查溢出；
  - **确定性**：低精度加上并行规约顺序会带来微小数值差异，`temperature=0` 也可能不完全一致。

## 精度敏感的位置（建议保持高精度）

  - **Softmax / log-softmax / 交叉熵**：用 FP32 计算，见
    [交叉熵损失](0908_LM_Basics_CrossEntropy.md)；
  - **归一化的统计量**（均方 / 方差）：FP32，见 [RMSNorm](0891_LM_Basics_RMSNorm.md)；
  - **残差流累加**：长序列、深网络时用 BF16 可能累积误差，部分实现保留 FP32 残差；
  - **优化器状态与主权重**：FP32（或 8-bit + 动态缩放）；
  - **RoPE 的 cos / sin 表**：位置很大时 BF16 精度不足，用 FP32 计算再转换，见 [RoPE 与
    ALiBi](0896_LM_Basics_RoPE.md)；
  - **MoE 路由 logits**。

## 对比与建议

| 场景                    | 推荐                                |
| --------------------- | --------------------------------- |
| 训练（A100 / H100 / TPU） | **BF16 混合精度** + FP32 主权重          |
| 训练（V100 / T4 无 BF16）  | FP16 + Loss Scaling               |
| 追求更高吞吐（Hopper+）       | FP8 训练（Transformer Engine），注意稳定性  |
| 推理通用                  | BF16 / FP16，量化为 INT8 / FP8 / INT4 |
| 精度对比 / 调试数值 bug       | FP32 复现                           |

表中两列：场景、推荐。

## Reference

  - [Mixed Precision Training](https://arxiv.org/abs/1710.03740)
  - [A Study of BFLOAT16 for Deep Learning
    Training](https://arxiv.org/abs/1905.12322)
  - [FP8 Formats for Deep Learning](https://arxiv.org/abs/2209.05433)
  - [PyTorch AMP](https://pytorch.org/docs/stable/amp.html)
