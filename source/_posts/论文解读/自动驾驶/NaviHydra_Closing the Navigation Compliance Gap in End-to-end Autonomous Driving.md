---
title: 'NaviHydra: Closing the Navigation Compliance Gap in End-to-end Autonomous Driving'
date: 2026-12-04 19:14:00
# updated:
# tags:
#     - 
categories: 
            - 论文解读
            - 自动驾驶 
# keywords:
# description:
top_img: transparent
# comments:
# toc:
# toc_number:
# toc_style_simple:
# copyright:
# copyright_author:
# copyright_author_href:
# copyright_url:
# copyright_info:
# mathjax:
# katex:
# aplayer:
# highlight_shrink:
# aside:
# abcjs:
# noticeOutdate:
cover: https://img.wblyu.top/images/81bae2cd1dfeeb7f7da55c6635c0895d.avif
---

<!-- markdownlint-disable MD034 -->
{% btn 'https://github.com/hanfeng-wu/NavControl',GitHub %}
{% btn 'https://arxiv.org/abs/2512.10660',IROS 2026 %}
{% btn 'https://hanfeng-wu.github.io/closing/',Website %}
<!-- markdownlint-enable MD034 -->

---

> 思考

论文存在的问题：

论文的价值：

## 1. 前言

这一节 Introduction 的论证主线很集中：作者先说明“能够安全地开”并不等于“能够按照导航指令开”，随后将这一问题归因于**评价指标和训练数据两个缺口**，再依次提出 NavControl 数据集、NAVI/CM 评价指标和 NaviHydra 方法，最后用实验结果验证整套方案。

文章开头直接用路口场景引出问题。假设自车接近路口，导航系统要求右转，轨迹评分式规划器很可能会选择一条左转的轨迹，完全忽略导航指令。作者强调，这并不是一个构造出来的假设情况：在路口场景中为 `Hydra-MDP` 额外提供替代导航指令时，超过 $30%$ 的指令没有被遵循。作者将这种现象称为 **导航遵循缺口（navigation compliance gap）**：现有的闭环评价指标会奖励安全地向前行驶，却不能有效惩罚违背导航意图的轨迹

