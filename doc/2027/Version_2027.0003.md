# HiLeS Formalism
## Basic Mathematical and Conceptual Specification

**Version:** 2027.0003

---

# 1. Introduction

HiLeS is a modeling formalism that combines discrete-event behavior, logical conditions, and data-flow computation within a unified hierarchical representation.

It is based on Petri nets and extends their capabilities with Boolean signals, categorical data-flow connections, functional blocks, and event-driven data synchronization mechanisms.


# 2. Petri Net Foundation

## 2.1 Definition

Petri nets were first introduced by Carl Adam Petri (1962) in his doctoral dissertation, Kommunikation mit Automaten. A Petri net is formally defined as:

$$
N=(P,T,Pre,Post,M_0)
$$

Where:

- $P$: Finite set of places.
- $T$: Finite set of transitions.
- $Pre \subseteq  P\times T$: Input incidence relation.
- $Post \subseteq  T\times P$: Output incidence relation.
- $M_0 \subseteq  P$: Initial marking.

The sets of places and transitions are disjoint:

$$
P\cap T=\emptyset
$$



## 2.2 Place Capacity

In the basic HiLeS formalism, in a specific time $\tau$, each place capacity can contain at most one token.

$$
p.M(\tau)\in\{0,1\},\quad p\in P
$$

A place can therefore be either:

- Empty.
- Occupied by one token.

This restriction simplifies the representation of logical states and discrete-event behavior.

The initial marking represents the initial distribution of tokens across places.
 $$ p \notin M_0 \quad \Leftrightarrow \quad p.M(0) == 0$$

## 2.3 Transition Firing

In a transition $t \in T$:

- $t.Pre()$ is the set of input places of $t$ $$ t.Pre()=\{ p \in P \mid   (p,t)\in Pre\}$$
- $t.Post()$ is the set of output places of $t$ $$ t.Post()=\{ p \in P \mid   (t,p)\in Post\}$$

A transition $t \in T$ could be fired if all its input places ($t.Pre()$) are occupied.  $E\subset T$ is the set of all Enabled transition that could be fired. But not all are fired, for example  if a place is the input of two or more transitions, only one is fired.

When a transition fires ($t.Fire()$):

- first, all its input places ($p \in t.Pre()$) will be empty,
- second, all its output places ($t.Post()$) will be occupied.



Note that places serving simultaneously as input and output (self-loops) remain occupied, as their token is consumed and immediately restored.

 If a transition produces a token for a place that is already occupied, the place remains occupied; its capacity is not exceeded.


# 3. Boolean Signal Extension

HiLeS introduces Boolean signals and its interaction with Petri net elements.

The set of all Boolean signal is:

$$ B=\{b1,b2, \ldots , b_n\} $$

Each boolean signal $ b\in B$ has the next methods:

- $b.val(\tau)$: is the value of the signal in the time $\tau$.  $$b.val(\tau)\in \{true,false\}$$
- $b.source()$: identifies the source endpoint. Writes $b.val(\tau)$
- $b.destination()$: identifies the destination endpoint.  Reads $b.val(\tau)$


## 3.1 Places and Boolean Outputs


Each place could be the source of a boolean signal, so for all $p \in P$:


$$
p.val(\tau) == false \Leftrightarrow p.M(\tau)==0
$$

## 3.2 Transition and Boolean Inputs


Each transition could be the destination of a boolean signal. In taht case, the transition can fire only when its Boolean condition is `true`. Otherwise, the transition is disabled.

$$
\boxed{
t.Enabled(\tau)=
t.val(\tau)
\land
\bigwedge_{p\in t.Pre()}p.M(\tau)
}
$$

The set $E$  of all transitions that could be fired, is limited to the transition that are enables by its Boolean input

$$
\boxed{
E(\tau)=\{t\in T\mid t.Enabled(\tau)\}
}
$$






# 4. Categorical Data Flow Diagrams (DFD)

HiLeS extends its Boolean signal mechanism with categorical data-flow connections.

The objective is to support computational operations and data exchange between functional components.


## 4.1 Basic Data Categories

HiLeS supports basic data categories intended for implementation using native programming language types.









| Category | Description | Theoretical $$ $$ Size | Value domain |
|---|---|---|---|
| B | Boolean | 1 bit | $\{\text{true},\text{false}\}$ |
| I8 | Signed integer | 8 bits | $\{-2^7,\ldots,2^7-1\}$ |
| I16 | Signed integer | 16 bits | $\{-2^{15},\ldots,2^{15}-1\}$ |
| I32 | Signed integer | 32 bits | $\{-2^{31},\ldots,2^{31}-1\}$ |
| I64 | Signed integer | 64 bits | $\{-2^{63},\ldots,2^{63}-1\}$ |
| U8 | Unsigned integer | 8 bits | $\{0,\ldots,2^8-1\}$ |
| U16 | Unsigned integer | 16 bits | $\{0,\ldots,2^{16}-1\}$ |
| U32 | Unsigned integer | 32 bits | $\{0,\ldots,2^{32}-1\}$ |
| U64 | Unsigned integer | 64 bits | $\{0,\ldots,2^{64}-1\}$ |
| INT | Big integer | Variable | $\mathbb{Z}$, limited by mem.|
| F32 | IEEE 754 binary32 | 32 bits | $\mathbb{F}_{23,8}$ |
| F64 | IEEE 754 binary64 | 64 bits | $\mathbb{F}_{52,11}$|
| FLOAT | Big float | Variable  | $\mathbb{Q}$, limited by mem.|
| UTF8 | UTF-8 encoded text | Variable | Finite sequences of Unicode |
| JSON | Structured data representation | Variable | Valid JSON values |

