-----

| Title     | Tools OV NPUDynamic                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:54Z`                                 |
| Updated @ | `2026-12-09T10:54:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1943) |

-----

# NPU 动态形状

NPU 偏好静态形状，因为编译器需要在编译期规划内存与计算。动态形状的支持是逐步增加的，需要关注所用版本的限制。

## 处理方式

| 方式               | 说明                                |
| ---------------- | --------------------------------- |
| 固定形状             | 编译前 `reshape` 成具体形状，最稳妥           |
| 多个形状各编译一份        | 针对常用形状分别编译，运行时选择                  |
| 填充（padding）到固定长度 | 把变长输入补齐到上界，使用掩码处理                 |
| 有界动态             | 在新版本中按上界编译，运行时使用不超过上界的形状（以官方支持为准） |

表说明：多数场景用“固定形状加填充”即可。

## 示例

``` python
model = core.read_model("model.xml")
model.reshape({"input_ids": [1, 128]})
compiled = core.compile_model(model, "NPU")
```

其中：把序列长度固定为 128，输入不足时在外部补齐，并用注意力掩码屏蔽补齐位置。

## LLM 的情况

NPU 上的 LLM 推理通常使用固定的最大提示长度与分阶段（预填充与解码）的静态图，由 GenAI 管理，见
[GenAI](0946_Tools_OV_GenAI.md)。

## 注意

  - 形状基础见 [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md)。
  - 编译相关见 [NPU 编译器](1941_Tools_OV_NPUCompiler.md)，批处理见 [NPU
    批处理](1892_Tools_OV_NPUBatch.md)。

## Reference

  - [NPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/npu-device.html)
