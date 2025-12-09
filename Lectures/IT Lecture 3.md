# 离散信息源的熵 Entropy
## 离散信息源的熵 Entropy of Discrete Info. Source
### 定义
- 模型：

$$
\begin{pmatrix} X \\ p(X) \\ I(X) \end{pmatrix} = \begin{pmatrix} a_1 & \dots & a_i & \dots & a_n \\ p(a_1) & \dots & p(a_i) & \dots & p(a_n) \\ I(a_1) & \dots & I(a_i) & \dots & I(a_n) \end{pmatrix}
$$

- **定义**：熵被定义为离散信源发送的所有可能消息的**平均自信息**。

- 公式：

$$
H(X) = \sum_{i=1}^{n} p(a_i) \cdot I(a_i) = -\sum_{i=1}^{n} p(a_i) \log_2 p(a_i)
$$

### 熵的实际含义
![](../Assets/Pasted%20image%2020251209210847.png)
- **图表**：展示了方差 (Variance)、偏差 (Deviation) 和熵 (Entropy) 随概率变化的曲线对比。 
- **熵 $H(X)$ 代表了**：
1. 每条消息携带的**平均信息量** (Average information)。 
2. 信源的**平均不确定性** (Average uncertainty)。 
3. 随机变量的**随机性** (Randomness)，类似于方差和标准差。

相较于方差和偏差这两个描述数据的参数，熵只看概率分布 $\{p_i\}$ ，**与符号怎么标号无关**，非常适合描述“消息有多不可预测”。

## 条件与联合熵 Conditional and Joint Entropy
### 联合熵 Joint Entropy
- **数学模型**：联合离散信源 XY

$$
\begin{pmatrix} XY \\ P(XY) \end{pmatrix} = \begin{pmatrix} a_1 b_1, & \dots & a_n b_m \\ p(a_1 b_1), & \dots & p(a_n b_m) \end{pmatrix}
$$

- **定义**：联合熵定义为联合信源 XY 发送的每一条联合消息 $a_i b_j$ 所携带信息的期望值。 
- 公式：

$$
H(XY) = E[I(a_i b_j)] = -\sum_{j=1}^{m}\sum_{i=1}^{n} p(a_i b_j) \log_2 p(a_i b_j)
$$

### 条件熵 - 损失熵 Loss Entropy
- **定义**：给定信宿（接收端）Y 的情况下，信源 X 的条件熵 $H(X|Y)$ 可以表示为： 35
- 公式：

$$
H(X|Y) = E[I(a_i|b_j)] = \sum_{j=1}^{m}\sum_{i=1}^{n} p(a_i b_j) I(a_i|b_j)
$$

$$
= -\sum_{j=1}^{m}\sum_{i=1}^{n} p(a_i b_j) \log_2 p(a_i|b_j)
$$

- **物理意义**：信道疑义度 (Channel Equivocation)，即**损失熵**。

### 条件熵 - 噪声熵 (Noise Entropy)
- **定义**：给定信源 X 的情况下，信宿 Y 的条件熵 $H(Y|X)$ 可以表示为： 38
- 公式：

$$
H(Y|X) = E[I(b_j|a_i)] = \sum_{j=1}^{m}\sum_{i=1}^{n} p(a_i b_j) I(b_j|a_i)
$$

$$
= -\sum_{j=1}^{m}\sum_{i=1}^{n} p(a_i b_j) \log_2 p(b_j|a_i)
$$

- **物理意义**：**噪声熵**。

### 性质
- **非负性 (Non-negative)**：信源的熵是所有可能消息携带信息的期望值。由于自信息是非负的，所以熵也是非负的。 
- **对称性 (Symmetric)**：在计算过程中改变消息概率的顺序不会改变熵的值。
	- $H(X)$ 仅取决于信源的整体统计特性，而不依赖于特定的消息或消息的具体取值。
- **确定性 (Certainty)**：如果信源产生某条消息的概率为 1，则其熵为 0。
	- 这是一个确定性信源，其不确定性为 0。
	- $H(1, 0) = H(1, 0, \dots, 0) = 0$ 

## 熵的性质 Properties of Entropy
### 离散信源的最大熵
- 定理：一个可能产生 $n$ 种消息的信源 X，其熵应满足以下不等式：

$$
H(X) \le \log_2 n
$$

- **条件**：当信源 X 以**等概率**产生所有 $n$ 条消息时，等号成立。 
- **证明**：利用自然对数的性质 $\ln x \le x - 1$ ($x > 0$)，当 $x=1$ 时等号成立。 
- **图示**：展示了 $x-1$ 与 $\ln x$ 的函数图像，以及熵函数 $H(p)$ 在 $p=0.5$ 时取最大值的图像。
- ![](../Assets/Pasted%20image%2020251209212246.png)

### 熵的扩展性 The Entropy is Extendable
- **定义**：信源 X 产生 $n$ 种可能消息，而信源 Y 产生 $(n+1)$ 种消息。
- 如果 Y 产生的某条消息概率趋近于 0，而其他消息的概率与 X 产生的概率几乎相同，则 Y 的熵与 X 的熵相同：

$$
\lim_{\epsilon \to 0} H_{n+1}[p(a_1), \dots, p(a_n)-\epsilon, p(a_{n+1})=\epsilon] = H_n[p(a_1), \dots, p(a_n)]
$$

- **原因**：因为 $\lim_{\epsilon \to 0} \epsilon \log_2 \epsilon = 0$。 
- **尽管小概率消息携带很高的信息量，但它对信源熵（平均信息量）的贡献很小。** 

### 熵的可加性 The Entropy is Additive
- 给定两个随机信源 X 和 Y，它们的联合熵、各自的熵和条件熵满足以下等式：

$$
H(XY) = H(X) + H(Y|X)
$$

$$
H(XY) = H(Y) + H(X|Y)
$$

- 当信源 X 和 Y 相互独立时，它们的联合熵等于各自熵的和：

$$
H(XY) = H(X) + H(Y)
$$

### 熵的极值性 Extremum of the Entropy
- 对于任意一对随机信源 X 和 Y，以下不等式成立：

$$
H(X|Y) \le H(X)
$$

- 这表明：**条件熵低于（或等于）无条件熵**。即，知道 Y 的信息会降低（或不改变） X 的不确定性。
- 另外提到一个性质：对于任意概率分布 $\{p(a_i)\}$，如果用另一个概率分布 $\{p(b_i)\}$ 的自信息来计算平均值，结果会大于其自身的熵（吉布斯不等式相关概念）：

$$
-\sum p(a_i) \log_2 p(a_i) \le -\sum p(a_i) \log_2 p(b_i)
$$

### 熵的凹性 Concavity of the Entropy
- **凹函数定义**：对于多变量函数 $f(X)$，如果满足 $f[\alpha X + (1-\alpha)Y] \ge \alpha f(X) + (1-\alpha)f(Y)$，则该函数为凹函数。 
- **熵是凹函数**：对于一对概率向量 $P$ 和 $Q$，以下不等式成立：

$$
H[\alpha P + (1-\alpha)Q] \ge \alpha H(P) + (1-\alpha)H(Q)
$$

- **图示**：展示了凹函数的几何形状。 
![](../Assets/Pasted%20image%2020251209213047.png)

### 熵的凸性 (Convexity of the Entropy)
_(注：数学上通常称为凹性，但在优化问题中有时通过取负号利用凸性求解)_
- 应用：利用熵的凸性（凹性）证明离散信源的最大熵。

$$H(X) \le \log_2 n$$

