-----

| Title     | ML Tasks Image OCR Table                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:33:45Z`                                 |
| Updated @ | `2026-12-07T14:59:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1714) |

-----

# 表格结构识别

文档中的表格需要还原成结构化数据（行、列、合并单元格、单元格内容）。表格结构识别（Table Structure Recognition,
TSR）是文档解析的难点：线框可能缺失，单元格会合并，表格可能倾斜或跨页。上游步骤见
[版面检测](1713_ML_Tasks_Image_OCR_Layout.md)。

## 流程

``` mermaid
flowchart LR
    A[版面检测: 表格区域] --> B[表格结构识别]
    B --> C[单元格坐标/逻辑位置]
    A --> D["OCR: 文本框与内容"]
    C --> E[文本与单元格对齐]
    D --> E
    E --> F["HTML / Markdown / Excel"]
```

图中：表格区域送入结构识别得到单元格；同时用 OCR 得到文字；将文字对应到单元格，最终输出 HTML 等结构化格式。

## 方法分类

| 类别     | 思路                            | 代表                                                                                                  |
| ------ | ----------------------------- | --------------------------------------------------------------------------------------------------- |
| 规则/传统  | 检测线框（霍夫变换、形态学），交点形成单元格        | 适用于有线表格，参见 [霍夫变换](0071_CV_HoughTransform.md)、[形态学](0344_OpenCV_IP_Filter_morphology.md)             |
| 行列分割   | 检测行、列分隔线，网格交叉得到单元格，再合并        | SPLERGE、TableNet（分割）                                                                                |
| 对象检测   | 把表格元素当作检测对象：行、列、表头、合并单元格      | Table Transformer（TATR，基于 [DETR](0165_paper_DETR.md)）                                               |
| 图方法    | 单元格作为节点，预测相邻关系                | GraphTSR、TabStructNet                                                                               |
| 序列生成   | 图像 → HTML 标签序列 + 单元格框，Seq2Seq | TableMaster、PP-Structure SLANet、UniTable                                                            |
| 多模态大模型 | 直接输出 Markdown / HTML          | GPT-4V、Qwen-VL 等，见 [VLM](0506_LM_VLM.md)；或文档专用模型如 [Donut](0781_ML_Tasks_Image_OCR_Donut.md) 一类端到端方法 |

表中从上到下依次是：规则、分割、检测、图、序列生成、大模型。目前主流是序列生成与检测。

## 序列生成：HTML 标签预测

把表格结构表示成 HTML 标签序列，如：

``` text
<table><tr><td></td><td colspan="2"></td></tr><tr>...</tr></table>
```

模型（编码器 CNN/ViT + 自回归解码器）每输出一个 `<td>`
标签，就同时回归一个单元格框；这样结构与位置在同一个模型里获得，文本再依据框与
OCR 结果对齐。合并单元格用 `rowspan`、`colspan` 属性表达。

## 评估指标

| 指标          | 含义                                           |
| ----------- | -------------------------------------------- |
| TEDS        | 树编辑距离相似度：把 HTML 视为树，度量预测与真值之间的编辑距离，同时反映结构与内容 |
| TEDS-Struct | 只比较结构（忽略单元格内容）                               |
| 单元格邻接关系 F1  | 单元格检测及行/列邻接关系的准确性                            |

TEDS 定义：

$$
\\mathrm{TEDS}(T\_a,T\_b)=1-\\frac{\\mathrm{EditDist}(T\_a,T\_b)}{\\max(|T\_a|,|T\_b|)}
$$

其中：

  - $T\_a,T\_b$：预测表格与真值表格的 HTML 树；$|T|$：树的节点数
  - $\\mathrm{EditDist}$：树编辑距离（插入、删除、替换节点的最小代价）；值越接近 1 越好

## 数据集

PubTabNet（约 50 万表格图像，带 HTML 标注）、FinTabNet（财报）、SciTSR、PubTables-1M、ICDAR
2019 cTDaR。

## 实践要点

  - 无线框表格：依赖对齐与空白信息，纯规则难，需要学习式模型。
  - 先做矫正：倾斜用旋转矫正，拍摄透视用 [透视变换](0345_Media_Image_PT.md)。
  - 跨页表格：识别各页后按表头与列数拼接。
  - 单元格内多行文字：OCR 文本框要按单元格区域聚合，而不是按行聚合。
  - 常用工具：PaddleOCR 的 PP-Structure（SLANet）、Table
    Transformer（微软）、`img2table`（规则）。文本识别见
    [PaddleOCR](0791_ML_Tasks_Image_OCR_PaddleOCR.md)。

## Reference

  - [Zhong et al., Image-based table recognition: data, model, and
    evaluation (PubTabNet, TEDS)](https://arxiv.org/abs/1911.10683)
  - [Smock et al., PubTables-1M: Towards comprehensive table extraction
    from unstructured documents](https://arxiv.org/abs/2110.00061)
  - [Li et al., PP-StructureV2](https://arxiv.org/abs/2210.05391)
