-----

| Title     | LM Intro OpenClosed                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:05:37Z`                                |
| Updated @ | `2026-12-02T13:19:20Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/862) |

-----

# 开源与闭源模型对比

大模型有两种供给方式：**闭源**（只通过 API / 产品使用，如 GPT、Claude、Gemini）与**开源 /
开放权重**（下载权重自行部署，如
LLaMA、Qwen、DeepSeek、Mistral）。选择取决于能力、成本、数据安全、定制需求。属于
[LM RoadMap](0858_LM_RoadMap.md)，具体选型流程见
[如何选择模型](0864_LM_Intro_ModelSelection.md)。

## 概念澄清

  - **闭源（Proprietary）**：权重、训练数据与细节不公开，通过 API 按用量付费；
  - **开放权重（Open-weight）**：权重可下载使用，但训练数据与代码不一定公开；
  - **真正开源（Open-source）**：权重、训练代码、数据均公开且许可证符合开源定义（如
    OLMo、Pythia）；多数"开源大模型"实际是**开放权重**，且许可证可能有商用限制，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)。

## 对比

| 维度         | 闭源 API            | 开放权重自部署            |
| ---------- | ----------------- | ------------------ |
| **能力上限**   | 通常领先（最强的推理 / 多模态） | 快速追赶，部分任务接近或持平     |
| **使用门槛**   | 低：调用 API 即可       | 高：需 GPU、推理框架、运维    |
| **成本结构**   | 按 token 付费，用量大时昂贵 | 前期硬件投入，规模化后单位成本低   |
| **数据隐私**   | 数据需发送到第三方（需合规评估）  | 数据留在自己环境           |
| **定制能力**   | 提示词、有限微调          | **完全可控**：微调、量化、改架构 |
| **延迟与稳定性** | 受服务商限流、波动影响       | 自己掌控，可优化           |
| **更新与锁定**  | 模型被升级 / 下线，行为会变   | 版本固定，可复现           |
| **合规**     | 依赖服务商资质           | 自行负责安全与合规          |

表中三列：维度、闭源 API、开放权重自部署。

## 如何取舍

``` mermaid
flowchart TD
    A[需求] --> B{数据能否出域?}
    B -- 不能 --> C[开放权重 + 私有化部署]
    B -- 可以 --> D{调用量与成本敏感?}
    D -- 量大/敏感 --> E[开放权重 自部署 或 混合]
    D -- 量小/追求最强能力 --> F[闭源 API]
    C --> G[按需微调 / 量化 / 蒸馏]
    E --> G
```

图中：先看数据是否允许出域，再看调用量与成本；很多团队用**混合策略**：复杂任务走闭源强模型，高频简单任务走自部署小模型，并通过路由分流，见
[多模型路由](1055_LM_Deploy_ModelRouting.md)。

## 实用建议

  - 先用闭源模型**验证产品价值**，再评估是否迁移；
  - 用自己的数据做小规模评测，不要只看榜单，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
  - 开放权重的实际成本包含 GPU、运维人力、优化与评估，别只比较 token 单价；
  - 注意许可证对商用、用户量、衍生模型的限制。

## Reference

  - [Open Source Initiative - Open Source AI
    Definition](https://opensource.org/ai)
  - [Hugging Face Open LLM
    Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard)
