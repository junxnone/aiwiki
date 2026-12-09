-----

| Title     | Tools OV OVMSCloudStorage                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:30Z`                                 |
| Updated @ | `2026-12-09T11:02:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2000) |

-----

# 云存储模型仓库

OVMS 可以直接从云存储读取模型，不必把模型打包进镜像或复制到本地磁盘。更新模型只需在存储里放入新版本。

## 支持的存储

| 存储                   | 路径写法                  |
| -------------------- | --------------------- |
| Amazon S3 及兼容服务      | `s3://bucket/path`    |
| Google Cloud Storage | `gs://bucket/path`    |
| Azure Blob           | `az://container/path` |
| 本地、挂载卷               | `/models/...`         |

表说明：只需把 `base_path` 或 `--model_path` 换成对应 URL。

## 配置

``` bash
docker run -d -p 9000:9000 \
  -e AWS_ACCESS_KEY_ID=xxx -e AWS_SECRET_ACCESS_KEY=yyy -e AWS_REGION=us-east-1 \
  openvino/model_server:latest \
  --model_name resnet --model_path s3://my-bucket/resnet --port 9000
```

其中：凭据通过环境变量或云平台的身份机制（IAM 角色、工作负载身份）提供，后者更安全。变量名与方式因云厂商而异。

## 目录要求

云路径下的结构与本地一致：`s3://my-bucket/resnet/1/model.xml` 等，版本为数字目录，见
[多模型与版本管理](1990_Tools_OV_OVMSVersions.md)。

## 注意

  - 首次加载需要下载，启动慢；之后热更新由服务轮询存储完成。
  - 凭据用最小权限的只读账号，见 [访问控制](1995_Tools_OV_OVMSAuth.md)。
  - 在 Kubernetes 中配合使用见 [Kubernetes 部署](1997_Tools_OV_OVMSK8s.md)。

## Reference

  - [OVMS Cloud
    Storage](https://docs.openvino.ai/2025/model-server/ovms_docs_models_repository.html)
