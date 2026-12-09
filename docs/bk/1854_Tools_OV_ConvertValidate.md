-----

| Title     | Tools OV ConvertValidate                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:21Z`                                 |
| Updated @ | `2026-12-09T10:43:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1854) |

-----

# 转换结果数值校验

转换完成不等于正确。必须用同一份输入对比原框架和 OpenVINO 的输出，才能确认图变换、精度转换没有引入偏差。

## 流程

``` mermaid
flowchart LR
    A[固定随机种子与输入] --> B[原框架 CPU 推理]
    A --> C[OpenVINO 推理]
    B --> D[对比输出]
    C --> D
```

图说明：两条路径用完全相同的输入，差异只来自模型本身与运行时。

## 示例

``` python
import numpy as np, torch, openvino as ov

x = torch.randn(1, 3, 224, 224)
ref = model.eval()(x).detach().numpy()

compiled = ov.Core().compile_model(ov.convert_model(model, example_input=x), "CPU")
out = compiled(x.numpy())[0]

print("max abs diff:", np.abs(ref - out).max())
print("cosine:", float((ref.ravel() @ out.ravel()) / (np.linalg.norm(ref) * np.linalg.norm(out))))
```

其中：

  - `max abs diff` 看最坏情况；`cosine` 看整体方向，适合高维输出。
  - FP32 下差异通常在 1e-5 量级，FP16 与 INT8 会明显更大，容差要按精度设定。

## 注意

  - 必须 `eval()`，否则 Dropout、BatchNorm 行为不同。
  - 模型默认保存为 FP16 权重，精度敏感时导出 FP32。
  - 分类、检测等任务最终看任务指标，不只看张量差异。
  - 性能与精度的权衡见 [OpenVINO 优化](0509_Tools_OV_Optimizations.md)。

## Reference

  - [OpenVINO
    精度排查](https://docs.openvino.ai/2025/openvino-workflow/model-preparation/convert-model-pytorch.html)
