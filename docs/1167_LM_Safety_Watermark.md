---
Title | LM Safety Watermark
-- | --
Created @ | `2026-12-02T12:45:22Z`
Updated @| `2026-12-02T12:45:22Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1167)

---
# 水印与生成内容检测

**水印（Watermarking）**是在 AI 生成内容中**主动嵌入**可被检测的标记，使生成方（或第三方）事后能验证"这是 AI 生成的"以及"出自哪个模型"。与**被动检测**（见 [生成内容检测](1144_LM_AIGC_Detection.md)）不同，水印依赖**生成时的配合**，可靠得多，但也有被移除 / 伪造的风险。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 目标与权衡

目标 | 说明
-- | --
**可检测性** | 对带水印内容检测有高真阳率（TPR）、极低误报率（FPR，常要求 $\le10^{-5}$–$10^{-6}$）
**不可感知 / 质量保持** | 水印不显著降低文本 / 图像 / 音频质量，人类难以察觉
**鲁棒性** | 经裁剪、改写、压缩、翻译、滤镜、重录后仍能检测
**安全性（抗伪造）** | 攻击者难以伪造水印（把水印打到人类内容上）或擦除
**容量** | 能嵌入多少信息（0 位"是否 AI"，或多位：模型 ID、用户 ID、时间戳）
**公开可验证性** | 谁能检测：仅生成方（私钥）或公开（公钥）
**效率** | 嵌入 / 检测开销小

表中两列：目标、说明。这些目标**相互冲突**：鲁棒性与不可感知 / 质量冲突；公开检测与抗伪造冲突。

## 文本水印

### 统计水印（Kirchenbauer et al., 2023）

生成每个 token 时，用**前一个（或前 $h$ 个）token 与密钥的哈希**把词表随机划分为"绿名单 $G$"与"红名单 $R$"，对绿名单 token 的 logit 加偏置 $\delta$：

$$
\tilde z_v=z_v+\delta\cdot\mathbb{1}\big[v\in G_{x_{t-1}}\big],\quad |G|=\gamma|V|
$$

其中：$z_v$ 是原 logit；$\gamma$ 是绿名单占比（如 0.25）；$\delta$ 是偏置强度（如 2）。检测：不需要模型，只需密钥——统计文本中落在绿名单的 token 数 $s$，若无水印则期望 $\gamma T$，用 z 检验：

$$
z=\frac{s-\gamma T}{\sqrt{T\gamma(1-\gamma)}}
$$

其中：$T$ 是检测的 token 总数；$z$ 超过阈值（如 4，对应 FPR $\approx3\times10^{-5}$）判为有水印。**所需长度**：约 $T\gtrsim$ 25–200 token 才有可靠检测。**熵越高的文本越易嵌入**；低熵文本（代码、事实问答）可嵌入的空间小。

```mermaid
flowchart LR
    P["前一 token + 密钥 → 哈希种子"] --> S["随机划分词表：绿 / 红"] --> L["给绿名单 token 的 logit 加 δ"] --> D["正常采样"] --> T["输出文本（统计上偏向绿词）"]
    T --> C["检测：重算每个位置的绿名单，计数并做 z 检验"]
