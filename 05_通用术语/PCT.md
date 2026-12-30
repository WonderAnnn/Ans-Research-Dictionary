# PCT（多义缩写）

> 一句话：PCT 在不同语境下不是同一个概念；在你涉及的遥感、地质、无人机/点云和机器学习方向中，最常见的是 **Point Cloud Transformer**、**Principal Component Transform** 和 **Polarization Coherence Tomography**，必须结合上下文判断。

## 先看它出现在什么语境

| 语境 | 英文全称 | 通常含义 |
|---|---|---|
| 点云深度学习、3D 视觉 | Point Cloud Transformer | 基于 Transformer 和自注意力机制的点云神经网络架构 |
| 高光谱/多光谱遥感、地质遥感 | Principal Component Transform | 基于主成分分析的多波段正交变换和降维方法 |
| 雷达遥感、PolInSAR | Polarization Coherence Tomography | 利用极化干涉相干性重建垂直剖面的雷达成像技术 |
| 专利文献 | Patent Cooperation Treaty | 专利合作条约，是国际专利申请途径；不是研究方法 |

个别西班牙语摄影测量文献中，PCT 也可表示 **Puntos de Control en el Terreno**（地面控制点，相当于 GCP）；英文文献通常直接用 **GCP**，不要把它和上面的含义混淆。

## 1. Point Cloud Transformer（PCT）

- 2021 年发表于 *Computational Visual Media*（Guo 等，arXiv:2012.09688），是一种专门处理三维点云的 Transformer 网络。
- 点云通常是无序、不规则的点集合，不能直接套用规则网格上的图像卷积；Transformer 的自注意力可以建模点之间的长程依赖，并适合处理与点顺序无关的输入。
- 原始 PCT 使用最远点采样（FPS）和最近邻搜索来增强输入嵌入、提取局部邻域上下文，再通过注意力和前馈网络学习点特征并汇总为全局特征。
- 原始论文在点云**形状分类、部件分割和法向估计**三项任务上验证了 PCT 的效果，并报告了当时的 SOTA 结果；它是否仍是当前最佳，需要查最新榜单和比较协议，见 [SOTA](<../04_论文方法与写作/研究概念/SOTA.md>)。
- 通常用作点云分类、分割、特征提取或法向估计等任务的网络结构/对比模型。
- 与摄影测量、无人机的关系：MVS 深度图融合、LiDAR 或运动恢复结构得到的点云可以作为这类网络的输入；点云网络负责从点云中学习特征和做预测，不负责生成点云。摄影测量软件里的传统点云处理也不依赖 PCT。
- PCT 是 2021 年那项工作的具体名称，不是“所有用于点云的 Transformer”的统称；其他点云 Transformer 可能使用别的模型名称。

## 2. Principal Component Transform（PCT）

- 遥感中的**主成分变换**。把每个像元在若干波段上的取值看成一个向量，利用波段间协方差矩阵（或相关矩阵）的特征向量，把原来相关的波段线性变换为一组互不相关的主成分。
- 第一主成分解释的方差最大，后面的主成分依次解释剩余方差；通常前几个主成分就能保留大部分数据变化。
- **和 PCA 的关系**：PCA 是统计方法；PCT 是把它用于多波段影像时对波段做的正交旋转/变换的名称，一些文献中会混用。部分资料也把它和 Karhunen–Loève 变换（KLT）联系起来。
- 常见用途：去除波段间相关性、降维、数据压缩、彩色合成/可视化、特征提取，以及分类、聚类或地质遥感信息提取前的预处理；例如辅助突出岩性、蚀变等光谱差异，但它本身不等于矿物识别。
- 注意：PCT 是线性的，且依赖当前影像的统计特性，结果会随场景变化；“方差大”也不等于“对某个分类任务最重要”，不能保证低阶主成分一定包含全部有用信息。
- 写作时应说明用了哪些波段、是否标准化、使用协方差还是相关矩阵、保留几个主成分以及各自的方差贡献率。

补充：PCT 有时也写作 *Principal Components Transformation*，但看到 PCT 时要先确认它是否指这里的遥感变换。

## 3. Polarization Coherence Tomography（PCT）

