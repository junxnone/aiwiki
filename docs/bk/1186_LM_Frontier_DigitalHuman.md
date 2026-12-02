-----

| Title     | LM Frontier DigitalHuman                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:09:49Z`                                 |
| Updated @ | `2026-12-02T13:09:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1186) |

-----

# 数字人与虚拟角色

**数字人（Digital Human）/
虚拟角色**是能说话、有表情与动作、可与人交互的数字化形象，用于直播带货、客服导览、教育培训、陪伴与娱乐、虚拟偶像。大模型使其具备**对话大脑**，语音、图像、视频生成技术提供**声音与形象**。属于
[LM RoadMap](0858_LM_RoadMap.md)。

## 系统组成

``` mermaid
flowchart LR
    U["用户（语音 / 文字 / 视频）"] --> ASR["语音识别 ASR"] --> LLM["大脑：LLM / Agent（人设、记忆、知识库、工具）"] --> TTS["语音合成 TTS（音色 / 情感）"] --> AV["形象驱动：口型同步 + 表情 + 手势 + 身体动作"] --> R["渲染：2D 视频 / 3D 引擎 / 实时流"] --> O["用户看到的数字人"]
    LLM --> E["情绪 / 动作指令（标签、事件）"] --> AV
```

图中：感知（ASR）→ 思考（LLM）→ 表达（TTS）→ 形象驱动与渲染；大脑还应输出**情绪与动作指令**来驱动表情与肢体。

| 组件            | 技术与代表                                                                                                                                                                |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **大脑**        | LLM + 人设提示 + 长期记忆 + RAG（品牌 / 产品知识）+ 工具，见 [系统提示与角色设定](1067_LM_Prompt_SystemPrompt.md)、[Agent 记忆](1088_LM_Agent_Memory.md)、[长期记忆与个性化](1096_LM_Agent_LongTermMemory.md) |
| **语音**        | ASR、TTS（零样本音色克隆、情感控制）、实时语音模型，见 [语音识别 ASR](1126_LM_Speech_ASR.md)、[语音合成 TTS](1127_LM_Speech_TTS.md)、[全模态与实时语音](1128_LM_Speech_Omni.md)                                |
| **形象生成 / 建模** | 照片 / 视频 → 2D 形象；扫描 / 扩散生成 3D 角色；**3D 高斯 / NeRF 头像**，见 [3D 生成](1132_LM_Diffusion_3DGeneration.md)                                                                     |
| **驱动（说话与表情）** | 音频驱动口型 / 头部 / 表情；文本 / 音频 → 全身动作                                                                                                                                      |
| **渲染与交互**     | 实时渲染（Unreal / Unity / WebGL）、视频流（WebRTC）、低延迟                                                                                                                         |

表中两列：组件、技术与代表。

## 形象与驱动技术

### 1\. 2D / 视频型数字人

| 方法                        | 说明                             | 代表                                                                                                                                                            |
| ------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **音频驱动说话头（Talking Head）** | 单张照片 + 音频 → 说话视频（头部 / 口型 / 表情） | **SadTalker、Wav2Lip（口型迁移）、MuseTalk（实时口型）、EchoMimic、Hallo / Hallo2 / Hallo3、LivePortrait（表情迁移）、EMO / VASA-1（微软，实时高质量）、AniPortrait、V-Express、Sonic、OmniAvatar** |
| **扩散 / DiT 的人像视频**        | 以音频为条件的视频扩散，同步表情、头部与上身动作       | **EMO、Loopy（字节）、OmniHuman-1（字节）、Hunyuan-Avatar、StableAvatar、Wan-S2V / InfiniteTalk、HeyGen / Synthesia / D-ID 等商业产品**                                          |
| **视频换脸 / 重演**             | 参考人物 + 驱动视频                    | FaceFusion、AnimateAnyone、MimicMotion、Champ、Wan-Animate，见 [视频生成 Sora](1131_LM_Diffusion_VideoGeneration.md)                                                    |
| **实时数字人（直播 / 对话）**        | 低延迟口型 + 预制动作片段拼接 + 语音流式        | 各商业平台、**LiveTalking / MuseTalk / Ultralight-Digital-Human** 开源                                                                                                |

