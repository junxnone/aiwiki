-----

| Title     | ML Tasks TimeSeries Engineering Adversarial            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:32:58Z`                                 |
| Updated @ | `2026-12-05T05:32:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1618) |

-----

# 对抗攻击与鲁棒预测

**对抗攻击**是对输入加入**精心设计的微小扰动**，使模型输出显著错误。预测模型被部署到**能源调度、金融、医疗、工业控制**等关键场景后，鲁棒性就不再只是学术问题：传感器可能被篡改，数据流可能被投毒，市场价格可能被操纵。时序对抗的特点是：**扰动要保持合理的时间结构**（平滑、物理可行），攻击面包括**输入、训练数据（投毒）与模型**。

## 攻击类型

| 类型                  | 阶段 | 说明                                                                     |
| ------------------- | -- | ---------------------------------------------------------------------- |
| **逃避攻击（evasion）**   | 推理 | 对输入窗口加扰动，使预测偏离                                                         |
| **投毒攻击（poisoning）** | 训练 | 污染训练数据，使模型学到错误关系或留后门                                                   |
| 后门攻击                | 训练 | 带触发模式的样本被映射到攻击者指定输出                                                    |
| 模型窃取/成员推断           | 推理 | 隐私/知识产权，见 [联邦学习与时序](1616_ML_Tasks_TimeSeries_Engineering_Federated.md) |

## 逃避攻击：FGSM 与 PGD

在 $\\ell\_p$ 球内最大化损失；**FGSM** 单步，**PGD** 多步迭代：

$$
x^{\\text{adv}}=x+\\epsilon\\cdot\\mathrm{sign}\\bigl(\\nabla\_x\\mathcal{L}(f(x),y)\\bigr),\\qquad
x^{(k+1)}=\\Pi\_{|x'-x|\_\\infty\\le\\epsilon}\\Bigl(x^{(k)}+\\alpha\\cdot\\mathrm{sign}\\bigl(\\nabla\_x\\mathcal{L}(f(x^{(k)}),y)\\bigr)\\Bigr)
$$

其中：

  - $\\epsilon$：扰动上限（$\\ell\_\\infty$ 约束）；$\\alpha$：PGD
    单步步长；$\\Pi$：投影回约束球
  - 对预测任务，损失 $\\mathcal{L}$ 通常为
    MSE，**目标是让预测尽可能错**（无目标）或**朝指定方向偏移**（有目标，如让负荷预测低
    10%）
  - 时序里要**保持合理性**：对扰动加平滑/频带限制或物理约束（如功率非负、变化率有限），否则容易被检测

## 防御

| 方法       | 做法                                                                                                                   | 备注               |
| -------- | -------------------------------------------------------------------------------------------------------------------- | ---------------- |
| **对抗训练** | 训练时用 PGD 样本替换/混入干净样本：$\\min\_\\theta\\mathbb{E}\\max\_{|\\delta|\\le\\epsilon}\\mathcal{L}(f\_\\theta(x+\\delta),y)$ | 最有效，代价是精度下降与训练变慢 |
| 输入预处理/平滑 | 去噪、滤波、随机平滑                                                                                                           | 易被自适应攻击绕过        |
| **随机平滑** | 对输入加高斯噪声多次预测，聚合；可给出**可证明鲁棒半径**                                                                                       | 认证防御             |
| 异常检测拦截   | 检测输入是否异常，见 [异常检测总览](0609_ML_Tasks_TimeSeries_Anomaly.md)                                                             | 配合使用             |
| 模型简化与归一化 | 如 [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) 的实例归一化对水平偏移有一定鲁棒性                                                  | 不是对抗防御           |
| 集成       | 多模型投票，见 [深度集成](1441_ML_Tasks_TimeSeries_Deep_DeepEnsemble.md)                                                        | 提高攻击成本           |

## 评估鲁棒性

1.  **报告鲁棒误差**：在攻击强度 $\\epsilon$ 下的 MAE/MASE，与干净误差比：

$$
\\text{鲁棒性比}=\\frac{\\mathrm{Err}(x^{\\text{adv}})}{\\mathrm{Err}(x)},\\qquad
\\text{同时给出 }\\epsilon\\ \\text{的物理含义（如占信号标准差的百分比）} $$

其中：

  - $\\mathrm{Err}(\\cdot)$：在干净/对抗输入下的预测误差；比值越接近 1，越鲁棒
  - $\\epsilon$ 要用**业务可理解的尺度**表达（如 ±2% 的读数偏差），否则数字没有意义

<!-- end list -->

2.  **自适应攻击**：防御评估必须针对防御本身设计攻击，否则会**高估**鲁棒性。
3.  也要测**非对抗的扰动**（噪声、缺失、漂移），见
    [鲁棒性评估](1401_ML_Tasks_TimeSeries_Eval_Robustness.md)。
4.  安全相关的数据合规与审计见
    [数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_Compliance.md)。

## 实践

  - 关键场景先做**威胁建模**：谁能改输入？能改多少？改后是否会被业务规则拦截？
  - **鲁棒性与精度的折中**：对抗训练常降低干净精度，要按风险取舍。

## Reference

  - Goodfellow, Shlens & Szegedy, *Explaining and Harnessing Adversarial
    Examples*, ICLR 2015
  - Madry et al., *Towards Deep Learning Models Resistant to Adversarial
    Attacks*, ICLR 2018
  - Fawaz et al., *Adversarial Attacks on Deep Neural Networks for Time
    Series Classification*, IJCNN 2019
  - Cohen, Rosenfeld & Kolter, *Certified Adversarial Robustness via
    Randomized Smoothing*, ICML 2019
