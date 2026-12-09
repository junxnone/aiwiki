-----

| Title     | Tools OV KServe                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:27Z`                                 |
| Updated @ | `2026-12-09T11:02:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1998) |

-----

# KServe 集成

KServe 是 Kubernetes 上的模型服务平台，统一管理推理服务、自动扩缩容、金丝雀发布。OVMS 可以作为 KServe 的运行时。

## 关系

``` mermaid
flowchart TD
    A[InferenceService] --> B[ServingRuntime OVMS]
    B --> C[OVMS Pod]
    C --> D[(模型存储 S3 GCS PVC)]
```

图说明：用户声明 `InferenceService`，KServe 选择匹配的运行时（OVMS）启动容器，并从存储拉取模型。

## 为什么

OVMS 本身使用 KServe v2 协议，所以与 KServe 天然兼容。在 KServe 上使用，可获得：

| 能力    | 说明                   |
| ----- | -------------------- |
| 自动扩缩容 | 按请求并发自动调整，可缩到零       |
| 金丝雀发布 | 按比例分流到新旧版本           |
| 统一接口  | 与其他框架的模型使用同一套 API    |
| 存储抽象  | 通过 `storageUri` 拉取模型 |

表说明：KServe 负责编排，OVMS 负责推理。

## 示例

``` yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata: {name: resnet}
spec:
  predictor:
    model:
      modelFormat: {name: openvino_ir}
      runtime: kserve-ovms
      storageUri: s3://models/resnet
```

其中：`modelFormat` 与 `runtime` 名称取决于集群里注册的运行时，需按所装 OVMS 运行时定义调整。

## 注意

  - 版本之间的字段变化较大，安装与示例以 OVMS 与 KServe 官方文档为准。
  - 基础概念见 [Kubernetes 部署](1997_Tools_OV_OVMSK8s.md) 与
    [多模型与版本管理](1990_Tools_OV_OVMSVersions.md)。

## Reference

  - [OVMS with
    KServe](https://docs.openvino.ai/2025/model-server/ovms_docs_kubernetes.html)
  - [KServe](https://kserve.github.io/website/)