## Floating-point ranges $\mathbb{F}_{a,b}$




$$
\boxed{
\begin{aligned}
\mathbb{F}_{a,b}={}&
\mathbb{Fn}_{a,b}
\cup\mathbb{Fs}_{a,b}\\
&\cup\{\text{"+0"},\text{"-0"},-\infty,+\infty,\text{qNaN},\text{sNaN}\}
\end{aligned}
}
$$

Where:

* $
\begin{aligned}
\mathbb{Fn}_{a,b}=
\bigg\{&
(-1)^s
\left(1+\frac{k}{2^a}\right)2^e
\;\bigg|\\
&s\in\{0,1\},\\
&0\leq k<2^a,\\
&-(2^{b-1}-2)\leq e\leq 2^{b-1}-1
\bigg\}
\end{aligned}
$
* $
\begin{aligned}
\mathbb{Fs}_{a,b}=
\bigg\{&
(-1)^s\frac{k}{2^a}2^{-(2^{b-1}-2)}
\;\bigg|\\
&s\in\{0,1\},\\
&1\leq k<2^a
\bigg\}
\end{aligned}
$

The theorical interval that represent the simbols are:

* $
0\leq \text{"+0"} \leq 1 \frac{2^{-(2^{b-1}+a-2)}}{2}
$
* $
-\frac{2^{-(2^{b-1}+a-2)}}{2} \leq \text{"-0"}<0
$
* $
+\infty\geq(2-2^{-(a+1)})2^{2^{b-1}-1}
$
* $
-\infty\leq-(2-2^{-(a+1)})2^{2^{b-1}-1}
$

In practice, it might be impossible to guarantee that.

## 4.2 Categorical Signal Definition

For each data category $C_{CAT}$, where $$CAT \in \{B, I8, I16, I32, I64, U8, U16, U32, U64, INT, F32, F64, FLOAT, UTF8, JSON\}$$ HiLeS defines a signal structure:



$$ C_{cat}=\{c1,c2, \ldots , c_n\}, \text{ where } c_i.type() == cat  $$



Each categorical signal $ c\in C_{cat}$ has the next methods:

- $c.val(\tau)$: is the value of the signal in the time $\tau$.
$$c.val(\tau) \in cat$$
- $c.source()$: identifies the source endpoint. Writes $c.val(\tau)$
- $c.destination()$: identifies the destination endpoint.  Reads $c.val(\tau)$



Conversion between categories is performed using HiLeS functional blocks.




# 5. HiLeS Functional Blocks

## 5.1. Functional Block Set

Let the set of all HiLeS Functional Blocks be:

$$
F=\{f_1,f_2,\ldots,f_n\}
$$

Each $f\in F$ represents a computational element characterized by its domain, codomain, and associated computational function.

## 5.2. Domain

The domain describes the input arguments of a Functional Block.

Each functional block provides two methods:

$f.domain\_names$: Is an ordered tuple containing the names of its input arguments.

$$
f.domain\_names=(I_{N1},I_{N2},\ldots,I_{Nn})
$$

$f.domain\_categories$: Is an ordered tuple containing the data categories of its input arguments, following the same order as `names`. Each one is the destination of a categorical signal with the respective category.

$$
f.domain\_categories=(I_{CAT1},I_{CAT2},\ldots,I_{CATn})
$$

## 5.3. Codomain

The codomain describes the output arguments of a Functional Block.

Each functional block provides two methods:

$f.codomain\_names$: Is an ordered tuple containing the names of its output arguments.

$$
f.codomain\_names=(O_{N1},O_{N2},\ldots,O_{Nm})
$$

$f.codomain\_categories$: Is an ordered tuple containing the data categories of its output arguments, following the same order as `names`. Each one could be the source of a categorical signal with the respective category.

$$
f.codomain\_categories=(O_{CAT1},O_{CAT2},\ldots,O_{CATm})
$$

## 5.4. Functional Evaluation

The operation:

$$
f()
$$

Executes the computational function associated with the Functional Block.

Mathematically:

$$
\boxed{
f:
x_1 \times x_2 \times\cdots\times x_n
\rightarrow
y_1 \times y_2 \times\cdots\times y_m
}
$$

