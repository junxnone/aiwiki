-----

| Title     | ML Tasks TimeSeries Anomaly StreamingRRCFHTM           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:04:03Z`                                 |
| Updated @ | `2026-12-05T05:04:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1525) |

-----

# 流式异常检测 RRCF 与 HTM

**流式异常检测**要求：数据**逐点到达**、**内存与时间有界**、**无法回看全部历史**、模型要**在线更新**以适应漂移。典型场景是实时指标监控。**RRCF（Robust
Random Cut Forest）**与 **HTM（Hierarchical Temporal
Memory）**是两类经典的流式方法：前者基于**随机切分树**的数据结构，后者基于**稀疏分布式表示的序列记忆**，都能单遍处理并在线学习。

## RRCF

RRCF
是对孤立森林的流式改造：维护一组**随机切分树**，支持**增量插入与删除**点（滑动窗口）。异常程度用\*\*CoDisp（共同位移）\*\*度量——把某点从树中删去，会使其他点的"深度/位移"变化多大：

$$ \\mathrm{CoDisp}(x,\\mathcal{T})=\\max\_{C\\ni x}\\
\\frac{|C'|}{|C|}\\quad(\\text{C 为含 }x\\text{ 的子树，}C'\\text{ 为其兄弟子树}) $$

其中：

  - $\\mathcal{T}$：随机切分树；$C$：包含点 $x$ 的任一子树；$C'$：与之相邻的兄弟子树
  - $|C'|/|C|$：删除 $C$ 内的点会使兄弟子树整体上移的比例；越大说明该点越"孤立"、越可能异常
  - 对时序，通常先做\*\*滑动窗口（shingling）\*\*把相邻点拼成向量，再送入树；对森林取平均

## HTM

HTM
受新皮层启发：输入先经**编码器**转成**稀疏二进制向量**，**空间池化器**得到稳定的稀疏表示，**时序记忆**学习**序列转移**并给出下一步预测；异常得分为预测列与实际激活列的不重合程度：

$$ s\_t=1-\\frac{|\\ \\Pi\_{t-1}\\cap A\_t\\ |}{|A\_t|} $$

其中：

  - $A\_t$：时刻 $t$ 实际激活的列集合；$\\Pi\_{t-1}$：上一时刻对 $t$ 的预测列集合
  - $s\_t\\in\[0,1\]$：预测失败的比例；越接近 1 越意外
  - 通常再用**异常似然**对分数的历史分布做统计检验，减少噪声误报

## 对比

| 方法           | 数据结构        | 更新方式      | 特点                                                                            |
| ------------ | ----------- | --------- | ----------------------------------------------------------------------------- |
| RRCF         | 随机切分树森林     | 滑动窗口插入/删除 | 无需训练，轻量，适合多维                                                                  |
| HTM          | 稀疏表示 + 序列记忆 | 在线学习      | 能适应概念漂移，参数多、较复杂                                                               |
| 在线 KDE / 控制图 | 统计量         | 递推        | 极简，见 [控制图](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)                  |
| 在线深度模型       | 神经网络增量更新    | 小批量更新     | 需要防止遗忘，见 [持续预训练与遗忘](1499_ML_Tasks_TimeSeries_Foundation_ContinualPretrain.md) |

## 评测与实践

  - 经典流式基准是 **NAB（Numenta Anomaly
    Benchmark）**，其评分函数奖励**早期检测**并惩罚误报；与离线指标不同，见
    [TSB-AD](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)。
  - 部署要点：有界内存、延迟、阈值自适应，见
    [边缘与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)。
  - 与漂移检测配合，见 [漂移检测 ADWIN
    DDM](1518_ML_Tasks_TimeSeries_Anomaly_DriftDetection.md)。

## Reference

  - Guha et al., *Robust Random Cut Forest Based Anomaly Detection on
    Streams*, ICML 2016
  - Ahmad, Lavin, Purdy & Agha, *Unsupervised real-time anomaly
    detection for streaming data*, Neurocomputing, 2017
  - Lavin & Ahmad, *Evaluating Real-time Anomaly Detection Algorithms –
    the Numenta Anomaly Benchmark*, ICMLA 2015
