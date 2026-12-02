---
Title | LM AIGC Detection
-- | --
Created @ | `2026-12-02T12:26:41Z`
Updated @| `2026-12-02T12:26:41Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1144)

---
# 生成内容检测

AI 生成的文本、图像、音频、视频越来越逼真，**检测"这是不是 AI 生成的"**成为平台治理、学术诚信、新闻核查与反欺诈的现实需求。但这是一场**攻防博弈**，没有完美的检测器。属于 [LM RoadMap](0858_LM_RoadMap.md)，主动标识见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)。

## 两条技术路线

```mermaid
flowchart TD
    A["如何识别 AI 生成内容"] --> B["被动检测（Post-hoc）：分析内容本身的统计 / 伪影特征"]
    A --> C["主动标识（Provenance）：生成时嵌入水印 / 元数据 / 签名"]
    B --> B1["文本：困惑度 / 突发性、分类器、DetectGPT"]
    B --> B2["图像 / 视频：频域伪影、CNN / ViT 检测器、扩散指纹"]
    B --> B3["音频：声码器伪影、ASVspoof 防伪"]
    C --> C1["统计水印（Kirchenbauer）、隐写水印（SynthID、Stable Signature）"]
    C --> C2["C2PA 内容凭证（元数据 + 签名）"]
```

图中：被动检测不需要生成方配合但可靠性有限；主动标识可靠但需要生成方参与，并且可能被移除。

## 文本检测

方法 | 原理 | 局限
-- | -- | --
**困惑度 / 突发性（Burstiness）** | AI 文本平均困惑度更低、句子复杂度更均匀（GPTZero 早期） | 对非母语写作、经典文本误判（美国《独立宣言》曾被判 AI）；改写即可绕过
**监督分类器** | 在"人类 / AI"语料上训练（OpenAI classifier、RoBERTa 检测器、Originality、Turnitin） | **泛化差**：对新模型 / 新领域 / 改写失效；OpenAI 已因低准确率下线其分类器
**零样本统计检测**（DetectGPT、Fast-DetectGPT、Binoculars） | 利用文本在代理模型对数概率曲率上的差异 | 需要合适代理模型；对强改写、短文本弱
**水印检测** | 检测生成时植入的统计偏置 | 需要生成方启用，见下文
**溯源 / 风格计量** | 作者归属分析 | 需要参照语料
**人类专家** | 常识 / 事实性错误、套话 | 表现接近随机，易受偏见影响

表中三列：方法、原理、局限。

**核心问题**：

1. **误报（把人类写作判为 AI）后果严重**：学术指控、求职；对**非英语母语者**的误报率显著更高（Liang et al., 2023）；
2. **易被规避**：释义工具、换词、"人性化"重写、提示（"写得不像 AI"）即可大幅降低检测率；
3. **模型进步使特征消失**：RLHF 后的模型与人类分布更接近；
4. **短文本无统计能力**（< 100–200 词）；
5. 因此**不应将检测分数作为唯一证据**，更不应作为惩戒依据。

## 图像 / 视频检测

- **特征**：生成模型留下的**频域伪影**（上采样 / 反卷积的周期性痕迹）、纹理不一致、光照 / 反射 / 阴影物理错误、手指 / 牙齿 / 文字异常、眼部高光、背景扭曲、帧间闪烁与口型不同步（视频 / 深度伪造）；
- **检测器**：基于 CNN / ViT 在真实 / 生成图像对上训练（UnivFD：基于 CLIP 特征的通用检测、AEROBLADE：用 VAE 重建误差、DIRE：扩散重建误差、DE-FAKE、Community Forensics、**AIDE**）；视频：**FaceForensics++、Celeb-DF、DFDC** 数据集上的深伪检测（Xception、MesoNet、Capsule、时序模型）；
- **泛化难题**：在 A 生成器上训练的检测器对 B 生成器 / 新扩散模型、**压缩 / 缩放 / 截图 / 社交平台转码**后性能大降；
- **基准**：GenImage、DiffusionDB、Synthbuster、**Chameleon / AI-GenBench**、Deepfake-Eval-2024（真实野外深伪）——野外数据上检测器准确率远低于学术基准；
- **多模态 LLM 做检测**：用 VLM 解释"为何像 AI"（FakeVLM、LEGION），可解释但并不更可靠。

## 音频 / 语音检测

- **反欺骗（Anti-spoofing / ASVspoof 挑战）**：检测合成 / 转换语音（TTS、声音克隆）与重放攻击；
- 特征：声码器伪影（高频相位异常）、韵律与呼吸不自然；模型：AASIST、RawNet2、wav2vec2-based、**SSL 特征 + 分类器**；
- 数据：ASVspoof 2019/2021/5、**In-the-Wild**、MLAAD、**CodecFake**（神经编解码生成）；
- **挑战**：新 TTS 快速演进、电话信道压缩、噪声；对**声音克隆诈骗**的实时检测需求大；
- 应对：**声纹 + 活体 + 多因素验证**，不要单靠"听起来像"，见 [语音合成 TTS](1127_LM_Speech_TTS.md)、[语音识别 ASR](1126_LM_Speech_ASR.md)。

## 溯源与主动标识

方法 | 说明
-- | --
**C2PA / 内容凭证（Content Credentials）** | 对媒体的来源与编辑历史做**加密签名元数据**（Adobe、微软、Google、OpenAI、Sony、Leica 等）；可验证"由 X 工具生成 / 相机拍摄"；**易被截图 / 去元数据剥离**
**不可见水印** | 嵌入像素 / 频域 / 潜空间的隐写信号（**SynthID、Stable Signature、Tree-Ring、Gaussian Shading**）；音频：**AudioSeal**；文本：统计水印；详见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)
**可见标识** | 标注 "AI 生成"（中国《人工智能生成合成内容标识办法》要求显式 + 隐式标识）
**生成日志 / 指纹库 / 反向检索** | 服务方保留生成记录，提供"是否由我生成"查询接口
**相机端真实性（Content Authenticity at capture）** | 拍摄时签名（"证明为真"而非"证明为假"）

表中两列：方法、说明。**业界趋势：从"检测假"转向"证明真 + 标注 AI + 多层防御"。**

## 性能的现实

- 实验室基准高准确率（> 95%）不等于现实表现：**换生成器、压缩、对抗处理**后常降到接近随机；
- **对抗攻击**：对检测器的梯度攻击、加噪、重新编码、风格迁移、对抗性后处理（"detector-evasion"）；
- **base rate 问题**：若真实内容占绝大多数，即使误报率 1%，被标为"AI"的内容中大部分仍是真实内容；
- 报告指标时要给出**不同阈值下的 TPR / FPR 曲线**，并强调**在目标分布上的实测**。

## 使用建议

场景 | 建议
-- | --
**教育 / 学术诚信** | 不以检测器分数惩戒学生；改用**过程性评价**（草稿、版本历史、口头答辩、课堂写作）、明确 AI 使用政策
**平台内容治理** | **多信号融合**：生成方水印 / C2PA + 检测器 + 行为 / 账号特征 + 人工审核 + 用户举报；高风险内容人工复核
**新闻 / 事实核查** | 溯源（反向图片搜索、元数据、原始来源）+ 多工具交叉 + 专业取证；强调"无法确定"也是合法结论
**反欺诈（语音 / 视频通话）** | 多因素验证、回拨确认、暗号；不依赖单一检测器
**企业合规** | 对自家生成内容加水印 + 凭证；对外部输入做风险分级
**开发检测器** | 用多生成器、多后处理（压缩 / 缩放 / 截图）、野外数据评测；持续更新；校准阈值；报告误报率

表中两列：场景、建议。

## 法规与伦理

- **各地要求 AI 内容标识**：中国《互联网信息服务深度合成管理规定》《生成式 AI 服务管理暂行办法》《人工智能生成合成内容标识办法》；欧盟 **AI Act 第 50 条**透明度义务；美国州法与自愿承诺；见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
- **深度伪造危害**：诈骗、选举干扰、非自愿私密影像（NCII）、名誉侵害；
- **检测的伦理**：避免错误指控、保护弱势群体（非母语者）、透明告知局限；
- **隐私**：检测过程中的用户内容处理，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)；
- 相关主题：[版权与合规](1168_LM_Safety_Copyright.md)、[红队测试与越狱](1163_LM_Safety_RedTeam.md)。

## Reference

- [DetectGPT](https://arxiv.org/abs/2301.11305) / [Fast-DetectGPT](https://arxiv.org/abs/2310.05130) / [Binoculars](https://arxiv.org/abs/2401.12070)
- [GPT detectors are biased against non-native English writers](https://arxiv.org/abs/2304.02819)
- [Can AI-Generated Text be Reliably Detected?](https://arxiv.org/abs/2303.11156)
- [Towards Universal Fake Image Detectors that Generalize Across Generative Models (UnivFD)](https://arxiv.org/abs/2302.10174)
- [ASVspoof](https://www.asvspoof.org/) / [Deepfake-Eval-2024](https://arxiv.org/abs/2503.02857)
- [C2PA](https://c2pa.org/)

