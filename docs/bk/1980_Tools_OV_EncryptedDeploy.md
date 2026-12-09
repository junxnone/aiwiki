-----

| Title     | Tools OV EncryptedDeploy                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:00:02Z`                                 |
| Updated @ | `2026-12-09T11:00:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1980) |

-----

# 加密模型部署

把 LLM 部署到客户环境时，既要让模型可运行，又要保护权重不被轻易取走。基本做法是：模型加密存放，运行时解密到内存。

## 方案

``` mermaid
flowchart LR
    A[导出的模型目录] -->|打包加密| B[加密包]
    B -->|分发| C[客户机]
    C -->|密钥服务获取密钥| D[内存解密]
    D --> E[GenAI 从内存加载]
```

图说明：加密包可自由分发，密钥单独管理；解密后的模型只存在于内存中。

## 要点

| 项    | 说明                                                                |
| ---- | ----------------------------------------------------------------- |
| 内存加载 | 通过 `read_model` 的内存接口加载，见 [模型加密实战](1947_Tools_OV_ModelEncrypt.md) |
| 缓存加密 | 编译缓存也要加密，见 [缓存加密](1948_Tools_OV_CacheEncrypt.md)                  |
| 密钥管理 | 使用系统密钥库、硬件模块或远程授权，不要硬编码                                           |
| 更强隔离 | 机密计算，见 [SGX 与可信执行](1949_Tools_OV_SGXTEE.md)                       |

表说明：模型文件、缓存、密钥三者缺一不可。

## GenAI 的限制

GenAI
管线一般以目录路径加载，使用内存加载需要对应版本提供的接口（可传入内存中的模型与权重）；如果版本不支持，可先把解密后的目录放在内存文件系统（如
tmpfs）里，避免落到磁盘：

``` bash
mount -t tmpfs -o size=8g tmpfs /run/model
```

其中：把解密结果放在 tmpfs 里，进程退出后即消失。需注意其他有权限的用户仍可读。

## 现实期望

加密提高的是获取模型的门槛，无法防止有 root 权限的使用者从内存中取出。真正保密的场景应使用云端推理或机密计算。总体安全见
[Security](0176_Tools_OV_Security.md)。

## Reference

  - [OpenVINO
    Security](https://docs.openvino.ai/2025/about-openvino.html)
