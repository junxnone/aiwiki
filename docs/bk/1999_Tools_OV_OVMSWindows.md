-----

| Title     | Tools OV OVMSWindows                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:28Z`                                 |
| Updated @ | `2026-12-09T11:02:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1999) |

-----

# Windows 服务

OVMS 提供 Windows 原生版本，不依赖容器，可以直接运行，也可以注册为 Windows 服务随系统启动。

## 获取与运行

从官方发布页下载 Windows 压缩包，解压后用脚本设置环境并启动：

``` bat
cd C:\ovms
setupvars.bat
ovms.exe --model_name resnet --model_path C:\models\resnet --port 9000 --rest_port 8000
```

其中：`setupvars.bat` 配置运行时路径；参数与 Linux 版本一致。

## 注册为服务

OVMS 本身是普通进程，可借助服务封装工具注册，例如 NSSM 或 Windows 自带的 `sc`：

``` bat
nssm install OVMS C:\ovms\ovms.exe --config_path C:\models\config.json --port 9000 --rest_port 8000
nssm start OVMS
```

其中：`nssm install 服务名 程序 参数` 创建服务；服务以系统账户运行，要确认账户有权访问模型目录。

## 注意

| 项   | 说明                                    |
| --- | ------------------------------------- |
| 防火墙 | 放行服务端口，或只监听本机                         |
| 设备  | Windows 上可用 CPU、GPU（需 Intel 显卡驱动）、NPU |
| 日志  | 重定向到文件，便于排查                           |
| 更新  | 停服务、替换文件、重启                           |

表说明：和 Linux 的主要差异在进程管理与路径写法。

## 相关

  - 驱动准备见 [GPU 驱动配置](1845_Tools_OV_GPUDriver.md)。
  - 容器化做法见 [Docker 部署](1996_Tools_OV_OVMSDocker.md)。

## Reference

  - [OVMS on
    Windows](https://docs.openvino.ai/2025/model-server/ovms_docs_deploying_server_baremetal.html)
