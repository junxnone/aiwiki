-----

| Title     | MO Pruning CNN                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:46:50Z`                                 |
| Updated @ | `2026-12-07T14:46:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1748) |

-----

# CNN 结构化剪枝

剪枝通过去除网络中不重要的权重来减小模型、加速推理。分为非结构化剪枝（剪单个权重，产生稀疏矩阵）和结构化剪枝（剪整个通道/滤波器/层，得到真正更小的稠密网络）。后者在通用硬件上能直接获得加速，是
CNN 部署中最实用的剪枝方式。半结构化稀疏见 [2:4 稀疏](0813_MO_Pruning_Sparse24.md)。

## 非结构化 vs 结构化

| 类型          | 做法                    | 压缩            | 加速                            |
| ----------- | --------------------- | ------------- | ----------------------------- |
| 非结构化        | 把单个权重置零，得到稀疏矩阵        | 压缩率高（90%+ 稀疏） | 需要稀疏计算库或专用硬件，通用 CPU/GPU 几乎无加速 |
| 半结构化（N:M）   | 每 M 个权重中保留 N 个（如 2:4） | 50%           | Ampere 之后 GPU 稀疏张量核有约 2× 加速   |
| 结构化（通道/滤波器） | 删除整个滤波器及其对应的下一层输入通道   | 视比例           | 直接得到更小的稠密网络，所有硬件受益            |

表中结构化剪枝是“真正能加速”的选择。

## 结构化剪枝流程

``` mermaid
flowchart LR
    A[预训练模型] --> B["评估通道重要性"]
    B --> C["剪掉不重要的通道 (按比例/全局阈值)"]
    C --> D[微调恢复精度]
    D --> E{"满足精度/速度?"}
    E -- 否 --> B
    E -- 是 --> F[导出紧凑模型]
```

图中：评估重要性、剪枝、微调为一轮，通常迭代进行（迭代式剪枝），逐步提高剪枝率，避免一次剪太多导致无法恢复。

## 通道重要性准则

| 准则         | 思路                                                                                                               |
| ---------- | ---------------------------------------------------------------------------------------------------------------- |
| 权重范数       | 滤波器 L1 / L2 范数小则不重要（Li 等，Pruning Filters）                                                                        |
| BN 缩放因子    | 训练时对 BN 的 $\\gamma$ 加 L1 稀疏正则，$\\gamma$ 接近 0 的通道被剪（Network Slimming，见 [BatchNorm](0614_ML_Op_Norm_BatchNorm.md)） |
| 激活 / 输出稀疏度 | 输出特征图大多为 0 的通道（APoZ）                                                                                             |
| 一阶泰勒 / 梯度  | 去掉该通道引起的损失变化估计：$                                                                                                 |
| 几何/冗余      | 滤波器之间相似度高（FPGM，去掉最接近几何中位数的）                                                                                      |

表中为常见准则。Network Slimming 的稀疏训练目标：

$$ \\mathcal L=\\mathcal
L\_{task}+\\lambda\\sum\_{\\gamma\\in\\Gamma}|\\gamma| $$

其中：

  - $\\mathcal L\_{task}$：原任务损失；$\\Gamma$：全网所有 BN 层的缩放因子 $\\gamma$ 集合
  - $\\lambda$：稀疏正则强度；L1 项使不重要通道的 $\\gamma$ 趋于 0，训练后按全局阈值剪去 $\\gamma$
    小的通道

## 剪枝的约束：依赖关系

删除一个通道会影响与之相连的层，必须成组处理：

  - 卷积的输出通道对应下一层卷积的输入通道、BN 的通道；
  - 残差连接（Add）要求两个分支通道数一致，因此相加的分支需要使用相同的剪枝索引；
  - 拼接（Concat）、深度卷积（分组数等于通道数）、多分支结构都要有依赖图。

工具如 Torch-Pruning 自动构建依赖图，成组剪枝：

``` python
import torch_pruning as tp
example = torch.randn(1, 3, 224, 224)
imp = tp.importance.MagnitudeImportance(p=2)
pruner = tp.pruner.MagnitudePruner(model, example, importance=imp, pruning_ratio=0.3,
                                   ignored_layers=[model.fc])        # 分类头不剪
pruner.step()          # 实际删除通道，得到更小的稠密模型
```

## 逐层 vs 全局剪枝比例

  - 逐层统一比例：简单，但各层对精度的敏感度不同；
  - 全局阈值：按重要性统一排序，自动分配各层比例；
  - 敏感度分析：逐层单独剪并测精度，对敏感层少剪、冗余层多剪；
  - 自动搜索（AMC，强化学习；MetaPruning）确定每层的最佳通道数。

## 实用经验

1.  剪枝后必须微调，通常用较小学习率训练数十个 epoch；知识蒸馏（见
    [知识蒸馏](0207_MO_KD.md)）配合微调可进一步恢复精度；
2.  加速比不等于 FLOPs 比：深度卷积、1×1 卷积的实际收益与硬件和算子有关，要在目标设备实测延迟；
3.  剪枝后的通道数最好取 8 的倍数（或硬件向量宽度的倍数），避免 GPU/CPU 上利用率下降；
4.  与量化互补：先剪枝再量化（见 [量化总览](0312_MO_Quantization.md)），一般 30–50%
    的通道剪枝可保持精度，再配合 INT8 获得 3–6× 总加速；
5.  剪枝的效果依赖原始网络是否冗余：已经紧凑的网络（MobileNet、EfficientNet）可剪空间小，而 ResNet / VGG
    冗余较大；
6.  不如直接设计/选择更小的网络（NAS、缩放）时，剪枝提供“从大模型得到多档规模”的灵活性。

## 与 OpenVINO / NNCF

NNCF 提供结构化剪枝（过滤器剪枝）与量化联合压缩，导出到 OpenVINO，见
[NNCF](0451_Tools_OV_NNCF.md)、[OpenVINO
优化](0509_Tools_OV_Optimizations.md)。

## Reference

  - [Li et al., Pruning Filters for Efficient
    ConvNets](https://arxiv.org/abs/1608.08710)
  - [Liu et al., Learning Efficient Convolutional Networks through
    Network Slimming](https://arxiv.org/abs/1708.06519)
  - [Fang et al., DepGraph: Towards Any Structural
    Pruning](https://arxiv.org/abs/2301.12900)
  - [VainF/Torch-Pruning](https://github.com/VainF/Torch-Pruning)
