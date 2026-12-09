-----

| Title     | Tools OV PerfRegression                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:09Z`                                 |
| Updated @ | `2026-12-09T10:54:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1924) |

-----

# 性能回归检查

模型、运行时版本、驱动或代码变化都可能让性能悄悄变差。建立自动化的回归检查，才能及时发现。

## 流程

``` mermaid
flowchart LR
    A[固定环境与模型] --> B[基线测量并保存]
    B --> C[变更后重新测量]
    C --> D{超出阈值?}
    D -->|是| E[告警并定位]
    D -->|否| F[通过]
```

图说明：基线与变更后的测量必须在同样条件下进行，否则比较没有意义。

## 要点

  - 固定变量：硬件、频率与电源模式、驱动版本、OpenVINO 版本、批大小、精度、预热次数。
  - 多次重复取中位数，用相对差异（如超过 5% 报警）而不是绝对值，减少噪声。
  - 同时记录精度指标，避免“变快但变错”。
  - 保存原始结果文件，便于对比与追溯。

## 示例脚本

``` bash
benchmark_app -m model.xml -d CPU -hint latency -t 30 -json_stats -report_type no_counters -report_folder out
```

其中：`-t 30` 固定测量 30 秒；`-json_stats` 与报告选项把结果写到文件，供脚本比较。选项名以所用版本的
`benchmark_app -h` 为准，工具见
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。

## 定位退化

1.  二分法：回退到上一个版本的运行时或驱动。
2.  用 [性能分析工具](0580_Tools_OV_Profiling.md) 对比逐层耗时，找出变慢的层。
3.  查看版本说明，确认是否有弃用或行为变更，见 [版本与发布节奏](1841_Tools_OV_Releases.md)。

## Reference

  - [Benchmark
    Tool](https://docs.openvino.ai/2025/get-started/learn-openvino/openvino-samples/benchmark-tool.html)