表中三列：方法、说明、代表。

### 2\. 3D 数字人与虚拟角色

  - **参数化人体 / 面部模型**：**SMPL /
    SMPL-X（身体）、FLAME（面部）、MetaHuman（Epic，高保真）、ARKit
    Blendshape（52 个混合形状）**；
  - **从视频 / 照片重建**：**3D 高斯头像（GaussianAvatars、Gaussian Head Avatar）、NeRF
    头像（HeadNeRF）、PIFuHD / ECON（隐式重建）、LHM / GAGAvatar（单图 3D 数字人）**，见
    [3D 生成](1132_LM_Diffusion_3DGeneration.md)；
  - **驱动**：音频 → blendshape / 3DMM
    参数（**Audio2Face（NVIDIA）、FaceFormer、EmoTalk、UniTalker**）；文本
    / 音频 → **全身动作生成**（**MDM / MotionGPT / T2M-GPT / EMAGE（共语手势）/
    DiffSHEG / TalkSHOW、Motion-X**）；
  - **渲染**：Unreal Engine / Unity / three.js / Gaussian Splatting
    实时渲染；VTuber 工具（VRM / VRChat / Live2D）；
  - **虚拟偶像 / 虚拟主播**：初音未来、洛天依、A-SOUL、AI VTuber（**Neuro-sama**：LLM 驱动的 AI
    主播）。

### 3\. 口型同步与情感表达

  - **口型（Lip-sync）**：音素 → 视素（viseme）映射，或端到端音频—视频（Wav2Lip / MuseTalk 的
    latent 修复）；评估 **LSE-C / LSE-D（SyncNet 置信度 / 距离）**；
  - **情感与表情**：**情感标签 / 文本情绪 → 表情参数**，情感 TTS 与表情一致；微表情、眨眼、头部自然晃动；
  - **手势与体态**：**共语手势（Co-speech Gesture）生成**（语音 / 文本驱动），避免"僵硬站桩"；
  - **视线与交互**：视线跟随、轮流说话、打断处理（全双工），见 [全模态与实时语音](1128_LM_Speech_Omni.md)；
  - **多模态一致性**：声音、表情、动作与语义情绪匹配。

## 对话与"灵魂"：LLM 角色化

  - **人设（Persona）**：背景故事、性格、语言风格、价值观、边界；系统提示 + 少样本 +
    微调（**角色扮演微调：Character-LLM、CharacterGLM、Higgs-Llama、RoleLLM、Ditto**）；
  - **记忆**：短期（对话）+ 长期（用户偏好、关系、共同经历）+ **情景记忆**，保持一致与"熟悉感"，见 [Agent
    记忆](1088_LM_Agent_Memory.md)；
  - **知识接地**：企业数字员工 / 客服接 RAG 与业务系统，见 [LM
    RAG](0461_LM_RAG.md)、[聊天机器人与客服](1103_LM_App_CustomerService.md)；
  - **情绪与关系建模**：陪伴类应用（Character.AI、Replika、星野 / Talkie / 猫箱 / 筑梦岛 /
    MiniMax 的海螺 / Inworld）；**情感计算**与长期互动；
  - **多角色 / 游戏 NPC**：Inworld、**NVIDIA ACE（Avatar Cloud Engine：ASR + LLM
    + TTS + Audio2Face 的 NPC 套件）**、Convai、Generative Agents（斯坦福"小镇"）；
  - **一致性与出戏（Out-of-character）**：长对话中保持人设，避免泄露"我是 AI
    模型"的不当内容（同时要遵守披露要求）。

## 应用场景

