# Time, Clocks, and the Ordering of Events in a Distributed System

> Leslie Lamport, Communications of the ACM, July 1978, Vol. 21, No. 7, pp. 558–565

**作者**：Leslie Lamport
Massachusetts Computer Associates, Inc.
**编辑**：R. Stockton Gaines（Operating Systems）

## 摘要

本文研究了 distributed system 中一个事件在另一个事件之前发生（happening before）的概念，并证明它定义了事件的一个 partial ordering。本文给出了一个用于同步 logical clocks 系统的 distributed algorithm，该系统可用于对事件进行 total ordering。文中通过一种解决 synchronization problems 的方法说明了 total ordering 的用途。随后，该算法被特化用于同步 physical clocks，并推导出了时钟可能偏离同步程度的上界。

**Key Words and Phrases**: distributed systems, computer networks, clock synchronization, multiprocess systems
**CR Categories**: 4.32, 5.29

## 引言（Introduction）

时间的概念是我们思维方式的基础，它源自一个更基本的概念：事件发生的顺序。如果某件事发生在我们的时钟显示 3:15 之后、3:16 之前，我们就说它发生在 3:15。事件 temporal ordering 的概念渗透在我们对系统的思考中。例如，在 airline reservation system（航空订票系统）中，我们规定如果订票请求是在航班满员之前提出的，就应该予以批准。然而，我们将看到，在考虑 distributed system 中的事件时，必须仔细重新审视这一概念。

一个 distributed system 由一组在空间上分离、并通过交换消息相互通信的独立 processes 组成。相互连接的计算机网络（例如 ARPA net）就是一个 distributed system。单台计算机也可以被看作是一个 distributed system，其中中央控制单元、存储单元和输入输出通道是彼此独立的 processes。如果消息传输延迟与单个 process 内事件之间的时间相比不可忽略，那么该系统就是分布式的。

我们将主要关注由空间上分离的计算机组成的系统。不过，我们的许多论述具有更广泛的适用性。特别是，单台计算机上的 multiprocessing system 由于某些事件可能以不可预测的顺序发生，也涉及与 distributed system 类似的问题。

在 distributed system 中，有时无法断定两个事件中哪一个先发生。因此，“happened before” 关系只是系统中事件的 partial ordering。我们发现，问题的出现往往是因为人们没有充分意识到这一事实及其影响。

在本文中，我们讨论由 “happened before” 关系所定义的 partial ordering，并给出一个用于将其扩展为所有事件的一致 total ordering 的 distributed algorithm。该算法可为实现 distributed system 提供有用的机制。我们通过一种解决 synchronization problems 的简单方法来说明它的用途。如果该算法得到的顺序与用户感知到的顺序不一致，就可能出现意料之外的 anomalous behavior（异常行为）。这可以通过引入真实的 physical clocks 来避免。我们描述了一种同步这些时钟的简单方法，并推导了它们可能漂移失步的上界。

## 偏序关系（The Partial Ordering）

大多数人可能会说，如果事件 $a$ 发生在比事件 $b$ 更早的时间，那么 $a$ happened before $b$。他们可能会用物理时间理论来为这一定义辩护。然而，如果一个系统要正确满足某种 specification，那么该 specification 必须用系统内部可观测的事件来表述。如果 specification 是用物理时间表述的，那么系统必须包含真实的时钟。即使系统确实包含真实时钟，仍然存在这样的问题：这类时钟并不完全精确，无法保持精确的物理时间。因此，我们将在不使用 physical clocks 的情况下定义 “happened before” 关系。

我们首先更精确地定义我们的系统。假设系统由一组 processes 组成，每个 process 由一个事件序列组成。根据应用的不同，计算机上一个子程序的执行可以算作一个事件，或者单条机器指令的执行也可以算作一个事件。我们假设一个 process 的事件构成一个序列，如果 $a$ happened before $b$，则在该序列中 $a$ 出现在 $b$ 之前。换言之，单个 process 被定义为具有 *a priori* total ordering（先验全序）的事件集合。这似乎正是人们通常对 process 的理解。¹ 将我们的定义扩展到允许一个 process 分裂为不同的 subprocesses 是轻而易举的，但我们这里不费事去这样做。

我们假设发送或接收一条消息是 process 中的一个事件。于是，我们可以将 “happened before” 关系（记为 “$\to$”）定义如下。

**Definition.** 系统事件集合上的关系 “$\to$” 是满足以下三个条件的最小关系：

1. 如果 $a$ 和 $b$ 是同一个 process 中的事件，且 $a$ 出现在 $b$ 之前，则 $a \to b$。
2. 如果 $a$ 是某个 process 发送一条消息的事件，$b$ 是另一个 process 接收同一条消息的事件，则 $a \to b$。
3. 如果 $a \to b$ 且 $b \to c$，则 $a \to c$。

如果 $a \nrightarrow b$ 且 $b \nrightarrow a$，则称两个不同的事件 $a$ 和 $b$ 是 **concurrent**（并发）的。

我们假设对任意事件 $a$，都有 $a \nrightarrow a$。（一个事件可以发生在它自身之前的系统似乎在物理上没有意义。）这意味着 $\to$ 是系统所有事件集合上的一个 **irreflexive partial ordering**（非自反偏序）。

借助如图 1 所示的 **space-time diagram**（时空图）来理解这一定义会很有帮助。水平方向表示空间，垂直方向表示时间——越靠上时间越晚。圆点表示事件，竖线表示 processes，波浪线表示消息。² 很容易看出，$a \to b$ 意味着在图中可以沿着 process 线和消息线向时间前进的方向从 $a$ 走到 $b$。例如，在图 1 中有 $p_1 \to r_4$。

