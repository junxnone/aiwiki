-----

| Title     | ML Tasks TimeSeries Deep SSMvsTransformer              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:59:48Z`                                 |
| Updated @ | `2026-12-03T03:59:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1285) |

-----

# SSM 与 Transformer 的取舍

**状态空间模型（S4、S5、Mamba）**与 **Transformer** 是当前序列建模的两条主线。SSM
以**线性复杂度和常数推理状态**挑战 Transformer 的
$O(L^2)$；Transformer
则凭**全局注意力、成熟生态与规模化经验**稳居主流。对时间序列而言，选哪个并不是"谁更先进"，而是取决于序列长度、任务类型、部署约束与数据量。结构细节见
[S4](0642_ML_Tasks_TimeSeries_Deep_S4.md)、[Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)、[S5
与
LRU](1284_ML_Tasks_TimeSeries_Deep_S5LRU.md)、[Transformer](0229_ML_Transformer.md)。

## 机制对比

| 维度      | Transformer                      | SSM（Mamba 等）                  |
| ------- | -------------------------------- | ----------------------------- |
| 信息交互    | **显式两两比较**（注意力）：任意两点直接相连         | **压缩到固定大小状态**，按顺序更新           |
| 训练复杂度   | $O(L^2 d)$（可 FlashAttention 降显存） | $O(L,d,N)$ 线性，并行扫描            |
| 推理每步    | $O(L,d)$（KV 缓存随 $L$ 增长）          | $O(d,N)$ **常数**               |
| 推理内存    | KV 缓存 $O(L,d)$                   | 状态 $O(d,N)$ 常数                |
| 长序列     | 受 $L^2$ 限制，需 patch/稀疏            | 天然适合超长                        |
| 精确回忆    | **强**（可精确检索任意历史点）                | 状态有限，对"逐字回忆"较弱                |
| 内容依赖    | 注意力权重输入依赖                        | Mamba 选择性使 $\\Delta,B,C$ 输入依赖 |
| 外推到更长序列 | 位置编码限制，需特殊处理                     | 常可平滑外推                        |
| 生态与规模化  | 成熟，大量预训练模型与工具                    | 较新，工具与基础模型较少                  |
| 可并行性    | 高                                | 训练高（扫描），实现复杂度较高               |

关键直觉：Transformer 把**全部历史原样保存**并按需查询（"开卷"），SSM
把历史**压缩进状态**（"闭卷"）。压缩越有效，节省越大；压缩丢失的信息无法恢复。

``` mermaid
flowchart TD
    Q["任务与约束"] --> A{"序列长度 L"}
    A -- "较短 数百以内" --> B["Transformer 与线性模型均可 常选 patch 化"]
    A -- "很长 上万或流式" --> C{"需要精确长程回忆吗"}
    C -- "是" --> D["Transformer 加 稀疏或检索 或 混合模型"]
    C -- "否 趋势与周期为主" --> E["SSM 递归推理"]
    B --> F{"部署"}
    F -- "边缘端 低延迟" --> G["小型线性 SSM 或 CNN"]
    F -- "云端 预训练基础模型" --> H["Transformer 为主"]
```

图中：按序列长度、回忆需求、部署环境依次决策。结论：**长序列/流式/边缘端倾向 SSM；需要精确检索与大规模预训练倾向
Transformer；中短序列二者差异不大。**

## 在时间序列上的证据

| 观察                                 | 说明                                                                                                                          |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| LTSF（回看 96\~720）                   | 序列不长，patch Transformer、线性、MLP、Mamba 变体的差距**很小**，见 [MLP 与 Transformer 之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md) |
| Mamba 类时序模型（S-Mamba、TimeMachine 等） | 以更低显存/时间达到与 Transformer **相当**的精度，优势随 $L$ 增长而放大                                                                             |
| 超长序列（Long Range Arena、高频传感器）       | SSM 显著优于未优化的 Transformer                                                                                                    |
| **变量数很大时**                         | 对变量维度也可用 Mamba 双向扫描，但**变量间无自然顺序**，SSM 的顺序假设不合理，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)          |
| 零样本基础模型                            | 目前主流是 Transformer（Chronos、TimesFM、Moirai），SSM 基础模型较少，见 [基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)                   |
| 精确回忆类任务                            | 异常检测需要比对历史模式时，注意力有优势                                                                                                        |

## 混合与折中

| 方案              | 做法                                                                                                   |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| **混合架构**        | 多层 SSM + 少量注意力层（Jamba 等），取两者所长                                                                       |
| **滑窗注意力 + SSM** | 近处精确、远处压缩                                                                                            |
| **patch 化**     | 无论哪种骨架，先缩短序列，见 [Token 化 点 token patch token 变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md) |
| **线性注意力**       | 保持注意力形式，降低复杂度                                                                                        |
| **知识蒸馏**        | 用 Transformer 教师训练 SSM 学生，用于部署                                                                       |

## 如何选择

1.  **默认从简单开始**：线性/MLP 基线，见 [岭回归与
    SVR](1259_ML_Tasks_TimeSeries_ML_RidgeSVR.md)；
2.  **序列短（≤ 1k）**：patch 化 Transformer 或线性，SSM 无明显收益；
3.  **序列长（≥ 数千）、流式、低延迟**：SSM（或 RNN）；
4.  **需要预训练迁移与零样本**：用现成的 Transformer 基础模型，见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)；
5.  **多变量关系复杂**：变量 token + 注意力（iTransformer）；
6.  **工程成熟度**：Transformer 工具链（导出、量化、部署）更完善，见 [OpenVINO
    部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)；
7.  **公平对比**：对齐参数量、训练预算、回看长度，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
8.  总复杂度与延迟的实测建议见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)。

## 测一下再决定

``` python
import time, torch

def bench(model, L, d_in=7, bs=32, steps=20):
    x = torch.randn(bs, L, d_in).cuda(); model = model.cuda().eval()
    torch.cuda.reset_peak_memory_stats()
    with torch.no_grad():
        for _ in range(3): model(x)
        torch.cuda.synchronize(); t = time.time()
        for _ in range(steps): model(x)
        torch.cuda.synchronize()
    return (time.time() - t) / steps * 1000, torch.cuda.max_memory_allocated() / 2**20

for L in [96, 512, 2048, 8192]:
    print(L, "transformer", bench(tf_model, L), "ssm", bench(ssm_model, L))
# 观察：随 L 增大，Transformer 的时间/显存呈二次增长，SSM 近似线性
```

## Reference

  - [Gu & Dao, Mamba: Linear-Time Sequence Modeling with Selective State
    Spaces (2023, arXiv 2312.00752)](https://arxiv.org/abs/2312.00752)
  - [Wang et al., Is Mamba Effective for Time Series Forecasting?
    (S-Mamba, 2024, arXiv 2403.11144)](https://arxiv.org/abs/2403.11144)
  - [Ahamed & Cheng, TimeMachine: A Time Series is Worth 4 Mambas for
    Long-term Forecasting (2024,
    arXiv 2403.09898)](https://arxiv.org/abs/2403.09898)
  - [Lieber et al., Jamba: A Hybrid Transformer-Mamba Language Model
    (2024, arXiv 2403.19887)](https://arxiv.org/abs/2403.19887)
  - [Tay et al., Long Range Arena (ICLR 2021,
    arXiv 2011.04006)](https://arxiv.org/abs/2011.04006)
