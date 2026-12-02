---
Title | LM Train DataCompliance
-- | --
Created @ | `2026-12-02T10:31:54Z`
Updated @| `2026-12-02T13:21:52Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/925)

---
# 版权与数据合规

训练大模型用到海量文本、代码、图片，随之而来的是**版权、个人信息、许可证与监管**风险。数据合规既是法律问题，也直接影响模型能否商用。本文梳理主要风险与实践，**不构成法律建议**，请咨询法务。属于 [LM RoadMap](0858_LM_RoadMap.md)，安全侧见 [版权与合规](1168_LM_Safety_Copyright.md)、[合规与监管概览](1160_LM_Safety_Regulation.md)。

## 风险类别

类别 | 内容 | 典型案例 / 法规
-- | -- | --
**版权** | 未经授权使用受版权保护的作品训练；模型输出复现原文 | 多起作者 / 媒体起诉（NYT v. OpenAI、Authors Guild 等）、Getty v. Stability
**许可证** | 开源代码 / 数据的许可条款（GPL 传染性、署名、禁止商用） | 代码模型的许可证争议（Copilot 诉讼）
**个人信息 / 隐私** | 训练数据含姓名、电话、邮箱、身份证、医疗记录 | GDPR、中国《个人信息保护法》、CCPA
**网站条款 / 爬取规则** | robots.txt、服务条款禁止抓取 | 爬取合规争议
**商业机密 / 敏感数据** | 内部文档、凭据、密钥泄露 | 企业数据治理
**未成年人 / 敏感类别** | 儿童数据、种族 / 宗教 / 健康等特殊类别 | GDPR 特殊类别、COPPA
**内容安全** | 违法有害内容 | 各地内容监管
**出口与合规** | 数据与模型跨境、算法备案 | 中国生成式 AI 管理办法、欧盟 AI Act

表中三列：类别、内容、典型案例 / 法规。

## 主要法规框架（概览）

- **欧盟 AI Act**：对通用目的 AI（GPAI）提供商要求**训练数据摘要公开**、遵守版权指令（尊重 TDM 文本与数据挖掘的**退出机制** opt-out）、技术文档；
- **欧盟 GDPR**：个人数据处理需要合法基础，数据主体有访问 / 删除权（"被遗忘权"对已训练模型难以执行）；
- **中国**：《生成式人工智能服务管理暂行办法》要求训练数据来源合法、尊重知识产权、保护个人信息、数据标注质量，并可能需要算法与模型备案；
- **美国**：无统一联邦法，版权"合理使用（fair use）"在诉讼中界定，州级隐私法（CCPA 等）；
- **日本 / 新加坡**：对 TDM 训练较宽松（日本著作权法第 30 条之 4）。

法规与判例**快速演进**，需要持续跟踪。

## 数据来源的合规等级

来源 | 风险 | 说明
-- | -- | --
自有 / 已授权数据 | 低 | 明确授权，书面协议
**宽松许可的开放数据**（CC0、CC-BY、MIT / Apache 代码） | 低–中 | 注意署名与许可证条款
公共领域 / 政府开放数据 | 低 | 核对具体条款
**Common Crawl 等网络抓取** | 中–高 | 含版权与个人信息，需要过滤与退出机制
书籍盗版库（如 Books3 之类） | **高** | 已成为诉讼焦点，应避免
用户生成内容（论坛、社交） | 中–高 | 平台条款与隐私
闭源模型的输出 | 中 | 服务条款可能禁止用于训练竞品，见 [合成数据](0923_LM_Train_SyntheticData.md)

表中三列：来源、风险、说明。

## 合规实践

1. **数据溯源与台账**：记录每份数据的来源、许可证、获取方式、日期、负责人（Data Card / Datasheet）；
2. **尊重退出机制**：遵守 `robots.txt`、`ai.txt` / TDM-Reservation 元信息、`noai` 标签；对权利人提出的移除请求建立流程；
3. **许可证过滤**：代码按许可证白名单过滤（The Stack 提供许可证元数据与 opt-out）；
4. **PII 清理**：正则 + NER 识别邮箱、电话、证件号、API Key / 密码，替换或删除，见 [数据清洗与去重](0921_LM_Train_DataCleaning.md)；
5. **敏感类别与未成年人**：识别并排除；
6. **去重与降低记忆**：重复数据更易被**逐字记忆**输出，去重能降低版权与隐私泄露风险，见 [成员推理与数据抽取](1154_LM_Safety_MembershipInference.md)；
7. **输出侧防护**：对逐字复现的长片段做检测与过滤、引用 / 溯源、代码许可证匹配过滤；
8. **数据治理**：访问控制、加密、最小化、保留期限；
9. **透明度**：发布训练数据摘要 / 数据说明；
10. **法务评审**与保险 / 赔偿条款（部分厂商提供 IP 赔偿承诺）。

## 个人信息的检测示例

```python
import re
PATTERNS = {
    "email": r"[\w.+-]+@[\w-]+\.[\w.-]+",
    "phone_cn": r"(?<!\d)1[3-9]\d{9}(?!\d)",
    "id_cn": r"(?<!\d)\d{17}[\dXx](?!\d)",
    "ipv4": r"(?<!\d)(?:\d{1,3}\.){3}\d{1,3}(?!\d)",
    "api_key": r"(?i)(?:sk|api|key|token)[-_]?[a-z0-9]{16,}",
}
def scrub(text):
    for name, pat in PATTERNS.items():
        text = re.sub(pat, f"<{name.upper()}>", text)
    return text
print(scrub("联系我 13812345678 或 a.b@example.com"))
```

正则只是基础，生产上结合 **NER 模型**（Presidio、spaCy、PII 专用模型）与人工抽检，并评估误报 / 漏报。

## 微调与应用层的合规

- 企业用自有数据微调时：脱敏、权限隔离、**不要把机密数据发送给不被信任的第三方 API**；
- RAG 中的文档要保留**访问控制**（按用户权限检索），见 [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
- 用户输入与日志的保留与同意；
- 生成内容的**标识与水印**要求，见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)。

## Reference

- [EU AI Act](https://artificialintelligenceact.eu/)
- [生成式人工智能服务管理暂行办法](https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm)
- [Datasheets for Datasets](https://arxiv.org/abs/1803.09010)
- [The Stack - BigCode（许可证与 opt-out）](https://huggingface.co/datasets/bigcode/the-stack)
- [Microsoft Presidio](https://github.com/microsoft/presidio)


