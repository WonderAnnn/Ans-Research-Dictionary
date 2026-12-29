# MVSNet

> 一句话：把多视图立体匹配深度网络化的经典 MVS 方法；输入多张校准影像，输出逐视角密集深度图。

## 关键点

- 2018 年 ECCV（Yao 等）；全称 Multi-View Stereo Network；是一种网络模型，不是软件产品。
- 输入多张影像及已知相机内参、外参，以一张为参考图、其余为源图。
- 流程：共享 2D CNN 提特征 → 在深度假设下做可微单应变换构建代价体 → 3D CNN 正则化 → soft argmin 回归深度 → 融合成点云。
- 官方开源实现基于 TensorFlow；社区也有 PyTorch 等重实现。
- 局限：需要相机位姿和合理深度范围；代价体显存开销大；泛化受训练数据影响。
- 相关：SfM 负责求相机位姿，MVS 负责稠密匹配；Agisoft Metashape 使用的是传统 MVS。

## 相关

- [DTU 数据集](<DTU数据集.md>)
- [Agisoft Metashape](<Metashape.md>)
- [TensorFlow](<../../02_机器学习与深度学习/TensorFlow.md>)

## 记录

- 首次提问：2026-12-18
- 最近更新：2026-12-29
