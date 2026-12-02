---
Title | LM Safety Copyright
-- | --
Created @ | `2026-12-02T12:45:26Z`
Updated @| `2026-12-02T12:45:26Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1168)

---
# 版权与合规

生成式 AI 引发的版权问题横跨三个环节：**训练数据**（用受版权作品训练是否合法）、**模型输出**（是否复现 / 侵权，输出是否享有版权）、**使用与分发**（开源许可证、模型许可、商用条款）。法律仍在快速演进，各法域结论不同，**本文为技术与合规视角的概览，不构成法律意见**。属于 [LM RoadMap](0858_LM_RoadMap.md)，模型许可见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)。

## 三大问题域

```mermaid
flowchart TD
    A["生成式 AI 版权与合规"] --> B["输入侧：训练数据的合法性（抓取、授权、TDM 例外、退出机制）"]
    A --> C["模型侧：权重是否构成'复制'？模型许可证与使用限制"]
    A --> D["输出侧：输出是否侵权（复述 / 近似 / 风格）？输出是否可享版权？谁拥有？"]
    A --> E["使用侧：开源代码许可（GPL 传染性）、商业条款、赔偿（Indemnity）、署名与披露"]
```

图中：从训练输入到权重、输出与使用，每一环节都有各自的法律问题。

## 输入侧：训练数据

### 各法域的主要制度

法域 | 制度 / 倾向 | 要点
-- | -- | --
**美国** | **合理使用（Fair Use）**四要素分析（目的与性质、作品性质、使用量、市场影响） | **案件进行中，结论分化**：2025 年 *Bartz v. Anthropic* 与 *Kadrey v. Meta* 的初审裁决倾向认为**用合法获取的书籍训练具有高度"转化性"属合理使用**，但**使用盗版来源（影子图书馆）不被豁免**（Anthropic 随后以约 15 亿美元和解）；*Thomson Reuters v. Ross*（非生成式 AI）认定不构成合理使用；*NYT v. OpenAI / Microsoft*、*Getty v. Stability*、音乐厂商诉 Suno / Udio 等仍在审理 / 已部分和解；"**市场稀释**"（输出与原作竞争）理论受到关注
**欧盟** | **DSM 指令 TDM 例外**：科研机构例外；**商业性文本与数据挖掘允许，但权利人可"选择退出（opt-out）"**（机器可读方式，如 robots.txt、元数据）；**AI Act**要求 GPAI 提供者制定遵守版权与 opt-out 的政策并公开训练数据摘要 | 德国 *Kneschke v. LAION* 判决支持科研 TDM 例外；opt-out 的有效形式仍在讨论
**英国** | 现行 TDM 例外仅限非商业研究；政府咨询拟引入带 opt-out 的商业例外（有争议） | *Getty v. Stability*（高等法院 2025：二级侵权主张被驳回，商标部分有限成立）
**日本** | **著作权法第 30 条之四**：为"信息解析"等**不以享受作品表达为目的**的使用原则上允许（对 AI 训练较宽松），但不得"不当损害权利人利益" | 全球最宽松之一
**新加坡 / 以色列 / 韩国（部分）** | 计算分析例外 / 合理使用倾向 | —
**中国** | 无明确 TDM 例外；《生成式 AI 服务管理暂行办法》要求训练数据**不得侵犯知识产权**；司法实践（如广州互联网法院"奥特曼"案：服务提供者承担相应注意义务）；北京互联网法院认定 AI 生成图片在**有人类智力投入时可享著作权** | 逐案判断，强调合理注意与平台责任
**印度 / 加拿大 / 澳大利亚** | 立法 / 咨询中 | —

表中三列：法域、制度 / 倾向、要点。

### 技术性合规做法

- **数据来源清单与授权**：优先使用**授权数据、公有领域、开放许可（CC0 / CC-BY）、自有 / 合作数据**；记录来源、许可证、抓取日期；
- **尊重退出机制**：robots.txt、`ai.txt`、TDM 保留声明（TDMRep）、**元数据 opt-out**、Do Not Train 注册表（Spawning 的 Have I Been Trained）、C2PA 的"禁止训练"断言；
- **避免影子图书馆 / 盗版来源**（已成为诉讼与和解的关键因素）；
- **数据文档（Datasheet）与可审计性**；
- **过滤与去重**：去除付费墙 / 登录后内容、明确声明禁止抓取的站点、重复版权文本（去重还可降低记忆，见 [成员推断与数据抽取](1154_LM_Safety_MembershipInference.md)）；
- **训练数据摘要公开**（AI Act 要求模板）；
- **授权采购与许可市场**：与出版商 / 图库 / 平台签订内容授权协议（Reddit、新闻机构、Shutterstock 等）、集体许可探索；
- 参见 [数据清洗与去重](0921_LM_Train_DataCleaning.md)、[多模态预训练数据](1121_LM_VLM_PretrainData.md)。

## 模型侧：权重与许可证

- **权重是否是"复制品"**：法律上尚无定论；多数观点认为模型是对数据的统计压缩，复制受保护表达仅在"记忆"时出现；
- **模型许可证类型**：

类型 | 例子 | 要点
-- | -- | --
**宽松开源（OSI 开源）** | Apache-2.0、MIT（Qwen 多数、Mistral 部分、DeepSeek-R1 MIT、gpt-oss Apache-2.0） | 商用自由，保留声明
**自定义"开放权重"许可** | **Llama 社区许可**（月活 > 7 亿需另授权、署名 "Built with Llama"、禁止用其输出改进其他大模型 / 部分条款）、**Gemma Terms**、**OpenRAIL 系列（BigScience / SD）**：含**使用限制**（禁止特定有害用途，下游需继承） | 非 OSI 定义的"开源"；需逐条核对
**非商业 / 研究许可** | CC-BY-NC（MusicGen 权重）、FLUX.1 [dev] 非商用、部分研究模型 | 商用需另行授权
**专有 API 条款** | OpenAI / Anthropic / Google 服务条款 | **禁止用输出训练竞争模型**；对输出权利、数据使用有约定，见 [模型窃取](1156_LM_Safety_ModelStealing.md)

表中三列：类型、例子、要点。
- **衍生模型的许可传导**：微调 / 合并 / 蒸馏自 Llama 等需沿用其许可与命名要求；合并多个许可不同的模型存在**许可冲突**风险；
- **数据集许可**：微调数据集（如 ShareGPT 数据来源不明、含 GPT 输出）的合规性需核查，见 [微调数据构造](0961_LM_FT_DataConstruction.md)、[蒸馏式对齐](0985_LM_FT_DistillAlignment.md)。

## 输出侧

### 输出是否侵权

风险模式 | 说明 | 对策
-- | -- | --
**逐字 / 近似复述（记忆）** | 输出复现受版权文本、代码、歌词、图像；诉讼的核心证据（NYT 案展示大段复述） | 训练去重、输出复述检测（Bloom filter / 后缀数组与已知作品比对）、拒答"请完整给出某书全文"，见 [输出过滤与审核](1157_LM_Safety_OutputModeration.md)
**代码许可证污染** | 代码助手输出与 GPL 等 copyleft 代码高度相似，引入许可证义务（Doe v. GitHub） | 公开代码匹配过滤、相似度检测与来源提示、企业可开启 "block suggestions matching public code"，见 [代码助手](1100_LM_App_CodeAssistant.md)
**风格模仿 / 在世艺术家** | "以某某画风"：风格本身通常不受版权保护，但可能涉及**不正当竞争、人格权、商标**及平台政策 | 避免以特定在世艺术家姓名为提示；提供补偿 / opt-out；见 [提示词与负向提示](1142_LM_Diffusion_Prompting.md)
**角色 / IP 生成** | 生成受保护角色（米老鼠、皮卡丘）可能构成侵权 / 商标侵权（迪士尼、环球诉 Midjourney） | IP 过滤、拒答、水印
**肖像 / 声音权** | 复刻真人形象 / 声音（名人、演员）；**NO FAKES Act 提案**、各州肖像权法、中国民法典肖像权与声音保护 | 授权与限制，见 [语音合成 TTS](1127_LM_Speech_TTS.md)、[生成内容检测](1144_LM_AIGC_Detection.md)
**商标与品牌** | 输出含他人商标 / Logo | 过滤 / 使用政策

表中三列：风险模式、说明、对策。

### 输出是否享有版权（可版权性）

- **美国版权局立场（2023 指南、2025 年 AI 版权报告第二部分）**：**纯 AI 生成内容不受版权保护**（需要人类作者身份）；**人类对 AI 输出的足够创造性选择 / 编排 / 修改**可对**人类贡献部分**主张版权；**仅提供提示词通常不足以构成作者身份**（*Thaler v. Perlmutter* 获法院支持；《Zarya of the Dawn》《A Single Piece of American Cheese》注册案例：后者因含大量人类选择与编辑的"Invoke"生成过程而获注册）；
- **中国**：北京互联网法院（李某诉刘某案，2023）认定**用户通过大量提示与参数调整生成的图片体现了个性化智力投入，可构成美术作品**；其他法院案例强调**需证明人的独创性贡献**，仍逐案判断；
- **英国**：CDPA 对"计算机生成作品"有 50 年保护的特殊规定（正在重新审视）；
- **欧盟**：要求"作者自己的智力创作"，纯 AI 输出一般不受保护；
- **实务**：保留**人类创作过程记录**（提示迭代、选择、修改、后期），以支持权利主张；商业条款通常约定"输出权利归用户"，但不代表法律上存在版权。

## 使用侧合规

- **商用条款与赔偿（Indemnity）**：Microsoft Copilot Copyright Commitment、Google、OpenAI Copyright Shield、Adobe Firefly（商用安全 + 赔偿）、Getty Generative AI 等为合规使用其输出的企业客户提供**知识产权侵权赔偿承诺**（有条件：需启用过滤、遵守使用规范）；选择供应商时核对；
- **披露与标识**：平台、出版、学术、广告对 AI 内容的披露要求，见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)、[合规与监管概览](1160_LM_Safety_Regulation.md)；
- **内部使用政策**：规定可输入的资料（禁止上传受保密 / 他人版权材料）、输出的复核与改写流程、第三方素材核查；
- **开源 / 代码**：使用 AI 生成代码需做**许可证扫描**（FOSSA、Black Duck、ScanCode）与相似代码检测；
- **出版与创作行业**：作者协会 / 平台规则（Kindle Direct Publishing 披露 AI 生成、比赛禁用规则、好莱坞 WGA / SAG-AFTRA 协议）。

## 企业合规清单

阶段 | 事项
-- | --
**数据采集** | 来源与许可证清单；是否尊重 robots / TDM opt-out；避免盗版 / 付费墙内容；个人信息合规，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)
**训练** | 去重 / 过滤；记录数据版本与处理；评估记忆风险；公开训练数据摘要（若适用）
**模型发布** | 选择并明确许可证；列出使用限制；发布模型卡 / 数据说明，见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)
**服务运营** | 输出复述 / 相似度检测、IP / 名人 / 在世艺术家过滤、版权投诉与下架（DMCA / 避风港类机制）流程、用户条款（禁止侵权使用）
**使用 / 采购** | 供应商赔偿条款与许可核查；内部使用政策；输出人工复核；保留创作过程记录
**监控** | 版权投诉统计、诉讼与法规动态追踪（法域差异）、定期合规审计

表中两列：阶段、事项。

## 趋势与不确定性

- **法律在演进**：大量诉讼（文字、图像、音乐、代码）将在未来几年陆续定调；**一个国家的判决不能直接套用到另一国**；
- **授权许可市场**兴起（出版商 / 图库 / 平台 / 音乐厂商与 AI 公司达成许可）；**集体管理组织**探索 AI 训练许可；
- **技术 + 法律并行**：opt-out 标准化（IETF AI Preferences、TDMRep、C2PA 训练断言）、训练数据溯源与归因、**版权补偿机制**；
- **输出层责任**：越来越强调**过滤与"保护措施"**是否到位（影响责任认定与赔偿承诺）。

## 实践建议

1. **默认使用授权 / 开放许可数据**，对网络抓取数据建立**opt-out 遵守与来源台账**；
2. **不使用盗版来源**；
3. **训练前去重、训练后做复述 / 记忆测试**（抽取评估），见 [成员推断与数据抽取](1154_LM_Safety_MembershipInference.md)；
4. 对外服务部署**输出相似度过滤、IP / 名人过滤与投诉处理机制**；
5. 选模型时**逐条读许可证**（商用门槛、署名、输出用途限制、衍生模型要求）；
6. 对关键商业资产（品牌图像、核心代码）的 AI 生成过程**保留人类创作记录**；
7. **采购带赔偿承诺的服务**并确认前置条件；
8. 建立**法务 + 技术 + 产品**的 AI 合规评审流程，持续跟踪法规，见 [合规与监管概览](1160_LM_Safety_Regulation.md)。

## Reference

- [U.S. Copyright Office: Copyright and Artificial Intelligence（Part 2: Copyrightability；Part 3: Generative AI Training）](https://www.copyright.gov/ai/)
- [EU DSM Directive Art. 3–4（TDM）& AI Act GPAI Code of Practice (Copyright chapter)](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai)
- [Foundation Models and Fair Use](https://arxiv.org/abs/2303.15715)
- [The Files are in the Computer: On Copyright, Memorization, and Generative AI](https://arxiv.org/abs/2404.12590)
- [Bartz v. Anthropic / Kadrey v. Meta 案件追踪](https://chatgptiseatingtheworld.com/)
- [日本 文化庁：AI 与著作权的思考](https://www.bunka.go.jp/seisaku/chosakuken/aiandcopyright.html)
- [Llama 社区许可协议](https://www.llama.com/llama3_1/license/)

