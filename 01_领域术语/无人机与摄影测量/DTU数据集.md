# DTU 数据集

> 一句话：丹麦技术大学发布的室内多视图立体基准数据集，广泛用于训练和评测深度 MVS 模型。

## 关键点

- 全名 Large-Scale Data for Multiple-View Stereopsis（Aanæs 等，IJCV 2016）。
- 室内受控光照，固定相机轨迹；多数 scan 为 49 个视角、7 种光照，图像分辨率 1600×1200。
- 真值由结构光扫描仪获取的密集点云提供。
- 常用划分：128 个 scan，79 个训练、18 个验证、22 个评测；训练样本约 27,097 个。
- 常用评测指标：Accuracy、Completeness、Overall，单位为 mm，越小越好。
- 局限：室内小物体，与野外岩体、边坡存在域差异；泛化能力常在 Tanks and Temples、ETH3D 等数据集上进一步检验。

## 相关

- [MVSNet](<MVSNet.md>)

## 记录

- 首次提问：2026-12-18
- 最近更新：2026-12-18
