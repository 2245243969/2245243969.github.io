---
title: 线性探针
date: 2026-12-14
category: 概念理解
summary: 三种用途：信息检测、信息定位、方向提取。
draft: false
---

## 三种用途

① 信息检测：隐藏状态能否线性预测某个属性？

② 信息定位：哪一层的隐藏状态具有更强的线性预测能力？

③ 方向提取：隐藏空间中哪个方向具有区分该属性的能力？

## 线性探针的数学定义

已有一个训练好的神经网络：

$$
f_\theta:\mathcal{X}\to\mathcal{Y}
$$

对于一个有 $L$ 层的神经网络，有：

$$
f_\theta=f_L\circ f_{L-1}\circ\cdots\circ f_2\circ f_1
$$

将从输入到第 $\ell$ 层的整个计算过程记为：

$$
\Phi_\ell(x)=(f_\ell\circ\cdots\circ f_1\circ E)(x)
$$

$E$ 为输入的嵌入映射。

假设已经选取了我们要研究的词元位置，有：

$$
h_\ell=\Phi_\ell(x)\in\mathbb{R}^d
$$

称 $h_\ell$ 为输入 $x$ 在第 $\ell$ 层的隐藏表示。而

$$
\Phi_\ell:\mathcal{X}\to\mathbb{R}^d
$$

称为表示映射。

线性探针所研究的对象就是这个映射产生的表示。

对于输入空间 $\mathcal{X}$，假设我们关心输入 $x$ 所具有的某种属性，记为：

$$
a:\mathcal{X}\to\mathcal{Z}
$$

其中，$\mathcal{X}$ 为输入空间，$\mathcal{Z}$ 为属性空间，$a$ 为属性映射。

对于任意输入 $x\in\mathcal{X}$，记：

$$
z=a(x)
$$

称 $z$ 为输入 $x$ 对应的属性标签。

这里我们需要注意，原始神经网络有自己的任务映射：

$$
f_\theta:\mathcal{X}\to\mathcal{Y}
$$

但我们所研究的属性具有另一个映射：

$$
a:\mathcal{X}\to\mathcal{Z}
$$

这两个映射可以是完全不同的。例如，一个大语言模型的原始任务是预测下一个词元，而我们所研究的属性是输入陈述的真假性。

所以，对于输入 $x$，我们现在有两个数学对象：

$$
\begin{cases}
h_\ell=\Phi_\ell(x)\in\mathbb{R}^d\\
z=a(x)\in\mathcal{Z}
\end{cases}
$$

线性探针所研究的核心问题就是 $h_\ell$ 和 $z$ 的关系。

输入 $x$ 可以通过映射 $\Phi_\ell$ 得到隐藏表示 $h_\ell$，所以我们可以自然地提出问题：能否只用 $h_\ell$，恢复或预测输入 $x$ 所具有的属性 $z$？

我们要研究是否存在一个映射：

$$
g_\ell:\mathbb{R}^d\to\mathcal{Z}
$$

使得：

$$
g_\ell(h_\ell)\approx z
$$

也就是说：

$$
g_\ell(\Phi_\ell(x))\approx a(x)
$$

我们可以画出一张映射关系图：

$$
\begin{array}{c}
\mathcal{X}\;\xrightarrow{\quad\Phi_\ell\quad}\;\mathbb{R}^d\\[1pt]
{\scriptstyle a}\,{\Large\searrow}\quad{\Large\swarrow}\,{\scriptstyle g_\ell}\\[2pt]
\mathcal{Z}
\end{array}
$$

我们把映射 $g_\ell$ 称为探针，也可称为读出映射。

$g_\ell$ 可以很复杂，它可以是任意复杂的函数。原始神经网络的隐藏表示中的属性信息可能很复杂，但不对 $g_\ell$ 加以限制的话，强大的 $g_\ell$ 可能通过自身的能力将属性信息提取出来，甚至记住训练样本。这会让我们难以判断属性信息在原始隐藏表示中读取的难易程度，所以我们要限制 $g_\ell$ 的能力。

线性探针就此应运而生。

## 线性探针

考虑一个最简单的二元属性：

$$
a:\mathcal{X}\to\{0,1\}
$$

对于第 $\ell$ 层的 $h_\ell$：

$$
h_\ell=\Phi_\ell(x)\in\mathbb{R}^d
$$

定义一个仿射打分函数 $s_\ell:\mathbb{R}^d\to\mathbb{R}$，满足：

$$
s_\ell(h_\ell)=w_\ell^T h_\ell+b_\ell
$$

其中，$w_\ell\in\mathbb{R}^d$，$b_\ell\in\mathbb{R}$，分别称为线性探针的权重和偏置。

将 $s_\ell(h_\ell)$ 展开，有：

$$
s_\ell(h_\ell)=\sum_{j=1}^d w_{\ell,j}h_{\ell,j}+b_\ell
$$

进一步定义分类映射：

$$
\begin{aligned}
g_\ell(h_\ell)&=\begin{cases}
1,&w_\ell^T h_\ell+b_\ell\geq 0\\
0,&w_\ell^T h_\ell+b_\ell<0
\end{cases}\\[4pt]
&=\mathbf{1}[w_\ell^T h_\ell+b_\ell\geq 0]
\end{aligned}
$$

将表示映射代入其中，有：

$$
\hat z=\mathbf{1}[w_\ell^T\Phi_\ell(x)+b_\ell\geq 0]
$$

现在，我们可以把原来的问题

$$
g_\ell(\Phi_\ell(x))\approx a(x)
$$

转化为一个更具体的数学问题：是否存在一个固定的向量 $w_\ell$ 和标量 $b_\ell$，使得对于来自目标数据分布的输入 $x$，有：

