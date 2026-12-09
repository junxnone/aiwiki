-----

| Title     | Tools OV OVMSEmbed                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:12Z`                                 |
| Updated @ | `2026-12-09T11:02:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1991) |

-----

# 嵌入与重排服务

RAG 系统里嵌入与重排是高频调用，把它们服务化可以让多个应用共享，且便于独立扩缩容。OVMS 提供兼容 OpenAI 嵌入接口的服务。

## 部署

``` bash
docker run -d -p 8000:8000 -v $(pwd)/models:/models openvino/model_server:latest \
  --rest_port 8000 --model_repository_path /models \
  --source_model OpenVINO/bge-base-en-v1.5-int8-ov --task embeddings
```

其中：`--task embeddings` 声明嵌入服务；重排使用对应的任务类型（以文档为准）。参数名随版本变化。

## 调用

``` python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v3", api_key="unused")
r = client.embeddings.create(model="OpenVINO/bge-base-en-v1.5-int8-ov",
                             input=["OpenVINO 是什么", "今天天气"])
print(len(r.data[0].embedding))
```

其中：返回每条输入的向量，维度由模型决定。

## 架构

``` mermaid
flowchart LR
    A[应用 A] --> S[OVMS 嵌入服务]
    B[应用 B] --> S
    S --> C[(向量库)]
```

图说明：多个应用共用一个嵌入服务，保证向量空间一致。

## 要点

  - 嵌入服务对吞吐敏感，批量请求更高效。
  - 查询与文档要使用同一模型与同一预处理。
  - 模型本身见 [嵌入与重排](1967_Tools_OV_EmbedRerank.md)，应用见 [RAG
    应用](1982_Tools_OV_RAG.md)。

## Reference

  - [OVMS
    Embeddings](https://docs.openvino.ai/2025/model-server/ovms_docs_embeddings.html)
