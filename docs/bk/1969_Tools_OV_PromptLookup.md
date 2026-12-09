-----

| Title     | Tools OV PromptLookup                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:31Z`                                 |
| Updated @ | `2026-12-09T10:59:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1969) |

-----

# 提示词查找解码

提示词查找解码（Prompt Lookup Decoding）是一种无需草稿模型的投机解码：直接在提示词里找与当前结尾匹配的
n-gram，把它后面的 token 当作候选。

## 思路

在摘要、问答、代码补全等任务里，输出常常复制提示中的片段。若当前已生成的末尾 n 个 token 在提示里出现过，就猜测接下来继续复制：

``` mermaid
flowchart LR
    A[已生成末尾 n-gram] --> B[在提示中查找相同 n-gram]
    B -->|命中| C[取其后 k 个 token 作候选]
    C --> D[目标模型一次验证]
    B -->|未命中| E[普通解码一步]
```

图说明：命中时用复制到的内容做候选，由目标模型验证；未命中退化为普通解码。

## 用法

``` python
pipe = ov_genai.LLMPipeline("model_dir", "CPU", prompt_lookup=True)

config = ov_genai.GenerationConfig()
config.max_new_tokens = 200
config.num_assistant_tokens = 5
config.max_ngram_size = 3
print(pipe.generate(long_prompt_with_article, config))
```

其中：

  - `prompt_lookup=True` 启用该模式（参数写法随版本而定，以官方文档为准）。
  - `max_ngram_size` 是匹配的 n-gram 上限，`num_assistant_tokens` 是候选长度。

## 优缺点

| 项  | 说明                 |
| -- | ------------------ |
| 优点 | 不需要草稿模型，零额外内存      |
| 缺点 | 只有输出与提示重叠时才有收益     |
| 适用 | 文档摘要、基于上下文的问答、代码编辑 |

表说明：与草稿模型式的投机解码互补，见 [投机解码](1968_Tools_OV_SpecDecoding.md)。

## Reference

  - [Prompt Lookup
    Decoding](https://github.com/apoorvumang/prompt-lookup-decoding)