$$
a(x)\approx\mathbf{1}[w_\ell^T\Phi_\ell(x)+b_\ell\geq 0]
$$

这就是二分类线性探针所研究的问题。

现在，我们需要解决如何找到映射 $g_\ell$ 的问题。

考虑一个包含 $N$ 个样本的带标签数据集：

$$
D=\{(x_i,z_i)\}_{i=1}^{N},\quad z_i=a(x_i)
$$

用一个训练好的神经网络的表示映射 $\Phi_\ell$，对所有输入样本进行映射：

$$
h_\ell^{(i)}=\Phi_\ell(x_i)
$$

现在，我们可以得到一个新的数据集：

$$
D_\ell=\{(h_\ell^{(i)},z_i)\}_{i=1}^{N}
$$

我们把这个数据集称为探针数据集。

之后将神经网络的参数 $\theta$ 冻结，仅优化 $w_\ell$ 和 $b_\ell$。定义优化目标为：

$$
\small\begin{aligned}
&(w_\ell^*,b_\ell^*)\\
&=\operatorname*{arg\,min}_{w_\ell,b_\ell}\frac{1}{N}
\sum_{i=1}^{N}L\bigl(w_\ell^T\Phi_\ell(x_i)+b_\ell,z_i\bigr)
\end{aligned}
$$

## 我们还可以从几何上理解线性探针

前文的打分函数为 $s_\ell(h)=w_\ell^T h+b_\ell$。令

$$
w_\ell^T h+b_\ell=0
$$

则在隐藏表示空间 $\mathbb{R}^d$ 中定义了一个超平面：

$$
H_\ell=\{h\in\mathbb{R}^d\mid w_\ell^T h+b_\ell=0\}
$$

当 $w_\ell\neq 0$ 时，该超平面将整个隐藏空间划分为两个半空间：

$$
\begin{aligned}
H_\ell^+&=\{h\mid w_\ell^T h+b_\ell>0\}\\
H_\ell^-&=\{h\mid w_\ell^T h+b_\ell<0\}
\end{aligned}
$$

$H_\ell^+$ 和 $H_\ell^-$ 分别对应两种不同属性的预测区域，而权重向量 $w_\ell$ 恰好是该超平面的法向量。

单位化 $w_\ell$，得到

$$
v_\ell=\frac{w_\ell}{\lVert w_\ell\rVert_2}
$$

则 $v_\ell^T h_\ell$ 表示隐藏表示 $h_\ell$ 在方向 $v_\ell$ 上的标量投影。我们此时可以重写分类条件：

$$
v_\ell^T h_\ell\geq-\frac{b_\ell}{\lVert w_\ell\rVert_2}
$$

记

$$
\tau_\ell=-\frac{b_\ell}{\lVert w_\ell\rVert_2}
$$

则有：

$$
g_\ell(h_\ell)=\mathbf{1}[v_\ell^T h_\ell\geq\tau_\ell]
$$

这给出了线性探针的另一种等价理解，即训练一个二分类线性探针，在几何上等价于寻找一个方向和一个分类阈值。$v_\ell$ 决定沿着哪个方向观察 $h_\ell$，$\tau_\ell$ 决定在该方向的什么位置区分两种属性。

## 线性探针的评估

现在我们通过优化算法找到了一个线性映射，但要如何量化它的好坏？

为了解决这个问题，在此引入线性可提取性。

假设输入 $x$ 服从某个分布：

$$
x\sim P
$$

对于任意一组参数 $w,b$，定义其分类准确率为：

$$
A_\ell(w,b)=\mathbb{P}_{x\sim P}\bigl(g_{w,b}(\Phi_\ell(x))=a(x)\bigr)
$$

但不同的 $(w,b)$ 组合可以得到不同的准确率。所以我们需要弄清楚，在所有可能的 $(w,b)$ 组合中，最好的线性探针可以达到什么程度。于是我们可以给出一个理论定义：

$$
A_\ell^*=\sup_{w,b}\mathbb{P}_{x\sim P}\bigl(g_{w,b}(\Phi_\ell(x))=a(x)\bigr)
$$

将二分类线性探针的具体形式代入，有：

$$
\small A_\ell^*\!=\!\sup_{w,b}\mathbb{P}_{x\sim P}\!\bigl(
\mathbf{1}[w^T\Phi_\ell(x)\!+\!b\geq 0]\!=\!a(x)\bigr)
$$

将 $A_\ell^*$ 称为该属性在第 $\ell$ 层隐藏表示上的最优线性分类准确率，并用它来刻画线性可提取程度。

但在实际情况下，我们无法直接知道真实的数据分布 $P$，所以我们要用有限的数据样本估计。

我们将已有的数据分成三份，分别为训练集、验证集和测试集。

### 第一步：使用训练集找到线性映射

$$
\small\begin{aligned}
&(\hat w_\ell,\hat b_\ell)\\
&=\operatorname*{arg\,min}_{w,b}\frac{1}{N_{\text{训练}}}
\sum_{i=1}^{N_{\text{训练}}}L\bigl(w^T h_\ell^{(i)}+b,z_i\bigr)
\end{aligned}
$$

训练完成后，我们可以得到一个确定的线性探针：

$$
\hat g_\ell(h)=\mathbf{1}[\hat w_\ell^T h+\hat b_\ell\geq 0]
$$

### 第二步：使用测试集进行评估

定义测试集准确率：

$$
\hat A_\ell=\frac{1}{N_{\text{测试}}}\sum_{i=1}^{N_{\text{测试}}}
\mathbf{1}\bigl[\hat g_\ell(h_\ell^{(i)})=z_i\bigr]
$$

$\hat A_\ell$ 就是我们判断线性映射好坏的主要依据。
