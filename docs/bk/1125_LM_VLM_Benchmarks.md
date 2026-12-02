-----

| Title     | LM VLM Benchmarks                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:13:21Z`                                 |
| Updated @ | `2026-12-02T12:13:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1125) |

-----

# 多模态评测

评估 VLM 要覆盖**感知、OCR、推理、知识、幻觉、安全、多图 /
视频、长上下文**等能力，且要警惕基准的**语言先验泄漏**、**数据污染**与**选择题偏置**。属于
[LM RoadMap](0858_LM_RoadMap.md)，文本评测对照见 [基准测试 MMLU 与
C-Eval](1145_LM_Eval_MMLU.md)。

## 能力维度与代表基准

| 维度                | 基准                                                                                          | 说明                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **综合通用**          | **MMBench / MMBench-CN**、**MME**、**MMStar**、**SEED-Bench**、**MM-Vet / MM-Vet v2**、MMT-Bench | 多能力综合；MMStar 筛除"不看图也能答"的题                                                              |
| **学科知识 + 推理**     | **MMMU / MMMU-Pro**（大学级多学科）、CMMMU、**R-Bench、HLE（多模态部分）**                                    | 需要专业知识与多步推理                                                                            |
| **数学视觉**          | **MathVista、MathVerse、MATH-Vision、DynaMath、WeMath**                                         | 图表 / 几何 / 函数图推理                                                                        |
| **OCR / 文档 / 图表** | **DocVQA、InfographicVQA、ChartQA、TextVQA、OCRBench(v2)、CharXiv、AI2D**                         | 见 [文档与 OCR 理解](1123_LM_VLM_DocumentOCR.md)                                             |
| **幻觉**            | **POPE、HallusionBench、MMHal-Bench、AMBER、Object HalBench、CHAIR**                             | 物体 / 属性 / 关系幻觉                                                                         |
| **视频**            | **Video-MME、MVBench、EgoSchema、LongVideoBench、MLVU、TempCompass**                             | 见 [视频理解](1118_LM_VLM_VideoUnderstanding.md)                                            |
| **多图 / 交错**       | MuirBench、Mantis-Eval、BLINK、MIRB                                                            | 多图比较与推理                                                                                |
| **感知 / 细粒度**      | **BLINK**（视觉感知）、V\*Bench（高分辨率细节）、CV-Bench、VisOnlyQA                                         | 许多对人类"一眼可见"的任务仍难倒模型                                                                    |
| **空间 / 3D / 具身**  | SpatialBench、VSI-Bench、EmbSpatial、ERQA                                                      | 空间推理                                                                                   |
| **GUI / Agent**   | **ScreenSpot(-Pro)、OSWorld、WebArena、AndroidWorld**                                          | 见 [GUI 与屏幕理解](1124_LM_VLM_GUIUnderstanding.md)、[Agent 评测](1094_LM_Agent_Evaluation.md) |
| **指令遵循 / 对话偏好**   | **LLaVA-Bench (Wild)、WildVision-Arena、VisIT-Bench、MIA-Bench**                               | 开放式、人类偏好                                                                               |
| **多语言**           | MTVQA、xMMMU、CMMMU、MMBench-CN                                                                | 非英语能力                                                                                  |
| **安全**            | MM-SafetyBench、VLGuard、JailBreakV、SPA-VL                                                    | 多模态越狱 / 有害内容                                                                           |
| **推理时代新基准**       | **MMMU-Pro、VisualPuzzles、PhyX、EMMA**                                                        | 针对"推理型 VLM"设计                                                                          |

表中三列：维度、基准、说明。

