-----

| Title     | Tools OV LLMServing                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:08Z`                                 |
| Updated @ | `2026-12-09T11:02:08Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1989) |

-----

# LLM 服务部署

OVMS 可以把大语言模型暴露为兼容 OpenAI 的 HTTP 接口，现有基于 OpenAI SDK 的应用几乎不改代码就能接入。

## 部署

``` bash
docker run -d -p 8000:8000 -v $(pwd)/models:/models openvino/model_server:latest \
  --rest_port 8000 --model_repository_path /models \
  --source_model OpenVINO/Qwen2.5-7B-Instruct-int4-ov --task text_generation
```

其中：

  - `--source_model` 指定要下载并服务的模型（Hugging Face 上已转换好的 OpenVINO
    模型），`--task text_generation` 表示文本生成。
  - 也可以指向本地导出目录。参数名随 OVMS 版本变化，以其文档为准。
  - 底层使用连续批处理，见 [连续批处理](1972_Tools_OV_ContinuousBatching.md)。

## 调用

``` python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v3", api_key="unused")
resp = client.chat.completions.create(
    model="OpenVINO/Qwen2.5-7B-Instruct-int4-ov",
    messages=[{"role": "user", "content": "介绍一下 OpenVINO"}],
    max_tokens=200, stream=True)
for chunk in resp:
    print(chunk.choices[0].delta.content or "", end="")
```

其中：基础路径 `/v3` 是 OVMS 的 OpenAI 兼容端点；`stream=True` 获得流式输出。

## 要点

| 项    | 说明                                     |
| ---- | -------------------------------------- |
| 并发   | 连续批处理自动合并请求                            |
| 缓存预算 | `cache_size` 决定可并发的上下文量                |
| 前缀复用 | 见 [前缀缓存](1971_Tools_OV_PrefixCache.md) |
| 监控   | 见 [监控指标](1994_Tools_OV_OVMSMetrics.md) |

表说明：并发容量主要由 KV 缓存预算决定。

## Reference

  - [OVMS LLM
    Serving](https://docs.openvino.ai/2025/model-server/ovms_docs_llm_reference.html)
