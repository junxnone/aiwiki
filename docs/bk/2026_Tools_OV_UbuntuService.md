-----

| Title     | Tools OV UbuntuService                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:45Z`                                 |
| Updated @ | `2026-12-09T11:06:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2026) |

-----

# Ubuntu 服务部署

把推理程序作为后台服务运行在 Ubuntu 上：开机自启、崩溃自动重启、日志集中管理。常用 systemd。

## 目录与用户

    /opt/ovapp/
    ├── app.py
    ├── venv/
    └── models/

建议用专门的低权限用户运行；若使用 GPU、NPU，把该用户加入 `render` 组，见 [GPU
驱动配置](1845_Tools_OV_GPUDriver.md)。

## systemd 单元

``` ini
# /etc/systemd/system/ovapp.service
[Unit]
Description=OpenVINO inference service
After=network.target

[Service]
User=ovapp
Group=render
WorkingDirectory=/opt/ovapp
ExecStart=/opt/ovapp/venv/bin/python app.py
Restart=on-failure
RestartSec=3
Environment=OPENVINO_LOG_LEVEL=2
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

其中：`Restart=on-failure` 崩溃后自动重启；`Group=render` 让服务能访问显卡设备；环境变量按需设置。

``` bash
sudo systemctl daemon-reload
sudo systemctl enable --now ovapp
sudo journalctl -u ovapp -f
```

## 要点

| 项    | 建议                                                        |
| ---- | --------------------------------------------------------- |
| 缓存目录 | 放在服务用户可写的目录，见 [模型缓存](0943_Tools_OV_ModelCache.md)         |
| 线程数  | 与其他服务共存时限制，见 [CPU 线程调度](1932_Tools_OV_CPUThreading.md)    |
| 监控   | 暴露健康检查与指标                                                 |
| 升级   | 固定版本，先在测试环境回归，见 [性能回归检查](1924_Tools_OV_PerfRegression.md) |

表说明：运维层面的问题多于推理本身。

## 替代方案

需要多模型管理与标准接口时，用 [Model Server](0945_Tools_OV_OVMS.md) 或容器化，见 [Docker
部署](1996_Tools_OV_OVMSDocker.md)。

## Reference

  - [systemd.service](https://www.freedesktop.org/software/systemd/man/systemd.service.html)
