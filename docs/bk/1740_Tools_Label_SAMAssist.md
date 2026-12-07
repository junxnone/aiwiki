-----

| Title     | Tools Label SAMAssist                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:43:31Z`                                 |
| Updated @ | `2026-12-07T15:01:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1740) |

-----

# SAM 辅助标注与模型预标注

人工逐个画多边形标注分割掩码非常耗时。用模型做预标注、人工只负责校正，可以把效率提升数倍。分割基础模型见
[SAM](0414_LM_VLM_SAM.md)，传统标注工具见
[CVAT](0073_Tools_Label_CVAT.md)、[Labelme](0074_Tools_Label_Labelme.md)。

## 两类辅助方式

| 方式       | 谁出提示                                                                                    | 适用             |
| -------- | --------------------------------------------------------------------------------------- | -------------- |
| 交互式（SAM） | 人点击/画框，SAM 实时输出掩码                                                                       | 分割掩码，类别不限，无需训练 |
| 模型预标注    | 已有检测/分割模型批量预测，人工校正                                                                      | 已有一定标注量、类别固定   |
| 开放词汇预标注  | 文本提示 → Grounding DINO / [OWL-ViT](1688_ML_Tasks_Image_Detection_OWLViT.md) 出框 → SAM 出掩码 | 冷启动，类别可用文字描述   |

表中三种方式可组合：冷启动用开放词汇，积累后训练专用模型再做预标注。

## SAM 交互式标注

SAM 的提示分割：给定点（正/负）、框或粗略掩码，输出目标掩码。标注流程：

1.  图像编码器对整图提取一次特征（慢，GPU 上约 0.1–0.5 秒）；
2.  用户点击目标：左键正点（前景）、右键负点（背景），掩码解码器毫秒级更新结果；
3.  采纳或继续修正；多个候选掩码（整体/部分/子部分）可选；
4.  保存多边形 / RLE 掩码。

集成工具：CVAT（内置 SAM 与 SAM 2 交互）、Label Studio（ML
Backend）、X-AnyLabeling、Labelme（AI 辅助）、Roboflow。视频标注可用 [SAM
2](1694_ML_Tasks_Image_Segmentation_SAM2.md) 在一帧点击后自动传播到整段视频。

``` python
from segment_anything import sam_model_registry, SamPredictor
predictor = SamPredictor(sam_model_registry["vit_b"](checkpoint="sam_vit_b.pth").cuda())
predictor.set_image(image_rgb)                       # 只编码一次
masks, scores, _ = predictor.predict(point_coords=np.array([[x, y]]), point_labels=np.array([1]),
                                     multimask_output=True)
```

## 开放词汇 + SAM 的自动标注

``` mermaid
flowchart LR
    I[图像] --> G["Grounding DINO: 文本提示得到框"]
    P["文本: 'screw . scratch'"] --> G
    G --> S["SAM: 以框为提示得到掩码"]
    S --> R["人工校正"]
    R --> D[标注数据集]
```

图中：文本描述类别，开放词汇检测器给出框，SAM 以框为提示精确分割，人工只审核与修正（Grounded-SAM 的思路，见
[Grounding DINO](0464_paper_GroundingDINO.md)）。

局限：对工业缺陷、医学图像等专业领域，SAM
与开放词汇模型零样本效果会下降（缺陷边界模糊、纹理相似），需要少量人工标注微调或使用领域适配版本（MedSAM
等）。

## 模型预标注与人工校正（主动循环）

``` mermaid
flowchart TD
    A[少量人工标注] --> B[训练初版模型]
    B --> C[对未标注数据预测]
    C --> D["按置信度分流: 高置信度抽检, 低置信度人工标注/修改"]
    D --> E[新增标注]
    E --> B
```

图中：用少量标注训练初版模型，对海量未标注数据预测；高置信度的结果抽检通过，低置信度和模型不确定的样本交给人工，新标注再回到训练，循环提升（人在回路）。

要点：

  - 选择样本：主动学习（不确定性、多样性采样）优先标注信息量大的样本；
  - 校正代价：预标注质量需足够好，否则修改成本高于重标；先在小批量测算“校正时间 / 重标时间”；
  - 防止偏差：模型预标注会让标注员倾向接受模型结果（自动化偏见）。需要抽检审核，规范见
    [标注规范与审核](1741_Datasets_Label_Guideline.md)；
  - 在 CVAT 中可以通过 Nuclio 函数部署模型进行自动标注；Label Studio 通过 ML Backend 返回预测。

## 效果与注意事项

  - 经验：SAM 辅助分割标注，单个实例耗时从数十秒降到数秒；预标注+校正可节省 50–80% 的标注时间（取决于模型质量）。
  - 精度边界：SAM 掩码边缘偶有毛刺或漏掉细小结构，关键任务需要人工精修；
  - 质量检查：随机抽样叠加掩码目视检查；对比人工与辅助标注的一致性（见
    [标注一致性度量](1741_Datasets_Label_Guideline.md)）；
  - 数据版本：记录哪些样本由模型预标注、模型版本是什么，避免训练-标注循环泄漏错误。

## Reference

  - [Kirillov et al., Segment
    Anything](https://arxiv.org/abs/2304.02643)
  - [Ravi et al., SAM 2](https://arxiv.org/abs/2408.00714)
  - [Ren et al., Grounded SAM](https://arxiv.org/abs/2401.14159)
  - [CVAT - Automatic
    Annotation](https://docs.cvat.ai/docs/manual/advanced/automatic-annotation/)
