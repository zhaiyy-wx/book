# In Search of an Understandable Consensus Algorithm (Extended Version)

> Diego Ongaro and John Ousterhout, Stanford University
> Extended version of USENIX ATC '14 (`[32]`). Published May 20, 2014.
> 注：本技术报告为 `[32]` 的扩展版本，原版中以页边灰条标示了新增材料。

## 摘要

Raft 是一种用于管理 replicated log 的 consensus algorithm。它产生的结果与 (multi-)Paxos 等价，效率也与 Paxos 相当，但它的结构与 Paxos 不同；这使得 Raft 比 Paxos 更容易理解，也为构建实用系统提供了更好的基础。为了增强可理解性，Raft 将 consensus 的关键要素——如 leader election、log replication 和 safety——分离出来，并强制执行更强程度的一致性（coherency），以减少需要考虑的状态数量。一项 user study 的结果表明，学生学习 Raft 比学习 Paxos 更容易。Raft 还包含一种用于变更 cluster membership 的新机制，它使用相互重叠的 majorities 来保证 safety。

## 1. 引言

consensus algorithms 允许一组机器作为一个协调一致的群体协同工作，并且能够在部分成员发生故障的情况下继续运行。正因为如此，它们在构建可靠的大规模软件系统中起着关键作用。在过去十年中，Paxos [15, 16] 主导了关于 consensus algorithms 的讨论：大多数 consensus 实现都基于 Paxos 或受其影响，Paxos 也已成为向学生讲授 consensus 的主要载体。

不幸的是，尽管已经有过许多试图让 Paxos 更易懂的努力，它仍然相当难以理解。此外，它的架构需要经过复杂的修改才能支持实用系统。结果，无论系统构建者还是学生，都在 Paxos 上举步维艰。

在我们自己也被 Paxos 折磨之后，我们开始寻找一种新的 consensus algorithm，希望它能为系统构建和教学提供更好的基础。我们的做法有点与众不同：我们把「可理解性」（understandability）作为首要目标——我们能否定义一种面向实用系统的 consensus algorithm，并用一种比 Paxos 明显更容易学习的方式来描述它？此外，我们还希望该算法有助于培养对系统构建者至关重要的直觉（intuitions）。重要的不仅是算法能正确工作，还在于为什么它能工作应当一目了然。

这项工作的成果是一种名为 Raft 的 consensus algorithm。在设计 Raft 时，我们应用了特定的技术来提高可理解性，包括分解（decomposition：Raft 将 leader election、log replication 和 safety 分离开来）以及状态空间缩减（state space reduction：相对于 Paxos，Raft 降低了 nondeterminism 的程度，并减少了服务器之间可能出现不一致的方式）。在两所大学对 43 名学生开展的 user study 显示，Raft 比 Paxos 明显更容易理解：在学习完两种算法之后，其中 33 名学生回答 Raft 相关问题的表现优于回答 Paxos 相关问题的表现。

Raft 在许多方面与现有的 consensus algorithms 相似（最显著的是 Oki 和 Liskov 的 Viewstamped Replication [29, 22]），但它具有若干新颖特性：

- **Strong leader**：Raft 采用比其他 consensus algorithms 更强形式的领导机制。例如，log entries 只从 leader 流向其他服务器。这简化了对 replicated log 的管理，并使 Raft 更易于理解。
- **Leader election**：Raft 使用随机化定时器（randomized timers）来选举 leaders。这只是在任何 consensus algorithm 都已经需要的 heartbeats 之上增加了一小部分机制，却能简单而快速地解决冲突。
- **Membership changes**：Raft 用于变更集群中服务器集合的机制采用了一种新的 joint consensus 方法，在过渡期间，两种不同 configuration 的 majorities 会相互重叠。这使得集群在 configuration 变更期间能够继续正常运行。

我们相信，无论是出于教学目的，还是作为实现的基础，Raft 都优于 Paxos 和其他 consensus algorithms。它比其他算法更简单、更易懂；它的描述足够完整，能够满足实用系统的需求；它已经有了若干开源实现，并被多家公司采用；它的 safety 属性已经经过了形式化规约与证明；而且它的效率与其他算法相当。

本文其余部分将介绍 replicated state machine 问题（第 2 节），讨论 Paxos 的优点与缺点（第 3 节），阐述我们在可理解性方面的总体设计方法（第 4 节），给出 Raft consensus algorithm（第 5–8 节），对 Raft 进行评估（第 9 节），并讨论相关工作（第 10 节）。

## 2. 复制状态机（Replicated State Machines）

consensus algorithms 通常出现在 replicated state machines [37] 的语境中。在这种方法中，一组服务器上的 state machines 计算出同一状态的完全相同的副本，并且即使部分服务器宕机也能继续运行。replicated state machines 被用于解决分布式系统中的各种容错问题。例如，具有单个 cluster leader 的大规模系统，如 GFS [8]、HDFS [38] 和 RAMCloud [33]，通常会使用一个独立的 replicated state machine 来管理 leader election，并存储必须在 leader 崩溃后依然存活的 configuration 信息。replicated state machines 的例子包括 Chubby [2] 和 ZooKeeper [11]。

![Figure 1: Replicated state machine architecture](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig1_replicated_state_machine.png)

> **Figure 1**：Replicated state machine architecture。consensus algorithm 管理一个包含来自客户端的 state machine commands 的 replicated log。各 state machines 按相同序列处理日志中的命令，因此它们产生相同的输出。

replicated state machines 通常使用 replicated log 来实现，如图 1 所示。每台服务器都存储一个包含一系列命令的 log，其 state machine 按顺序执行这些命令。每个 log 都包含相同的命令且顺序相同，因此每个 state machine 都处理相同的命令序列。由于 state machines 是确定性的（deterministic），每个 state machine 都会计算出相同的状态和相同的输出序列。

保持 replicated log 的一致性是 consensus algorithm 的职责。服务器上的 consensus module 接收来自客户端的命令并将其添加到自己的 log 中。它与其他服务器上的 consensus modules 通信，以确保即使有部分服务器发生故障，每个 log 最终也会以相同的顺序包含相同的请求。一旦命令被正确地复制，每台服务器的 state machine 就会按 log 顺序处理它们，并将输出返回给客户端。结果，这些服务器在外部看来就仿佛组成了一个单一的、高可靠的 state machine。

面向实用系统的 consensus algorithms 通常具有以下属性：

- 它们在所有非拜占庭（non-Byzantine）条件下都能保证 **safety**（绝不返回错误结果），这些条件包括网络延迟、分区（partitions）以及丢包、重复和乱序。
- 只要集群中任意一个 **majority** 的服务器处于运行状态，且能够彼此通信并与客户端通信，它们就能完全正常工作（**available**）。因此，一个典型的五节点集群可以容忍任意两台服务器故障。服务器被假设为通过停机（stopping）发生故障；它们之后可以从 stable storage 上的状态恢复并重新加入集群。
- 它们不依赖时序（timing）来保证 log 的一致性：故障时钟和极端的消息延迟，在最坏情况下只会导致 availability 问题。
- 在常见情况下，只要集群中的一个 majority 对单轮 remote procedure calls（RPCs）做出了响应，一条命令就可以完成；少数慢速服务器不必影响系统的整体性能。

## 3. Paxos 有什么问题？（What's Wrong with Paxos?）

在过去十年中，Leslie Lamport 的 Paxos 协议 [15] 几乎成了 consensus 的同义词：它是课程中最常讲授的协议，也是大多数 consensus 实现的出发点。Paxos 首先定义了一个能够就单个决策（例如单个 replicated log entry）达成一致的协议。我们将这一子集称为 **single-decree Paxos**。随后，Paxos 将该协议的多个实例组合起来，以支持一系列决策，例如一个 log（**multi-Paxos**）。Paxos 同时保证了 safety 和 liveness，并支持 cluster membership 的变更。它的正确性已经得到了证明，在正常情况下也很高效。

不幸的是，Paxos 有两个显著的缺陷。第一个缺陷是 **Paxos 异常难以理解**。它的完整阐述 [15] 以晦涩难懂而著称；很少有人能够理解它，而且即便理解了也需要付出巨大的努力。因此，已经出现过多次尝试用更简单的话来解释 Paxos [16, 20, 21]。这些解释都集中在 single-decree 子集上，但即便如此仍然充满挑战。我们在 NSDI 2012 上对参会者做的一项非正式调查显示，即使在经验丰富的研究人员中，也很少有人对 Paxos 感到得心应手。我们自己也在 Paxos 上挣扎过：直到读了好几份简化解释、并设计出我们自己的替代协议之后，我们才理解了完整的协议，整个过程花了将近一年时间。

我们推测，Paxos 的晦涩源于它选择将 single-decree 子集作为基础。single-decree Paxos 既紧凑又微妙：它被分为两个阶段，这两个阶段既没有简单直观的解释，也无法被独立理解。正因如此，很难就「为什么 single-decree 协议能够工作」建立起直觉。而 multi-Paxos 的组合规则又增加了大量额外的复杂性和微妙之处。我们相信，就多个决策（即一个 log，而不是单个 entry）达成 consensus 的整体问题，可以用其他更直接、更显而易见的方式来分解。

Paxos 的第二个问题是，**它没有为构建实用实现提供良好的基础**。原因之一是不存在被广泛认同的 multi-Paxos 算法。Lamport 的描述主要围绕 single-decree Paxos；他勾勒了实现 multi-Paxos 的可能思路，但缺失了许多细节。已经有多项工作试图充实和优化 Paxos，例如 [26]、[39] 和 [13]，但它们彼此不同，也与 Lamport 的草图不同。像 Chubby [4] 这样的系统实现了类似 Paxos 的算法，但在大多数情况下它们的细节并未公开发表。

此外，Paxos 的架构对于构建实用系统而言也很糟糕；这是 single-decree 分解带来的另一个后果。例如，独立地选出一批 log entries 再将它们拼合为一个顺序 log，几乎没有任何好处；这只会增加复杂性。围绕一个 log 来设计系统要更简单、更高效，新 entries 按照受约束的顺序依次追加。另一个问题是，Paxos 在核心处采用了一种对称的对等（peer-to-peer）方法（尽管它最终也建议将一种弱形式的 leadership 作为性能优化）。这在只做单个决策的简化世界里有道理，但很少有实用系统采用这种方式。如果需要做出一系列决策，先选举一个 leader，再由 leader 来协调决策，会更简单、也更快。

结果，实用系统与 Paxos 几乎毫无相似之处。每个实现都是从 Paxos 开始，发现实现它的重重困难，然后开发出一种截然不同的架构。这既耗时又容易出错，而理解 Paxos 的困难进一步加剧了这个问题。Paxos 的表述方式也许适合用于证明其正确性定理，但真实实现与 Paxos 相差如此之大，以至于那些证明几乎没有什么价值。Chubby 实现者们的以下评论颇具代表性：

> Paxos 算法的描述与现实世界系统的需求之间存在着巨大的鸿沟……最终的系统将基于一个未经证明的协议 [4]。

正是因为这些问题，我们得出结论：无论对于系统构建还是教学，Paxos 都不是一个好的基础。鉴于 consensus 在大规模软件系统中的重要性，我们决定尝试设计一种具有比 Paxos 更好特性的替代 consensus algorithm。Raft 就是这项实验的结果。

## 4. 为可理解性而设计（Designing for Understandability）

