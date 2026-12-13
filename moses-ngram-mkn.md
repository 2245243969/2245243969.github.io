---
title: Moses 的 n-grams 语言模型
date: 2026-12-12
category: 概念理解
summary: n-grams 语言模型用的是插值式 modified Kneser-Ney 平滑。
draft: false
---

n-grams 语言模型用的是插值式 modified Kneser-Ney 平滑。

## 1. 从滑动窗口得到原始概率

$h$ 表示前面的历史，$w$ 表示要预测的 token，$c(hw)$ 表示 $h$ 后面紧跟 $w$ 在训练语料中出现了多少次。最直接的是最大似然估计：

$$
P_{\mathrm{MLE}}(w\mid h)=\frac{c(hw)}{\sum_v c(hw)}
$$

现在有的问题是，MLE 可很好地描述训练语料里的短语出现规律，但训练语料是有限的，一些合理的序列可能未被观察到。当 $c(hw)=0$ 时，$P_{\mathrm{MLE}}(w\mid h)=0$。由于整句概率是各位置条件概率的乘积，若有一个没有在训练 corpus 出现的序列，就会使整个句子的估计概率为 0。为缓解这种问题，需要采用插值式 modified Kneser-Ney 平滑，利用较短上下文的统计信息，为未见组合分配概率。

## 2. Modified Kneser-Ney 的核心公式

设 model 的最高阶为 $N$，当前阶为 $n$，阶为 n-gram 中 token 的个数 $n$。$h'$ 表示 $h$ 的最长真后缀（the longest proper suffix）。

if $h$ 是长度为 $n-1$ 的符号序列：

$$
\begin{aligned}
h &= w_{i-n+1}^{i-1} \\
  &= (w_{i-n+1},w_{i-n+2},\ldots,w_{i-1})
\end{aligned}
$$

则 $h'$ 为：

$$
\begin{aligned}
h' &\overset{\mathrm{def}}{=} w_{i-n+2}^{i-1} \\
   &= (w_{i-n+2},\ldots,w_{i-1})
\end{aligned}
$$

（其实就是 $h$ 的最后一个 token……）

插值式 MKN 的核心公式为：

