-----

| Title     | ML Tasks TimeSeries Spatiotemporal LogMetricTrace      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:21:14Z`                                 |
| Updated @ | `2026-12-05T05:21:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1585) |

-----

# 日志 指标 追踪联合

可观测性有三大支柱：**指标（metrics，时序数值）**、**日志（logs，半结构化文本事件）**、**追踪（traces，请求在服务间的调用链）**。单独分析任何一种都会漏掉信息：**指标**告诉你"CPU
飙升"，**日志**告诉你"抛出了某个异常"，**追踪**告诉你"哪条调用链变慢了"。**多模态联合**（MM-AIOps）融合三者，用于**异常检测、故障定位（RCA）与故障分类**。场景见
[云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md)。

## 三类数据对比

| 数据 | 形态                 | 粒度     | 处理                                                         |
| -- | ------------------ | ------ | ---------------------------------------------------------- |
| 指标 | 规则采样的数值时序          | 实例/服务级 | 时序模型，见 [Toto](1491_ML_Tasks_TimeSeries_Foundation_Toto.md) |
| 日志 | 非结构化文本，不规则时间戳      | 事件级    | **日志解析**成模板（Drain 等），转为**模板计数序列**或序列嵌入                     |
| 追踪 | 有向调用图（span 树） + 时延 | 请求级    | 聚合为服务依赖图与**时延分布序列**                                        |

日志经**模板化**后可以转成**每时间桶内各模板的计数向量**，与指标对齐：

$$ c\_t\\in\\mathbb{N}^{K},\\ \\ c\_{t,k}=\#{\\text{窗口 }t\\text{ 内属于模板
}k\\text{ 的日志}};\\qquad z\_t=\\bigl\[,\\mathrm{Enc}*m(m\_t);\\
\\mathrm{Enc}*\\ell(c\_t);\\ \\mathrm{Enc}\_s(g\_t),\\bigr\] $$

其中：

  - $K$：日志模板数；$c\_t$：时间桶 $t$ 的模板计数向量；$m\_t$：该桶的指标向量；$g\_t$：该桶的调用图/追踪特征
  - $\\mathrm{Enc}*m,\\mathrm{Enc}*\\ell,\\mathrm{Enc}\_s$：三种模态的编码器；$z\_t$：融合表示，供下游检测/定位头使用
  - 融合方式包括拼接、注意力、图神经网络（把服务作为节点，各模态为节点特征）

## 联合建模方法

| 方法              | 思路                                                                                    |
| --------------- | ------------------------------------------------------------------------------------- |
| 模态内独立检测 + 投票/规则 | 简单，可解释，漏掉跨模态关联                                                                        |
| 统一表示 + 联合检测     | 编码器融合三模态，端到端训练                                                                        |
| 图方法             | 服务依赖图上传播，节点特征含指标/日志计数，见 [图异常检测 GDN](1514_ML_Tasks_TimeSeries_Anomaly_GDN.md)          |
| 根因定位            | 在调用图上结合异常得分与因果传播，见 [因果异常传播](1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation.md)    |
| LLM 辅助          | 用 LLM 读日志/告警，生成诊断说明，见 [LLM Agent 预测](1511_ML_Tasks_TimeSeries_Foundation_LLMAgent.md) |

## 实践

1.  **时间对齐**：三类数据的时钟与采样粒度不同，统一到相同时间桶，并留意时钟偏移。
2.  **日志解析质量**决定上限；模板漂移（版本升级产生新模板）需要在线更新。
3.  **标签稀缺**：故障标注少，更多使用无监督/半监督，见
    [半监督异常检测](1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised.md)、[告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。
4.  在线推理成本与延迟要求，见
    [边缘与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)；领域基础模型见
    [云运维基础模型](1506_ML_Tasks_TimeSeries_Foundation_AIOpsFM.md)。

## Reference

  - He et al., *Drain: An Online Log Parsing Approach with Fixed Depth
    Tree*, ICWS 2017
  - Du et al., *DeepLog: Anomaly Detection and Diagnosis from System
    Logs through Deep Learning*, CCS 2017
  - Zhang et al., *Multi-modal anomaly detection / AIOps on logs,
    metrics and traces* 相关综述请参考 Notaro et al., *A Survey of AIOps
    Methods for Failure Management*, ACM TIST, 2021