## 评测方式

  - **选择题（MCQ）**：自动打分（精确匹配选项），**可复现、便宜**，但易受选项偏置、位置偏置影响，且**不反映开放式生成质量**；
  - **短答**：精确匹配 / ANLS（文档 VQA 的文本相似度）/ 归一化编辑距离；
  - **开放式**：**GPT-4 / 强 VLM 作为 Judge**
    打分或成对比较（MM-Vet、LLaVA-Bench），需防偏差，见
    [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
  - **人类偏好 Arena**：**WildVision-Arena、LMArena Vision**，真实用户对比投票，见 [人工评测与
    Arena](1152_LM_Eval_Arena.md)；
  - **可执行验证**：GUI / 代码生成（截图转 HTML 的视觉相似度）。

### 常用工具

**VLMEvalKit**（OpenCompass，覆盖 80+ 基准，统一评测）、**lmms-eval**（LLaVA 团队，类似
lm-eval-harness）、**EvalScope**、**Inspect AI**，见 [HELM 与
OpenCompass](1147_LM_Eval_HELMOpenCompass.md)。

``` bash
# VLMEvalKit 示例
python run.py --data MMBench_DEV_EN MMMU_DEV_VAL OCRBench POPE --model Qwen2.5-VL-7B-Instruct --verbose
# lmms-eval 示例
python -m lmms_eval --model qwen2_5_vl --model_args pretrained=Qwen/Qwen2.5-VL-7B-Instruct --tasks mmmu_val,docvqa_val --batch_size 1
```

## 评测陷阱

| 陷阱                | 说明                                                             | 对策                                                                |
| ----------------- | -------------------------------------------------------------- | ----------------------------------------------------------------- |
| **语言先验 / 不看图也能答** | 研究发现许多基准的相当比例题目**纯文本模型也能答对**（MMStar、"Are We on the Right Way"） | 使用经过视觉依赖性筛选的基准；报告"去掉图像"的对照                                        |
| **数据污染**          | 训练集含基准图像 / 题目                                                  | 去污染，动态 / 私有基准（如 LiveXiv），见 [评测集污染](1153_LM_Eval_Contamination.md) |
| **选项 / 位置偏置**     | 总选 A 或最长选项                                                     | 选项洗牌取平均（Circular Eval，MMBench）                                    |
| **设置不一致**         | 分辨率、`max_pixels`、提示模板、解码参数、系统提示不同                              | 固定并公布设置，见 [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)             |
| **Judge 偏差**      | 偏好长回答 / 自家风格                                                   | 多裁判、校准、人工抽检                                                       |
| **基准饱和**          | 旧基准（VQAv2、MME）接近上限，区分度低                                        | 采用 MMMU-Pro、HLE 等更难的新基准                                           |
| **单一指标**          | 只看 MMMU 总分                                                     | 多维度雷达 + 自有场景                                                      |
| **统计噪声**          | 小基准（几百题）差异不显著                                                  | 置信区间、多次运行                                                         |
| **与真实场景脱节**       | 学术基准 ≠ 业务任务                                                    | 自建评测集                                                             |
| **评估幻觉的局限**       | POPE 只测"物体是否存在"的是非题                                            | 加开放式幻觉评测（AMBER 生成式）                                               |

表中三列：陷阱、说明、对策。

## 自建业务评测集

1.  **来源**：真实用户图片 / 文档 / 截图 + 业务问题（脱敏）；
2.  **标注**：参考答案或评分 rubric，关键字段（金额、日期）精确标注；
3.  **分层**：按任务类型、图像类型（扫描 / 拍照 / 截图）、难度、语言；
4.  **含"不可回答 / 需拒答"样本**（图中无此信息）以测幻觉；
5.  **覆盖退化条件**：模糊、倾斜、低光照、遮挡、压缩；
6.  自动指标（精确匹配 / 字段 F1）优先，开放式用 Judge + 人工抽检；
7.  评测环境与生产一致（分辨率、预处理、量化精度，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)）；
8.  CI 回归与线上抽样评估，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## 如何阅读排行榜

  - 区分**官方自报**与**第三方复现**；注意提示 / 设置差异；
  - 综合榜（OpenCompass Multi-modal、MMMU Leaderboard、LMArena Vision、Open VLM
    Leaderboard）看趋势，不要迷信 0.5 个点的差距；
  - 关注与自己任务最相关的子项（OCR / 文档 / GUI / 视频 / 中文）；
  - 小模型 vs 大模型看**性能—成本—延迟**三角，见 [推理成本估算](1014_LM_Infer_CostEstimate.md)。

## Reference

  - [MMMU](https://arxiv.org/abs/2311.16502) /
    [MMMU-Pro](https://arxiv.org/abs/2409.02813)
  - [MMBench](https://arxiv.org/abs/2307.06281)
  - [Are We on the Right Way for Evaluating Large Vision-Language
    Models? (MMStar)](https://arxiv.org/abs/2403.20330)
  - [VLMEvalKit](https://github.com/open-compass/VLMEvalKit) /
    [lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval)
  - [POPE](https://arxiv.org/abs/2305.10355) /
    [HallusionBench](https://arxiv.org/abs/2310.14566)
  - [BLINK](https://arxiv.org/abs/2404.12390)
  - [WildVision Arena](https://arxiv.org/abs/2406.11069)
