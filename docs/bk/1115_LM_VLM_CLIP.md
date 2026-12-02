-----

| Title     | LM VLM CLIP                                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:12:46Z`                                 |
| Updated @ | `2026-12-02T12:12:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1115) |

-----

# CLIP 对比学习

**CLIP**（Contrastive Language–Image Pre-training，OpenAI 2021）用 4
亿图文对做**对比学习**，把图像与文本映射到**同一个向量空间**。它开启了"语言监督的视觉模型"时代，是多模态大模型、文生图、图文检索的基础组件。属于
[LM RoadMap](0858_LM_RoadMap.md)，总览见 [LM VLM](0506_LM_VLM.md)。

## 结构

``` mermaid
flowchart LR
    I["图像"] --> IE["图像编码器（ViT / ResNet）"] --> IV["图像向量"]
    T["文本"] --> TE["文本编码器（Transformer）"] --> TV["文本向量"]
    IV --> S["余弦相似度矩阵 N×N"]
    TV --> S
```

图中：双塔结构，图像与文本各自编码后在共享空间里比较相似度；训练时同批 $N$ 个图文对形成 $N\\times N$ 相似度矩阵。

## 对比损失（InfoNCE）

一批 $N$ 个配对样本，图像向量 $v\_i$、文本向量 $t\_j$（均 L2 归一化）：

$$
\\mathcal{L}=-\\frac{1}{2N}\\sum\_{i=1}^{N}\\Big\[\\log\\frac{\\exp(v\_i\\cdot
t\_i/\\tau)}{\\sum\_{j}\\exp(v\_i\\cdot
t\_j/\\tau)}+\\log\\frac{\\exp(t\_i\\cdot
v\_i/\\tau)}{\\sum\_{j}\\exp(t\_i\\cdot v\_j/\\tau)}\\Big\] $$

其中：$v\_i\\cdot t\_j$ 是余弦相似度；$\\tau$ 是可学习温度；第一项是"图→文"的 $N$
分类，第二项是"文→图"；**对角线是正样本，批内其余 $N^2-N$
个组合都是负样本**——所以需要超大批（CLIP 用 32768）。

## 零样本分类

把类别名写成提示（"a photo of a {class}"），与图像向量比相似度，最高者即预测：

``` python
import torch, clip
model, preprocess = clip.load("ViT-B/32")
image = preprocess(img).unsqueeze(0)
text = clip.tokenize([f"a photo of a {c}" for c in ["cat", "dog", "car"]])
with torch.no_grad():
    logits = (model.encode_image(image) @ model.encode_text(text).T) * model.logit_scale.exp()   # 相似度 × 温度倒数
    print(logits.softmax(dim=-1))
```

无需微调即可在 ImageNet 上达到 ResNet-50 监督训练的水平（76.2%），并且**对分布偏移更鲁棒**。

## 用途

| 用途                 | 说明                                                                                       |
| ------------------ | ---------------------------------------------------------------------------------------- |
| **图文检索**           | 文搜图、图搜图、图搜文；多模态向量库，见 [多模态 RAG](1081_LM_RAG_Multimodal.md)                                |
| **零样本分类 / 开放词汇检测** | 类别名即分类器；OWL-ViT、GLIP 的基础，见 [LM VLM GLIP](0463_LM_VLM_GLIP.md)                            |
| **VLM 的视觉编码器**     | LLaVA、Qwen-VL 等用 CLIP / SigLIP ViT 抽取视觉特征，见 [视觉编码器与投影层](1116_LM_VLM_VisionEncoder.md)    |
| **文生图的条件编码**       | Stable Diffusion 用 CLIP 文本编码器，见 [LM VLM StableDiffusion](0402_LM_VLM_StableDiffusion.md) |
| **数据过滤 / 评估**      | CLIPScore 评估图文一致性；LAION 数据集过滤                                                            |
| **多模态嵌入底座**        | 图文统一语义空间                                                                                 |

表中两列：用途、说明。

## 变体与改进

| 模型                                   | 改进                                                                  |
| ------------------------------------ | ------------------------------------------------------------------- |
| **OpenCLIP / LAION**                 | 开源复现，更大数据与模型                                                        |
| **SigLIP / SigLIP 2**                | 用**sigmoid 损失**取代 softmax，逐对二分类，无需全局归一化，**小批也有效、可扩展**；成为 VLM 视觉编码首选 |
| **EVA-CLIP**                         | 更强的视觉初始化与训练配方                                                       |
| **MetaCLIP**                         | 公开数据整理方法                                                            |
| **FG-CLIP / LongCLIP**               | 细粒度 / 长文本支持（原 CLIP 文本 77 token 限制）                                  |
| **ALIGN**                            | 噪声更大的 18 亿图文对                                                       |
| **CoCa**                             | 对比 + 生成（caption）联合                                                  |
| **多语言（Multilingual / Chinese-CLIP）** | 跨语言图文对齐                                                             |

表中两列：模型、改进。

SigLIP 的逐对 sigmoid 损失：

$$
\\mathcal{L}=-\\frac{1}{N}\\sum\_{i}\\sum\_{j}\\log\\sigma\\big(z\_{ij}(,t,v\_i\\cdot
t\_j+b,)\\big),\\quad z\_{ij}=\\begin{cases}1\&i=j\\-1\&i\\ne
j\\end{cases} $$

其中：$\\sigma$ 是 sigmoid；$t$、$b$
是可学习的温度与偏置；每个图文对独立判断"是否匹配"，不依赖批内全部样本做归一化，因此对批大小不敏感、更易分布式扩展。

## 局限

1.  **组合与细粒度理解弱**：难区分"马骑人 vs 人骑马"（词袋行为）、计数、空间关系，见 ARO / Winoground 基准；
2.  **文字密集图差**：OCR 能力有限（需专用文档模型，见 [文档与 OCR
    理解](1123_LM_VLM_DocumentOCR.md)）；
3.  **分辨率低**（224 / 336），细节丢失，见
    [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)；
4.  **文本长度短**（77 token）；
5.  **数据偏见**：网络数据带来社会偏见与文化偏差，见 [偏见与公平性](1166_LM_Safety_Bias.md)；
6.  **对提示措辞敏感**，需 prompt ensembling；
7.  **对抗脆弱**（排版攻击：图中写错误文字可误导分类）。

## 实践建议

  - 做**多模态检索**：优先 SigLIP / OpenCLIP 大模型，向量归一化后用余弦，存入向量库，见
    [向量数据库](1074_LM_RAG_VectorDB.md)；
  - 零样本分类使用**多模板提示集成**（"a photo of / a close-up of …"）并平均；
  - 领域适配：在领域图文对上**对比微调**或训练线性探针 / LoRA，见 [LM FT](0410_LM_FT.md)；
  - 需要细粒度 / OCR / 推理 → 用 VLM 而非 CLIP。

## Reference

  - [Learning Transferable Visual Models From Natural Language
    Supervision (CLIP)](https://arxiv.org/abs/2103.00020)
  - [SigLIP: Sigmoid Loss for Language Image
    Pre-Training](https://arxiv.org/abs/2303.15343)
  - [SigLIP 2](https://arxiv.org/abs/2502.14786)
  - [OpenCLIP](https://github.com/mlfoundations/open_clip)
  - [When and why vision-language models behave like bags-of-words
    (ARO)](https://arxiv.org/abs/2210.01936)
