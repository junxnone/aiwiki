-----

| Title     | Tools OV Docker                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:41Z`                                 |
| Updated @ | `2026-12-09T09:41:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1843) |

-----

# Docker 镜像

用 Docker 可以把 OpenVINO
运行时与应用依赖固定下来，避免“在我机器上能跑”的问题，也方便部署到服务器或边缘节点。本文说明官方镜像的类型、如何把
GPU 与 NPU 设备传进容器，以及自己构建镜像的基本写法。

## 镜像来源

  - Docker Hub 的 `openvino/` 组织下有官方镜像，常见的有运行时镜像与开发镜像（含 Python 包）；Model
    Server 镜像见 [Model Server](0945_Tools_OV_OVMS.md)。
  - 具体 tag 名称随版本变化，请在 Docker Hub 页面确认后再使用，不要凭旧文档拼写。
  - 也可以不用官方镜像，在 `python:3.x-slim` 之上 `pip install openvino` 自行构建，体积更可控。

## 最小可用 Dockerfile

``` dockerfile
FROM python:3.11-slim
RUN pip install --no-cache-dir openvino numpy
WORKDIR /app
COPY infer.py model.xml model.bin ./
CMD ["python", "infer.py"]
```

其中：

  - 基础镜像用 slim 可减小体积；`openvino` 这个 pip 包已包含 CPU 插件。
  - 模型文件可以打进镜像，也可以用卷挂载，后者便于更换模型。

## 传入 GPU 与 NPU

容器内能否使用 Intel 设备，取决于宿主机驱动和设备节点是否透传：

``` bash
# Intel GPU：透传 DRI 设备，并加入 render 组
docker run --rm -it --device /dev/dri --group-add $(stat -c "%g" /dev/dri/render* | head -1) my-ov-app

# Intel NPU：透传加速器设备
docker run --rm -it --device /dev/accel --group-add $(stat -c "%g" /dev/accel/accel* | head -1) my-ov-app
```

命令说明：

  - `--device /dev/dri`：GPU 的 DRM 设备节点；容器里仍需安装用户态计算运行时，见 GPU 驱动配置。
  - `--group-add`：设备节点属于 `render` 等组，容器内用户需要加入对应组才有读写权限。
  - 驱动内核模块在宿主机上，容器只带用户态库；宿主机驱动不可用时，容器内也不可用。

## 验证

``` bash
docker run --rm my-ov-app python -c "import openvino as ov; print(ov.Core().available_devices)"
```

输出里应出现 `CPU`，以及透传成功后的 `GPU`、`NPU`。设备缺失时先排查宿主机，再看 常见安装报错。

## 注意

  - 不要用 `--privileged` 图省事，应只透传需要的设备。
  - 镜像里的 OpenVINO 版本与导出 IR 的版本保持一致，见 版本与发布节奏。

## Reference

  - [OpenVINO Docker
    文档](https://docs.openvino.ai/2025/get-started/install-openvino/install-openvino-docker-linux.html)
  - [openvino Docker Hub](https://hub.docker.com/u/openvino)
