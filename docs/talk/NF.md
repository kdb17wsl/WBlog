---
title: 2NF到BCNF是如何一步步变强的
createTime: 2026/11/21 17:21:32
permalink: /article/8676fo82/
---
# 2NF到BCNF是如何一步步变强的

不难发现，帆船书（数据库系统概念）中2NF和3NF的定义长得很不一样，老师的PPT由于给的是3NF的等价表述，所以看起来“渐进关系”明显一点。书上习题就希望我们证明$3NF \implies 2NF$，我顺带会证明为什么老师PPT中的表述（稍作修正后）和书上的定义是等价的。1NF太简单（关系模式$R$中所有属性的域都是原子的），所以暂且抛开。

## 基本概念

设关系模式为$R(A_1,A_2,\ldots,A_n)$，其中$R$为关系名，$A_i$为属性。关系模式在某一时刻的具体内容称为关系实例（简称关系），记作$r(R)$。关系实例由元组组成，元组是由各属性对应的取值构成的有序序列。设元组$t_1,t_2\in r(R)$，且$\alpha,\beta\subseteq R$。

### 函数依赖

函数依赖记作$\alpha\to\beta$，读作“$\alpha$函数决定$\beta$”或“$\beta$函数依赖于$\alpha$”。若对任意$t_1,t_2\in r(R)$，

$$
t_1[\alpha]=t_2[\alpha]\implies t_1[\beta]=t_2[\beta],
$$

则称$\alpha\to\beta$在$r(R)$上成立。

函数依赖是关系模式的语义约束，要求它对关系实例中的所有合法数据都成立。例如，若员工号唯一确定教师，则在$instructor(ID,name,dept\_name)$上有

$$
ID\to name,\qquad ID\to dept\_name.
$$

函数依赖的左右部都可由多个属性组成。

### 部分依赖

有函数依赖$\alpha \to \beta$。若存在$\alpha$的一个真子集$\gamma$使得$\gamma \to \beta$，则$\beta$部分依赖于$\alpha$。

### 平凡依赖

若函数依赖$\alpha\to\beta$满足$\beta\subseteq\alpha$，则称为平凡函数依赖（trivial functional dependency）。平凡函数依赖对所有关系实例都成立。例如，$\alpha\to\alpha$及$(A,B)\to A$都是平凡函数依赖。

若$\beta\nsubseteq\alpha$，则称$\alpha\to\beta$为非平凡函数依赖。

### 超码

设$K\subseteq R$。若$K\to R$，则称$K$为$R$的超码（superkey），即$K$能够唯一确定关系中的一个元组。

包含超码的属性集也是超码。例如，在$instructor(ID,name,dept\_name)$中，若$ID\to R$，则$ID$和$(ID,name)$都是超码。

### 候选码

若超码$K$的任何真子集都不是超码，则称$K$为$R$的候选码（candidate key），即候选码是集合包含关系下的极小超码。

一个关系模式可以有多个候选码。属于任何候选码的属性称为主属性（prime attribute），不属于任何候选码的属性称为非主属性（non-prime attribute）。从候选码中选出的一个作为该关系的主码（primary key）。

### 传递依赖

设$X,Y\subseteq R$，$A\in R$。若满足

$$
\begin{cases}
X\to Y\\
Y\to A\\
Y\nrightarrow X\\
Y\nsubseteq X\\
A\notin Y\\
A\notin X
\end{cases}
$$

则称属性$A$通过$Y$传递函数依赖于$X$，即要求两步依赖都是非平凡的。

特别地，当$X$为候选码$K$时：

$$
Y\nrightarrow K
\iff Y\text{ 不是超码}
$$

因为：

$$
Y\to K\land K\to R\implies Y\to R
$$

反过来，若$Y$是超码，自然有$Y\to K$。

## 范式定义

设关系模式$R$上的函数依赖集为$F$，$F^+$为其闭包。

### 第二范式（2NF）

关系$R$中的每个属性$A$都满足如下准则之一：

- 它出现在一个候选码中。
- 它没有部分依赖于一个候选码。

### 第三范式（3NF）

若对于$F^+$中所有形如$\alpha\to\beta$的函数依赖（其中$\alpha \subseteq R$且$\beta \subseteq R$），以下至少有一项成立：

1. $\alpha \to \beta$是一个平凡函数依赖。
2. $\alpha$是$R$的超码。
3. $\beta-\alpha$中的每个属性$A$都被包含于R的一个候选码中（即为主属性）。

附老师PPT的表述：`如果一个关系满足2NF，并且除了主键以外的其他列都不传递依赖于主键列，则满足第三范式（3NF）`。

