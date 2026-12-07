---
Title | Datasets Label Guideline
-- | --
Created @ | `2026-12-07T14:43:36Z`
Updated @| `2026-12-07T15:01:25Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1741)

---
# 标注规范、审核与一致性度量

标注质量决定模型上限。没有明确规范，不同标注员对同一张图的理解会不同；没有审核，错误会被模型“学会”。本文说明规范编写、审核流程和一致性度量方法。工业场景的补充见 [数据采集与标注规范](1719_x_Industrial_Data.md)。

## 标注规范的内容

| 项目 | 内容 |
|---|---|
| 类别定义 | 每类的文字定义、正例与反例图、易混类别的区分标准 |
| 标注形式 | 框 / 旋转框 / 多边形 / 掩码 / 关键点，及其格式 |
| 边界规则 | 框紧贴目标还是留边距；截断、遮挡目标是否标、框是否包含被遮挡部分（amodal） |
| 尺寸与数量 | 最小目标尺寸；密集同类目标是逐个标还是标为一个群体（crowd） |
| 属性 | 遮挡程度、模糊、截断、难例（difficult） |
| 不确定情况 | 拿不准的样本如何标注或上报 |
| 工具与命名 | 工具版本、文件命名、保存路径 |

表中是规范的核心条目。规范是活文档：每次发现分歧就更新规则并记录版本，旧数据按需返工。

## 审核流程

```mermaid
flowchart LR
    A[标注员标注] --> B[自检]
    B --> C["审核员抽检 (10-30%)"]
    C --> D{"合格率达标?"}
    D -- 否 --> E[返工 + 反馈培训]
    E --> A
    D -- 是 --> F["入库并记录版本"]
```

图中：标注完成后先自检，再由审核员按比例抽检；合格率不达标则整批返工并反馈培训，达标后入库。

- 分层审核：新人 100% 复核，熟练者抽检，高风险类别（关键缺陷）全量复核；
- 争议仲裁：多人标注不一致的样本交由资深标注员或领域专家裁决，并沉淀为规范案例；
- 模型辅助审核：用训练后的模型找出预测与标注严重冲突的样本（可能是标错），人工复核，这种“置信学习”往往能发现 3–10% 的错标。

## 一致性度量

量化多个标注员之间的一致程度，用于评估规范是否清晰、标注员是否合格。

### 分类标签：Cohen's κ

两名标注员对分类标签的一致性，扣除偶然一致：

$$
\kappa=\frac{p_o-p_e}{1-p_e}
$$

其中：

- $p_o$：观察到的一致比例；$p_e$：根据各标注员的类别边缘分布计算出的偶然一致概率
- 经验解读：$\kappa<0.4$ 差，0.4–0.6 中等，0.6–0.8 较好，$>0.8$ 优秀；多人时用 Fleiss' κ 或 Krippendorff's α

### 框 / 掩码：IoU 与 F1

比较两名标注员对同一目标的标注：

- 先按 IoU 匹配（阈值 0.5），再计算匹配成功比例和 F1，见 [IoU](0383_ML_Metrics_Detection_IoU.md)；
- 对分割用 Dice / mIoU，见 [分割指标](0231_ML_Metrics_Segmentation.md)、[Dice Loss](0283_ML_Arch_Func_LossFunction_DiceLoss.md)；
- 平均 IoU 低（如 < 0.8）说明边界规则不清晰，或目标本身边界模糊。

### 关键点：OKS

关键点用 OKS 度量标注间一致性，见 [关键点指标](0717_ML_Metrics_Keypoint.md)。

### 时序区间：tIoU

动作起止时间标注可用时间 IoU。

| 数据类型 | 常用一致性指标 |
|---|---|
| 分类 | Cohen's κ、Fleiss' κ、Krippendorff's α |
| 检测框 | 匹配 F1、平均 IoU |
| 分割 | Dice、mIoU |
| 关键点 | OKS |
| 文本转录 | 字符错误率 CER（见 [OCR Metrics](0190_ML_Tasks_Image_OCR_Metrics.md)） |

表中按数据类型列出常用指标。

## 实操方法

1. 试标：2–3 人独立标注同一批 50–100 张图；
2. 统计一致性指标，找出分歧最大的类别与样本；
3. 开会讨论，更新规范，补充图例；
4. 重复至一致性达标（如 κ>0.8 或平均 IoU>0.85）后再大规模标注；
5. 生产阶段混入“金标准”样本（已有权威标注的题），持续监测标注员准确率；
6. 把一致性视为数据质量的上限：若人与人之间的一致性只有 85%，就不要期待模型与标注的一致性超过它——这是评估模型指标时的参照线。

## 工具

CVAT、Label Studio 支持任务分配、审核、共识标注（consensus）与质量报告；也可用 `cleanlab` 检测标签噪声。工具参考 [CVAT](0073_Tools_Label_CVAT.md)、[LabelImg](0250_Tools_Label_LabelImg.md)。

## Reference

- [Northcutt et al., Confident Learning](https://arxiv.org/abs/1911.00068)
- [Cohen's kappa - Wikipedia](https://en.wikipedia.org/wiki/Cohen%27s_kappa)
- [Label Studio - Quality Control](https://labelstud.io/guide/quality)


