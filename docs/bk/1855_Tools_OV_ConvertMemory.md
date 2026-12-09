-----

| Title     | Tools OV ConvertMemory                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:23Z`                                 |
| Updated @ | `2026-12-09T10:43:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1855) |

-----

# 大模型转换的内存问题

转换数十亿参数的大模型时，常见现象是内存被占满或进程被杀。原因是转换过程中原框架权重、`ov.Model` 权重、序列化缓冲可能同时存在。

## 内存从哪来

| 阶段             | 占用                      |
| -------------- | ----------------------- |
| 加载原模型          | 权重一份（FP32 时是参数量的 4 倍字节） |
| 转换为 `ov.Model` | 可能与原权重共享，也可能复制一份        |
| 压缩权重           | 压缩过程产生临时缓冲              |
| 保存 IR          | 序列化写入 `.bin`            |

表中是各阶段的主要开销，峰值通常出现在压缩阶段。

## 缓解办法

  - 以半精度加载原模型（`torch_dtype=torch.float16` 或 `bfloat16`），峰值大约减半。
  - 用 Optimum Intel 的命令行导出并直接压缩权重，见 [Optimum Intel
    导出](1872_Tools_OV_OptimumExport.md)。
  - 转换完成后释放原模型引用并 `gc.collect()`，再做后续压缩。
  - 增加交换空间或在内存更大的机器上转换；WSL2 需调大 `.wslconfig` 里的 `memory`，见 [WSL2
    使用](1847_Tools_OV_WSL2.md)。
  - 分步做：先导出 FP16 的 IR，再单独用 [NNCF 权重压缩](0560_Tools_OV_NNCF_WC.md) 压成 INT4
    / INT8。

## 判断是否真的内存不足

观察进程峰值内存，而不是看最终文件大小；被 OOM Killer 终止时系统日志里会有记录。

## Reference

  - [NNCF Weight
    Compression](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/weight-compression.html)
