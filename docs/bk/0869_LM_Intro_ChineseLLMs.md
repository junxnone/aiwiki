-----

| Title     | LM Intro ChineseLLMs                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:06:14Z`                                |
| Updated @ | `2026-12-02T10:06:14Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/869) |

-----

# 国产大模型概览

国内大模型发展快、选择多：既有互联网与云厂商的通用模型，也有创业公司的专精模型，以及一批**开放权重**模型。本文给出分类框架（不追求列全型号，因为迭代极快），属于
[LM RoadMap](0858_LM_RoadMap.md)，全球生态见
[主流厂商与模型生态](0868_LM_Intro_Vendors.md)。

## 分类

| 类别            | 代表                                                                      | 说明                                                       |
| ------------- | ----------------------------------------------------------------------- | -------------------------------------------------------- |
| **互联网 / 云厂商** | 阿里（Qwen 通义千问）、字节（豆包 Doubao）、百度（文心 ERNIE）、腾讯（混元 Hunyuan）、华为（盘古）、京东 / 美团等 | 通用模型 + 云上 API 平台 + 行业方案                                  |
| **创业公司**      | DeepSeek、智谱 AI（GLM）、月之暗面（Kimi）、MiniMax、零一万物（Yi）、阶跃星辰、百川                 | 竞争集中在推理、长上下文、多模态、性价比                                     |
| **研究机构 / 高校** | 上海 AI Lab（书生 InternLM / InternVL）、北京智源（BAAI：悟道、BGE）、清华（GLM / ChatGLM）   | 开源与学术影响力                                                 |
| **垂直行业**      | 医疗、金融、法律、教育、科研领域模型                                                      | 基于通用模型继续预训练 / 微调，见 [领域模型构建流程](0958_LM_FT_DomainModel.md) |

表中三列：类别、代表、说明。

## 开放权重的主要选择

  - **Qwen 系列**：覆盖 0.5B 到 70B+ 与 MoE，含文本、代码、数学、VL、Audio、Omni，许可证友好（多数
    Apache 2.0）；
  - **DeepSeek**：V3（MoE，MLA 与 FP8 训练）、R1（强化学习推理）及蒸馏小模型；
  - **GLM / ChatGLM**：对话与工具调用能力，多模态 GLM-4V；
  - **InternLM / InternVL**：书生系列，长上下文与多模态；
  - **Yi、Baichuan、MiniCPM（面壁）**：MiniCPM 面向端侧小模型；
  - **Embedding / 重排序**：BGE（智源）、GTE、Qwen-Embedding，用于 RAG，见 [Embedding
    模型选型](1067_LM_RAG_EmbeddingModels.md)。

## 特点与取舍

  - **中文能力**：词表对中文友好（一个汉字约 1–1.5 token），中文理解与知识面更贴近国内场景，见 [词表与 Token
    化概览](0909_LM_Basics_Tokenization.md)；
  - **性价比**：API 价格竞争激烈，部分厂商提供免费额度或极低价档；
  - **合规**：国内服务需符合生成式 AI 备案与内容安全要求，见
    [合规与监管概览](1149_LM_Safety_Regulation.md)；
  - **算力生态**：昇腾、寒武纪等国产芯片适配逐步完善；
  - **工具链**：魔搭 ModelScope、百炼、方舟等平台提供一站式训练 / 部署。

## 选型建议

1.  中文客服 / 知识库 / 写作：优先 Qwen、DeepSeek、GLM、豆包等中文强模型，配合 RAG；
2.  需要私有化：Qwen / DeepSeek / GLM 等开放权重，见
    [模型与硬件匹配](0866_LM_Intro_HardwareMatch.md)；
3.  端侧：MiniCPM、Qwen 小尺寸，见 [端侧与手机部署](1032_LM_Deploy_Mobile.md)；
4.  评测以自有数据为准，见 [评测集构建](1138_LM_Eval_DatasetConstruction.md)。

## Reference

  - [OpenCompass 司南](https://opencompass.org.cn/)
  - [ModelScope 魔搭社区](https://modelscope.cn/)
  - [Qwen](https://github.com/QwenLM/Qwen3) /
    [DeepSeek](https://github.com/deepseek-ai) /
    [GLM](https://github.com/THUDM)
