-----

| Title     | LM Train GradClip                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:12Z`                                |
| Updated @ | `2026-12-02T10:46:12Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/953) |

-----

# 梯度裁剪与溢出

训练中梯度偶尔会异常变大（梯度爆炸），或在低精度下**溢出 / 下溢**。\*\*梯度裁剪（Gradient
Clipping）\*\*限制更新幅度，几乎是大模型训练的标配；**溢出处理**则保证 FP16 / BF16 /
FP8 的数值安全。属于 [LM RoadMap](0858_LM_RoadMap.md)，反向传播见
[反向传播与梯度](0914_LM_Basics_Backprop.md)，精度见 [混合精度 FP16
BF16](0916_LM_Basics_MixedPrecision.md)。

## 梯度裁剪

### 按全局范数裁剪（最常用）

把所有参数的梯度当作一个向量，若其 $L\_2$ 范数超过阈值 $c$，就整体按比例缩小：

$$ \\mathbf g\\leftarrow \\mathbf g\\cdot\\min\\Big(1,\\
\\frac{c}{\\lVert\\mathbf g\\rVert\_2}\\Big),\\qquad \\lVert\\mathbf
g\\rVert\_2=\\sqrt{\\sum\_{p}\\lVert g\_p\\rVert\_2^2} $$

其中：$\\mathbf g$ 是所有参数梯度拼成的向量；$c$ 是裁剪阈值（大模型通常 **1.0**）；$\\lVert\\mathbf
g\\rVert\_2$ 是全局范数；乘子 $\\le 1$ 保证**只缩小、不改变方向**。

``` python
total_norm = torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)    # 返回裁剪前的范数，记录它！
opt.step()
```

### 其他方式

| 方式              | 做法                  | 说明                              |
| --------------- | ------------------- | ------------------------------- |
| **按值裁剪**        | 每个元素夹到 $\[-c,c\]$   | 会改变梯度方向，少用                      |
| **按层 / 参数范数裁剪** | 各参数分别按范数裁剪          | 如 LAMB、AGC（自适应梯度裁剪，按梯度 / 参数范数比） |
| **自适应阈值**       | 阈值随历史梯度范数滑动统计调整     | 对不同阶段更稳健                        |
| **跳过更新**        | 梯度范数 / 损失异常大时直接跳过该步 | 用于处理坏数据批                        |

## 为什么大模型需要裁剪

  - 偶发的**坏批次**（异常长文本、乱码、重复数据）会产生巨大梯度；
  - Adam 的 $v\_t$ 在 $\\beta\_2$ 较大时对突增梯度响应慢，更新 $\\hat m/\\sqrt{\\hat v}$
    可能很大；
  - 深层网络中梯度可能呈指数放大；
  - 裁剪把一次异常更新的破坏**限制在一个步长内**，防止 loss spike 演化为发散，见 [Loss Spike
    排查](0954_LM_Train_LossSpike.md)。

## 观察与调参

  - **记录裁剪前的梯度范数**。正常训练中，范数在一个稳定量级（例如 0.1–1）缓慢变化；
  - 如果**每一步都被裁剪**（范数长期 \> $c$），说明阈值过小，实际变成了"归一化梯度"，降低了有效学习率——应调大 $c$
    或检查原因；
  - 如果几乎从不触发，阈值可能偏大；仍保留作为保险；
  - 预热初期梯度范数通常较大，随后下降；
  - 配合 **QK-Norm、z-loss、合理的 $\\beta\_2$**（0.95）一起使用，见 [Train
    Stability](0831_LM_Train_Stability.md)。

分布式：FSDP / ZeRO
下梯度是分片的，需要使用对应框架的**全局范数**实现（`FSDP.clip_grad_norm_`、DeepSpeed
配置 `gradient_clipping`），不能在每卡本地裁剪，见 [数据并行与 ZeRO
FSDP](0949_LM_Train_ZeROFSDP.md)。

## 数值溢出与下溢

