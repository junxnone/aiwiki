-----

| Title     | Tools OV MultiStream                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:41Z`                                 |
| Updated @ | `2026-12-09T11:06:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2024) |

-----

# 多路视频流

边缘盒子要同时处理多路摄像头：每一路都要解码、预处理、推理、后处理。关键是让各环节并行，并让推理设备保持忙碌。

## 流水线

``` mermaid
flowchart LR
    S1[摄像头 1] --> D[解码线程池]
    S2[摄像头 2] --> D
    D --> Q[帧队列]
    Q --> I[推理 异步多请求]
    I --> P[后处理与输出]
```

图说明：解码、推理、后处理分属不同线程，通过队列衔接，互不阻塞。

## 要点

| 环节  | 建议                                                  |
| --- | --------------------------------------------------- |
| 解码  | 硬件解码（Intel 媒体能力），降低 CPU 占用                          |
| 推理  | 吞吐提示加异步队列，见 [吞吐量优化](1919_Tools_OV_ThroughputOpt.md) |
| 预处理 | 放进模型，NV12 直接输入，见 [NV12 输入](1888_Tools_OV_NV12.md)   |
| 丢帧  | 队列满时丢旧帧，保证实时性                                       |
| 批处理 | 多路帧合批，见 [自动批处理](1882_Tools_OV_AutoBatch.md)         |

表说明：多路场景以吞吐为目标，同时要限制端到端延迟。

## 示意代码

``` python
import queue, threading, openvino as ov

q = queue.Queue(maxsize=32)
compiled = ov.Core().compile_model("detector.xml", "GPU", {"PERFORMANCE_HINT": "THROUGHPUT"})
infer_queue = ov.AsyncInferQueue(compiled)
infer_queue.set_callback(lambda req, meta: handle(meta, req.get_output_tensor(0).data.copy()))

def grab(stream_id, url):
    cap = open_capture(url)
    while True:
        ok, frame = cap.read()
        if not ok: break
        try: q.put_nowait((stream_id, frame))
        except queue.Full: pass            # 丢帧保实时

for i, url in enumerate(urls):
    threading.Thread(target=grab, args=(i, url), daemon=True).start()

while True:
    sid, frame = q.get()
    infer_queue.start_async({0: preprocess(frame)}, userdata=sid)
```

其中：每路一个抓取线程，队列满则丢帧；主线程把帧送入异步队列，回调里取结果。这里是结构示意，实际应处理异常与退出。

## 容量估算

可支持路数约为：

$$N\_{\\mathrm{streams}} \\approx
\\frac{\\mathrm{FPS}*{\\mathrm{infer}}}{\\mathrm{FPS}*{\\mathrm{stream}}}$$

其中 $\\mathrm{FPS}*{\\mathrm{infer}}$
是模型实测吞吐，$\\mathrm{FPS}*{\\mathrm{stream}}$
是每路需要处理的帧率；还要为解码与后处理预留余量。

## Reference

  - [OpenVINO
    Notebooks](https://github.com/openvinotoolkit/openvino_notebooks)
