-----

| Title     | LM VLM HighResolution                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:13:04Z`                                 |
| Updated @ | `2026-12-02T12:13:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1120) |

-----

# 高分辨率与动态分辨率

早期 VLM 把任何图缩放到 $224^2$ 或
$336^2$，**小字、图表细节、远处物体全部丢失**。**高分辨率与动态分辨率**让模型看清细节，同时控制视觉
token 数量与成本。属于 [LM RoadMap](0858_LM_RoadMap.md)，组件见
[视觉编码器与投影层](1116_LM_VLM_VisionEncoder.md)。

## 为什么要高分辨率

  - **OCR / 文档 / 截图 / 图表**：文字高度仅几个像素，缩放后无法辨认；
  - **细粒度识别 / 小目标**；
  - **极端宽高比**（长截图、全景图、网页）被强行压成正方形会严重失真；
  - 代价：patch 数与分辨率的平方成正比。

$$ N=\\frac{H\\times W}{P^{2}}\\quad\\Rightarrow\\quad\\text{分辨率翻倍，token
数约}\\times4,\\ \\text{ViT 注意力计算约}\\times16 $$

其中：$H,W$ 是图像高宽；$P$ 是 patch 边长（14 或
16）。例：$336^2$、$P=14$：$N=576$；$1344^2$：$N=9216$——若全部送入
LLM，Prefill 与 KV 开销剧增，见 [Prefill 与
Decode](0993_LM_Infer_PrefillDecode.md)。

## 主要方案

``` mermaid
flowchart TD
    A["高分辨率图"] --> B["1 分块（Tiling / AnyRes）：切成多个固定尺寸子图 + 缩略图"]
    A --> C["2 原生动态分辨率：ViT 直接处理任意尺寸，变长 token"]
    A --> D["3 双分支：低分辨率全局 + 高分辨率局部"]
    A --> E["4 按需缩放 / 裁剪：先全局看，再放大感兴趣区域（Agentic 思考于图像）"]
```

图中：四种思路——分块、原生变长、全局 + 局部双路、按需放大。

### 1\. 分块（Tiling / AnyRes）

  - **LLaVA-NeXT AnyRes**：选择最佳网格（$2\\times2$ 等），每块 $336^2$ 过
    ViT，加全局缩略图，见 [LLaVA 类架构](1117_LM_VLM_LLaVA.md)；
  - **InternVL 动态分块**：$448^2$ 块，最多 12–40 块 + 缩略图，Pixel Shuffle 压缩，见
    [Qwen-VL 与 InternVL](1119_LM_VLM_QwenVLInternVL.md)；
  - **优点**：复用固定分辨率预训练的 ViT，易实现；**缺点**：块边界割裂内容（可用重叠 /
    缩略图补偿）、不同块的位置关系需额外编码（换行
    token、2D 位置）；
  - token 数 $\\approx(\\text{块数}+1)\\times n\_{\\text{per tile}}$。

### 2\. 原生动态分辨率

  - **Qwen2-VL / 2.5-VL、NaViT、PaliGemma 2 / Pix2Struct**：按原始宽高切
    patch，序列长度随图而变；ViT 使用 **2D /
    旋转位置编码**，并用**窗口注意力**降低长序列成本（Qwen2.5-VL
    的大部分层用窗口注意力，仅少数层全局）；
  - 通过 `min_pixels / max_pixels` 控制 token 预算，保持宽高比（无需填充 / 失真）；
  - 优点：保真、灵活、无块割裂；缺点：需要从头 / 大量训练变长 ViT，批处理变长序列实现复杂（用 varlen attention，见
    [FlashAttention](0999_LM_Infer_FlashAttention.md)）。

### 3\. 双分支 / 混合编码

  - **全局低分辨率分支**（语义）+ **局部高分辨率分支**（细节），如 DeepSeek-VL（SigLIP 384 + SAM-B
    1024）、CogAgent（低分辨率主路 + 高分辨率交叉注意力小分支，支持 1120²）；
  - 高分辨率分支用轻量 / 窗口注意力，总开销可控。