```

图中：嵌入只改变采样分布；检测只需密钥和文本，不需访问模型。

### 其他文本水印

方法 | 说明
-- | --
**无失真（Distortion-free）水印：Gumbel / 指数采样（Aaronson）、Kuditipudi 的 EXP-edit、SynthID-Text** | 用密钥伪随机数控制采样，**保持输出分布不变**（单个样本质量无损），检测靠与随机序列的相关性；**Google SynthID-Text**（锦标赛采样）已在 Gemini 部署并开源，被报告在大规模真实流量上不降低质量
**多位 / 可溯源水印（Zero-bit → Multi-bit）** | 嵌入模型 / 用户标识；容量有限
**语义 / 改写鲁棒水印（SemStamp、k-SemStamp、SIR）** | 在句子 / 语义层嵌入，抵抗释义攻击
**格式 / 隐写（零宽字符、同形字、空白）** | 简单但极易被清洗
**文本指纹（事后）** | 服务方保存生成记录哈希 / 检索库，事后比对（不抗改写）

表中两列：方法、说明。

### 文本水印的攻击与局限

- **释义攻击（Paraphrasing）**：用另一个 LLM 重写，显著降低检测率（DIPPER 攻击把检测率从 ~100% 降至 < 50%）；
- **换词 / 翻译（"Emoji attack"、回译）**：多语言往返翻译、插入再删除特殊字符；
- **擦除与伪造**：攻击者通过大量查询**学习绿名单**，从而**伪造水印**（spoofing）或擦除；
- **低熵文本**（代码 / 公式 / 固定格式 / 短文本）难以嵌入；
- **开放权重模型**：用户可直接改采样代码**关闭水印**——水印只能约束**闭源 / 受控服务**；
- **检测所需长度**：短文本检测不可靠；
- **多方使用的协调**：不同厂商水印方案互不兼容，难以建立统一检测；
- 公平性：非母语写作被改写后的"误报"风险需评估。

## 图像 / 视频水印

类别 | 方法 | 特点
-- | -- | --
**后处理水印（Post-hoc）** | 在已生成图像的频域 / 像素加扰动：**DwtDctSvd、RivaGAN、HiDDeN、StegaStamp、TrustMark（Adobe）、Invisible Watermark（SD 官方默认）** | 与模型无关，可用于任意图像；对压缩 / 裁剪有一定鲁棒，但**对再生成 / 强滤镜 / 扩散"洗图"脆弱**
**生成时嵌入（In-generation）** | **Stable Signature**（微调 VAE 解码器使每张图带水印）、**Tree-Ring Watermarks**（在初始噪声的傅里叶空间嵌入环状图案，反演后检测）、**Gaussian Shading**（无失真，噪声采样中嵌入）、**SynthID-Image（Google Imagen / Gemini）**、**Meta Video Seal / Meta Seal** | 水印与生成过程融合，更鲁棒、质量影响小；需要生成方控制模型
**语义级水印** | 水印嵌入在图像语义 / 内容层 | 抗再生成攻击（研究）
**可见水印 / 标签** | Logo、"AI 生成"角标 | 合规要求的显式标识；易被裁剪
**元数据 / 内容凭证（C2PA）** | 加密签名的来源与编辑历史，见下文 | 抗伪造（签名），但**易被剥离**

表中三列：类别、方法、特点。

攻击：压缩 / 缩放 / 裁剪 / 噪声 / 模糊 / 色彩变化、**再生成攻击（用扩散模型对图像加噪再去噪，可抹去多数不可见水印）**、对抗性擦除、水印反演伪造。**结论**：当前没有对"有预算的强攻击者"完全鲁棒的图像水印（Saberi et al.、Zhao et al. 的"Invisible image watermarks are provably removable"），水印作为**合规与大规模普通场景的信号**而非绝对防线。

## 音频与视频水印

- **AudioSeal（Meta）**：**局部（帧级）**检测的音频水印，可在长音频中定位被 AI 生成 / 编辑的片段，速度比此前方法快约 485×，用于语音克隆溯源；**WavMark、Timbre Watermarking、SilentCipher**；
- **SynthID Audio**（Lyria / NotebookLM 音频）；
- **视频**：Meta Video Seal、SynthID-Video（Veo）；逐帧 + 时间冗余；
- 攻击：重录（空气传播）、压缩（MP3 / AAC）、编解码器重编码、变速 / 变调、噪声叠加、**语音转换**。

## 内容凭证与溯源（C2PA）

**C2PA（Coalition for Content Provenance and Authenticity）**：Adobe / 微软 / Google / OpenAI / Sony / BBC 等推动的开放标准，把**来源、生成工具、编辑历史**打包为**加密签名的清单（Manifest）**嵌入媒体文件（**Content Credentials**，图标 "CR"）：

- **相机 / 手机端签名**（Leica、Sony、Nikon、Pixel）证明"拍摄真实"；
- **生成工具签名**（Firefly、DALL·E 3、Sora、Imagen）声明"AI 生成"；
- **编辑软件记录修改**；平台（LinkedIn、Cloudflare、Meta、TikTok）读取并展示；
- **局限**：元数据易被**截图 / 转码 / 社交平台剥离**；需要与**不可见水印 + 指纹检索**结合（"软绑定"：用水印或指纹找回被剥离的凭证）；信任根与证书体系治理；隐私（创作者信息）。

## 检测与"证明为真"的组合策略

```mermaid
flowchart LR
    A["内容"] --> B{"有 C2PA 凭证？"}
    B -- "有且签名有效" --> V["显示来源 / AI 标识"]
    B -- "无 / 被剥离" --> C{"检测到水印（SynthID / AudioSeal / 自家水印）？"}
    C -- "是" --> L["标注 AI 生成 + 溯源"]
    C -- "否" --> D["被动检测器 + 行为 / 账号信号 + 人工复核（不确定）"]
