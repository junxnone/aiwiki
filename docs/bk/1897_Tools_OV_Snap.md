-----

| Title     | Tools OV Snap                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:59Z`                                 |
| Updated @ | `2026-12-09T10:46:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1897) |

-----

# Ubuntu Snap 集成

Snap 是 Ubuntu 的容器化打包格式。把基于 OpenVINO 的应用打包成 snap，可以带上依赖并沙箱运行，需要正确声明对
GPU、NPU 的访问权限。

## snapcraft 要点

``` yaml
name: ov-demo
base: core22
parts:
  app:
    plugin: python
    source: .
    python-packages: [openvino, numpy]
apps:
  ov-demo:
    command: bin/ov-demo
    plugs: [home, hardware-observe, opengl]
```

其中：

  - `plugs` 声明接口：`home` 读用户文件，`hardware-observe` 查看硬件，`opengl` 访问 GPU
    相关节点。
  - 具体的 GPU、NPU 接口随 snap 平台版本而变，需要参考 Canonical 与 Intel 的文档，必要时使用专用接口。

## 设备访问

  - 沙箱默认不能访问 `/dev/dri`、`/dev/accel`，需要相应 plug 才能让 `available_devices`
    出现 GPU、NPU。
  - 容器类问题的思路与 [Docker 镜像](1843_Tools_OV_Docker.md) 相同：驱动在宿主，容器只带用户态。

## 验证

``` bash
snap install --dangerous ./ov-demo_*.snap
ov-demo.python -c "import openvino as ov; print(ov.Core().available_devices)"
```

只出现 `CPU` 时，检查 plug 是否已连接：`snap connections ov-demo`。

## Reference

  - [Snapcraft 文档](https://snapcraft.io/docs)
  - [OpenVINO
    安装](https://docs.openvino.ai/2025/get-started/install-openvino.html)
