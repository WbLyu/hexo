---
title: 'ResAD: Normalized Residual Trajectory Modeling for  End-to-End Autonomous Driving'
date: 2026-12-03 10:47:47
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
cover: https://img.wblyu.top/images/aced2fd8498ecc180a4e41858b736af8.avif
---

<!-- markdownlint-disable MD034 -->
{% btn 'https://arxiv.org/abs/2510.08562',CVPR 2026 %}
{% btn 'https://zyzheng.me/ResAD/',Website %}
<!-- markdownlint-enable MD034 -->

---

> 思考

论文存在的问题：

论文的价值：

## 1. 前言

感知、预测和规划的模块化流程虽然职责清晰，但是存在误差传播。端到端自动驾驶尝试直接从传感器输入学习自车未来轨迹，再由轨迹推导控制命令，使整个系统能够围绕最终驾驶目标联合优化。现有研究已经针对端到端自动驾驶提出了许多改进，但在作者看来，它们大多还是直接预测一串未来位置坐标。作者认为，这种做法的共同局限来自预测目标：**原始轨迹数据具有明显的时空不均衡性，而直接学习这种轨迹会给模型带来不必要的优化负担**

![resad-1.png](https://img.wblyu.top/autonomous-driving/resad-1.png)

从图中可以看出原始轨迹的纵向数据分布表现出显著的均值漂移和不断增大的方差

- 均值漂移：车辆通常持续向前运动，所以未来点不会稳定分布在当前位置附近。假设车辆以 $10\,\mathrm{m/s}$ 匀速直线行驶，$4$ 秒后会前进 $40$ 米。因此，模型输出中的很大一部分变化，只是在表达“车辆继续向前运动”这一默认趋势
- 不断增大的方差：越远的未来越难预测，短时间内车辆大概率仍保持当前运动状态，但$4$秒后可能已经因为红灯、障碍物等影响改变了运动状态。因此，原始轨迹的分布范围和不确定性也会随时间增大

这种时空不均衡会给模型学习带来许多问题

1. 增加模型学习虚假相关性的风险：由于从高维传感器输入直接拟合完整轨迹非常困难，模型可能优先记住一些表面上有效的对应关系，而没有掌握真正的因果理解。例如，“前车刹车灯亮”和“自车刹车”经常同时出现，模型可能只学会跟随前车刹车，却没有理解更根本的原因是前方红灯。作者希望通过降低轨迹学习本身的难度，让模型把更多能力用于理解障碍物等真正需要主动响应的场景因素
2. 规划时域困境：远期轨迹比近期轨迹更不确定，预测误差通常也更大，而较大的误差在训练中往往产生更大的损失。这样一来，模型可能把过多优化精力放在那些本来就难以准确预测的远景点上，却忽略近期轨迹中数值较小、但直接影响安全的精细调整

> 只是残差建模的设计只是能减少模型学习轨迹的负担，释放更多能力去学习更困难的因果理解，并不是说这种方法能保证模型一定获得因果理解

因此 `ResAD` 不再让网络从零生成完整轨迹，而是先把轨迹分解为一个确定性的惯性参考和一个需要学习的残差：  **未来轨迹 = 惯性参考 ➕ 残差**。惯性参考描述车辆保持当前运动状态时的默认路径，它通过匀速模型计算得到。神经网络则只学习残差

不过，改成残差以后，远期或复杂场景的修正量仍然可能很大，所以作者又引入逐点残差归一化 `PRNorm`。**残差建模主要去除了默认运动造成的分布漂移，归一化则进一步统一残差的方差**

在此之外，`ResAD`还会对自车状态进行扰动，以生成多条不同的惯性参考。这样既能构造不同的运动意图，产生多模态轨迹，也能模拟 GPS、IMU 等状态估计中的误差，提高鲁棒性

## 3. 方法论

### 3.1 预备知识

端到端自动驾驶可以概括为一个统一策略 $\pi$：

$$
O \xrightarrow{\pi} \tau,
\qquad
\tau=\{(x_t,y_t)\}_{t=1}^{T_f}
$$

其中，$O$ 是原始传感器观测，例如多视角图像和激光雷达；$\tau$ 是模型输出的未来轨迹；$(x_t,y_t)$ 表示未来第 $t$ 个时刻自车所在的位置；$T_f$ 则表示规划时域。在这个这个定义下，端到端驾驶要先生成一条未来轨迹，再由轨迹推导控制命令。对于这个轨迹预测任务，可以使用普通回归网络直接输出 $\tau$，也可以使用生成模型。`ResAD` 选择了扩散模型，因为扩散模型可以为多模态轨迹规划提供基础

扩散模型的前向过程可以写为

$$
q(z_t\mid z_0)
=
\mathcal N\!\left(
z_t;\,
\sqrt{\bar{\alpha}_t}\,z_0,\,
(1-\bar{\alpha}_t)I
\right)
$$

这是高斯分布，其中 $\sqrt{\bar{\alpha}_t}z_0$ 是均值，$(1-\bar{\alpha}_t)I$ 是协方差。利用重参数化技巧，可以更直观地写成：

$$
z_t
=
\sqrt{\bar{\alpha}_t}\,z_0
+
\sqrt{1-\bar{\alpha}_t}\,\epsilon,
\quad
\epsilon\sim\mathcal N(0,I)
$$

接下来引入可训练的去噪模型 $\pi_\theta$，它接收带噪样本 $z_i$、对应的扩散时间步信息以及条件信息 $c$，学习恢复干净样本 $z_0$：

$$
(z_i,i,c)\longrightarrow \widehat z_0
$$

在 `ResAD` 中，条件信息 $c$包含环境特征、自车状态、扩散时间步编码和惯性参考编码等。这样，网络不是无条件地生成任意轨迹，而是在当前驾驶场景的约束下生成合适结果

因此，一次训练过程可以直观理解为：先取一条干净目标 $z_0$，随机选择一个扩散步数并加入相应强度的噪声，把加噪后得到的 $z_i$ 和场景条件 $c$ 交给网络，再根据网络恢复的 $\widehat z_0$ 与原始 $z_0$ 之间的差异更新参数

推理阶段模型直接从纯高斯噪声$z_T\sim\mathcal N(0,I)$开始，随后反复调用学习到的反向转移$
p_\theta(z_{i-1}\mid z_i,c)$

> 这里介绍的是一般形式，论文实际采用 `DDIM` 加速推理时的去噪过程

### 3.2 归一化残差轨迹建模

![resad-2.png](https://img.wblyu.top/autonomous-driving/resad-2.png)

**轨迹残差建模**

设当前时刻为 $t=0$，自车当前位置为$p_0=(x_0,y_0)$，当前速度为$v_0=(v_{x,0},v_{y,0})$。采用匀速运动模型，将当前状态外推到未来的各个时刻

$$
p_{t_i}=p_0+v_0\Delta t_i.
$$

所有未来位置共同组成惯性参考轨迹

$$
\tau_{\mathrm{ref}}
=
\{p_{t_1},p_{t_2},\ldots,p_{t_N}\}.
$$

然后定义残差

$$
r=\tau_{\mathrm{gt}}-\tau_{\mathrm{ref}}.
$$

如果预测时域包含 $T_f$ 个轨迹点，那么残差也包含 $T_f$ 个二维向量：

$$
r=\{r_1,r_2,\ldots,r_{T_f}\},
\qquad
r_t=(r_t^x,r_t^y).
$$

这个残差意味着，真实轨迹相对于原来运动趋势，发生的纵向和横向修正

**惯性参考扰动**

`ResAD` 还会对当前速度施加随机扰动，从而令它拥有多模态能力。这种方式还能增强模型对 GPS 或 IMU 等状态估计的鲁棒性。第 $k$ 个扰动向量采样自零均值高斯分布：

$$
\delta v_k\sim\mathcal N(0,\Sigma),
\quad
k=1,\ldots,K,
$$

其中$\Sigma= \operatorname{diag} \left( \sigma_{v_x}^2,\sigma_{v_y}^2 \right)$。两个方差分别控制纵向和横向速度的探索范围。

扰动后的初始速度为$v'_{0,k}$，把每个出数独代入同一个匀速模型，就得到 $K$ 条惯性参考$
\{\tau_{\mathrm{ref},k}\}_{k=1}^{K}$

训练时，同一条人类驾驶轨迹分别减去这些参考，得到不同的监督残差：

$$
r_k=\tau_{\mathrm{gt}}-\tau_{\mathrm{ref},k}.
$$

真实轨迹只有一条，但是**它在不同参考下具有不同的残差表**示，因此网络必须知道当前残差究竟相对于哪一条参考。为此，作者把每条惯性参考转换成独有的**位置编码**

**残差归一化**

仅使用 $r=\tau_{\mathrm{gt}}-\tau_{\mathrm{ref}}$，可以消除大部分默认运动造成的均值漂移，但残差本身仍然存在尺度差异。为此，作者提出 Point-wise Residual Normalization，也就是 `PRNorm`。它分别处理残差的 $x$ 和 $y$ 分量。对于维度 $d \in \{x,y\}$，作者在整个训练集上统计：

$$
r_{\min}^d=\min_{j,t}r_{j,t}^d,
\qquad
r_{\max}^d=\max_{j,t}r_{j,t}^d,
$$

其中 $j$ 遍历训练轨迹，$t$ 遍历所有时间步。因此，这两个极值描述了训练集中残差在对应坐标方向上的整体范围。随后，每个轨迹点的每个坐标分量都被映射到 $[-\gamma,\gamma]$ 附近：

$$
\widetilde r_t^d
=
2\gamma
\left(
\frac{r_t^d-r_{\min}^d}
{r_{\max}^d-r_{\min}^d+\varepsilon_0}
\right)
-\gamma
$$

分母中的 $\varepsilon_0$ 用来避免数值不稳定。整个过程可以表达为

$$
\widetilde r=\operatorname{PRNorm}(r).
$$

在恢复轨迹时，则要进行反变换：

$$
r=\operatorname{De\text{-}PRNorm}(\widetilde r)
$$

> 残差极值可以在训练前计算并保存，推理时直接使用

**扩散训练**

完成归一化后，向其中加入噪声：

$$
z_k^{(i)}
=
\sqrt{\bar\alpha_i}\,\widetilde r_k
+
\sqrt{1-\bar\alpha_i}\,\epsilon,
\qquad
\epsilon\sim\mathcal N(0,I)
$$

扩散解码器接收这一组带噪残差，在条件 $c$ 的指导下恢复干净目标：

$$
\{\widehat r_k\}_{k=1}^{K}
=
f_\theta
\left(
\{z_k^{(i)}\}_{k=1}^{K},c
\right)
$$

条件 $c$ 包含编码器提取的场景查询特征、扩散时间步嵌入，以及每条惯性参考对应的编码

训练损失写成各候选残差重建损失之和：

$$
\mathcal L_{\mathrm{diff}}
=
\sum_{k=1}^{K}
\mathcal L_{\mathrm{rec}}
\left(
\widehat r_k,r_k
\right)
$$

其中 $\mathcal L_{\mathrm{rec}}$ 可以采用 L1 损失或均方误差

**推理**

推理阶段使用 `DDIM`，从高斯噪声出发，仅通过两次去噪得到残差预测。将预测结果反归一化后，再加回各自对应的惯性参考，于是得到一组多模态候选轨迹：

$$
\{\widehat\tau_k\}_{k=1}^{K_{\mathrm{infer}}}
$$

### 3.3 多模态轨迹排序器

3.2 节解决的是“怎样生成多条候选轨迹”，3.3 节则解决随之而来的问题：**这些候选中，最终应该执行哪一条？** 扩散模型的训练目标主要是恢复残差、拟合人类驾驶轨迹，但“接近人类轨迹”并不完全等于“碰撞风险低、没有驶出道路、乘坐舒适且路线进展合理”。因此，生成器之后还需要一个面向规划质量的评价模块，这就是 Multimodal Trajectory Ranker。


生成多条候选轨迹后需要选择一条作为执行轨迹，因此提出了`Ranker` 作为轨迹评价器

## 候选轨迹如何结合场景信息？

设规划模块生成了一组候选轨迹 $v_k$，这些候选首先经过位置编码，以保留各个点的位置、顺序和时间结构

$$
V=\operatorname{PosEmb}(v_k).
$$

随后，候选轨迹特征作为 Query，环境编码 $E_{\mathrm{env}}$ 作为 Key 和 Value，送入 Transformer：

$$
V'
=
\operatorname{Transformer}
\left(
Q=V,\,
K=E_{\mathrm{env}},\,
V=E_{\mathrm{env}}
\right)+E
$$

公式最后的 $E$ 表示自车状态特征，使评价过程同时考虑自车当前运动状态。接下来，一组 `MLP` 头分别预测不同规划指标的得分

$$
\left\{
\widehat S_i^m
\mid i=1,\ldots,k
\right\}_{m=1}^{|M|}
$$

其中，$i$ 表示第 $i$ 条候选轨迹，$m$ 表示第 $m$ 项评价指标

- 对于 NAVSIM v1，指标包括无责任碰撞、可行驶区域合规、碰撞时间、舒适性和自车进展等
- 对于 NAVSIM v2，还会加入行驶方向合规、交通灯合规、车道保持和扩展舒适性等指标

> 有了这些指标便可以通过规则计算分数真值

`Ranker` 采用的损失函数为

$$
\mathcal{L}_{\mathrm{ranker}}= - \sum_{i=1}^{k} y_{i} \log \left(\hat{\mathcal{S}}_{i}^{i m}\right)+\sum_{m, i} \mathrm{BCE}\left(S_{i}^{m}, \hat{\mathcal{S}}_{i}^{m}\right)
$$

其中的系数为

$$
y_i
=
\frac{
\exp\!\left[-(\tau_{\mathrm{gt}}-\widehat\tau_i)^2\right]
}{
\sum_{j=1}^{k}
\exp\!\left[-(\tau_{\mathrm{gt}}-\widehat\tau_j)^2\right]
}
$$

这相当于在所有候选上构造了一个软标签分布：候选越接近真实轨迹，指数项越大

- 第一项期待候选轨迹接近专家轨迹
- 第二项期待`Ranker`输出的分数接近规则获得的分数真值，相当于把规则化规划器的评价知识蒸馏进`Ranker`

推理阶段，`Ranker` 对每条候选分别预测各项规划指标，然后按照指标的重要性形成综合分数，最终选择得分最高者

$$
i^*
=
\arg\max_i
\operatorname{WeightedScore}
\left(
\{\widehat S_i^m\}_{m\in M}
\right)
$$
