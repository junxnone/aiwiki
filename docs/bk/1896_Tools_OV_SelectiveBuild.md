-----

| Title     | Tools OV SelectiveBuild                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:56Z`                                 |
| Updated @ | `2026-12-09T10:46:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1896) |

-----

# 条件编译裁剪

条件编译（Conditional Compilation / Selective
Build）通过跟踪某个具体模型实际用到的算子和内核，编译出只包含这些代码的
OpenVINO 运行时，显著缩减二进制体积。

## 流程

``` mermaid
flowchart LR
    A[带统计的构建] --> B[运行目标模型 收集使用统计]
    B --> C[按统计生成裁剪构建]
    C --> D[最小体积运行时]
```

图说明：先构建一个能记录使用情况的版本，运行真实模型，再用记录结果重新编译，没用到的代码被剔除。

## 步骤

1.  使用 `-DSELECTIVE_BUILD=COLLECT` 构建，运行需要支持的所有模型，生成统计文件。
2.  用 `-DSELECTIVE_BUILD=ON -DSELECTIVE_BUILD_STAT=<统计文件>` 重新构建。
3.  在目标环境验证，只能运行统计过的模型。

选项名称随版本可能调整，以仓库文档为准，基础构建见 [从源码编译](1848_Tools_OV_Build.md)。

## 取舍

| 项  | 说明                  |
| -- | ------------------- |
| 优点 | 体积显著下降，适合嵌入式        |
| 缺点 | 只能运行统计过的模型；换模型要重新构建 |

## 相关

  - 分发时的其他缩减手段见 [本地分发与最小体积](1895_Tools_OV_MinFootprint.md)。

## Reference

  - [Conditional
    Compilation](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/conditional_compilation.md)
