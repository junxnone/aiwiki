-----

| Title     | ML Tasks Image OCR Layout                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:32:56Z`                                 |
| Updated @ | `2026-12-07T14:59:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1713) |

-----

# 版面分析与检测

版面分析（Layout
Analysis）把文档页面划分为标题、正文、图片、表格、公式、页眉页脚等区域，并确定阅读顺序。它是文档解析流水线的第一步，决定后续用哪种识别器处理每个区域。OCR
总览见 [OCR 总览](0200_ML_Tasks_Image_OCR.md)，完整流程见
[文档解析流水线](1716_ML_Tasks_Image_OCR_DocParsing.md)。

## 任务定义

输入：整页文档图像（扫描件、PDF 渲染图、拍照）。

输出：若干带类别的区域框（或多边形）：

| 类别                            | 说明      |
| ----------------------------- | ------- |
| Title / Text                  | 标题、正文段落 |
| List                          | 列表      |
| Table                         | 表格      |
| Figure / Caption              | 图片及其图注  |
| Formula                       | 行间公式    |
| Header / Footer / Page number | 页眉页脚页码  |

表中是 PubLayNet 与 DocLayNet 等数据集的常用类别。再加上阅读顺序，才能还原文档的语义结构。

## 方法

把版面分析看作目标检测或分割问题：

  - **检测式**：用 Faster R-CNN、Mask
    R-CNN、[YOLO](0053_ML_Tasks_Image_Detection_YOLO.md)、[DETR](0165_paper_DETR.md)
    类模型在页面上检测区域框；LayoutParser、PP-StructureV2 的 PicoDet
    采用此路线。DocLayout-YOLO 针对文档优化了 YOLO。
  - **多模态预训练**：LayoutLM 系列把文字、位置（框坐标）、图像视觉特征联合编码；LayoutLMv3
    采用统一的文本–图像掩码预训练，可迁移到版面检测、表单理解、文档分类。
  - **文本为中心**：先 OCR 得到文字块及其坐标，再根据位置、字号、字体等特征用图神经网络或序列模型分类。

目标检测评价：mAP@IoU\[0.5:0.95\]，见
[检测指标](0382_ML_Metrics_Detection_APmAPAR.md)。

## 常用数据集

| 数据集          | 特点                                                |
| ------------ | ------------------------------------------------- |
| PubLayNet    | 约 36 万页医学论文页面，5 类，自动标注                            |
| DocLayNet    | 8 万页，覆盖财报、专利、手册等多种文档，11 类，人工标注                    |
| D4LA、M6Doc   | 多样化文档与更细分类                                        |
| PubTables-1M | 侧重表格，见 [表格结构识别](1714_ML_Tasks_Image_OCR_Table.md) |

## 阅读顺序

多栏、图文混排的页面需要确定区域的阅读顺序：

  - 规则法：XY-Cut 递归投影分割（水平/垂直方向空白间隙），简单但对复杂版面易错。
  - 学习法：LayoutReader 等基于 LayoutLM 的序列预测；或直接用视觉-语言模型端到端输出有序结果。

## 使用示例

``` python
import layoutparser as lp
model = lp.Detectron2LayoutModel("lp://PubLayNet/faster_rcnn_R_50_FPN_3x/config",
        label_map={0: "Text", 1: "Title", 2: "List", 3: "Table", 4: "Figure"})
layout = model.detect(image)
```

``` python
from ultralytics import YOLO          # DocLayout-YOLO 等同类权重
res = YOLO("doclayout_yolo.pt")(image)
```

## 实践要点

  - 页面分辨率：检测输入通常需要 1024 以上，小字号元素才不致丢失。
  - 对跨页、旋转（先做方向矫正与去畸变，见
    [畸变](1644_Media_Image_Camera_Distortion.md)）、手机拍摄的透视（用
    [透视变换](0345_Media_Image_PT.md) 校正）要预处理。
  - 领域迁移：在目标文档类型（发票、合同、论文）上用几百页微调，收益大于更换更大模型。
  - 后处理：按类别做 [NMS](1692_ML_Tasks_Image_Detection_NMS.md)，并合并重叠的文本块。

## Reference

  - [Zhong et al., PubLayNet](https://arxiv.org/abs/1908.07836)
  - [Pfitzmann et al., DocLayNet](https://arxiv.org/abs/2206.01062)
  - [Huang et al., LayoutLMv3](https://arxiv.org/abs/2204.08387)
  - [Shen et al., LayoutParser](https://arxiv.org/abs/2103.15348)
