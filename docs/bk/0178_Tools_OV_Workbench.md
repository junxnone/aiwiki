-----

| Title     | Tools OV Workbench                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2020-02-03T03:42:45Z`                                |
| Updated @ | `2026-12-02T10:47:33Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/178) |

-----

# Workbench

Deep Learning Workbench（DL Workbench）是 OpenVINO 提供的基于 Web 的图形界面工具，把「下载模型
→ 转换 → 量化 → 精度检查 → 性能对比」整条流程放在一个界面里完成，不需要手写命令行。

> **已停止维护，不要再使用**：本地安装版的 DL Workbench 在 OpenVINO 2022.3
> 被弃用（只做严重缺陷修复），2023-08-28
> 项目仓库被归档为只读；官方的停止维护声明里还说明它存在已知的安全问题。命令行替代方案：`ovc`（见
> [ovc 与 convert\_model](0940_Tools_OV_OVC.md)）、`benchmark_app`（见
> [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)）、NNCF（见
> [NNCF](0451_Tools_OV_NNCF.md)）。本文只保留它的功能介绍，作为历史参考。

  - 基于web的图形界面
  - Download Intel OpenVINO model zoo（Open Model Zoo 已不再维护，现在用
    HuggingFace 上的 `OpenVINO/` 模型库）
  - Model Optimizer
  - INT8 model
  - Accuracy Checker
  - Visualize Model
  - Compare Performance
  - Remote Machine

![image](media/16f0d84c7cfc526bb8a6a604a3f6cdd6980e494f.png)

图中：该图为原文档附带的 Workbench 界面截图，对应上面的功能列表。

## 工作流

``` mermaid
flowchart LR
    A[选择模型 Model Zoo 或自带] --> B[Model Optimizer 转成 IR]
    B --> C[选数据集与设备]
    C --> D[性能测试 延迟和吞吐]
    D --> E[Accuracy Checker 精度]
    E --> F[INT8 量化]
    F --> G[对比 FP32 与 INT8]
```

图中：

  - 从左到右是 Workbench 引导的典型流程：先得到可用的 IR 模型，再测性能、测精度，再量化，最后把不同版本的结果放在一起比较
  - Remote Machine：可以让测试在远程设备上执行，而界面在本地

## 功能对应

| 功能      | 对应的命令行工具                                                                           |
| ------- | ---------------------------------------------------------------------------------- |
| 模型转换    | `ovc` / `ov.convert_model()`（`mo` 已移除）                                             |
| 性能测试    | `benchmark_app`，见 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)                  |
| 精度检查    | 自己写验证脚本（Accuracy Checker 随开发工具包一起停止）                                               |
| INT8 量化 | NNCF（POT 已被替代，见 [POT](0177_Tools_OV_POT.md)、[INT8 模型](0182_Tools_OV_INT8Model.md)） |

表中：对比结论：Workbench 是这些命令行工具的图形化封装，适合入门和快速对比。

## Reference

  - [Deep Learning
    Workbench](https://docs.openvinotoolkit.org/latest/_docs_Workbench_DG_Introduction.html)
