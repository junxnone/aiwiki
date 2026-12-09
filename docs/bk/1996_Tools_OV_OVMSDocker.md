-----

| Title     | Tools OV OVMSDocker                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:23Z`                                 |
| Updated @ | `2026-12-09T11:02:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1996) |

-----

# Docker 部署

Docker 是部署 OVMS 最简单的方式：镜像已包含运行时与服务程序。

## 基本命令

``` bash
docker run -d --name ovms --restart unless-stopped \
  -p 9000:9000 -p 8000:8000 \
  -v /data/models:/models:ro \
  openvino/model_server:latest \
  --config_path /models/config.json --port 9000 --rest_port 8000
```

其中：

  - `-v ...:ro` 以只读方式挂载模型目录。
  - `--restart unless-stopped` 让服务随 Docker 自动恢复。
  - 生产环境用固定的镜像版本而不是 `latest`。

## 使用 GPU 与 NPU

``` bash
docker run -d --device /dev/dri --group-add=$(stat -c "%g" /dev/dri/render* | head -1) \
  -p 9000:9000 -v /data/models:/models:ro openvino/model_server:latest-gpu \
  --model_name resnet --model_path /models/resnet --port 9000 --target_device GPU
```

其中：GPU 版本镜像需要透传设备，原理见 [Docker 镜像](1843_Tools_OV_Docker.md)；镜像 tag 名称以
Docker Hub 为准。

## Docker Compose

``` yaml
services:
  ovms:
    image: openvino/model_server:latest
    ports: ["9000:9000", "8000:8000"]
    volumes: ["./models:/models:ro"]
    command: --config_path /models/config.json --port 9000 --rest_port 8000
```

## 检查

``` bash
curl http://localhost:8000/v1/config          # 查看已加载模型状态
curl http://localhost:8000/v2/health/ready    # 就绪检查
```

其中：就绪检查可用于编排系统的健康探针。接口路径以官方为准。

## 后续

  - 规模化部署见 [Kubernetes 部署](1997_Tools_OV_OVMSK8s.md)。
  - 配置多个模型见 [多模型与版本管理](1990_Tools_OV_OVMSVersions.md)。

## Reference

  - [OVMS
    Deployment](https://docs.openvino.ai/2025/model-server/ovms_docs_deploying_server.html)
