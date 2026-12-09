-----

| Title     | Tools OV NodeJS                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:52Z`                                 |
| Updated @ | `2026-12-09T10:46:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1894) |

-----

# Node.js 绑定

OpenVINO 提供 `openvino-node` 包，让 JavaScript 与 TypeScript 可以在 Node.js
里推理，适合 Electron 桌面应用或服务端。

## 安装与使用

``` bash
npm install openvino-node
```

``` javascript
const { addon: ov } = require('openvino-node');

async function main() {
  const core = new ov.Core();
  const model = await core.readModel('model.xml');
  const compiled = await core.compileModel(model, 'CPU');

  const input = new ov.Tensor(ov.element.f32, [1, 3, 224, 224],
                              new Float32Array(1 * 3 * 224 * 224));
  const result = compiled.infer([input]);
  console.log(result);
}
main();
```

其中：

  - API 与 Python 版相似：`Core`、`readModel`、`compileModel`、`infer`。
  - 张量用 TypedArray 作为底层数据。
  - 异步方法返回 Promise，不阻塞事件循环。

## 注意

  - 需要先准备好 IR 模型，转换见 [ovc 与 convert\_model](0940_Tools_OV_OVC.md)。
  - 图像预处理（解码、缩放）要在 JS 侧用图像库完成，或使用 [预处理 API](1886_Tools_OV_PrePostAPI.md)
    的相关功能（支持范围以 Node 绑定文档为准）。
  - 平台与 Node 版本要求见 npm 包说明。
  - 大模型文本生成在 Node 里可用 `openvino-genai-node`，见
    [GenAI](0946_Tools_OV_GenAI.md)。

## Reference

  - [OpenVINO Node.js
    API](https://docs.openvino.ai/2025/api/nodejs_api/nodejs_api.html)