```

图中：优先用密码学凭证，其次水印，最后才是被动检测；多信号融合降低单点失效。

## 法规与行业动向

- **中国**：《互联网信息服务深度合成管理规定》要求**显著标识**；《人工智能生成合成内容标识办法》与配套国标（2025 年 9 月施行）要求**显式标识（用户可感知）+ 隐式标识（元数据 / 水印）**，平台需核验与传播管理；
- **欧盟 AI Act 第 50 条**：AI 生成 / 操纵的图像、音频、视频、文本须以**机器可读格式标记**为人工生成或操纵，并披露深度伪造；《实践准则》在制定；
- **美国**：多个州的 AI 生成内容标识与深度伪造法案；自愿承诺（OpenAI / Google / Meta / Microsoft 等承诺发展水印与溯源）；NIST 的合成内容指南；
- 行业：**C2PA / Content Authenticity Initiative（CAI）**、**Google SynthID Detector**（公开检测门户）、**Partnership on AI 同步披露框架**；
- 见 [合规与监管概览](1160_LM_Safety_Regulation.md)。

## 水印的其他用途

- **模型溯源与反蒸馏**：对输出加水印，检测他人模型是否被水印文本训练过（"**Radioactivity**"）以举证蒸馏，见 [模型窃取](1156_LM_Safety_ModelStealing.md)；
- **版权保护与数据集污染检测**：给数据 / 评测集加"金丝雀 / 水印"，检测被训练使用，见 [评测集污染](1153_LM_Eval_Contamination.md)；
- **模型水印（权重 / 行为指纹）**：证明模型所有权；
- **训练数据水印（Data Watermarking / 版权陷阱）**：内容所有者检测其数据是否被 LLM 训练使用。

## 工程实践建议

**对生成方（模型 / 产品提供者）**：

1. 对**所有生成模态**同时做：**不可见水印 + C2PA 元数据 + 必要时可见标识**；
2. 选择**质量无损 / 低影响**的方案（SynthID、无失真采样、Tree-Ring / Gaussian Shading）并评估质量与鲁棒性；
3. 用红队攻击测试水印（释义、压缩、再生成、伪造），评估 TPR@低 FPR；
4. 水印密钥**严格管理**，检测服务提供接口与速率限制（防止通过检测接口学习绕过）；
5. 与**内容审核、账号治理、速率限制**联用；
6. 向用户与平台**透明说明**水印存在与局限；
7. 遵守所在法域的标识要求。

**对平台 / 使用方**：

- 读取 C2PA 并展示；对上传内容运行多源水印检测与被动检测；
- **不要把"未检测到水印"当作"人类创作"**；
- 对高风险内容（选举、金融、非自愿私密影像）走人工复核与快速处置；
- 用户申诉通道。

## 常见误区

1. 以为水印可以**万无一失**——它是**概率性、可被强攻击移除**的信号；
2. 以为"未检出 = 真实"；
3. 把**元数据**当作水印（极易被剥离）；
4. 开放权重模型也想靠水印防滥用（可被直接关闭）；
5. 忽视**误报**对个人的伤害（学术 / 就业场景把文本检测结果作惩戒依据），见 [生成内容检测](1144_LM_AIGC_Detection.md)；
6. 水印对**低熵 / 短文本**不适用；
7. 不同厂商水印**互不兼容**，没有统一检测入口。

## Reference

- [A Watermark for Large Language Models](https://arxiv.org/abs/2301.10226)
- [Scalable watermarking for identifying large language model outputs (SynthID-Text, Nature 2024)](https://www.nature.com/articles/s41586-024-08025-4)
- [Robust Distortion-free Watermarks for Language Models](https://arxiv.org/abs/2307.15593)
- [The Stable Signature](https://arxiv.org/abs/2303.15435) / [Tree-Ring Watermarks](https://arxiv.org/abs/2305.20030)
- [Proactive Detection of Voice Cloning with Localized Watermarking (AudioSeal)](https://arxiv.org/abs/2401.17264)
- [Invisible Image Watermarks Are Provably Removable Using Generative AI](https://arxiv.org/abs/2306.01953)
- [C2PA Specification](https://c2pa.org/specifications/)
- [Watermarks in the Sand: Impossibility of Strong Watermarking](https://arxiv.org/abs/2311.04378)

