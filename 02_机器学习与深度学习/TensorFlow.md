# TensorFlow

> 一句话：Google 开源的深度学习与数值计算框架，用张量表示数据、用计算图和自动微分训练模型；它是工具，不是模型，也不是一个学科。

## 是什么

- 2015 年开源，主要由 Google Brain 等团队开发，采用 Apache 2.0 许可证。
- **Tensor（张量）** 是多维数组；TensorFlow 提供张量运算、自动微分、优化器和神经网络组件。
- TensorFlow 2.x 默认使用即时执行（eager execution）；`tf.keras` 提供高层模型接口，`tf.data` 负责数据管道，`tf.function` 负责图优化，TensorBoard 用于可视化。
- 训练好的模型可保存为 SavedModel，并通过 TensorFlow Serving、TensorFlow Lite、TensorFlow.js 等部署到服务器、移动端或浏览器。
- 它不负责替你决定问题、模型或评价指标；网络结构、损失函数、数据划分和训练方案仍要研究者设计。

## 为什么和机器学习有关

- 机器学习中的神经网络需要大量矩阵/张量运算、反向传播和梯度计算；TensorFlow 把这些底层计算、自动求导和 GPU/TPU 加速做成可调用的接口。
- 你可以用 `tf.keras` 搭建 CNN、Transformer 等模型，定义损失函数和优化器，然后训练和部署。
- 张量是多维数组：一批 RGB 图像可表示为 `[N, H, W, 3]`，一批特征图可表示为 `[N, H', W', C]`。
- 与 PyTorch 一样，TensorFlow 是深度学习框架，不是某种算法本身；选择哪个框架主要取决于现有代码、部署需求和个人习惯。

## 为什么和你的研究方向有关

- 摄影测量/MVS、遥感和无人机图像处理中的深度学习任务，如深度估计、语义分割、变化检测、目标识别、点云分类，常用 TensorFlow 或 PyTorch 实现。
- MVSNet 的官方开源实现使用 TensorFlow，因此在其原始代码、依赖和环境配置中会看到 `tf.` 接口；社区也有 PyTorch 重实现。
- 传统摄影测量软件（如 Agisoft Metashape）主要走 SfM/MVS 的几何流程，不依赖 TensorFlow；只有接入深度学习模块时才会涉及它。
- 遥感影像、特征图、代价体等都可以看成张量；`H×W×C` 的图像/特征图输入 CNN 后，框架在内部执行卷积、池化和反向传播。

## 容易混淆

- TensorFlow 不是“张量流”这种具体算法，也不是数据集或模型；它是一种软件框架。
- TensorFlow 与 TensorBoard 不同：前者负责建模和训练，后者是可视化工具。
- 装了 TensorFlow 不等于模型会自己学习；数据、模型、损失和训练过程缺一不可。
- TensorFlow 与 PyTorch 是竞争性的主流深度学习框架，两者都能实现 MVSNet 这类网络，没有哪一种在数学上更高级。

## 相关

- [CNN](<CNN.md>)
- [MVSNet](<../01_领域术语/无人机与摄影测量/MVSNet.md>)
- [向量/矢量](<../05_通用术语/向量.md>)

## 记录

- 首次提问：2026-12-29
- 最近更新：2026-12-29
