# 离散信息源与自信息 Discrete Information Source and Self-Information

## 离散信息源 Discrete Information Source
### 定义与性质
- 信息源发出消息；信息由不确定 / 随机的消息所携带。
- 一个信息源可以用**随机变量或随机向量 random variable/vector** 来建模；信息源发出的每一个“消息”，就是这个随机变量 / 向量所取的一个**合法取值 legitimate values**。
- 离散信息源只发出**离散的消息 discrete messages**。该信息源能发出的消息种类是**有限个 finite choice**。因此，这个信息源在时间上发出的消息序列，可以看成一个只有有限个状态的随机序列。
- 例子：天气（晴、阴、雨、雪），足球比赛结果（胜、平、负）。
- 若离散信息源只涉及一个随机事件，可看作“**单符号信息源 single-symbol source**”；若涉及多个随机事件，则可看作“**多符号信息源 multi-symbol source”**。

**例** 天气
![](../Assets/Pasted%20image%2020251209203919.png)

### 离散信息源的数学模型

$$
\begin{pmatrix}
\text{Discrete Info. Source } X \\[4pt]
\text{Prob. Space } P(X)
\end{pmatrix}
=
\begin{pmatrix}
\text{Msg } a_1      & \cdots & \text{Msg } a_i      & \cdots & \text{Msg } a_n \\
\text{Prob. }p(a_1)  & \cdots & \text{Prob. }p(a_i)  & \cdots & \text{Prob. }p(a_n)
\end{pmatrix}
$$

- **信源发送消息，消息携带信息，消息是随机 randomly 和不确定 uncertain的。**
- 概率约束： $0 \le p(a_i) \le 1$ , $p(a_1)+ \dots +p(a_i)+ \dots p(a_n) = 1$ 。

### 离散随机变量 
- 随机变量 X 和 Y 的概率空间：

$$
\begin{aligned}
\begin{pmatrix}
X \\[2pt]
P(X)
\end{pmatrix}
&=
\begin{pmatrix}
a_1 & \cdots & a_i & \cdots & a_n \\
p(a_1) & \cdots & p(a_i) & \cdots & p(a_n)
\end{pmatrix},\\[6pt]
\begin{pmatrix}
Y \\[2pt]
P(Y)
\end{pmatrix}
&=
\begin{pmatrix}
b_1 & \cdots & b_i & \cdots & b_m \\
p(b_1) & \cdots & p(b_i) & \cdots & p(b_m)
\end{pmatrix}
\end{aligned}
$$

- **联合随机变量** $XY \in \{a_i b_j | i=1,\cdots,n; j=1,\cdots,m\}$，其概率表示为 $p(a_i b_j)$。 
- 当 X 和 Y **相互独立**时，它们的联合概率为 $p(a_i b_j) = p(a_i)p(b_j)$。 
- **条件概率**刻画了一对随机变量之间的内在关系。给定 $X=a_i$，则 $Y=b_j$ 的概率为 $p(b_j|a_i)$。 
- 概率、条件概率和联合概率应满足一系列约束和性质。

## 消息的自信息 Self-information of messages
**自信息** = “某个具体结果发生”这一件事本身所携带的信息量，用来度量这件事有多不确定 / 多让人惊讶。信息出现的概率越小代表其承载的信息量越大。 
### 信息的度量 Information Measurment
- 自信息集合 (Set of self-information)：
    对应每个消息 $a_i$ 的概率 $p(a_i)$，其自信息 $I(a_i)$ 量化如下：
    
$$
I(a_i) = -\log_2 p(a_i) \text{ bit}
$$

- 这是对每一个消息的自信息进行量化。
#### 信息的单位 Unit
- 自信息定义为 $I(a_i) = -\log_2 p(a_i)$。信息单位取决于对数的底数：
    - 底数为 2 $\rightarrow$ 单位是 **'bit'** 
    - 底数为 e $\rightarrow$ 单位是 **'nat'**
    - 底数为 10 $\rightarrow$ 单位是 **'det'** 或 **'hart'**
- **单位换算**：
    - $1 \text{ Nat} = \log_2 e \approx 1.433 \text{ bit}$ 
    - $1 \text{ Hart} = \log_2 10 \approx 3.322 \text{ bit}$ 
    - $1 \text{ bit} = \ln 2 \approx 0.693 \text{ Nat}$ 
    - $1 \text{ bit} = \lg 2 \approx 0.301 \text{ Hart}$ 
- _注意：信息是一个纯数值，没有物理测量单位。_ 

## 自信息的性质 Properties of self-information
![](../Assets/Pasted%20image%2020251209205727.png)
- 非负
- 单调递减
- 若 $p(a_i) = 1$ ，则 $I(a_i) = 0$ 。
- 若 $p(a_i) = 0$ ，则 $I(a_i) = \infty$ 。

- **结论**：如果一条消息的发生概率很高，它的不确定性就低，因此它包含的信息量就低。
- **自信息 $I(a_i)$ 是消息 $a_i$ 的函数，它量化了该消息所传递的信息量。**
## 联合与条件自信息 Joint & Conditional self-information
### 联合自信息 Joint Self-information
涉及两个随机事件的离散信源被称作联合自信息，记为：

$$
\begin{pmatrix} XY \\ P(XY) \end{pmatrix}
$$

其中 $0 \le p(a_i b_j) \le 1$，且所有联合概率之和为 1。 

联合消息 $a_i b_j$ 的联合自信息为：

$$
I(a_i b_j) = -\log_2 p(a_i b_j)
$$
 
**独立性：当 X 和 Y 相互独立时，消息 $a_i b_j$ 的联合自信息为：**

$$
I(a_i b_j) = -\log_2 p(a_i) - \log_2 p(b_j) = I(a_i) + I(b_j)
$$

### 条件自信息 Conditional Self-Information
- **定义**：条件自信息定义为条件概率的负对数。
- 给定 $b_j$，发生 $a_i$ 的条件自信息为：

$$
I(a_i | b_j) = -\log_2 p(a_i | b_j)
$$


- 给定 $a_i$，发生 $b_j$ 的条件自信息为：

$$
I(b_j | a_i) = -\log_2 p(b_j | a_i)
$$

- 关系式：自信息、条件自信息和联合自信息满足以下等式：

$$
I(a_i b_j) = -\log_2 [p(a_i)p(b_j | a_i)] = I(a_i) + I(b_j | a_i)
$$

$$
= -\log_2 [p(b_j)p(a_i | b_j)] = I(b_j) + I(a_i | b_j)
$$