在设计 Raft 时，我们有几个目标：它必须为系统构建提供一个完整且实用的基础，从而显著减少开发者所需的设计工作量；它必须在所有条件下都是 safe 的，并在典型运行条件下是 available 的；它还必须在常见操作上保持高效。但我们最重要的目标——也是最困难的挑战——是**可理解性（understandability）**。必须让广大读者能够轻松地理解该算法。此外，还必须能够就该算法建立直觉，以便系统构建者能够做出真实实现中不可避免的扩展。

在 Raft 的设计过程中，有许多地方需要我们在多种替代方案之间做选择。在这些情况下，我们依据可理解性来评估各方案：解释每种方案有多难（例如，它的状态空间有多复杂？它有没有微妙的隐含后果？），以及读者要完全理解该方法及其影响有多容易？

我们承认，这类分析带有很强的主观性；尽管如此，我们还是使用了两种普遍适用的技术。第一种技术是众所周知的**问题分解（problem decomposition）**：只要可能，我们就把问题划分为相对独立的部分，使它们能够被相对独立地求解、解释和理解。例如，在 Raft 中，我们将 leader election、log replication、safety 和 membership changes 分离开来。

第二种技术是**通过减少需要考虑的状态数量来简化状态空间（state space reduction）**，使系统更加连贯一致（coherent），并尽可能消除 nondeterminism。具体来说，logs 不允许存在空洞（holes），并且 Raft 限制了 logs 彼此之间可能出现不一致的方式。尽管在大多数情况下我们都试图消除 nondeterminism，但在某些场合，nondeterminism 实际上反而能提高可理解性。特别是随机化方法虽然引入了 nondeterminism，但它们往往通过以相似的方式处理所有可能的选择（「随便选一个，无所谓」）来缩小状态空间。我们正是利用随机化来简化 Raft 的 leader election 算法。

## 5. Raft 共识算法（The Raft Consensus Algorithm）

Raft 是一种用于管理第 2 节所述形式的 replicated log 的算法。Figure 2 以浓缩形式总结了该算法以供参考，Figure 3 列出了该算法的关键属性；这些图中的各个要素将在本节其余部分逐一讨论。

### Figure 2: Raft consensus algorithm 浓缩汇总

> 排除 membership changes 和 log compaction。左上（下表「State」）及右侧「Rules for Servers」描述的服务器行为是一组独立且重复触发的规则。`§5.2` 等节号指示对应特性的讨论位置。形式化规约 [31] 更精确地描述了该算法。

#### State

**Persistent state on all servers**（在响应 RPCs 之前先更新到 stable storage）：

| 字段 | 说明 |
| --- | --- |
| `currentTerm` | 服务器见过的最新 term（首次启动时初始化为 0，单调递增） |
| `votedFor` | 在当前 term 中收到投票的 `candidateId`（如果没有则为 `null`） |
| `log[]` | log entries；每个 entry 包含供 state machine 执行的命令，以及 leader 收到该 entry 时的 term（第一个 index 为 1） |

**Volatile state on all servers**：

| 字段 | 说明 |
| --- | --- |
| `commitIndex` | 已知已 committed 的最高 log entry 的 index（初始化为 0，单调递增） |
| `lastApplied` | 已应用到 state machine 的最高 log entry 的 index（初始化为 0，单调递增） |

**Volatile state on leaders**（选举后重新初始化）：

| 字段 | 说明 |
| --- | --- |
| `nextIndex[]` | 对于每台服务器，要发送给该服务器的下一个 log entry 的 index（初始化为 leader 的 last log index + 1） |
| `matchIndex[]` | 对于每台服务器，已知已复制到该服务器上的最高 log entry 的 index（初始化为 0，单调递增） |

#### AppendEntries RPC

由 leader 调用以复制 log entries（§5.3）；也用作 heartbeat（§5.2）。

**Arguments**：

| 参数 | 说明 |
| --- | --- |
| `term` | leader 的 term |
| `leaderId` | 以便 follower 可以重定向客户端 |
| `prevLogIndex` | 紧邻新 entries 之前的那个 log entry 的 index |
| `prevLogTerm` | `prevLogIndex` 对应 entry 的 term |
| `entries[]` | 要存储的 log entries（用于 heartbeat 时为空；为了效率可能一次发送多条） |
| `leaderCommit` | leader 的 `commitIndex` |

**Results**：

| 返回值 | 说明 |
| --- | --- |
| `term` | `currentTerm`，供 leader 更新自身 |
| `success` | 如果 follower 包含匹配 `prevLogIndex` 和 `prevLogTerm` 的 entry 则为 `true` |

**Receiver implementation**：
1. 如果 `term < currentTerm`，返回 `false`（§5.1）
2. 如果 log 在 `prevLogIndex` 处不包含 term 匹配 `prevLogTerm` 的 entry，返回 `false`（§5.3）
3. 如果已有的 entry 与新 entry 冲突（index 相同但 term 不同），删除该已有 entry 及其之后的所有 entries（§5.3）
4. 追加 log 中尚未包含的任何新 entries
5. 如果 `leaderCommit > commitIndex`，设置 `commitIndex = min(leaderCommit, index of last new entry)`

#### RequestVote RPC

由 candidates 调用以收集选票（§5.2）。

**Arguments**：

| 参数 | 说明 |
| --- | --- |
| `term` | candidate 的 term |
| `candidateId` | 请求投票的 candidate |
| `lastLogIndex` | candidate 的最后一个 log entry 的 index（§5.4） |
| `lastLogTerm` | candidate 的最后一个 log entry 的 term（§5.4） |

**Results**：

| 返回值 | 说明 |
| --- | --- |
| `term` | `currentTerm`，供 candidate 更新自身 |
| `voteGranted` | `true` 表示 candidate 获得了投票 |

**Receiver implementation**：
1. 如果 `term < currentTerm`，返回 `false`（§5.1）
2. 如果 `votedFor` 为 `null` 或 `candidateId`，且 candidate 的 log 至少与接收者的 log 一样新（at least as up-to-date），则投出赞成票（§5.2, §5.4）

#### Rules for Servers

**All Servers**：
- 如果 `commitIndex > lastApplied`：递增 `lastApplied`，将 `log[lastApplied]` 应用到 state machine（§5.3）
- 如果 RPC 请求或响应包含 `term T > currentTerm`：设置 `currentTerm = T`，转换为 follower（§5.1）

**Followers (§5.2)**：
- 响应来自 candidates 和 leaders 的 RPCs
- 如果 election timeout 到期前未收到来自当前 leader 的 AppendEntries RPC，也未向 candidate 投出选票：转换为 candidate

**Candidates (§5.2)**：
- 转换为 candidate 时，开始选举：
  - 递增 `currentTerm`
  - 为自己投票
  - 重置 election timer
  - 向所有其他服务器发送 RequestVote RPCs
- 如果收到来自 majority 服务器的选票：成为 leader
- 如果收到来自新 leader 的 AppendEntries RPC：转换为 follower
- 如果 election timeout 到期：开始新一轮选举

**Leaders**：
- 当选后：立即向每台服务器发送初始的空 AppendEntries RPCs（heartbeat）；在空闲期间重复发送以防止 election timeouts（§5.2）
- 如果收到来自客户端的命令：将 entry 追加到本地 log，在 entry 被应用到 state machine 后返回响应（§5.3）
- 如果对于某个 follower 有 `last log index ≥ nextIndex`：发送从 `nextIndex` 开始包含 log entries 的 AppendEntries RPC
  - 如果成功：更新该 follower 的 `nextIndex` 和 `matchIndex`（§5.3）
  - 如果 AppendEntries 因 log 不一致而失败：递减 `nextIndex` 并重试（§5.3）
- 如果存在一个 `N`，满足 `N > commitIndex`、majority 的 `matchIndex[i] ≥ N`，且 `log[N].term == currentTerm`：设置 `commitIndex = N`（§5.3, §5.4）。

---

### Figure 3: Raft 保证的关键属性

> Raft 保证以下每一条属性在任何时刻都为真。节号表示每一条属性的讨论位置。

| 属性 | 定义 | 节号 |
| --- | --- | --- |
| **Election Safety** | 在给定的 term 中，最多只能选出一个 leader。 | §5.2 |
| **Leader Append-Only** | leader 绝不覆盖或删除自己 log 中的 entries；它只追加新 entries。 | §5.3 |
| **Log Matching** | 如果两个 logs 包含一个 index 和 term 都相同的 entry，那么这两个 logs 在直到该给定 index 为止的所有 entries 上完全相同。 | §5.3 |
| **Leader Completeness** | 如果一个 log entry 在某个 term 中被 committed，那么该 entry 将出现在所有编号更高的 terms 的 leaders 的 logs 中。 | §5.4 |
| **State Machine Safety** | 如果一台服务器已经将给定 index 处的 log entry 应用到了它的 state machine，那么其他任何服务器都不会在相同的 index 处应用不同的 log entry。 | §5.4.3 |

---

Raft 通过以下方式实现 consensus：首先选举出一个明确的 **leader**，然后赋予该 leader 管理 replicated log 的全部职责。leader 接收来自客户端的 log entries，将它们复制到其他服务器上，并告知服务器何时可以安全地将 log entries 应用到各自的 state machines。拥有一个 leader 简化了对 replicated log 的管理。例如，leader 可以决定将新 entries 放在 log 的哪个位置，而无需咨询其他服务器，并且数据以简单的方式从 leader 流向其他服务器。leader 可能会发生故障或与其他服务器断开连接，在这种情况下，会选出一个新的 leader。

基于 leader 方法，Raft 将 consensus 问题分解为三个相对独立的子问题，分别在以下小节中讨论：

- **Leader election**：当现有 leader 发生故障时，必须选出一个新的 leader（第 5.2 节）。
- **Log replication**：leader 必须接收来自客户端的 log entries，并将它们复制到整个集群中，迫使其他 logs 与自己的 log 保持一致（第 5.3 节）。
- **Safety**：Raft 的关键 safety 属性是 Figure 3 中的 State Machine Safety 属性：如果任意服务器已将某个特定的 log entry 应用到其 state machine，那么其他任何服务器都不得在同一个 log index 处应用不同的命令。第 5.4 节描述 Raft 如何确保这一属性；解决方案涉及对第 5.2 节所述的选举机制增加一条额外限制。

在介绍了 consensus algorithm 之后，本节还将讨论 availability 问题以及时序（timing）在系统中的作用。

### 5.1 Raft 基础（Raft Basics）

一个 Raft 集群包含若干台服务器；五台是典型数量，它允许系统容忍两台服务器故障。在任何给定时刻，每台服务器都处于以下三种状态之一：**leader**、**follower** 或 **candidate**。正常运行时，恰好有一个 leader，所有其他服务器都是 followers。followers 是被动的：它们不会自行发起任何请求，而只是响应来自 leaders 和 candidates 的请求。leader 处理所有客户端请求（如果客户端联系了 follower，follower 会将其重定向给 leader）。第三种状态 candidate 用于选举新 leader，如第 5.2 节所述。Figure 4 展示了这些状态及其转换；这些转换将在下文中讨论。

![Figure 4: Server states](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig4_server_states.png)

> **Figure 4**：Server states。followers 只响应来自其他服务器的请求。如果一个 follower 没有收到通信，它会成为 candidate 并发起选举。获得整个集群 majority 选票的 candidate 会成为新的 leader。leaders 通常一直运行直到发生故障。

