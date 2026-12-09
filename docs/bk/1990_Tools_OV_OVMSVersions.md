-----

| Title     | Tools OV OVMSVersions                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:10Z`                                 |
| Updated @ | `2026-12-09T11:02:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1990) |

-----

# 多模型与版本管理

一个 OVMS 实例可以同时服务多个模型、每个模型多个版本，通过配置文件管理。

## 目录结构

    models/
    ├── resnet/
    │   ├── 1/ model.xml model.bin
    │   └── 2/ model.xml model.bin
    └── bert/
        └── 1/ model.xml model.bin

其中：模型名下的数字目录是版本，OVMS 默认只服务最新版本，也可配置。

## 配置文件

``` json
{
  "model_config_list": [
    {"config": {"name": "resnet", "base_path": "/models/resnet",
                "model_version_policy": {"specific": {"versions": [1, 2]}}}},
    {"config": {"name": "bert", "base_path": "/models/bert", "target_device": "CPU"}}
  ]
}
```

启动时用 `--config_path /models/config.json`。

## 版本策略

| 策略         | 含义              |
| ---------- | --------------- |
| `latest`   | 最新的 N 个版本（默认 1） |
| `all`      | 所有版本            |
| `specific` | 指定的版本列表         |

表说明：灰度发布可同时服务新旧两个版本，客户端按版本号选择。

## 热更新

OVMS 会定期检查配置与模型目录，发现新版本或配置变化时自动加载，无需重启。更新流程：

1.  把新版本放入新的数字目录；
2.  服务自动加载；
3.  客户端切换到新版本，确认后下线旧版本。

## 相关

云端存放见 [云存储模型仓库](2000_Tools_OV_OVMSCloudStorage.md)，基础见
[视觉模型部署](1988_Tools_OV_OVMSVision.md)。

## Reference

  - [OVMS Model
    Repository](https://docs.openvino.ai/2025/model-server/ovms_docs_models_repository.html)
