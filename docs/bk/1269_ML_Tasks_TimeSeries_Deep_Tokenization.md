-----

| Title     | ML Tasks TimeSeries Deep Tokenization                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:47:51Z`                                 |
| Updated @ | `2026-12-03T03:47:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1269) |

-----

# Token 化 点 token patch token 变量 token

Transformer 处理的单位是 **token**。自然语言有天然的词/子词，时间序列没有——\*\*"一个 token
应该是什么"\*\*是时序 Transformer
设计的第一个关键选择，它决定了序列长度、计算量、能捕捉的模式与归纳偏置。三种主流粒度：**点
token**（每个时间步）、**patch token**（一段连续时间）、**变量 token**（一条完整变量序列）。模型见
[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)、[iTransformer](0639_ML_Tasks_TimeSeries_Deep_iTransformer.md)，Transformer
基础见 [Transformer](0229_ML_Transformer.md)。

## 三种粒度

``` mermaid
flowchart TD
    S["多变量序列 T 步 乘 C 变量"] --> P["点 token 每个时间步一个 token 长度 T"]
    S --> A["patch token 每 P 步一个 token 长度 T 除以 P 每变量单独"]
    S --> V["变量 token 每个变量一个 token 长度 C"]
    P --> E1["Informer Autoformer"]
    A --> E2["PatchTST Moirai Chronos"]
    V --> E3["iTransformer"]
```

图中：同一份多变量序列的三种切分方式。结论：粒度从点到 patch 到变量，**token 数量递减，每个 token 承载的信息递增**。

| 粒度              | token 数    | 单个 token 含义  | 注意力建模的关系        | 代表                                                                |
| --------------- | ---------- | ------------ | --------------- | ----------------------------------------------------------------- |
| **点 token**     | $T$        | 某时刻所有变量的向量   | **时间步之间**       | Informer、Autoformer、FEDformer                                     |
| **patch token** | $T/P$（每变量） | 一段 $P$ 步的子序列 | **子序列之间**（局部形状） | PatchTST、TimesFM、Moirai、TimeGPT-ish                               |
| **变量 token**    | $C$        | 一条变量的整个历史    | **变量之间**的依赖     | iTransformer、TimeXer                                              |
| 量化 token（离散）    | $T$        | 把数值**量化为词表** | 语言模型式           | Chronos                                                           |
| 频域 token        | 频率分量数      | 傅里叶/小波系数     | 频率之间            | FreTS、FEDformer，见 [FreTS](0673_ML_Tasks_TimeSeries_Deep_FreTS.md) |

## 点 token 的问题