![Figure 5: Terms](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig5_terms.png)

> **Figure 5**：时间被划分为 terms，每个 term 都以一次选举开始。在一次成功的选举之后，单个 leader 管理集群直到该 term 结束。有些选举会失败，在这种情况下，该 term 会在没有选出 leader 的情况下结束。不同服务器可能在不同的时间观察到 terms 之间的切换。

Raft 将时间划分为任意长度的 **terms**，如图 5 所示。terms 用连续整数编号。每个 term 都以一次选举开始，在此期间一个或多个 candidates 尝试成为 leader，如第 5.2 节所述。如果一个 candidate 赢得了选举，它就会在该 term 的其余时间里担任 leader。在某些情况下，一次选举会导致 **split vote**。此时该 term 会在没有 leader 的情况下结束；不久后将开始一个新的 term（并伴随新一轮选举）。Raft 确保在任意给定的 term 中最多只有一个 leader。

不同服务器可能在不同的时间观察到 terms 之间的转换，而且在某些情况下，一台服务器可能观察不到某次选举，甚至观察不到整个 terms。terms 在 Raft 中充当逻辑时钟（logical clock）[14]，它们允许服务器检测过时信息（例如陈旧的 leaders）。每台服务器都存储一个 `currentTerm` 编号，该编号随时间单调递增。每当服务器之间通信时，都会交换 current terms；如果一台服务器的 current term 小于另一台的，它就会将自己的 current term 更新为更大的值。如果一个 candidate 或 leader 发现自己的 term 已经过时，它会立即退回 follower 状态。如果一台服务器收到带有过期 term 编号的请求，它会拒绝该请求。

Raft 服务器通过远程过程调用（RPCs）进行通信，基本的 consensus algorithm 只需要两种类型的 RPCs。`RequestVote RPC` 由 candidates 在选举期间发起（第 5.2 节），`AppendEntries RPC` 由 leaders 发起，用于复制 log entries 并提供一种形式的 heartbeat（第 5.3 节）。第 7 节增加了第三种 RPC，用于在服务器之间传输 snapshots。如果服务器没有及时收到响应，它们会重试 RPCs；为了获得最佳性能，它们会并行发起 RPCs。

### 5.2 领导人选举（Leader Election）

Raft 使用 heartbeat 机制来触发 leader election。服务器启动时，它们从 follower 状态开始。只要一台服务器持续收到来自 leader 或 candidate 的有效 RPCs，它就会保持在 follower 状态。leaders 定期向所有 followers 发送 heartbeats（不携带任何 log entries 的 AppendEntries RPCs），以维持自己的权威。如果一个 follower 在被称为 **election timeout** 的一段时间内没有收到任何通信，它就会认为不存在可用的 leader，并开始一次选举以选出新的 leader。

为了开始选举，follower 会递增它的 current term 并转换为 candidate 状态。随后，它为自己投票，并并行地向集群中的每一台其他服务器发起 RequestVote RPCs。candidate 会一直保持在该状态，直到以下三种情况之一发生：(a) 它赢得选举，(b) 另一台服务器确立自己为 leader，或者 (c) 一段时间过去后仍没有胜出者。以下各段分别讨论这三种结果。

如果一个 candidate 在同一个 term 中收到了来自整个集群 majority 服务器的选票，它就赢得了选举。在给定的 term 中，每台服务器最多只会投票给一个 candidate，遵循先到先得（first-come-first-served）原则（注：第 5.4 节会对投票增加一条额外限制）。majority 规则确保在特定 term 中最多只有一个 candidate 能够赢得选举（即 Figure 3 中的 Election Safety 属性）。一旦 candidate 赢得选举，它就成为 leader。随后它向所有其他服务器发送 heartbeat 消息，以确立自己的权威并阻止新的选举。

在等待选票期间，candidate 可能会收到来自另一台声称自己是 leader 的服务器的 AppendEntries RPC。如果该 leader 的 term（包含在其 RPC 中）至少与 candidate 的 current term 一样大，那么 candidate 就承认该 leader 是合法的，并返回 follower 状态。如果 RPC 中的 term 小于 candidate 的 current term，那么 candidate 会拒绝该 RPC 并继续保持在 candidate 状态。

第三种可能的结果是 candidate 既没有赢也没有输：如果许多 followers 同时成为 candidates，选票可能会被分散（split），以至于没有哪个 candidate 能获得 majority。当这种情况发生时，每个 candidate 都会超时，通过递增自己的 term 并发起另一轮 RequestVote RPCs 来开始新的选举。然而，如果没有额外的措施，split votes 可能会无限重复下去。

Raft 使用随机化的 **election timeouts** 来确保 split votes 很少发生，并且能够迅速得到解决。为了首先防止 split votes，election timeouts 从一个固定区间（例如 150–300ms）中随机选取。这会将各服务器错开，使得在大多数情况下只有一台服务器会超时；它会在其他服务器超时之前赢得选举并发送 heartbeats。处理 split votes 也采用同样的机制。每个 candidate 在选举开始时都会重启其随机化的 election timeout，并等待该 timeout 到期后才开始下一次选举；这降低了在新一轮选举中再次出现 split vote 的可能性。第 9.3 节显示，这种方法能够非常迅速地选出 leader。

![Figure 6: Logs](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig6_logs.png)

> **Figure 6**：Logs 由按顺序编号的 entries 组成。每个 entry 包含创建它时的 term（每个方框中的数字）以及一条供 state machine 执行的命令。如果将某个 entry 应用到 state machines 是安全的，那么该 entry 就被认为是 committed。

选举是可理解性如何指导我们在设计替代方案之间做出选择的一个例子。起初，我们计划使用一种排名（ranking）系统：为每个 candidate 分配一个唯一的 rank，用于在互相竞争的 candidates 之间做选择。如果一个 candidate 发现另一个 rank 更高的 candidate，它就会返回 follower 状态，以便 rank 更高的 candidate 能更容易地赢得下一次选举。我们发现这种方法在 availability 方面引入了微妙的问题（如果 rank 更高的服务器发生故障，rank 较低的服务器可能需要超时并再次成为 candidate，但如果它动作太快，就可能重置选举 leader 的进度）。我们多次调整该算法，但每次调整后都会冒出新的边界情况（corner cases）。最终我们得出结论：随机化重试方法更加直观且易于理解。

### 5.3 日志复制（Log Replication）

一旦选出了 leader，它就开始为客户端请求提供服务。每个客户端请求都包含一条要由 replicated state machines 执行的命令。leader 将该命令作为新 entry 追加到它的 log 中，然后并行地向所有其他服务器发起 AppendEntries RPCs 以复制该 entry。当该 entry 被安全地复制后（如下所述），leader 会将该 entry 应用到自己的 state machine，并将执行结果返回给客户端。如果 followers 崩溃、运行缓慢，或者网络丢包，leader 会无限期地重试 AppendEntries RPCs（即使在已经响应客户端之后也是如此），直到所有 followers 最终都存储了所有 log entries。

logs 的组织方式如图 6 所示。每个 log entry 存储一条 state machine 命令，以及 leader 收到该 entry 时的 term 编号。log entries 中的 term 编号用于检测 logs 之间的不一致性，并用于确保 Figure 3 中的某些属性。每个 log entry 还有一个整数 index，用于标识它在 log 中的位置。

leader 决定何时可以安全地将一个 log entry 应用到 state machines；这样的 entry 被称为 **committed**。Raft 保证 committed entries 是持久的（durable），并最终会被所有可用的 state machines 执行。一旦创建某个 log entry 的 leader 将它复制到了 majority 服务器上（例如 Figure 6 中的 entry 7），该 entry 就被 committed 了。这同时也会 commit leader log 中所有先前的 entries，包括由之前的 leaders 创建的 entries。第 5.4 节讨论在 leader 变更后应用这一规则时的一些微妙之处，并且证明了这种 commitment 定义是安全的。leader 会跟踪它已知已 committed 的最高 index，并将该 index 包含在后续的 AppendEntries RPCs（包括 heartbeats）中，以便其他服务器最终获知。一旦 follower 得知某个 log entry 已经被 committed，它就会按 log 顺序将该 entry 应用到自己的本地 state machine。

我们设计 Raft 的 log 机制，是为了在不同服务器的 logs 之间保持高度的连贯一致性（coherency）。这不仅简化了系统的行为并使其更可预测，也是确保 safety 的重要组成部分。Raft 维护以下属性，它们共同构成了 Figure 3 中的 **Log Matching Property**：

- 如果不同 logs 中的两个 entries 具有相同的 index 和 term，那么它们存储相同的命令。
- 如果不同 logs 中的两个 entries 具有相同的 index 和 term，那么这两个 logs 在所有先前的 entries 上都完全相同。

第一个属性源于这样一个事实：在给定的 term 中，leader 在给定的 log index 处最多只会创建一个 entry，而且 log entries 绝不会改变它们在 log 中的位置。第二个属性由 AppendEntries 执行的一个简单一致性检查（consistency check）来保证。在发送 AppendEntries RPC 时，leader 会包含其 log 中紧邻新 entries 之前的那个 entry 的 index 和 term。如果 follower 在自己的 log 中找不到具有相同 index 和 term 的 entry，它就会拒绝这些新 entries。这个一致性检查充当了归纳步骤：最初 logs 的空状态满足 Log Matching Property，而每当 logs 被扩展时，一致性检查都会保持 Log Matching Property。因此，每当 AppendEntries 成功返回时，leader 就知道 follower 的 log 在直到新 entries 为止的所有部分都与自己的 log 完全相同。

在正常运行期间，leader 和 followers 的 logs 保持一致，因此 AppendEntries 一致性检查从不失败。然而，leader 崩溃可能会导致 logs 变得不一致（旧 leader 可能尚未完全复制其 log 中的所有 entries）。在一系列 leader 和 follower 崩溃之后，这些不一致性可能会不断叠加。Figure 7 展示了 followers 的 logs 与新 leader 的 log 之间可能存在差异的各种方式。follower 可能会缺失 leader 中存在的 entries，可能会多出 leader 中不存在的 entries，或者两者兼而有之。log 中缺失和多余的 entries 可能跨越多个 terms。

![Figure 7: Leader and follower logs](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig7_leader_follower_logs.png)

> **Figure 7**：当顶部的 leader 上台时，followers 的 logs 中可能出现场景 (a–f) 中的任何一种。每个方框代表一个 log entry；方框中的数字是它的 term。follower 可能缺失 entries (a–b)，可能有多余的未 committed entries (c–d)，或者两者兼有 (e–f)。例如，场景 (f) 可能这样发生：该服务器在 term 2 担任 leader，向其 log 中添加了几条 entries，然后在 commit 其中任何一条之前就崩溃了；它很快重启，成为 term 3 的 leader，又向其 log 中添加了几条 entries；在 term 2 或 term 3 中的任何 entries 被 committed 之前，该服务器再次崩溃，并在随后的几个 terms 中一直处于宕机状态。

在 Raft 中，leader 通过**迫使 followers 的 logs 复制自己的 log**来处理不一致性。这意味着 followers 的 logs 中冲突的 entries 会被 leader log 中的 entries 覆盖。第 5.4 节将证明，只要配合另一条限制条件，这种做法就是安全的。

