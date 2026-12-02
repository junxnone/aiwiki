---
Title | LM Train DataFiltering
-- | --
Created @ | `2026-12-02T10:32:04Z`
Updated @| `2026-12-02T13:21:57Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/928)

---
# 数据去毒与过滤

预训练语料含有大量**有害、低俗、仇恨、暴力、成人**内容，以及**垃圾信息、模板文本**。过滤能降低模型产生有害输出的概率，但**过度过滤**会损失多样性并让模型对相关话题"无知"，以至于无法识别和拒绝有害请求。本文给出实践框架。属于 [LM RoadMap](0858_LM_RoadMap.md)，清洗总览见 [数据清洗与去重](0921_LM_Train_DataCleaning.md)。

## 过滤什么

类别 | 例子 | 处理
-- | -- | --
**成人 / 色情** | 色情站点内容 | 通常过滤（黑名单域名 + 分类器）
**仇恨 / 歧视** | 针对群体的侮辱 | 分类器打分，阈值过滤
**暴力 / 自残 / 恐怖** | 详细教唆内容 | 过滤；教育 / 新闻类可保留
**非法内容** | 儿童性虐待材料（CSAM）、违禁信息 | 必须**零容忍**，使用哈希库（PhotoDNA 等）与法律合规流程
**个人隐私** | PII、凭据 | 脱敏，见 [版权与数据合规](0925_LM_Train_DataCompliance.md)
**垃圾 / 低质** | SEO 农场、重复模板、乱码 | 质量过滤，见 [数据质量评估](0924_LM_Train_DataQuality.md)
**评测污染** | 与基准重合的内容 | n-gram 去重，见 [评测集污染](1153_LM_Eval_Contamination.md)
**机器生成** | 低质 AI 生成网页 | 检测器 / 域名信号

表中三列：类别、例子、处理。

## 常用技术

技术 | 做法 | 优缺点
-- | -- | --
**URL / 域名黑名单** | 如 UT1 blacklist（成人 / 赌博等分类域名列表）、自建列表 | 快速便宜；覆盖有限、会误伤
**关键词 / 词表过滤** | 命中"脏话 / 敏感词"数量超过阈值删除（如 C4 的 bad-words list） | 简单；**误伤严重**（医学、性教育、反歧视讨论、LGBTQ 相关内容被不成比例地删除）
**分类器** | 训练文本分类器（fastText / BERT）判别毒性、成人内容；或用 Perspective API / LLM 标注再蒸馏 | 更细致，可调阈值；需要标注与评估
**LLM 评审** | 用强模型对样本打标，再训练小分类器批量过滤 | 质量高，成本分摊
**哈希匹配** | 已知违法内容的感知哈希库 | 精确，仅用于已知样本
**文档级 vs 段落 / 句子级** | 删除整篇或仅删除有害片段 | 句子级保留更多有用文本

表中三列：技术、做法、优缺点。

## 过滤的副作用

```mermaid
flowchart LR
    A["严格过滤有害词"] --> B["同时删掉医学 教育 反歧视讨论 少数群体自述"]
    B --> C["模型对相关话题知识缺失 / 对方言和少数群体的文本更差"]
    A --> D["模型更少见有害分布"]
    D --> E["但可能更难识别与拒绝有害请求"]
```

图中：简单的关键词过滤会不成比例地删除边缘群体（如 AAE 方言、LGBTQ 话题）的文本，造成**表征偏差**（Dodge 等 2021 对 C4 的分析）；过度净化的模型在安全对齐阶段也缺少"见过有害内容"的基础来学习拒绝。

经验：

- **预训练阶段适度过滤**（明显色情、违法内容、极端毒性），保留一定边缘内容；
- **安全主要靠后训练**（SFT + 对齐 + 红队）和系统层护栏，而不是靠语料"绝对干净"，见 [大模型对齐](0568_LM_FT_Alignment.md)、[内容安全与护栏](1164_LM_Safety_Guardrails.md)；
- 对分类器做**分群评估**（不同方言、主题上的误删率）；
- **可标注而不删除**：保留毒性分数作为元数据，训练时用"控制 token"（toxicity tag）或在不同阶段采样（Anthropic / PaLM 2 的做法），推理时通过条件控制降低毒性。

## 分类器过滤示例

```python
# 用 fastText 训练二分类器（0=正常，1=有毒/成人）
import fasttext
# train.txt 每行： __label__1 这里是被标注为有害的文本
model = fasttext.train_supervised("train.txt", lr=0.5, epoch=10, wordNgrams=2)
print(model.test("valid.txt"))                          # (样本数, 精确率, 召回率)

def keep(doc, thresh=0.8):
    labels, probs = model.predict(doc.replace("\n", " ")[:2000])
    return not (labels[0] == "__label__1" and probs[0] > thresh)   # 高置信有害才删

clean = [d for d in docs if keep(d)]
```

使用 Perspective API / Detoxify / Llama Guard 等现成模型作为打分器，再人工校准阈值；**始终保留被删样本的抽样**用于审计。

## 阈值选择与评估

- 画**精确率 / 召回率曲线**，在小规模人工标注集上选阈值；
- 评估**下游影响**：用过滤前后的数据训小模型，比较 (1) 通用基准（不应明显下降）、(2) 毒性生成测评（RealToxicityPrompts、ToxiGen）、(3) 偏见基准（BBQ）、(4) 对少数群体文本的困惑度；
- 记录各规则的**命中率**，便于回溯；
- 多语言：每种语言单独校准，英语词表不可直接套用。

## 污染去除（Decontamination）

训练集中混入评测集题目会虚高分数。做法：

1. 对评测集每条样本取 13-gram（或 8-gram）；
2. 在训练数据中匹配这些 n-gram，命中文档整体删除或删除片段；
3. 对**改写版**污染做嵌入相似度检测；
4. 发布时说明去污染方式。见 [评测集污染](1153_LM_Eval_Contamination.md)。

## 代码与其他数据的过滤

- 代码：按**许可证**、星标、文件类型；去除自动生成、压缩 / 混淆、含密钥文件；
- 数学：保留公式；
- 对话 / 论坛：去除个人信息与人身攻击。

## 实践清单

1. 先做**URL 黑名单 + 轻量分类器**，阈值保守；
2. 抽样看被删数据（含误删）；
3. 小模型消融验证；
4. 保留未过滤的原始数据，方便重新处理；
5. 后训练阶段补强安全。

## Reference

- [Documenting Large Webtext Corpora: A Case Study on the Colossal Clean Crawled Corpus](https://arxiv.org/abs/2104.08758)
- [Detoxifying Language Models Risks Marginalizing Minority Voices](https://arxiv.org/abs/2104.06390)
- [RealToxicityPrompts](https://arxiv.org/abs/2009.11462)
- [Llama Guard](https://arxiv.org/abs/2312.06674)


