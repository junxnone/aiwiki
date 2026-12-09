-----

| Title     | Tools OV OVMSK8s                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:25Z`                                 |
| Updated @ | `2026-12-09T11:02:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1997) |

-----

# Kubernetes 部署

Kubernetes 提供扩缩容、滚动升级与自愈，适合规模化部署 OVMS。OpenVINO 提供 Operator，也可以用普通的
Deployment 与 Service。

## 普通 Deployment

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: ovms}
spec:
  replicas: 2
  selector: {matchLabels: {app: ovms}}
  template:
    metadata: {labels: {app: ovms}}
    spec:
      containers:
      - name: ovms
        image: openvino/model_server:latest
        args: ["--config_path", "/models/config.json", "--port", "9000", "--rest_port", "8000"]
        ports: [{containerPort: 9000}, {containerPort: 8000}]
        readinessProbe: {httpGet: {path: /v2/health/ready, port: 8000}}
        volumeMounts: [{name: models, mountPath: /models, readOnly: true}]
      volumes: [{name: models, persistentVolumeClaim: {claimName: models-pvc}}]
---
apiVersion: v1
kind: Service
metadata: {name: ovms}
spec:
  selector: {app: ovms}
  ports: [{name: grpc, port: 9000}, {name: rest, port: 8000}]
```

其中：

  - `readinessProbe` 保证模型加载完才接收流量。
  - 模型放在持久卷里，或使用云存储，见 [云存储模型仓库](2000_Tools_OV_OVMSCloudStorage.md)。
  - 生产中固定镜像版本。

## 使用 GPU

通过设备插件为 Pod 请求 `gpu.intel.com/i915` 之类的资源，并使用 GPU 版镜像；资源名依赖所装的 Intel
设备插件。

## Operator

OVMS 提供 Kubernetes Operator（可通过 OperatorHub 安装），用自定义资源 `ModelServer`
描述服务，简化部署。以官方文档为准。

## 扩缩容

``` mermaid
flowchart LR
    A[流量] --> B[Service 负载均衡]
    B --> C1[OVMS Pod 1]
    B --> C2[OVMS Pod 2]
    D[HPA 按 CPU 或自定义指标] --> B
```

图说明：HPA 根据负载调整副本数；指标来源见 [监控指标](1994_Tools_OV_OVMSMetrics.md)。

## Reference

  - [OVMS on
    Kubernetes](https://docs.openvino.ai/2025/model-server/ovms_docs_deploying_server_kubernetes.html)