为了使 follower 的 log 与自己的 log 达成一致，leader 必须找到两个 logs 达成一致的最新 log entry，删除 follower log 中该点之后的任何 entries，并将 leader 在该点之后的所有 entries 发送给 follower。所有这些操作都是响应 AppendEntries RPCs 执行的一致性检查而发生的。leader 为每个 follower 维护一个 `nextIndex`，它表示 leader 将发送给该 follower 的下一个 log entry 的 index。当一个 leader 刚上台时，它会将所有 `nextIndex` 值初始化为比自己 log 中最后一个 entry 的 index 大 1 的值（在 Figure 7 中为 11）。如果某个 follower 的 log 与 leader 的不一致，那么在下一次 AppendEntries RPC 中，AppendEntries 一致性检查将会失败。被拒绝后，leader 会递减 `nextIndex` 并重试 AppendEntries RPC。最终，`nextIndex` 会到达 leader 和 follower logs 相匹配的位置。此时 AppendEntries 会成功，这将移除 follower log 中所有冲突的 entries，并追加来自 leader log 的 entries（如果有的话）。一旦 AppendEntries 成功，follower 的 log 就与 leader 的一致了，并且在该 term 的其余时间里将一直保持这种状态。

如果需要，可以对协议进行优化，以减少被拒绝的 AppendEntries RPCs 的数量。例如，在拒绝 AppendEntries 请求时，follower 可以包含冲突 entry 的 term 以及它在该 term 中存储的第一个 index。有了这些信息，leader 就可以递减 `nextIndex` 以跳过该 term 中所有冲突的 entries；这样每个存在冲突 entries 的 term 只需要一次 AppendEntries RPC，而不是每个 entry 一次 RPC。不过在实践中，我们怀疑这个优化是否有必要，因为故障很少发生，不太可能出现大量不一致的 entries。

借助这种机制，leader 上台时无需采取任何特殊行动来恢复 log 一致性。它只需开始正常运行，logs 就会响应 AppendEntries 一致性检查的失败而自动收敛。leader 绝不会覆盖或删除自己 log 中的 entries（Figure 3 中的 **Leader Append-Only Property**）。

这种 log replication 机制展现出第 2 节所述的理想 consensus 属性：只要 majority 服务器处于运行状态，Raft 就能接收、复制并应用新的 log entries；在正常情况下，一条新 entry 只需向集群中的 majority 发送一轮 RPCs 即可完成复制；而且单个缓慢的 follower 不会影响性能。

### 5.4 安全性（Safety）

前几节描述了 Raft 如何选举 leaders 以及如何复制 log entries。然而，到目前为止所描述的机制还不足以确保每个 state machine 都以完全相同的顺序执行完全相同的命令。例如，当 leader commits 若干 log entries 时，某个 follower 可能正处于不可用状态，随后它可能被选为 leader 并用新的 entries 覆盖这些 entries；结果，不同的 state machines 可能会执行不同的命令序列。

本节通过对「哪些服务器可以被选为 leader」增加一条限制来完善 Raft 算法。该限制确保任意给定 term 的 leader 都包含在之前所有 terms 中 committed 的所有 entries（即 Figure 3 中的 **Leader Completeness Property**）。有了这条选举限制之后，我们将使 commitment 的规则更加精确。最后，我们给出 Leader Completeness Property 的证明概要（proof sketch），并展示它如何导向 replicated state machine 的正确行为。

#### 5.4.1 选举限制（Election Restriction）

在任何基于 leader 的 consensus algorithm 中，leader 最终都必须存储所有 committed 的 log entries。在某些 consensus algorithms 中，例如 Viewstamped Replication [22]，即使一个 leader 最初不包含所有 committed entries，它也可以被选出。这些算法包含额外的机制，用于在选举过程中或选举后不久识别出缺失的 entries 并将其传输给新 leader。不幸的是，这带来了相当多的额外机制和复杂性。Raft 采用了一种更简单的方法：它保证在之前 terms 中 committed 的所有 entries 从每位新 leader 当选的那一刻起就已经存在于其 log 中，而无需将这些 entries 传输给 leader。这意味着 log entries 只沿着一个方向流动——从 leaders 流向 followers——并且 leaders 绝不会覆盖其 logs 中已有的 entries。

Raft 利用投票过程来阻止不包含所有 committed entries 的 candidate 赢得选举。candidate 必须联系集群中的 majority 才能当选，这意味着每一个 committed entry 都必须至少存在于这些服务器中的某一台上。如果 candidate 的 log 至少与该 majority 中的任何其他 log 一样新（"up-to-date" 的精确定义见下文），那么它就必然持有所有 committed entries。`RequestVote RPC` 实现了这一限制：该 RPC 包含了关于 candidate log 的信息，如果投票者自己的 log 比 candidate 的 log 更新（more up-to-date），投票者就会拒绝投票。

Raft 通过比较两个 logs 中最后一个 entries 的 index 和 term 来确定哪个 log 更新。如果两个 logs 的最后一个 entries 具有不同的 terms，那么 term 较晚的那个 log 更新。如果两个 logs 以相同的 term 结束，那么较长的那个 log 更新。

#### 5.4.2 提交先前任期的日志条目（Committing Entries from Previous Terms）

如第 5.3 节所述，一旦来自 leader **current term** 的某个 entry 被存储在 majority 服务器上，leader 就知道该 entry 已经被 committed 了。如果 leader 在 commit 一个 entry 之前崩溃，未来的 leaders 将尝试完成对该 entry 的复制。然而，当一个来自 **previous term** 的 entry 被存储在 majority 服务器上时，leader **不能**立即断定该 entry 已经被 committed。Figure 8 展示了一种情况：一个旧的 log entry 已经存储在 majority 服务器上，但仍然可能被未来的 leader 覆盖。

![Figure 8: Committing entries from previous terms](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig8_commit_previous_term.png)

> **Figure 8**：一个时间序列，展示了为什么 leader 不能使用来自旧 terms 的 log entries 来判定 commitment。在 (a) 中，`S1` 是 leader，并将 index 2 处的 log entry 部分复制了出去。在 (b) 中，`S1` 崩溃；`S5` 获得来自 `S3`、`S4` 和它自己的选票，当选为 term 3 的 leader，并在 log index 2 处接收了一个不同的 entry。在 (c) 中，`S5` 崩溃；`S1` 重启并当选为 leader，继续进行复制。此时，来自 term 2 的 log entry 已经被复制到了 majority 服务器上，但它**并未** committed。如果 `S1` 像 (d) 中那样崩溃，`S5` 可能当选为 leader（获得 `S2`、`S3` 和 `S4` 的选票），并用它自己来自 term 3 的 entry 覆盖该 entry。然而，如果 `S1` 在崩溃之前将一条来自其 current term 的 entry 复制到了 majority 服务器上，如 (e) 所示，那么这条 entry 就被 committed 了（`S5` 无法赢得选举）。此时，log 中所有先前的 entries 也都被一并 committed 了。

为了消除类似 Figure 8 中的问题，Raft 绝不通过计算副本数来 commit 来自 previous terms 的 log entries。**只有**来自 leader current term 的 log entries 才通过计算副本数来 commit；一旦 current term 中的某个 entry 以这种方式被 committed，那么由于 Log Matching Property，所有先前的 entries 也就被间接地 committed 了。在某些情况下，leader 其实可以安全地断定某个旧 log entry 已经 committed（例如，如果该 entry 存储在每台服务器上），但为了简单起见，Raft 采取了更为保守的做法。

Raft 在 commitment 规则中承担了这部分额外的复杂性，是因为当 leader 复制来自 previous terms 的 entries 时，这些 log entries 保留了它们原本的 term 编号。在其他 consensus algorithms 中，如果新 leader 重新复制来自先前「terms」的 entries，它必须使用自己的新「term 编号」来复制。Raft 的方法使人们更容易对 log entries 进行推理，因为它们随时间推移、跨不同 logs 始终保持相同的 term 编号。此外，与其它算法相比，Raft 中的新 leaders 发送来自 previous terms 的 log entries 也更少（其他算法必须发送冗余的 log entries 以重新编号，然后才能将其 commit）。

#### 5.4.3 安全性论证（Safety Argument）

在给出了完整的 Raft 算法之后，我们现在可以更精确地论证 **Leader Completeness Property** 成立（该论证基于安全性证明；见第 9.2 节）。我们假设 Leader Completeness Property 不成立，然后推导出矛盾。

假设 term `T` 的 leader（`leader_T`）commit 了一条来自其 term 的 log entry，但该 log entry 并未存储在未来某个 term 的 leader 中。考虑不包含该 entry 的最小 term `U > T` 及其 leader（`leader_U`）。

1. 该 committed entry 在 `leader_U` 当选之时必然不存在于它的 log 中（leaders 绝不删除或覆盖 entries）。
2. `leader_T` 将该 entry 复制到了集群的 majority 上，而 `leader_U` 从集群的 majority 获得了选票。因此，至少有一台服务器（「the voter」）既接收了来自 `leader_T` 的该 entry，又投票给了 `leader_U`，如图 9 所示。这台 voter 是导出矛盾的关键。
3. 这台 voter 必然是在投票给 `leader_U` **之前**接收了来自 `leader_T` 的该 committed entry；否则它就会拒绝来自 `leader_T` 的 AppendEntries 请求（因为那时它的 current term 已经高于 `T`）。
4. 当它投票给 `leader_U` 时，这台 voter 仍然存储着该 entry，因为（根据假设）每一个介于其间的 leader 都包含该 entry，leaders 绝不移除 entries，而 followers 只有在 entries 与 leader 冲突时才会移除 entries。
5. 这台 voter 向 `leader_U` 投了赞成票，因此 `leader_U` 的 log 必然至少与该 voter 的 log 一样新（as up-to-date as）。这导致以下两种矛盾之一。
6. 首先，如果 voter 和 `leader_U` 的最后一个 log term 相同，那么 `leader_U` 的 log 必然至少与 voter 的 log 一样长，因此它的 log 包含 voter log 中的每一个 entry。这就产生了矛盾，因为 voter 包含该 committed entry，而假设 `leader_U` 不包含它。
7. 否则，`leader_U` 的最后一个 log term 必然大于 voter 的最后一个 log term。而且它还大于 `T`，因为 voter 的最后一个 log term 至少为 `T`（它包含来自 term `T` 的该 committed entry）。创建 `leader_U` 最后一个 log entry 的那个较早的 leader（根据假设）必然在其 log 中包含该 committed entry。随后，根据 Log Matching Property，`leader_U` 的 log 也必然包含该 committed entry，这就产生了矛盾。
8. 矛盾推导完成。因此，所有大于 `T` 的 terms 的 leaders 都必然包含在 term `T` 中 committed 的所有来自 term `T` 的 entries。
9. Log Matching Property 保证未来的 leaders 也会包含那些被间接 committed 的 entries，例如 Figure 8(d) 中的 index 2。

![Figure 9: Election restriction proof](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig9_election_restriction.png)

> **Figure 9**：如果 `S1`（term `T` 的 leader）commit 了一条来自其 term 的新 log entry，而 `S5` 当选为更晚 term `U` 的 leader，那么必然至少有一台服务器（`S3`）既接收了该 log entry 又投票给了 `S5`。

