-----

| Title     | Tools OV ISADispatch                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:26Z`                                 |
| Updated @ | `2026-12-09T10:54:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1933) |

-----

# 指令集分发

x86 CPU 有多代向量指令集：SSE4.1、AVX2、AVX-512、AMX 等。CPU
插件在运行时检测硬件能力，选择最合适的内核，同一个二进制可以在不同代
CPU 上运行。

## 机制

``` mermaid
flowchart TD
    A[启动] --> B[检测 CPUID]
    B --> C{支持 AMX?}
    C -->|是| D[AMX 内核]
    C -->|否| E{支持 AVX-512?}
    E -->|是| F[AVX-512 内核]
    E -->|否| G[AVX2 内核]
```

图说明：内核按指令集从新到旧依次尝试，选择第一个可用者。

## 实现基础

  - oneDNN 与 OpenVINO 的 JIT 生成器（Xbyak）按检测到的指令集即时生成机器码，见 [oneDNN
    Post-ops](0577_Tools_OV_OneDNN_PostOps.md)。
  - 内核名称中带有指令集后缀，如 `avx512`、`amx`，可在性能分析里看到，见
    [内核选择问题](1928_Tools_OV_KernelSelection.md)。
  - 融合的子图由 Snippets JIT 编译器生成，见
    [Snippets](0576_Tools_OV_OPs_CPUImpl_Snippets.md)。

## 限制指令集

调试或复现问题时，可通过环境变量限制 oneDNN 使用的最高指令集（如 `ONEDNN_MAX_CPU_ISA`），取值与行为以 oneDNN
文档为准。

``` bash
ONEDNN_MAX_CPU_ISA=AVX2 python infer.py
```

其中：把最高指令集限制为 AVX2，可以用来验证精度或性能问题是否与某个指令集相关。

## 影响

  - 新指令集通常带来更高吞吐，尤其是 INT8 与 BF16，见 [AMX 与
    BF16](1934_Tools_OV_AMXBF16.md)。
  - 虚拟机可能屏蔽部分指令集，导致低于预期。

## Reference

  - [oneDNN CPU ISA
    Hints](https://oneapi-src.github.io/oneDNN/dev_guide_cpu_isa_hints.html)