![navihydra-1.png](https://img.wblyu.top/autonomous-driving/navihydra-1.png)

如图所示：在原路线为左转、替代命令为右转时，`NaviHydra` 能正确响应右转，而 `Hydra-MDP` 和 `Transfuser` 仍沿原来的左转路线行驶，`SSR` 则偏离了行驶路径

作者认为根因有两个

1. 轨迹选择所受到的导航监督不足。传统端到端规划器使用模仿学习，导航意图只是隐含地耦合在专家示范中，而且可能存在不安全的插值问题。轨迹评分方法引入的指标中，与导航关系最密切的 Ego Progress（EP）仍然不能充分表达导航遵循。因此，如果没有一个专门判断路线遵循情况的二值指标，模型就缺少清晰的梯度信号来学习导航合规行为
2. 现有训练数据集和基准缺少路口层面的命令多样性。因而既无法充分教会模型服从命令，也无法检验这种能力。在标准 `NAVSIM` 数据划分中，每个场景只配有一条专家实际执行的导航命令。模型不会看到同一个路口在“左转”“直行”“右转”等不同命令下应当产生什么不同行为，因此难以学习根据命令区分自己的行为。评价也存在同样的限制：每个场景只在一种命令下测试，就无法验证如果换成另一种命令，规划器的输出是否会随之改变

针对这两个缺口，作者首先构建 `NavControl` 数据集。它是对 `NAVSIM` 的专门扩展，包含 $14,918$ 个路口场景，并为每个场景**标注所有几何上可行的替代导航命令及其对应的路线车道**。`NavControl` 同时承担训练和测试两种用途。也就是说，它直接回应了上一段的两层不足——训练时缺少不同命令之间的对照，测试时又无法判断模型是否真的受命令控制。**对应第二点原因**

在数据集基础上，作者进一步提出 `Controllability Measure（CM）`，用于量化模型在同一场景中对不同导航命令的响应程度。`CM` 依赖另一个指标 `Navigation Compliance（NAVI）`：`NAVI` 检查轨迹的最后一个路径点是否位于命令指定的路线上，以此判断该轨迹是否遵循导航。随后，作者将`NAVI`与`PDM`评分组合

$$
\mathrm{CM}=\mathrm{NAVI}\times\mathrm{PDM}
$$

由于 `NAVI` 是二值判断，轨迹只要没有落在命令路线上，就不会因为安全性较好而获得 `CM` 得分。**对应第一点原因**

有了 `NavControl` 和 `CM` 之后，作者提出 `NaviHydra`，一个由导航引导的轨迹评分框架，用于充分利用这个数据集。`NaviHydra` 将 `NAVI` 引入蒸馏，使路线遵循成为与安全、舒适同等重要的核心闭环指标。同时，作者提出 `trajectory gathering`：沿每条候选轨迹的各个路径点，从 `BEV` 空间表示中采样特征，以此构造轨迹特征。这样，评分时还包括轨迹沿途所经过区域的上下文表示

## 3. NavControl 数据集

**筛选路口场景**

对 `NAVSIM` 中的每个场景，作者从自车当前所在的 `roadblock` 出发，沿规划路线向前遍历高精地图中的 `roadblock` 图，最多检查连续 $K_{rb}=10$ 个 `roadblock`。每到一个 `roadblock`，就枚举它所有向外的车道连接器，并比较连接器出口方向 $\theta_{out}$ 与当前路线车道参考方向 $\theta_{ref}$，由此判断该出口属于左转、右转还是直行：

$$
\operatorname{dir}(\theta_{ref},\theta_{out})=
\begin{cases}
\text{left}, & \Delta\theta>\pi/6,\\
\text{right}, & \Delta\theta<-\pi/6,\\
\text{straight}, & \text{otherwise}.
\end{cases}
$$

这里的角度差为$\Delta\theta=\operatorname{atan2}\left(\sin(\theta_{out}-\theta_{ref}),\cos(\theta_{out}-theta_{ref})\right)$。它被包装到 $[-\pi,\pi]$ 内，表示带符号的方向差。作者采用这一阈值，是为了在经验上区分平缓的道路弯曲与真正的路口转向

当一个 `roadblock` 至少包含两个不同的可行方向时，它才被视为路口，同时作者还要求自车能够在评价时间范围内实际到达这个路口。为此，作者用$t=\frac{d}{\max(v_{ego},v_{min})}$估计从自车位置到达路口的时间，其中 $v_{min}=5\,\mathrm{m/s}$。如果 $t>t_{max}=2\,\mathrm{s}$，就舍弃该候选路口，以保证路口在 $4\,\mathrm{s}$ 的评价时域内是可操作的。沿规划路线找到的**第一个满足全部条件的路口**，会被选为该场景的目标路口。经过这套筛选，作者最终得到 $14,918$ 个场景、$34,268$ 个方向样本；其中训练／验证部分包含 $13,406$ 个场景、$30,737$ 个方向样本，测试部分包含 $1,512$ 个场景、$3,531$ 个方向样本

**构造替代路线及相应标签**

对于每个合格场景，作者针对上一阶段找到的每个可行方向 $c\in\{\mathrm{Left},\mathrm{Straight},\mathrm{Right}\}$ 构造路线。具体来说，从已经确定的路口 `roadblock` 出发，先进入与替代方向相对应的出口车道连接器，然后沿后续 `roadblock` 贪心地延长路线，同时累计车道基线长度，直到路线距自车的总长度超过 $80\,\mathrm{m}$。作者指出，这一长度大致对应城市车速下 $4\,\mathrm{s}$ 的行驶距离。随后，在得到的车道图上进行 `Dijkstra` 搜索，为每条替代路线生成平滑中心线

在替换后的路线上下文中，作者重新运行` NAVSIM` 离线模拟器，对全部 $N_t$ 条候选轨迹进行评价。对于每一种命令，每条候选轨迹都会得到一组子分数：

$$
\{S_i^m\mid m\in M\}_{i=1}^{N_t},
\qquad
M=\{NC,DAC,TTC,EP,C,NAVI\}
$$

因此，`NavControl` 中不同命令拥有各自的路线、中心线、车道集合和候选轨迹模拟分数

**NAVI 指标**

相比于`EP`这种连续归一化的分数，`NAVI` 给出的是一个二值、绝对的判断：利用存储的路线车道集合 $L_{route}$，检查轨迹的**最后一个路径点**是否落在路线车道上。对于由 $N_s$ 个路径点组成的轨迹$T=\{(x_s,y_s,\theta_s)\}_{s=1}^{N_s}$，`NAVI` 定义为

$$
\operatorname{NAVI}(T)
=
\mathbb{1}_{L_{route}}
\left((x_{N_s},y_{N_s})\right)
$$

其中 $\mathbb{1}$ 是指示函数。最后一个路径点位于路线车道上，`NAVI` 就为 $1$；否则为 $0$

`NAVI` 在路口处严格对应给定的导航命令，但在具有多条同向车道的道路上，只要终点位于任一条在路线上的车道，`NAVI`就会保持为 $1$。**作者认为车辆需要理解的是驾驶意图，而不是固定在某一条具体车道上**

**Controllability Measure（CM）指标**

`NAVI` 指标只回答某条轨迹是否位于命令路线上，而 `CM` 要同时评价模型是否会在同一场景中响应不同命令以及这样行驶时是否安全。其定义为

$$
\mathrm{CM}
=
\frac{1}{|C'|}
\sum_{c\in C'}
\operatorname{NAVI}(T_c)\cdot \operatorname{PDM}(T_c)
$$

其中，$C'$ 是当前场景中所有允许执行的驾驶命令集合，$T_c$ 是模型在命令 $c$ 下输出的轨迹，$\operatorname{NAVI}(T_c)$ 检查该轨迹的终点是否位于命令 $c$ 对应的路线上，$\operatorname{PDM}(T_c)$ 则是这条轨迹在同一命令下得到的 `PDM` 分数。最后，模型在所有允许命令上的结果被取平均

## 4. NaviHydra 框架

![navihydra-2.png](https://img.wblyu.top/autonomous-driving/navihydra-2.png)

### 4.1 轨迹编码器

它要构造具有空间依据的轨迹特征，并通过 `Transformer` 将这些特征与环境上下文结合。原文把这个过程分成 `trajectory gathering`、导航命令融合和 `Transformer` 解码三个连续步骤

**trajectory gathering**

`Hydra-MDP` 使用 `MLP` 将候选轨迹的坐标映射为 `query embedding`。这种嵌入虽然编码了轨迹的空间位置，却没有纳入轨迹沿途经过区域的场景上下文。`NaviHydra` 因此在坐标嵌入的基础上，加入基于 `BEV` 的轨迹特征采集。

对于第 $i$ 条候选轨迹$T_i=\{(x_i^s,y_i^s,\theta_i^s)\}_{s=1}^{N_s}$，作者先对原始 `BEV` 特征 $B^{origin}$ 进行最大池化，得到下采样特征 $B^{down}$。接着，作者在这条候选轨迹的各个路径点坐标 $(x_i^s,y_i^s)$ 上，对 $B^{down}$ 中相应位置的 `BEV` 网格特征进行采样，并将沿途采样结果展平为该轨迹的特征：

$$
F_i=
\operatorname{flatten}
\left(
\left\{
B^{down}(x_i^s,y_i^s)
\right\}_{s=1}^{N_s}
\right)
$$

**将导航命令同时融入 BEV 特征和轨迹特征**

导航命令集合为

$$
C=\{\mathrm{Turn\ Left},\ \mathrm{Go\ Straight},\ \mathrm{Turn\ Right}\},
$$

每种命令都被编码为可学习的嵌入。对于 `BEV` 一侧，作者先从 $B^{down}$ 中每 $N_s$ 个相邻网格进行分组，形成分组后的 `BEV tokens`，即 $B^{grouped}$；然后通过 `Squeeze-and-Excitation（SE）`层，将当前命令 $c$ 与这些 `BEV tokens` 融合，得到导航感知的 `BEV` 特征：

$$
B^{navi}=\operatorname{SE}(B^{grouped},c)
$$

与此同时，同一个命令 `embedding` 还会被加到每条候选轨迹的特征 $F_i$ 上

**轨迹特征与环境特征进行交互**

作者先将 $B^{navi}$ 展平为环境 `tokens`，记为 $F^{env}$。这些环境 tokens 与候选轨迹特征 $\{F_i\}_{i=1}^{N_t}$ 共同输入 `Transformer`：

$$
\{F_i^{final}\}_{i=1}^{N_t}
=
\Phi
\left(
Q=\{F_i\}_{i=1}^{N_t},
\quad
K,V=F^{env}
\right)
$$

其中，$\Phi$ 是一个**三层的 decoder-only Transformer**，最终得到 $F_i^{final}$

### 4.2 Hydra 蒸馏

这部分负责训练模型评价这些候选轨迹

作者沿用 `Hydra-MDP` 的**多头评分器**设计。对于每一条候选轨迹，评分器从其最终特征 $F_i^{final}$ 出发，预测它在不同评价指标上的分数。完整的指标集合为

$$
M=\{NC,DAC,TTC,EP,C,NAVI\}
$$

每个指标 $m\in M$ 都有一个独立的 `MLP` 评分头。训练时让预测分数$\hat S_i^m$对齐离线模拟器为同一条轨迹计算出的目标分数 $S_i^m$

除了各个指标评分头，作者还保留了一个**模仿头** $im$。按照 `Hydra-MDP` 的做法，这个头通过模型输出与专家轨迹之间的 $L_2$ 距离进行训练

`NaviHydra` 最关键的改变，是将 **NAVI 作为一个额外的蒸馏头**加入评分器

所有评分头与模仿头的损失共同构成

$$
L=
\sum_{m\in M\cup\{im\}}
\sum_{i=1}^{N_t}
k_m\,
L_m\left(\hat S_i^m,S_i^m\right)
$$

其中，内层求和遍历全部 $N_t$ 条候选轨迹，外层求和遍历所有指标头以及模仿头；$\hat S_i^m$ 是模型预测，$S_i^m$ 是对应的监督目标，$k_m$ 控制相应损失项的权重，$L_m$ 则是该指标采用的损失函数

- 对于二值指标集合$M_{binary}=\{NC,DAC,TTC,C,NAVI\}$，采用二元交叉熵损失 `BCE`
- 对于连续、归一化的 `EP`，则采用均方误差损失 `MSE`
- 模仿头 $im$ 则按照前面的说明，使用相对于专家轨迹的 $L_2$ 距离

### 4.3 推理

在推理阶段，作者对两类预测分数进行不同的处理

- 对预测出的二值子分数应用 `log-sigmoid`
- 对模仿分数应用 `log-softmax`

完成上述处理后，作者对各项指标以及模仿头的分数进行加权求和：

$$
S_i^{final}
=
\sum_{m\in M\cup\{im\}}
w_m S_i^m
$$

$w_m$ 是第 $m$ 项分数的权重，作者通过**网格搜索**确定这些权重。模型根据 $S_i^{final}$ 对候选轨迹进行评价，并据此选出最终轨迹