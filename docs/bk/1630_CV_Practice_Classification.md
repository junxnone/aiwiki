-----

| Title     | CV Practice Classification                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:09:21Z`                                 |
| Updated @ | `2026-12-07T14:09:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1630) |

-----

# 入门项目：手写数字与猫狗分类

用两个小项目走通“数据 → 模型 → 训练 → 评估 → 误差分析”的完整闭环：MNIST
手写数字（最小可跑通）和猫狗分类（引入迁移学习与数据增强）。

## 项目一：MNIST 手写数字

  - 数据：28×28 灰度图，6 万训练 / 1 万测试，10 类。
  - 模型：先用一个小 CNN，结构参考
    [LeNet](0024_ML_Tasks_Image_Classification_LeNet.md)：2 个卷积 +
    池化，再接全连接。
  - 目标：测试准确率 \> 99%。

<!-- end list -->

``` python
import torch, torch.nn as nn
net = nn.Sequential(
    nn.Conv2d(1, 16, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
    nn.Conv2d(16, 32, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
    nn.Flatten(), nn.Linear(32 * 7 * 7, 10))
```

要观察：损失曲线是否下降、训练集与测试集准确率差距（过拟合信号）、混淆矩阵里最容易混淆的数字（如 4 与 9）。

## 项目二：猫狗分类

  - 数据：Kaggle Dogs vs Cats 或自己爬取的小数据集（每类几千张）。
  - 模型：加载 ImageNet 预训练的
    [ResNet](0051_ML_Tasks_Image_Classification_ResNet.md) 或
    [MobileNet](0045_ML_Tasks_Image_Classification_MobileNet.md)，替换最后的分类层为
    2 类。
  - 训练分两步：先冻结主干只训分类头，再解冻整网用小学习率微调。
  - 数据增强：随机裁剪、水平翻转、色彩抖动，见
    [AutoAugment](0256_ML_PreP_DataAug_AutoAugment.md)。

## 评估与误差分析

| 现象      | 可能原因        | 处理          |
| ------- | ----------- | ----------- |
| 训练高、测试低 | 过拟合         | 加数据增强、正则、早停 |
| 两者都低    | 欠拟合 / 学习率不当 | 加大模型、调学习率   |
| 某类特别差   | 类别不均衡或标注噪声  | 重采样、检查标注    |

表中每行是一种常见现象及对应处理，建议每次只改一个变量，对比实验。

## 完成标准

  - 能解释每一步的输入输出形状。
  - 能用验证集选超参，而不是测试集。
  - 输出一张错分样本图，并写出 3 条可能原因。

## Reference

  - [MNIST](http://yann.lecun.com/exdb/mnist/)
  - [PyTorch Transfer Learning
    Tutorial](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html)
