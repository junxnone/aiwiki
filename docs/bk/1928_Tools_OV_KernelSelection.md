-----

| Title     | Tools OV KernelSelection                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:17Z`                                 |
| Updated @ | `2026-12-09T10:54:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1928) |

-----

# 内核选择问题

同一个算子在设备上可能有多种实现（内核）。运行时按精度、形状、布局、指令集选择其一；选到较慢的实现时，性能就低于预期。

## 如何看选择了什么

`benchmark_app -pc` 或 `get_profiling_info` 的输出里，每层有执行类型（exec type），例如
CPU 上形如 `jit_avx512_FP32`、`brgemm_avx512_amx_BF16`，名字里含有指令集与精度，见
[性能分析工具](0580_Tools_OV_Profiling.md)。

``` python
for info in req.get_profiling_info():
    print(info.node_name, info.exec_type, info.real_time)
```

## 常见现象

| 现象                 | 可能原因                     | 处理                                   |
| ------------------ | ------------------------ | ------------------------------------ |
| 本应走 AMX 却是 AVX-512 | 精度不是 BF16 或 INT8；CPU 不支持 | 检查精度提示与 CPU 型号                       |
| 出现 `ref` 实现        | 没有优化内核可用，回退到参考实现         | 改变精度、布局或形状，或升级版本                     |
| 许多独立的 Reorder 层    | 布局在层间不一致                 | 见 [布局重排](0565_Tools_OV_MO_Layout.md) |
| 融合未发生              | 子图模式不匹配                  | 见 [算子融合](0563_Tools_OV_MO_Fusion.md) |

表说明：带 `ref` 的执行类型通常意味着性能问题。

## 排查

1.  找最耗时的几层，看执行类型。
2.  对照设备能力（指令集、精度），见 [CPU Impl](0534_Tools_OV_OPs_CPUImpl.md) 与 [GPU
    Impl](0531_Tools_OV_OPs_GPUImpl.md)。
3.  尝试不同精度或形状，观察选择是否变化。
4.  仍不理想时，向 OpenVINO 提 issue，附上运行时 IR 与性能数据。

## Reference

  - [Optimize
    Inference](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference.html)