基于 Leader Completeness Property，我们可以证明 Figure 3 中的 **State Machine Safety Property**，该属性指出：如果一台服务器已经将给定 index 处的 log entry 应用到了它的 state machine，那么其他任何服务器都不会在相同的 index 处应用不同的 log entry。当一台服务器将某个 log entry 应用到其 state machine 时，它的 log 在直到该 entry 为止的所有部分都必须与 leader 的 log 完全相同，且该 entry 必须是 committed。现在考虑任意服务器应用某个给定 log index 的最低 term；Leader Completeness Property（原文此处笔误写为 Log Completeness Property）保证所有更高 terms 的 leaders 都将存储相同的 log entry，因此在更晚的 terms 中应用该 index 的服务器将应用相同的值。因此，State Machine Safety Property 成立。

最后，Raft 要求服务器按 log index 顺序应用 entries。结合 State Machine Safety Property，这意味着所有服务器都将以相同的顺序向它们的 state machines 应用完全相同的 log entries 集合。

### 5.5 跟随者与候选人崩溃（Follower and Candidate Crashes）

到目前为止，我们一直专注于 leader 故障。follower 和 candidate 的崩溃比 leader 崩溃简单得多，而且两者的处理方式相同。如果一个 follower 或 candidate 崩溃了，那么之后发送给它的 RequestVote 和 AppendEntries RPCs 都会失败。Raft 通过无限期重试来处理这些故障；如果崩溃的服务器重启了，RPC 就会成功完成。如果一台服务器在完成一个 RPC 之后、但在响应之前崩溃了，那么它在重启后会再次收到相同的 RPC。Raft 的 RPCs 是幂等的（idempotent），因此这不会造成任何危害。例如，如果一个 follower 收到一个包含其 log 中已存在 entries 的 AppendEntries 请求，它会在新请求中忽略这些 entries。

### 5.6 时序与可用性（Timing and Availability）

我们对 Raft 的要求之一是 **safety 绝不能依赖时序（timing）**：系统不能仅仅因为某些事件发生得比预期更快或更慢就产生错误的结果。然而，**availability**（系统及时响应客户端的能力）必然要依赖时序。例如，如果消息交换花费的时间超过了服务器崩溃之间的典型时间，candidates 就无法在崩溃前保持运行足够长的时间来赢得选举；没有稳定的 leader，Raft 就无法取得进展。

leader election 是 Raft 中对时序最为敏感的环节。只要系统满足以下时序要求，Raft 就能够选举并维持一个稳定的 leader：

$$broadcastTime \ll electionTimeout \ll MTBF$$

在这个不等式中，`broadcastTime` 是服务器并行向集群中每台服务器发送 RPCs 并收到其响应的平均时间；`electionTimeout` 是第 5.2 节描述的 election timeout；`MTBF`（Mean Time Between Failures）是单台服务器故障之间的平均时间。`broadcastTime` 应该比 `electionTimeout` 小一个数量级，以便 leaders 能够可靠地发送必要的 heartbeat 消息来阻止 followers 发起选举；结合 election timeouts 所采用的随机化方法，这个不等式也使 split votes 变得不太可能发生。`electionTimeout` 应该比 `MTBF` 小几个数量级，以便系统能够稳定取得进展。当 leader 崩溃时，系统会在大约一个 `electionTimeout` 的时间内不可用；我们希望这只占总运行时间的一小部分。

`broadcastTime` 和 `MTBF` 是底层系统的属性，而 `electionTimeout` 则是我们必须选择的参数。Raft 的 RPCs 通常要求接收方将信息持久化到 stable storage，因此取决于存储技术，`broadcastTime` 的范围可能在 0.5ms 到 20ms 之间。因此，`electionTimeout` 很可能介于 10ms 到 500ms 之间。典型的服务器 `MTBF` 为几个月甚至更长，很容易满足上述时序要求。

## 6. 集群成员变更（Cluster Membership Changes）

到目前为止，我们一直假设集群的 **configuration**（参与 consensus algorithm 的服务器集合）是固定的。在实践中，偶尔需要变更 configuration，例如在服务器发生故障时进行替换，或者改变副本数量。虽然可以通过让整个集群下线、更新配置文件，然后再重启集群来完成这一操作，但这会使集群在切换期间不可用。此外，如果涉及任何手动步骤，还存在操作员失误的风险。为了避免这些问题，我们决定将 configuration 变更自动化，并将其纳入 Raft consensus algorithm 之中。

为了使 configuration 变更机制是 safe 的，在过渡期间的任何时刻，都绝不能出现「在同一个 term 中可能选出两个 leaders」的情况。不幸的是，任何让服务器从旧 configuration **直接**切换到新 configuration 的方法都是不安全的。因为不可能同时原子地切换所有服务器，所以在过渡期间，集群可能会分裂为两个独立的 majorities（见 Figure 10）。

![Figure 10: Direct configuration change](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig10_direct_config_change.png)

> **Figure 10**：从一种 configuration 直接切换到另一种 configuration 是不安全的，因为不同的服务器会在不同的时间切换。在这个例子中，集群从三台服务器扩展到五台。不幸的是，存在这样一个时间点：在同一个 term 中可以选出两个不同的 leaders，一个获得旧 configuration（`C_old`）的 majority，另一个获得新 configuration（`C_new`）的 majority。

为了确保 safety，configuration 变更必须采用**两阶段（two-phase）**方法。实现这两个阶段有多种方式。例如，某些系统（如 [22]）在第一阶段禁用旧 configuration 使其无法处理客户端请求，然后在第二阶段启用新 configuration。在 Raft 中，集群首先切换到一个我们称为 **joint consensus** 的过渡 configuration；一旦 joint consensus 被 committed，系统再过渡到新 configuration。joint consensus 同时结合了旧的和新的 configurations：

- log entries 被复制到两种 configuration 中的所有服务器上。
- 来自任意一种 configuration 的任何服务器都可以担任 leader。
- 达成一致（用于选举和 entry commitment）需要**同时**来自旧 configuration 和新 configuration 的各自 majority。

joint consensus 允许各个服务器在不同时间切换 configuration，而不会危及 safety。此外，joint consensus 还允许集群在整个 configuration 变更期间继续为客户端请求提供服务。

集群 configurations 通过 replicated log 中的特殊 entries 进行存储和通信；Figure 11 展示了 configuration 变更的过程。当 leader 收到将 configuration 从 `C_old` 变更为 `C_new` 的请求时，它将用于 joint consensus 的 configuration（图中记为 `C_old,new`）存储为一个 log entry，并使用前面描述的机制来复制该 entry。一旦某台服务器将新的 configuration entry 添加到自己的 log 中，它就会在所有未来的决策中使用该 configuration（服务器**总是**使用其 log 中的最新 configuration，不管该 entry 是否已经 committed）。这意味着 leader 将使用 `C_old,new` 的规则来判断 `C_old,new` 这个 log entry 何时 committed。如果 leader 崩溃，新 leader 可能会在 `C_old` 或 `C_old,new` 下被选出，具体取决于获胜的 candidate 是否收到了 `C_old,new`。无论哪种情况，在此期间 `C_new` 都无法单方面做出决策。

![Figure 11: Joint consensus timeline](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig11_joint_consensus_timeline.png)

> **Figure 11**：configuration 变更的时间线。虚线表示已创建但尚未 committed 的 configuration entries，实线表示最新的已 committed configuration entry。leader 首先在其 log 中创建 `C_old,new` configuration entry，并在 `C_old,new`（`C_old` 的一个 majority 和 `C_new` 的一个 majority）上将其 commit。然后它创建 `C_new` entry，并在 `C_new` 的一个 majority 上将其 commit。不存在任何时间点使得 `C_old` 和 `C_new` 可以各自独立地做出决策。

一旦 `C_old,new` 被 committed，`C_old` 和 `C_new` 都无法在未经对方批准的情况下做出决策，并且 Leader Completeness Property 确保只有拥有 `C_old,new` log entry 的服务器才能被选为 leader。此时，leader 就可以安全地创建一个描述 `C_new` 的 log entry 并将其复制到集群中。同样，该 configuration 会在每台服务器看到它时立即生效。当新的 configuration 在 `C_new` 的规则下被 committed 时，旧 configuration 就无关紧要了，不在新 configuration 中的服务器可以被关闭。如图 11 所示，没有任何时间点允许 `C_old` 和 `C_new` 各自单方面做出决策；这保证了 safety。

对于 reconfiguration，还有三个问题需要解决。**第一个问题**是，新服务器最初可能不存储任何 log entries。如果它们在这种状态下被加入集群，可能需要相当长的时间才能追上进度，在此期间可能无法 commit 新的 log entries。为了避免出现 availability 空窗期，Raft 在 configuration 变更之前引入了一个额外阶段：新服务器以**无投票权成员（non-voting members）**的身份加入集群（leader 向它们复制 log entries，但在计算 majorities 时不考虑它们）。一旦新服务器追上了集群的其余部分，就可以如上所述继续进行 reconfiguration。

**第二个问题**是，cluster leader 可能不在新 configuration 之中。在这种情况下，一旦 leader commit 了 `C_new` log entry，它就会退位（step down，返回 follower 状态）。这意味着会有这样一段时间（在它 commit `C_new` 期间）：leader 管理着一个不包含它自己的集群；它复制 log entries，但在计算 majorities 时不把自己计入在内。leader 的切换发生在 `C_new` 被 committed 之时，因为这是新 configuration 能够独立运行的第一个时间点（此后总是可以从 `C_new` 中选出 leader）。在此之前，可能只有来自 `C_old` 的服务器才能被选为 leader。

**第三个问题**是，被移除的服务器（那些不在 `C_new` 中的服务器）可能会扰乱集群。这些服务器将不会收到 heartbeats，因此它们会超时并开始新的选举。随后它们会发送带有新 term 编号的 RequestVote RPCs，这会导致当前的 leader 退回 follower 状态。最终会选出新的 leader，但被移除的服务器又会超时，这个过程将不断重复，导致 availability 很差。

为了防止这个问题，当服务器认为当前存在 leader 时，它们会忽略 RequestVote RPCs。具体来说，**如果一台服务器在距离上次听到当前 leader 消息的最小 election timeout 之内收到了 RequestVote RPC，它既不会更新自己的 term，也不会投出选票。**这不会影响正常的选举，因为在正常选举中，每台服务器在开始选举之前都会至少等待一个最小 election timeout。然而，它有助于避免来自被移除服务器的干扰：只要 leader 能够将 heartbeats 发送到它的集群，它就不会被更大的 term 编号赶下台。

## 7. 日志压缩（Log Compaction）

Raft 的 log 在正常运行期间会不断增长以容纳更多的客户端请求，但在实用系统中，它不能无限制地增长。随着 log 变得越来越长，它会占用更多空间，并在重放（replay）时花费更多时间。如果没有某种机制来丢弃 log 中累积的过时信息，这最终会导致 availability 问题。

**snapshotting** 是压缩（compaction）最简单的方法。在 snapshotting 中，整个当前的系统状态被写入 stable storage 上的一个 snapshot，然后到该点为止的整个 log 都会被丢弃。Chubby 和 ZooKeeper 都使用了 snapshotting，本节的其余部分描述 Raft 中的 snapshotting。

