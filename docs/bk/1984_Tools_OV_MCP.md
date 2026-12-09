-----

| Title     | Tools OV MCP                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:01:58Z`                                 |
| Updated @ | `2026-12-09T11:01:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1984) |

-----

# MCP 集成

MCP（Model Context Protocol）是连接 LLM 应用与外部工具、数据源的开放协议。一个 MCP
服务器暴露工具与资源，任何支持 MCP 的客户端都可以使用，避免为每个应用重复写适配。

## 角色

``` mermaid
flowchart LR
    A[LLM 应用 MCP 客户端] <-->|JSON-RPC| B[MCP 服务器]
    B --> C[文件系统]
    B --> D[数据库]
    B --> E[Web API]
```

图说明：客户端通过标准协议发现并调用服务器提供的工具。

## 与 OpenVINO 的关系

OpenVINO 提供推理能力，MCP 提供工具接入。两种常见组合：

| 组合                    | 说明                                                                             |
| --------------------- | ------------------------------------------------------------------------------ |
| 本地模型作 Agent 大脑        | 用 OpenVINO 跑 LLM，通过 MCP 客户端调用各种工具，见 [Agent 与工具调用](1983_Tools_OV_AgentTools.md) |
| OpenVINO 能力暴露为 MCP 服务 | 把图像分类、语音识别等封装成 MCP 工具，供其他 Agent 调用                                             |

表说明：前者用 MCP 扩展模型能力，后者把推理能力开放给他人。

## 服务端示意

``` python
from mcp.server.fastmcp import FastMCP
import openvino as ov

mcp = FastMCP("ov-classifier")
compiled = ov.Core().compile_model("resnet.xml", "CPU")

@mcp.tool()
def classify(image_path: str) -> str:
    """对图片分类，返回 top-1 类别 id。"""
    x = load_and_preprocess(image_path)
    return str(int(compiled(x)[0].argmax()))

if __name__ == "__main__":
    mcp.run()
```

其中：`@mcp.tool()` 把函数暴露为 MCP 工具，函数文档字符串作为工具描述；SDK 接口随版本变化，以 MCP 官方文档为准。

## 安全

只给工具最小权限；对参数做校验；对不可信的服务器保持警惕，防止提示注入。

## Reference

  - [Model Context Protocol](https://modelcontextprotocol.io/)
