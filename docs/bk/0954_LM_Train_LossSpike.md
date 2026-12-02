-----

| Title     | LM Train LossSpike                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:16Z`                                |
| Updated @ | `2026-12-02T10:46:16Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/954) |

-----

# Loss Spike 排查

训练大模型时，损失（Loss）偶尔会**突然飙升**（Loss
Spike）：有时几十步后恢复，有时直接发散。PaLM、OPT、BLOOM、LLaMA
的训练报告都提到过。**及时识别与处理 spike**能挽救数周的训练。属于 [LM
RoadMap](0858_LM_RoadMap.md)，曲线解读见
[损失曲线解读](0947_LM_Train_LossCurve.md)，稳定性手段见 [Train
Stability](0831_LM_Train_Stability.md)。

## 现象分类

| 类型                 | 表现                           | 严重性                                               |
| ------------------ | ---------------------------- | ------------------------------------------------- |
| **瞬时尖峰**           | loss 突然上升 0.1–几，数十到数百步内回到原轨迹 | 可容忍，记录即可                                          |
| **台阶式恶化**          | spike 后恢复到比之前更高的水平，需要很久才追回   | 中，损失效率                                            |
| **发散**             | loss 持续上升或 NaN               | 严重，必须回滚                                           |
| **无 loss 变化但下游变差** | 静默退化                         | 需要下游评测发现，见 [训练监控与排错](0952_LM_Train_Monitoring.md) |

表中三列：类型、表现、严重性。

## 常见根因

``` mermaid
flowchart TD
    S["Loss Spike"] --> D["数据：坏批次 / 重复长文本 / 乱码 / 分布突变"]
    S --> O["优化：学习率过大 / β2 过大导致二阶矩滞后 / ε 过小"]
    S --> A["架构：注意力 logits 增长 / 归一化位置 / 初始化"]
    S --> N["数值：低精度溢出 / loss scale / FP8 缩放"]
    S --> H["硬件与系统：静默数据损坏 SDC / 通信错误 / 节点故障后恢复不一致"]
```

图中：spike 的原因可分为数据、优化器、架构、数值、硬件五类，排查时逐类缩小。

### 1\. 数据问题

  - 某个批次包含**异常样本**：极长重复字符、乱码、二进制、异常多的特殊 token；
  - 数据分布突变：阶段切换、新来源上线、未打乱；
  - 文档边界错误（未去除重复拼接）；
  - **检查方法**：记录并回看 spike 对应步的批次内容（保存 batch id / 样本哈希），在其他 seed 下复现是否仍
    spike——若换数据后消失，基本是数据问题。

### 2\. 优化器相关

  - **Adam 的 $\\beta\_2$ 过大（0.999）**：二阶矩对突增梯度反应慢，更新 $\\hat
    m/\\sqrt{\\hat v}$ 突然很大 → 把 $\\beta\_2$ 降到 0.95（LLaMA）可显著缓解；
  - **$\\epsilon$ 过小**，在二阶矩接近 0 的参数上更新爆炸（BF16 下尤其）；
  - 学习率过高、预热不足、峰值 LR 与批大小不匹配，见 [学习率调度与预热](0942_LM_Train_LRSchedule.md)；
  - **梯度裁剪**阈值不当，见 [梯度裁剪与溢出](0953_LM_Train_GradClip.md)。

### 3\. 架构与内部状态

  - **注意力 logits 过大**：Q、K 范数逐渐增长，softmax 趋于 one-hot（"熵崩塌"），梯度尖锐 →
    **QK-Norm**；
  - **输出 logits 漂移**：加 **z-loss** $\\alpha\\log^2 Z$（$Z=\\sum e^{z}$）；
  - **残差流幅值 / 离群维度**增长：注意初始化、归一化、权重衰减；
  - 深层 Post-LN 更易不稳，见 [Pre-LN 与 Post-LN](0890_LM_Basics_PreLN.md)；
  - MoE 的路由不稳（专家塌缩），加负载均衡损失、路由 z-loss，见 [Train
    MoE](0828_LM_Train_MoE.md)。

### 4\. 数值问题

  - FP16 溢出；FP8 缩放因子失效；BF16 精度损失；
  - Loss scale 突变；
  - 非确定性内核导致的微小差异被放大。