增量式（incremental）压缩方法也是可行的，例如 log cleaning [36] 和 log-structured merge trees [30, 5]。这些方法每次只操作一部分数据，因此能够将压缩的负载更均匀地分摊到时间上。它们首先选择一块累积了许多已删除和已覆盖对象的区域，然后将该区域中的存活对象更紧凑地重写并释放该区域。与总是操作整个数据集从而简化了问题的 snapshotting 相比，这需要相当多的额外机制和复杂性。虽然 log cleaning 需要修改 Raft 本身，但 state machines 可以使用与 snapshotting 相同的接口来实现 LSM trees。

![Figure 12: Snapshotting](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig12_snapshotting.png)

> **Figure 12**：一台服务器将其 log 中的 committed entries（index 1 到 5）替换为一个新的 snapshot，该 snapshot 仅存储当前状态（本例中为变量 `x` 和 `y`）。snapshot 的 last included index 和 term 用于在 log 中定位该 snapshot（位于 entry 6 之前）。

Figure 12 展示了 Raft 中 snapshotting 的基本思想。每台服务器独立地创建 snapshots，只覆盖其 log 中已 committed 的 entries。大部分工作在于让 state machine 将其当前状态写入 snapshot。Raft 还在 snapshot 中包含少量元数据：`last included index` 是该 snapshot 所替换的最后一个 log entry 的 index（即 state machine 已应用的最后一个 entry），`last included term` 是该 entry 的 term。保留这些元数据是为了支持紧跟在 snapshot 之后的第一个 log entry 的 AppendEntries 一致性检查，因为该 entry 需要一个前序 log index 和 term。为了支持 cluster membership changes（第 6 节），snapshot 还包含截至 `last included index` 时 log 中最新的 configuration。一旦服务器完成写入 snapshot，它就可以删除直到 `last included index` 为止的所有 log entries，以及之前的任何 snapshot。

虽然服务器通常独立创建 snapshots，但 leader 偶尔必须将 snapshots 发送给落后的 followers。这种情况发生在 leader 已经丢弃了它需要发送给某个 follower 的下一个 log entry 时。幸运的是，这种情况在正常运行中不太可能发生：跟得上进度的 follower 应该已经有了这个 entry。然而，异常缓慢的 follower 或刚加入集群的新服务器（第 6 节）则不会有。让这样的 follower 追上进度的办法是，由 leader 通过网络向它发送一个 snapshot。

leader 使用一个名为 **`InstallSnapshot`** 的新 RPC 向落后太多的 followers 发送 snapshots，见 Figure 13。当 follower 通过这个 RPC 收到一个 snapshot 时，它必须决定如何处理自己现有的 log entries。通常情况下，snapshot 会包含接收者 log 中尚不存在的新信息。在这种情况下，follower 会丢弃它的整个 log；因为整个 log 都被该 snapshot 取代了，而且其中可能包含与 snapshot 冲突的未 committed entries。反之，如果 follower 收到的 snapshot 描述的是其 log 的一个前缀（由于重传或误发），那么被 snapshot 覆盖的 log entries 会被删除，但紧跟在 snapshot 之后的 entries 仍然有效，必须予以保留。

### Figure 13: InstallSnapshot RPC 汇总

> 由 leader 调用以将 snapshot 的分块（chunks）发送给 follower。leaders 总是按顺序发送 chunks。snapshots 被拆分为 chunks 进行传输；这样每个 chunk 都能给 follower 一个存活信号，以便它重置 election timer。

**Arguments**：

| 参数 | 说明 |
| --- | --- |
| `term` | leader 的 term |
| `leaderId` | 以便 follower 可以重定向客户端 |
| `lastIncludedIndex` | snapshot 替换直到并包括该 index 在内的所有 entries |
| `lastIncludedTerm` | `lastIncludedIndex` 的 term |
| `offset` | 该 chunk 在 snapshot 文件中的字节偏移量 |
| `data[]` | 从 `offset` 开始的 snapshot chunk 原始字节数据 |
| `done` | 如果这是最后一个 chunk 则为 `true` |

**Results**：

| 返回值 | 说明 |
| --- | --- |
| `term` | `currentTerm`，供 leader 更新自身 |

**Receiver implementation**：
1. 如果 `term < currentTerm`，立即回复
2. 如果是第一个 chunk（`offset` 为 0），创建新的 snapshot 文件
3. 将数据写入 snapshot 文件中给定的 `offset` 位置
4. 如果 `done` 为 `false`，回复并等待更多数据 chunks
5. 保存 snapshot 文件，丢弃任何已有的或部分写入的、index 更小的 snapshot
6. 如果现有的 log entry 与 snapshot 的 last included entry 具有相同的 index 和 term，则保留其后的 log entries 并回复
7. 丢弃整个 log
8. 使用 snapshot 内容重置 state machine（并加载 snapshot 的 cluster configuration）

---

这种 snapshotting 方法偏离了 Raft 的 strong leader 原则，因为 followers 可以在 leader 不知情的情况下创建 snapshots。然而，我们认为这种偏离是合理的。拥有 leader 有助于在达成 consensus 时避免冲突决策，但在进行 snapshotting 时，consensus 已经达成，因此不存在冲突决策。数据仍然只从 leaders 流向 followers，只不过 followers 现在可以自行重新组织它们的数据。

我们曾考虑过另一种基于 leader 的方法：只有 leader 创建 snapshot，然后它再将这个 snapshot 发送给每个 follower。然而，这有两个缺点。第一，向每个 follower 发送 snapshot 会浪费网络带宽并拖慢 snapshotting 过程。每个 follower 已经拥有生成自己 snapshot 所需的全部信息，而在本地从自身状态生成 snapshot 通常比通过网络发送和接收一个 snapshot 便宜得多。第二，leader 的实现会变得更复杂。例如，leader 需要将向 followers 发送 snapshots 的操作与向它们复制新 log entries 的操作并行执行，以免阻塞新的客户端请求。

还有两个问题会影响 snapshotting 的性能。首先，服务器必须决定**何时**进行 snapshot。如果服务器做 snapshot 太频繁，会浪费磁盘带宽和能量；如果做得太不频繁，则有耗尽存储空间的风险，并且会增加重启时重放 log 所需的时间。一个简单的策略是当 log 达到固定的字节大小时执行一次 snapshot。如果该大小被设置得显著大于 snapshot 的预期大小，那么 snapshotting 的磁盘带宽开销就会很小。

第二个性能问题是，写入 snapshot 可能需要相当长的时间，我们不希望这会延迟正常操作。解决方案是使用 **copy-on-write** 技术，使得在写入 snapshot 的同时仍可以接受新的更新而不会相互影响。例如，用函数式数据结构构建的 state machines 天然支持这一点。或者，可以利用操作系统的 copy-on-write 支持（例如 Linux 上的 `fork`）来创建整个 state machine 的内存 snapshot（我们的实现采用了这种方法）。

## 8. 客户端交互（Client Interaction）

本节描述客户端如何与 Raft 交互，包括客户端如何找到 cluster leader，以及 Raft 如何支持 **linearizable** 语义 [10]。这些问题适用于所有基于 consensus 的系统，Raft 的解决方案与其他系统类似。

Raft 的客户端将所有请求发送给 leader。当客户端首次启动时，它会连接一台随机选择的服务器。如果客户端首次选择的服务器不是 leader，该服务器会拒绝客户端的请求，并提供它最近听闻的 leader 的信息（AppendEntries 请求包含 leader 的网络地址）。如果 leader 崩溃，客户端请求就会超时；客户端随后会向随机选择的服务器重试。

我们对 Raft 的目标是实现 **linearizable** 语义（每个操作看起来都在其调用与响应之间的某个时间点上瞬间地、恰好执行一次）。然而，按照目前为止的描述，Raft 可能会将一条命令执行多次：例如，如果 leader 在 commit 该 log entry 之后、但在响应客户端之前崩溃了，客户端就会向新的 leader 重试该命令，导致它被执行第二次。解决方案是由客户端为每条命令分配唯一的序列号（serial numbers）。然后，state machine 为每个客户端跟踪已处理的最新序列号及其对应的响应。如果它收到一条其序列号已经被执行过的命令，它会立即返回响应，而不会重新执行该请求。

只读（read-only）操作可以在不向 log 写入任何东西的情况下处理。然而，如果不采取额外措施，这会冒着返回过时数据（stale data）的风险，因为响应请求的 leader 可能已经被一个它不知道的新 leader 取代了。linearizable 读绝不能返回过时数据，而 Raft 需要采取两项额外预防措施才能在不使用 log 的情况下保证这一点。第一，leader 必须拥有关于「哪些 entries 已 committed」的最新信息。Leader Completeness Property 保证 leader 拥有所有 committed entries，但在其 term 开始时，它可能不知道具体是哪些。为了弄清楚这一点，它需要 commit 一条来自自己 term 的 entry。Raft 的做法是让每个 leader 在其 term 开始时向 log 中 commit 一条空白的 **no-op** entry。第二，leader 在处理只读请求之前必须检查自己是否已经被罢免（如果已经选出了更新的 leader，它的信息可能已经过时）。Raft 的做法是让 leader 在响应只读请求之前，与集群的 majority 交换 heartbeat 消息。或者，leader 也可以依赖 heartbeat 机制来提供一种形式的 **lease** [9]，但这样会让 safety 依赖时序（它假设了有界的时钟偏移）。

## 9. 实现与评估（Implementation and Evaluation）

我们已经将 Raft 实现为一个 replicated state machine 的一部分，该 state machine 为 RAMCloud [33] 存储 configuration 信息并协助 RAMCloud coordinator 的故障转移（failover）。该 Raft 实现包含约 2000 行 C++ 代码（不包括测试、注释和空行）。源代码可免费获取 [23]。此外，基于本文草稿，还有约 25 个独立的第三方开源 Raft 实现 [34] 处于不同的开发阶段，也有多家公司正在部署基于 Raft 的系统 [34]。

本节其余部分使用三项标准来评估 Raft：可理解性（understandability）、正确性（correctness）和性能（performance）。

### 9.1 可理解性（Understandability）

为了衡量 Raft 相对于 Paxos 的可理解性，我们利用斯坦福大学（Stanford University）一门高级操作系统课程和加州大学伯克利分校（U.C. Berkeley）一门分布式计算课程的高年级本科生与研究生开展了一项实验研究。我们录制了一段 Raft 视频讲座和一段 Paxos 视频讲座，并制作了对应的测验题。Raft 讲座涵盖了本文除 log compaction 之外的所有内容；Paxos 讲座涵盖了构建等价 replicated state machine 所需的足够材料，包括 single-decree Paxos、multi-decree Paxos、reconfiguration 以及实践所需的一些优化（例如 leader election）。测验既考察了对算法的基本理解，也要求学生对边界情况（corner cases）进行推理。每位学生先观看一段视频，完成对应的测验，然后观看第二段视频，完成第二份测验。大约一半的参与者先完成 Paxos 部分，另一半先完成 Raft 部分，以此来抵消个体表现差异以及从第一部分研究中获得的经验的影响。我们比较了参与者在每份测验上的得分，以确定他们是否对 Raft 展现出了更好的理解。

我们努力让 Paxos 与 Raft 之间的对比尽可能公平。该实验在两个方面有利于 Paxos：43 名参与者中有 15 人报告称之前有过一些 Paxos 经验，而且 Paxos 视频比 Raft 视频长 14%。如 Table 1 所示，我们采取了措施来减轻潜在的偏见来源。我们所有的材料都可供审阅 [28, 31]。

