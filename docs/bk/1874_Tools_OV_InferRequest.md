-----

| Title     | Tools OV InferRequest                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:12Z`                                 |
| Updated @ | `2026-12-09T10:46:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1874) |

-----

# InferRequest 详解

`InferRequest` 是一次推理的执行单元：它持有输入、输出张量，提供同步与异步的执行接口。一个 `CompiledModel`
可以创建多个请求，权重共享，各请求的张量互相独立。

## 创建与同步推理

``` python
import openvino as ov
core = ov.Core()
compiled = core.compile_model("model.xml", "CPU")
req = compiled.create_infer_request()
req.infer({0: input_array})            # 同步，阻塞直到完成
out = req.get_output_tensor(0).data
```

其中：

  - `infer(inputs)` 的参数可以是字典（按序号、名字或端口）、列表。
  - `get_output_tensor(i).data` 得到 NumPy 视图，注意下次推理会覆盖它，需要保留时拷贝。

## 异步推理

``` python
req.start_async({0: input_array})
req.wait()                  # 或 wait_for(ms)
req.set_callback(lambda err, userdata: ..., userdata)
```

  - `start_async` 立即返回，`wait` 等待完成。
  - 回调在内部线程调用，里面不要做耗时操作。
  - 多请求并行与流的关系见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md)。

## 常用方法

| 方法                                      | 作用                                              |
| --------------------------------------- | ----------------------------------------------- |
| `get_input_tensor` / `set_input_tensor` | 获取或替换输入张量                                       |
| `get_profiling_info`                    | 每个节点的耗时，见 [性能分析工具](0580_Tools_OV_Profiling.md)  |
| `query_state`                           | 访问有状态模型的状态，见 [有状态模型](1876_Tools_OV_Stateful.md) |
| `cancel`                                | 取消尚未完成的异步推理                                     |

表中是高频接口；一个请求同一时刻只能运行一次推理，并发需要多个请求。

## Reference

  - [Inference
    Request](https://docs.openvino.ai/2025/openvino-workflow/running-inference/integrate-openvino-with-your-application/inference-request.html)
