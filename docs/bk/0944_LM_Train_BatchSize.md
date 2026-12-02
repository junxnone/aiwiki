-----

| Title     | LM Train BatchSize                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:52Z`                                |
| Updated @ | `2026-12-02T13:22:16Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/944) |

-----

# 批大小与梯度累积

**批大小（Batch Size）** 决定每次参数更新使用多少样本（token）。大模型预训练的全局批大小常达**数百万
token**。受限于显存，通常用**梯度累积**把多个小批次的梯度叠加后再更新一次。属于 [LM
RoadMap](0858_LM_RoadMap.md)，学习率配合见
[学习率调度与预热](0942_LM_Train_LRSchedule.md)。

## 几个"批大小"概念

| 名称                      | 含义                                                                         |
| ----------------------- | -------------------------------------------------------------------------- |
| **微批大小（micro-batch）**   | 单卡单次前向 / 反向处理的序列数，受显存限制                                                    |
| **梯度累积步数 $A$**          | 累积 $A$ 个微批的梯度后才更新一次                                                        |
| **数据并行度 $N\_{dp}$**     | 参与数据并行的 GPU / 副本数                                                          |
| **全局批大小（global batch）** | $B\_{\\text{global}}=b\_{\\text{micro}}\\times A\\times N\_{dp}$（序列数）      |
| **批 token 数**           | $B\_{\\text{tok}}=B\_{\\text{global}}\\times T$（$T$ 为序列长度），大模型常用 token 数描述 |

全局批 token 数的典型值：GPT-3 约 3.2M，LLaMA-2 4M，LLaMA-3-405B 约 16M（逐步放大）。

## 梯度累积

``` python
accum = 8
opt.zero_grad()
for i, batch in enumerate(loader):
    loss = model(**batch).loss / accum              # 除以累积步数，使累积梯度等价于大批平均
    loss.backward()                                 # 梯度累加到 .grad
    if (i + 1) % accum == 0:
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        opt.step(); sched.step(); opt.zero_grad()
```

要点：

  - **除以累积步数**，保证梯度尺度与大批一致；
  - **按 token 数归一化**：变长序列、SFT 中有 mask 时，各微批有效 token 数不同，应对**整个累积窗口内的总
    token 数**归一化，否则长样本权重失衡（HF 在 2024 年修正过此 bug）：

$$ \\mathcal
L=\\frac{\\sum\_{k=1}^{A}\\sum\_{t\\in\\text{valid}*k}\\ell*{k,t}}{\\sum\_{k=1}^{A}|\\text{valid}\_k|}
$$

其中：$\\ell\_{k,t}$ 是微批 $k$ 第 $t$ 个有效 token 的损失；$|\\text{valid}\_k|$
是该微批有效 token 数；分母是整个累积窗口的有效 token 总数；

  - 分布式时只在最后一次累积才同步梯度（DDP 的 `no_sync()` / FSDP 的 `no_sync`），避免每个微批都做
    AllReduce；
  - 激活显存只与**微批**相关，因此累积是用时间换显存。

## 批大小对训练的影响

  - **梯度噪声**：批越大，梯度估计越准，噪声越小；
  - **临界批大小（Critical Batch
    Size）**：低于它时，增大批大小几乎线性减少所需步数（"完美缩放"）；超过它后收益递减，只增加算力浪费。临界批随训练进行、损失降低而**增大**，所以大模型常**逐步增大批大小（batch
    size warmup / ramp-up）**；
  - **学习率缩放**：批变大时需要增大学习率：线性缩放 $\\eta\\propto B$（SGD）；Adam 常用平方根缩放
    $\\eta\\propto\\sqrt B$；
  - 过小批：噪声大、硬件利用率低；过大批：泛化变差、需要更长预热。

## 批大小预热

训练初期用小批、逐渐增大到目标批（LLaMA-3：4M → 8M → 16M token）。好处：

  - 初期梯度噪声大但信号强，小批即可高效前进；
  - 后期需要更大批降低噪声。

## 与并行策略的关系

全局批固定时，增大模型并行度（张量 / 流水线）会**减少数据并行度**，则需要更大的 $A$
来保持全局批；流水线并行需要足够多微批来填满流水线（减小"气泡"），见
[张量并行与流水线并行](0950_LM_Train_TPPP.md)：

$$ \\text{气泡比例}\\approx\\frac{p-1}{m} $$

其中：$p$ 是流水线阶段数；$m$ 是微批数；$m\\gg p$ 时气泡可忽略。

## 实用建议

1.  先确定**目标全局批 token 数**（预训练常 1M–16M），再反推微批与累积步数；
2.  在显存允许范围内**尽量增大微批**（提高 GPU 利用率），累积步数尽量小；
3.  微调常用全局批 16–128 个序列；
4.  批变化时同步调整学习率与预热；
5.  记录"每步 token 数"和"已见 token 数"，以便与 Scaling Law 对照，见 [Scaling Law
    与算力预算](0931_LM_Train_ScalingLaw.md)；
6.  变长序列用**打包**避免有效批大小波动，见 [数据 Tokenize
    与打包](0930_LM_Train_DataPacking.md)；
7.  梯度累积与**BatchNorm** 不兼容（LLM 用 LayerNorm / RMSNorm，无此问题）。

## 命令示例

``` bash
# Hugging Face Trainer / TRL：
#   per_device_train_batch_size=2  gradient_accumulation_steps=16  → 8 卡全局批 = 2×16×8 = 256 序列
accelerate launch --num_processes 8 train.py --per_device_train_batch_size 2 --gradient_accumulation_steps 16
# DeepSpeed 配置里 train_batch_size 必须等于 micro_batch × accum × world_size
```

## Reference

  - [An Empirical Model of Large-Batch
    Training](https://arxiv.org/abs/1812.06162)
  - [Accurate, Large Minibatch SGD](https://arxiv.org/abs/1706.02677)
  - [Fixing Gradient Accumulation - Hugging
    Face](https://huggingface.co/blog/gradient_accumulation)
  - [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783)
