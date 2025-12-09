# 多符号离散平稳信源 Multi-Symbol Discrete Stationary Information Source
## **多符号信源** Multi-Symbol Information Source
**定义**：信源通常输出一系列随机符号。这些符号之间在统计上是相互关联的。 
- 这些随机符号的序列可以表示为：... $X=X_{1}$, $X_{2}$, $X_{3}$, ... 
- 在一般情况下，不同时刻的随机符号 $X_{i}$ 和 $X_{i+r}$ 具有不同的统计特性。

### 平稳信源 Stationary Information Source
**定义**：假设在随机向量 X 中，任意维度的随机变量的联合概率不随时间变化。
- 即：**概率分布与时间无关**。这就是多符号离散平稳信源的定义。

### 一维和二维平稳信源
**一维平稳信源**：给定一个随机变量序列 $X=X_{1}X_{2}\cdot\cdot\cdot X_{N}$，在任何时刻发送的随机符号具有相同的概率分布： 
- $P(X_{i}=a_{1})=P(X_{j}=a_{1})=p(a_{1})$
- $P(X_{i}=a_{n})=P(X_{j}=a_{n})=p(a_{n})$ 
- 该信源在任何时刻都以 $\{p(a_{1}),\cdot\cdot\cdot,p(a_{n})\}$ 的概率发送符号。 

**二维平稳信源**：信源的一维和二维概率都与时间无关。
- $P(X_{i}X_{i+1})=P(X_{j}X_{j+1}), \forall i,j \in Z, i \ne j$ 

### 离散平稳信源
**定义**：如果离散信源 X 的任意维概率分布都与时间无关，即对于任意时刻对 $i$ 和 $j$，满足以下等式： 
- $P(X_{i})=P(X_{j})$ (时刻 $i$ 产生单个符号的概率分布与时刻 $j$ 产生的符号相同)
- $P(X_{i}X_{i+1})=P(X_{j}X_{j+1})$
- ...
- $P(X_{i}X_{i+1}\cdot\cdot\cdot X_{i+N})=P(X_{j}X_{j+1}\cdot\cdot\cdot X_{j+N})$ 

**这就是离散平稳信源。**
#### 数学模型
- 单符号离散信源的数学模型是：

$$
\begin{pmatrix} X \\ P(X) \end{pmatrix} = \begin{pmatrix} a_1 & \dots & a_n \\ p(a_1) & \dots & p(a_n) \end{pmatrix}, \sum p(a_i)=1
$$ 
- 多符号离散信源是 $X=X_{1}X_{2}\cdot\cdot\cdot X_{N}$，其中 $X_{k} \in \{a_{1}, \dots, a_{n}\}$。其数学模型是：

$$
\begin{pmatrix} X \\ P(X) \end{pmatrix} = \begin{pmatrix} \alpha_1 & \dots & \alpha_{n^N} \\ p(\alpha_1) & \dots & p(\alpha_{n^N}) \end{pmatrix}
$$ 

- 其中 $\alpha_{i}=(a_{i_{1}},\cdot\cdot\cdot,a_{i_{N}})$。多符号消息 $\alpha_{i}$ 被发送的概率是 $p(\alpha_{i}) = p(a_{i_{1}}a_{i_{2}}\cdot\cdot\cdot a_{i_{N}})$。 
- 所有概率满足以下约束：所有可能序列的概率之和为 1。 
## **无记忆信源** Memoryless Information Source
对于任意时刻 $i$，如果平稳离散信源产生的多符号消息的概率满足以下等式：

$$
P(X_{i}X_{i+1}\cdot\cdot\cdot X_{i+m})=P(X_{i})P(X_{i+1})\cdot\cdot\cdot P(X_{i+m})
$$

这表明该消息中的符号之间具有**独立性**。这就是无记忆信源。 

**例子**：
- $X \in \{0,1\}$ 是单符号二进制信源。以 X 独立产生的两个符号作为一条消息，我们得到一个离散平稳无记忆信源 $X=X^{2} \in \{00, 01, 10, 11\}$，这被视为 X 的 **2次扩展信源**。 
- 以 X 独立产生的三个符号作为一条消息，我们得到 $X=X^{3} \in \{000, 001, ..., 111\}$，视为 X 的 **3次扩展信源**。 

### N次扩展信源 Expanded Source of Order N
#### 定义
其 N次扩展无记忆信源 $X^{N}$ 的数学模型为：

$$
\begin{pmatrix} X^N \\ P(X^N) \end{pmatrix} = \begin{pmatrix} \alpha_1 & \dots & \alpha_{n^N} \\ p(\alpha_1) & \dots & p(\alpha_{n^N}) \end{pmatrix}$$

- 其中每条消息 $\alpha_{i}$ 包含由 X 产生的 N 个独立符号。
- 由于 $X^{N}$ 是无记忆的，多符号消息 $\alpha_{i}=(a_{i_{1}},\cdot\cdot\cdot,a_{i_{N}})$ 被发送的概率表示为：

$$p(\alpha_{i})=p(a_{i_{1}})p(a_{i_{2}})\cdot\cdot\cdot p(a_{i_{N}})$$ 
#### 扩展信源的熵
N次扩展信源 $X=X^{N}$ 的熵为：

$$
H(X)=H(X^{N})=-\sum_{X^{N}}P(X)\log_{2}P(X) = -\sum_{X^{N}}p(\alpha_{i})\log_{2}p(\alpha_{i})
$$ 
- **结论**：扩展信源的熵与单符号信源的熵满足等式：**$H(X^{N})=NH(X)$**。 
- **证明**：利用熵的定义和扩展信源的无记忆特性（独立性）。 
- **意义**：扩展信源的熵可以直接由其对应的单符号信源获得。扩展信源的熵是多符号消息所携带的平均信息量。 

