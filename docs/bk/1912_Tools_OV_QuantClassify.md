-----

| Title     | Tools OV QuantClassify                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:15Z`                                 |
| Updated @ | `2026-12-09T10:49:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1912) |

-----

# 图像分类量化

以 ResNet-50 为例，演示训练后量化的完整流程：准备校准数据、量化、评估、对比速度。

## 步骤

``` mermaid
flowchart LR
    A[FP32 IR 模型] --> B[准备校准集 300 张]
    B --> C[nncf.quantize]
    C --> D[INT8 IR]
    D --> E[评估 Top-1 与速度]
```

图说明：整个流程不需要训练，几分钟内完成。

## 代码

``` python
import nncf, openvino as ov
from torchvision import datasets, transforms

tf = transforms.Compose([transforms.Resize(256), transforms.CenterCrop(224),
                         transforms.ToTensor(),
                         transforms.Normalize([0.485,0.456,0.406],[0.229,0.224,0.225])])
loader = torch.utils.data.DataLoader(datasets.ImageFolder("calib", tf), batch_size=1)

calib = nncf.Dataset(loader, lambda x: x[0].numpy())
model = ov.Core().read_model("resnet50.xml")
q = nncf.quantize(model, calib, subset_size=300)
ov.save_model(q, "resnet50_int8.xml")
```

其中：校准数据的预处理必须与推理一致；批大小为 1 简化了形状处理。

## 评估

1.  用验证集分别跑 FP32 与 INT8，比较 Top-1，通常掉点在 1% 以内。
2.  用 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md) 比较吞吐与延迟。
3.  掉点过大时先看 [校准数据集选择](1900_Tools_OV_Calibration.md)，再用
    [带精度控制的量化](1902_Tools_OV_AccuracyAware.md)。

## Reference

  - [OpenVINO Notebooks:
    Quantization](https://github.com/openvinotoolkit/openvino_notebooks)
