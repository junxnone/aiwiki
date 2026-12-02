-----

| Title     | LM Intro ModelCardLicense                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:15Z`                                |
| Updated @ | `2026-12-02T13:20:08Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/880) |

-----

# 模型卡与许可证

下载一个模型之前，要先看两样东西：**模型卡（Model
Card）**——它能做什么、不能做什么、怎么训的；**许可证（License）**——你能不能用、怎么用、能不能商用。属于
[LM RoadMap](0858_LM_RoadMap.md)，开放程度见
[开源与闭源模型对比](0862_LM_Intro_OpenClosed.md)。

## 模型卡

模型卡（Mitchell 等 2019）是模型的"说明书"，在 Hugging Face 上就是仓库的 `README.md`，通常含：

| 信息      | 看什么                                 |
| ------- | ----------------------------------- |
| 模型概述    | 架构、参数量、是否 MoE、上下文长度、Base / Instruct |
| 训练数据    | 数据来源、语言构成、截止日期、是否含代码 / 合成数据         |
| 训练过程    | 算力、阶段（预训练 / SFT / 对齐）               |
| 评测结果    | 通用基准、领域基准，注意与你的任务是否相关               |
| 预期用途与限制 | 适用场景、不推荐场景                          |
| 偏见与安全   | 已知偏见、安全评估、红队结果                      |
| 使用方法    | 对话模板、推理示例、推荐采样参数                    |
| 许可证     | 授权条款                                |
| 引用      | 论文与引用格式                             |

表中两列：信息、看什么。**对话模板（chat template）** 尤其重要：用错模板（特殊 token、角色标记）会让 Instruct
模型表现大幅变差，见 [Transformers 推理入门](0884_LM_Intro_TransformersInfer.md)。

## 常见许可证

| 许可证                         | 特点                                              | 商用                           |
| --------------------------- | ----------------------------------------------- | ---------------------------- |
| **Apache 2.0**              | 宽松，可商用、修改、分发，含专利授权                              | 可（Qwen 多数模型、Mistral 部分、OLMo） |
| **MIT**                     | 非常宽松                                            | 可（DeepSeek-R1 等）             |
| **LLaMA Community License** | 开放权重，**月活超 7 亿需另行申请**；有可接受使用政策；衍生模型名称需含 "Llama" | 一般可（有条件）                     |
| **Gemma Terms of Use**      | 可商用，有使用限制与合规条款                                  | 可（有条件）                       |
| **OpenRAIL / RAIL**         | 附带**负责任使用**限制（禁用于特定有害用途）                        | 可（有行为限制）                     |
| **CC BY-NC / 非商用协议**        | 禁止商业用途                                          | **否**                        |
| **研究许可（Research Only）**     | 仅限研究                                            | **否**                        |
| **自定义商业协议**                 | 如 Qwen 部分大尺寸、Yi 需申请                             | 视条款                          |

表中三列：许可证、特点、商用。**条款随版本变化**，以官方仓库当前 `LICENSE` 为准。

## 合规检查清单

1.  **商用许可**：是否允许、是否有用户量 / 营收门槛；
2.  **衍生模型**：微调、量化、合并后能否再分发？是否需保留署名 / 许可证 / 命名规则；
3.  **可接受使用政策**：禁止的用途（武器、监控、医疗诊断等）；
4.  **训练数据来源**：版权争议、个人信息风险，见 [版权与合规](1168_LM_Safety_Copyright.md)；
5.  **输出使用**：能否用模型输出训练其他模型（部分协议禁止，如用 LLaMA 输出训练非 LLaMA 模型的限制已逐步放开，仍需核对）；
6.  **地区与出口管制**：部分模型有地区限制；
7.  **依赖的第三方**：Tokenizer、数据集、LoRA 适配器的许可证；
8.  **记录**：在内部台账记录模型来源、版本、许可证、审批人。

## 数据与权重许可证的区别

  - **权重许可**与**代码许可**可能不同（代码 Apache 2.0，权重另有协议）；
  - **数据集许可**：用于微调的数据集（Alpaca、ShareGPT 等）可能含不可商用条款；
  - **合成数据**：用闭源模型输出生成的数据，要看其服务条款是否允许用来训练竞品模型。

## 实践

  - 在 Hugging Face 仓库页面 Tag 区查看 `license:` 字段；
  - 下载前阅读 `README.md` 与 `LICENSE`；
  - 对 gated 模型（需同意条款后才能下载），见
    [模型下载与缓存管理](0882_LM_Intro_ModelDownload.md)；
  - 企业使用建议法务审阅。

## Reference

  - [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)
  - [Hugging Face - Model
    Cards](https://huggingface.co/docs/hub/model-cards)
  - [Open Source Initiative - OSAID](https://opensource.org/ai)
  - [Llama 3 Community
    License](https://github.com/meta-llama/llama3/blob/main/LICENSE)