## **有记忆信源** Memory Information Source
离散平稳有记忆信源发送的符号在统计上是**相互关联**的。 
这种统计相关性可以用以下两种方式表示：
1. 对于 N 维离散平稳有记忆信源 X，其符号间的相关性可以由它们的**联合概率** $p(\alpha_{i})=p(a_{i_{1}}a_{i_{2}}\cdot\cdot\cdot a_{i_{N}})$ 表示。 
2. 符号间的相关性也可以由它们的**条件概率**表示。

- 例如，如果信源发送了符号序列 $\{a_{i_{1}},\cdot\cdot\cdot,a_{i_{m}}\}$，在时刻 $i_{m+1}$ 发送符号 $a_{i_{m+1}}$ 的概率是 $p(a_{i_{m+1}}/a_{i_{1}},\cdot\cdot\cdot,a_{i_{m}})$。 

**马尔可夫信源 Markov info source**：信源发送的一个符号仅与之前的 m 个符号相关。这被称为具有记忆长度 m 的马尔可夫信源。 

### 二维离散有记忆信源
#### 定义
假设一对单符号离散信源 $X_{1}$ 和 $X_{2}$ 发送取自 $\{a_{1},\cdot\cdot\cdot,a_{n}\}$ 的符号，生成的二维离散平稳有记忆信源 $X=X_{1}X_{2}$ 发送从所有可能的两个符号组合中选择的双符号消息。 
- 双符号消息可表示为 $\alpha_{i}=(a_{i_{1}}a_{i_{2}})$。
- X 的数学模型为：

$$
\begin{pmatrix}
X \\[2pt]
P(X)
\end{pmatrix}
=
\begin{pmatrix}
a_1,\, a_2,\, \cdots,\, a_{n^2} \\
p(a_1),\, p(a_2),\, \cdots,\, p(a_{n^2})
\end{pmatrix}
$$

- 其中 $\{p(\alpha_{i})=p(a_{i_{1}}a_{i_{2}})\}$ 构成一个完整的概率空间。 
#### 二维信源的性质
二维信源 X 的熵计算如下：

$$
H(X)=H(X_{1}X_{2})=H(X_{1})+H(X_{2}/X_{1})
$$
 
- **情况 1：独立**。当随机符号 $X_{1}$ 和 $X_{2}$ 相互独立时：

$$
H(X)=H(X_{1}X_{2})=H(X_{1})+H(X_{2})
$$

- **情况 2：独立同分布 (i.i.d)**。当 $X_{1}$ 和 $X_{2}$ 独立同分布时，二维信源 X 简化为 X 的 2 次扩展信源：

$$
H(X)=H(X^{2})=2H(X)
$$

- **情况 3：有记忆**。二维有记忆信源的熵不高于对应无记忆信源的熵之和，即：

$$
H(X_{1}X_{2}) \le H(X_{1})+H(X_{2})
$$ 

### N维离散有记忆信源
#### 回顾 (Review)
给定两个随机信源 X 和 Y，它们的联合熵、独立熵和条件熵满足以下等式（熵的可加性）： 

$$
H(XY)=H(X)+H(Y/X)
$$

$$
H(XY)=H(Y)+H(X/Y)
$$

- **证明**：利用熵、条件熵和联合熵的定义以及随机变量的概率性质证明。 
- 当信源 X 和 Y 相互独立时：$H(XY)=H(X)+H(Y)$ 

### N维离散有记忆信源
- 链式法则 (Chain rule)：N维离散有记忆信源 X 的熵是不同阶条件熵的总和：

$$
H(X)=H(X_{1})+H(X_{2}/X_{1})+\cdot\cdot\cdot+H(X_{N}/X_{1}X_{2}\cdot\cdot\cdot X_{N-1})
$$

- 平稳性：N维离散有记忆信源 X 的条件熵是维度 N 的非递增函数，即：

$$
H(X_{N}/X_{1}\cdot\cdot\cdot X_{N-1}) \le H(X_{N}/X_{2}\cdot\cdot\cdot X_{N-1}) = H(X_{N-1}/X_{1}\cdot\cdot\cdot X_{N-2})
$$ 
(注：这意味着利用更多的历史信息通常会降低或维持当前符号的不确定性)

- 例如当 $N=3$ 时：$H(X_{3}/X_{1}X_{2}) \le H(X_{3}/X_{2}) = H(X_{2}/X_{1})$。
- 通常，这种非递增性可表示为：

$$
H(X_{N}/X_{1}\cdot\cdot\cdot) \le \dots \le H(X_{2}/X_{1}) \le H(X_{1})
$$

### 熵率与极限熵 Entropy Rate and Entropy limit
N维离散信源的熵 $H(X)=H(X_{1}\cdot\cdot\cdot X_{N})$ 量化了包含 N 个符号的消息所携带的信息。

- 熵率：信源 X 发送的单个符号平均携带的信息量为：

$$
H_{N}(X)=\frac{1}{N}H(X_{1}X_{2}\cdot\cdot\cdot X_{N})
$$

- 极限熵：当维度 N 趋于无穷大时，我们得到单个符号的极限熵：

$$
H_{\infty}(X)=\lim_{N\rightarrow\infty}\frac{1}{N}H(X_{1}X_{2}\cdot\cdot\cdot X_{N})
$$

-实际信源符号间的相关性不限于 N 维，而是无限维的。极限熵准确地量化了单个符号携带的信息。 

- 当信源是平稳的，极限熵为：

$$
H_{\infty}(X)=\lim_{N\rightarrow\infty}H_{N}(X)=\lim_{N\rightarrow\infty}H(X_{N}/X_{1}X_{2}\cdot\cdot\cdot X_{N-1})
$$