需要注意的是，这里的“主键”应理解为“候选码”，“除了主键以外的其他列”应理解为“非主属性”。主属性是指至少属于一个候选码的属性，而主码只是从候选码中选出的一个；当存在多个候选码时，不属于主码的属性仍可能是主属性，此时PPT的字面表述与上面的定义并不等价。因此本文采用如下修正后的表述：

> 一个关系模式属于第三范式，当且仅当它属于第二范式，且不存在非主属性传递依赖于任何候选码。


### Boyce-Codd范式（BCNF）

若对于$F^+$中所有形如$\alpha\to\beta$的函数依赖（其中$\alpha \subseteq R$且$\beta \subseteq R$），以下至少有一项成立：

1. $\alpha \to \beta$是一个平凡函数依赖（即$\beta \subseteq \alpha$）。
2. $\alpha$是模式$R$的超码。

## 证明$3NF \implies 2NF$

假设关系模式$R$满足$3NF$但不满足$2NF$。

由$R$不满足$2NF$，可知存在候选码$K$、非主属性$A$以及$K$的一个真子集$\alpha\subsetneq K$，使得

$$
\alpha\to A,
$$

由于$A$是非主属性，而候选码$K$中的属性都是主属性，所以$A\notin K$。又因为$\alpha\subsetneq K$，所以$A\notin\alpha$。因此$\alpha\to A$是非平凡函数依赖。

下面检查$3NF$的三个条件。

1. 由于$A\notin\alpha$，所以函数依赖$\alpha\to A$不是平凡函数依赖。条件1不成立。
2. 根据候选码定义，候选码$K$的任何真子集都不是超码，而$\alpha \subsetneq K$。条件2不成立。
3. 对于$\alpha\to A$，有$\beta-\alpha=\{A\}$。由于$A$是非主属性，$A$不属于任何候选码。条件3不成立。

于是，非平凡函数依赖$\alpha\to A$不满足$3NF$的任何条件，与假设“$R$满足$3NF$”矛盾。我们有$\neg2NF \implies \neg3NF$

因此，若关系模式$R$满足$3NF$，则必满足$2NF$，即

$$
3NF\Longrightarrow 2NF.
$$

## $3NF$两个表述等价性证明

设关系模式为$R$，其函数依赖集为$F$。证明以下两个命题等价。

1. $R$满足第三范式。
2. $R$满足第二范式，且不存在非主属性传递函数依赖于任何候选码。

### 必要性$(\Rightarrow)$

由前文已知：

$$
3NF\implies 2NF
$$

假设存在非主属性$A$传递函数依赖于候选码$K$，则存在属性集$Y$，使得：

$$
K\to Y,\qquad Y\to A
$$

其中$Y$不是超码，且$A\notin Y$。

考虑函数依赖$Y\to A$。

1. 由于$A\notin Y$，该函数依赖是非平凡的。
2. $Y$不是超码。
3. $A$是非主属性。

因此，该函数依赖不满足第三范式的任何条件，与假设矛盾。

必要性得证。

### 充分性$(\Leftarrow)$

假设$R$满足第二范式，且不存在非主属性传递函数依赖于任何候选码，但$R$不满足第三范式。

根据第三范式的定义，存在$F^+$中的函数依赖$Y\to A$，满足：

1. $A\notin Y$。
2. $Y$不是超码。
3. $A$是非主属性。

任取关系模式$R$的一个候选码$K$。

由于$K$是候选码，有：

$$
K\to R\implies K\to Y
$$

又因为$Y$不是超码，所以：

$$
Y\nrightarrow K
$$

下面分两种情况讨论。

**情况一：$Y\subseteq K$。**

由于$Y$不是超码，因此：

$$
Y\subsetneq K
$$

又有$Y\to A$，故非主属性$A$部分函数依赖于候选码$K$。

这与$R$满足第二范式矛盾。

**情况二：$Y\nsubseteq K$。**

此时有：

$$
K\to Y,\qquad Y\to A,\qquad Y\nrightarrow K
$$

由于$A$是非主属性，故$A\notin K$，且已知$A\notin Y$。

因此，非主属性$A$传递函数依赖于候选码$K$，与假设矛盾。

综上，两种情况均产生矛盾，故$R$必须满足第三范式。

充分性得证。

因此：

$$
\boxed{
3NF\iff 2NF\land
\text{不存在非主属性对候选码的传递函数依赖}
}
$$

证毕。

## 证明$BCNF \implies 3NF$

开个玩笑咯
