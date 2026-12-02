-----

| Title     | LM Train CommonCrawl                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:31:57Z`                                |
| Updated @ | `2026-12-02T10:31:57Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/926) |

-----

# 网页爬取与 Common Crawl

大模型预训练文本的最大来源是**互联网网页**。绝大多数团队不自己爬全网，而是使用 **Common
Crawl**——一个公开的、持续多年的网页抓取档案。本文介绍它的结构、使用方法与自建爬取的要点。属于
[LM RoadMap](0858_LM_RoadMap.md)，清洗见
[数据清洗与去重](0921_LM_Train_DataCleaning.md)，合规见
[版权与数据合规](0925_LM_Train_DataCompliance.md)。

## Common Crawl 是什么

  - 非营利组织，自 2008 年起定期抓取网页，数据托管在 AWS S3（`s3://commoncrawl/`，也可 HTTPS 下载）；
  - 每月 / 每两月一次抓取（"crawl"，如 `CC-MAIN-2024-30`），每次约 **20 亿–30 亿页面，数百
    TB**压缩数据；
  - 绝大多数开源预训练语料（C4、RefinedWeb、FineWeb、Dolma、RedPajama、The Pile
    的部分）均由它衍生。

## 数据格式

| 格式                                    | 内容                            | 用途            |
| ------------------------------------- | ----------------------------- | ------------- |
| **WARC**                              | 完整的 HTTP 响应（头 + 原始 HTML），带元数据 | 最原始，需要自己提取正文  |
| **WAT**                               | 从 WARC 抽取的元数据（链接、头信息）JSON     | 链接图分析         |
| **WET**                               | 抽取的**纯文本**（已去 HTML，较粗糙）       | 快速获得文本，质量一般   |
| **索引（CDXJ / Parquet columnar index）** | URL → 所在 WARC 文件与偏移           | 按域名 / 语言查询、抽样 |

质量提示：**WET 文本由通用脚本提取，常含导航栏、页脚、cookie
提示等噪声**；高质量语料（FineWeb、RefinedWeb）都直接从
**WARC** 用 **trafilatura** 等正文提取器重新抽取。

## 获取示例

``` bash
# 列出某次抓取的 WARC 路径清单
curl -O https://data.commoncrawl.org/crawl-data/CC-MAIN-2024-30/warc.paths.gz
gunzip warc.paths.gz && head -3 warc.paths
# 下载单个 WARC（约 1 GB 压缩）
curl -O https://data.commoncrawl.org/crawl-data/CC-MAIN-2024-30/segments/.../warc/CC-MAIN-...warc.gz
# 用索引按域名定位（Athena / Parquet 索引，或 index.commoncrawl.org 的 CDX API）
curl 'https://index.commoncrawl.org/CC-MAIN-2024-30-index?url=example.com/*&output=json' | head
```

``` python
# 流式读取 WARC 并提取正文
from warcio.archiveiterator import ArchiveIterator
import trafilatura, gzip, requests

url = "https://data.commoncrawl.org/crawl-data/CC-MAIN-2024-30/segments/.../warc/....warc.gz"
with requests.get(url, stream=True) as r:
    for rec in ArchiveIterator(r.raw):
        if rec.rec_type != "response": continue
        html = rec.content_stream().read()
        text = trafilatura.extract(html, include_comments=False, include_tables=False)       # 正文提取
        if text: print(rec.rec_headers.get_header("WARC-Target-URI"), len(text))
```

大规模处理用 **Spark / Ray / DataTrove** 分布式读取多个 WARC 分片，并行提取、过滤，见
[数据清洗与去重](0921_LM_Train_DataCleaning.md)。

## 开源衍生数据集

| 数据集                                    | 特点                                 |
| -------------------------------------- | ---------------------------------- |
| **C4**（T5）                             | 英文，规则过滤，约 750 GB                   |
| **RefinedWeb**（Falcon）                 | 严格过滤 + 去重，仅用 Web 数据即可训出强模型         |
| **FineWeb / FineWeb-Edu**（HuggingFace） | 15T token，教育价值过滤版 1.3T token，附详细消融 |
| **RedPajama v1 / v2**                  | 复现 LLaMA 数据；v2 提供大量质量信号            |
| **Dolma**（AI2）                         | 3T token，多来源，开放工具                  |
| **CulturaX / mC4 / OSCAR / HPLT**      | 多语言                                |
| **MAP-CC、WanJuan（万卷）、CCI、SkyPile**     | 中文网页语料                             |
| **DCLM-Baseline**                      | 以 CC 为基础、模型打分筛选，基准数据集              |

表中两列：数据集、特点。

## 偏差与局限

  - **语言分布偏英语**，低资源语言稀少；
  - **代表性偏差**：偏向容易被爬取、链接多的站点；登录墙、动态渲染（JS）页面抓不到；
  - **时间滞后**：缺少最新内容；
  - **噪声与垃圾**：SEO 农场、机器生成内容占比持续增加（"AI 污染"）；
  - **有害 / 隐私 / 版权内容**需要过滤；
  - 反爬与退出：部分站点通过 robots.txt 阻止 CCBot，**后续抓取量下降**。

## 自建爬取的要点

自己抓取垂直领域数据（行业站点、论坛、文档）时：

1.  **遵守规则**：读取并遵守 `robots.txt`、站点服务条款、`crawl-delay`；设置清晰的
    User-Agent（含联系方式）；
2.  **礼貌抓取**：限速、并发限制、避免压垮对方站点；
3.  **增量与去重**：URL 规范化、已抓取集合（布隆过滤器）、ETag / Last-Modified；
4.  **渲染**：动态页面用 Playwright / Headless Chrome；成本高，按需使用；
5.  **正文抽取**：trafilatura、readability、`justext`、Newspaper；保留标题 /
    结构（Markdown 化）对模型更友好；
6.  **元数据**：保存 URL、抓取时间、语言、许可证信息，便于溯源与退出处理；
7.  **工具**：Scrapy、`scrapy-playwright`、`crawl4ai`、Firecrawl、`wget
    --mirror`、`httrack`；
8.  **法律合规**：见
    [版权与数据合规](0925_LM_Train_DataCompliance.md)，避免登录后内容、付费墙与个人敏感信息。

## 估算与成本

处理一个月的 Common Crawl（约 80,000 个 WARC 文件，约 80 TB 压缩）：

  - 读取：用 S3 在同区域（us-east-1）的 EC2 / EMR 处理免流量费；
  - 计算：正文提取与过滤是 **CPU 密集**，数千核小时；
  - 质量过滤、去重再增加成本；FineWeb 公布了完整流程与成本，是很好的参考。

## 小结

选择：**直接用成熟的开源数据集**（FineWeb 等）作为起点，在自己的需求上增补**领域数据**；只有在需要最新数据、特定语言 /
领域或自定义过滤时才从 Common Crawl 重新处理。

## Reference

  - [Common Crawl](https://commoncrawl.org/)
  - [FineWeb
    Blog](https://huggingface.co/spaces/HuggingFaceFW/blogpost-fineweb-v1)
  - [trafilatura](https://trafilatura.readthedocs.io/)
  - [DataTrove](https://github.com/huggingface/datatrove)
