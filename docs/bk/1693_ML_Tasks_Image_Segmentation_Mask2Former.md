-----

| Title     | ML Tasks Image Segmentation Mask2Former                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:26:24Z`                                 |
| Updated @ | `2026-12-07T14:58:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1693) |

-----

# Mask2Former 与全景分割

语义分割、实例分割、全景分割过去各有一套模型。Mask2Former（Cheng 等，CVPR
2022）提出用一个统一架构解决三种任务。基础任务见
[分割总览](0159_ML_Tasks_Image_Segmentation.md)、[实例分割](0167_ML_Tasks_Image_Segmentation_Instance.md)。

## 三种任务的关系

| 任务   | 输出              | 区分个体           | 覆盖背景                 |
| ---- | --------------- | -------------- | -------------------- |
| 语义分割 | 每像素类别           | 否              | 是                    |
| 实例分割 | 每个实例掩码 + 类别     | 是              | 否（只关心物体）             |
| 全景分割 | 每像素 (类别, 实例 id) | 对可数物体（things）是 | 是，包括不可数 stuff（天空、道路） |

表中全景分割是前两者的并集：things（人、车）要区分个体，stuff（天空、草地）只要类别。评估指标见 [PQ
指标](0713_ML_Metrics_Segmentation_PQ.md)。

## 全景分割的传统方法

  - 分别训练语义分割网络和实例分割网络（如
    [DeepLab](0162_ML_Tasks_Image_Segmentation_Deeplab.md) + [Mask
    R-CNN](0163_ML_Tasks_Image_Segmentation_MaskRCNN.md)），再启发式合并，有冲突时需要规则解决。
  - Panoptic FPN：共享 FPN 骨干，两个分支，再合并。
  - 缺点：结构分裂、需要后处理合并、各任务重复设计。

## 掩码分类范式

MaskFormer 提出把分割统一为掩码分类：模型预测 $N$ 个二值掩码，每个掩码配一个类别。不同任务只是后处理不同。

输出：

  - $N$ 个掩码 $m\_i\\in\[0,1\]^{H\\times W}$ 及类别概率
    $p\_i\\in\\Delta^{K+1}$（含“无目标”类）。

语义分割的最终预测由掩码按类别加权求和：

$$ \\text{semseg}(h,w,c)=\\sum\_{i=1}^{N}p\_i(c)\\cdot m\_i(h,w) $$

其中：

  - $p\_i(c)$：第 $i$ 个查询属于类别 $c$ 的概率；$m\_i(h,w)$：第 $i$ 个掩码在像素 $(h,w)$
    处的取值
  - 实例/全景分割则直接取得分高的掩码作为实例，解决重叠后输出

## Mask2Former 的改进

``` mermaid
flowchart LR
    I[图像] --> B[骨干 ResNet/Swin]
    B --> P["像素解码器: 多尺度特征 (Deformable 注意力)"]
    P --> T["Transformer 解码器: 掩码注意力"]
    Q[N 个查询] --> T
    T --> M["掩码 + 类别"]
```

图中：骨干提取特征，像素解码器产生多尺度特征，Transformer 解码器的 N 个查询与多尺度特征交互，输出每个查询对应的掩码和类别。

关键设计：

  - **掩码注意力（Masked Attention）**：每个查询的交叉注意力只关注上一层预测的前景掩码区域，使注意力更局部，收敛快得多。

$$
X\_l=\\mathrm{softmax}(\\mathcal{M}*{l-1}+Q\_lK\_l^{\\top})V\_l+X*{l-1},\\quad
\\mathcal{M}*{l-1}(x,y)=\\begin{cases}0\&M*{l-1}(x,y)=1\\-\\infty&\\text{otherwise}\\end{cases}
$$

其中：$Q\_l,K\_l,V\_l$ 为查询、键、值；$M\_{l-1}$
为上一层预测掩码二值化结果；$\\mathcal{M}\_{l-1}$ 把背景位置置为
$-\\infty$，使 softmax 后注意力权重为 0。

  - 多尺度高分辨率特征轮流送入解码器层；
  - 训练时采样点计算掩码损失，显存下降约 3 倍；
  - 损失：二分图匹配（同 [DETR](0165_paper_DETR.md)）后，掩码用 BCE + Dice（见 [Dice
    Loss](0283_ML_Arch_Func_LossFunction_DiceLoss.md)），分类用交叉熵。

## 效果与使用

同一结构、相同训练设置，在 COCO 全景分割上达到 57.8 PQ，并在实例、语义（ADE20K 57.7
mIoU）均达到当时最优；OneFormer 进一步用任务 token 实现“一次训练、三种任务”。

``` python
from transformers import Mask2FormerForUniversalSegmentation, AutoImageProcessor
proc = AutoImageProcessor.from_pretrained("facebook/mask2former-swin-tiny-coco-panoptic")
model = Mask2FormerForUniversalSegmentation.from_pretrained("facebook/mask2former-swin-tiny-coco-panoptic")
```

提示：Mask2Former 属于闭集分割；开放词汇与交互式分割见 [SAM](0414_LM_VLM_SAM.md)、[SAM
2](1694_ML_Tasks_Image_Segmentation_SAM2.md)。

## Reference

  - [Cheng et al., Masked-attention Mask Transformer for Universal Image
    Segmentation](https://arxiv.org/abs/2112.01527)
  - [Cheng et al., Per-Pixel Classification is Not All You Need
    (MaskFormer)](https://arxiv.org/abs/2107.06278)
  - [Kirillov et al., Panoptic
    Segmentation](https://arxiv.org/abs/1801.00868)