$$
\begin{aligned}
& P_n(w\mid h) \\
&= \frac{\max\{C_{\mathrm{KN}}(hw)-D(C_{\mathrm{KN}}(hw)),0\}}{C_{\mathrm{KN}}(h)} \\
&\quad +\gamma(h)P_{n-1}(w\mid h')
\end{aligned}
$$

$C_{\mathrm{KN}}(\cdot)$ 为有效计数。

if $n=N$，则 $C_{\mathrm{KN}}(hw)=c(hw)$。

if $n<N$，则使用延续计数（continuation count），为 n-gram 所匹配的不同上下文的数量，即

$$
\begin{aligned}
C_{\mathrm{KN}}(hw)&=N_{1+}(\bullet\,hw) \\
&=\lvert\{x:c(xhw)>0\}\rvert
\end{aligned}
$$

其中，$\bullet$ 为延续占位符（continuation skip），占据 $hw$ 最左边的一个 token 位置，可以是任何词。$\lvert\bullet\rvert$ 是集合中元素的个数，这里表示不同前接词 $x$ 的个数。

$$
C_{\mathrm{KN}}(hw)=N_{1+}(\bullet\,hw)=\lvert\{x:c(xhw)>0\}\rvert
$$

其中 $N_{1+}(\cdot)$ 是一个计数算子，定义为在占位符 $\bullet$ 处，至少出现一次不同填充词的数量。下标 $1+$ 的含义是频率 $\geq 1$。$C_{\mathrm{KN}}(hw)$ 是 $hw$ 的延续计数，其为词汇表 $\Sigma$ 中那些能够作为 $hw$ 的前接词，并且使 $xhw$ 在 training corpus 中至少出现一次的不同 token $x$ 的个数。

$D(c)$ 为分段折扣。对计数 $1,2,3+$ 使用不同折扣。MKN 按 n-gram 的有效计数分段：

$$
D(c)=\begin{cases}
0,&c=0 \\
D_1,&c=1 \\
D_2,&c=2 \\
D_3,&c\geq 3
\end{cases}
$$

here，令 $Y=\dfrac{n_1}{n_1+2n_2}$，则

$$
\begin{cases}
D_1=1-2Y\dfrac{n_1}{n_2} \\[6pt]
D_2=2-3Y\dfrac{n_3}{n_2} \\[6pt]
D_{3+}=3-4Y\dfrac{n_4}{n_3}
\end{cases}
$$

$D_1,D_2,D_3$ 由 training corpus 上的 frequency-of-frequency 统计量 $n_1,n_2,n_3,n_4$ 估计。$n_r$ means 恰好出现 $r$ 次的 n-gram 类型数。

$u_n(w\mid h)$：当前阶的折扣贡献。

$$
\begin{aligned}
&u_n(w\mid h)\\
&=\frac{\max\{C_{\mathrm{KN}}(hw)-D(C_{\mathrm{KN}}(hw)),0\}}{C_{\mathrm{KN}}(h)}
\end{aligned}
$$

$\gamma(h)$：归一化后留给低阶的概率质量。

当前阶所有 $w$ 上的概率之和必须为 1：

$$
\sum_w P_n(w\mid h)=1
$$

有：

$$
\sum_w u_n(w\mid h)+\gamma(h)\sum_w P_{n-1}(w\mid h')=1
$$

而 $\sum_w P_{n-1}(w\mid h')=1$，低阶分布本身已经归一化。

则：

$$
\gamma(h)=1-\sum_w u_n(w\mid h)
$$

也就是说，$\gamma(h)$ 为当前阶折扣所释放的总概率质量。

## 3. 递归的边界条件

对于任意 $n\geq 2$，$h'$ 表示从 $h$ 中删去最左侧词后得到的后缀，则

$$
\begin{aligned}
&P_n(w\mid h)\\
&=\begin{cases}
\begin{aligned}
&u_n(w\mid h)\\
&\quad+\gamma(h)P_{n-1}(w\mid h'),
\end{aligned}&C_{\mathrm{KN}}(h)>0 \\[5pt]
P_{n-1}(w\mid h'),&C_{\mathrm{KN}}(h)=0
\end{cases}
\end{aligned}
$$

定义空历史 $\epsilon$ 下的一元概率，取零阶分布 $P_0(w)=1/|V|$，则

$$
P_1(w)=u_1(w\mid\epsilon)+\frac{\gamma(\epsilon)}{|V|}
$$

## 4. 由条件概率推出整句概率

设句子 $S$ 由 $T$ 个 token 依次组成，记为 $S=(w_1,\ldots,w_T)$，其中 $w_i$ 表示第 $i$ 个位置上的 token。记 $w_0=\langle s\rangle$ 为句首标记，$w_{T+1}=\langle /s\rangle$ 为句尾标记。由链式法则：

$$
\begin{aligned}
&P(w_1,\ldots,w_{T+1}\mid w_0) \\
&=\prod_{i=1}^{T+1}P(w_i\mid w_0,\ldots,w_{i-1})
\end{aligned}
$$

在最高阶为 $N$ 的 n-gram 模型中，每个位置最多保留最近 $N-1$ 个历史词，令

$$
\begin{aligned}
m_i&=\min(i,N-1),\\
h_i&=(w_{i-m},\ldots,w_{i-1})
\end{aligned}
$$

其中 $m_i=0$ 时取 $h_i=\epsilon$。由于历史长度为 $m_i$，该位置的条件概率由第 $m_i+1$ 阶模型给出，则完整的句子概率公式为：

$$
\begin{aligned}
&P_{\mathrm{LM}}(w_1,\ldots,w_T,\langle /s\rangle\mid\langle s\rangle) \\
&=\prod_{i=1}^{T+1}P_{m_i+1}(w_i\mid h_i)
\end{aligned}
$$
