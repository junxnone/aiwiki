-----

| Title     | Tools OV VTune                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:07Z`                                 |
| Updated @ | `2026-12-09T10:54:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1923) |

-----

# VTune 与 ITT

Intel VTune Profiler 是系统级性能分析器，可以看到热点函数、线程利用率、内存带宽。ITT（Instrumentation
and Tracing Technology）API 让程序给 VTune 打标记，OpenVINO 内置了 ITT
标记，能把时间线与模型层对应起来。

## 启用

OpenVINO 的 ITT 支持需要构建时开启（官方发行版通常已包含），运行时由 VTune 采集时激活。基本使用：

1.  在 VTune 里选择“Hotspots”或“Threading”分析。
2.  运行 `benchmark_app` 或自己的程序。
3.  在结果里按“Task”查看 OpenVINO 的任务域：各插件、各层执行。

## 能看到什么

| 视图                | 用途                                                          |
| ----------------- | ----------------------------------------------------------- |
| Hotspots          | 哪些函数最耗时，确认是否在 oneDNN 内核里                                    |
| Threading         | 线程是否空转、负载是否均衡，对应 [CPU 设备详解](1879_Tools_OV_CPUDevice.md) 的调优 |
| Memory Access     | 是否受带宽限制                                                     |
| Timeline + ITT 任务 | 单次推理里各层的先后与耗时                                               |

表说明：先用 Hotspots 找热点，再用 Threading 与 Memory 解释原因。

## 与内置工具的关系

OpenVINO 自带的逐层耗时可通过 `benchmark_app -pc` 或 `get_profiling_info` 获得，轻量易用，见
[性能分析工具](0580_Tools_OV_Profiling.md)。VTune 适用于需要深入到指令与线程层面的问题。

## 注意

  - 采样会带来额外开销，用于定位而不是测最终性能。
  - 在 Release 带符号信息的构建下分析最方便，构建选项见 [从源码编译](1848_Tools_OV_Build.md)。

## Reference

  - [Intel VTune
    Profiler](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html)