| 场景                   | 说明                                                    |
| -------------------- | ----------------------------------------------------- |
| **直播带货 / 营销 24h**    | 数字主播（讲解、答疑、互动），降低人力；需合规（广告法、AI 标识）                    |
| **客服 / 导览 / 政务服务窗口** | 数字员工 / 虚拟大堂经理；多模态交互                                   |
| **教育培训**             | 虚拟教师 / 口语陪练 / 个性化讲解 / 企业培训视频（HeyGen / Synthesia 批量生成） |
| **内容创作**             | 短视频口播、虚拟 UP 主 / 偶像、动画配音、多语种本地化（唇形同步翻译配音）              |
| **陪伴 / 社交 / 心理支持**   | AI 伴侣、角色扮演；**未成年人保护与情感依赖风险**                          |
| **游戏 / 元宇宙 NPC**     | 有记忆、会对话的 NPC                                          |
| **医疗 / 康复 / 老年陪伴**   | 虚拟健康助手（需严格安全边界）                                       |
| **远程会议替身 / 数字分身**    | 个人数字孪生（需授权与防滥用）                                       |
| **逝者复现（Griefbots）**  | 伦理敏感                                                  |

表中两列：场景、说明。

## 评估

| 维度             | 指标 / 方法                                                    |
| -------------- | ---------------------------------------------------------- |
| **口型同步**       | LSE-C / LSE-D（SyncNet）、用户评分                                |
| **视觉质量与身份保持**  | FID / FVD / CSIM（身份相似）/ PSNR / SSIM / LPIPS / 主观 MOS       |
| **表情 / 动作自然度** | 用户主观评价、Beat Align（手势与语音节奏对齐）、FGD                           |
| **语音质量**       | MOS / WER / 说话人相似度，见 [语音合成 TTS](1127_LM_Speech_TTS.md)     |
| **对话质量**       | 人设一致性、知识准确（忠实度）、情感恰当、安全，见 [对话系统设计](1101_LM_App_Chatbot.md) |
| **实时性**        | 端到端延迟（用户说完→数字人开口）\< 1–1.5 s；帧率（25–30 fps）；首帧时间             |
| **交互体验**       | 打断响应、自然度、恐怖谷效应、用户留存 / 满意度                                  |
| **业务指标**       | 转化率、人工节省、会话完成率                                             |

表中两列：维度、指标 / 方法。

## 工程挑战

  - **端到端延迟**：ASR + LLM + TTS + 视频生成 / 渲染串行累计，需**全链路流式与并行**（LLM 流式 → TTS
    流式 → 口型实时驱动），见 [流式输出
    SSE](1061_LM_Deploy_Streaming.md)；扩散人像视频生成较慢，实时场景多用**轻量口型驱动
    + 预制素材**或**少步蒸馏 / 实时模型**，见 [扩散模型加速 LCM](1140_LM_Diffusion_LCM.md)；
  - **算力与成本**：实时视频生成需 GPU；并发会话成本高，见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)；
  - **形象 / 声音一致性**：长视频身份漂移、牙齿 / 手部伪影、背景闪烁；
  - **恐怖谷**：接近真人但不完美会引发不适——风格化形象（卡通 / 二次元）更安全；
  - **打断与轮次管理**：数字人说话时被用户打断；
  - **多语言与口音**；
  - **内容安全**：对话审核（输入输出）、防止诱导越权 / 色情 / 暴力 / 虚假承诺，见
    [输出过滤与审核](1157_LM_Safety_OutputModeration.md)、[内容安全与护栏](1164_LM_Safety_Guardrails.md)；
  - **部署形态**：云端渲染 + 视频流（WebRTC）/ 端侧渲染（手机 / 大屏 / 一体机）。

## 伦理、合规与风险

