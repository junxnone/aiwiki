-----

| Title     | Tools OV POT                                          |
| --------- | ----------------------------------------------------- |
| Created @ | `2021-02-02T03:09:49Z`                                |
| Updated @ | `2026-12-02T10:47:29Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/177) |

-----

# ~~POT~~

> 已经被 [NNCF](0451_Tools_OV_NNCF.md) 替代。**POT 从 OpenVINO 2024.0
> 起停止支持**，随它分发的 `openvino-dev` 开发工具包也已不再发布（2025 年起 PyPI
> 上没有新版本）。本文只保留旧流程，供读老教程时参考；新项目请直接用 NNCF，见 [INT8
> 模型](0182_Tools_OV_INT8Model.md)。

  - POT - `Post-Training Optimization Toolkit`
  - POT Command Line
  - POT API
  - OpenVINO Deep Learning Workbench（同样已停止维护，见
    [Workbench](0178_Tools_OV_Workbench.md)）

POT 是 OpenVINO 早期的训练后量化工具：不重新训练，用少量校准数据把 FP32 模型量化成 INT8。

## 迁移到 NNCF

| POT（旧）                                 | NNCF（现在）                                                |
| -------------------------------------- | ------------------------------------------------------- |
| `pot -c config.json` 命令行               | 没有命令行，写 Python 脚本调用 `nncf.quantize()`                   |
| `DefaultQuantization` 算法               | `nncf.quantize(model, calibration_dataset)`             |
| `preset: performance / mixed`          | `preset=nncf.QuantizationPreset.PERFORMANCE / MIXED`    |
| `stat_subset_size`                     | `subset_size`（默认 128）                                   |
| `AccuracyAwareQuantization` 算法         | `nncf.quantize_with_accuracy_control(...)`，额外传入验证集和精度函数 |
| Accuracy Checker 的 yaml 配置（数据集、预处理、指标） | `nncf.Dataset(数据加载器, transform_fn)` 加上自己写的验证函数          |
| `engine`、`compression` 配置段             | 函数参数                                                    |
| TPE 超参数搜索                              | 没有直接对应；可手动调 `preset`、`subset_size`、`ignored_scope`      |
| 输出的 INT8 IR                            | 同样是 IR：`ov.save_model(quantized_model, "m_int8.xml")`   |

``` python
import nncf
import openvino as ov

model = ov.Core().read_model("m.xml")
calibration = nncf.Dataset(data_loader, lambda item: item[0])
quantized = nncf.quantize(model, calibration, preset=nncf.QuantizationPreset.PERFORMANCE, subset_size=300)
ov.save_model(quantized, "m_int8.xml")
```

表中：左列是 POT 的概念，右列是 NNCF 里对应的 API，详细参数见 [NNCF Post-training
Quantization](0561_Tools_OV_NNCF_PTQ.md)。

以下是旧版 POT 的内容，仅作历史参考。

## 量化的基本公式

$$ q=\\mathrm{clip}\\Big(\\mathrm{round}\\big(\\tfrac{x}{s}\\big)+z,\\
q\_{min},\\ q\_{max}\\Big),\\qquad \\hat{x}=s,(q-z) $$

其中：

  - $x$：浮点值；$q$：量化后的整数（INT8 时 $q\_{min},q\_{max}$ 为 $-128,127$ 或
    $0,255$）
  - $s$：scale（缩放系数），由校准数据统计得到；$z$：zero point（零点）
  - $\\hat{x}$：反量化后的近似值；量化误差来自取整和截断
  - 校准数据用来估计激活的取值范围，从而确定 $s$ 和 $z$

## Pipeline（旧版 POT 流程）

| Num | Steps                                              | Description                         |
| --- | -------------------------------------------------- | ----------------------------------- |
| 1   | Install `requirments` & `accuracy_checker` & `POT` |                                     |
| 2   | MO ==\> FP32 Model                                 |                                     |
| 3   | Prepare Dataset                                    |                                     |
| 4   | Prepare `accuracy checker` config file             | yaml format                         |
| 5   | Prepare `POT` config file                          | json format                         |
| 6   | Run `POT`                                          | Gen INT8 Model                      |
| 7   | `Optional` Convert Blob                            | compile\_tool junxnone/tech-io\#911 |

表中：

  - **MO**：Model Optimizer；**IR**：OpenVINO 中间表示
  - 对比结论：流程是「FP32 的 IR → 校准量化 → INT8 的 IR」，配置分别写在 accuracy checker 的
    yaml 和 POT 的 json 里

POT 配置（json）的典型结构：

``` json
{
  "model": { "model_name": "m", "model": "m.xml", "weights": "m.bin" },
  "engine": { "config": "accuracy_checker.yml" },
  "compression": {
    "algorithms": [
      { "name": "DefaultQuantization",
        "params": { "preset": "performance", "stat_subset_size": 300 } }
    ]
  }
}
```

其中：

  - `model`：FP32 模型文件；`engine.config`：Accuracy Checker 的配置，描述数据集与预处理、指标
  - `algorithms`：使用的量化算法；`preset`：`performance`（速度优先）或 `mixed`（精度优先）
  - `stat_subset_size`：用多少张校准样本统计激活范围

## Algos（旧版 POT 算法）

  - [DefaultQuantization
    Algorithm](https://docs.openvinotoolkit.org/latest/pot_compression_algorithms_quantization_default_README.html)
  - [AccuracyAwareQuantization
    Algorithm](https://docs.openvinotoolkit.org/latest/pot_compression_algorithms_quantization_accuracy_aware_README.html)
  - [Tree-Structured Parzen Estimator
    (TPE)](https://docs.openvinotoolkit.org/latest/pot_compression_optimization_tpe_README.html)

| 算法                        | 说明                                                 |
| ------------------------- | -------------------------------------------------- |
| DefaultQuantization       | 默认的快速量化，只需少量未标注的校准数据                               |
| AccuracyAwareQuantization | 量化后如果精度下降超过阈值，把对精度影响大的层恢复为浮点                       |
| TPE                       | 用 Tree-Structured Parzen Estimator 搜索量化参数，贝叶斯优化的一种 |

表中：对比结论：先用 DefaultQuantization，精度不达标再用 AccuracyAwareQuantization；TPE
用于进一步搜索参数。

![image](media/48192e6149d2f8190ace93d282087fd0edcd2399.png)
![image](media/cf3efdd03d7b6385d71d2a1288238a121d553335.png)

图中：以上两图为原文档附带的 POT 相关示意图，对应上面的流程与算法。

## Reference

  - [Post-Training Optimization
    Toolkit](https://docs.openvinotoolkit.org/latest/pot_README.html)
  - [Post-Training Optimization Toolkit Installation
    Guide](https://docs.openvinotoolkit.org/latest/pot_InstallationGuide.html)