Where:

- $x_i$ represents the valid value of input category $I_{CATi}$.
- $y_j$ represents the valid value of output category $O_{CATj}$.

The arguments and results follow the order established by their respective `names` and `categories` tuples.

The evaluation could spend the time $f.dealy()$.

---

## 5.5. Example: Addition Functional Block

Consider a functional block that adds two 32-bit integers.

Its interface is:

| Property | Value |
|---|---|
| `f.domain_names` | `("a", "b")` |
| `f.domain_categories` | `(I32, I32)` |
| `f.codomain_names` | `("result",)` |
| `f.codomain_categories` | `(I32,)` |

Its computational function is:

$$
f(a,b)=(a+b)
$$

For example:

$$
f(10,20)=(30)
$$

## 5.6. Important Properties

1. The number of domain names must equal the number of domain categories.
2. The number of codomain names must equal the number of codomain categories.
3. Argument names must be unique within each domain or codomain.
4. Argument categories must be compatible with the connected DFD signals.
5. The output tuple must follow the order specified by `f.codomain_names`.


# 6. Hierarchical Blocks

HiLeS supports hierarchical blocks to organize complex models into smaller functional components.

A hierarchical block encapsulates a portion of the model.

Hierarchy is primarily an organizational and graphical mechanism. It does not change the underlying mathematical behavior of the Petri net.

Connections between hierarchical blocks use boundary elements representing internal Petri net components.


- **Place boundary**
- **Transition boundary**
- **Categorical Boundary Elements**
    - **$Arrive_{CAT}$:** Represents a Categorical signal entering the block.
    - **$Depart_{CAT}$:** Represents a Categorical signal leaving the block.

$Arrive_{CAT}$ and $Depart_{CAT}$ are categorical delayed signals, where its source and destination are connected to de destinatin ans source of the othr signals respecively 

Both also have a $delay()$ method.


# 7. HiLeS Connections and Datagrams

HiLeS extends Petri net token flow with categorical data communication. A token can be associated with a categorical value, allowing the discrete-event behavior represented by the Petri net to be synchronized with data-flow operations.

Two communication mechanisms are defined:

- **HiLeS Datagram ($HD_{CAT}$):** A token-data communication from a transition to a place (like a UDP connection, the data is sent without guarantees.)

- **HiLeS Connection ($HC_{CAT}$):** A token-data communication from a place to a transition (like a TCP connection, it ensures that the data arrives).


These mechanisms define how categorical data is sampled, transferred, retained, and synchronized with token movement.


## 7.1 Sampler

The Sampler cobine the Petri net with the categorical data, and it creates a new type of signal.    There are two types of Samplers: PSample and TSample.

- **TSample**: The TSample has a Petri net Transition $t$, and receive a signal destination $I_{CAT}$. When the transition $t$ fires, tha value of the   $I_{CAT}$ is frozen and sended via $HD_{CAT}$
- **PSample**: The PSample has a Petri net Place, and receive a signal destination  $I_{CAT}$. When the place pass from empty to occupied, tha value of the   $I_{CAT}$ is frozen, to be sended when the token leave via $HC_{CAT}$



## 7.2 Holder

The Holder separate the petri net from the categorical data, and they returns to ist original types.    Thera are two types of Holders: PHolde and THolde.

- **PHold**: The PHold separate de $HD_{CAT}$ into a Petri net Place, and  connect to asignal source $O_{CAT}$. When the package arrive and if the place is empty, the token ocupate the place, and   $O_{CAT}$ holds the frozen data
- **THold**: The THold has a Petri net Transition $t$, and and  connect to asignal source $O_{CAT}$. When the transition $t$ fires, tha value of the  $O_{CAT}$ is holds the recived data $HC_{CAT}$


## 7.3 HiLeS Datagram ($HD_{cat}$)


$$
\boxed{TSample\rightarrow HD\rightarrow PHold}
$$

For each category $CAT$, the set of HiLeS Datagrams is defined as:

$$
HD_{cat}=\{hd_1, hd_2, \ldots, hd_n\}
$$


Each $hd \in HD_{cat}$ has the following methods:

- $hd.tsample()$
- $hd.phold()$
- $hd.dealy()$




If the irrival token is occupied, the datagram is lost.

If some conection are made tho the same PHolds, it works independly

## 7.4 HiLeS Connection ($HC_{cat}$)
$$
\boxed{PSample\rightarrow HC\rightarrow THold}
$$

For each category $CAT$, the set of HiLeS Connection is defined as:

$$
HC_{cat}=\{hc_1, hc_2, \ldots, hc_n\}
$$


Each $hc \in HC_{cat}$ has the following methods:

- $hd.psample()$
- $hd.thold()$
- $hd.dealy()$


There is a special THold (called tupled-THold) that allows to receive more than one hd. It return a tuple with the data of all conection.  Because the transition only fires if all previos places has token, and each token implies the respective data. The tupled-THold requir numerate each hd input








