-----

| Title     | LM Intro SelectionTree                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:05:57Z`                                |
| Updated @ | `2026-12-02T13:19:26Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/865) |

-----

# 模型选型决策树

[如何选择模型](0864_LM_Intro_ModelSelection.md)
讲了选型的维度，本文把它整理成一棵**可直接照着走的决策树**，并给出每个分支的推荐动作。属于
[LM RoadMap](0858_LM_RoadMap.md)。

## 决策树

``` mermaid
flowchart TD
    S[开始：有明确任务与评测集吗?] -- 没有 --> S1[先定义任务与 50-200 条评测样例]
    S -- 有 --> A{数据能否发送到第三方?}
    A -- 不能 --> P{有 GPU / 机房吗?}
    P -- 有 --> P1[开放权重 + 私有化部署]
    P -- 没有 --> P2[私有云 / 专属实例 或 小模型 CPU 部署]
    A -- 可以 --> B{任务难度?}
    B -- 简单 分类 抽取 改写 --> B1[小模型 / 开放权重 7B 级 / 便宜 API 档]
    B -- 中等 摘要 问答 对话 --> B2[中档模型 + RAG]
    B -- 困难 复杂推理 代码 Agent --> B3[旗舰或推理模型]
    B1 --> C{延迟/成本敏感?}
    B2 --> C
    B3 --> C
    C -- 是 --> C1[量化 / 蒸馏 / 缓存 / 多模型路由]
    C -- 否 --> D[直接 API 上线]
    P1 --> E[评测 → 微调? → 量化 → 部署]
    C1 --> F[灰度验证后上线]
    D --> F
    E --> F
```

图中：从"是否有评测集"开始，先确定**数据合规约束**，再按**任务难度**选择模型档位，最后按延迟成本要求叠加优化手段，所有路径最终都要**灰度验证**。

## 各分支的建议

### 1\. 数据不能出域

  - 有 GPU：开放权重模型 + vLLM / TGI 等推理框架，见
    [推理引擎选型](1021_LM_Infer_EngineSelection.md)；
  - 无 GPU：7B 级量化模型 + llama.cpp / OpenVINO 在 CPU / 集成显卡上运行，见 [CPU 与 NPU
    推理](1045_LM_Deploy_CPUNPU.md)；
  - 容量规划见 [Deploy Sizing](0844_LM_Deploy_Sizing.md)。

### 2\. 按任务难度选档位

| 任务类型            | 推荐档位             | 说明                                       |
| --------------- | ---------------- | ---------------------------------------- |
| 分类、抽取、改写、格式转换   | 小模型（≤ 8B）或廉价 API | 微调后的小模型往往足够，成本低 10 倍以上                   |
| 摘要、客服问答、知识库问答   | 中档模型 + RAG       | 质量取决于检索，见 [RAG](0461_LM_RAG.md)          |
| 代码生成、复杂推理、Agent | 旗舰 / 推理模型        | 错误成本高，强模型更划算                             |
| 多模态理解           | VLM              | 见 [VLM](0506_LM_VLM.md)                  |
| 长文档分析           | 长上下文模型 / RAG     | 见 [长上下文推理](1012_LM_Infer_LongContext.md) |

表中三列：任务类型、推荐档位、说明。

### 3\. 延迟与成本敏感

  - 缓存：提示词缓存、语义缓存，见 [语义缓存](1052_LM_Deploy_SemanticCache.md)；
  - 路由：简单请求走小模型，困难请求走大模型，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - 压缩：量化、蒸馏，见
    [量化](0312_MO_Quantization.md)、[蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)。

## 核对清单

1.  评测集覆盖了真实场景和边界情况；
2.  比较了至少 3 个候选，含一个小模型基线；
3.  记录了质量、延迟（TTFT / TPOT）、单次成本，见 [TTFT 与
    TPOT](0995_LM_Infer_TTFTTPOT.md)；
4.  评估了许可证与合规；
5.  有降级与回滚方案，见 [灰度与回滚](1054_LM_Deploy_Canary.md)。

## Reference

  - [OpenAI - Model selection
    guide](https://platform.openai.com/docs/guides/model-selection)
  - [Chatbot Arena](https://lmarena.ai/)
