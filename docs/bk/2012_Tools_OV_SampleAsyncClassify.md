-----

| Title     | Tools OV SampleAsyncClassify                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:37Z`                                 |
| Updated @ | `2026-12-09T11:04:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2012) |

-----

# 异步分类示例

`classification_sample_async` 演示异步推理：同时处理多张图片，利用多个推理请求提高吞吐。

## 思路

``` mermaid
flowchart LR
    A[图片列表] --> B[分配给空闲请求]
    B --> C1[请求 1 异步]
    B --> C2[请求 2 异步]
    C1 --> D[回调 收集结果]
    C2 --> D
```

图说明：请求并行执行，完成时通过回调收集结果，主线程继续提交。

## 核心代码

``` python
import openvino as ov

compiled = core.compile_model("model.xml", "CPU", {"PERFORMANCE_HINT": "THROUGHPUT"})
queue = ov.AsyncInferQueue(compiled)       # 自动选择请求数

results = {}
def on_done(request, image_id):
    results[image_id] = request.get_output_tensor(0).data.copy()

queue.set_callback(on_done)
for i, image in enumerate(images):
    queue.start_async({0: image}, userdata=i)
queue.wait_all()
```

其中：

  - `AsyncInferQueue` 管理一组请求，`start_async` 自动分配空闲请求。
  - 回调里复制输出，避免被下次推理覆盖。
  - `userdata` 用来把结果对应回输入。

## 要点

| 项    | 说明                                                |
| ---- | ------------------------------------------------- |
| 请求数  | 默认由提示决定，见 [吞吐量优化](1919_Tools_OV_ThroughputOpt.md) |
| 回调线程 | 不做耗时操作                                            |
| 顺序   | 完成顺序不一定等于提交顺序，用 `userdata` 对应                     |

表说明：异步的收益来自重叠，输入不够多时看不出差异。

## 相关

  - 基础概念见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md)。
  - 请求接口见 [InferRequest 详解](1874_Tools_OV_InferRequest.md)。

## Reference

  - [Image Classification Async
    Sample](https://docs.openvino.ai/2025/get-started/learn-openvino/openvino-samples/image-classification-async.html)
