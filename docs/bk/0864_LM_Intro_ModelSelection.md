-----

| Title     | LM Intro ModelSelection                               |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:05:45Z`                                |
| Updated @ | `2026-12-02T13:19:23Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/864) |

-----

# 如何选择模型

面对几百个可选模型，选型不是"挑榜单第一"，而是在**任务需求、质量、成本、延迟、隐私、运维能力**之间权衡。属于 [LM
RoadMap](0858_LM_RoadMap.md)；更结构化的流程见
[模型选型决策树](0865_LM_Intro_SelectionTree.md)，硬件约束见
[模型与硬件匹配](0866_LM_Intro_HardwareMatch.md)。

## 选型的六个维度

1.  **任务与能力**：对话、代码、数学推理、翻译、摘要、信息抽取、多模态？不同模型强项不同；
2.  **质量要求**：错误成本多高？容错高的场景用小模型，容错低的用强模型 + 校验；
3.  **成本**：API 按 token 计费，自部署看 GPU 与运维；用 $\\text{成本} = \\text{请求数}
    \\times (\\text{输入 token} \\times p\_{\\text{in}} + \\text{输出 token}
    \\times p\_{\\text{out}})$ 估算，其中
    $p\_{\\text{in}}$、$p\_{\\text{out}}$ 分别是输入、输出的每 token 单价，见 [商业模式与
    API 计费](0870_LM_Intro_APIPricing.md)；
4.  **延迟与吞吐**：实时对话要低首 token 延迟，批处理看吞吐，见 [TTFT 与
    TPOT](0995_LM_Infer_TTFTTPOT.md)；
5.  **隐私与合规**：数据能否出域？是否需要私有化？见 [开源与闭源模型对比](0862_LM_Intro_OpenClosed.md)；
6.  **上下文长度与语言**：长文档、中文 / 多语言支持程度。

## 选型步骤

``` mermaid
flowchart LR
    A[明确任务与指标] --> B[候选清单：2-5 个模型]
    B --> C[构建自己的评测集 50-200 条]
    C --> D[提示词调优后评测]
    D --> E{达标?}
    E -- 否 --> F[换更强模型 / RAG / 微调]
    E -- 是 --> G[评估成本与延迟]
    G --> H[小流量灰度 / A-B]
    F --> D
```

图中：先定义任务和指标，再用**自己的评测集**比较候选，而不是只看公开榜单；不达标先尝试 RAG
或微调，达标后评估成本延迟并灰度上线。评测集构建见
[评测集构建](1149_LM_Eval_DatasetConstruction.md)。

## 常见经验

  - **先大后小**：用最强模型验证可行性，再尝试降级到小模型 / 蒸馏，对比质量损失；
  - **分层使用**：简单任务用小模型，困难任务路由到强模型，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - **榜单仅供参考**：公开基准可能被刷或污染，见 [评测集污染](1153_LM_Eval_Contamination.md)；
  - **别忽略系统因素**：提示词、检索质量、后处理对最终效果的影响常大于换模型；
  - **规模经验**：7B–14B 级别适合本地与端侧、简单任务；30B–70B 平衡；更大 / MoE 模型用于复杂推理；
  - **锁定风险**：对 API 模型保持抽象层，便于切换；
  - 关注**许可证**，见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)。

## 快速参考

| 需求       | 倾向                               |
| -------- | -------------------------------- |
| 通用对话、写作  | 通用指令模型（闭源旗舰或 70B 级开放权重）          |
| 代码补全     | 代码专用模型 / 代码能力强的通用模型              |
| 数学与复杂推理  | 推理模型（o 系列、R1 类）                  |
| 本地隐私、离线  | 7B–14B 量化模型 + llama.cpp / Ollama |
| 多语言 / 中文 | 中文能力强的模型（Qwen、DeepSeek、GLM 等）    |
| 图文理解     | 多模态模型（VLM）                       |
| 低延迟高并发   | 小模型 + 量化 + 高吞吐推理引擎               |
| 海量文档问答   | 长上下文模型或 RAG                      |

表中两列：需求、倾向。

## Reference

  - [LMSYS Chatbot Arena](https://lmarena.ai/)
  - [Hugging Face Open LLM
    Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard)
