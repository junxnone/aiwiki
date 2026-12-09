-----

| Title     | Tools OV OVMSMetrics                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:18Z`                                 |
| Updated @ | `2026-12-09T11:02:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1994) |

-----

# 监控指标

线上服务需要监控请求量、延迟、错误率与资源使用。OVMS 可以暴露 Prometheus 格式的指标。

## 启用

在配置文件里开启：

``` json
{
  "model_config_list": [...],
  "monitoring": {"metrics": {"enable": true, "metrics_list": ["ovms_requests_success", "ovms_infer_req_active"]}}
}
```

然后抓取 `http://host:8000/metrics`。配置字段随版本而异，以官方文档为准。

## 常见指标

| 指标（示意）     | 含义               |
| ---------- | ---------------- |
| 请求成功、失败计数  | 按接口与模型统计         |
| 请求耗时直方图    | 用于计算 P50、P95、P99 |
| 活跃推理请求数    | 反映并发与排队          |
| 当前加载的模型与版本 | 确认热更新是否生效        |

表说明：具体指标名称以服务暴露的 `/metrics` 内容为准。

## Prometheus 配置

``` yaml
scrape_configs:
  - job_name: ovms
    static_configs:
      - targets: ["ovms-host:8000"]
```

其中：Prometheus 定期抓取该地址，配合 Grafana 绘制仪表盘。

## 告警建议

  - 错误率持续升高；
  - P99 延迟超过阈值；
  - 活跃请求持续接近上限（需要扩容）。

## 相关

  - 性能分析与调优见 [吞吐量优化](1919_Tools_OV_ThroughputOpt.md)。
  - 部署形态见 [Docker 部署](1996_Tools_OV_OVMSDocker.md)。

## Reference

  - [OVMS
    Metrics](https://docs.openvino.ai/2025/model-server/ovms_docs_metrics.html)