![Fig. 1. Space-time diagram](https://doc.pic.zhaiyy.cn/translations/07_Lamport_TimeClocks_1978/fig1_space_time.png)

另一种理解该定义的方式是：$a \to b$ 意味着事件 $a$ **有可能**在因果上影响事件 $b$。如果两个事件彼此都不能在因果上影响对方，那么它们就是 concurrent 的。例如，图 1 中的事件 $p_3$ 和 $q_3$ 是 concurrent 的。尽管我们在画图时暗示 $q_3$ 发生在比 $p_3$ 更早的物理时间，但 process $P$ 直到在 $p_4$ 处收到消息之前，都无法知道 process $Q$ 在 $q_3$ 处做了什么。（在事件 $p_4$ 之前，$P$ 至多只可能知道 $Q$ 计划在 $q_3$ 处做什么。）

对于熟悉 special relativity（狭义相对论）中 invariant space-time formulation 的读者（例如 [1] 或 [2] 的第一章所述），这一定义会显得非常自然。在相对论中，事件的顺序是根据**可能发送**的消息来定义的。然而，我们采用了更务实的方法，只考虑**实际发送**的消息。我们应该能够仅通过知道那些**确实发生**了的事件，来判断一个系统是否执行正确，而无需知道哪些事件本来可能发生。

> **脚注 1**：关于什么构成一个事件的选择会影响 process 中事件的顺序。例如，消息的接收可能表示在计算机中设置一个中断位，或者表示执行处理该中断的子程序。由于中断不必按照它们发生的顺序被处理，因此这一选择会影响 process 的消息接收事件的顺序。
>
> **脚注 2**：注意消息可能是乱序接收的。我们允许发送多条消息作为一个单独的事件，但为了方便，我们假设接收单条消息不与任何其他消息的发送或接收同时发生。

## 逻辑时钟（Logical Clocks）

现在我们向系统中引入 clocks。我们先从一个抽象的视角出发：clock 只是一种给事件分配数字的方式，该数字被视为事件发生的时间。更精确地说，我们为每个 process $P_i$ 定义一个 clock $C_i$，它是一个将任意属于该 process 的事件 $a$ 映射到一个数字 $C_i\langle a \rangle$ 的函数。整个时钟系统由函数 $C$ 表示，它为任意事件 $b$ 分配数字 $C(b)$，其中如果 $b$ 是 process $P_j$ 中的事件，则 $C(b) = C_j\langle b \rangle$。目前，我们对数字 $C_i\langle a \rangle$ 与物理时间的关系不做任何假设，因此我们可以将时钟 $C_i$ 看作 **logical clocks** 而非 physical clocks。它们可以用没有任何实际计时机制的计数器来实现。

![Fig. 2. Space-time diagram with tick lines](https://doc.pic.zhaiyy.cn/translations/07_Lamport_TimeClocks_1978/fig2_tick_lines.png)

![Fig. 3. Straightened tick lines](https://doc.pic.zhaiyy.cn/translations/07_Lamport_TimeClocks_1978/fig3_straightened_ticks.png)

现在我们考虑这样的时钟系统“正确”意味着什么。我们不能将正确性的定义建立在物理时间之上，因为那需要引入保持物理时间的时钟。我们的定义必须基于事件发生的顺序。最强且合理的条件是：如果事件 $a$ 发生在另一事件 $b$ 之前，那么 $a$ 应该发生在比 $b$ 更早的时间。我们将该条件更形式化地表述如下。

**Clock Condition.** 对任意事件 $a, b$：

$$\text{if } a \to b \text{ then } C\langle a \rangle < C\langle b \rangle.$$

注意，我们不能期望逆条件也成立，因为那将意味着任意两个 concurrent 事件必须发生在同一时间。在图 1 中，$p_2$ 和 $p_3$ 都与 $q_3$ concurrent，因此逆条件会意味着它们都必须与 $q_3$ 发生在同一时间，这将与 Clock Condition 矛盾，因为 $p_2 \to p_3$。

从关系 “$\to$” 的定义很容易看出，如果以下两个条件成立，则 Clock Condition 得以满足。

- **C1.** 如果 $a$ 和 $b$ 是 process $P_i$ 中的事件，且 $a$ 出现在 $b$ 之前，则 $C_i\langle a \rangle < C_i\langle b \rangle$。
- **C2.** 如果 $a$ 是 process $P_i$ 发送一条消息的事件，$b$ 是 process $P_j$ 接收该消息的事件，则 $C_i\langle a \rangle < C_j\langle b \rangle$。

让我们在 space-time diagram 中考虑这些时钟。我们想象一个 process 的时钟会逐个 “tick” 经过每一个数字，且这些 tick 发生在 process 的事件之间。例如，如果 $a$ 和 $b$ 是 process $P_i$ 中的连续事件，且 $C_i\langle a \rangle = 4$、$C_i\langle b \rangle = 7$，那么时钟的 tick 5、6 和 7 就发生在这两个事件之间。我们穿过不同 process 的所有相同编号的 tick 画一条虚线 “tick line”。这样，图 1 的 space-time diagram 就可能得到图 2 的画面。条件 C1 意味着 process 线上任意两个事件之间必须有一条 tick line，条件 C2 意味着每条消息线必须穿过一条 tick line。从 $\to$ 的图示含义很容易看出，为什么这两个条件蕴含 Clock Condition。

我们可以将 tick lines 看作是时空上某个笛卡尔坐标系（Cartesian coordinate system）的时间坐标线。我们可以重绘图 2 来拉直这些坐标线，从而得到图 3。图 3 是表示与图 2 相同事件系统的另一种有效方式。在没有将物理时间概念引入系统的情况下（这需要引入 physical clocks），无法判断这两幅图中哪一幅是更好的表示。

读者可能会发现，想象一个二维空间中的 process 网络（它会产生一个三维的 space-time diagram）会很有帮助。processes 和消息仍然由线条表示，但 tick lines 变成了二维曲面。

现在我们假设 processes 是 algorithms，而事件表示它们执行过程中的某些动作。我们将展示如何在 processes 中引入满足 Clock Condition 的 clocks。process $P_i$ 的时钟由一个寄存器 $C_i$ 表示，因此 $C_i\langle a \rangle$ 是事件 $a$ 期间 $C_i$ 中保存的值。$C_i$ 的值将在事件之间发生变化，因此改变 $C_i$ 本身并不构成一个事件。

为保证时钟系统满足 Clock Condition，我们将确保它满足条件 C1 和 C2。条件 C1 很简单；processes 只需遵守以下实现规则：

- **IR1.** 每个 process $P_i$ 在任意两个连续事件之间递增 $C_i$。

为了满足条件 C2，我们要求每条消息 $m$ 都包含一个 timestamp $T_m$，它等于消息发送时的时间。收到带有 timestamp $T_m$ 的消息后，process 必须将其时钟推进到晚于 $T_m$。更精确地说，我们有以下规则。

- **IR2.** (a) 如果事件 $a$ 是 process $P_i$ 发送消息 $m$ 的事件，则消息 $m$ 包含 timestamp $T_m = C_i\langle a \rangle$。(b) 收到消息 $m$ 时，process $P_j$ 将 $C_j$ 设置为大于或等于其当前值，并且大于 $T_m$。

在 IR2(b) 中，我们将表示接收消息 $m$ 的事件视为发生在设置 $C_j$ 之后。（这只是一个记号上的小麻烦，在实际实现中无关紧要。）显然，IR2 确保了 C2 得到满足。因此，简单的实现规则 IR1 和 IR2 蕴含了 Clock Condition 的满足，从而保证了一个正确的 logical clocks 系统。

## 事件的全序排列（Ordering the Events Totally）

我们可以使用满足 Clock Condition 的时钟系统对系统中的所有事件集合施加一个 total ordering。我们只需按事件发生的时间对它们排序。为了打破平局（tie-breaking），我们使用 processes 上的任意 total ordering $\prec$。更精确地说，我们定义关系 $\Rightarrow$ 如下：如果 $a$ 是 process $P_i$ 中的事件，$b$ 是 process $P_j$ 中的事件，则 $a \Rightarrow b$ 当且仅当以下任一条件成立：

- (i) $C_i\langle a \rangle < C_j\langle b \rangle$，或
- (ii) $C_i\langle a \rangle = C_j\langle b \rangle$ 且 $P_i \prec P_j$。

很容易看出这定义了一个 total ordering，并且 Clock Condition 蕴含着：如果 $a \to b$ 则 $a \Rightarrow b$。换言之，关系 $\Rightarrow$ 是将 “happened before” partial ordering 补全为一个 total ordering 的方法。³

顺序 $\Rightarrow$ 取决于时钟系统 $C_i$，且不是唯一的。满足 Clock Condition 的不同时钟选择会产生不同的关系 $\Rightarrow$。给定任何扩展 $\to$ 的 total ordering 关系 $\Rightarrow$，都存在一个满足 Clock Condition 并产生该关系的时钟系统。只有 partial ordering $\to$ 是由事件系统唯一决定的。

能够对事件进行 total ordering 在实现 distributed system 时可能非常有用。事实上，实现正确的 logical clocks 系统的原因正是为了获得这样的 total ordering。我们将通过解决以下版本的 **mutual exclusion problem**（互斥问题）来说明事件 total ordering 的用法。考虑一个由固定集合的 processes 组成的系统，它们共享单一资源。同一时间只有一个 process 可以使用该资源，因此 processes 必须自行同步以避免冲突。我们希望找到一个将资源授予 process 的算法，它满足以下三个条件：

- **(I)** 已经被授予资源的 process 必须先释放该资源，然后该资源才能被授予另一个 process。
- **(II)** 对资源的不同请求必须按照它们发出的顺序被授予。
- **(III)** 如果每个被授予资源的 process 最终都会释放它，那么每个请求最终都会被授予。

我们假设资源最初被授予恰好一个 process。

这些都是非常自然的要求，它们精确地规定了解决方案正确意味着什么。⁴ 请注意这些条件如何涉及事件的顺序。条件 II 并没有说明两个 concurrently 发出的请求中应该先授予哪一个。

重要的是要认识到这是一个非平凡（nontrivial）的问题。除非做出额外假设，否则使用一个按接收顺序授予请求的中央调度 process 是行不通的。为了说明这一点，设 $P_0$ 为调度 process。假设 $P_1$ 向 $P_0$ 发送一个请求，然后向 $P_2$ 发送一条消息。收到后一条消息后，$P_2$ 向 $P_0$ 发送一个请求。$P_2$ 的请求完全有可能比 $P_1$ 的请求先到达 $P_0$。如果先授予 $P_2$ 的请求，条件 II 就被违反了。

为了解决这个问题，我们用规则 IR1 和 IR2 实现一个时钟系统，并用它们来定义所有事件的 total ordering $\Rightarrow$。这为所有请求和释放操作提供了一个 total ordering。有了这个顺序，寻找解决方案就成了一个直接的练习。它只需要确保每个 process 都能获知所有其他 processes 的操作。

为了简化问题，我们做一些假设。这些假设并非本质性的，引入它们只是为了避免分散注意力的实现细节。首先，我们假设对于任意两个 processes $P_i$ 和 $P_j$，从 $P_i$ 发送到 $P_j$ 的消息按发送的相同顺序被接收。此外，我们假设每条消息最终都会被接收。（这些假设可以通过引入消息编号和消息确认协议来避免。）我们还假设一个 process 可以直接向所有其他 process 发送消息。

每个 process 维护自己的 **request queue**（请求队列），该队列对其他任何 process 均不可见。我们假设各 request queues 最初包含单条消息 $T_0: P_0\ \text{requests resource}$，其中 $P_0$ 是最初被授予资源的 process，且 $T_0$ 小于任何时钟的初始值。

该算法由以下五条规则定义。为方便起见，假定每条规则定义的动作构成单个事件。

1. 为了请求资源，process $P_i$ 向所有其他 process 发送消息 $T_m: P_i\ \text{requests resource}$，并将该消息放入其 request queue，其中 $T_m$ 是该消息的 timestamp。
2. 当 process $P_j$ 收到消息 $T_m: P_i\ \text{requests resource}$ 时，它将其放入自己的 request queue，并向 $P_i$ 发送一条（带 timestamp 的）acknowledgment 消息。⁵
3. 为了释放资源，process $P_i$ 从其 request queue 中移除任何 $T_m: P_i\ \text{requests resource}$ 消息，并向所有其他 process 发送一条（带 timestamp 的）$P_i\ \text{releases resource}$ 消息。
4. 当 process $P_j$ 收到一条 $P_i\ \text{releases resource}$ 消息时，它从其 request queue 中移除任何 $T_m: P_i\ \text{requests resource}$ 消息。
5. 当以下两个条件满足时，process $P_i$ 被授予资源：(i) 其 request queue 中有一条 $T_m: P_i\ \text{requests resource}$ 消息，在关系 $\Rightarrow$ 下排在队列中任何其他请求之前。（为了对消息定义关系 “$\Rightarrow$”，我们将消息与其发送事件等同起来。）(ii) $P_i$ 已经从所有其他 process 收到了 timestamp 晚于 $T_m$ 的消息。⁶

注意，规则 5 的条件 (i) 和 (ii) 由 $P_i$ 在本地进行检验。

很容易验证由这些规则定义的算法满足条件 I–III。首先，观察规则 5 的条件 (ii) 加上消息按序接收的假设，保证了 $P_i$ 已经获知了所有先于其当前请求的请求。由于只有规则 3 和规则 4 会从 request queue 中删除消息，因此很容易看出条件 I 成立。条件 II 源于 total ordering $\Rightarrow$ 扩展了 partial ordering $\to$ 这一事实。规则 2 保证了在 $P_i$ 请求资源后，规则 5 的条件 (ii) 最终会成立。规则 3 和规则 4 意味着，如果每个被授予资源的 process 最终都会释放它，那么规则 5 的条件 (i) 最终会成立，从而证明了条件 III。

这是一个 **distributed algorithm**。每个 process 独立地遵守这些规则，没有中央同步 process 或中央存储。这种方法可以推广，用于为这类分布式多进程系统实现任何所需的同步。该同步可以用一个 **State Machine**（状态机）来规定，它由可能命令的集合 $\mathbf{C}$、可能状态的集合 $\mathbf{S}$ 以及一个函数 $\mathbf{e}: \mathbf{C} \times \mathbf{S} \to \mathbf{S}$ 组成。关系 $e(C, S) = S'$ 表示在状态机处于状态 $S$ 时执行命令 $C$ 会导致状态机状态变为 $S'$。在我们的例子中，集合 $\mathbf{C}$ 包含所有命令 $P_i\ \text{requests resource}$ 和 $P_i\ \text{releases resource}$，状态由一个等待中的 request 命令队列组成，队头的请求是当前被授予资源的请求。执行 *request* 命令将该请求添加到队尾，执行 *release* 命令从队列中移除一条命令。⁷

每个 process 独立地使用所有 processes 发出的命令来模拟 State Machine 的执行。由于所有 processes 都按照它们的 timestamps（使用关系 $\Rightarrow$）对命令排序，因此每个 process 都使用相同的命令序列，从而实现了同步。当一个 process 已经获知所有其他 processes 发出的 timestamp 小于或等于 $T$ 的所有命令时，它就可以执行 timestamp 为 $T$ 的命令。精确的算法非常直接，这里我们就不费事去描述了。

这种方法允许人们在 distributed system 中实现任何形式的多进程同步。然而，所得到的算法需要所有 processes 的积极参与。一个 process 必须知道其他 processes 发出的所有命令，因此单个 process 的故障（failure）将使任何其他 process 都无法执行 State Machine 命令，从而导致整个系统停滞。

故障问题是一个难题，对其进行详细讨论超出了本文的范围。我们只想指出，故障的整个概念只有在物理时间的语境下才有意义。没有物理时间，就无法区分一个发生故障的 process 和一个只是在两个事件之间暂停的 process。用户之所以能判断系统 “crashed”（崩溃了），只是因为他等待响应的时间太长了。文献 [3] 中描述了一种在个别 processes 或通信线路发生故障时仍能工作的方法。

> **脚注 3**：顺序 $\prec$ 在 processes 之间建立了一个优先级。如果希望采用“更公平”的方法，可以将 $\prec$ 设为时钟值的函数。例如，如果 $C_i\langle a \rangle = C_j\langle b \rangle$ 且 $j < i$，则当 $j < C_i\langle a \rangle \bmod N \le i$ 时我们可以令 $a \Rightarrow b$，否则令 $b \Rightarrow a$；其中 $N$ 是 processes 的总数。
>
> **脚注 4**：术语 “eventually”（最终）应该被精确定义，但那会使我们过多地偏离主题。
>
> **脚注 5**：如果 $P_j$ 已经向 $P_i$ 发送了 timestamp 晚于 $T_m$ 的消息，则无需发送此 acknowledgment 消息。
>
> **脚注 6**：如果 $P_i \prec P_j$，则 $P_i$ 只需收到来自 $P_j$ 的 timestamp $\ge T_m$ 的消息即可。
>
> **脚注 7**：如果每个 process 不严格交替执行 *request* 和 *release* 命令，那么执行 *release* 命令可能会从队列中删除零条、一条或多条请求。

## 异常行为（Anomalous Behavior）

我们的资源调度算法根据 total ordering $\Rightarrow$ 对请求排序。这允许以下类型的 **anomalous behavior**（异常行为）发生。考虑一个全国性的互联计算机系统。假设某人在计算机 A 上发出请求 A，然后打电话给另一个城市的朋友，让他在另一台计算机 B 上发出请求 B。请求 B 完全有可能获得一个更小的 timestamp，并被排在请求 A 之前。之所以可能发生这种情况，是因为系统无法知道 A 实际上先于 B，因为该先后信息基于系统外部的消息。

让我们更仔细地考察问题的根源。设 $\mathscr{S}$ 为所有系统事件的集合。我们引入一个事件集合 $\mathscr{L}$，它包含 $\mathscr{S}$ 中的事件以及所有其他相关的外部事件（例如我们例子中的电话呼叫）。用 $\boldsymbol{\to}$ 表示 $\mathscr{L}$ 上的 “happened before” 关系。在我们的例子中，有 $\text{A} \boldsymbol{\to} \text{B}$，但 $\text{A} \nrightarrow \text{B}$。显而易见，任何完全基于 $\mathscr{S}$ 中的事件、且不将这些事件以任何方式与 $\mathscr{L}$ 中的其他事件联系起来的算法，都无法保证请求 A 被排在请求 B 之前。

有两种可能的方法来避免这种 anomalous behavior。第一种方法是显式地将关于顺序 $\boldsymbol{\to}$ 的必要信息引入系统。在我们的例子中，发出请求 A 的人可以从系统获得该请求的 timestamp $T_{\text{A}}$。在发出请求 B 时，他的朋友可以指定给 B 分配一个晚于 $T_{\text{A}}$ 的 timestamp。这把避免 anomalous behavior 的责任交给了用户。

第二种方法是构建一个满足以下条件的时钟系统。

**Strong Clock Condition.** 对 $\mathscr{S}$ 中的任意事件 $a, b$：

$$\text{if } a \boldsymbol{\to} b \text{ then } C\langle a \rangle < C\langle b \rangle.$$

这比普通的 Clock Condition 更强，因为 $\boldsymbol{\to}$ 是比 $\to$ 更强的关系。我们的 logical clocks 一般不满足它。

让我们将 $\mathscr{L}$ 等同于物理时空中的某个“真实”事件集合，并令 $\boldsymbol{\to}$ 为狭义相对论定义的事件 partial ordering。宇宙的奥秘之一是：有可能构建一个彼此完全独立运行的 **physical clocks** 系统，它能满足 Strong Clock Condition。因此，我们可以用 physical clocks 来消除 anomalous behavior。现在我们将注意力转向这类时钟。

## 物理时钟（Physical Clocks）

让我们在时空图中引入一个物理时间坐标，并令 $C_i(t)$ 表示时钟 $C_i$ 在物理时间 $t$ 时的读数。⁸ 为了数学上的方便，我们假设时钟是连续运行的，而不是以离散的 “ticks” 运行。（离散时钟可以看作是在读数上最多有 $\frac{1}{2}$ 个 “tick” 误差的连续时钟。）更精确地说，我们假设 $C_i(t)$ 是关于 $t$ 的连续、可微函数，仅在时钟被重置（reset）处存在孤立的跳跃间断点。那么 $dC_i(t)/dt$ 就表示时钟在时间 $t$ 运行的速率。

为了使时钟 $C_i$ 成为真正的 physical clock，它必须以近似正确的速率运行。也就是说，对于所有 $t$，必须有 $dC_i(t)/dt \approx 1$。更精确地说，我们将假设满足以下条件：

- **PC1.** 存在常数 $\kappa \ll 1$，使得对所有 $i$：

$$|dC_i(t)/dt - 1| < \kappa.$$

对于典型的晶体控制时钟（crystal controlled clocks），$\kappa \le 10^{-6}$。

仅让各个时钟单独以近似正确的速率运行还不够。它们还必须被同步，使得对所有 $i, j$ 和 $t$，都有 $C_i(t) \approx C_j(t)$。更精确地说，必须存在足够小的常数 $\epsilon$，使得以下条件成立：

- **PC2.** 对所有 $i, j$：

$$|C_i(t) - C_j(t)| < \epsilon.$$

如果我们将图 2 中的垂直距离视为物理时间，那么 PC2 表示单条 tick line 的高度变化小于 $\epsilon$。

由于两个不同的时钟永远不会以完全相同的速率运行，它们将倾向于漂移得越来越远。因此，我们必须设计一个算法来确保 PC2 始终成立。不过，首先让我们检查 $\kappa$ 和 $\epsilon$ 必须多小才能防止 anomalous behavior。我们必须确保相关物理事件系统 $\mathscr{L}$ 满足 Strong Clock Condition。假设我们的时钟满足普通的 Clock Condition，因此我们只需在 $a$ 和 $b$ 是 $\mathscr{S}$ 中满足 $a \nrightarrow b$ 的事件时，要求 Strong Clock Condition 成立即可。因此，我们只需考虑发生在不同 processes 中的事件。

设 $\mu$ 是一个这样的数：如果事件 $a$ 发生在物理时间 $t$，且另一个 process 中的事件 $b$ 满足 $a \boldsymbol{\to} b$，则 $b$ 发生在物理时间 $t + \mu$ 之后。换言之，$\mu$ 小于进程间消息的最短传输时间。我们总可以取 $\mu$ 等于 processes 之间的最短距离除以光速。不过，根据 $\mathscr{L}$ 中消息的传输方式，$\mu$ 可能会大得多。

为了避免 anomalous behavior，我们必须确保对任意 $i, j$ 和 $t$，都有 $C_i(t + \mu) - C_j(t) > 0$。将其与 PC1 和 PC2 结合起来，可以按如下方式将所需的 $\kappa$ 和 $\epsilon$ 的小程度与 $\mu$ 的值关联起来。我们假设重置时钟时，总是向前拨动而从不向后拨动。（向后拨动可能会导致 C1 被违反。）PC1 随后蕴含着 $C_i(t + \mu) - C_i(t) > (1 - \kappa)\mu$。利用 PC2，很容易推导出：如果以下不等式成立，则 $C_i(t + \mu) - C_j(t) > 0$：

$$\epsilon / (1 - \kappa) \le \mu.$$

该不等式连同 PC1 和 PC2 一起蕴含了 anomalous behavior 是不可能发生的。

现在我们描述确保 PC2 成立的算法。设 $m$ 是一条在物理时间 $t$ 发送、在时间 $t'$ 接收的消息。我们定义 $\nu_m = t' - t$ 为消息 $m$ 的 **total delay**（总延迟）。接收 $m$ 的 process 当然不会知道这个延迟。然而，我们假设接收 process 知道某个最小延迟 $\mu_m \ge 0$，使得 $\mu_m \le \nu_m$。我们称 $\xi_m = \nu_m - \mu_m$ 为消息的 **unpredictable delay**（不可预测延迟）。

现在我们将规则 IR1 和 IR2 针对我们的 physical clocks 特化如下：

- **IR1′.** 对每个 $i$，如果 $P_i$ 在物理时间 $t$ 没有收到消息，则 $C_i$ 在 $t$ 处可微，且 $dC_i(t)/dt > 0$。
- **IR2′.** (a) 如果 $P_i$ 在物理时间 $t$ 发送消息 $m$，则 $m$ 包含 timestamp $T_m = C_i(t)$。(b) 在时间 $t'$ 收到消息 $m$ 时，process $P_j$ 将 $C_j(t')$ 设置为 $\max(C_j(t' - 0), T_m + \mu_m)$。⁹

尽管这些规则在形式上是用物理时间参数指定的，但 process 只需要知道自己的时钟读数以及它所收到消息的 timestamps。为了数学上的方便，我们假设每个事件发生在物理时间的精确瞬时，且同一 process 中的不同事件发生在不同时间。那么这些规则就是规则 IR1 和 IR2 的特化，因此我们的时钟系统满足 Clock Condition。真实事件具有有限持续时间这一事实在实现该算法时不会造成困难。实现中唯一需要真正关心的问题是确保离散时钟的 ticks 足够频繁，以便维持 C1。

现在我们证明该时钟同步算法可用于满足条件 PC2。我们假设 process 系统由一个有向图描述，其中从 process $P_i$ 到 process $P_j$ 的弧表示一条消息直接从 $P_i$ 发送到 $P_j$ 的通信线路。如果对任意 $t$，$P_i$ 在物理时间 $t$ 和 $t + \tau$ 之间至少向 $P_j$ 发送一条消息，我们就说每 $\tau$ 秒在这条弧上发送一条消息。有向图的 **diameter**（直径）是最小的正整数 $d$，使得对任意一对不同的 processes $P_j, P_k$，都存在一条从 $P_j$ 到 $P_k$ 且至多包含 $d$ 条弧的路径。

除了确立 PC2 外，以下定理还界定了系统刚启动时时钟达到同步所需的时间。

**THEOREM.** 假设一个直径为 $d$ 的强连通 process 图始终遵守规则 IR1′ 和 IR2′。假设对任意消息 $m$，都有 $\mu_m \le \mu$（$\mu$ 为某个常数），且对所有 $t \ge t_0$：

- (a) PC1 成立。
- (b) 存在常数 $\tau$ 和 $\xi$，使得每 $\tau$ 秒在每条弧上都会发送一条 unpredictable delay 小于 $\xi$ 的消息。

则对所有 $t \gtrsim t_0 + \tau d$，PC2 以 $\epsilon \approx d(2\kappa\tau + \xi)$ 满足，其中近似假设 $\mu + \xi \ll \tau$。

该定理的证明出人意料地困难，已在附录（Appendix）中给出。关于同步 physical clocks 的问题已有大量研究。我们建议读者参阅 [4] 以了解该主题的介绍。文献中描述的方法对于估计消息延迟 $\mu_m$ 和调整时钟频率 $dC_i/dt$（对于允许此类调整的时钟）很有用。然而，时钟从不向后拨动的要求似乎使我们的情况与先前研究的情况有所不同，我们相信该定理是一个新的结果。

> **脚注 8**：我们将假设一个牛顿时空（Newtonian space-time）。如果时钟的相对运动或引力效应不可忽略，则必须通过从固有时（proper time）变换到任意选择的时间坐标来从实际时钟读数推导出 $C_i(t)$。
>
> **脚注 9**：$C_j(t' - 0) = \lim_{\delta \to 0} C_j(t' - |\delta|)$。

## 结论（Conclusion）

我们已经看到，“happening before” 的概念定义了分布式多进程系统中事件的一个不变的 partial ordering。我们描述了一种将该 partial ordering 扩展为某种程度上任意的 total ordering 的算法，并展示了如何利用这种 total ordering 来解决一个简单的 synchronization problem。未来的一篇论文将展示如何扩展该方法以解决任何 synchronization problem。

该算法定义的 total ordering 在某种程度上是任意的。如果它与系统用户感知到的顺序不一致，就可能产生 anomalous behavior。这可以通过使用适当同步的 physical clocks 来预防。我们的定理展示了这些时钟可以同步到多么接近的程度。

在 distributed system 中，重要的是要认识到事件发生的顺序只是一个 partial ordering。我们相信这一思想对于理解任何多进程系统都很有用。它应当有助于人们独立于用于解决问题的机制来理解多进程的基本问题。

## 附录（Appendix）

### 定理的证明（Proof of the Theorem）

对任意 $i$ 和 $t$，我们定义 $C_i^t$ 为一个在时间 $t$ 被设为等于 $C_i$、以与 $C_i$ 相同速率运行但**从不重置**的时钟。换言之，对所有 $t' \ge t$：

$$C_i^t(t') = C_i(t) + \int_t^{t'} [dC_i(t)/dt]\,dt \tag{1}$$

注意，对所有 $t' \ge t$ 有：

$$C_i(t') \ge C_i^t(t'). \tag{2}$$

假设 process $P_1$ 在时间 $t_1$ 向 process $P_2$ 发送一条消息，该消息在时间 $t_2$ 以 unpredictable delay $\le \xi$ 被接收，其中 $t_0 \le t_1 \le t_2$。那么对所有 $t \ge t_2$，我们有：

$$\begin{aligned}
C_2^{t_2}(t) &\ge C_2^{t_2}(t_2) + (1 - \kappa)(t - t_2) && \text{[by (1) and PC1]} \\
&\ge C_1(t_1) + \mu_m + (1 - \kappa)(t - t_2) && \text{[by IR2'(b)]} \\
&= C_1(t_1) + (1 - \kappa)(t - t_1) - [(t_2 - t_1) - \mu_m] + \kappa(t_2 - t_1) \\
&\ge C_1(t_1) + (1 - \kappa)(t - t_1) - \xi.
\end{aligned}$$

因此，在这些假设下，对所有 $t \ge t_2$ 我们有：

$$C_2^{t_2}(t) \ge C_1(t_1) + (1 - \kappa)(t - t_1) - \xi. \tag{3}$$

现在假设对 $i = 1, \dots, n$，我们有 $t_i \le t_i' < t_{i+1}$，$t_0 \le t_1$，且在时间 $t_i'$ process $P_i$ 向 process $P_{i+1}$ 发送一条消息，该消息在时间 $t_{i+1}$ 以小于 $\xi$ 的 unpredictable delay 被接收。那么重复应用不等式 (3) 可得，对 $t \ge t_{n+1}$：

$$C_{n+1}^{t_{n+1}}(t) \ge C_1(t_1') + (1 - \kappa)(t - t_1') - n\xi. \tag{4}$$

由 PC1、IR1′ 和 IR2′ 我们推导出：

$$C_1(t_1') \ge C_1(t_1) + (1 - \kappa)(t_1' - t_1).$$

将其与 (4) 结合并使用 (2)，我们得到对 $t \ge t_{n+1}$：

$$C_{n+1}(t) \ge C_1(t_1) + (1 - \kappa)(t - t_1) - n\xi. \tag{5}$$

对于任意两个 processes $P$ 和 $P'$，我们可以找到一个 processes 序列 $P = P_0, P_1, \dots, P_{n+1} = P'$，$n \le d$，且对于每个 $i$ 都有从 $P_i$ 到 $P_{i+1}$ 的通信弧。根据假设 (b)，我们可以找到时间 $t_i, t_i'$ 满足 $t_i' - t_i \le \tau$ 以及 $t_{i+1} - t_i' \le \nu$，其中 $\nu = \mu + \xi$。因此，每当 $t \ge t_1 + d(\tau + \nu)$ 时，形式为 (5) 的不等式在 $n \le d$ 下成立。对于任意 $i, j$ 和任意满足 $t_1 \ge t_0$ 及 $t \ge t_1 + d(\tau + \nu)$ 的 $t, t_1$，我们因此有：

$$C_i(t) \ge C_j(t_1) + (1 - \kappa)(t - t_1) - d\xi. \tag{6}$$

现在设 $m$ 是任意 timestamp 为 $T_m$ 的消息，并假设它在时间 $t$ 发送、在时间 $t'$ 接收。我们假想 $m$ 有一个时钟 $C_m$，它以恒定速率运行，使得 $C_m(t) = t_m$ 且 $C_m(t') = t_m + \mu_m$。那么 $\mu_m \le t' - t$ 意味着 $dC_m/dt \le 1$。规则 IR2′(b) 只是简单地将 $C_j(t')$ 设为 $\max(C_j(t' - 0), C_m(t'))$。因此，时钟只是通过被设置为等于其他时钟来重置。

对于任意时间 $t_x \ge t_0 + \mu/(1 - \kappa)$，设 $C_x$ 是在时间 $t_x$ 具有最大值的时钟。由于所有时钟的运行速率都小于 $1 + \kappa$，对所有 $i$ 和所有 $t \ge t_x$，我们有：

$$C_i(t) \le C_x(t_x) + (1 + \kappa)(t - t_x). \tag{7}$$

现在我们考虑以下两种情况：(i) $C_x$ 是 process $P_q$ 的时钟 $C_q$。(ii) $C_x$ 是 process $P_q$ 在时间 $t_1$ 发送的消息 $m$ 的时钟 $C_m$。在情况 (i) 中，(7) 简单地变为：

$$C_i(t) \le C_q(t_x) + (1 + \kappa)(t - t_x). \tag{8i}$$

在情况 (ii) 中，由于 $C_m(t_1) = C_q(t_1)$ 且 $dC_m/dt \le 1$，我们有：

$$C_x(t_x) \le C_q(t_1) + (t_x - t_1).$$

因此，(7) 给出：

$$C_i(t) \le C_q(t_1) + (1 + \kappa)(t - t_1). \tag{8ii}$$

由于 $t_x \ge t_0 + \mu/(1 - \kappa)$，我们得到：

$$\begin{aligned}
C_q(t_x - \mu/(1 - \kappa)) &\le C_q(t_x) - \mu && \text{[by PC1]} \\
&\le C_m(t_x) - \mu && \text{[by choice of } m\text{]} \\
&\le C_m(t_x) - (t_x - t_1)\mu_m/\nu_m && [\mu_m \le \mu,\; t_x - t_1 \le \nu_m] \\
&= T_m && \text{[by definition of } C_m\text{]} \\
&= C_q(t_1) && \text{[by IR2'(a)]}.
\end{aligned}$$

因此，$C_q(t_x - \mu/(1 - \kappa)) \le C_q(t_1)$，故 $t_x - t_1 \le \mu/(1 - \kappa)$，从而 $t_1 \ge t_0$。

在情况 (i) 中令 $t_1 = t_x$，我们可以结合 (8i) 和 (8ii) 推导出：对任意满足 $t \ge t_x \ge t_0 + \mu/(1 - \kappa)$ 的 $t, t_x$，存在一个 process $P_q$ 和一个满足 $t_x - \mu/(1 - \kappa) \le t_1 \le t_x$ 的时间 $t_1$，使得对所有 $i$：

$$C_i(t) \le C_q(t_1) + (1 + \kappa)(t - t_1). \tag{9}$$

选择满足 $t \ge t_x + d(\tau + \nu)$ 的 $t$ 和 $t_x$，我们可以结合 (6) 和 (9) 得出结论：存在一个 $t_1$ 和一个 process $P_q$，使得对所有 $i$：

$$C_q(t_1) + (1 - \kappa)(t - t_1) - d\xi \le C_i(t) \le C_q(t_1) + (1 + \kappa)(t - t_1). \tag{10}$$

令 $t = t_x + d(\tau + \nu)$，我们得到：

$$d(\tau + \nu) \le t - t_1 \le d(\tau + \nu) + \mu/(1 - \kappa).$$

将其与 (10) 结合，我们得到：

$$C_q(t_1) + (t - t_1) - \kappa d(\tau + \nu) - d\xi \le C_i(t) \le C_q(t_1) + (t - t_1) + \kappa[d(\tau + \nu) + \mu/(1 - \kappa)]. \tag{11}$$

使用假设 $\kappa \ll 1$ 以及 $\mu \le \nu \ll \tau$，我们可以将 (11) 重写为以下近似不等式：

$$C_q(t_1) + (t - t_1) - d(\kappa\tau + \xi) \lesssim C_i(t) \lesssim C_q(t_1) + (t - t_1) + d\kappa\tau. \tag{12}$$

由于这对所有 $i$ 成立，我们得到：

$$|C_i(t) - C_j(t)| \lesssim d(2\kappa\tau + \xi),$$

且这对所有 $t \gtrsim t_0 + d\tau$ 成立。$\square$

注意，在假设 $\mu + \xi \ll \tau$ 不成立的情况下，证明中的关系式 (11) 给出了 $|C_i(t) - C_j(t)|$ 的一个精确上界。对证明的考察还提示了一种快速初始化时钟或在时钟因故失步时重新同步它们的简单方法：每个 process 发送一条消息，该消息被中继给所有其他 process。该过程可以由任何 process 发起，假设每条消息的 unpredictable delay 小于 $\xi$，完成同步所需的时间少于 $2d(\mu + \xi)$ 秒。

---

*Acknowledgment.* The use of timestamps to order operations, and the concept of anomalous behavior are due to Paul Johnson and Robert Thomas.

Received March 1976; revised October 1977

## References

1. Schwartz, J.T. *Relativity in Illustrations*. New York U. Press, New York, 1962.
2. Taylor, E.F., and Wheeler, J.A. *Space-Time Physics*, W.H. Freeman, San Francisco, 1966.
3. Lamport, L. The implementation of reliable distributed multiprocess systems. To appear in *Computer Networks*.
4. Ellingson, C., and Kulpinski, R.J. Dissemination of system-time. *IEEE Trans. Comm. Com-23*, 5 (May 1973), 605–624.
