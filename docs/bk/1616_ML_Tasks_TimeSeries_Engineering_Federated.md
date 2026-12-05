-----

| Title     | ML Tasks TimeSeries Engineering Federated              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:32:47Z`                                 |
| Updated @ | `2026-12-05T05:32:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1616) |

-----

# 联邦学习与时序

许多时序数据**分散在不同机构或设备**：各医院的监护数据、各家庭的智能电表、各工厂的设备日志、各手机的传感器。由于**隐私、合规或带宽**限制，**无法集中**到一处训练。**联邦学习（Federated
Learning，FL）**让数据**留在本地**，只**交换模型更新**（梯度/参数），由服务器聚合出全局模型。时序场景下的联邦学习要面对**非独立同分布（non-IID）**与**时间依赖**等特殊问题。

## FedAvg

经典的 **FedAvg**：每轮选部分客户端，各自本地训练若干步，服务器按数据量加权平均：

$$ w^{t+1}=\\sum\_{k\\in S\_t}\\frac{n\_k}{n},w\_k^{t+1},\\qquad
w\_k^{t+1}=w^{t}-\\eta\\sum\_{e=1}^{E}\\nabla\\mathcal{L}\_k\\bigl(w\_k^{(e)};\\
\\mathcal{B}\\bigr) $$

其中：

  - $S\_t$：第 $t$ 轮参与的客户端集合；$n\_k$：客户端 $k$ 的样本数；$n=\\sum\_{k\\in
    S\_t}n\_k$
  - $w^t$：全局模型；$w\_k^{t+1}$：客户端 $k$ 本地训练 $E$ 个 epoch 后的参数；$\\eta$：学习率
  - 聚合是**数据量加权平均**；通信成本由**轮数**而非数据量决定

## 时序联邦的挑战

| 挑战           | 说明                            | 对策                                                                                    |
| ------------ | ----------------------------- | ------------------------------------------------------------------------------------- |
| **非 IID**    | 各客户端的序列分布差异大（不同家庭用电模式、不同医院人群） | 个性化联邦（本地微调、聚类联邦、FedProx 正则）                                                           |
| 时间依赖与漂移      | 客户端数据随时间变化；全局模型落后             | 持续联邦学习，见 [持续预训练与遗忘](1499_ML_Tasks_TimeSeries_Foundation_ContinualPretrain.md)         |
| 数据量不均与冷启动    | 有的客户端数据极少                     | 加权聚合、元学习，见 [元学习与模型选择](1435_ML_Tasks_TimeSeries_ML_MetaLearning.md)                    |
| 系统异构         | 设备算力与在线时间不同                   | 异步联邦、部分参与                                                                             |
| 通信开销         | 模型参数反复传输                      | 小模型、压缩/稀疏化更新，见 [FITS](1456_ML_Tasks_TimeSeries_Deep_FITS.md) 等轻量模型                    |
| **隐私并非自动获得** | 梯度可能泄露训练数据（梯度反演、成员推断）         | **安全聚合** + **差分隐私**，见 [差分隐私与时序](1617_ML_Tasks_TimeSeries_Engineering_DPTimeSeries.md) |

## 个性化：FedProx 的近端项

用近端项限制本地模型不要偏离全局太远，缓解异质性：

$$ \\min\_{w}\\
\\mathcal{L}\_k(w)+\\frac{\\mu}{2},\\bigl|w-w^{t}\\bigr|^{2} $$

其中：

  - $\\mathcal{L}\_k$：客户端 $k$ 的本地损失；$w^t$：当前全局参数；$\\mu\\ge0$：近端系数
  - $\\mu$ 越大，本地更新越保守，更接近全局，**对高度非 IID** 的数据更稳定；$\\mu=0$ 退化为 FedAvg

## 典型应用

| 场景       | 说明                                                                                 |
| -------- | ---------------------------------------------------------------------------------- |
| 智能电表负荷预测 | 数据留在家庭/电力公司，联合学习用电模式，见 [能源负荷](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)         |
| 医疗信号     | 医院之间联合训练 ECG/EEG 模型，见 [医疗信号基础模型](1504_ML_Tasks_TimeSeries_Foundation_MedicalFM.md) |
| 工业设备     | 多工厂共享故障诊断模型，见 [故障诊断与分类](1590_ML_Tasks_TimeSeries_Maintenance_FaultDiagnosis.md)    |
| 移动设备     | 手机传感器的活动识别                                                                         |

## 评估与注意

1.  **评估要按客户端划分**，并报告**每个客户端的指标分布**（均值与最差），而不仅是总体平均。
2.  **与集中式、本地式基线对比**：联邦应优于"每个客户端单独训练"，并接近"集中训练"的上界；否则联邦的复杂度不值得。
3.  **隐私攻击评估**：成员推断/梯度反演，见
    [数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_Compliance.md)。
4.  通信轮数、字节数也要计入成本，见
    [成本与能耗核算](1615_ML_Tasks_TimeSeries_Engineering_CostEnergy.md)。

## Reference

  - McMahan et al., *Communication-Efficient Learning of Deep Networks
    from Decentralized Data (FedAvg)*, AISTATS 2017
  - Li et al., *Federated Optimization in Heterogeneous Networks
    (FedProx)*, MLSys 2020
  - Kairouz et al., *Advances and Open Problems in Federated Learning*,
    Foundations and Trends in Machine Learning, 2021
  - Zhu, Liu & Han, *Deep Leakage from Gradients*, NeurIPS 2019