**溢出（Overflow）**：数值超出表示范围变成 `inf`；**下溢（Underflow）**：太小被舍入为 0。

| 格式       | 风险                                                          | 对策                                                  |
| -------- | ----------------------------------------------------------- | --------------------------------------------------- |
| **FP16** | 范围窄（最大 65504，最小正规数 $6\\times10^{-5}$）：激活 / logits 易溢出，梯度易下溢 | **Loss Scaling**（动态缩放，遇 inf / NaN 减半并跳过步）；关键算子 FP32 |
| **BF16** | 范围同 FP32，不易溢出；精度低（7 位尾数），小更新可能被舍入吞掉                         | FP32 主权重、FP32 累加归约；保持残差流精度                          |
| **FP8**  | 范围很窄（E4M3 最大 448）                                           | **逐张量缩放**（延迟缩放 / 当前缩放）、amax 历史、关键层保持高精度             |

表中三列：格式、风险、对策。

常见溢出来源：

1.  **注意力 logits** $QK^\\top$ 过大 → softmax 饱和：QK-Norm、缩放
    $1/\\sqrt{d\_k}$、softmax 用 FP32；
2.  **输出 logits 过大** → 交叉熵 inf：z-loss、logit soft-capping、FP32 交叉熵，见
    [交叉熵损失](0908_LM_Basics_CrossEntropy.md)；
3.  **残差流幅值累积**：Pre-LN 深层、缩放初始化，见 [Pre-LN 与
    Post-LN](0890_LM_Basics_PreLN.md)；
4.  **MoE 路由 logits**；
5.  **优化器 $\\epsilon$ 过小**（BF16 下 $10^{-8}$ 被忽略）：用 $10^{-5}$ 左右。

## 检测与处理

``` python
# 1. 梯度有限性检查（FP16 的 GradScaler 会自动跳过 inf/NaN 步）
scaler.scale(loss).backward(); scaler.unscale_(opt)
gn = torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
if not torch.isfinite(gn):                      # 非有限范数 → 跳过本步，记录
    opt.zero_grad(set_to_none=True); skipped += 1; continue
scaler.step(opt); scaler.update()

# 2. 找到溢出的层
for n, p in model.named_parameters():
    if p.grad is not None and not torch.isfinite(p.grad).all(): print("bad grad:", n)
```

  - 统计"被跳过的步数 / 裁剪次数"，持续增长是不稳定信号；
  - 回滚策略：连续多步 NaN 时回到最近检查点并降低 LR，见
    [断点续训与容错](0951_LM_Train_Checkpoint.md)；
  - FP16 训练中 **loss scale 持续下降到很小** 说明模型不稳定，应换 BF16。

## 推理中的溢出

  - 某些模型（T5、旧版 LLaMA 变体）在 FP16 推理下激活溢出 → 输出乱码 / NaN，改用 BF16 或 FP32；
  - 量化推理需关注**离群激活**（大幅值通道），见
    [SmoothQuant](1023_MO_Quantization_LLM_SmoothQuant.md)；
  - 长上下文的 softmax 在低精度下损失精度。

## 小结

1.  默认：**全局范数裁剪，阈值 1.0**，并记录裁剪前范数；
2.  使用 **BF16**，避免 Loss Scaling 的复杂度；
3.  注意力 / 输出层的数值稳定手段（QK-Norm、z-loss）；
4.  有异常监控与自动恢复，见 [训练监控与排错](0952_LM_Train_Monitoring.md)。

## Reference

  - [On the difficulty of training recurrent neural
    networks（梯度裁剪）](https://arxiv.org/abs/1211.5063)
  - [Mixed Precision Training](https://arxiv.org/abs/1710.03740)
  - [Small-scale proxies for large-scale Transformer training
    instabilities](https://arxiv.org/abs/2309.14322)
  - [PyTorch
    clip\_grad\_norm\_](https://pytorch.org/docs/stable/generated/torch.nn.utils.clip_grad_norm_.html)
