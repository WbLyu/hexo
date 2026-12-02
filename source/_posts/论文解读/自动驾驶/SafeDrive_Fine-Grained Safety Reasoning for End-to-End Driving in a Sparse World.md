---
title: 'SafeDrive: Fine-Grained Safety Reasoning for End-to-End Driving in a Sparse World'
date: 2026-12-02 11:00:57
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
cover: https://img.wblyu.top/images/ac378242a784ac97590ab78a71cda73b.avif
---

<!-- markdownlint-disable MD034 -->
{% btn 'https://github.com/SPA-junghokim/SafeDrive',GitHub %}
{% btn 'https://arxiv.org/abs/2602.18887',CVPR 2026 %}
{% btn 'https://spa-junghokim.github.io/SafeDrive-Page/',Website %}
<!-- markdownlint-enable MD034 -->

---

> 思考

论文存在的问题：

论文的价值：

## 1. 引言

论证链条为：模块化系统存在误差传播，因此转向端到端；端到端模仿学习缺少显式安全理解，目前的改进方法分为整体式轨迹评分和世界模型

- 基于轨迹评估的安全规划：先生成若干候选轨迹，再根据碰撞风险、是否驶出可行驶区域、舒适性等指标为轨迹打分，最后选择得分较高的方案。这种方法把安全标准纳入决策，但其安全推理仍然是**场景级、整体式**的，无法定位具体风险

- 世界模型：世界模型能够针对不同的自车未来轨迹推演环境变化，因此天然适合支持前瞻性的安全决策。不过，已有方法多采用`Occ`或`BEV`等稠密表示，把环境编码成网格特征。这样的表示不擅长表达实例交互

`SafeDrive` 的设计正是把两者连接起来：用稀疏世界模型解决“如何表达实例交互”，再用细粒度推理网络解决“如何解释和定位风险”

`SafeDrive` 的第一个核心模块 `SWNet`，也就是稀疏世界网络，会针对**每一条候选自车轨迹**构建一个相应的稀疏世界。第二个核心模块 `FRNet`，也就是细粒度推理网络，负责评估候选轨迹是否安全。它 **将自车与每个动态对象分别组成一对**，逐一预测它们在未来各时刻发生碰撞的可能性。`FRNet` 同时评估自车在未来各时刻是否处于可行驶区域内，并利用稀疏世界中的道路实体定位可能发生的越界或车道违规。因此“细粒度安全”就是三个明确维度：**具体到对象、具体到未来时刻，并且能够区分碰撞与道路违规等不同风险**

## 3. 方法

### 3.1 总览

`SafeDrive` 一共由三个模块组成：`ProposalNet` 负责感知环境并提出候选轨迹，`SWNet` 负责针对每条候选轨迹模拟未来交互，`FRNet` 负责进行细粒度安全评估并选出最终轨迹