| 风险                  | 说明 / 对策                                                                                                                     |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **肖像权 / 声音权 / 人格权** | 未经授权克隆真人形象与声音；**必须取得明确授权**，保留授权记录；对公众人物 / 逝者更敏感                                                                             |
| **深度伪造与欺诈**         | 冒充熟人 / 高管诈骗、虚假信息；**水印与可追溯**、限制克隆功能、活体 / 同意校验，见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)、[生成内容检测](1144_LM_AIGC_Detection.md) |
| **披露义务**            | 明确告知用户在与 AI 交流；**生成内容显著标识**（中国《深度合成管理规定》《AI 生成合成内容标识办法》、欧盟 AI Act 第 50 条），见 [合规与监管概览](1160_LM_Safety_Regulation.md)         |
| **情感依赖与未成年人**       | 陪伴类产品可能导致依赖、操纵与有害引导；**未成年人保护、心理危机识别与转介、防沉迷**（已有诉讼与监管行动）                                                                     |
| **隐私**              | 采集的人脸 / 声纹 / 对话属于敏感个人信息，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)                                                              |
| **广告与消费者保护**        | 数字主播夸大宣传、虚假承诺；需符合广告法                                                                                                        |
| **偏见与刻板印象**         | 形象与人设设计中的性别 / 种族刻板，见 [偏见与公平性](1166_LM_Safety_Bias.md)                                                                       |
| **版权**              | 角色形象 / IP、声音、训练数据，见 [版权与合规](1168_LM_Safety_Copyright.md)                                                                    |
| **就业与社会影响**         | 数字人替代岗位的讨论                                                                                                                  |
| **逝者数字复现**          | 家属同意、尊严与心理影响                                                                                                                |

表中两列：风险、说明 / 对策。

## 实践路线

1.  **定位**：明确场景（直播 / 客服 / 教育 / 陪伴）、对实时性与逼真度的要求、预算；
2.  **形象**：风格化 2D / 3D 起步（成本低、恐怖谷风险小）；逼真路线用 MuseTalk / LivePortrait /
    Hallo 系列或商业平台；
3.  **大脑**：LLM + 人设 + RAG + 记忆；输出情绪标签驱动表情，见 [Function
    Calling](1085_LM_Agent_FunctionCalling.md)；
4.  **声音**：授权音色克隆 + 流式 TTS；
5.  **管线流式化**，设定延迟预算；
6.  **安全与合规**：授权、标识、审核、未成年人保护、数据保护；
7.  **评测**：口型同步、延迟、对话质量、用户满意度；A/B，见 [A/B 测试](1056_LM_Deploy_ABTest.md)；
8.  开源起步：**MuseTalk / LivePortrait / SadTalker / Hallo /
    EchoMimic**（视觉）+ **CosyVoice / F5-TTS**（声音）+ **LiveTalking /
    Open-LLM-VTuber / Fay**（集成），见 [语音合成 TTS](1127_LM_Speech_TTS.md)。

## Reference

  - [Wav2Lip](https://arxiv.org/abs/2008.10010) /
    [SadTalker](https://arxiv.org/abs/2211.12194) /
    [MuseTalk](https://arxiv.org/abs/2410.10122)
  - [EMO: Emote Portrait Alive](https://arxiv.org/abs/2402.17485) /
    [VASA-1](https://arxiv.org/abs/2404.10667) /
    [OmniHuman-1](https://arxiv.org/abs/2502.01061)
  - [LivePortrait](https://arxiv.org/abs/2407.03168) /
    [Hallo](https://arxiv.org/abs/2406.08801)
  - [Generative Agents: Interactive Simulacra of Human
    Behavior](https://arxiv.org/abs/2304.03442)
  - [Role-Play with Large Language
    Models](https://arxiv.org/abs/2305.16367)
  - [NVIDIA ACE](https://developer.nvidia.com/ace) /
    [Audio2Face](https://developer.nvidia.com/ace/audio2face)
  - [SMPL-X](https://smpl-x.is.tue.mpg.de/) /
    [MetaHuman](https://www.unrealengine.com/metahuman)