自注意力复杂度
$O(T^2)$，且**单个时间点缺乏语义**（一个数值本身不像一个单词有意义），注意力在点对点之间计算相关，难以捕捉局部形状（如"尖峰""上升段"），并且容易被噪声主导。LTSF
中许多 Transformer 因此不如线性模型，见
[DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)、[MLP 与 Transformer
之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。

## Patch token

**Patch**：把长度 $T$ 的单变量序列切成长度 $P$、步长 $S$ 的子序列，共

$$ N=\\Bigl\\lfloor\\frac{T-P}{S}\\Bigr\\rfloor+2 $$

个 patch（末端按 $S$ 重复补齐）。每个 patch 经线性层投影为 $d$ 维 token，再加位置编码输入 Transformer。

其中：

  - $T$：回看窗口；$P$：patch 长度（如 16）；$S$：步长（如 8，$S\<P$ 则重叠）；
  - $N$：token 数，注意力复杂度从 $O(T^2)$ 降到约 $O((T/S)^2)$；
  - 例：$T=512,\\ P=16,\\ S=8$ → $N=64$，序列缩短 8 倍，可以**用更长的回看窗口**，见
    [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)。

| Patch 的好处 | 说明                                                                                                                            |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 降低计算      | token 数下降，注意力 $O(N^2)$                                                                                                        |
| **局部语义**  | 一个 patch 包含局部形状，类似"词"                                                                                                         |
| 保留局部信息    | 线性投影保留 patch 内细节                                                                                                              |
| 更长历史      | 同样算力看更多时间                                                                                                                     |
| 适配预训练     | 基础模型大量采用 patch 化，见 [基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)、[MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md) |

选择：$P$ 太大丢失细节，太小失去语义；通常 8\~64，由数据采样率与周期决定。

## 变量 token（Inverted）

**iTransformer** 将每个变量**整条回看序列**（长度 $T$）经线性层嵌入为一个 token，共 $C$ 个 token：

  - **注意力作用于变量之间**，学习多变量相关性；
  - **前馈网络（FFN）作用于单个变量的时间表示**，学习该变量的时间模式；
  - 适合变量数多且彼此关联的场景（如大量传感器、交通检测点）；
  - 变量数极大时 token 数 $C$ 大，注意力 $O(C^2)$ 成本上升。

通道独立 vs 混合的对比见
[通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)。

## 位置信息与嵌入

| 嵌入                       | 作用                                                                       |
| ------------------------ | ------------------------------------------------------------------------ |
| 位置编码（正弦 / 可学习 / 旋转 RoPE） | 区分 token 顺序                                                              |
| **时间戳嵌入**（月、周、小时）        | 注入日历信息                                                                   |
| 变量/通道嵌入                  | 区分变量身份                                                                   |
| 静态协变量嵌入                  | 序列级信息                                                                    |
| 数值缩放（RevIN）              | 对每条序列归一化后再 token 化，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |

## 离散化 token（Chronos 风格）

另一条路线：把连续值经**缩放 + 量化**映射到有限词表，将预测转成语言模型的**下一个 token
预测**，用交叉熵训练并采样得到概率预测，见
[Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md)。优点是沿用 LLM
架构与训练范式；缺点是量化带来精度上限。对比：

| 方案         | 输入          | 输出           | 损失                                                                                      |
| ---------- | ----------- | ------------ | --------------------------------------------------------------------------------------- |
| patch + 连续 | 连续 patch 向量 | 连续（点/分位数/分布） | MSE / pinball / NLL，见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md) |
| 量化 token   | 离散 id       | 词表上的概率       | 交叉熵                                                                                     |

## 代码

``` python
import torch, torch.nn as nn

class PatchEmbed(nn.Module):
    def __init__(self, patch_len=16, stride=8, d_model=128):
        super().__init__()
        self.patch_len, self.stride = patch_len, stride
        self.proj = nn.Linear(patch_len, d_model)
    def forward(self, x):                                   # x: (B, C, T) 通道独立
        x = nn.functional.pad(x, (0, self.stride), mode="replicate")
        patches = x.unfold(-1, self.patch_len, self.stride)  # (B, C, N, P)
        return self.proj(patches)                            # (B, C, N, d)

class VariateEmbed(nn.Module):
    def __init__(self, lookback, d_model=128):
        super().__init__()
        self.proj = nn.Linear(lookback, d_model)
    def forward(self, x):                                   # x: (B, T, C)
        return self.proj(x.transpose(1, 2))                 # (B, C, d)：变量 token
```

## 选择建议

1.  单变量/弱相关多变量、需要长历史：**patch + 通道独立**；
2.  多变量强相关、变量数适中：\*\*变量 token（iTransformer）\*\*或 patch + 通道混合；
3.  零样本基础模型：patch 或量化 token，见 [零样本评估与基准
    GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)；
4.  点 token 仅在序列很短或需要逐点输出时考虑；
5.  复杂度对比见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)。

## Reference

  - [Nie et al., A Time Series is Worth 64 Words: Long-term Forecasting
    with Transformers (ICLR 2023,
    arXiv 2211.14730)](https://arxiv.org/abs/2211.14730)
  - [Liu et al., iTransformer: Inverted Transformers Are Effective for
    Time Series Forecasting (ICLR 2024,
    arXiv 2310.06625)](https://arxiv.org/abs/2310.06625)
  - [Ansari et al., Chronos: Learning the Language of Time Series (2024,
    arXiv 2403.07815)](https://arxiv.org/abs/2403.07815)
  - [Woo et al., Unified Training of Universal Time Series Forecasting
    Transformers (Moirai, ICML 2024,
    arXiv 2402.02592)](https://arxiv.org/abs/2402.02592)