### 4\. 按需放大（思考于图像）

模型先看低分辨率全图，**决定要放大哪个区域**再次观察（工具化的 crop / zoom）：

  - o3 / 推理型 VLM 的 "Thinking with Images"、DeepEyes、Mini-o3、ZoomEye /
    ViCrop；
  - 对超大图（卫星、病理切片、长网页）特别有效，**token 成本与信息量解耦**；
  - 本质是把"看图"变成 Agent 的多步行动，见 [Agent
    架构与规划](1087_LM_Agent_Architecture.md)。

## Token 压缩（配套）

| 方法                       | 说明                                                                             |
| ------------------------ | ------------------------------------------------------------------------------ |
| **Pixel Shuffle / 空间合并** | 把相邻 $2\\times2$ patch 合并，token 降 4×（InternVL、Qwen2-VL）                         |
| **Q-Former / Resampler** | 固定数量查询，压缩强                                                                     |
| **自适应 token 剪枝 / 合并**    | 按注意力重要性或相似度合并冗余 token（FastV、VisionZip、ToMe、PruMerge），**训练无关**，常见提速 2–3 倍、精度损失小 |
| **动态分块数**                | 按图片复杂度 / 任务（OCR 多块，自然图少块）调整                                                    |
| **缓存视觉特征**               | 同一张图多轮提问复用，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)                      |

表中两列：方法、说明。

## 效果与权衡

| 任务                                                 | 分辨率提升的收益            |
| -------------------------------------------------- | ------------------- |
| **文档 / 图表 / OCR（DocVQA、ChartQA、TextVQA、OCRBench）** | **巨大**（常 +10–30 个点） |
| **GUI / 截图（ScreenSpot）**                           | 大                   |
| **自然图问答（VQAv2）、通用 MMBench**                        | 小                   |
| **幻觉（POPE）**                                       | 小到中（细节核验更可靠）        |

表中两列：任务、分辨率提升的收益。

成本：Prefill 时间、KV 显存、API 费用随 token 数线性增长；因此需要：

1.  **按任务设定上限**：OCR / 文档任务提高上限，普通场景降低；
2.  **预处理**：裁剪无关边缘、去空白；对长文档分页逐页处理；
3.  **先低后高（级联）**：先低分辨率判断是否需要细看；
4.  **评估性价比**：画"准确率—token 数"曲线，找拐点，见
    [成本延迟优化](1112_LM_App_CostLatency.md)；
5.  API 厂商按图像尺寸 / 块数计费（如按 512px 块计 token），需了解计费规则，见
    [计费与限流](1053_LM_Deploy_RateLimit.md)。

## 工程与使用建议

  - 控制 `max_pixels`：Qwen2.5-VL 默认上限很高（可达 12800 token / 图），自托管需限制以防 OOM；
  - **宽高比保持**，不要强制方形填充；
  - 小字文档 → 放大渲染（PDF 转图用 150–200 DPI）后再送模型；
  - 截图类建议保持原始分辨率或接近；
  - 批处理时按尺寸分桶，减少 padding / 变长开销，见 [批处理与吞吐](0997_LM_Infer_Batching.md)；
  - 评测时记录**分辨率设置**，否则结果不可比，见 [多模态评测](1125_LM_VLM_Benchmarks.md)。

## Reference

  - [Patch n' Pack: NaViT](https://arxiv.org/abs/2307.06304)
  - [LLaVA-NeXT](https://llava-vl.github.io/blog/2024-01-30-llava-next/)
  - [InternVL 1.5](https://arxiv.org/abs/2404.16821)
  - [Qwen2-VL](https://arxiv.org/abs/2409.12191)
  - [CogAgent](https://arxiv.org/abs/2312.08914)
  - [DeepEyes: Incentivizing "Thinking with
    Images"](https://arxiv.org/abs/2505.14362)
  - [VisionZip](https://arxiv.org/abs/2412.04467) /
    [FastV](https://arxiv.org/abs/2403.06764)