### 5\. 系统与硬件

  - **静默数据损坏（SDC）**：个别 GPU 偶尔算错，几乎不可见，但会让 loss 异常；定位方法：重复同一批、比较各 rank /
    各卡的结果；
  - 节点故障后**恢复不完整**（优化器状态、数据位置错误），见
    [断点续训与容错](0951_LM_Train_Checkpoint.md)；
  - 通信错误（NCCL）导致梯度不一致。

## 排查流程

1.  **确认是 spike**：看 loss、梯度范数、学习率、loss scale 曲线，spike 是否伴随梯度范数突增？
2.  **定位时刻**：精确到步，取出该步前后若干步的**数据批、各层激活 / 梯度范数**；
3.  **回放**：从 spike 前的检查点重启，用**相同数据**——若复现 → 确定性问题（数据 / 数值 / 超参）；若不复现 →
    偶发（硬件 / 非确定性）；
4.  **换数据回放**（跳过那一批）——若消失 → 坏数据；
5.  **减小范围**：检查各层（`register_hook`）找到最先出现异常大值的层 / 参数；
6.  **对照基线**：同样配置的小模型是否也有 spike？

## 应对策略

| 策略                                  | 说明                                                         |
| ----------------------------------- | ---------------------------------------------------------- |
| **回滚 + 跳过数据**                       | 回到 spike 前 100–几百步的检查点，跳过出问题的批次（PaLM 做法：重启并跳过 200–500 个批次） |
| **降低学习率 / 重新预热**                    | 回滚后降低 LR 10–30%，短期预热恢复                                     |
| **降低 $\\beta\_2$ / 增大 $\\epsilon$** | 减弱二阶矩滞后                                                    |
| **QK-Norm、z-loss、logit soft-cap**   | 从架构层面抑制 logits 增长                                          |
| **权重衰减与参数范数监控**                     | 防止范数持续增长                                                   |
| **梯度裁剪 + 自动跳步**                     | 范数超过阈值 N 倍时跳过更新                                            |
| **数据侧**：过滤异常批、去重、混合更均匀、全局打乱         | 减少坏批                                                       |
| **BF16 / 更高精度关键路径**                 | 避免数值问题                                                     |
| **使用 μP / 更合理的初始化与缩放**              | 提升稳定性                                                      |
| **硬件检查**                            | 压测、剔除可疑 GPU，重复计算比对                                         |

表中两列：策略、说明。

## 自动化保护

``` python
# 简易 spike 保护：基于梯度范数的 EMA 阈值
ema, beta = None, 0.99
for step, batch in enumerate(loader):
    loss = model(**batch).loss; loss.backward()
    gn = torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0).item()
    ema = gn if ema is None else beta * ema + (1 - beta) * gn
    if gn > 10 * ema or not math.isfinite(gn):                  # 异常大
        log_bad_batch(step, batch); opt.zero_grad(set_to_none=True); continue    # 跳过该步更新并记录样本
    opt.step(); opt.zero_grad(set_to_none=True)
```

更强的方案：连续 $k$ 次异常则触发**自动回滚**到上一个检查点并调低 LR；全程把"跳过的批次 id"写入日志。

## 经验

  - 大模型出现少量瞬时 spike 是**常见的**，关键是能否**自行恢复**且不造成长期损伤；
  - **预防胜于治疗**：QK-Norm、$\\beta\_2=0.95$、BF16、梯度裁剪、数据清洗，往往能消除大部分 spike；
  - 保留**足够多的历史检查点**用于回滚，见 [断点续训与容错](0951_LM_Train_Checkpoint.md)；
  - 在 **小模型上用更激进的 LR 做"压力测试"**，检验配方的稳定裕度，见
    [小模型消融实验](0939_LM_Train_Ablation.md)。

## Reference

  - [PaLM: Scaling Language Modeling with
    Pathways](https://arxiv.org/abs/2204.02311)
  - [Small-scale proxies for large-scale Transformer training
    instabilities](https://arxiv.org/abs/2309.14322)
  - [Spike No More: Stabilizing the Pre-training of Large Language
    Models](https://arxiv.org/abs/2312.16903)
  - [OPT-175B
    Logbook](https://github.com/facebookresearch/metaseq/blob/main/projects/OPT/chronicles/OPT175B_Logbook.pdf)