- 雷达遥感中的**极化相干层析**，由 Shane R. Cloude 提出，2006 年发表于 *Radio Science*。
- 它利用干涉相干性随极化方式的变化，重构可穿透体散射中的垂直剖面函数，因此可以用于树冠等植被垂直结构的研究。
- 它主要出现在 PolInSAR、极化干涉、森林/植被垂直结构等雷达遥感文献中；与光学影像的主成分变换、点云 Transformer 都没有关系。

## 怎么判断你看到的 PCT 是哪一个

- 周围出现 point cloud、attention、Transformer、shape classification、part segmentation、normal estimation → **Point Cloud Transformer**。
- 周围出现 hyperspectral/multispectral、covariance、eigenvectors、principal components、decorrelation、compression、PC1/PC2 → **Principal Component Transform**。
- 周围出现 PolInSAR、interferometric coherence、polarization、vertical profile、forest/vegetation canopy → **Polarization Coherence Tomography**。
- 出现在“PCT 专利、PCT 申请、PCT 途径”中 → **Patent Cooperation Treaty**。
- 如果仍不确定，保留原句或截图；不要只凭三个字母就给全文定意。

## 如何避免混淆

- **把缩写和全称、语境绑定**：不要单独记“PCT = 某个意思”，而要记“领域 + 英文全称 + 用途”。
- **首次出现写全称**：中文写作可用“中文全称（英文全称，缩写）”，例如“主成分变换（principal component transform, PCT）”；摘要、正文、图题和表题是否要分别定义缩写，按目标期刊要求处理，原则是让每处都能独立读懂。
- **同一篇论文中，一个缩写尽量只绑定一个概念**。如果确实要同时讨论多个含义，避免用裸 PCT 指代其中任何一个，改用描述性名称：
  - 点云 Transformer（Point Cloud Transformer）
  - 主成分变换（principal component transform）
  - 极化相干层析（polarization coherence tomography）

  如果为了排版必须设临时记号，可以在文中明确定义（例如用下标区分），但它们不是国际通用缩写，不能省掉定义。
- **标题、页标题、图题和表题少用裸缩写**：例如“PCT 在遥感中的应用”不如写成“点云 Transformer 在遥感点云中的应用”或“主成分变换在高光谱遥感中的应用”清楚。
- **缩写表里写清本稿含义**：同一缩写出现多个含义时，分行列出或加备注“本稿指……”，不要只列一个 PCT 了事。
- **提到别人的工作时保留语境**：写“Guo 等的点云 Transformer（Point Cloud Transformer, PCT）”，不要因为两篇论文都写 PCT，就暗示它们说的是同一类方法。
- **检索时不要只搜 PCT**：加上带引号的全称和领域词，例如 `"Point Cloud Transformer"`、`"principal component transform" remote sensing`、`"polarization coherence tomography" PolInSAR`；只搜三字母缩写会混入大量无关结果。
- **代码、文件和笔记用全称命名**：例如 `pointcloud_transformer`、`principal_component_transform`，少用含义不明的 `pct.py`、`pct_model`；如果必须缩写，要在 README 或注释里写清楚。
- **自查**：如果一段话单独拿出来，读者无法只凭上下文判断这个 PCT 指哪一个，就应该改成全称或加领域限定。三种含义本身也要分清：一个是**深度学习网络架构**，一个是**多波段图像变换**，一个是**雷达遥感成像/反演技术**。

## 相关

- [高光谱遥感](<../01_领域术语/遥感/高光谱遥感.md>)
- [栅格数据](<../01_领域术语/遥感/栅格数据.md>)
- [CNN](<../02_机器学习与深度学习/CNN.md>)
- [Transformer](<../02_机器学习与深度学习/Transformer.md>)
- [注意力机制](<../02_机器学习与深度学习/注意力机制.md>)
- [SOTA](<../04_论文方法与写作/研究概念/SOTA.md>)

## 参考

- [PCT: Point Cloud Transformer（Guo 等，2021）](<https://arxiv.org/abs/2012.09688>)
- [Real-time Hyperspectral Data Compression Using Principal Components Transformation（NASA AVIRIS workshop）](<https://aviris.jpl.nasa.gov/proceedings/workshops/00_docs/subramanian_web.pdf>)
- [Polarization coherence tomography（Cloude，2006）](<https://doi.org/10.1029/2005RS003436>)

## 记录

- 首次提问：2026-12-29
- 最近更新：2026-12-30