![safedrive-1.png](https://img.wblyu.top/autonomous-driving/safedrive-1.png)

## 3.2 候选网络（ProposalNet）

![safedrive-2.png](https://img.wblyu.top/autonomous-driving/safedrive-2.png)

`ProposalNet` 负责先把多传感器信息整理成统一的环境表示，再从中检测具体对象，最后生成并初步筛选自车候选轨迹

第一步是 **BEV Encoder**。相机图像经过 `ResNet-34` 等骨干网络提取图像特征，激光雷达点云则通过体素编码转换成 `BEV` 表示。随后，按照 `BEVFormer-M` 的方式，引入一组可学习的 `BEV queries`，让它们分别关注图像特征和激光雷达特征，从而把两种模态融合到统一的 `BEV` 特征中

为了得到时间信息，模型又把之前时刻的 `BEV` 特征与当前特征拼接起来，再通过卷积层得到时空 `BEV` 特征 $F_{\mathrm{BEV}}$

第二步是 **Object Detection**。模型使用一组可学习的 object queries，通过可变形注意力从 $F_{\mathrm{BEV}}$ 中提取实例级信息，再将其解码为 instance queries。每个保留下来的 query 对应一个周围实例，然后会被解码为实例的中心位置、朝向、类别置信度和运动状态等信息，分数低的会被丢弃

> 这一步实际上完成了从“稠密环境特征”到“稀疏实例集合”的转换。BEV 特征仍然保留整体环境上下文，而 instance queries 则**把关键车辆、行人等对象单独表示出来**

第三步是 **Trajectory Candidate Generation**。对训练集中的自车轨迹做 K-means 聚类，得到 $K$ 条轨迹锚点：

$$
\mathcal A=\{A_j\}_{j=1}^{K}.
$$

每条锚点轨迹随后经过 `MLP` 嵌入，变成一个 planning query，得到 $Q_{\mathrm{plan}}$。然后通过**轨迹引导的可变形注意力**，让每条 planning query **沿着对应锚点轨迹**，从 $F_{\mathrm{BEV}}$ 中采样相关环境特征：

$$
\widehat{\mathcal Q}_{\mathrm{plan}}
=
\mathrm{FFN}\!\left(
\mathrm{Deform\text{-}Attn}_{\mathrm{traj}}
\left(
\mathcal Q_{\mathrm{plan}},\mathcal A,F_{\mathrm{BEV}}
\right)
\right).
$$

经过这一步，planning query 同时包含了 轨迹信息 ➕轨迹附近的环境信息

随后，这些 planning query 会传输进若干 `MLP` 预测头中以输出细化轨迹、模仿得分以及五项场景级评价：无己方责任碰撞（NC）、可行驶区域合规性（DAC）、碰撞时间（TTC）、舒适性（C）和自车进展（EP）。模型再把这些项放到对数空间中进行加权求和，选出排名前 $K'$ 的 planning queries 及其对应轨迹，作为“安全感知候选”

> 这里粗筛的思路和整体式轨迹评分方法类似，都是场景级评价

最终形成三类表示：

1. 描述周围交通参与者的 **instance queries**以及其对应的轨迹
2. 保存整体空间信息的 **BEV features** $F_{\mathrm{BEV}}$
3. 描述自车候选驾驶方案的 **planning queries** 以及其对应的轨迹

## 3.3 稀疏世界网络（Sparse World Network，SWNet）

![safedrive-3.png](https://img.wblyu.top/autonomous-driving/safedrive-3.png)

`SWNet` 负责把 **当前场景➕候选轨迹** 转化为 **以该候选轨迹为条件的未来场景**

> Sparse World 只是将自车和周围的周围交通参与者用稀疏的query表示，而地图元素信息仍然保存在`BEV`中

`SWNet` 的第一部分是 **Sparse World Generator**。 `ProposalNet` 保留了 $K'$ 条候选轨迹，同时检测到 $N$ 个周围实例。对于第 $j$ 条候选轨迹，生成器会复制一份当前场景中的实例query及其预测轨迹，再将第 $j$ 个 planning query 加入其中，构成一个独立世界：

$$
\mathcal W_j=
\left\{
q_{\mathrm{plan}}^{j},
q_1^{j},q_2^{j},\ldots,q_N^{j}
\right\}.
$$

对 $K'$ 条候选轨迹都执行同样操作，就得到 $K'$ 个独立的 Sparse Worlds，不同世界对应不同的自车未来轨迹

`SWNet` 的第二部分是**World Interaction Module** ，它包含两个前后衔接的操作：世界内部自注意力和轨迹引导的可变形注意力

第一步是世界内部自注意力：

$$
\overline{\mathcal W}
=
\operatorname{World\text{-}SelfAttn}(\mathcal W)
$$

自注意力的作用范围是**同一个世界内部的所有query**

第二步使用轨迹引导的可变形注意力，沿着世界中**各实体已有的预测轨迹** $T_{\mathrm{world}}$，从时空 BEV 特征 $F_{\mathrm{BEV}}$ 中采集信息：

$$
\widehat{\mathcal W}
=
\operatorname{FFN}
\left(
\operatorname{Deform\text{-}Attn}_{\mathrm{traj}}
\left(
\overline{\mathcal W},
T_{\mathrm{world}},
F_{\mathrm{BEV}}
\right)
\right).
$$

这一步与 `ProposalNet` 中的轨迹引导注意力思想相似

经过自注意力后，查询已经包含一定的实体关系；经过轨迹引导注意力后，它们又获得了与未来运动路径相关的 BEV 证据。两种信息结合，才形成作者所说的 **interaction-aware representation**：既知道“谁与谁发生关系”，也知道“这种关系在具体道路空间中如何展开”。

最后，`SWNet` 通过 **Joint Prediction Head**，在同一个世界内联合预测/修正自车与周围实例的未来运动。这里的“联合”是希望这些轨迹建立在同一组交互表示之上，从而减少彼此矛盾的情况

最终，`SWNet` 给出了**每条候选驾驶方案各自对应的、包含实例交互的未来情境**，即经过交互建模的自车规划query、周围实例query，以及联合修正后的未来运动

### 3.4 细粒度推理网络（Fine-grained Reasoning Network，FRNet）

![safedrive-4.png](https://img.wblyu.top/autonomous-driving/safedrive-4.png)

`FRNet` 负责回答：**自车会不会与某个对象在某个时刻发生碰撞，以及自车会不会在某个时刻驶出可行驶区域。**两个问题

因此，`FRNet` 设计了两个互补的评价指标：**Pair-wise No Collision，简称 PwNC**，负责动态交互安全；**Time-wise Drivable Area Compliance，简称 TwDAC**，负责道路区域合规。最后，它再把这两项细粒度安全分数与模仿、效率、舒适性等规划指标合并，为每条候选轨迹形成总分，并选择得分最高的一条。

**PwNC**

对于第 $j$ 条候选轨迹，`FRNet` 从它对应的 Sparse World 中取出自车 planning query，并将它**分别与每个周围 instance query 拼接**。假设这个世界中有 $N$ 个周围实例，就会形成 $N$ 组“自车—实例”特征对：

$$
\left(q_{\mathrm{plan}}^{j},q_i^{j}\right),
\quad i=1,\ldots,N
$$

每组特征都经过一个带 `sigmoid` 激活的 `MLP`，预测未来 $H$ 个时刻的无碰撞分数：

$$
p_{\mathrm{pwnc}}^{i,j}
\in[0,1]^H
$$

其中，$p_{\mathrm{pwnc}}^{i,j}(h)$ 表示：对于第 $j$ 条候选轨迹，自车与第 $i$ 个周围实例在未来第 $h$ 个时刻保持无碰撞的预测分数。分数越接近 0，则意味着模型预测此时存在较强冲突风险

得到所有实例、所有时刻的分数后，作者将它们连乘，形成第 $j$ 条轨迹的总体 `PwNC`分数

$$
P_{\mathrm{PwNC}}^{j}
=
\prod_{i=1}^{N}
\prod_{h=1}^{H}
p_{\mathrm{pwnc}}^{i,j}(h)
$$

这个连乘形式意味着，任何一个实例在任何一个未来时刻出现很低的分数，都会明显拉低整条候选轨迹的总分，它表达的是一种较强的安全要求

> 这里的分数并不是严格的联合碰撞概率，这里的连乘形式对应一定的独立性假设，但真实交通交互中的风险未必相互独立

**TwDAC**

$F_{\mathrm{BEV}}$ 同时包含动态与静态信息，如果直接用它做道路合规推理，动态对象特征可能干扰对道路结构的利用。因此，模型先通过 `ConvNeXt-v2` 模块提取静态空间先验 $F_{\mathrm{BEV}}^{\mathrm{static}}$，并配合轻量分割头预测可行驶区域、车道中心线等静态地图元素

接下来，`FRNet` 使用 `SWNet` 修正后的自车未来轨迹作为参考点，通过轨迹引导的可变形注意力从静态 `BEV` 特征中读取信息。随后，一个带 `sigmoid` 激活的 `MLP` 为每个未来时刻输出可行驶区域合规分数：

$$
p_{\mathrm{twdac}}^{j}
\in[0,1]^H
$$

但作者认为，仅靠学习得到的$p_{\mathrm{twdac}}$ 仍可能不够精确，尤其是在可行驶区域边界附近。轨迹稍微压线与完全位于道路内，在高层特征上可能差别不明显，却具有不同的安全意义。于是，`TwDAC` 又加入了第二种更直接的几何检查：从分割头输出的 可行驶区域概率图 $M_{\mathrm{Driv}}$ 中，采样未来自车框上的九个关键点，包括**一个中心点、四个角点和四个边中点**。由于这些关键点的连续坐标通常不会恰好落在 `BEV` 网格中心，论文使用双线性插值得到相应位置的可行驶区域概率。

最终，第 $j$ 条轨迹的 `TwDAC` 为：

$$
P_{\mathrm{TwDAC}}^{j}
=
\prod_{h=1}^{H}
\left(
p_{\mathrm{twdac}}^{j}(h)
\times
\prod_{k=1}^{9}
M_{\mathrm{Driv}}^{j}(h,k)
\right)
$$

$p_{\mathrm{twdac}}^{j}(h)$ 是模型根据静态 `BEV` 特征学习到的逐时刻合规判断；九个 $M_{\mathrm{Driv}}^{j}(h,k)$ 则把判断落实到自车未来框的具体空间位置上。**一路通过轨迹引导注意力学习道路合规性，另一路通过概率图采样直接检查未来车身的位置。**

`FRNet` 最终并不是只选择 `PwNC` 和 `TwDAC` 最高的轨迹，作者还根据 `SWNet` 输出的修正后 planning queries，用轻量 `MLP` 预测模仿分数、EP、C 和 TTC 等规划指标。可以概括成：

$$
S_j
=
\sum_{m}w_m\log s_m^{j},
$$

其中 $s_m^j$ 包括上述规划指标与两项细粒度安全指标，$w_m$ 控制各项的重要程度。最后选择总分最高的候选轨迹：

$$
j^*=\arg\max_j S_j
$$

### 3.5 损失函数

作者采用多任务学习，将所有损失加权求和：

$$
\begin{aligned}
\mathcal L_{\mathrm{tot}}
={}&
\lambda_1\mathcal L_{\mathrm{det-motion}}
+\lambda_2\mathcal L_{\mathrm{seg}}
+\lambda_3\mathcal L_{\mathrm{plan}}\\
&+\lambda_4\mathcal L_{\mathrm{PwNC}}
+\lambda_5\mathcal L_{\mathrm{TwDAC}}
+\lambda_6\mathcal L_{\mathrm{SL-safety}}
\end{aligned}
$$

1. $\mathcal L_{\mathrm{det-motion}}$，用于监督`ProposalNet`部分周围实例的**检测、分类和运动预测**
2. $\mathcal L_{\mathrm{seg}}$，用于监督`FRNet`部分可行驶区域、车道中心线等静态地图元素的 BEV 分割
3. $\mathcal L_{\mathrm{plan}}$，用于监督`ProposalNet`和`SWNet`部分**基于专家驾驶行为的轨迹修正和模仿分数预测**
4. $\mathcal L_{\mathrm{PwNC}}$，用于监督 `FRNet` 部分对碰撞分数的估计
5. $\mathcal L_{\mathrm{SL-safety}}$，用于监督 `FRNet` 部分对道路区域合规分数的估计
6. $L_{\mathrm{SL-safety}}$，用于监督 `ProposalNet` 和 `SWNet` 中的场景级评价项，包括 NC、DAC、EP、C 和 TTC
