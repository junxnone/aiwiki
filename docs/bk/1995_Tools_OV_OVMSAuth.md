-----

| Title     | Tools OV OVMSAuth                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:20Z`                                 |
| Updated @ | `2026-12-09T11:02:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1995) |

-----

# 访问控制

模型服务暴露到网络后，需要控制谁能访问、流量是否加密。OVMS 本身提供的安全能力有限，通常与外部组件组合使用。

## 层次

``` mermaid
flowchart LR
    C[客户端] -->|HTTPS 与认证| G[网关或反向代理]
    G -->|内网| S[OVMS]
```

图说明：把 OVMS 放在内网，由网关处理认证、限流与加密。

## 措施

| 措施     | 说明                                                |
| ------ | ------------------------------------------------- |
| TLS    | OVMS 支持为 gRPC 与 REST 配置 TLS（证书、密钥、客户端认证），配置项见官方文档 |
| 网关认证   | 用 Nginx、Envoy 或云网关做 API Key、OAuth、mTLS            |
| 网络隔离   | 只在内网或服务网格内暴露端口                                    |
| 限流     | 在网关层限制每个客户端的请求速率                                  |
| 模型仓库权限 | 云存储用最小权限的只读凭据                                     |

表说明：认证与限流放网关，加密可在网关或 OVMS 本身处理。

## Nginx 示例

``` nginx
server {
  listen 443 ssl;
  location /v3/ {
    if ($http_authorization != "Bearer SECRET_TOKEN") { return 401; }
    proxy_pass http://ovms:8000;
  }
}
```

其中：这里只是示意，生产中应使用成熟的认证方案，不要硬编码令牌。

## 注意

  - 不要把 8000、9000 端口直接暴露到公网。
  - 日志里不要记录敏感输入。
  - 云部署参考 [Kubernetes 部署](1997_Tools_OV_OVMSK8s.md)，基础见 [Model
    Server](0945_Tools_OV_OVMS.md)。

## Reference

  - [OVMS
    Security](https://docs.openvino.ai/2025/model-server/ovms_docs_security.html)
