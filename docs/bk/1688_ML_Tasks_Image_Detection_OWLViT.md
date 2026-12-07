-----

| Title     | ML Tasks Image Detection OWLViT                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:24:20Z`                                 |
| Updated @ | `2026-12-07T14:57:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1688) |

-----

# OWL-ViT

OWL-ViT（Open-World Localization with Vision Transformer，Google，ECCV
2022）把预训练的图文对比模型 [CLIP](0448_paper_CLIP.md)
改造成开放词汇检测器：用任意文本（甚至示例图）作为查询，检测训练时没见过的类别。同类方法见
[GLIP](0463_LM_VLM_GLIP.md)、[Grounding
DINO](0464_paper_GroundingDINO.md)、[YOLO-World](0465_paper_YOLOWorld.md)。

## 结构

``` mermaid
flowchart LR
    I[图像] --> V["ViT 图像编码器 (去掉池化)"]
    V --> T["每个 patch token 一个输出"]
    T --> BH["框头 MLP: 预测 bbox"]
    T --> CH["类别嵌入: 线性投影"]
    TXT["文本查询"] --> TE[文本编码器]
    TE --> Q[文本嵌入]
    CH --> S["相似度 = 点积"]
    Q --> S
```

图中：图像经过 ViT 后，每个输出 token 对应一个候选框；框头预测框坐标，类别头把 token
投影成嵌入向量；与文本查询的嵌入做点积得到每个框属于该文本的得分。

## 训练

两阶段：

1.  在大规模图文对上预训练 CLIP 风格的图文编码器（对比学习）。
2.  用检测数据（如 Objects365、Visual Genome）微调：去掉 ViT 最后的 token 池化，每个 token 通过小
    MLP 预测一个框，类别头代替固定的分类层，使用二分图匹配（与 [DETR](0165_paper_DETR.md) 相同）。

类别得分：

$$ s\_{ij}=\\sigma\!\\left(\\frac{e\_i\\cdot q\_j}{\\tau}\\right) $$

其中：

  - $e\_i$：第 $i$ 个框的图像嵌入；$q\_j$：第 $j$ 个文本查询的嵌入
  - $\\tau$：可学习温度；$\\sigma$：sigmoid，各类别独立判断（不同于 softmax）

因为类别以文本嵌入给出，更换类别列表不需要重新训练，即实现开放词汇。

## 图像引导检测

除了文本，也可以用查询图像中某个目标框的嵌入作为查询，在目标图中找相似物体（one-shot 检测），适合难以用文字描述的目标（如特定零件）。

## 使用

``` python
from transformers import OwlViTProcessor, OwlViTForObjectDetection
proc = OwlViTProcessor.from_pretrained("google/owlvit-base-patch32")
model = OwlViTForObjectDetection.from_pretrained("google/owlvit-base-patch32")
inputs = proc(text=[["a photo of a cat", "a screw"]], images=img, return_tensors="pt")
outputs = model(**inputs)
```

后续 OWLv2 通过自训练（用伪标签扩充到 10 亿级别的框）显著提升了性能，OWL-ViT 的 DINO 化版本等亦有改进。

## 对比

| 方法                    | 文本融合方式        | 速度          | 特点           |
| --------------------- | ------------- | ----------- | ------------ |
| OWL-ViT               | 仅在最后做相似度      | 较快（文本嵌入可缓存） | 结构简单，支持图像查询  |
| GLIP / Grounding DINO | 编码阶段深度融合      | 较慢          | 精度更高，短语定位能力强 |
| YOLO-World            | 重参数化后推理时无文本分支 | 实时          | 适合部署         |

表中对比三类开放词汇检测器。选择时看是否需要实时、是否需要精细短语理解。

## 局限

  - 对细粒度、罕见类别表现不稳定，文本提示措辞影响大（提示工程）。
  - 小目标和密集场景效果有限。
  - 工业场景中常用开放词汇检测做自动预标注，再人工校正，见 [SAM
    辅助标注](1740_Tools_Label_SAMAssist.md)。

## Reference

  - [Minderer et al., Simple Open-Vocabulary Object Detection with
    Vision Transformers](https://arxiv.org/abs/2205.06230)
  - [Minderer et al., Scaling Open-Vocabulary Object Detection
    (OWLv2)](https://arxiv.org/abs/2306.09683)
