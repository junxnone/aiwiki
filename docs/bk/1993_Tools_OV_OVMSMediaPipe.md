-----

| Title     | Tools OV OVMSMediaPipe                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:16Z`                                 |
| Updated @ | `2026-12-09T11:02:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1993) |

-----

# MediaPipe 图

OVMS 支持用 MediaPipe 图把多个模型和处理步骤串成流水线，在服务端一次完成多步推理，客户端只发一次请求。

## 为什么用

多阶段任务（检测后裁剪再分类、预处理加推理加后处理）若由客户端逐步调用，要多次往返网络。把流水线放在服务端：

``` mermaid
flowchart LR
    A[请求] --> B[预处理节点]
    B --> C[模型 1 检测]
    C --> D[裁剪节点]
    D --> E[模型 2 分类]
    E --> F[响应]
```

图说明：整条流水线在服务内部执行，只有输入输出经过网络。

## 配置

在配置文件里声明图：

``` json
{
  "model_config_list": [{"config": {"name": "detector", "base_path": "/models/detector"}}],
  "mediapipe_config_list": [
    {"name": "pipeline", "graph_path": "/models/graphs/pipeline.pbtxt"}
  ]
}
```

图文件 `pipeline.pbtxt` 描述节点与连接，节点可以是 OpenVINO 推理、Python 自定义处理等。语法见
MediaPipe 文档。

## 与 DAG 管线的关系

OVMS 之前提供的“Directed Acyclic Graph”管线现在也可用 MediaPipe 取代；新项目优先使用 MediaPipe
图。

## 适用与代价

| 项  | 说明                      |
| -- | ----------------------- |
| 适用 | 多模型串联、定制前后处理、LLM 等生成式管线 |
| 代价 | 图配置有学习成本，调试比单模型困难       |

表说明：简单单模型服务不需要它。

## Reference

  - [OVMS
    MediaPipe](https://docs.openvino.ai/2025/model-server/ovms_docs_mediapipe.html)
