-----

| Title     | Tools OV CPUThreading                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:25Z`                                 |
| Updated @ | `2026-12-09T10:54:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1932) |

-----

# CPU 线程调度

CPU 插件用线程池执行推理。线程数、流数与绑核方式共同决定延迟与吞吐。

## 概念

| 概念        | 含义                        |
| --------- | ------------------------- |
| 流（stream） | 一组独立执行推理请求的线程，多个流并行处理多个请求 |
| 线程数       | 每个流内部使用的线程数               |
| 线程绑定      | 是否把线程固定到特定核               |

表说明：总线程数约等于流数乘以每流线程数，通常不超过物理核数。

## 两种目标

``` mermaid
flowchart LR
    A[LATENCY] --> B[1 个流 全部线程并行同一请求]
    C[THROUGHPUT] --> D[多个流 每流少量线程并行多个请求]
```

图说明：延迟模式追求单请求最快，吞吐模式追求总处理量。

## 配置

``` python
core.compile_model("model.xml", "CPU", {
    "PERFORMANCE_HINT": "THROUGHPUT",
    "NUM_STREAMS": 4,
    "INFERENCE_NUM_THREADS": 16,
    "ENABLE_CPU_PINNING": True,
})
```

其中：

  - 一般优先使用性能提示，只有性能不达标才手动调整。
  - `ENABLE_CPU_PINNING` 在 Linux 上默认开启，在虚拟化环境、容器 CPU 限额下需要谨慎。
  - 混合架构 CPU 可用 `SCHEDULING_CORE_TYPE` 选择核类型，见 [CPU
    设备详解](1879_Tools_OV_CPUDevice.md)。

## 常见问题

  - 与其他进程争抢核：限制每个进程的线程数。
  - 容器里线程数过多：按 CPU 配额设置线程数。
  - 延迟抖动：检查频率调节、绑核与超线程。

## Reference

  - [CPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/cpu-device.html)
