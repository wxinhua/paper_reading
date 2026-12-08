# 048 · FASTer

## 基本信息

- **标题** FASTer: Toward Efficient Autoregressive Vision Language Action Modeling via Neural Action Tokenization
- **作者与机构** Yicheng Liu、Shiduo Zhang、Zibin Dong、Baijun Ye 等，清华大学、复旦大学、上海创智学院、Galaxea AI 等。
- **版本** ICLR 2026 正式论文，arXiv:2512.04952v2 作为对照入口。2026-12-08 阅读。
- **分类** Wholebody Intelligence → 大脑模型与任务策略。涉及单臂、双臂与 R1Lite 全身控制。
- **来源** [ICLR 正式论文](https://openreview.net/pdf?id=k6nTUFoqeT) · [会议条目](https://iclr.cc/virtual/2026/poster/10007824) · [arXiv v2](https://arxiv.org/abs/2512.04952v2)

## 一句话理解

**先把一整段连续动作压成少量、固定结构的 token，再让 VLA 一次预测一组 token。** 在论文的 LIBERO 配置中，20 步、每步 7 维的动作最终用 21 个 token 表示，每次并行预测 7 个，动作 token 的生成只需 3 轮。

![Fig.1 · FASTer 总览](../assets/048-faster/fig-01-overview.png)

## Motivation

自回归 VLA 每预测一个 token 都要做一次前向计算。动作时域长、控制维度高时，生成一段动作需要很多轮。同一条轨迹的平移、旋转、夹爪和底盘命令也有不同的分布，强行压得很短又可能丢掉完成任务所需的精度。FASTer 同时设计动作表示与生成顺序，目标是在保持重建精度的同时减少 token 数和串行轮数。

## 方法

### FASTerVQ · 把动作块当成时间 × 动作维度的二维信号

![Fig.2 · 动作切块、TAAE 与残差量化](../assets/048-faster/fig-02-tokenizer.png)

1. **语义分组。** 将动作矩阵沿时间等长切块，动作维按物理量分组，例如末端平移、旋转和夹爪分别成组，维数不足补齐。图中所谓“单通道图像”是这个动作数值矩阵。
2. **联合压缩。** Transformer Action AutoEncoder（TAAE）用卷积做局部建模与下采样，用 Transformer 建模全局依赖。编码器把原矩阵压成沿时间与动作维排列的 latent 网格。
3. **残差 VQ。** 第一个码本给出近似，下一码本对前一级还没表示好的残差再量化。各级码向量相加，再经解码器还原连续动作。正式版常用 **3 级残差码本、每级 4,096 项**。训练损失含时域 L1、DCT 频域 L1，以及 VQ commitment。DCT 用于重建监督，离散 ID 来自学到的 RVQ 码本。

### FASTerVLA · 块间自回归，块内并行

![Fig.3 · VLM、轻量动作专家与 BAR 解码顺序](../assets/048-faster/fig-03-bar-architecture.png)

- **输入和输出。** 多视角 RGB、语言指令和离散成文本 token 的本体状态进入 VLM，主干对这些条件编码一次。参数较少的动作专家沿用兼容的 Transformer 结构，从条件与前面已生成的动作 token 预测离散码。最后由 FASTerVQ 的解码器一次还原连续动作块。动作专家本身预测 token，连续动作来自 VQ 解码。
- **Block-wise autoregression（BAR）。** 训练时用 teacher forcing 和块级因果掩码，把预测单位从一个 token 改为下一组 token。块与块依次生成，同一块的位置同时出结果。特殊 token 标记进入和退出动作块预测。训练中还会扰动动作 token 的位置间距，让模型少依赖固定位置。
- **先粗后细。** 动作码是 `码本级 × 压缩后时间 × 动作维` 的张量。先走完第一级码本的时间位置，再走下一级残差码本。LIBERO 对应 **3 × 1 × 7 = 21 个 token**，测得是 **3 轮 × 7 个**。第一轮给的是整块的粗表示，后两轮补残差。

**与 NAT 的区别。** [NAT](046-nat.md) 按时间组织 token，已生成的前缀可以确定最前面的动作，发布版在单组动作上能先执行前 8 步。FASTer 按残差码本的粗细组织 token，主要用块内并行缩短生成完整动作块的等待时间。两篇的动作维、模型规模、硬件和延迟口径都不同。

## 实验

![Fig.6 · 动作压缩率与重建误差的权衡](../assets/048-faster/fig-06-compression-fidelity.png)

- **Tokenizer，图 5–8 / 表 6。** 作者用 VRR 衡量落在误差阈值内的动作比例，并在不同长度与动作接口上测试重建。用单臂末端增量训练后，还评估了关节速度、绝对关节位置和关节增量的迁移。LIBERO 消融下，混合卷积与 Transformer 的 TAAE 获得 **0.0021 的 L1 重建损失、97.9% 任务成功率**，对应的 CNN 版本是 **0.0027、96.2%**。重建迁移与下游策略零样本是两个实验问题。
- **任务成功率，表 1。** LIBERO 四个套件平均 **97.9%**，该表中的 π0 FAST-D 为 **94.2%**，FASTer 去掉 BAR 为 **95.4%**。Simpler-Bridge 仿真平均 **87.9%**，π0 FAST-D 为 **76.5%**，FASTer 去掉 BAR 为 **81.0%**。Simpler 策略在 BridgeData 上训练，每任务在模拟器中测试 120 次。
- **整块延迟，表 2 / 5。** RTX 5090 + PyTorch、共享 PaliGemma 主干的速度对比。LIBERO 单臂 **112 ms**，π0 为 **176 ms**，π0-FAST 为 **197–556 ms**。R1Lite-WBC 的 **21 维 × 32 步**配置为 **237 ms**，π0 为 **225 ms**，π0-FAST 为 **1,100–3,000 ms**。全身设置测得 **12 轮 BAR**。附录正文写这类任务块宽 8，表 4 列 7，因此此处采用表 2 的实测轮数与延迟。图 1 中的控制频率图与这组整块推理延迟应分别阅读。
- **BAR 消融，表 7。** 逐 token AR 改成块级预测时，延迟 **323 → 140 ms**，成功率 **95.5% → 96.7%**。这一组的配置与主测速表分别报告。额外加动作专家的对应行是 **97.7%、140 ms**。
- **真机。** 测试覆盖 XArm 单臂，以及 R1Lite 双臂桌面任务和全身铺床。论文图 4 对这些任务报告 **task progress**，与 LIBERO 的任务成功率口径不同。附录给出的 R1Lite 数据为抓立方体 200 条、桌面整理 200 条、铺床 1,000 条示范。

![Fig.4 · 跨平台、仿真和真机评测](../assets/048-faster/fig-04-policy-evaluation.png)

![Fig.15 · 代表性任务执行序列](../assets/048-faster/fig-15-task-rollouts.png)

## 结论与关联

最直接的结果是 **BAR 减少了动作 token 的串行前向轮数**。固定结构的 RVQ 表示还可在多种 VLM 主干上复用。随着动作维度和时间跨度上升，BAR 的轮数会增加，而且观察编码仍占显著时间，因此 R1Lite 全身整块延迟接近 π0。全身实验验证的是 R1Lite 的轮式双臂移动操作与铺床，双足平衡和步态控制留待验证。[R1 Lite 官方平台说明](https://www.galaxea-ai.com/en/products/R1-Lite)

## 版本、发布与原图

数据、图号和页码来自 OpenReview 提供的 ICLR 2026 正式版。ICLR 网站条目采用另一版长标题，作者和论文相同。作者主页列有代码入口，本次核查该仓库返回 404，未核实可下载的 FASTer 权重或运行代码。[作者主页](https://shiduo-zhang.github.io/) · [官方会议条目](https://iclr.cc/virtual/2026/poster/10007824)

六张图取自 Liu 等人的 ICLR 2026 正式版，保留原图及英文图注。[原图清单](../assets/048-faster/manifest.json) · [来源记录](../assets/048-faster/source-record.json)
