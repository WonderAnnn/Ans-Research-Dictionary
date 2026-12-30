# ResNet（残差网络，Residual Network）

> 一句话：ResNet 是一种以**残差块**为核心的卷积神经网络架构，由 He 等人在 2015 年提出、CVPR 2016 年发表。它通过 `y = F(x) + x` 的恒等捷径让极深网络更容易优化，把 CNN 推进到 100 多层；ResNet 是 CNN 的一个具体模型族，不是代码，也不是 Transformer。

## 名称、定位与提出时间

- **CNN 是卷积神经网络的总称**；ResNet 是 CNN 中一种具体的深度架构。日常说“CNN ResNet”时，通常是把 CNN 当作类别、ResNet 当作实例；更准确的说法是“ResNet，一种 CNN 架构”。
- ResNet 由 **Kaiming He、Xiangyu Zhang、Shaoqing Ren、Jian Sun** 在 Microsoft Research 提出。`ResNet` 是 **Residual Network（残差网络）** 的缩写。
- **时间与标志论文**：
  - 论文 **Deep Residual Learning for Image Recognition** 于 **2015 年 12 月 10 日**提交到 arXiv（arXiv:1512.03385），2016 年发表于 **CVPR**；CVPR 2016 版本为 Oral，并获 **CVPR Best Paper Award**。
  - 论文报告的网络深度最高达到 **152 层**，比 VGG 深约 8 倍但复杂度更低；集成模型在 ImageNet 测试集上的错误率为 3.57%。相关工作在 **ILSVRC 2015** 分类任务中获第一名，并在 ImageNet 检测/定位和 COCO 检测/分割等任务中取得领先。[原论文](<https://arxiv.org/abs/1512.03385>)、[作者主页](<https://people.csail.mit.edu/kaiming/publications.html>)
- 原始 ImageNet 系列包括 **ResNet-18、ResNet-34、ResNet-50、ResNet-101、ResNet-152** 等：18/34 使用基本残差块，50/101/152 使用瓶颈残差块。ResNet 不是“某一个固定层数的网络”，而是一个架构家族。
- ResNet 通常作为**骨干网络（backbone）**使用：它把输入影像变成多尺度特征图，再交给分类头、检测头、分割解码器或其他任务头；它本身不是完整的分割/检测流程。

## 为什么提出：深层网络的退化

- 按直觉，更深的网络至少不应该比浅网络更差：新加的层只要学成恒等映射 `H(x)=x`，就可以不改变表示。
- 但论文发现，普通（plain）CNN 变深后，**训练误差和测试误差可能都变差**，不只是过拟合。这被称为**退化问题（degradation）**。论文主要将其解释为深层网络的**优化困难**：优化器难以让多层非线性变换学到接近恒等的映射。
- 残差学习改变了“让若干层直接学习目标映射 `H(x)`”的方式，而是让它们学习相对输入的**残差**：

  `F(x) = H(x) − x`

  这样原始映射变成：

  `H(x) = F(x) + x`

  如果理想映射接近恒等，子网络只需把 `F(x)` 学成接近 0，优化会容易得多。

## 残差块原理

一个最基础的残差块可以写成：

```text
x ──┬─ Conv3×3 → BN → ReLU → Conv3×3 → BN ──┐
    │                                       ├─ (+) → ReLU
    └──────────── identity x ───────────────┘
```

也就是：

```text
y = F(x, {W_i}) + x
```

- `F(x)` 是残差分支，通常由卷积、归一化、激活函数组成；
- `x` 是恒等捷径（identity shortcut），没有额外的门控参数；
- 两者相加后再做激活（原版 ResNet 在相加后接 ReLU）。

几个关键点：

- **尺寸匹配**：如果残差分支改变了通道数或空间分辨率，`x` 不能直接相加，需要用 `1×1` 卷积并配合 stride 做投影，使捷径输出的形状与 `F(x)` 一致。
- **梯度通路**：恒等捷径为梯度提供直接传播路径，反向传播时输出对输入的导数包含恒等项，有助于训练极深网络。它也可以看作把不同深度的多条路径组合起来。
- **更易优化，不是万能**：残差连接主要缓解优化和退化问题，不自动解决过拟合、数据噪声或分布偏移。
- **瓶颈块（bottleneck）**：ResNet-50/101/152 使用 `1×1 → 3×3 → 1×1` 的残差分支：

  ```text
  1×1 降维 → 3×3 卷积 → 1×1 升维 → (+ x)
  ```

  先降通道再升通道，使深网络的参数量和计算量比直接堆叠宽 3×3 卷积更可控。
- **整体结构**：常见 ResNet 先接 `7×7` 卷积（stride 2）、BN、ReLU 和 `3×3` 最大池化，再经过四个残差阶段（通道数通常为 64、128、256、512 或 256、512、1024、2048），最后接全局平均池化和全连接分类层。
- **BN 与残差**：原版 ResNet 在每个卷积后使用 Batch Normalization 来稳定训练；后续 Pre-activation ResNet（ResNet v2，He 等，2016）把 BN/ReLU 移到卷积之前，使恒等路径更干净，训练更容易。[Identity Mappings in Deep Residual Networks](<https://arxiv.org/abs/1603.05027>)
- **不是 ResNet 独有**：残差连接现在也广泛用于 Transformer 和其他网络；ResNet 的贡献在于把这种结构系统用于极深 CNN，并证明了“深度可以转化为收益”。

## 与 Transformer 的区别

这里主要对比视觉 Transformer（ViT、Swin）以及一般 Transformer 架构。两者层次不同：ResNet 是具体的 CNN 架构，Transformer 是一类以自注意力为核心的架构家族。

| 维度 | ResNet / CNN | Transformer（Vision Transformer） |
|---|---|---|
| 提出背景 | 2015 年，为训练极深 CNN、解决退化问题 | 2017 年从序列任务提出；2020 年 ViT 用于图像块序列 |
| 核心运算 | 局部卷积核 + 逐层下采样/池化；残差块堆叠 | token 之间做自注意力，再加前馈网络（FFN） |
| 信息范围 | 每个卷积层局部连接；感受野随深度增加而扩大 | 标准全局自注意力一层内即可让任意两个 token 交互 |
| 内置先验 | 局部性、平移等变性（卷积）、多尺度层级结构 | 图像位置关系和局部性先验较弱，需要位置编码、数据增强或结构设计补充 |
| 结构形态 | 网格特征图，多阶段分辨率下降、通道增加 | 图像切成 patch token；标准 ViT 保持较单一尺度，Swin 通过层级结构和窗口注意力恢复多尺度 |
| 计算特点 | 对像素数通常近似线性增长；局部卷积高效 | 自注意力对 token 数约为 `O(n²)`，高分辨率图像/长序列代价大，需要窗口、稀疏或层级设计 |
| 数据需求 | 强图像先验，在中小规模数据上通常更易训练出强模型 | 原 ViT 的表现依赖大规模数据/预训练；小数据从头训练可能不如 CNN |
| 优势侧重 | 局部纹理、边缘、部件特征；高效视觉骨干；成熟的检测/分割适配 | 长程依赖、全局关系、内容自适应的信息聚合；大规模预训练和跨任务扩展 |

**侧重点可以这样概括：**

- **ResNet 侧重“怎样让很深的卷积网络可优化、可训练”**：通过残差学习、分层特征提取、局部权重共享和瓶颈结构，形成高效、稳定的视觉特征提取器。
- **Transformer 侧重“怎样在 token 之间建立全局、动态的关系”**：自注意力权重由当前内容计算，适合长距离依赖、多模态和统一序列建模；代价是更依赖数据和位置/结构设计。
- **不要把残差连接和注意力混为一谈**：ResNet 的捷径是恒等相加，作用是传递信息、改善优化；Transformer 也使用残差连接，但其核心是自注意力在 token 间动态加权。
- **两者不是互相取代**：CNN 可以加入注意力模块（如 SE、CBAM）；视觉 Transformer 和 CNN 可以组成混合模型；Swin 等工作通过层级和窗口注意力让 Transformer 更适合视觉骨干。

## 缺点和局限

**ResNet/CNN 的典型局限：**

- **全局关系不如自注意力直接**：局部卷积需要通过堆叠很多层来扩大感受野；对特别长的距离依赖、全局关系或动态交互，可能不如注意力机制直接。
- **固定先验有适用范围**：平移等变性、局部性和网格结构适合规则图像，但不天然适合无序点云、图或任意关系数据；用在点云上通常要先体素化、投影或转化为网格。
- **不天然具有旋转/尺度不变性**：卷积带来的是局部平移等变，不是对所有旋转、缩放、视角变化都免疫；数据增强或专门结构仍然必要。
- **深层和高分辨率成本**：虽然比堆叠同样宽度的 VGG 更高效，但 ResNet-152 等模型参数和计算量仍不小；高分辨率特征图、三维数据或大batch训练需要大量显存。
- **BatchNorm 的限制**：BatchNorm 依赖批量统计，小批量或训练/测试分布差异大时可能出现不稳定；它不解决所有域偏移问题。
- **不是端到端万能模型**：ResNet 是骨干网络，检测、分割、变化检测等任务还需要合适的任务头、损失函数和后处理；简单把 ResNet 当“识别模型”会忽略任务设计。
- **仍会过拟合**：残差只改善优化，不替代正则化、数据增强、预训练和充分验证。

**Transformer 的典型局限（对比用）：**

- 缺乏卷积的局部/平移先验，小数据从头训练通常更困难，往往需要大规模预训练或强数据增强；
- 自注意力对 token 数是二次代价，高分辨率图像和长序列的显存/计算受限；
- 需要设计位置编码、token 化和掩码；标准 ViT 的多尺度、密集预测适配不如层次化 CNN 自然，所以有 Swin 等改进；
- 不等于在所有任务上都优于 ResNet：数据规模、任务、训练预算和结构设计都影响结果。

## 在你的方向里

- **遥感影像与高光谱**：ResNet-50/101 等常作为分类、语义分割、目标检测和变化检测的骨干。高光谱还常使用光谱-空间联合的 3D 卷积或先降维再卷积；中小样本时，CNN/ResNet 的局部先验通常更稳定，迁移学习和大规模预训练会对小样本有帮助。[高光谱遥感](<../01_领域术语/遥感/高光谱遥感.md>)
- **点云**：ResNet 原生面向规则网格，不直接处理无序点云；可把点云投影/体素化成图像或体素网格后使用，或者选择 PointNet、PointNet++、PCT 等点云网络。点云分类/分割的端到端模型与 ResNet 的输入假设不同。
- **Transformer 对照**：如果任务需要大范围空间关系、多时相交互或多模态对齐，可以在 ResNet 骨干后接注意力/Transformer；如果数据量有限，纯 Transformer 从头训练未必优于强 ResNet，基线和预训练条件要公平。
- **写作提醒**：报告 ResNet 结果时应写清楚是 ResNet-18/34/50/101/152 哪一版、是否 Pre-activation、是否使用 ImageNet 预训练、输入尺寸、任务头和训练预算；“使用 ResNet”不是完整的方法描述。

## 相关

- [CNN](<CNN.md>)
- [残差连接](<残差连接.md>)
- [卷积](<卷积.md>)
- [Transformer](<Transformer.md>)
- [轻量级](<../05_通用术语/轻量级.md>)
- [注意力机制](<注意力机制.md>)
- [预训练](<预训练.md>)
- [语义分割](<语义分割.md>)

## 参考

- [Deep Residual Learning for Image Recognition（He 等，CVPR 2016；arXiv:1512.03385）](<https://arxiv.org/abs/1512.03385>)
- [CVPR 2016 论文页面](<https://openaccess.thecvf.com/content_cvpr_2016/html/He_Deep_Residual_Learning_CVPR_2016_paper.html>)
- [Kaiming He 官方论文列表（标注 CVPR 2016 Oral 与 Best Paper Award）](<https://people.csail.mit.edu/kaiming/publications.html>)
- [Identity Mappings in Deep Residual Networks（He 等，2016）](<https://arxiv.org/abs/1603.05027>)
- [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale（ViT，Dosovitskiy 等，2020）](<https://arxiv.org/abs/2010.11929>)
- [Swin Transformer: Hierarchical Vision Transformer using Shifted Windows（Liu 等，2021）](<https://arxiv.org/abs/2103.14030>)

## 记录

- 首次提问：2026-12-30
- 最近更新：2026-12-30