| Concern | Steps taken to mitigate bias | Materials for review [28, 31] |
| --- | --- | --- |
| Equal lecture quality（同等的讲座质量） | Same lecturer for both. Paxos lecture based on and improved from existing materials used in several universities. Paxos lecture is 14% longer.（两者由同一讲师讲授。Paxos 讲座基于多所大学现有材料改进而成，且时长比 Raft 多 14%。） | videos |
| Equal quiz difficulty（同等的测验难度） | Questions grouped in difficulty and paired across exams.（题目按难度分组并在两套试卷之间配对。） | quizzes |
| Fair grading（公平的评分） | Used rubric. Graded in random order, alternating between quizzes.（使用评分细则，按随机顺序并在两套测验间交替评分。） | rubric |

> **Table 1**：研究中可能对 Paxos 不利的潜在偏见、为抵消每一项偏见而采取的措施，以及可供审阅的附加材料。

![Figure 14: User study scatter plot](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig14_user_study_scatter.png)

> **Figure 14**：比较 43 名参与者在 Raft 与 Paxos 测验上表现的散点图。对角线上方的点（33 个）表示在 Raft 上得分更高的参与者。

平均而言，参与者在 Raft 测验上的得分比在 Paxos 测验上高 4.9 分（满分 60 分，Raft 平均分为 25.7，Paxos 平均分为 20.8）；Figure 14 展示了他们的个人得分。配对 t 检验（paired t-test）表明，在 95% 的置信度下，Raft 分数的真实分布均值比 Paxos 分数的真实分布均值至少高出 2.5 分。

![Figure 15: User study survey](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig15_user_study_survey.png)

> **Figure 15**：使用 5 级量表，参与者被问及：（左）他们认为哪种算法更容易实现为一个功能正常、正确且高效的系统；以及（右）哪种算法更容易向一名计算机科学研究生解释清楚。

我们还建立了一个线性回归模型（linear regression model），根据三个因素来预测新学生的测验得分：参加的是哪份测验、之前对 Paxos 的经验程度，以及学习两种算法的顺序。该模型预测，测验的选择带来了 12.5 分的差距，有利于 Raft。这明显高于实际观察到的 4.9 分差距，因为许多实际学生之前有 Paxos 经验，这对 Paxos 帮助很大，而对 Raft 的帮助略小。令人好奇的是，该模型还预测，对于已经做过 Paxos 测验的人来说，他们在 Raft 上的得分会低 6.3 分；虽然我们不知道原因，但这在统计上似乎是显著的。

我们还在测验之后对参与者进行了问卷调查，看他们认为哪种算法更容易实现或解释；结果如图 15 所示。绝大多数参与者表示 Raft 更容易实现和解释（每个问题上均为 41 人中的 33 人）。不过，这些自我报告的感受可能不如测验得分可靠，而且参与者可能受到「已知我们提出 Raft 更易理解这一假设」所带来的偏见影响。

关于 Raft user study 的详细讨论可在 [31] 中查阅。

### 9.2 正确性（Correctness）

我们已经为第 5 节所述的 consensus 机制开发了形式化规约（formal specification）和安全性证明。形式化规约 [31] 使用 TLA+ 规约语言 [17]，将 Figure 2 中汇总的信息完全精确化。它大约有 400 行长，是证明的对象。对于任何实现 Raft 的人来说，它本身也很有用。我们已经使用 TLA proof system [7] 对 Leader Completeness Property（原文此处笔误写为 Log Completeness Property）进行了机械化证明（mechanically proven）。然而，该证明依赖于尚未经过机械化检查的不变量（invariants，例如我们尚未证明该规约的类型安全性）。此外，我们还撰写了一份关于 State Machine Safety 属性的非形式化证明 [31]，该证明是完整的（它仅依赖该规约本身）且相对精确（约 3500 词长）。

### 9.3 性能（Performance）

Raft 的性能与 Paxos 等其他 consensus algorithms 相似。性能上最重要的场景是，当一个已经确立的 leader 正在复制新的 log entries 时。Raft 使用最少的消息数量来实现这一点（从 leader 到半数集群的一次往返）。进一步提高 Raft 的性能也是可能的。例如，它可以轻松支持请求批处理（batching）和流水线（pipelining），以获得更高的吞吐量和更低的延迟。文献中已经为其他算法提出了各种各样的优化；其中许多都可以应用于 Raft，但我们将这些留作未来工作。

我们使用自己的 Raft 实现来测量 Raft 的 leader election 算法性能，以回答两个问题。第一，选举过程能否迅速收敛？第二，leader 崩溃后能够实现的最小停机时间（downtime）是多少？

