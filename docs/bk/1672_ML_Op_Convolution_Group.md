-----

| Title     | ML Op Convolution Group                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:20:33Z`                                 |
| Updated @ | `2026-12-07T14:56:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1672) |

-----

# 分组卷积与通道混洗

分组卷积把通道划分成若干组，各组独立卷积，计算量和参数量降低为原来的 $1/g$。但组间没有信息交流，通道混洗（Channel
Shuffle）补上了这个缺口，二者构成了 ShuffleNet 的核心。

## 分组卷积

输入 $C\_{in}$ 通道分成 $g$ 组，每组 $C\_{in}/g$ 个通道，各自产生 $C\_{out}/g$ 个输出通道，再拼接：

$$ \\text{Params}=K^2\\cdot\\frac{C\_{in}}{g}\\cdot C\_{out} $$

其中：

  - $K$：核大小；$C\_{in},C\_{out}$：输入输出通道数；$g$：分组数
  - $g=1$ 为标准卷积；$g=C\_{in}$ 时每个通道单独卷积，即
    [深度可分离卷积](1668_ML_Op_Convolution_Depthwise.md) 中的
    Depthwise 卷积

历史：AlexNet 为了在两块 GPU 上放下模型而使用分组卷积；ResNeXt
把它作为“基数（cardinality）”这一新维度，在相同计算量下提升精度；MobileNet、ShuffleNet
用它降低开销。

## 组间信息隔离的问题

如果连续堆叠多个分组卷积，某个输出通道只来自一部分输入通道，信息被隔离在组内，削弱表示能力。

## 通道混洗

把输出通道均匀打散后再送入下一层分组卷积，使下一层的每一组都包含来自上一层所有组的通道：

``` mermaid
flowchart LR
    subgraph 输出通道 g=3
    A1[组1: 1 2 3] --- A2[组2: 4 5 6] --- A3[组3: 7 8 9]
    end
    A1 --> S[reshape g x n -> 转置 -> 展平]
    A2 --> S
    A3 --> S
    S --> B["1 4 7 | 2 5 8 | 3 6 9"]
```

图中：把通道按 (组数, 每组通道数) 重排成矩阵，转置再展平，则每个新组都含各旧组的一个通道。

``` python
def channel_shuffle(x, groups):
    b, c, h, w = x.shape
    x = x.view(b, groups, c // groups, h, w).transpose(1, 2).contiguous()
    return x.view(b, c, h, w)
```

这个操作无参数、几乎无计算，只是内存重排，可微，可以与其他层端到端训练。

## ShuffleNet 单元

ShuffleNet V1：1×1 分组卷积 → 通道混洗 → 3×3 Depthwise 卷积 → 1×1 分组卷积，外加残差连接。

ShuffleNet V2 提出了考虑真实速度的四条指南：

| 准则 | 含义                  |
| -- | ------------------- |
| G1 | 输入输出通道相等时内存访问成本最低   |
| G2 | 过多分组会增加内存访问成本       |
| G3 | 网络碎片化（多分支）降低并行度     |
| G4 | 逐元素操作（ReLU、Add）不可忽视 |

表中四条准则说明：FLOPs 不是速度的可靠代理，应关注访存与并行度。因此 V2 去掉了分组 1×1 卷积，改用通道分割（channel
split）。

## 对比 MobileNet

| 网络                                                              | 核心结构                  | 特点           |
| --------------------------------------------------------------- | --------------------- | ------------ |
| MobileNet V1                                                    | Depthwise + Pointwise | 简单           |
| [MobileNet](0045_ML_Tasks_Image_Classification_MobileNet.md) V2 | 倒残差 + 线性瓶颈            | 精度更高         |
| ShuffleNet                                                      | 分组 1×1 + 通道混洗         | 低 FLOPs 下精度好 |

## Reference

  - [Zhang et al., ShuffleNet](https://arxiv.org/abs/1707.01083)
  - [Ma et al., ShuffleNet V2](https://arxiv.org/abs/1807.11164)
  - [Xie et al., ResNeXt](https://arxiv.org/abs/1611.05431)