![Figure 16: Time to detect and replace a crashed leader](https://doc.pic.zhaiyy.cn/translations/08_Raft_2014/fig16_leader_crash_time.png)

> **Figure 16**：检测并替换一个崩溃的 leader 所需的时间。上图改变 election timeouts 中的随机化幅度，下图缩放最小 election timeout。每条曲线代表 1000 次试验（"150–150ms" 为 100 次试验），并对应某种特定的 election timeouts 选择；例如，"150–155ms" 表示 election timeouts 在 150ms 到 155ms 之间均匀随机选取。测量是在一个由五台服务器组成的集群上进行的，broadcast time 大约为 15ms。九台服务器集群的结果与之类似。

为了测量 leader election，我们反复使一个五节点集群的 leader 崩溃，并计时检测崩溃和选出新 leader 所需的时间（见 Figure 16）。为了制造最坏情况，每次试验中各服务器的 log 长度都不同，因此部分 candidates 没有资格成为 leader。此外，为了诱发 split votes，我们的测试脚本在终止 leader 进程之前，先触发了一次 leader 的同步 heartbeat RPCs 广播（这近似于 leader 在崩溃前复制一条新 log entry 的行为）。leader 在其 heartbeat 间隔内均匀随机地崩溃，在所有测试中该间隔均为最小 election timeout 的一半。因此，可能出现的最小停机时间约为最小 election timeout 的一半。

Figure 16 的上图显示，只需在 election timeout 中加入少量的随机化，就足以在选举中避免 split votes。在没有随机化的情况下，由于出现大量 split votes，我们的测试中 leader election 一贯耗时超过 10 秒。仅仅增加 5ms 的随机化就能带来显著改善，中位停机时间降至 287ms。使用更大的随机化能改善最坏情况的表现：在 50ms 的随机化下，最坏情况完成时间（1000 次试验中）为 513ms。

Figure 16 的下图显示，可以通过缩短 election timeout 来减少停机时间。在 election timeout 为 12–24ms 时，平均只需 35ms 就能选出 leader（最长的一次试验耗时 152ms）。然而，将 timeout 进一步降低到该点以下会违反 Raft 的时序要求：leaders 难以在其他服务器发起新选举之前广播完 heartbeats。这会导致不必要的 leader 变更，并降低系统整体 availability。我们建议使用保守的 election timeout，例如 150–300ms；这样的 timeout 不太可能引起不必要的 leader 变更，同时仍能提供良好的 availability。

## 10. 相关工作（Related Work）

与 consensus algorithms 相关的出版物数量众多，其中许多可以归入以下类别之一：

- Lamport 对 Paxos 的原始描述 [15]，以及试图将其解释得更清晰的尝试 [16, 20, 21]。
- 对 Paxos 的详尽阐述与扩展（elaborations），它们填补了缺失的细节并修改算法以提供更好的实现基础 [26, 39, 13]。
- 实现 consensus algorithms 的系统，例如 Chubby [2, 4]、ZooKeeper [11, 12] 和 Spanner [6]。Chubby 和 Spanner 的算法尚未详细公布，尽管两者都声称基于 Paxos。ZooKeeper 的算法公布得更详细，但它与 Paxos 大相径庭。
- 可应用于 Paxos 的性能优化 [18, 19, 3, 25, 1, 27]。
- Oki 和 Liskov 的 Viewstamped Replication（VR），这是一种大约与 Paxos 同时期发展起来的 consensus 替代方法。其原始描述 [29] 与分布式事务协议交织在一起，但核心 consensus 协议已在近期的更新 [22] 中被分离出来。VR 采用基于 leader 的方法，与 Raft 有许多相似之处。

Raft 与 Paxos 最大的区别在于 Raft 的 **strong leadership**：Raft 将 leader election 作为 consensus 协议的核心组成部分，并尽可能多地将功能集中在 leader 身上。这种方法带来了更简单、更易于理解的算法。例如，在 Paxos 中，leader election 与基本的 consensus 协议是正交的：它只用作性能优化，并非达成 consensus 所必需。然而，这带来了额外的机制：Paxos 既包含用于基本 consensus 的两阶段协议，又包含一个独立的 leader election 机制。相比之下，Raft 将 leader election 直接纳入 consensus algorithm，并将其用作 consensus 两个阶段中的第一阶段。这使得 Raft 的机制比 Paxos 更少。

与 Raft 一样，VR 和 ZooKeeper 也是基于 leader 的，因此它们共享 Raft 相对于 Paxos 的许多优势。然而，Raft 的机制比 VR 或 ZooKeeper 更少，因为它最小化了非 leaders 上的功能。例如，Raft 中的 log entries 只沿一个方向流动：通过 AppendEntries RPCs 从 leader 向外流出。在 VR 中，log entries 沿两个方向流动（leaders 可以在选举过程中接收 log entries）；这带来了额外的机制和复杂性。ZooKeeper 已发表的描述也在 leader 与其他节点之间双向传输 log entries，不过它的实际实现显然更像 Raft [35]。

据我们所知，Raft 的消息类型比其他任何基于 consensus 的 log replication 算法都要少。例如，我们统计了 VR 和 ZooKeeper 在基本 consensus 和 membership changes 中使用的消息类型（排除了 log compaction 和客户端交互，因为这些几乎独立于算法本身）。VR 和 ZooKeeper 各自定义了 10 种不同的消息类型，而 Raft 只有 4 种消息类型（两个 RPC 请求及其响应）。Raft 的消息比其他算法稍微紧凑（dense）一些，但从整体上看更简单。此外，VR 和 ZooKeeper 在描述中都是通过 leader 变更期间传输整个 logs 来处理的；要优化这些机制使其具备实用性，还需要额外的消息类型。

Raft 的 strong leadership 方法简化了算法，但也排除了一些性能优化。例如，Egalitarian Paxos（EPaxos）利用无 leader（leaderless）方法在某些条件下能够实现更高的性能 [27]。EPaxos 利用了 state machine commands 的可交换性（commutativity）。只要并发提议的其他命令与某条命令可交换，任何服务器都可以在仅需一轮通信的情况下 commit 该命令。然而，如果并发提议的命令彼此不可交换，EPaxos 就需要额外一轮通信。由于任何服务器都可以 commit 命令，EPaxos 能够在服务器之间很好地均衡负载，并能在广域网（WAN）环境下实现比 Raft 更低的延迟。不过，它在 Paxos 之上增加了相当大的复杂性。

其他工作也提出或实现了若干种不同的 cluster membership changes 方法，包括 Lamport 的原始提案 [15]、VR [22] 和 SMART [24]。我们为 Raft 选择了 joint consensus 方法，因为它充分利用了 consensus 协议的其余部分，因此 membership changes 只需要极少的额外机制。Lamport 基于 α 的方法不适用于 Raft，因为它假设可以在没有 leader 的情况下达成 consensus。与 VR 和 SMART 相比，Raft 的 reconfiguration 算法的优势在于，membership changes 可以在不限制正常请求处理的情况下进行；相比之下，VR 在 configuration 变更期间会停止所有正常处理，而 SMART 则会对未决请求（outstanding requests）的数量施加类似 α 的限制。Raft 的方法所增加的机制也比 VR 或 SMART 更少。

## 11. 结论（Conclusion）

算法在设计时通常以正确性、效率和/或简洁性作为首要目标。虽然这些都是值得追求的目标，但我们相信可理解性同样重要。在开发者将算法转化为实用实现之前，所有其他目标都无法实现；而在实现过程中，开发者不可避免地会偏离并扩展已发表的形式。除非开发者对该算法有深刻的理解并能够对其建立直觉，否则他们将很难在自己的实现中保留算法原有的优良特性。

在本文中，我们探讨了 distributed consensus 问题——在这个领域中，一个被广泛接受却晦涩难懂的算法 Paxos 多年来一直困扰着学生和开发者。我们开发了一种名为 Raft 的新算法，并证明它比 Paxos 更容易理解。我们也相信 Raft 为系统构建提供了更好的基础。将可理解性作为首要设计目标改变了我们设计 Raft 的方式；随着设计的推进，我们发现自己反复重用了一些技术，例如分解问题和简化状态空间。这些技术不仅提高了 Raft 的可理解性，也让我们更容易确信它的正确性。

## 12. Acknowledgments

The user study would not have been possible without the support of Ali Ghodsi, David Mazières, and the students of CS 294-91 at Berkeley and CS 240 at Stanford. Scott Klemmer helped us design the user study, and Nelson Ray advised us on statistical analysis. The Paxos slides for the user study borrowed heavily from a slide deck originally created by Lorenzo Alvisi. Special thanks go to David Mazières and Ezra Hoch for finding subtle bugs in Raft. Many people provided helpful feedback on the paper and user study materials, including Ed Bugnion, Michael Chan, Hugues Evrard, Daniel Giffin, Arjun Gopalan, Jon Howell, Vimalkumar Jeyakumar, Ankita Kejriwal, Aleksandar Kracun, Amit Levy, Joel Martin, Satoshi Matsushita, Oleg Pesok, David Ramos, Robbert van Renesse, Mendel Rosenblum, Nicolas Schiper, Deian Stefan, Andrew Stone, Ryan Stutsman, David Terei, Stephen Yang, Matei Zaharia, 24 anonymous conference reviewers (with duplicates), and especially our shepherd Eddie Kohler. Werner Vogels tweeted a link to an earlier draft, which gave Raft significant exposure. This work was supported by the Gigascale Systems Research Center and the Multiscale Systems Center, two of six research centers funded under the Focus Center Research Program, a Semiconductor Research Corporation program, by STARnet, a Semiconductor Research Corporation program sponsored by MARCO and DARPA, by the National Science Foundation under Grant No. 0963859, and by grants from Facebook, Google, Mellanox, NEC, NetApp, SAP, and Samsung. Diego Ongaro is supported by The Junglee Corporation Stanford Graduate Fellowship.

## References

[1] BOLOSKY, W. J., BRADSHAW, D., HAAGENS, R. B., KUSTERS, N. P., AND LI, P. Paxos replicated state machines as the basis of a high-performance data store. In Proc. NSDI’11, USENIX Conference on Networked Systems Design and Implementation (2011), USENIX, pp. 141–154.

[2] BURROWS, M. The Chubby lock service for loosely-coupled distributed systems. In Proc. OSDI’06, Symposium on Operating Systems Design and Implementation (2006), USENIX, pp. 335–350.

[3] CAMARGOS, L. J., SCHMIDT, R. M., AND PEDONE, F. Multicoordinated Paxos. In Proc. PODC’07, ACM Symposium on Principles of Distributed Computing (2007), ACM, pp. 316–317.

[4] CHANDRA, T. D., GRIESEMER, R., AND REDSTONE, J. Paxos made live: an engineering perspective. In Proc. PODC’07, ACM Symposium on Principles of Distributed Computing (2007), ACM, pp. 398–407.

[5] CHANG, F., DEAN, J., GHEMAWAT, S., HSIEH, W. C., WALLACH, D. A., BURROWS, M., CHANDRA, T., FIKES, A., AND GRUBER, R. E. Bigtable: a distributed storage system for structured data. In Proc. OSDI’06, USENIX Symposium on Operating Systems Design and Implementation (2006), USENIX, pp. 205–218.

[6] CORBETT, J. C., DEAN, J., EPSTEIN, M., FIKES, A., FROST, C., FURMAN, J. J., GHEMAWAT, S., GUBAREV, A., HEISER, C., HOCHSCHILD, P., HSIEH, W., KANTHAK, S., KOGAN, E., LI, H., LLOYD, A., MELNIK, S., MWAURA, D., NAGLE, D., QUINLAN, S., RAO, R., ROLIG, L., SAITO, Y., SZYMANIAK, M., TAYLOR, C., WANG, R., AND WOODFORD, D. Spanner: Google’s globally-distributed database. In Proc. OSDI’12, USENIX Conference on Operating Systems Design and Implementation (2012), USENIX, pp. 251–264.

[7] COUSINEAU, D., DOLIGEZ, D., LAMPORT, L., MERZ, S., RICKETTS, D., AND VANZETTO, H. TLA+ proofs. In Proc. FM’12, Symposium on Formal Methods (2012), D. Giannakopoulou and D. Méry, Eds., vol. 7436 of Lecture Notes in Computer Science, Springer, pp. 147–154.

[8] GHEMAWAT, S., GOBIOFF, H., AND LEUNG, S.-T. The Google file system. In Proc. SOSP’03, ACM Symposium on Operating Systems Principles (2003), ACM, pp. 29–43.

[9] GRAY, C., AND CHERITON, D. Leases: An efficient fault-tolerant mechanism for distributed file cache consistency. In Proceedings of the 12th ACM Symposium on Operating Systems Principles (1989), pp. 202–210.

[10] HERLIHY, M. P., AND WING, J. M. Linearizability: a correctness condition for concurrent objects. ACM Transactions on Programming Languages and Systems 12 (July 1990), 463–492.

[11] HUNT, P., KONAR, M., JUNQUEIRA, F. P., AND REED, B. ZooKeeper: wait-free coordination for internet-scale systems. In Proc ATC’10, USENIX Annual Technical Conference (2010), USENIX, pp. 145–158.

[12] JUNQUEIRA, F. P., REED, B. C., AND SERAFINI, M. Zab: High-performance broadcast for primary-backup systems. In Proc. DSN’11, IEEE/IFIP Int’l Conf. on Dependable Systems & Networks (2011), IEEE Computer Society, pp. 245–256.

[13] KIRSCH, J., AND AMIR, Y. Paxos for system builders. Tech. Rep. CNDS-2008-2, Johns Hopkins University, 2008.

[14] LAMPORT, L. Time, clocks, and the ordering of events in a distributed system. Communications of the ACM 21, 7 (July 1978), 558–565.

[15] LAMPORT, L. The part-time parliament. ACM Transactions on Computer Systems 16, 2 (May 1998), 133–169.

[16] LAMPORT, L. Paxos made simple. ACM SIGACT News 32, 4 (Dec. 2001), 18–25.

[17] LAMPORT, L. Specifying Systems, The TLA+ Language and Tools for Hardware and Software Engineers. Addison-Wesley, 2002.

[18] LAMPORT, L. Generalized consensus and Paxos. Tech. Rep. MSR-TR-2005-33, Microsoft Research, 2005.

[19] LAMPORT, L. Fast paxos. Distributed Computing 19, 2 (2006), 79–103.

[20] LAMPSON, B. W. How to build a highly available system using consensus. In Distributed Algorithms, O. Baboaglu and K. Marzullo, Eds. Springer-Verlag, 1996, pp. 1–17.

[21] LAMPSON, B. W. The ABCD’s of Paxos. In Proc. PODC’01, ACM Symposium on Principles of Distributed Computing (2001), ACM, pp. 13–13.

[22] LISKOV, B., AND COWLING, J. Viewstamped replication revisited. Tech. Rep. MIT-CSAIL-TR-2012-021, MIT, July 2012.

[23] LogCabin source code. http://github.com/logcabin/logcabin.

[24] LORCH, J. R., ADYA, A., BOLOSKY, W. J., CHAIKEN, R., DOUCEUR, J. R., AND HOWELL, J. The SMART way to migrate replicated stateful services. In Proc. EuroSys’06, ACM SIGOPS/EuroSys European Conference on Computer Systems (2006), ACM, pp. 103–115.

[25] MAO, Y., JUNQUEIRA, F. P., AND MARZULLO, K. Mencius: building efficient replicated state machines for WANs. In Proc. OSDI’08, USENIX Conference on Operating Systems Design and Implementation (2008), USENIX, pp. 369–384.

[26] MAZIÈRES, D. Paxos made practical. http://www.scs.stanford.edu/~dm/home/papers/paxos.pdf, Jan. 2007.

[27] MORARU, I., ANDERSEN, D. G., AND KAMINSKY, M. There is more consensus in egalitarian parliaments. In Proc. SOSP’13, ACM Symposium on Operating System Principles (2013), ACM.

[28] Raft user study. http://ramcloud.stanford.edu/~ongaro/userstudy/.

[29] OKI, B. M., AND LISKOV, B. H. Viewstamped replication: A new primary copy method to support highly-available distributed systems. In Proc. PODC’88, ACM Symposium on Principles of Distributed Computing (1988), ACM, pp. 8–17.

[30] O’NEIL, P., CHENG, E., GAWLICK, D., AND ONEIL, E. The log-structured merge-tree (LSM-tree). Acta Informatica 33, 4 (1996), 351–385.

[31] ONGARO, D. Consensus: Bridging Theory and Practice. PhD thesis, Stanford University, 2014 (work in progress). http://ramcloud.stanford.edu/~ongaro/thesis.pdf.

[32] ONGARO, D., AND OUSTERHOUT, J. In search of an understandable consensus algorithm. In Proc ATC’14, USENIX Annual Technical Conference (2014), USENIX.

[33] OUSTERHOUT, J., AGRAWAL, P., ERICKSON, D., KOZYRAKIS, C., LEVERICH, J., MAZIÈRES, D., MITRA, S., NARAYANAN, A., ONGARO, D., PARULKAR, G., ROSENBLUM, M., RUMBLE, S. M., STRATMANN, E., AND STUTSMAN, R. The case for RAMCloud. Communications of the ACM 54 (July 2011), 121–130.

[34] Raft consensus algorithm website. http://raftconsensus.github.io.

[35] REED, B. Personal communications, May 17, 2013.

[36] ROSENBLUM, M., AND OUSTERHOUT, J. K. The design and implementation of a log-structured file system. ACM Trans. Comput. Syst. 10 (February 1992), 26–52.

[37] SCHNEIDER, F. B. Implementing fault-tolerant services using the state machine approach: a tutorial. ACM Computing Surveys 22, 4 (Dec. 1990), 299–319.

[38] SHVACHKO, K., KUANG, H., RADIA, S., AND CHANSLER, R. The Hadoop distributed file system. In Proc. MSST’10, Symposium on Mass Storage Systems and Technologies (2010), IEEE Computer Society, pp. 1–10.

[39] VAN RENESSE, R. Paxos made moderately complex. Tech. Rep. Cornell University, 2012.
