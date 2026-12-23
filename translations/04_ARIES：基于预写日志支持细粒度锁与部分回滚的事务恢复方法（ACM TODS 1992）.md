# ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging

> **作者**：C. Mohan（IBM Almaden Research Center）、Don Haderle（IBM Santa Teresa Laboratory）、Bruce Lindsay、Hamid Pirahesh、Peter Schwarz（IBM Almaden Research Center）  
> **作者地址**：C. Mohan, Data Base Technology Institute, IBM Almaden Research Center, San Jose, CA 95120；D. Haderle, Data Base Technology Institute, IBM Santa Teresa Laboratory, San Jose, CA 95150；B. Lindsay, H. Pirahesh, and P. Schwarz, IBM Almaden Research Center, San Jose, CA 95120.  
> **出处**：*ACM Transactions on Database Systems*, Vol. 17, No. 1, March 1992, Pages 94–162  
> **版权许可**：Permission to copy without fee all or part of this material is granted provided that the copies are not made or distributed for direct commercial advantage, the ACM copyright notice and the title of the publication and its date appear, and notice is given that copying is by permission of the Association for Computing Machinery. To copy otherwise, or to republish, requires a fee and/or specific permission. © 1992 0362-5915/92/0300-0094 $1.50

## 摘要

本文提出了一种简单而高效的方法，称为 **ARIES**（*Algorithm for Recovery and Isolation Exploiting Semantics*，利用语义的恢复与隔离算法），它使用 Write-Ahead Logging（WAL）来支持事务的 partial rollback、fine-granularity（例如记录级）加锁以及恢复。我们引入了 *repeating history*（重演历史）范式，在系统故障后的重启期间执行败者事务（loser transaction）的回滚之前，先重做（redo）所有缺失的更新。ARIES 在每个页面中使用一个日志序列号（LSN），以将该页面的状态与针对该页面的已记录更新关联起来。事务的所有更新都会被记录到日志中，包括在回滚期间执行的更新。通过将回滚期间写入的日志记录适当地链接到正向执行期间写入的日志记录，即使面对重启期间的重复故障或嵌套回滚，也能确保回滚期间的日志量是有界的。我们处理了在构建和运行工业级事务处理系统时非常重要的多种特性。ARIES 支持 fuzzy checkpoint、选择性与延迟重启、fuzzy image copy、media recovery，以及利用操作语义并要求具备操作日志记录（operation logging）能力的高并发 lock 模式（例如递增/递减）。ARIES 在可实现的缓冲区管理策略方面具有灵活性，并能高效地支持可变长度对象。通过在重启期间启用并行性、采用面向页面的重做（page-oriented redo）和逻辑撤销（logical undo），它增强了并发性和性能。我们说明了为何 System R 中某些基于 shadow page 技术的日志记录与恢复范式在 WAL 上下文中需要改变。我们将 ARIES 与 DB2™、IMS 和 Tandem™ 系统中基于 WAL 的恢复方法进行了比较。ARIES 不仅适用于数据库管理系统，还适用于持久化面向对象语言、可恢复文件系统和基于事务的操作系统。ARIES 已在不同程度上实现于 IBM 的 OS/2™ Extended Edition Database Manager、DB2、Workstation Data Save Facility/VM、Starburst 和 QuickSilver，以及威斯康星大学的 EXODUS 和 Gamma 数据库机中。

**分类与主题描述符**：D.4.5 [Operating Systems]: Reliability—*backup procedures, checkpoint/restart, fault tolerance*；E.5 [Data]: Files—*backup/recovery*；H.2.2 [Database Management]: Physical Design—*recovery and restart*；H.2.4 [Database Management]: Systems—*concurrency, transaction processing*；H.2.7 [Database Management]: Database Administration—*logging and recovery*

**通用术语**：Algorithms, Design, Performance, Reliability

**附加关键词和短语**：Buffer management, latching, locking, space management, write-ahead logging

---

## 1. 引言

在本节中，我们首先介绍与恢复、并发控制和缓冲区管理相关的一些基本概念，然后概述本文其余部分的组织结构。

### 1.1 日志、故障与恢复方法

事务（transaction）概念如今已被广泛理解，并且存在已久。它封装了 *ACID*（Atomicity 原子性、Consistency 一致性、Isolation 隔离性和 Durability 持久性）属性 [36]。事务概念的应用并不仅限于数据库领域 [6, 17, 22, 23, 30, 39, 40, 51, 74, 88, 90, 101]。在多事务并发执行和各种故障面前保证事务的原子性和持久性，是事务处理中一个非常重要的问题。虽然过去已经开发了许多方法来处理这个问题，但这些方法的假设、性能特征以及复杂性和临时拼凑（ad hoc）的性质并不总是令人满意。这类问题的解决方案可以通过以下若干指标来评判：

- 页内和跨页支持的并发度；
- 所得逻辑的复杂度；
- 数据和日志在非易失性存储及内存中的空间开销；
- 重启恢复和正常处理期间所需的同步与异步 I/O 次数开销；
- 支持的功能种类（partial rollback 等）；
- 重启恢复期间执行的处理量；
- 重启恢复期间支持的并发处理度；
- 由死锁引起的系统诱导事务回滚程度；
- 对存储数据施加的限制（例如，要求所有记录具有唯一键、将对象最大大小限制为页面大小等）；
- 支持新颖 lock 模式的能力，这些模式基于可交换性及其他属性 [2, 26, 38, 45, 88, 89]，允许不同事务对同一数据并发执行诸如递增/递减之类的操作，等等。

本文介绍一种名为 **ARIES**[^1]（*Algorithm for Recovery and Isolation Exploiting Semantics*）的新恢复方法，它在所有这些指标上都表现得非常出色。它还提供了极大的灵活性，以便利用某类应用的一些特殊特征来获得更好的性能（例如，IMS Fast Path [28, 42] 高效支持的那类应用）。

为了满足事务和数据恢复保证，ARIES 在一个*日志（log）*中记录事务的进展，以及那些导致可恢复数据对象发生变化的动作。日志成为确保事务的已提交动作在各种故障发生后仍能反映在数据库中，或者其未提交动作被撤销（即回滚）的依据。当记录的动作反映数据对象内容时，这些日志记录也成为重建损坏或丢失数据（即 media recovery）的依据。*从概念上讲*，日志可以被看作是一个不断增长的*顺序*文件。在实际实现中，可以串行方式使用多个物理文件，以便于归档日志记录 [15]。每条日志记录在追加到日志时都会被分配一个唯一的*日志序列号（LSN）*。LSN 按递增顺序分配。通常，它们是相应日志记录的*逻辑*地址。有时，版本号或时间戳也被用作 LSN [67]。如果使用不止一个日志来存储与*不同*数据片相关的日志记录，则必须使用某种形式的 two-phase commit 协议（例如，当前的行业标准 Presumed Abort 协议 [63, 64]）。

日志的非易失性版本存储在通常所谓的*稳定存储（stable storage）*上。稳定存储是指在系统故障期间保持完整且可用的非易失性存储。磁盘是非易失性存储的一个例子，通常通过在不同设备上同步维护日志的两个相同副本来提高其稳定性。我们预期存储在直接存取存储设备上的联机日志记录会定期归档到更便宜、更慢的介质（如磁带）上。一旦生成了适当的数据库映像副本（image copy / 归档转储）且不再需要这些日志记录进行 media recovery，已归档的日志记录就可以被丢弃。

每当写入日志记录时，它们首先被放置在日志文件的*易失性*存储（即虚拟存储）缓冲区中。仅在某些时刻（例如，在提交时），直到某个点（LSN）为止的日志记录才按日志页顺序被写入稳定存储。这称为*强制刷盘日志至该 LSN（forcing the log up to that LSN）*。除了由事务和缓冲区管理器活动引起的强制刷盘外，系统进程还可以在后台随着日志缓冲区的填满而定期强制刷盘日志缓冲区。

为了便于阐述，我们假设每条日志记录只描述对单个页面执行的更新。但这并不是 ARIES 的要求。事实上，在 Starburst [87] 的 ARIES 实现中，有时会写入一条单日志记录来描述对两个页面的更新。日志记录的 *undo*（分别为 *redo*）部分提供有关如何撤销（分别为重做）事务执行的更改的信息。同时包含 undo 和 redo 信息的日志记录称为 *undo-redo 日志记录（undo-redo log record）*。有时，写入的日志记录可能仅包含 redo 信息或仅包含 undo 信息。这种记录分别称为 *redo-only 日志记录*或 *undo-only 日志记录*。根据所执行的动作，undo-redo 信息可以按*物理方式*（例如，对象内特定字段的更新前映像和更新后映像或值）记录，也可以按*操作方式*（例如，将记录 15 的字段 3 加 5，将记录 10 的字段 4 减 3）记录。操作日志记录（operation logging）允许使用高并发 lock 模式，这些模式利用了在数据上执行的操作的语义。例如，对于某些操作，同一记录字段可能包含许多事务的未提交更新。这允许比 [3] 中模型的 *strict executions*（严格执行）属性所允许的更高并发度——strict executions 本质上要求被修改的对象必须在提交期间排他地（X 模式）加锁。

ARIES 使用广泛接受的预写日志（write-ahead logging，**WAL**）协议。基于 WAL 的部分商业和原型系统包括 IBM 的 AS/400™ [9, 21]、CMU 的 Camelot [23, 90]、IBM 的 DB2™ [1, 10, 11, 12, 13, 14, 15, 19, 35, 96]、Unisys 的 DMS/1100 [27]、Tandem 的 Encompass™ [4, 37]、IBM 的 IMS [42, 43, 53, 76, 80, 94]、Informix 的 Informix-Turbo™ [16]、Honeywell 的 MRDS [91]、Tandem 的 NonStop SQL™ [95]、MCC 的 ORION [29]、IBM 的 OS/2 Extended Edition™ Database Manager [7]、IBM 的 QuickSilver [40]、IBM 的 Starburst [87]、SYNAPSE [78]、IBM 的 System/38 [99]，以及 DEC 的 VAX DBMS™ 和 VAX Rdb/VMS™ [81]。在基于 WAL 的系统中，更新后的页面会被写回它当初被读出的同一个非易失性存储位置。也就是说，在非易失性存储上执行的是*就地更新（in-place updating）*。这与诸如 System R 和 SQL/DS [5] 等系统中使用的 shadow page 技术形成对比，如图 1 所示。在 shadow page 技术中，页面的更新版本被写入非易失性存储上的不同位置，而如果系统在下一次 checkpoint 之前发生故障，则使用页面的先前版本来执行数据库恢复。

![Fig. 1. Shadow page technique](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig01_shadow_page.png)

> **Fig. 1. Shadow page technique.**  
> 逻辑页面 LP1 从物理页面 P1 读出，修改后写入物理页面 P1'。P1' 是*当前（current）*版本，而 P1 是*影子（shadow）*版本。在 checkpoint 期间，影子版本被丢弃，当前版本同时成为影子版本。发生故障时，使用日志和数据库的影子版本执行数据库恢复。

*WAL 协议*断言：在允许变更后的数据替换非易失性存储上的先前版本之前，代表对某些数据所做更改的日志记录必须已经在稳定存储上。也就是说，在描述对该页面更新的日志记录至少其 undo 部分已被写入稳定存储之前，系统不允许将已更新页面写入数据库的非易失性存储版本。为了能够强制执行此协议，使用 WAL 恢复方法的系统在每个页面中存储描述该页面上最近一次更新的日志记录的 LSN。关于为何 WAL 技术被认为优于 shadow page 技术的讨论，读者可参阅 [31, 97]。[16, 78] 讨论了使用单独日志来执行影子（shadowing）的方法。虽然这些方法避免了原始 shadow page 技术的一些问题，但它们仍然保留了一些重要缺点，并且引入了新的缺点。类似的评论也适用于 [82, 88] 中建议的方法。稍后在第 10 节中，我们将展示当我们需要支持高并发度和第 2 节中描述的各种特性时，System R 中基于 shadow page 技术的某些恢复范式为何在 WAL 上下文中是不合适的。

事务状态也存储在日志中，并且在通过将日志强制刷盘至事务提交日志记录的 LSN、使其已提交状态及其所有日志数据都安全地记录在稳定存储上之前，不能认为任何事务已经完成。这使得重启恢复过程能够恢复任何已成功完成、但其更新页面在系统故障前尚未物理写入非易失性存储的事务。这意味着，在事务所有日志记录的 redo 部分都已写入稳定存储之前，不允许事务完成其*提交（commit）*处理（见 [63, 64]）。

我们处理三种类型的故障：事务或进程故障、系统故障以及介质或设备故障。当发生*事务或进程故障*时，通常事务处于其更新必须被撤销的状态。如果进程消失时正处于执行某些更新的中间状态，则该事务可能已经损坏了缓冲池中的某些页面。当发生*系统故障*时，通常易失性存储（虚拟存储）内容会丢失，必须重启事务系统，并使用数据库和日志的非易失性存储版本执行恢复。当发生*介质或设备故障*时，通常该介质的内容会丢失，必须使用丢失数据的映像副本（归档转储）版本和日志来恢复丢失的数据。

*正向处理（Forward processing）*是指系统处于正常（即非重启恢复）处理时执行的更新，此时事务正在由于用户或应用程序发出的数据操作调用（例如 SQL）而更新数据库。也就是说，事务不是在回滚并使用日志生成（undo）更新调用。*Partial rollback（部分回滚）*是指在事务执行期间设置 *savepoint（保存点）*，并在事务稍后请求回滚自先前建立的 savepoint 以来该事务所做的更改的能力 [1, 31]。这与*完全回滚（total rollback）*形成对比，在完全回滚中，事务的所有更新都被撤销并且事务被终止。由于本文仅讨论数据库恢复，savepoint 概念是否暴露在应用程序级别对我们来说并不重要。如果一次 partial rollback 之后又跟着一次完全回滚，或者另一次终止点早于第一次回滚终止点的 partial rollback，则称发生了*嵌套回滚（nested rollback）*。*Normal undo（正常撤销）*是指系统处于正常运行时进行的完全或部分事务回滚。Normal undo 可能由事务的回滚请求引起，也可能由系统因死锁或错误（例如完整性约束违反）发起。*Restart undo（重启撤销）*是指系统故障后重启恢复期间的事务回滚。为了使 partial rollback 或 total rollback 更高效并使调试更容易，事务写入的所有日志记录都通过日志记录中的 `PrevLSN` 字段按时间逆序链接在一起。也就是说，事务最近写入的日志记录会指向该事务先前最近写入的日志记录（如果存在的话）。[^2] 在许多基于 WAL 的系统中，回滚期间执行的更新使用所谓的*补偿日志记录（compensation log records, CLRs）*来记录 [15]。如果在回滚期间遇到 CLR，是否撤销该 CLR 的更新取决于具体系统。正如我们稍后将看到的，在 ARIES 中，CLR 的更新永远不会被撤销，因此 CLR 被视为 redo-only 日志记录。

如果在重做其更新的日志记录中描述了在正常处理期间最初修改的是数据库的哪一页，并且在重做过程中修改的是同一页，则称发生了 *page-oriented redo（面向页面的重做）*。重做该更新无需访问表或索引的内部描述符。也就是说，无需检查数据库的其他任何页面。这与 System R、SQL/DS 和 AS/400 中索引所需的*逻辑重做（logical redo）*形成对比 [21, 62]。在那些系统中，由于索引更改不单独记录日志，而是使用数据页的日志记录来重做，因此执行重做需要访问数据库的若干描述符和页面。必须重新遍历索引树以确定要修改的页面，而且有时由于该重做操作而修改的索引页可能与正常处理期间最初修改的索引页不同。能够执行 page-oriented redo 使系统能够提供对象间的*恢复独立性（recovery independence）*。也就是说，恢复一个页面的内容不需要访问数据库的任何其他（数据或目录）页面。正如我们稍后将描述的那样，这使得 media recovery 非常简单。

以类似的方式，我们可以定义 *page-oriented undo（面向页面的撤销）*和 *logical undo（逻辑撤销）*。能够执行 logical undo 允许系统提供比仅限于 page-oriented undo 时更高的并发度。这是因为前者在适当的并发控制协议配合下，允许另一事务将一个事务的未提交更新移动到另一个页面。如果仅限于 page-oriented undo，那么后一个事务就必须等待前一个事务提交。page-oriented redo 和 page-oriented undo 允许更快的恢复，因为除了日志记录中提到的页面外，不会访问数据库的其他页面。为了效率，ARIES 支持 page-oriented redo；为了高并发性，ARIES 支持 logical undo。在 [62] 中，我们介绍了用于 B⁺ 树索引并发控制和恢复的 ARIES/IM 方法，并通过将 ARIES/IM 与其他索引方法进行比较，展示了能够执行 logical undo 的优势。

[^1]: 选择 ARIES 这个名字，除了作为描述我们恢复方法某些特征的首字母缩略词外，还意在传达我们的工作与 IBM Starburst 项目之间的关系，因为 Aries（白羊座）是一个星座的名称。
[^2]: AS/400、Encompass 和 NonStop SQL 不会显式链接事务写入的所有日志记录。这使得 undo 效率低下，因为必须执行日志的顺序反向扫描才能检索事务的所有目标日志记录。

### 1.2 Latch 与 Lock

通常使用 *latch* 和 *lock* 来控制对共享信息的访问。关于 lock 的讨论在文献中已经非常广泛。另一方面，关于 latch 的讨论则相对较少。*Latch* 类似于信号量。通常，latch 用于保证数据的物理一致性，而 *lock* 用于保证数据的逻辑一致性。我们之所以需要关心物理一致性，是因为需要支持多处理器环境。Latch 的持有时间通常比 lock 短得多。此外，死锁检测器不会被告知 latch 等待。Latch 的请求方式必须能够避免仅涉及 latch 的死锁，或涉及 latch 与 lock 的死锁。

获取和释放 latch 的开销比获取和释放 lock 低得多。在无冲突情况下，前者的开销是几十条指令，而后者是几百条指令。Latch 之所以更便宜，是因为 *latch 控制信息*总是位于虚拟内存中的固定位置，给定 latch 名称即可直接寻址该信息。正如本文稍后以及 [57, 62] 中介绍的协议所示，每个事务最多同时持有两到三个 latch。因此，可以在事务一开始就为每个事务永久分配 *latch 请求块*，并用事务 ID 等信息初始化。另一方面，通常必须动态获取、格式化和释放单个 lock 的存储空间，这会导致获取和释放 lock 需要执行更多指令。这样做是可取的，因为在大多数系统中，可加锁对象（lockable object）的数量比可加 latch 对象（latchable object）的数量多出许多数量级。通常，与所有事务当前持有或请求的 lock 相关的所有信息都存储在一个集中的哈希表中。通过先对 lock 名称进行哈希以获得哈希锚点的地址，然后可能沿着指针链追踪，从而实现对特定 lock 信息的寻址。通常，在试图定位 *lock 控制块*的过程中，因为多个事务可能同时读取和修改锁表的内容，会获取并释放一个或多个 latch——一个作用于哈希锚点的 latch，以及可能另一个作用于该特定 lock 的持有者与等待者链表的 latch。

Lock 可以在不同的*模式（mode）*下获取，如 S（Shared，共享）、X（eXclusive，排他）、IX（Intention eXclusive，意向排他）、IS（Intention Shared，意向共享）和 SIX（Shared Intention eXclusive，共享意向排他），并且可以在不同的*粒度（granularity）*下获取，如记录（元组）、表（关系）和文件（表空间）[32]。S 和 X 锁是最常见的。S 提供读权限，X 提供读写权限。仅当不同事务的 lock 模式*兼容（compatible）*时，它们才能同时持有同一给定对象上的 lock。上述 lock 模式之间的兼容性关系如图 2 所示。对勾（“√”）表示相应的模式兼容。在*多粒度/分层加锁（hierarchical locking）*中，意向锁（IX、IS 和 SIX）通常在层次结构的较高层（例如表）上获取，而 S 和 X 锁在较低层（例如记录）上获取。非意向模式锁（S 和 X）在层次结构的某一层上获取时，会*隐式*授予该高层对象的较低层对象上的相应模式锁。另一方面，意向模式锁仅授予在较低层对象上请求相应意向或非意向模式锁的权限。例如，表上的 SIX 锁隐式授予该表所有记录上的 S 锁，并允许在记录上*显式*请求 X 锁。此外，文献中还定义了语义上丰富的 lock 模式 [2, 38, 45, 55]，ARIES 可以兼容它们。

**Fig. 2. Lock mode compatibility matrix（锁模式兼容性矩阵）**

| | S | X | IS | IX | SIX |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **S** | √ | | √ | | |
| **X** | | | | | |
| **IS** | √ | | √ | √ | √ |
| **IX** | | | √ | √ | |
| **SIX** | | | √ | | |

Lock 请求可以带有 *conditional（条件）*或 *unconditional（无条件）*选项。*Conditional* 请求意味着如果处理该请求时无法立即授予该 lock，则请求者不愿意等待。*Unconditional* 请求意味着请求者愿意等待，直到该 lock 变得可授予。Lock 可以持有不同的*持续时间（duration）*。*Instant duration（瞬时持续时间）* lock 的无条件请求意味着该 lock 实际上不会被授予，但锁管理器必须延迟返回 lock 调用的成功状态，直到该 lock 变得可授予。*Manual duration（手动持续时间）* lock 在获取后的一段时间释放，通常远早于事务终止。*Commit duration（提交持续时间）* lock 仅在事务终止（即提交或回滚完成）时释放。上述关于条件请求、不同模式和持续时间的讨论（commit duration 除外）也适用于 latch。

### 1.3 细粒度加锁

细粒度（例如记录级）加锁早已被非关系型数据库系统（例如 IMS [53, 76, 80]）所支持。令人惊讶的是，只有少数商业可用的关系型系统提供细粒度加锁，尽管 IBM 的 System R [32]、S/38 [99] 和 SQL/DS [5] 以及 Tandem 的 Encompass [37] 从一开始就支持记录和/或键加锁。[^3] 尽管在 WAL 上下文中提供细粒度加锁仍有许多有趣的问题有待解决，但研究界一直没有对这一领域给予足够的关注 [3, 75, 88]。System R 的部分解决方案之所以有效，仅仅是因为它将 shadow page 恢复技术与加锁结合使用（见第 10 节）。以灵活的方式支持细粒度加锁和可变长度记录，需要解决一些在数据库文献中从未真正讨论过的有趣存储管理问题。不幸的是，为 System R 开发且现已成为 SQL/DS 一部分的一些有趣技术并未在文献中记录。尽管这会使本文篇幅变长，我们仍将在此讨论其中一些问题及其解决方案。

随着支持高并发度变得日益重要（见 [79] 中对一个需要极高并发度应用的描述），以及面向对象系统的普及，有必要发明能够利用数据上操作语义 [2, 26, 38, 88, 89] 并高效支持细粒度加锁的并发控制和恢复方法。面向对象系统可能倾向于鼓励用户定义大量小对象，用户也会期望对象实例是合适的加锁粒度。在面向对象的逻辑数据库视图中，将作为对象物理容器的页面概念视为对象访问和修改期间的加锁单位是很不自然的。此外，面向对象系统的用户在事务过程中往往有许多终端交互，从而增加了 lock 的持有时间。如果加锁单位是页面，锁等待时间和死锁可能性将会加剧。关于面向对象环境中事务管理的其他讨论可见 [22, 29]。

随着越来越多的客户将关系型系统用于生产应用，在不要求系统用户或管理员进行过多调优的情况下处理 *hot-spots（热点数据）* [28, 34, 68, 77, 79, 83] 和存储管理变得越来越重要。由于关系型系统在很大程度上因其易用性而受欢迎，因此我们必须比在非关系型系统上下文中更加重视这一领域。除了对用户数据的高并发需求之外，即使普通用户也可以在关系型系统中轻松执行联机数据定义操作，这也要求至少对目录数据支持高并发访问。由于索引中的一个叶页面通常描述数百个数据页中的数据，因此对索引数据采用页面级加锁是完全不可接受的。我们需要一种灵活的恢复方法，以便在索引访问期间支持高并发度。

上述事实说明了支持诸如递增/递减之类的语义丰富 lock 模式的必要性，这些模式允许多个事务并发修改甚至同一片数据。在资金转账应用中，众多事务会频繁对分行和出纳员余额执行递增和递减操作。如果这些事务被迫只使用 X 锁，那么即使它们的操作是可交换的，它们也会被串行化。

[^3]: Encompass 和 S/38 对记录只有 X 锁，且这些系统不会为读操作自动获取 lock。

### 1.4 缓冲区管理

缓冲区管理器（buffer manager, BM）是事务系统中负责管理缓冲池并执行 I/O 以从数据库的非易失性存储版本读写页面的组件。可以使用 BM 的 *fix* 原语来请求数据库中某个逻辑页面的缓冲区地址。如果所请求的页面不在缓冲池中，BM 会分配一个缓冲区槽（buffer slot）并将该页面读入。可能存在某些情况（例如，在 B⁺ 树页面分裂期间分配新页面时），非易失性存储上某个页面的当前内容无关紧要。在这种情况下，如果 BM 在缓冲池中找不到该页面，可以使用 *fix_new* 原语让 BM 分配一个*空闲*槽并返回该槽的地址。`fix_new` 调用者随后将按需要格式化该页面。一旦页面被 fix（固定）在缓冲池中，在数据操作组件发出 *unfix* 原语之前，相应的缓冲区槽不能用于页面替换。实际上，BM 为每个页面维护一个 *fix 计数（fix count）*，每次 fix 操作加一，每次 unfix 操作减一。如果缓冲池中某页面的缓冲区版本具有尚未反映在同一页面的非易失性存储版本中的更新，则称该页面为 *dirty（脏页）*。fix 原语也用于传达修改该页面的意图。当没有持有带修改意图的 fix 时，脏页可以被写回非易失性存储，从而允许在写出页面时对其进行读访问。[96] 讨论了 BM 在后台持续将脏页写入非易失性存储的作用：这可以减少系统故障发生时所需的 redo 工作量，并且可以使缓冲池中一定比例的页面保持非脏状态，以便在替换其他页面时无需在替换时刻执行同步写 I/O。在执行这些写入时，BM 确保遵守 WAL 协议。因此，BM 可能必须在将脏页写入非易失性存储之前将日志强制刷盘至该脏页的 LSN。鉴于如今常见的大型缓冲池，我们预期此类强制刷盘非常罕见，绝大多数日志强制刷盘将由事务提交或进入 prepare 状态引起。

BM 还实现了对页面加 latch 的支持。为了提供对页面 latch 的直接寻址并减少与这些 latch 相关的存储开销，逻辑页面上的 latch 实际上是相应缓冲区槽上的 latch。这意味着逻辑页面只有在被 fix 到缓冲池中之后才能加 latch，并且必须在页面被 unfix 之前释放该 latch。这些都是非常容易接受的条件。Latch 控制信息存储在相应缓冲区槽的缓冲区控制块（buffer control block, BCB）中。BCB 还包含逻辑页面的标识、fix 计数、页面的脏状态等信息。

在现存的许多系统中，缓冲区管理策略各不相同（见第 11 节“其他基于 WAL 的方法”）。如果在事务提交之前允许将该事务修改的页面写入非易失性存储上的永久数据库，则称缓冲区管理器遵循 *steal* 策略（相关术语见 [36]）。否则，称采用 *no-steal* 策略。Steal 意味着在 normal undo 或 restart undo 期间，可能必须在数据库的非易失性存储版本上执行某些 undo 工作。如果在事务修改的所有页面都写入永久数据库版本之前不允许该事务提交，则称采用 *force* 策略。否则，称采用 *no-force* 策略。在 force 策略下，重启恢复期间不需要为已提交事务执行任何 redo 工作。即使在虚拟存储数据库缓冲区中，当事务发出相应的数据库调用时更新也不就地执行，而是保存在别处的待处理列表中，仅在确定事务肯定提交之后才使用待处理列表信息就地执行，则称发生了*延迟更新（Deferred updating）*。如果事务需要回滚，则丢弃或忽略该待处理列表。延迟更新策略会影响事务是否能“看到”自己的更新，以及是否可以进行 partial rollback。

有关缓冲区管理的更多讨论，请参阅 [8, 15, 24, 96]。

### 1.5 论文组织结构

本文其余部分的组织结构如下。在第 2 节陈述我们的目标并在第 3 节概述新恢复方法 ARIES 之后，我们在第 4 节介绍 ARIES 在正常处理和重启恢复期间使用的重要数据结构。接下来，第 5 节介绍正常处理期间遵循的协议，随后第 6 节描述重启恢复期间执行的处理。后者还介绍了在恢复期间利用并行性的方法，以及选择性执行恢复或推迟部分数据恢复的方法。然后，第 7 节描述在重启恢复的不同日志扫描阶段执行 checkpoint 的算法，以减轻恢复期间发生故障的影响。紧接着，第 8 节描述如何支持 fuzzy image copy 和 media recovery。第 9 节引入 *nested top action* 这一重要概念，并提出一种高效实现它们的方法。第 10 节描述并评判起源于 shadow page 技术和 System R 上下文的某些现有恢复范式，讨论在 WAL 上下文中使用这些范式引起的问题。第 11 节详细描述了 IMS、DB2、Encompass 和 NonStop SQL 等不同系统中使用的许多基于 WAL 的恢复方法的特点。第 12 节概述了 ARIES 的许多不同特性。最后，我们在第 13 节总结了 ARIES 提供灵活性和效率的特性，并描述了 ARIES 的扩展及其实现的当前状态。

除了提出一种新的恢复方法外，作为我们工作的动机，我们还描述了 System R 恢复中此前未发表的一些方面。出于比较目的，我们还对其他基于 WAL 的系统所使用的恢复方法进行了综述，并收集了出现在若干出版物中的信息，其中许多出版物并不容易获得。本文的目的之一是展示恢复技术、加锁粒度和存储管理方案的不同选择所导致的错综复杂且不明显的交互作用。不能随意独立地做出这些选择，并仍期望它们的组合能够正确且高效地协作。这一点需要加以强调，因为在大多数关于并发控制和恢复的论文和书籍中，它并未得到充分处理。在本文中，我们尽量涵盖在构建和运行工业级事务处理系统时遇到的所有与恢复相关的有趣问题。

## 2. 目标（GOALS）

本节列出了我们工作的目标，并概述了在设计一个支持这些预期特性的恢复方法时所面临的困难。这些目标与前文第 1.1 节中讨论的恢复方法比较指标相对应。

*简洁性（Simplicity）。* 与数据管理的其他方面相比，并发与恢复在思考和编程上都是复杂的课题。如果算法过于复杂，就必然容易出错。因此，我们力求设计出一种简单、但同时又强大且灵活的算法。尽管本文由于全面讨论了许多在文献中大多被忽略的问题而篇幅较长，但主算法本身其实相当简单。希望第 3 节提供的概述能给读者带来这种感受。

*操作日志（Operation logging）。* 恢复方法必须允许操作日志（以及值日志），以便能够支持语义丰富的锁模式。这样一来，当两个事务的操作在语义上兼容时（例如增量/减量操作；见 [2, 26, 45, 88]），一个事务就可以修改另一个尚未提交的事务先前已经修改过的同一数据。显而易见，始终执行值日志或状态日志（即记录被修改数据的前像（before-image）和后像（after-image））的恢复方法，无法支持操作日志。这包括那些对页面所有修改执行非常物理的——面向字节的（byte-oriented）——日志记录的系统 [6, 76, 81]。支持操作日志的困难在于，我们需要使用像 `LSN` 这样的概念，精确地跟踪某个页面相对于与其相关的已记录日志操作所处的确切状态。在未能确定原始更新确实存在或确实不存在的情况下，分别不应执行该更新的撤销（undo）或重做（redo）。这也意味着，如果一个或多个先前修改过某页面的事务开始回滚，那么我们需要精确地知道该页面在回滚过程中受到了怎样的影响，以及每个回滚目前已经完成了多少。这就要求回滚期间执行的更新也要通过所谓的补偿日志记录（compensation log records，简称 `CLR`）来记录日志。`LSN` 概念使我们能够避免在操作效果已经存在于页面中时再次尝试重做该操作，也使我们能够避免在操作效果不在页面中时尝试撤销该操作。操作日志还允许我们在认为合适时执行逻辑日志（logical logging），这意味着并非页面上发生变化的每一处都需要显式地记录日志，从而节省日志空间。例如，页面上的空闲空间量等控制信息的变化就不需要记录日志。redo 和 undo 操作可以以逻辑方式执行。关于操作日志和值日志的详细讨论，见 [88]。

*灵活的存储管理（Flexible storage management）。* 对变长数据（varying length data）存储和操作的高效支持十分重要。与 IMS 等系统不同，这里的意图是避免为了对因删除和导致数据缩小的更新而释放的空间进行垃圾回收（garbage collect），而必须对数据进行脱机重组（off-line reorganization）。我们希望恢复方法和并发控制方法使得日志记录和加锁在性质上是逻辑的，这样页面内为了垃圾回收而进行的数据移动不会导致被移动的数据被加锁或使这些移动操作被记录到日志中。对于索引，这也意味着一个事务必须能够分裂一个叶子页面，即使该页面当前包含另一个事务插入的尚未提交的数据。这可能会导致利用日志执行面向页面的撤销（page-oriented undos）时出现问题；此时可能需要 `logical undo`。此外，我们还希望允许释放了部分空间的事务在必要时能够在其随后的插入活动中使用该空间 [50]。例如，System R 在数据页面中就不允许这样做。

*部分回滚（Partial rollbacks）。* 新的恢复方法必须支持保存点（savepoints）以及回滚到保存点（即部分回滚，partial rollbacks）的概念。这对于以用户友好的方式（即不要求整个事务完全回滚）处理完整性约束违例（见 [1, 31]），以及处理因使用过时缓存信息而引发的问题（见 [49]）至关重要。

*灵活的缓冲区管理（Flexible buffer management）。* 恢复方法应对生效的缓冲区管理策略（`steal`、`force` 等）做出尽可能少的限制性假设。与此同时，该方法必须能够利用任何具体生效策略的特性（例如，采用 `force` 策略时，无需为已提交事务执行任何重做）。这种灵活性可以带来更高的并发度、更少的 I/O 以及对缓冲区存储空间的高效利用。根据所采用策略的不同，系统故障后重启恢复（restart recovery）期间或介质恢复（media recovery）期间需要执行的工作可能会或多或少变得复杂。必须指出的是，即使拥有大内存，`steal` 策略仍然非常可取。这是因为，在 `no-steal` 策略下，由于细粒度加锁以及事务对该页面的重叠更新，如果某个页面始终包含未提交的更新，那么该页面可能永远无法被写入非易失性存储。在存在长运行事务的情况下，这种状况会进一步恶化。在这些条件下，系统要么不得不频繁地通过静默（quiescing）页面上的所有活动（即锁定页面上的所有对象）并将页面写入非易失性存储来降低并发度，要么什么都不做，从而在系统发生故障时付出巨大的重启恢复代价。此外，`no-steal` 策略还会引入额外的簿记开销，用于跟踪某个页面是否包含任何未提交的更新。我们认为，鉴于我们支持语义丰富的锁模式、部分回滚以及高效处理变长对象的目标，在一般情况下，我们需要执行 undo 日志记录和原地更新（in-place updating）。因此，像 AIM 的事务工作区模型（transaction workspace model）[46] 这样的方法对于我们的目的而言不够通用。关于 `no-steal` 的其他问题将在第 11 节结合 IMS Fast Path 进行讨论。

*恢复独立性（Recovery independence）。* 应当能够以不同的粒度（而不仅仅是在整个数据库级别）进行镜像拷贝（档案转储，archive dump），并执行介质恢复或重启恢复。某个对象的恢复不应强迫另一个对象并发地或锁步式（lock-step）地进行恢复。可以将这一点与 System R 中实现的影子页（shadow page）技术进行对比：在 System R 中，索引和空间管理信息是从整个数据库的内部一致状态出发，与用户数据和目录表（关系）信息锁步恢复的，并通过如同正常处理一样重做所有相关对象的变更来完成。恢复独立性意味着，在某个对象的重启恢复期间，不能去访问数据库中的目录信息以获取该对象及其相关对象的描述符，因为该信息本身可能正在与被恢复对象并行地进行恢复，两者可能处于不同步状态 [14]。在重启恢复期间，应当能够进行选择性恢复（selective recovery），并将某些对象的恢复推迟到稍后的时间点，以加快重启速度并适应某些脱机设备。面向页面的恢复（page-oriented recovery）意味着，即使由于进程故障或介质问题导致数据库中只有一个页面损坏，也应当能够单独恢复该页面。为了高效地做到这一点，我们需要单独记录每个页面的变更，即使被更新的对象跨越多个页面且该更新影响多个页面。这一点与在回滚期间为所执行更新编写 `CLR` 相结合，将使介质恢复变得非常简单（见第 8 节）。这还将允许对不同对象独立地、以不同频率进行镜像拷贝。

*逻辑撤销（Logical undo）。* 这涉及在撤销期间能够影响与正向处理期间所修改页面不同的另一个页面的能力，正如前文在某个事务对包含另一事务未提交数据的索引页进行分裂的语境中所需要的那样。能够执行 `logical undo` 允许支持更高程度的并发，尤其是在搜索结构中 [57, 59, 62]。如果回滚处理期间不记录日志，同时我们又希望兼顾恢复独立性和面向页面的恢复，那么 `logical undo` 将非常难以支持。System R 和 SQL/DS 支持 `logical undo`，但这是以牺牲恢复独立性为代价的。

*并行性与快速恢复（Parallelism and fast recovery）。* 随着多处理器变得非常普遍且更高的数据可用性变得日益重要，恢复方法必须能够在重启恢复和介质恢复的不同阶段充分利用并行性。同样重要的是，恢复方法必须能够非常快速地完成恢复，事实上这在要采用热备份（hot-standby）方法时尤为关键（例如 IBM 的 IMS/VS XRF [43] 和 Tandem 的 NonStop [4, 37]）。这意味着 redo 处理，以及尽可能多的 undo 处理，应当是面向页面的（对比 System R 和 SQL/DS 中对索引和空间管理始终采用逻辑 redo 和逻辑 undo）。它还应当能够让备份系统在被中断事务的 undo 处理完成之前就开始处理新事务。这是必要的，因为如果存在长更新事务，undo 处理可能会花费很长时间。

*最小开销（Minimal overhead）。* 我们的目标是在正常处理和重启恢复处理期间都获得良好的性能。恢复方法为实现上述目标而在易失性和非易失性存储中施加的开销（日志数据量、存储消耗等）应当最小。可以将这一点与影子页技术所引起的空间开销进行对比。这一目标还意味着我们应当尽量减少在重启期间被修改（变脏）的页面数量。其想法是减少必须写回非易失性存储的页面数，同时也减少 CPU 开销。这排除了那些在重启恢复期间先撤销某些在故障前已经到达非易失性存储的已提交变更、然后再将其重做的方法（见例如 [16, 21, 72, 78, 88]）。这也排除了那些不必要地撤销其实并未出现在非易失性存储页面中的更新的方法（见例如 [41, 71, 88]）。该方法不应导致正在回滚的事务发生死锁。此外，编写 `CLR` 不应因为嵌套回滚或回滚期间的重复系统故障而撤销 `CLR`，从而导致必须编写无界数量的日志记录。另外，应当能够在不静默系统中的重要活动的情况下执行检查点（checkpoints）和镜像拷贝。这些操作对其他活动的影响应当最小。相比之下，System R 中的检查点和镜像拷贝会对系统的其余部分造成严重干扰 [31]。

正如读者现在可能已经意识到的那样，其中一些目标是相互矛盾的。基于我们对不同开发者现有系统的了解、在 IBM 现有事务系统方面的经验以及与客户的接触，我们做出了必要的权衡。我们热切希望从涉及许多原型和产品的过去成功与失败中汲取经验。

## 3. ARIES 概述（OVERVIEW OF ARIES）

本节旨在简要概述新的恢复方法 `ARIES`，它在相当程度上满足了我们在第 2 节中提出的目标。诸如延迟恢复与选择性恢复、重启恢复期间的并行性等问题将在本文后面的章节中讨论。

`ARIES` 保证事务在面对进程故障、事务故障、系统故障和介质故障时的原子性和持久性。为此，`ARIES` 使用日志来跟踪对数据库所做的更改，并采用预写日志（write-ahead logging，`WAL`）。除了按受影响的每个页面为单位记录事务正向处理期间的更新活动之外，`ARIES` 还会记录日志（通常使用补偿日志记录 `CLR`）来描述在正常处理和重启处理期间，事务的部分回滚或完全回滚所执行的更新。图 3 展示了一个部分回滚的示例：一个事务在执行三次更新后，回滚其中两次，然后再继续向前执行。由于撤销了这两次更新，因此写入了两条 `CLR`。在 `ARIES` 中，`CLR` 具有仅重做（redo-only）日志记录的特性。通过将 `CLR` 适当地链接到正向处理期间编写的日志记录，可以确保回滚期间的日志记录量有界，即使在重启期间面对重复故障或嵌套回滚也是如此。这可以与 IMS 中的情况（IMS 可能会多次撤销同一条非 `CLR` 日志记录）以及 AS/400、DB2 和 NonStop SQL 中的情况（它们除了可能多次撤销同一条非 `CLR` 日志记录之外，还可能一次或多次撤销 `CLR`，见图 4）进行对比。这些问题在现实客户场景中曾引发过严重问题。

![Fig. 3. Partial rollback example](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig03_partial_rollback.png)

*图 3. 部分回滚示例。（图中说明：在执行 3 个操作后，事务通过撤销操作 3 和 2 并写入补偿日志记录 3' 和 2' 来执行部分回滚，然后再继续向前执行并执行操作 4 和 5。）*

在 `ARIES` 中，如图 5 所示，当撤销一条日志记录导致需要写入一条 `CLR` 时，该 `CLR`（除了包含用于 redo 目的的补偿操作描述外）还包含一个 `UndoNxtLSN` 指针，该指针指向刚刚被撤销的那条日志记录的**前驱（predecessor）**。前驱信息随时可得，因为包括 `CLR` 在内的每条日志记录都包含 `PrevLSN` 指针，该指针指向同一事务编写的最近一条先前的日志记录。`UndoNxtLSN` 指针使我们能够精确地确定该事务中有多少内容尚未被撤销。在图 5 中，日志记录 `3'` 是日志记录 `3` 的 `CLR`，它指向日志记录 `2`，即日志记录 `3` 的前驱。因此，在回滚期间，最近写入的 `CLR` 的 `UndoNxtLSN` 字段持续跟踪回滚的进度。如果在完成回滚的过程中系统故障打断了回滚，或者要执行嵌套回滚，它能告诉系统从何处继续该事务的回滚。它使系统能够跳过那些已经被撤销的日志记录。由于 `CLR` 用于描述在撤销原始操作期间**实际执行**的操作，因此撤销操作不必在所影响的页面方面是原始操作的精确逆操作。也就是说，这使得能够支持极高并发度的 `logical undo` 成为可能。例如，一个事务在 B+-树第 10 页插入的一个键，在该键的插入尚未提交前，可能会被另一个事务移动到第 20 页。随后，如果第一个事务要回滚，那么将通过重新遍历该树找到第 20 页上的键，并将其从第 20 页删除。系统将写入一条 `CLR` 来描述第 20 页上的键删除操作。这允许采用非常高效的面向页面的重做（page-oriented redo）。[59, 62] 描述了利用这一 `logical undo` 特性的 ARIES/LHS 和 ARIES/IM。

![Fig. 4. Problem of compensating compensations or duplicate compensations, or both](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig04_compensating_problem.png)

*图 4. 对补偿进行补偿或重复补偿（或两者兼有）的问题。（图中说明：`I'` 是 `I` 的 `CLR`，`I''` 是 `I'` 的 `CLR`。）*

![Fig. 5. ARIES' technique for avoiding compensating compensations and duplicate compensations](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig05_aries_clr.png)

*图 5. `ARIES` 避免对补偿进行补偿和重复补偿的技术。（图中说明：`I'` 是 `I` 的补偿日志记录；`I'` 指向 `I` 的前驱（如果有的话）。）*

`ARIES` 在每个页面上使用单个 `LSN` 来跟踪页面的状态。每当页面被更新并写入日志记录时，该日志记录的 `LSN` 就被放入被更新页面的 `page_LSN` 字段中。用 `LSN` 标记页面使 `ARIES` 能够出于重启恢复和介质恢复的目的，精确地跟踪页面相对于与其相关的已记录日志更新的状态。它使 `ARIES` 能够支持新的锁模式，使用这些锁模式时，在一个事务对记录的某字段所做的更新尚未提交之前，可以允许另一个事务对特定操作修改同一数据。

在正常处理期间，`ARIES` 定期执行检查点（checkpoints）。检查点日志记录用于标识当时活跃的事务、它们的状态以及它们最近写入的日志记录的 `LSN`，同时也标识位于缓冲池（buffer pool）中的已修改数据（脏数据）。后一项信息用于确定重启恢复的 `redo pass` 应当从日志的何处开始其处理。

在重启恢复期间（见图 6），`ARIES` 首先从最后一个检查点的第一条记录开始扫描日志，直到日志末尾。在这个 `analysis pass` 期间，关于检查点时正在进行中的脏页和事务的信息会被更新到日志末尾的状态。`analysis pass` 使用脏页信息来确定紧随其后的 `redo pass` 扫描日志的起点（`RedoLSN`）。`analysis pass` 还确定了在 `undo pass` 中需要回滚的事务列表。对于每个正在进行的事务，其最近写入的日志记录的 `LSN` 也会被确定下来。然后，在 `redo pass` 期间，针对那些已经记录在稳定存储上的日志中、但其效果在系统故障前尚未反映到数据库页面上的更新，`ARIES` 会**重演历史（repeats history）**。这一过程是针对**所有**事务的更新来执行的，包括那些在系统故障时尚未提交、也尚未进入两阶段提交（two-phase commit）不确定状态（in-doubt state）的事务的更新（即，所谓的 `loser` 事务中缺失的更新也会被重做）。这实质上将数据库的状态重新建立到了系统故障发生时的状态。如果受影响页面的 `page_LSN` 小于某条日志记录的 `LSN`，则重做该日志记录的更新。重做更新时不记录日志。`redo pass` 还会获取所需的锁，以保护那些在重启恢复结束时仍将处于不确定（prepared，in-doubt）状态的分布式事务的未提交更新 [63, 64]。

![Fig. 6. Restart processing in different methods](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig06_restart_comparison.png)

*图 6. 不同方法中的重启处理。*

下一个日志扫描阶段是 `undo pass`，在此期间，所有 `loser` 事务的更新将在单次反向扫描日志的过程中按时间逆序回滚。这是通过持续取每个尚未完全撤销的 `loser` 事务下一个待处理日志记录的 `LSN` 的最大值来实现的，直到没有事务需要撤销为止。与 `redo pass` 不同，在 `undo pass`（以及正常 undo）期间执行撤销并不是一个条件操作。也就是说，`ARIES` 不会将受影响页面的 `page_LSN` 与日志记录的 `LSN` 进行比较来决定是否撤销该更新。在 `undo pass` 期间遇到某事务的一条非 `CLR` 日志记录时，如果它是 undo-redo 或 undo-only 记录，则撤销其更新。在任何情况下，该事务下一条要处理的记录是通过查看该非 `CLR` 的 `PrevLSN` 来确定的。由于 `CLR` 从不被撤销（即不对 `CLR` 进行补偿——见图 5），因此当在 undo 期间遇到一条 `CLR` 时，它仅用于通过查看该 `CLR` 的 `UndoNxtLSN` 字段来确定下一条要处理的日志记录。

对于那些在系统故障发生时已经在回滚的事务，`ARIES` 将只回滚那些尚未被撤销的操作。这是可能的，因为对于这些事务而言历史也被重演了，而且因为每个事务写入的最后一条 `CLR`（直接或间接地）指向下一个需要撤销的非 `CLR` 记录。最终结果是，如果只涉及面向页面的 undo 或者 `logical undo` 仅生成 `CLR`，那么对于已回滚的事务，写入的 `CLR` 数量将恰好等于这些事务在正向处理期间写入的（可撤销的）日志记录数量。即使在重启期间发生重复故障，或者存在嵌套回滚，情况也是如此。

## 4. 数据结构（DATA STRUCTURES）

本节描述 `ARIES` 使用的主要数据结构。

### 4.1 日志记录（Log Records）

下面描述可能存在于不同类型的日志记录中的重要字段。

*`LSN`.* 该日志记录的第一个字节在不断增长的日志地址空间中的地址。这是一个单调递增的值。此处将其显示为一个字段只是为了更容易描述 `ARIES`。实际上 `LSN` 不必存储在日志记录中。

*`Type`.* 指示这是一条补偿记录（`'compensation'`）、常规更新记录（`'update'`）、提交协议相关记录（例如 `'prepare'`），还是非事务相关记录（例如 `'OSfile_return'`）。

*`TransID`.* 写入该日志记录的事务的标识符（如果有的话）。

*`PrevLSN`.* 同一事务写入的前一条日志记录的 `LSN`。在非事务相关记录和事务的第一条日志记录中，该字段的值为零，从而避免了对显式开始事务（begin transaction）日志记录的需求。

*`PageID`.* 仅存在于 `'update'` 或 `'compensation'` 类型的记录中。该记录的更新所应用的页面的标识符。该 `PageID` 通常由两部分组成：objectID（例如 tablespaceID）以及该对象内的页号。`ARIES` 可以处理包含多个页面更新的日志记录。为了便于阐述，我们假设只涉及一个页面。

*`UndoNxtLSN`.* 仅存在于 `CLR` 中。它是该事务在回滚期间下一个要处理的日志记录的 `LSN`。也就是说，`UndoNxtLSN` 是当前日志记录正在补偿的那条日志记录的 `PrevLSN` 值。如果不再有需要撤销的日志记录，则该字段包含零。

*`Data`.* 这是描述所执行更新的 redo 和/或 undo 数据。`CLR` 仅包含 redo 信息，因为它们从不被撤销。更新可以以逻辑方式记录日志。页面上的某些字段（例如空闲空间量）的变化不需要记录日志，因为它们可以很容易地推导出来。不需要记录整个对象的 undo 信息和 redo 信息；仅记录发生变化的字段本身就足够了。对于增量或减量类型的操作，不需要该字段的前像和后像。有关操作类型的信息以及减量或增量数值就足够了。此处还可使用该信息来确定执行该日志记录的 redo 和/或 undo 所需的适当操作例程。

### 4.2 页面结构（Page Structure）

数据库中每个页面的字段之一是 `page_LSN` 字段。它包含描述对该页面的最新更新的日志记录的 `LSN`。该记录可以是常规更新记录，也可以是 `CLR`。`ARIES` 期望缓冲区管理器强制执行 `WAL` 协议。除此之外，`ARIES` 不对缓冲区页面替换策略施加任何限制。可以使用 `steal` 缓冲区管理策略。在非易失性存储上执行原地更新（in-place updating）。更新会立即并直接地应用于包含该对象的缓冲池版本页面。也就是说，不执行如 INGRES [86] 中的延迟更新（deferred updating）。如果认为有此需要，也可以实现延迟更新以及随之而来的延迟日志记录。`ARIES` 足够灵活，不排除实现这些策略。

### 4.3 事务表（Transaction Table）

重启恢复期间使用一个名为事务表（`transaction table`）的表来跟踪活跃事务的状态。该表在 `analysis pass` 期间从最新检查点的记录中初始化，并在分析该检查点开始之后写入的日志记录期间进行修改。在 `undo pass` 期间，该表的条目也会被修改。如果在重启恢复期间执行了检查点，那么该表的内容将被包含在检查点记录中。在正常处理期间，事务管理器也会使用同一张表。事务表中重要字段的说明如下：

*`TransID`.* 事务 ID。

*`State`.* 事务的提交状态：已准备（prepared，`'P'`——也称为不确定状态 in-doubt）或未准备（unprepared，`'U'`）。

*`LastLSN`.* 该事务写入的最新日志记录的 `LSN`。

*`UndoNxtLSN`.* 回滚期间下一个要处理的记录的 `LSN`。如果该事务写入或看到的最新日志记录是一条可撤销的非 `CLR` 日志记录，则该字段的值将被设为 `LastLSN`。如果该最新日志记录是一条 `CLR`，则该字段的值被设为该 `CLR` 中的 `UndoNxtLSN` 值。

### 4.4 脏页表（Dirty_Pages Table）

在正常处理期间，使用一个名为脏页表（`dirty_pages table`）的表来表示有关脏缓冲页的信息。该表也在重启恢复期间使用。该表的实际实现可以通过哈希（hashing）或通过 [96] 的延迟写队列（deferred-writes queue）机制来完成。表中的每个条目由两个字段组成：`PageID` 和 `RecLSN`（恢复 `LSN`，recovery LSN）。在正常处理期间，当一个非脏页出于修改意图在缓冲区中被固定（fixed）时，缓冲区管理器会在缓冲池（BP）的 `dirty_pages table` 中将当前的日志末尾 `LSN`（即下一条将要写入的日志记录的 `LSN`）记录为 `RecLSN`。`RecLSN` 的值指示从日志中的哪一点开始可能存在尚未写入非易失性存储版本页面的更新。每当页面被写回非易失性存储时，BP `dirty_pages table` 中对应的条目会被删除。该表的内容被包含在正常处理期间写入的检查点记录中。重启（restart）`dirty_pages table` 从最新检查点的记录中初始化，并在 `analysis pass` 期间分析其他记录时进行修改。该表中最小的 `RecLSN` 值给出了重启恢复期间 `redo pass` 的起点。

## 5. 正常处理（NORMAL PROCESSING）

本节讨论作为正常事务处理一部分而执行的各项操作。第 6 节将讨论作为系统故障恢复一部分而执行的各项操作。

### 5.1 更新（Updates）

在正常处理期间，事务可能处于正向处理（forward processing）、部分回滚（partial rollback）或完全回滚（total rollback）状态。回滚可能由系统或应用程序发起，其原因可能是死锁、错误条件、完整性约束违背、意外的数据库状态等。

如果锁的粒度是记录，那么当要对某页中的一条记录执行更新时，在该记录被加锁后，该页会被固定（fix）在缓冲池（buffer）中并以 `X` 模式加 latch（`X latch`）；接着执行更新；向日志追加一条日志记录；将该日志记录的 `LSN` 写入该页的 `page_LSN` 字段以及事务表（transaction table）中；最后解除该页的 latch 并取消固定（unfix）。在调用日志记录器（logger）期间，页面 `latch` 必须一直保持。这样做是为了确保针对某一页的更新日志记录顺序与这些更新在该页上实际执行的顺序完全一致。如果部分重做（redo）信息将以物理方式记录（例如页面中的空闲空间量），且必须保证“重演历史”（repetition of history）以使物理重做正确工作，那么这一点就至关重要。在读取和更新操作期间必须持有页面 `latch`，以确保页面内容的物理一致性。这是必要的，因为记录的插入者和更新者可能会在页面内移动记录以执行垃圾回收（garbage collection）。当此类垃圾回收正在进行时，不应允许任何其他事务查看该页，否则可能会引起混乱。页面的读取者以 `S` 模式加 latch（`S latch`），而修改者以 `X` 模式加 latch（`X latch`）。

在执行任何必要的索引操作时，不会持有数据页的 `latch`。最多同时只持有两个页面 `latch`（另见 [57, 62]）。这意味着两个正在修改不同数据的事务 T1 和 T2，可能会以一种顺序 `(T1, T2)` 修改某个特定的数据页，而以另一种顺序 `(T2, T1)` 修改某个特定的索引页。[^4] 这种场景在 System R 和 SQL/DS 中是不可能出现的，因为在那些系统中，提供物理一致性使用的是 `lock` 而不是 `latch`。通常，所有的（物理）页面锁只有在 RSS（数据管理器）调用结束时才会释放。一次 RSS 调用会处理对数据及所有相关索引的修改，这可能涉及等待多次 I/O 和多个锁。这意味着涉及单独的（物理）页面锁，或者（物理）页面锁与（逻辑）记录/键锁之间的死锁是可能发生的。这一直是 System R 和 SQL/DS 中的一个主要问题。

图 7 描述了在两个事务提交之后发生系统故障时的情形。虚线表示非易失性存储上的页 `P1` 和 `P2` 的状态相对于已记录的这些页面的更新有多新。在重启恢复期间，必须认识到：为 `P1` 写入的最新日志记录（由后来已提交的事务写入）需要被重做（redo）；而对于 `P2` 则无需重做任何内容。这种情况指出两项需求：一是需要用 `LSN` 将非易失性存储上的页面状态与日志中的特定位置关联起来；二是需要通过在 checkpoint 记录中记录某些信息，来获知重启重做扫描（restart redo pass）应从何处开始（见第 5.4 节）。在这个示例场景中，重启重做日志扫描至少应从代表 T2 对 `P1` 最新更新的那条日志记录开始，因为该更新需要被重做。

![Fig. 7. Database state at a failure](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig07_db_state_failure.png)

`ARIES` 并不假设单条日志记录总能容纳重做或撤销某项更新操作所需的全部信息。有时可能需要为此写入不止一条日志记录。例如，可以写入一条包含撤销（undo）信息的记录，再写入另一条包含重做（redo）信息的记录。在这种情况下：(1) 仅用于撤销的日志记录（undo-only log record）必须在仅用于重做的日志记录（redo-only log record）之前写入；以及 (2) 应该放入 `page_LSN` 字段的是那条 *redo-only 日志记录* 的 `LSN`。第一项条件是为了确保不会出现这样一种情况：在故障发生前，redo-only 记录已写入稳定存储，而 undo-only 记录尚未写入，导致重启恢复期间执行了该 redo-only 日志记录的重做（由于重演历史的特性），随后才发现根本没有 undo-only 记录来撤销该操作的效果。在保证 undo-only 记录先于 redo-only 记录写入的前提下，第二项条件确保了不会出现这样一种情况：尽管非易失性存储上的页面已经包含了该 redo-only 记录的更新，但在重启恢复期间仍不必要地重做同一更新（因为页面中存的是 undo-only 记录的 `LSN` 而不是 redo-only 记录的 `LSN`）。如果采用的是操作日志（operation logging），这种不必要的重做可能会引发完整性问题。

在正向处理期间，可能会写入一些无法撤销或不应该撤销的日志记录（例如 prepare 记录、空闲空间清单更新记录等）。这些记录被标识为 *redo-only 日志记录*（redo-only log records）。关于空闲空间清单更新此类情况的讨论，请参见第 10.3 节。

有时，在检查（数据）页之前，可能并不知道要修改或读取的（数据）记录的标识。例如，在插入操作期间，直到检查页面以找到空槽位（empty slot）时，才能确定记录 ID。在这种情况下，记录锁必须在页面加 `latch` 之后才能获取。为了避免在持有 `latch` 的同时等待锁（这可能导致无法检测到的死锁），系统会 *有条件地*（conditionally）请求该锁；如果未获授予，则释放 `latch` 并 *无条件地*（unconditionally）请求该锁。一旦无条件请求的锁获得授予，就重新为页面加 `latch`，并重新检查之前验证过的任何条件。这种重新检查是必需的，因为在页面解除 `latch` 之后，条件可能已经发生了变化。可以在解除 `latch` 时记住当时的 `page_LSN` 值，以便在重新加 `latch` 时快速检测是否可能发生过任何更改。如果发现执行更新的条件仍然满足，则按前述方式执行更新；否则，采取纠正措施。如果有条件请求的锁被立即授予，则可以直接按前述方式继续更新。

如果锁的粒度是页面或比页面更粗的粒度，那么就没有必要对页面加 `latch`，因为页面上的锁足以隔离正在执行的事务。除此区别之外，所执行的操作与记录锁的情况相同。但是，如果系统需要支持未加锁读取（unlocked read）或 *脏读*（dirty read），那么即使采用页面锁，也应使正在更新页面的事务持有该页面的 `X latch`，以便不获取锁的读取者在读取页面时只要持有 `S latch`，就能保证获得物理一致性。为了对正常事务处理造成尽可能小的干扰，映像副本（image copy）实用程序也可能会执行未加锁读取。

`ARIES` 的适用性并不局限于仅使用锁作为并发控制机制的系统。即使其他类似于锁的并发控制方案（例如 [2] 中的方案）也可以与 `ARIES` 一起使用。

### 5.2 完全回滚与部分回滚（Total or Partial Rollbacks）

为了在限制事务回滚范围方面提供灵活性，`ARIES` 支持 *savepoint*（保存点）的概念 [1, 31]。在事务执行期间的任意时刻，都可以建立一个 `savepoint`。在某一时刻可以存在任意数量的未失效（outstanding）savepoint。通常，在像 DB2 这样的系统中，在每条可能执行数据更新的 SQL 数据操纵命令之前都会建立一个 `savepoint`。这是支持 SQL 语句级原子性所必需的。在执行一段时间后，事务或系统可以请求撤销自某个仍未失效的 `savepoint` 建立以来所执行的所有更新。在完成这样的 `partial rollback` 之后，事务可以继续执行并重新向前推进（见图 3）。如果已经回滚到某个 `savepoint` 或其之前的某个 `savepoint`，则该特定 `savepoint` 将不再处于未失效状态。当建立 `savepoint` 时，事务已写入的最新日志记录的 `LSN`（称为 `SaveLSN`）会被记在虚拟存储中。如果是在事务刚开始时（即尚未写入任何日志记录时）建立 `savepoint`，则 `SaveLSN` 被设为零。当事务希望回滚到某个 `savepoint` 时，它会提供所记住的 `SaveLSN`。如果 `savepoint` 概念要暴露给用户层，我们预期系统不会将 `SaveLSN` 直接暴露给用户，而是使用某些符号值或序号，并在内部完成到 `LSN` 的映射，就像在 IMS [42] 和 INGRES [18] 中所做的那样。

图 8 描述了用于回滚到 `savepoint` 的例程 `ROLLBACK`。该例程的输入是 `SaveLSN` 和 `TransID`。在回滚期间不会获取任何锁（`lock`），尽管在页面上执行撤销活动期间会获取 `latch`。由于我们始终确保 `latch` 不会卷入死锁，因此正在回滚的事务不可能像在 System R 和 R* [31, 64] 以及 [100] 中的算法那样陷入死锁。在回滚期间，日志记录按时间倒序被撤销，并且对于每一条被撤销的日志记录，都会写入一条 `CLR`。为便于阐述，假设有关撤销操作的全部信息都能容纳在单条 `CLR` 中。`ARIES` 很容易扩展到需要写入多条 `CLR` 的情况。如 [59, 62] 中所述，当执行逻辑撤销时，有时可能会写入一些非 `CLR` 的记录。如前所述，当写入一条 `CLR` 时，其 `UndoNxtLSN` 字段会被设为触发写入该 `CLR` 的那条日志记录的 `PrevLSN` 值。由于 `CLR` 永远不会被撤销，它们不需要包含撤销信息（例如前映像，before-images）。在回滚期间，redo-only 日志记录会被忽略。当遇到非 `CLR` 记录时，在处理完它之后，通过查看其 `PrevLSN` 字段来确定下一条要处理的记录。当在回滚期间遇到 `CLR` 时，则通过查看该记录的 `UndoNxtLSN` 字段来确定下一条要处理的日志记录。因此，`UndoNxtLSN` 指针帮助我们跳过那些已经被撤销的日志记录。这意味着，如果发生嵌套回滚（nested rollback），那么由于 `CLR` 中存在 `UndoNxtLSN`，在第二次回滚期间，第一次回滚中已经撤销过的任何日志记录都不会被再次处理。尽管图 4、5 和 13 描述的是各种恢复方法中 `partial rollback` 与重启撤销（restart undo）相结合的场景，但很容易看出 `ARIES` 是如何高效处理嵌套回滚的。

能够通过 `CLR` 来描述撤销期间执行的操作，使我们获得了一种灵活性：不必强求撤销操作是原始操作的精确逆操作。特别是，撤销操作可以影响原本未参与原始操作的页面。此类逻辑撤销（logical undo）情况在例如索引管理 [62] 和空间管理（见第 10.3 节）中是可能出现的。

`ARIES` 对撤销期间日志记录量存在上界的保证，使我们能够安全地应对小型计算机系统中使用循环联机日志（circular online log）且日志空间十分宝贵的情况。由于已知该上界，我们可以预留足够的日志空间，以便在紧急情况（例如日志空间不足）下能够回滚当前所有正在运行的事务。OS/2 Extended Edition Database Manager 中的 `ARIES` 实现就利用了这一特性。

```text
ROLLBACK(SaveLSN,TransID);
  UndoNxt := Trans_Table[TransID].UndoNxtLSN;             /* addr of 1st record to undo      */
  WHILE SaveLSN < UndoNxt DO;                         /* loop thru all relevant records      */
    LogRec := Log_Read(UndoNxt);                      /* read record to be processed         */
    SELECT (LogRec.Type)
      WHEN('update') DO;
        IF LogRec is undoable THEN DO;
          Page := fix&latch(LogRec.PageID,'X');
          Undo_Update(Page,LogRec);
          Log_Write('compensation',LogRec.TransID,Trans_Table[TransID].LastLSN,  /* write CLR */
                    LogRec.PageID,LogRec.PrevLSN,...,LgLSN,Data);
          Page.LSN := LgLSN;
          Trans_Table[TransID].LastLSN := LgLSN;
          unfix&unlatch(Page);
        END;
        UndoNxt := LogRec.PrevLSN;
      END; /* WHEN('update') */
      WHEN('compensation') UndoNxt := LogRec.UndoNxtLSN;  /* a CLR - nothing to undo */
      OTHERWISE UndoNxt := LogRec.PrevLSN                 /* skip record and go to previous one */
    END; /* SELECT */
    Trans_Table[TransID].UndoNxtLSN := UndoNxt;
  END; /* WHILE */
  RETURN;
```

*Fig. 8. Pseudocode for rollback.*

当事务回滚时，在作为回滚目标的 `savepoint` 建立之后获取的锁，可以在 `partial rollback` 或 `total rollback` 完成后释放。事实上，像 DB2 这样的系统在 `partial rollback` 之后不会也不能释放任何锁，因为在释放此类锁之后，后续的回滚可能会导致同样的更新被再次撤销，从而引发数据不一致。System R 确实在 `partial rollback` 完成后释放锁。而在 `ARIES` 中，由于从不撤销 `CLR`，也从不将某条特定的非 `CLR` 记录撤销不止一次（因为 `CLR` 通过 `UndoNxtLSN` 字段链接起来），因此在（部分）回滚期间，当事务对某一特定对象的最早一次更新被撤销并为其写入 `CLR` 时，系统就可以释放该对象上的锁。这使得系统可以考虑使用 `partial rollback` 来解决死锁，而不必总是诉诸 `total rollback`。

### 5.3 事务终止（Transaction Termination）

假设采用某种形式的两阶段提交协议（例如 Presumed Abort 或 Presumed Commit，见 [63, 64]）来终止事务，并且作为该协议的一部分 *同步*（synchronously）写入日志的 *prepare* 记录包含该事务持有的更新类型锁（`IX`、`X`、`SIX` 等）列表。记录这些锁是为了确保：如果事务进入存疑（in-doubt）状态后发生系统故障，那么在重启恢复期间可以重新获取这些锁，以保护该存疑事务的未提交更新。[^5] 当 *prepare* 记录写入后，如果在分布式事务的其他部分（在同一站点或不同站点）进入 prepare 状态的过程中不再需要获取新锁，就可以释放读取锁（例如 `S` 和 `IS`）。为了处理诸如删除对象之类可能导致文件被擦除的操作，同时也为了避免记录此类文件的完整内容，我们将诸如擦除文件之类的操作推迟到确定事务最终一定会提交时才执行 [19]。我们需要在 *prepare* 记录中记录这些 *待决操作*（pending actions）。

一旦事务进入存疑状态，它通过写入一条 *end* 记录并释放其锁来完成提交。一旦写入了 *end* 记录，如果存在任何待决操作，就必须执行它们。对于每个涉及擦除文件或将文件归还给操作系统的待决操作，我们写入一条 `OSfile_return` redo-only 日志记录。为便于阐述，我们假设该日志记录不与任何特定事务关联，并且该操作不会在 `checkpoint` 进行期间发生。

处于存疑状态的事务通过以下方式回滚：写入一条 *rollback* 记录，将事务回滚至其起始处，丢弃待决操作列表，释放其锁，然后写入 *end* 记录。*rollback* 记录和 *end* 记录是否需要 *同步* 写入稳定存储，将取决于所使用的两阶段提交协议的类型。此外，如果事务不是分布式事务或者是只读事务，则可以避免写入 *prepare* 记录。

### 5.4 检查点（Checkpoints）

为了减少重启恢复期间需要执行的工作量，系统会周期性地执行 `checkpoint`。这些工作可能涉及需要检查的日志范围、必须从非易失性存储读取的数据页数量等。`checkpoint` 可以异步进行（即在包括更新在内的事务处理仍在进行的同时执行）。这种 *fuzzy checkpoint*（模糊检查点）通过写入一条 `begin_chkpt` 记录来启动。然后构建 `end_chkpt` 记录，其中包含：正常事务表（normal transaction table）的内容、`BP`（缓冲池）`dirty_pages` 表的内容，以及当前“打开”的对象（如表空间、索引空间等，即 `BP dirty_pages` 表中存在条目的对象）的任何文件映射信息。仅为阐述简便起见，我们假设所有这些信息都可以容纳在单条 `end_chkpt` 记录中。如果需要多条记录来记录这些信息，也很容易处理。一旦 `end_chkpt` 记录构建完成，就将其写入日志。一旦该记录到达稳定存储，就将 `begin_chkpt` 记录的 `LSN` 存储在稳定存储上一个众所周知的位置，即 *master record* 中。如果在 `begin_chkpt` 记录迁移到稳定存储之后、但在 `end_chkpt` 记录迁移到稳定存储之前发生故障，那么该检查点将被视为 *不完整检查点*（incomplete checkpoint）。在 `begin_chkpt` 和 `end_chkpt` 日志记录之间，事务可能已经写入了其他日志记录。如果由于与提交协调者长时间失去联系，一个或多个事务可能会长时间保持在存疑状态，那么最好在 `end_chkpt` 记录中包含这些事务持有的更新类型锁（例如 `X`、`IX` 和 `SIX`）的信息。这样，如果发生故障，在重启恢复期间就可以重新获取这些锁，而无需访问这些事务的 *prepare* 记录。

由于在收集所需信息期间可能需要获取 `latch` 才能正确读取 `dirty_pages` 表，因此最好每次只收集一小部分信息，以减少对表的争用。例如，如果 `dirty_pages` 表有 1000 行，则可以在每次获取 `latch` 时检查 100 个条目。如果在 `checkpoint` 结束之前已经检查过的条目发生了变化，恢复算法仍然保持正确（见图 10）。这是因为在计算重启重做起点（restart redo point）时，除了考虑 `end_chkpt` 记录中所包含脏页的 `RecLSN` 最小值之外，`ARIES` 还会考虑自 `checkpoint` 开始以来事务写入的日志记录。这一点非常重要，因为自 checkpoint 启动以来执行的部分更新的效果，可能并未反映在作为 checkpoint 一部分记录的脏页列表（dirty page list）中。

ARIES 不要求在 checkpoint 期间将任何脏页强制刷写到非易失性存储。其假设是：缓冲管理器（buffer manager）会持续地在后台使用系统进程将脏页写出。缓冲管理器可以对写操作进行批处理，在一次 I/O 操作中写入多个页面。[96] 详细介绍了 DB2 如何以这种方式管理其缓冲池。即使存在一些频繁被修改的热点页（hot-spot pages），缓冲管理器也必须确保这些页面被足够频繁地写入非易失性存储，以减少系统故障发生时的重启重做（restart redo）工作量。为了避免在 I/O 操作期间阻止对这些热点页的更新，缓冲管理器可以为每个此类页面创建副本，并从副本执行 I/O。这最大限度地减少了写入时的数据不可用时间。

---

[^4]: 如果支持以高并发锁模式执行诸如自增/自减（increment/decrement）之类的操作，并且允许在支持此类操作的字段上定义索引，情况会变得非常复杂。我们目前正在研究这些情况。

[^5]: 另一种可能是并不记录这些锁，而是在重启恢复期间通过检查该存疑事务写入的所有日志记录来重新生成锁名——有关此方法的更多影响，请参见第 6.1 节和第 6.4 节，以及第 18 条（第 12 节）。

## 6. 重启处理（RESTART PROCESSING）

当事务系统在故障后重启时，需要执行恢复操作，以将数据带入一致状态并确保事务的原子性与持久性。图 9 描述了在故障系统开始重启时被调用的 `RESTART` 例程。该例程的输入是主记录（master record）的 `LSN`，该主记录包含指向站点故障或关机前最后一次完成的 `checkpoint` 的 `begin_chkpt` 记录的指针。该例程依次调用 `analysis pass`、`redo pass` 和 `undo pass` 对应的例程。缓冲池的 `dirty_pages` 表会被相应更新。在重启恢复结束时，会执行一次 `checkpoint`。

为了实现高可用性，重启处理的持续时间必须尽可能短。实现这一目标的方法之一是在 `redo pass` 和 `undo pass` 期间利用并行性。只有在打算采用并行性时，才需要在重启恢复期间修改页面之前对页面加闩锁（latch）。通过在恢复期间允许新事务处理来提高数据可用性的思路在 [60] 中进行了探讨。

### 6.1 分析阶段（Analysis Pass）

重启恢复期间对日志进行的第一次扫描是 `analysis pass`。图 10 描述了实现 `analysis pass` 动作的 `RESTART_ANALYSIS` 例程。该例程的输入是主记录的 `LSN`。其输出包括：事务表（transaction table），其中包含在系统故障或关机时处于 `in-doubt` 或未准备（unprepared）状态的事务列表；脏页表（`dirty_pages` table），其中包含在系统故障或关机时缓冲池中可能处于脏状态的页面列表；以及 `RedoLSN`，即 `redo pass` 必须开始处理日志的日志位置。该例程唯一可能写入的日志记录，是那些在系统故障前已经完全回滚但缺少 `end` 记录的事务的 `end` 记录。

```text
RESTART(Master_Addr);
Restart_Analysis(Master_Addr, Trans_Table, Dirty_Pages, RedoLSN);
Restart_Redo(RedoLSN, Trans_Table, Dirty_Pages);
buffer pool Dirty_Pages table := Dirty_Pages;
remove entries for non-buffer-resident pages from the buffer pool Dirty_Pages table;
Restart_Undo(Trans_Table);
reacquire locks for prepared transactions;
checkpoint();
RETURN;
```

**图 9：** 重启（restart）伪代码。

在此阶段中，如果遇到某条日志记录所涉及的页面标识尚未出现在 `dirty_pages` 表中，则在表中插入一条记录，并将当前日志记录的 `LSN` 作为该页面的 `RecLSN`。事务表会被修改以跟踪事务的状态变化，同时记录在最终确定需要回滚该事务时，最先需要撤销的那条最近日志记录的 `LSN`。如果遇到 `OSfile_return` 日志记录，则将 `dirty_pages` 表中属于该文件的所有页面移除，以确保在 `redo pass` 期间不会访问属于该文件该版本的任何页面。一旦导致文件被删除的原始操作提交，同一文件可能会在之后被重新创建并更新。在这种情况下，重新创建的文件中的某些页面会随后以大于文件被删除时的日志末尾 `LSN` 的 `RecLSN` 值重新出现在 `dirty_pages` 表中。`RedoLSN` 是 `analysis pass` 结束时 `dirty_pages` 表中最小的 `RecLSN`。如果 `dirty_pages` 表中没有页面，则可以跳过 `redo pass`。

实际上并不一定需要一个单独的 `analysis pass`；事实上，在 OS/2 Extended Edition Database Manager 的 `ARIES` 实现中就没有 `analysis pass`。这尤其是因为正如我们前面提到的（另见第 6.2 节），在 `redo pass` 中，`ARIES` 会无条件地重做所有缺失的更新。也就是说，与 System R、SQL/DS 和 DB2 不同，无论这些更新是由 loser 事务还是非 loser 事务记录的，它都会重做它们。因此，redo 不需要知道事务是 loser 还是非 loser 状态。严格来说，这一信息仅在 `undo pass` 中才需要。但对于像 DB2 这样的系统则不成立：在 DB2 中，对于 `in-doubt` 事务，其更新锁是在 `redo pass` 期间遇到这些事务的日志记录时，通过推断锁名来重新获取的。这种重新获取锁的技术迫使 `RedoLSN` 的计算必须考虑 `in-doubt` 事务的 `Begin_LSN`，而这又要求我们在 `redo pass` 开始之前就知道 `in-doubt` 事务的身份。

如果没有 `analysis pass`，事务表可以在 `redo pass` 期间根据 `checkpoint` 记录和遇到的日志记录来构建。`RedoLSN` 将不得不取为 `minimum(minimum(end_chkpt 记录中 dirty_pages 表的 RecLSN), LSN(begin_chkpt 记录))`。取消 `analysis pass` 还需要采用其他方法来避免处理对已归还给操作系统的文件的更新。另一个后果是，`redo pass` 期间使用的 `dirty_pages` 表不能用于过滤出现在 `begin_chkpt` 记录之后的更新日志记录。

```text
RESTART_ANALYSIS(Master_Addr, Trans_Table, Dirty_Pages, RedoLSN);
initialize the tables Trans_Table and Dirty_Pages to empty;
Master_Rec := Read_Disk(Master_Addr);
Open_Log_Scan(Master_Rec.ChkptLSN);         /* open log scan at Begin_Chkpt record */
LogRec := Next_Log();                          /* read in the Begin_Chkpt record */
LogRec := Next_Log();                   /* read log record following Begin_Chkpt */
WHILE NOT(End_of_Log) DO;
  IF trans related record & LogRec.TransID NOT in Trans_Table THEN /* not chkpt/OSfile_return */
    insert (LogRec.TransID,'U',LogRec.LSN,LogRec.PrevLSN) into Trans_Table; /* log record */
  SELECT(LogRec.Type)
    WHEN('update' | 'compensation') DO;
      Trans_Table[LogRec.TransID].LastLSN := LogRec.LSN;
      IF LogRec.Type = 'update' THEN
        IF LogRec is undoable THEN Trans_Table[LogRec.TransID].UndoNxtLSN := LogRec.LSN;
        ELSE Trans_Table[LogRec.TransID].UndoNxtLSN := LogRec.UndoNxtLSN;
                                   /* next record to undo is the one pointed to by this CLR */
      IF LogRec is redoable & LogRec.PageID NOT IN Dirty_Pages THEN
        insert (LogRec.PageID, LogRec.LSN) into Dirty_Pages;
    END; /* WHEN('update' | 'compensation') */
    WHEN('Begin_Chkpt') ; /* found an incomplete checkpoint's Begin_Chkpt record. ignore it */
    WHEN('End_Chkpt') DO;
      FOR each entry in LogRec.Tran_Table DO;
        IF TransID NOT IN Trans_Table THEN DO;
          insert entry(TransID,State,LastLSN,UndoNxtLSN) in Trans_Table;
        END;
      END; /* FOR */
      FOR each entry in LogRec.Dirty_PagLst DO;
        IF PageID NOT IN Dirty_Pages THEN insert entry(PageID,RecLSN) in Dirty_Pages;
        ELSE set RecLSN of Dirty_Pages entry to RecLSN in Dirty_PagLst;
      END; /* FOR */
    END; /* WHEN('End_Chkpt') */
    WHEN('prepare' | 'rollback') DO;
      IF LogRec.Type = 'prepare' THEN Trans_Table[LogRec.TransID].State := 'P';
      ELSE Trans_Table[LogRec.TransID].State := 'U';
      Trans_Table[LogRec.TransID].LastLSN := LogRec.LSN;
    END; /* WHEN('prepare' | 'rollback') */
    WHEN('end') delete Trans_Table entry for which TransID = LogRec.TransID;
    WHEN('OSfile_return') delete from Dirty_Pages all pages of returned file;
  END; /* SELECT */
  LogRec := Next_Log();
END; /* WHILE */
FOR EACH Trans_Table entry with (State = 'U') & (UndoNxtLSN = 0) DO; /* rolled back trans   */
  write end record and remove entry from Trans_Table;                /* with missing end record */
END; /* FOR */
RedoLSN := minimum(Dirty_Pages.RecLSN);             /* return start position for redo */
RETURN;
```

**图 10：** 重启分析（restart analysis）伪代码。

### 6.2 重做阶段（Redo Pass）

重启恢复期间对日志进行的第二次扫描是 `redo pass`。图 11 描述了实现 `redo pass` 动作的 `RESTART_REDO` 例程。该例程的输入是由 `restart_analysis` 例程提供的 `RedoLSN` 和 `dirty_pages` 表。该例程不写入任何日志记录。`redo pass` 从 `RedoLSN` 位置开始扫描日志记录。当遇到一条可重做（redoable）的日志记录时，会检查其引用的页面是否出现在 `dirty_pages` 表中。如果出现，并且该日志记录的 `LSN` 大于或等于表中该页面的 `RecLSN`，则怀疑该页面的状态可能使得该日志记录的更新需要重做。为了消除这一疑虑，会访问该页面。如果发现该页面的 `page_LSN` 小于该日志记录的 `LSN`，则重做该更新。因此，`RecLSN` 信息起到了限制必须检查的页面数量的作用。该例程重建了系统故障时刻的数据库状态。即使是 loser 事务执行的更新也会被重做。这种“重演历史”（repeating of history）背后的理由将在第 10.1 节中解释。事实证明，对 loser 事务日志记录的某些重做可能是不必要的。在 [69] 中，我们进一步探讨了限制重演历史以可能减少此阶段中被弄脏的页面数量的思路。

```text
RESTART_REDO(RedoLSN, Dirty_Pages);
Open_Log_Scan(RedoLSN);                  /* open log scan and position at restart pt */
LogRec := Next_Log();                    /* read log record at restart redo point */
WHILE NOT(End_of_Log) DO;                /* look at all records till end of log */
  IF LogRec.Type = ('update'|'compensation') & LogRec is redoable &
     LogRec.PageID IN Dirty_Pages & LogRec.LSN >= Dirty_Pages[LogRec.PageID].RecLSN
  THEN DO;               /* a redoable page update. updated page might not have made it to */
                         /* disk before sys failure. need to access page and check its LSN */
    Page := fix&latch(LogRec.PageID,'X');
    IF Page.LSN < LogRec.LSN THEN DO     /* update not on page. need to redo it */
      Redo_Update(Page,LogRec);                                   /* redo update */
      Page.LSN := LogRec.LSN;
    END;                                                         /* redid update */
    ELSE Dirty_Pages[LogRec.PageID].RecLSN := Page.LSN+1; /* update already on page */
         /* update dirty page list with correct info. this will happen if this */
         /* page was written to disk after the chkpt but before sys failure */
    unfix&unlatch(Page);
  END;                                                 /* LSN on page has to be checked */
  LogRec := Next_Log();                                /* read next log record */
END;                                                   /* reading till end of log */
RETURN;
```

**图 11：** 重启重做（restart redo）伪代码。

由于重做是面向页面的（page-oriented），在 `redo pass` 期间只有 `dirty_pages` 表中包含条目的页面才可能被修改。也只有 `dirty_pages` 表中列出的页面会在该阶段被读取和检查。并非所有被读取的页面都需要重做。这是因为在上一次 `checkpoint` 时处于脏状态或之后变脏的一些页面，可能在系统故障之前已经被写入了非易失性存储。出于减少日志量和节省部分 CPU 开销等原因，我们不期望系统专门写入日志记录来标识那些已被写入非易失性存储的脏页，尽管该选项是可用的，而且这类日志记录可以在 `analysis pass` 期间遇到时用于从 `dirty_pages` 表中剔除相应页面。即便总是在 I/O 完成后写入这类记录，一个狭窄的时间窗口内的系统故障仍可能阻止它们被写入。相应的页面在 `redo pass` 期间将不会被修改。

为简洁起见，此处不讨论这样一种情况：如果在写入事务的 `end` 记录之后、但在该事务的所有待执行动作（pending actions）执行完毕之前发生故障，那么其余待执行动作将在 `redo pass` 期间被重做。

为了利用并行性，`dirty_pages` 表中提供的信息使我们能够并行发起异步 I/O 来预先读取所有这些页面，以便在 `redo pass` 中遇到对应的日志记录之前，这些页面可能就已经在缓冲池中了。由于在 `redo pass` 期间执行的更新不会被记录到日志中，我们还可以实现更精巧的做法：例如按照单个页面或页面组构建需要潜在重应用的日志记录的内存队列（如 `dirty_pages` 表中的信息所指示的那样），并随着异步发起的 I/O 完成、页面进入缓冲池，使用多个进程来处理相应的日志记录队列。这要求每个队列只由一个进程处理。对**不同**页面的更新可能会以不同于日志中所示的顺序被应用。这不会违反任何正确性属性，因为对于给定的某个页面，其所有缺失的更新仍会按照与之前相同的顺序重新应用。这些并行性思路同样适用于通过远程备份支持灾难恢复的场景 [73]。

### 6.3 撤销阶段（Undo Pass）

重启恢复期间对日志进行的第三次扫描是 `undo pass`。图 12 描述了实现 `undo pass` 动作的 `RESTART_UNDO` 例程。该例程的输入是重启事务表（restart transaction table）。在此 `undo pass` 期间不会查阅 `dirty_pages` 表。此外，由于在启动 `undo pass` 之前已经重演了历史，也不会查阅页面上的 `LSN` 来决定是否应该执行撤销操作。请将这一点与第 10.1 节中描述的不重演历史而是执行选择性重做（selective redo）的系统（如 DB2）进行对比。

`restart_undo` 例程在单次日志反向扫描中，按逆时间顺序回滚所有 loser 事务。这是通过持续选取所有尚未完全撤销的 loser 事务中“下一条待处理日志记录”的最大 `LSN` 来实现的，直到不再有需要撤销的 loser 事务为止。每个待回滚事务下一条要处理的记录，由事务表中对应于该事务的条目决定。对所遇到日志记录的处理与第 5.2 节所述完全一致。在回滚事务的过程中，该例程会写入 `CLR`。缓冲管理器在 `undo pass` 期间将脏页写入非易失性存储时，遵循通常的 `WAL` 协议。

```text
RESTART_UNDO(Trans_Table);
WHILE EXISTS(Trans with State = 'U' in Trans_Table) DO;
  UndoLSN := maximum(UndoNxtLSN) from Trans_Table entries with State = 'U';
         /* pick up UndoNxtLSN of unprepared trans with maximum UndoNxtLSN */
  LogRec := Log_Read(UndoLSN);          /* read log record to be undone or a CLR */
  SELECT(LogRec.Type)
    WHEN('update') DO;
      IF LogRec is undoable THEN DO;  /* record needs undoing (not redo-only record) */
        Page := fix&latch(LogRec.PageID,'X');
        Undo_Update(Page,LogRec);
        Log_Write('compensation',LogRec.TransID,Trans_Table[LogRec.TransID].LastLSN,
            LogRec.PageID,LogRec.PrevLSN, ...,LgLSN,Data);          /* write CLR */
        Page.LSN := LgLSN;                           /* store LSN of CLR in page */
        Trans_Table[LogRec.TransID].LastLSN := LgLSN; /* store LSN of CLR in table */
        unfix&unlatch(Page);
      END;                                                  /* undoable record case */
      ELSE;                               /* record cannot be undone - ignore it */
      Trans_Table[LogRec.TransID].UndoNxtLSN := LogRec.PrevLSN; /* next record to process is */
                                 /* the one preceding this record in its backward chain */
      IF LogRec.PrevLSN = 0 THEN DO;             /* have undone completely - write end */
        Log_Write('end',LogRec.TransID,Trans_Table[LogRec.TransID].LastLSN,...);
        delete Trans_Table entry where TransID = LogRec.TransID; /* delete trans from table */
      END;                                                       /* trans fully undone */
    END; /* WHEN('update') */
    WHEN('compensation') Trans_Table[LogRec.TransID].UndoNxtLSN := LogRec.UndoNxtLSN;
                                      /* pick up addr of next record to examine */
    WHEN('rollback'|'prepare') Trans_Table[LogRec.TransID].UndoNxtLSN := LogRec.PrevLSN;
                                      /* pick up addr of next record to examine */
  END; /* SELECT */
END; /* WHILE */
RETURN;
```

**图 12：** 重启撤销（restart undo）伪代码。

为了利用并行性，`undo pass` 也可以使用多个进程来执行。由于 `CLR` 中的 `UndoNxtLSN` 链接关系，每个事务必须完全由单个进程处理，这一点很重要。这仍然保留了另一种可能性：先只写入 `CLR` 而不将撤销应用到页面上（对于可能需要逻辑撤销的对象在这样做时存在的问题见第 6.4 节），然后如第 6.2 节所述并行地重做这些 `CLR`。通过这种方式，即使对于单个事务，实际将撤销变更应用到页面的工作也可以并行执行。

图 13 描绘了一个使用 `ARIES` 的重启恢复示例场景。在这里，所有日志记录描述的都是对同一页面的更新。在故障之前，该页面在第二次更新之后被写入磁盘。在那次磁盘写入之后，执行了一次 `partial rollback`（撤销了日志记录 4 和 3），随后事务继续向前执行（更新 5 和 6）。在重启恢复期间，先重做缺失的更新（3、4、4'、3'、5 和 6），然后执行撤销（6、5、2 和 1）。无论重启恢复执行多少次，每条更新日志记录最多只对应一条 `CLR`。

![Fig. 13. Restart recovery example with ARIES](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig13_restart_example.png)

在 `ARIES` 中，我们还可以选择在重启恢复完成后允许 loser 事务继续执行。由于 `ARIES` 重演历史并支持 `savepoint` 概念，我们可以在 `undo pass` 中将每个 loser 事务仅回滚到其最新的 `savepoint`，而不是将其完全回滚。随后，可以通过在特殊入口点调用该事务的应用程序，并传入关于要从哪个 `savepoint` 恢复执行的足够信息来恢复该事务。要正确做到这一点，需要：（1）能够根据事务中未提交且未撤销的更新日志记录生成锁名；（2）在完成重启恢复之前重新获取这些锁；（3）每当建立 `savepoint` 时记录足够的信息，以便系统能够恢复游标位置、应用程序状态等。

### 6.4 选择性或延迟重启（Selective or Deferred Restart）

有时在系统故障后，我们希望尽快重启对新事务的处理。因此，我们可能希望将某些恢复工作推迟到稍后的时间点执行。这通常是为了缩短某些关键数据不可用的时间。其实现方式是先恢复这些数据，然后开放系统以处理新事务。例如在 DB2 中，即使某些需要进行 redo 和/或 undo 工作的对象在系统启动时处于脱机（offline）状态，也可以执行重启恢复。如果需要为某些 loser 事务对这些脱机对象执行 undo 工作，DB2 可以只写入 `CLR` 并结束对该事务的处理。这之所以可行，是因为 `CLR` 可以完全基于事务向前处理期间写入的非 `CLR` 记录中的信息生成 [15]。由于页面（对于索引则是微页 minipage）是加锁的最小粒度，因此 undo 动作是原始动作的精确逆操作。也就是说，DB2 中没有逻辑撤销（logical undos）。DB2 会在一个同时维护在日志和虚拟存储中的异常表（称为数据库分配表，database allocation table，DBA table）中记住：那些脱机对象在联机（online）后、向其他事务开放访问之前需要进行恢复 [14]。需要应用的日志记录的 `LSN` 范围也会被记住。除非存在对这些对象具有未提交更新的 `in-doubt` 事务，否则不需要为保护这些对象而获取锁，因为在恢复完成之前不允许访问这些对象。当这些对象联机时，通过使用记住的 `LSN` 范围前滚（rolling forward）来高效地执行恢复。即使在正常的回滚期间，也可以为脱机对象写入 `CLR`。

在 `ARIES` 中，只要没有 loser 事务修改了可能需要逻辑撤销的脱机对象，我们也可以采取类似的做法。这是因为逻辑撤销依赖于对象的当前状态。重做完全不是问题，因为重做总是面向页面的。对于涉及空间管理的逻辑撤销（见第 10.3 节），通常可以采取保守的方法并生成相应的 `CLR`。例如，在撤销插入记录操作期间，我们可以为与空间相关的更新写入一条 `CLR`，声明该页面为 0% 已满。但对于 [62] 中高并发的索引管理方法，这是不可能的，因为逻辑撤销（例如重新遍历索引树以执行键删除）在可能受影响的页面方面的效果是不可预测的；事实上，我们甚至无法预测面向页面的撤销何时会失效从而必须使用逻辑撤销。

如果一个事务的某些记录需要在重启恢复期间撤销，而其余记录的撤销需要推迟到稍后的时间点，且这两组记录交错在一起，那么就无法这样分开处理。请记住，在所有恢复方法中，事务的撤销都是按逆时间顺序进行的。因此，只需为每个事务记住在撤销过程中下一条要处理的记录就足够了；从该记录出发，`PrevLSN` 和/或 `UndoNxtLSN` 链会引领我们到达所有其他需要处理的记录。

即使在一个或多个 loser 事务必须对某些脱机对象执行潜在逻辑撤销的情况下，如果需要支持 `deferred restart`，那么我们建议采用以下算法：

1. 对**联机**（online）对象照常执行重演历史；对**脱机**（offline）对象推迟执行，并记住相应的日志范围。
2. 照常进行 `undo pass`，但当遇到某个 loser 事务的一条因上述原因而无法生成 `CLR` 的日志记录时，停止撤销该事务。称这样的事务为**已停止事务**（stopped transaction）。但继续撤销其他未被停止的事务。
3. 对于已停止事务，获取锁以保护其尚未被撤销的更新。这可以作为 `undo pass` 的一部分来完成：即使对于已停止事务，也照常继续沿指针回溯，并根据遇到的该事务写入的非 `CLR` 记录来获取锁。
4. 在重启恢复完成、稍后原先脱机的对象变为联机时，首先基于记住的日志范围重演历史，然后继续撤销已停止事务。在每个已停止事务完全回滚后，释放它仍然持有的锁。
5. 每当一个脱机对象变为联机，并且针对该对象的重演历史完成时，就可以允许新事务访问该对象，同时并行地继续撤销所有能够取得进展的已停止事务。

上述方法要求具备根据更新（非 `CLR`）日志记录中的信息生成锁名的能力。DB2 对于 `in-doubt` 事务已经这样做了。

即使所有待恢复的对象都不处于脱机状态，但如果希望在 loser 事务的回滚完成之前就开始处理新事务，我们也可以通过以下方式来支持：（1）首先重演历史，并根据 loser 和 `in-doubt` 事务的日志记录，为它们未提交的更新重新获取锁；（2）随后在并行执行 loser 事务回滚的同时开始处理新事务。在步骤（1）中获取的锁会在每个 loser 事务的回滚完成时释放。执行步骤（1）需要适当调整重启的 `RedoLSN`，以确保在 `redo pass` 期间能够遇到 loser 事务的所有日志记录。如果某个 loser 事务在系统故障时已经在回滚了，那么通过 `analysis pass` 为该事务获得的信息，就会知道哪些日志记录仍需撤销。这些记录就是那些 `LSN` 小于或等于该事务最后一条 `CLR` 的 `UndoNxtLSN` 的日志记录。在 `redo pass` 期间，只需要为那些尚未被撤销的更新获取锁。

如果某个长事务正在被回滚，而我们希望尽快释放它的一部分锁，那么可以对那些代表该事务对相应对象（例如，如果采用记录锁，则是记录）的**首次**更新的日志记录进行特殊标记，一旦撤销了对应的日志记录，就立即释放该对象的锁。这之所以可行，仅仅是因为我们不撤销 `CLR`，而且不会将同一条非 `CLR` 记录撤销不止一次；因此，它无法在撤销 `CLR` 的系统（如 Encompass、AS/400、DB2）或可能将同一条非 `CLR` 记录撤销不止一次的系统（如 IMS）中工作。在 `ARIES` 中，这种提前释放锁的机制可以在正常的事务撤销期间执行，以可能允许使用 `partial rollback` 来解决死锁。

## 7. 重启期间的检查点（CHECKPOINTS DURING RESTART）

在本节中，我们描述如何通过可选地在重启恢复处理的不同阶段执行 `checkpoint`，来减少故障对 CPU 处理和 I/O 的影响。

**分析阶段（Analysis pass）。** 通过在 `analysis pass` 结束时执行一次 `checkpoint`，如果恢复期间发生故障，我们可以节省一些工作。该 `checkpoint` 的事务表条目与 `analysis pass` 结束时事务表的条目相同。该 `checkpoint` 的 `dirty_pages` 列表条目与 `analysis pass` 结束时**重启** `dirty_pages` 表中包含的条目相同。这与正常 `checkpoint` 期间发生的情况不同。对于后者，`dirty_pages` 列表是从缓冲池（BP）的 `dirty_pages` 表中获取的。

**重做阶段（Redo pass）。** 在 `redo pass` 开始时，会通知缓冲管理器（BM），使其每当在 `redo pass` 期间将已修改页面写入非易失性存储时，都将重启 `dirty_pages` 表中该页面的条目进行修改：将其 `RecLSN` 设为这样一条日志记录的 `LSN`，使得截至该日志记录的所有日志记录均已被处理。只要缓冲管理器（BM）以这种方式操作重启 dirty_pages 表就足够了。BM 不必像正常处理期间那样维护自己的 dirty_pages 表。当然，它仍然应该持续跟踪当前缓冲中有哪些页面。上述机制允许在 
edo pass 期间的任意时刻执行 checkpoint，从而减少在 
edo pass 结束前再次发生故障时需要重做的日志量。该 checkpoint 的 dirty_pages 列表条目将与 checkpoint 时刻重启 dirty_pages 表中的条目相同；事务表（transaction table）的条目将与 nalysis pass 结束时事务表中的条目相同。这种 checkpoint 机制不受 
edo pass 中是否采用并行性的影响。

**撤销阶段（Undo pass）。** 在 undo pass 开始时，重启 dirty_pages 表成为缓冲池（BP）的 dirty_pages 表。此时，该表会通过移除那些对应页面已不在缓冲中的条目来进行清理。此后，BP 管理器像正常处理期间一样操作该表——当页面被写入非易失性存储时移除条目，当页面即将变脏时添加条目，等等。在 undo pass 期间，事务表的条目按正常撤销（normal undo）的方式进行修改。如果在 undo pass 期间的任意时刻执行 checkpoint，那么该 checkpoint 的 dirty_pages 列表条目将与 checkpoint 时刻 BP dirty_pages 表中的条目相同；事务表的条目将与该时刻事务表中的条目相同。

在 System R 中，重启恢复期间有时可能需要执行一次 checkpoint，以释放一些物理页面（shadow pages）来执行更多的撤销或重做工作。这是 System R 无法重复历史（repeating history）的另一个后果。这使重启逻辑变得复杂，因为在重启 checkpoint 完成后，图 17 所描绘的视图将不再成立。重启 checkpoint 逻辑及其对「早期重启过程中再次发生系统故障后的重启」的影响被认为过于复杂，无法在 [31] 中加以描述。ARIES 能够在重启期间轻松支持 checkpoint。虽然这些 checkpoint 在我们这里只是可选的，但在 System R 中它们可能是被迫进行的。

## 8. 介质恢复（MEDIA RECOVERY）

我们假定介质恢复是以文件或类似实体（如 DBspace、tablespace 等）为粒度进行的。涉及此类实体的 `fuzzy image copy`（又称 fuzzy archive dump，模糊归档转储）操作可以与其他事务对该实体的修改并发执行。采用这种高并发的镜像拷贝方法时，与 [52] 的方法不同，镜像拷贝中可能包含一些未提交的更新。当然，如有需要，我们也可以很容易地生成不包含任何未提交更新的镜像拷贝。

假设镜像拷贝是直接从该实体的非易失性存储版本上执行的。这意味着某些被拷贝页的更新版本可能正存在于事务系统的缓冲区中。直接从对象的非易失性存储版本进行拷贝通常效率高得多，因为在这种拷贝操作中可以充分利用设备几何特性，而且消除了缓冲区管理器的开销。由于直接拷贝不要求事务系统处于运行状态，它可能也比通过事务系统的缓冲区进行拷贝更方便。如果确实希望采用后者（例如为了支持 [13] 中描述的增量镜像拷贝），那么也很容易对这里给出的方法进行修改以适应之。当然，在这种情况下，需要一些最小程度的同步——例如页级 latch，但不需要加锁（locking）。

当 `fuzzy image copy` 操作启动时，系统会记录下最近一次完整检查点的 `begin_chkpt` 记录的位置，并将其与镜像拷贝数据一起保存。我们称该检查点为 *image copy checkpoint*（镜像拷贝检查点）。基于该检查点信息可以做出如下断言：凡是 `LSN` 小于

```
minimum(
    minimum(image copy checkpoint 的 end_chkpt 记录中该镜像拷贝实体各脏页的 RecLSN),
    LSN(image copy checkpoint 的 begin_chkpt 记录)
)
```

的日志记录所记录的所有更新，在 `fuzzy image copy` 操作开始之时，都已经外部化（写入）到非易失性存储中了。因此，该实体的镜像拷贝版本至少会更新到日志中的这一位置。我们称该位置为 *media recovery redo point*（介质恢复重做点）。在计算介质恢复重做点时必须考虑 `begin_chkpt` 记录的 `LSN`，原因与第 5.4 节讨论重启重做点（restart redo point）计算时给出的原因相同。

当需要执行介质恢复时，先重新装载该实体的镜像拷贝版本，然后从介质恢复重做点开始启动 redo 扫描。在 redo 扫描期间，系统处理所有与被恢复实体相关的日志记录并应用相应的更新，除非镜像拷贝检查点记录的 `dirty_pages` 列表中的信息或页上的 `LSN` 表明无需应用。与 *restart redo*（重启重做）不同的是，如果某条日志记录指向一个不在 `dirty_pages` 列表中的页，且该日志记录的 `LSN` 大于镜像拷贝检查点的 `begin_chkpt` 记录的 `LSN`，则必须访问该页并将其 `LSN` 与该日志记录的 `LSN` 进行比较，以检查该更新是否必须被重做。一旦到达日志末尾，如果仍存在任何进行中（in-progress）的事务，那么就如同重启恢复的 undo 阶段一样，回滚那些对该实体做过修改的事务。关于此类事务的身份等信息可以单独保存在某处（例如异常表中，如 DB2 中的 DBA 表——见第 6.4 节），也可以通过从日志中最后一个完整检查点到日志末尾执行一次 analysis 扫描来获得。

面向页的日志记录（page-oriented logging）在对象之间提供了恢复独立性（recovery independence）。由于在 `ARIES` 中，每个数据库页的更新都是单独记录日志的，因此即使非易失性存储上的任意一个数据库页损坏且需要恢复，也可以很容易地通过从镜像拷贝中提取该页的早期副本，并如上所述利用日志对该版本的页进行前滚（roll forward）来完成恢复。这与 `System R` 等系统形成鲜明对比：在 `System R` 中，由于某些页的更新（例如索引页和空间管理页）不写日志记录，从这类页的损坏中恢复可能需要付出重建整个对象的昂贵代价（例如，即使只有一个索引页损坏，也需要重建整个索引）。此外，即使对于那些显式记录日志的页（例如 `System R` 中的数据页），如果在执行 undo 时不写 `CLR`，那么从镜像拷贝状态将该页前滚到最新状态就必须关注代表事务状态的日志记录（提交、部分回滚或完全回滚），以确定哪些动作（如果有的话）应当被撤销。如果任何事务发生过部分回滚或完全回滚，就必须对这些事务执行反向扫描，以检查它们是否对正在恢复的页做过任何修改从而需要撤销。如果某些已回滚的事务实际上并未修改过正在恢复的页，这些反向扫描就会产生无用功。另一种替代方案是像 `System R` 在重启恢复的 analysis 阶段那样，预处理日志并放置前向指针以跳过已回滚的日志记录（见第 10.2 节和图 18）。

数据库中的个别页不仅可能因介质问题而损坏，还可能因为在进程正在缓冲池中主动修改某个页、但尚未有机会写出描述这些修改的日志记录之前，该进程发生异常终止而损坏。如果数据库代码是由应用程序进程本身执行的（如 DB2 等注重性能的系统所实现的那样），此类异常终止可能源于用户中断（例如按下 *attention* 键）或操作系统检测到该进程已耗尽其 CPU 时间限制。在每次页更新前都将进程置入不可中断状态通常开销过大。鉴于上述所有情况，恢复损坏页的一种高效方法是读取该页在非易失性存储上的未损坏版本，并使用与该页相关的所有日志记录对其进行前滚，以将其状态更新至最新。前滚 redo 扫描从缓冲区管理器为该缓冲区记住的 `RecLSN` 开始。DB2 会自动执行此类内部恢复操作 [15]。页的损坏通过页头中的一个位（bit）来检测：在页被 fix 并加 X-latch 之后，将该位置为 `'1'`；一旦更新操作完成（即页已更新、更新已记入日志且 `page_LSN` 已修改），再将该位重置为 `'0'`。这样，每当为读或写而对页加 latch 时，首先测试该位是否为 `'1'`，如果是，则启动自动页恢复（automatic page recovery）。从可用性的角度看，为了从这种 *broken page*（损坏页）情况中恢复而让整个事务系统停机、再依靠重启恢复来重做那些原本在该损坏页上但非易失性存储的未损坏版本中缺失的已记录更新，是不可接受的。一个相关问题是确保对异常终止进程遗留在 fixed 状态的那些页，由事务系统发起 unfix 调用。通过在执行 fix、unfix 和 latch 等操作前在周围留下足够的 *footprints*（足迹信息），用户进程能够帮助系统进程执行必要的清理工作。

出于本节及其他章节提到的种种原因，即使系统仅支持页级锁（page locking），写入 `CLR` 也是一个非常好的主意。这与 [52] 中提出的仅支持页级锁且不使用 `CLR` 的方法（no-CLRs approach）形成鲜明对比。

## 9. 嵌套顶层动作（NESTED TOP ACTIONS）

有时，我们希望一个事务中的某些更新能够独立提交，无论该事务最终是否提交。我们需要为这些更新本身保证原子性。这一点可以在文件扩展（file extension）的上下文中得到说明：在某个事务扩展了一个文件并由此更新了数据库中的某些系统数据之后，在该扩展事务提交之前，其他事务可能会被允许使用新扩展的区域。如果该扩展事务随后发生回滚，那么撤销该扩展操作的效果是不可接受的——这样的撤销很可能导致其他已提交事务执行的更新丢失。另一方面，如果与扩展相关的系统数据更新本身在完成之前因故障而被中断，则必须撤销这些更新。这类动作传统上是通过启动独立事务来实现的，称为 *top actions*（顶层动作）[51]。发起此类独立事务的事务会等待该独立事务提交后再继续执行。当然，这种独立事务机制容易在发起事务和独立事务之间引发锁冲突，这是不可接受的。

在 `ARIES` 中，利用 `nested top action`（嵌套顶层动作）的概念，我们能够非常高效地支持上述需求，而无需启动独立事务来执行这些动作。就我们的目的而言，所谓 `nested top action`，是指事务中的任意一段动作序列：一旦该序列完成，且后续某个依赖于该 `nested top action` 的动作已记入稳定存储，那么无论外层事务（enclosing transaction）的结果如何，该序列都不应被撤销。

执行构成 `nested top action` 的动作序列的事务包含以下步骤：

1. 确定当前事务最后一条日志记录的位置；
2. 记录与该 `nested top action` 各动作相关的 redo 和 undo 信息；以及
3. 在 `nested top action` 完成时，写入一条 `dummy CLR`（哑补偿日志记录），其 `UndoNxtLSN` 指向步骤 (1) 中记住的那条日志记录。

我们假定，诸如创建文件等动作及其对通常驻留在数据库之外的系统数据的相关更新，其效果在写入 `dummy CLR` 之前已经外部化。当我们讨论 redo 时，仅指驻留在数据库本身之中的系统数据。

![Fig. 14. Nested top action example](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig14_nested_top_action.png)

采用这种 `nested top action` 方法时，如果外层事务在 `nested top action` 完成后回滚，那么 `dummy CLR` 将确保作为 `nested top action` 一部分而执行的更新不会被撤销。如果在写入 `dummy CLR` 之前发生系统故障，那么由于 `nested top action` 的日志记录是以 undo-redo（而非 redo-only）记录的形式写入的，未完成的 `nested top action` 将会被撤销。这为 `nested top action` 提供了所需的原子性。与普通 `CLR` 不同，在 redo 阶段遇到 `dummy CLR` 时不需要重做任何操作。在某种意义上，`dummy CLR` 可以被视为 `nested top action` 的提交记录。我们的方法的优势在于：外层事务无需等待该记录被强制刷入稳定存储即可继续执行后续动作[^fn6]。此外，我们既不用付出启动新事务的代价，也不会遇到锁冲突问题。请将此方法与代价高昂的独立事务方法加以对比。

图 14 给出了一个由动作 3、4 和 5 组成的 `nested top action` 的示例。日志记录 6′ 充当 `dummy CLR`。即使外层事务的执行被故障中断因而需要回滚，6′ 也能确保该 `nested top action` 不会被撤销。

应当强调的是，`nested top action` 的实现依赖于 `repeating history`。如果某个 `nested top action` 仅包含单次更新，那么我们可以使用单条 *redo-only* 日志记录来记录该更新，从而避免写入 `dummy CLR`。`nested top action` 概念在基于哈希的存储方法和索引管理中的应用可以在 [59, 62] 中找到。

[^fn6]: 如果其他事务随后可能执行某些依赖于该 `nested top action` 已完成的*未记录日志的*（unlogged）更新，则可能需要强制将 `dummy CLR` 刷入稳定存储。

## 10. 恢复范式（RECOVERY PARADIGMS）

本节描述在提供细粒度（例如记录级）锁和处理事务回滚时相关的一些问题。更多讨论可见 [97]。我们的目标是说明现有恢复方法的某些特性如何使我们在实现目标时遭遇困难，并阐明我们不得不在 `ARIES` 中引入某些特性的动机。特别是，我们将解释为什么 `System R` 的某些恢复范式（它们是在 `shadow page` 技术的背景下发展起来的）在使用 `WAL` 且需要高并发性时是不合适的。过去，这些 `System R` 范式中的一个或多个曾被引入到 `WAL` 的语境中，导致所设计的算法存在局限性和/或错误 [3, 15, 16, 52, 71, 72, 78, 82, 88]。我们关注的 `System R` 范式包括：

- 重启恢复期间采用选择性重做（`selective redo`）。
- 重启恢复期间 undo 工作先于 redo 工作。
- 不记录事务回滚期间执行的更新（即不写 `CLR`）。
- 不记录索引和空间管理信息的变更。
- 不在页本身上跟踪页状态以将其与已记录的更新关联起来（即页上没有 `LSN`）。

### 10.1 选择性重做（Selective Redo）

本小节的目标是介绍已在许多系统中实现的选择性重做（`selective redo`）概念，并展示它在基于 `WAL` 的恢复中支持细粒度锁时所引入的问题，以此阐明 `ARIES` 为何采用 `repeating history`。

事务系统在故障后重启时，通常对日志执行 2 遍扫描：一遍 redo 扫描和一遍 undo 扫描（见图 6）。`System R` 先执行 undo 阶段，再执行 redo 阶段。正如我们稍后将展示的，`System R` 中 *undo 先于 redo* 的范式在 `WAL` 与细粒度锁相结合时是错误的。另一方面，基于 `WAL` 的 DB2 恰恰相反。在 redo 阶段，`System R` 仅重做已提交和已准备（即 in-doubt，待决）事务的动作 [31]。我们称之为 `selective redo`。虽然 `System R` 的 `selective redo` 范式直观上似乎是一种高效的方法，但它存在许多陷阱，正如我们下面所讨论的那样。

某些基于 `WAL` 的系统（如 DB2）仅支持页级锁并执行 `selective redo` [15]。在这类系统中，如果改为实现记录级锁，这种方法将导致数据不一致。让我们考虑这样一种 `WAL` 技术：如前所述，每个页包含一个 `LSN`。在 redo 阶段，将 `page_LSN` 与描述该页更新的日志记录的 `LSN` 进行比较，以确定是否需要将该日志记录的更新重新应用到该页上。如果 `page_LSN` 小于该日志记录的 `LSN`，则重做该更新并将该页的 `LSN` 设为该日志记录的 `LSN`（见图 15）。在 undo 阶段，如果 `page_LSN` 小于待撤销日志记录的 `LSN`，则不在该页上执行 undo 动作；否则，在该页上执行 undo。无论是否需要实际在页上执行 undo，当事务的动作正在回滚时，总会写入一条描述作为 undo 操作一部分本应执行的更新的 `CLR`。即使该页并不包含该更新，也要写入 `CLR`，这样做只是为了简化介质恢复，使其不必以特殊方式处理已回滚的更新。事实证明，在处理重启恢复期间再次发生系统故障时，即使实际上没有在页上执行 undo，也必须写入 `CLR`。具体情况如下：假设页 P1 上有一个无需撤销的更新 U2，但存在一个更早的更新 U1 需要撤销，于是写入了 U1′（U1 的 `CLR`），并将 P1 的 `LSN` 改为 U1′ 的 `LSN`（大于 U2 的 `LSN`）；此后，如果在本次重启完成前 P1 被写入非易失性存储，而紧接着系统又发生故障中断了重启，那么在下一次重启时，P1 看起来就会像包含了更新 U2 一样，从而系统会试图撤销它。另一方面，如果当时已经写入了 U2′，就不会有任何问题。应当强调的是，即使只使用页级锁（如 DB2 [15] 那样），这个问题也会出现。

![Fig. 15. Selective redo with WAL—problem-free scenario](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig15_selective_redo_ok.png)

鉴于我们所讨论的这种基于 `WAL` 的 `selective redo` 方法的上述性质，在如下场景中，我们将失去相对于某个 loser（进行中或回滚中）事务的页状态追踪：某页先被该 loser 事务修改（比如 T2 产生的 `LSN` 为 20 的更新），随后又被一个 nonloser 事务的更新修改（比如 T1 产生的 `LSN` 为 30 的更新），而后者必须被重做。后者的重做会将该页的 `LSN` 推高到超出 loser 所建立的值。于是，到了撤销 loser 的时候，我们将无法知道它的更新是否需要被撤销。图 15 和图 16 说明了 `selective redo` 与细粒度锁结合时的这一问题。在后一种场景（图 16）中，由于 `LSN` 为 20 的更新属于 loser 事务而不予重做，但重做了属于 nonloser 事务的 `LSN` 为 30 的更新，这就导致 undo 阶段会对前一个更新执行撤销——尽管它实际上并不存在于该页上。这是因为 undo 逻辑依赖 `page_LSN` 的值来决定某个更新是否应被撤销（若 `page_LSN` 大于或等于日志记录的 `LSN`，则执行 undo）。由于没有执行 `repeating history`，`page_LSN` 不再是页当前状态的真实指示器。

![Fig. 16. Selective redo with WAL—problem scenario](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig16_selective_redo_problem.png)

即使某个动作的效果并不存在于页上，撤销该动作也仅在特定条件下才是无害的；例如，在物理/面向字节（physical/byte-oriented）的加锁与日志记录中（如 IMS [76]、VAX DBMS 和 VAX Rdb/VMS [81] 以及其他系统 [6] 所实现的那样），不存在被释放空间的自动重用，且所有记录都拥有唯一键。而在操作日志记录（operation logging）下，撤销一个效果并不存在于页上的原始操作将会导致数据不一致。

颠倒 `selective redo` 与 undo 阶段的顺序同样无法解决该问题。[3] 中建议了这种*错误的*方法。如果 undo 阶段先于 redo 阶段执行，那么我们可能会失去对哪些动作需要重做的追踪。在图 15 中，撤销 `LSN` 20 会因为写入了 `CLR` 并把该 `CLR` 的 `LSN` 赋给了该页而使 `page_LSN` 变得大于 30。由于在 redo 阶段，只有当 `page_LSN` 小于日志记录的 `LSN` 时才会重做该记录的更新，因此即使更新 30 实际上并不存在于该页上，我们也不会重做它。不重做该更新将违反事务的持久性（durability）和原子性（atomicity）特性。

`System R` 使用 `shadow page` 技术，这使得该系统无需引入 `page_LSN` 的概念来判断哪些内容需要撤销、哪些内容需要重做。使用 `shadow page` 技术时，在检查点期间，数据库的一个动作一致版本——称为 *shadow version*（影子版本）——被保存在非易失性存储中。两个检查点之间的更新会创建被更新页的新版本，从而构成数据库的 *current version*（当前版本）（见图 1）。在重启期间，恢复从 *shadow version* 开始执行，而且在重启恢复期间本身也使用影子页机制。因此，关于哪些更新已在数据库中、哪些不在数据库中，不存在任何歧义。最后一个检查点之后记录的所有更新都不在数据库中，而检查点之前记录的所有更新都在数据库中[^fn7]。这是 `System R` 恢复方法即使采用 `selective redo` 也能正常工作的原因之一。另一个原因是：索引和空间管理变更并不记录日志，而是以逻辑方式进行重做或撤销[^fn8]。

如前所述，`ARIES` 不执行 `selective redo`，而是执行 `repeating history`。除了使我们能够支持细粒度锁之外，`repeating history` 还有另一个有益的副作用：正如第 9 节所述，它赋予了我们无论事务最终是否提交都可以提交该事务中某些动作的能力。

[^fn7]: 如图 17 所描绘的这种简化视图并不完全准确——参见第 10.2 节。
[^fn8]: 事实上，如果索引变更被记录了日志，那么 `selective redo` 就无法正常工作。问题将来自那些由 *loser* 事务在最后一个检查点之后执行、但随后被最终提交的其他事务利用了的结构修改（如页分裂）。即使（在必要时）执行了 `logical undo`，如果 redo 是面向页的，`selective redo` 也会引起问题。为了使其工作，本来可以使用独立事务来执行这些结构修改，但当然那样开销会非常高昂。关于一种替代的高效解决方案，参见 [62]。

### 10.2 回滚状态（Rollback State）

本小节的目标是讨论回滚在跟踪其进度时引入的困难，以及写入描述回滚期间所执行更新的 `CLR` 如何解决其中一些问题。尽管写入 `CLR` 的概念已经在许多系统中实现并存在了很长时间，但在文献中一直缺乏对 `CLR`、与其相关的问题以及写入 `CLR` 的优点的深入探讨。它们的实用价值以及在恢复中所起的基础性作用尚未被研究界充分认识到。事实上，已撤销的动作是否可能再次被撤销、以及这会带来哪些额外问题，在 [56] 中仍作为开放问题留待解决。在本节及本文其他适当上下文中，我们尽力指出写入 `CLR` 的所有已知优点。我们将在第 13 节总结这些优点。

事务可能因各种原因而完全或部分回滚其动作。例如，唯一键冲突将只导致引发该冲突的那条更新语句回滚，而不是整个事务回滚。图 3 说明了一次部分回滚。至少在内部（即使不在应用层），支持部分回滚 [1, 31] 对于当今的事务系统而言是一项非常重要的需求。由于事务可能在故障发生时正在回滚，且回滚期间执行的部分更新的效果可能已被写入非易失性存储，我们需要一种方法来跟踪事务回滚的进度状态。在 `System R` 中做到这一点相对容易。在 `System R` 中，我们唯一需要关心事务状态的时刻就是拍摄检查点的时候。因此，`System R` 中的检查点记录会跟踪每个活动事务（其中一些可能已经在回滚中）下一条待撤销的记录。系统故障时刻某个事务的回滚状态并不重要，因为最后一个检查点之后执行的数据库变更在重启期间在数据库中是*不可见的*。也就是说，重启恢复是从系统故障前最后一个检查点时刻的数据库状态开始的——这就是系统故障时刻数据库的 *shadow version*。尽管如此，由于从不写入 `CLR`，`System R` 仍需要进行一些特殊处理来应对那些在最后一个检查点之后发起并完成了部分回滚的已提交或待决（in-doubt）事务。这种特殊处理是为了避免在 redo 阶段需要对日志进行多遍扫描。设计者不希望先重做某些动作，结果稍后在反向扫描遇到曾发生部分回滚的信息时又不得不撤销它们。

图 18 描绘了 `System R` 的一个重启恢复场景示例。所有日志记录均由同一事务（不妨称为 T1）写入。在检查点记录中，T1 的信息指向日志记录 2，因为在拍摄检查点之时，日志记录 3 已经因一次部分回滚而被撤销了。`System R` 不仅不写 `CLR`，而且也不写单独的日志记录来说明曾发生过部分回滚。这类信息必须从事务日志记录链中的断裂处推断出来。通常，事务写入的一条日志记录会通过 `PrevLSN` 指针指向该事务最近写入的那条记录。但在部分回滚完成后写入的第一条前向处理（forward processing）日志记录并不遵循这一协议。当我们在 analysis 阶段检查日志记录 4 并注意到它的 `PrevLSN` 指针指向 1 而非紧邻的前一条日志记录 3 时，我们便推断出：始于撤销 3 的那次部分回滚以撤销 2 而告终。由于在重启期间需要从中恢复的数据库状态是最后一个检查点时刻的状态，因此日志记录 2 肯定需要撤销。至于 1 是否需要撤销，则取决于 T1 是否是一个 loser 事务。

![Fig. 17. Simple view of recovery processing in System R](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig17_system_r_simple.png)

![Fig. 18. Partial rollback handling in System R](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig18_system_r_partial_rollback.png)

在 analysis 阶段，系统判定日志记录 9 指向日志记录 5，从而推断出一次部分回滚导致日志记录 6、7 和 8 被撤销。为确保已回滚的记录不会在 redo 阶段被重做，analysis 阶段通过修改日志给日志记录 5 补上一个前向指针（forward pointer），使其指向日志记录 9。

如果日志记录 9 是一条提交记录（commit record），那么在 undo 阶段将撤销日志记录 2，而在 redo 阶段将重做日志记录 4 和 5。在此，同一个事务既参与了 undo 阶段又参与了 redo 阶段。要理解为什么在 `System R` 中 undo 阶段必须先于 redo 阶段执行[^fn9]，请考虑以下场景：由于允许删除了某条记录的事务将那条记录的 ID 重用于同一事务随后插入的新记录，在上述情形中，某条记录可能因为该部分回滚而被删除（这必须在 undo 阶段处理），并且该记录的 ID 可能在该事务由 redo 阶段处理的那部分中被重用。为了相对于故障前的原始动作序列实现 `repeating history`，必须在重做之前先执行撤销。

如果 9 既不是提交记录也不是准备记录（prepare record），那么该事务将被判定为 loser，并在 undo 阶段撤销日志记录 2 和 1。在 redo 阶段，它的任何记录都不会被重做。

由于 `System R` 不写 `CLR`，因而无法得知某个事务的 undo 操作与其他事务的前向处理或 undo 动作是如何交错执行的，所以在重启期间，无论在单个页内还是跨多个页，其处理过程都可能与正常处理期间发生的情况大相径庭（即无法保证 `repeating history`）。`System R` 中不记录索引变更（参见脚注 8）进一步加剧了这一问题。这些因素可能导致某些空间管理问题，例如在重启的 redo 或 undo 处理期间需要执行一次正常处理期间并未发生过的分裂（另见第 5.4 节）。不写 `CLR` 还阻止了 redo 信息的物理日志记录（即必须记录对对象执行的操作——而非操作产生的后像）。让我们考虑这样一个示例：某个数据项在最后一个检查点之后的值为 0。然后，事务 T1 加 1，T2 加 2，T1 回滚，T2 提交。如果 T1 和 T2 为 redo 记录的是后像（after-image）、为 undo 记录的是操作，那么将会出现数据完整性问题，因为恢复后该数据的值将是 3 而不是 2。在这种情况下，在 `System R` 中，T1 的 undo 是通过不重做它的更新来实现的。当然，`System R` 并不支持允许两个事务对同一对象并发执行更新的那种精巧锁模式（fancy lock mode）。允许以物理方式记录 redo 信息，将使 redo 恢复能够利用 *dumb*（简单）逻辑非常高效地执行。这并不一定意味着面向字节的日志记录；它取决于是否使用了灵活的存储管理（见第 10.3 节）。允许以逻辑方式记录 undo 信息，将使得系统能够支持高并发性（示例见 [59, 62]）。`ARIES` 支持这些特性。

基于 `WAL` 的系统通过使用 `CLR` 记录回滚期间执行的动作来处理这一问题。因此，就恢复而言，即使某些原始动作正在被回滚，数据的状态也始终在“向前推进”。将此与 [52] 中提出的方法加以对比：在那种方法中，由 `LSN` 标示的数据状态在回滚期间会被“推回（pushed back）”。该方法仅在页级（或更粗粒度）锁下有效。写入 `CLR` 的直接后果是：如果一个事务发生回滚，那么它的某些原始动作可能会被撤销不止一次，更糟糕的是，补偿动作本身也会被撤销，甚至可能不止一次。图 4 说明了这种情况：事务在系统故障之前就已经开始回滚；随后在恢复期间，此前写入的 `CLR` 被撤销，而被撤销过的非 `CLR` 又被再次撤销。`ARIES` 避免了这种情况，同时保留了写入 `CLR` 的思想。不撤销 `CLR` 在死锁管理以及尽早释放已撤销对象上的锁等方面具有诸多优势（另见第 12 节第 22 项和第 6.4 节）。`CLR` 的其他优点将在下一节和 [69] 中讨论；其中一些优点已经在第 8 节中讨论过了。

不幸的是，像 [92] 中提出的那类恢复方法不支持部分回滚。我们认为这是此类方法的一个重要缺陷。

[^fn9]: 在其他系统中，由于写入了 `CLR`，并且有时会将 `page_LSN` 与日志记录的 `LSN` 进行比较以判断是否需要执行 redo，因此 redo 阶段先于 undo 阶段执行——见“10.1 选择性重做”一节和图 6。

### 10.3 空间管理（Space Management）

本小节的目标是指出当系统希望高效地支持比页级更细粒度的锁以及可变长度记录时，空间管理所涉及的种种问题。

在配合灵活存储管理实现记录级锁时，需要处理的一个问题是：确保事务在数据页上删除或更新记录所释放的空间，在该释放空间的事务提交之前不会被另一个事务占用。该问题在 [76] 中有简要讨论。我们在此不讨论这一空间预留问题的解决方案；有兴趣的读者可参阅 [50]。对于索引更新，为了提高并发性，我们不希望阻止一个事务在提交之前其释放的空间被另一个事务占用。在这种情况下如何利用 `logical undo` 处理撤销，在 [62] 中有所描述。

由于灵活存储管理是一个既定目标，因此像某些系统那样对页内数据执行物理的（即面向字节的）加锁和日志记录（见 [6, 76, 81]）是不可取的。也就是说，我们不希望把记录第一个字节的地址用作该记录的锁名称，也不希望指出页上被修改的具体字节。在页内部，日志记录和加锁必须是逻辑的。记录的锁名称形如 `(page#, slot#)`，其中 `slot#` 标识页上的一个位置，该位置进而指向记录的实际位置。日志记录描述数据记录的内容是如何改变的。这样做的结果是，回收页内未使用空间的垃圾回收（garbage collection）无需对页内移动的记录进行加锁或记录日志。这使我们能够灵活地在页内移动记录，从而高效地存储和修改可变长度记录。在像 IMS 这样的系统中，必须相当频繁地运行实用程序来处理存储碎片，而这降低了数据对用户的可用性。

图 19 展示了一个使用灵活存储管理时的问题场景：如果不跟踪页的实际状态（例如在页的非易失性存储版本中存储 `LSN`）并试图从日志中更早的位置执行 redo，就会导致问题。假定图 19 中的所有更新都涉及同一个页和同一个事务，则一次需要 200 字节的插入操作会被尝试在一个仅剩 100 字节空闲空间的页上执行。这表明必须使用 `LSN` 精确跟踪页状态，以避免尝试重做那些已经应用到页上的操作。

![Fig. 19. Wrong redo point—causing problem with space for insert](https://doc.pic.zhaiyy.cn/translations/04_ARIES_1992/fig19_wrong_redo_point.png)

通常，每个包含一个或多个关系之记录的文件，都会有几个称为空闲空间清点页（free space inventory pages，简称 `FSIP`）的页。它们在 DB2 中称为空间映射页（space map pages，简称 `SMP`）。每个 `FSIP` 描述与许多数据页或索引页相关的空间信息。在记录插入操作期间，系统可能根据从聚簇索引获得的有关与新记录具有相同键（或密切相关键）的其他记录位置的信息，查阅一个或多个 `FSIP`，以找出一个具有足够空闲空间来插入新记录的数据页。`FSIP` 仅保存近似信息（例如页已满至少 25%、至少 50% 等），以确保并非数据页上每次释放或消耗空间的操作都需要更新对应 `FSIP` 中的空间信息。为了在 redo 和 undo 期间避免对 `FSIP` 的恢复做特殊处理，同时也为了提供恢复独立性，对 `FSIP` 的更新也必须记录日志。

事务 T1 可能使某个页的已用空间从 23% 变为 27%，从而需要更新 `FSIP`，将其从 0% 满改为 25% 满。随后，T2 可能使该空间增加到 35% 满，这不需要更新 `FSIP`。此时，如果 T1 发生回滚，那么该空间将变为 31% 满，而这不应该导致对 `FSIP` 的更新。如果 T1 此前将它的 `FSIP` 变更日志记录写成了 redo/undo 记录，那么 T1 的回滚就会导致 `FSIP` 表项变为 0% 满；鉴于该数据页的*当前*状态，这是错误的。这一场景指出：需要将对 `FSIP` 的变更记录为 *redo-only* 变更，并且需要对空闲空间清点表的更新执行 `logical undo`。也就是说，在撤销数据页更新的同时，系统必须判断该操作是否会导致空闲空间信息发生变更；如果确实导致变更，则更新 `FSIP` 并写入一条描述该 `FSIP` 变更的 `CLR`。我们很容易构造出一个事务在前向处理期间没有对 `FSIP` 执行更新、但在回滚期间却需要执行 `FSIP` 更新的例子。我们同样可以构造出一个前向处理期间执行的更新并非回滚期间所执行更新之精确逆操作的例子。

### 10.4 多 LSN（Multiple LSNs）

注意到在尝试支持记录锁时，每页只有一个 `LSN` 会带来问题，人们很容易想到通过为每个对象分配一个单独的 `LSN` 来精确跟踪每个对象的状态。下面我们解释为什么这不是一个好主意。

`DB2` 已经支持粒度小于页的锁。这种情况出现在索引中，用户可以选择要求 `DB2` 在物理上将索引的每个叶子页划分为 2 到 16 个微页（minipage），并以微页的粒度进行加锁 [10, 12]。尽管在 redo 阶段不会重做 loser 事务的操作，`DB2` 仍通过以下方式在这些页面上正确执行恢复：`DB2` 除了为整个叶子页保留一个 `LSN` 外，还通过为每个微页关联一个 `LSN` 来分别跟踪每个微页的状态。每当微页被更新时，对应日志记录的 `LSN` 会被存入该微页的 `LSN` 字段。页面的 `LSN` 则被设为所有微页 `LSN` 的*最大值*。在 undo 期间，用于与日志记录的 `LSN` 进行比较以确定该日志记录的更新是否真的需要在微页上撤销的，是微页的 `LSN` 而非页面的 `LSN`。

这种技术除了存储 `LSN` 会产生过大的空间开销外，还往往会导致用于存储键的可用空间产生碎片（从而造成浪费）。此外，它不能方便地推广到记录锁和键锁的情况，尤其是在必须高效支持变长对象时。为已删除的对象维护 `LSN` 往好里说也是很麻烦的。我们希望即使在执行微页锁时，每个页面也只有一个单一的状态变量（`LSN`），从而使恢复（尤其是介质恢复）变得非常高效。如我们在 `ARIES` 中所见，在执行 loser 事务回滚之前，于重启恢复期间重复历史（repeating history）这一简单技术被证明就已足够。由于 `DB2` 在物理上将页面划分为固定数量的微页，因此不需要特殊技术来处理空间预留问题。诸如 [61] 中为细粒度锁提出的方法，并不支持变长对象（用该论文的术语来说即 *atoms*）。

## 11. 其他基于 WAL 的方法（OTHER WAL-BASED METHODS）

下面我们总结其他一些同样使用 `WAL` 协议的重要恢复方法的特性。基于 `shadow page` 技术的恢复方法（例如 System R 的方法）不在此讨论，因为它们存在众所周知的缺点，例如：`checkpoint` 开销非常高、数据影子副本需要额外的非易失性存储空间开销、破坏数据的物理聚集性，以及涉及页映射块（page map blocks）的额外 I/O（更多讨论见本文前面各节及 [31]）。首先，我们简要介绍本节将要考察的不同系统与恢复方法。接着，我们从多个维度对这些不同方法进行比较。我们得知 [25] 中的 DB-cache 恢复方法已被 Siemens 经过重大修改后实现，但由于缺乏关于该实现的信息，我们无法将其纳入此处。

IBM 的 `IMS/VS` [41, 42, 43, 48, 53, 76, 80, 94] 是一个层次型数据库系统，由两部分组成：`IMS Full Function (FF)` 相对灵活，而 `IMS Fast Path (FP)` [28, 42, 93] 效率更高但存在许多限制（例如不支持二级索引）。单个 `IMS` 事务可以同时访问 FF 和 Fast Path (FP) 数据。这两部分所使用的恢复和缓冲方法存在许多差异。在 FF 中，根据数据库类型和操作的不同，被锁对象的粒度各不相同。FP 支持两种数据库：主存数据库（main storage databases，简称 `MSDBs`）和数据录入数据库（data entry databases，简称 `DEDBs`）。`MSDBs` 仅支持定长记录，但 FP 提供了相应机制（即 *field calls*）使 `MSDB` 记录的锁持有时间尽可能短。`DEDBs` 仅支持页锁，但它具有许多高可用性、并行性特性以及大型数据库支持。`IMS` 结合 XRF 提供了 *hot-standby*（热备）支持 [43]。`IMS` 还通过全局锁支持两个各自拥有独立缓冲池的不同系统之间的数据共享 [80, 94]。

`DB2` 是 IBM 面向 MVS 操作系统的关系型数据库系统。`DB2` 提供了有限的分布式数据访问功能。`DB2` 的恢复算法已在 [1, 13, 14, 15, 19] 中介绍。它支持不同的锁粒度（数据支持表空间、表和页，索引支持微页和页）和一致性级别（*cursor stability*、*repeatable read*）[10, 11, 12]。`DB2` 仅在加载（loading）和重组（reorganizing）数据等实用程序操作期间，允许为表和索引临时关闭日志记录。单个事务可以原子性地同时访问 `DB2` 和 `IMS` 数据。

Encompass 恢复算法 [4, 37] 经适当修改后被纳入了 Tandem 的 `NonStop SQL` [95] 中。借助 NonStop，Tandem 为其产品提供了热备支持。Encompass 和 `NonStop SQL` 都支持分布式数据访问。它们允许在单个事务中使用 [63, 64] 的 Presumed Abort `two-phase commit` 协议执行多站点更新。`NonStop SQL` 支持不同的锁粒度（文件、键前缀和记录）和一致性级别（cursor stability、repeatable read，以及 unlocked 或脏读）。即使对于非实用程序操作，也可以在文件上临时或永久关闭日志记录。

Schwarz [88] 提出了两种分别基于值日志（value logging，类似 `IMS`）和操作日志（operation logging）的恢复方法。这两种方法有若干差异，下文将予以概述。值日志方法（value logging method，简称 `VLM`）比操作日志方法（operation logging method，简称 `OLM`）简单得多，已在 CMU 的 `Camelot` [23, 90] 中实现。

*缓冲区管理（Buffer management）。* Encompass、`NonStop SQL`、`OLM`、`VLM` 和 `DB2` 均采用了 `steal` 和 `no-force` 策略。在正常处理期间，`VLM` 和 `OLM` 在每次从非易失性存储读取页面时写入一条 *fetch* 记录，并在每次将脏页成功写回非易失性存储时写入一条 *end-write* 记录。仅在 `OLM` 中，这些记录在重启处理期间也会写入。这些记录有助于识别系统故障时刻可能位于缓冲池中的脏页超集。`DB2` 拥有一个复杂的缓冲管理器 [10, 96]，每当表空间或索引空间被打开时会写入一条日志记录，每当该空间被关闭时会写入另一条日志记录。关闭操作仅在该空间的所有脏页都已写回非易失性存储后才执行。`DB2` 的分析阶段（analysis pass）使用这些日志记录将脏对象信息更新至故障时刻的状态。

对于 `MSDBs`，`IMS` FP 采用延迟更新（deferred updating）。这意味着事务看不到它自己对 `MSDB` 的更新。对于 `DEDBs`，则采用 `no-steal` 策略。FP 在提交时刻通过单次调用日志管理器，写入给定事务的所有日志记录。将日志记录放入*日志缓冲区*（尚未写入稳定存储）后，应用 `MSDB` 更新并释放 `MSDB` 记录锁。`MSDB` 锁甚至在提交日志记录落盘到稳定存储之前就被释放。这就是 FP 将 `MSDB` 记录锁持有时间降至最低的方式。`DEDB` 锁被移交给系统进程。日志管理器会有时间最终将日志记录强制刷入稳定存储（即使用组提交逻辑，参见 [28]）。日志写入完成后（即事务*已提交之后*），通过系统进程将事务修改的所有 `DEDB` 页面强制刷入非易失性存储；系统进程在 I/O 完成后释放 `DEDB` 锁。由于 `DEDBs` 采用页锁和 `no-steal` 策略，这不会导致任何未提交的更新被强制写入非易失性存储。使用独立进程写入 `DEDB` 页面的目的，是让用户进程能够尽快继续处理下一个事务，同时获得 I/O 并行性。`IMS` FF 遵循 `steal` 和 `force` 策略。在*提交*事务*之前*，`IMS` FF 会将该事务修改的所有页面强制写入非易失性存储。由于 FF 支持细于页的锁粒度，这可能会导致一些未提交的数据被写入非易失性存储。当然，本节讨论的所有恢复算法在提交处理期间都会强制刷写日志。

*正常检查点（Normal checkpointing）。* 正常 `checkpoint` 是指系统不处于重启恢复模式时执行的检查点。`OLM` 和 `VLM` 会暂停（quiesce）系统中的所有活动，并类似 System R 那样生成一个操作一致（不一定事务一致）的 `checkpoint`。检查点记录的内容与 `ARIES` 中的类似。`DB2`、`IMS`、`NonStop SQL` 和 Encompass 即使在更新和日志记录活动并发进行时，也会执行（fuzzy）`checkpoint`（模糊检查点）。`DB2` 的检查点动作与我们为 `ARIES` 描述的类似。主要区别在于，它不是写入 `dirty_pages` 表，而是写入带有每个对象 `RecLSN` 的脏对象（表空间、索引空间等）列表 [96]。仅对于 `MSDBs`，`IMS` 在检查点期间会将其完整内容交替写入非易失性存储上的两个文件之一。由于 `MSDBs` 采用延迟更新，其检查点版本中不会存在任何未提交的更改。此外，还确保不存在事务的部分已提交更改。这里需要小心，因为更新是在写入提交记录之后应用的。对于 `DEDBs`，任何*已提交*但尚未写入非易失性存储的更新页面都会包含在检查点记录中。这些措施结合起来，使得在重启恢复期间对 FP 数据进行恢复时，无需检查该检查点之前的任何日志记录。Encompass 和 `NonStop SQL` 可能会在检查点期间强制将某些脏页写入非易失性存储。它们强制执行这样一条策略：页面一旦变脏，就必须在变脏之后的第二个检查点完成之前写入非易失性存储。由于这一策略，检查点的完成可能会因等待旧脏页写入完成而被延迟。

*部分回滚（Partial rollbacks）。* Encompass、`NonStop SQL`、`OLM` 和 `VLM` 不支持部分事务回滚。从 Version 2 Release 1 开始，`IMS` 支持部分回滚。实际上，保存点（savepoint）概念已暴露给应用程序层。但此支持仅适用于不访问 FP 数据的应用程序。排除 FP 数据的原因在于，FP 在其日志记录中不写入 undo 数据，且对 `MSDBs` 执行的是延迟更新。`DB2` 支持供系统内部使用的部分回滚，以提供语句级原子性（statement-level atomicity）[1]。

*补偿日志记录（Compensation log records）。* Encompass、`NonStop SQL`、`DB2`、`VLM`、`OLM` 和 `IMS` FF 在正常回滚期间写入 `CLR`。在正常回滚期间，`IMS` FP 不写入 `CLR`，因为在决定回滚之前它不会为这些数据的更改写入任何日志记录。这是因为 FP 在 `two-phase commit` 中始终是协调者（coordinator），因此永远不需要进入准备（prepared）状态。由于对 `MSDBs` 执行延迟更新，回滚时会直接丢弃保存在待处理（to-do）列表中的更新。由于对 `DEDBs` 采用 `no-steal` 策略且使用页锁，回滚时只需将 `DEDBs` 的已修改页面从缓冲池中清除。Encompass、`NonStop SQL`、`DB2` 和 `IMS`（FF 和 FP）在重启回滚期间也会写入 `CLR`。在重启恢复期间，`IMS` FP 可能会发现由（至多）一个正在进行中（in-progress）的事务写入的一些日志记录。该事务必定正处于提交处理中——即即将提交，且其部分日志记录已写入非易失性存储——此时系统发生了宕机。尽管由于 `no-steal` 策略，相应的 FP 更新都不会被写入非易失性存储，因而没有任何东西需要撤销，但 `IMS` FP 仍会为这些记录写入 `CLR` 以简化介质恢复 [93]。由于 FP 日志记录仅包含 redo 信息，仅仅为了写入这些 `CLR`（这需要 undo 信息），在重启恢复期间必须访问非易失性存储上对应的未修改数据。这应该向读者说明，即使采用 `no-steal` 策略且不支持部分回滚，FP 在重启时仍存在一些问题需要处理。人们常常误以为 `no-steal` 消除了许多问题，但实际上它有许多缺点。

`VLM` 在重启回滚期间不写入 `CLR`。因此，即使在重启期间反复发生故障，对于一个被回滚的事务也只会产生有界的日志量。实际上，`CLR` 仅在正常回滚期间写入。当然，这对介质恢复会产生一些负面影响。`OLM` 为重启期间执行的 undo 和 redo 写入 `CLR`（分别称为 *undomodify* 和 *redomodify* 记录）。这样做是为了处理重启期间的故障。如果故障中断了重启处理，`OLM` 可能会为给定的更新记录写入多条 `undomodify` 和 `redomodify` 记录。`OLM` 不会为 `CLR` 本身生成 `CLR`。在重启恢复期间，Encompass 和 `DB2` 会撤销 `CLR` 的更改，从而导致为 `CLR` 写入 `CLR`，并为前向处理或重启处理期间写入的给定记录写入多条相同的 `CLR`。在最坏情况下，重启期间反复发生故障时写入的日志记录数量会呈指数级增长。图 5 展示了 `ARIES` 如何避免此问题。`IMS` 在 undo 阶段忽略 `CLR`，因此不会为它们写入 `CLR`。最终结果是，由于多次故障，与其他系统一样，`IMS` 最终可能会为前向处理期间写入的给定记录多次写入相同的 `CLR`。在最坏情况下，`IMS` 和 `OLM` 写入的日志记录数量呈线性增长。由于采用 `force` 策略，`IMS` 仅在介质恢复期间需要重做 `CLR` 的更新。

*日志记录内容（Log record contents）。* 由于采用 `no-steal` 策略，`IMS` FP 仅写入 redo 信息（即记录的后像）。如前所述，`IMS` 采用值（或状态）日志记录和物理（即字节范围）锁（见 [76]）。`IMS` FF 同时记录 undo 信息和 redo 信息。由于 `IMS` 不撤销 `CLR` 的更新，`CLR` 只需包含 redo 信息。为了提供 XRF `hot-standby` 支持，`IMS` 在其日志记录中包含了足够的信息，以便备份系统跟踪被更新对象的锁名称。`IMS` FP 还记录被修改页面所占缓冲区的地址。此信息用于备份接管或重启恢复期间，以减少 `DEDB` 更新的 redo 工作量。Encompass 和 `VLM` 也记录被更新记录的完整 undo 和 redo 信息。`DB2` 和 `NonStop SQL` 仅记录被更新字段的前像和后像。`OLM` 记录更新操作的描述。Encompass 和 `DB2` 的 `CLR` 需要同时包含 redo 和 undo 信息，因为它们的 `CLR` 可能会被撤销。`OLM` 定期记录每个对象的操作一致*快照（snapshot）*。`OLM` 的 `undomodify` 和 `redomodify` 记录不包含 redo 或 undo 信息，仅包含对应 `modify` 记录的 `LSN`。但 `OLM` 的 `modify`、`redomodify` 和 `undomodify` 记录还包含一个页映射（page map），用于指定被修改对象的各部分所在的页面集合。

*页面开销（Page overhead）。* Encompass 和 `NonStop SQL` 在每个页面上使用一个 `LSN` 来跟踪页面状态。`VLM` 不使用 `LSN`，而 `OLM` 使用一个 `LSN`。`DB2` 使用一个 `LSN`，`IMS` FF 不使用 `LSN`。`IMS` FF 和 `VLM` 不使用 `LSN` 来获知页面的精确状态并不会引起任何问题，因为 `IMS` 和 `VLM` 具有值日志记录和物理锁的特性。重做已经存在的更新或撤销不存在的更新都是可接受的。`IMS` FP 在 `DEDB` 页面中使用一个字段作为版本号，以在所有数据共享系统均发生故障后正确处理 redo [67]。当 `DB2` 将索引叶子页划分为微页时，除了整个页面的一个 `LSN` 外，它还会为每个微页使用一个 `LSN`。

*重启恢复期间的日志扫描遍数（Log passes during restart recovery）。* Encompass 和 `NonStop SQL` 执行两遍扫描（redo，然后 undo），而 `DB2` 执行三遍扫描（analysis、redo，然后 undo——见图 6）。Encompass 和 `NonStop SQL` 从倒数第二个成功 `checkpoint` 的开头开始 redo 扫描。由于缓冲管理策略要求脏页在变脏后的两个检查点内写入磁盘，因此这样做就已足够。它们似乎也在执行 undo 阶段之前重复历史。但在主系统发生故障、备份系统接管时，它们似乎并不重复历史 [4]。在 `hot-standby` 接管的情况下，首先为 loser 的更新重新获取锁，然后与新事务的处理并行执行 loser 的回滚。每个 loser 事务使用一个独立进程进行回滚，以获得并行性。`DB2` 从某个位置开始其 redo 扫描，该位置由最后一次成功 `checkpoint` 中记录的信息（经分析阶段修改后）确定。如前所述，`DB2` 执行选择性 redo（见第 10.1 节）。

`VLM` 执行一遍反向扫描，而 `OLM` 执行三遍扫描（analysis、undo，然后 redo）。在 `OLM` 和 `VLM` 的扫描过程中需要维护许多列表。`OLM` 的 `undomodify` 和 `redomodify` 日志记录仅用于修改这些列表，不同于其他系统中写入的 `CLR`。在 `VLM` 中，这一遍反向扫描用于撤销非易失性存储上未提交的更改，同时也用于重做缺失的已提交更改。在这些操作期间不写入日志记录。在 `OLM` 中，在 undo 阶段，对于要恢复的每个对象，如果非易失性存储上不存在该对象的操作一致版本，则从快照日志记录中恢复对象快照，以便从对象的一致版本出发：(1) 在 undo 阶段的剩余部分，可以逻辑地撤销任何位于快照日志记录之前的待撤销更新；(2) 在 redo 阶段，可以逻辑地重做任何位于快照记录之后的已提交或 `in-doubt` 更新（仅 `modify` 记录）。这类似于 [16, 78] 中使用单独日志执行的影子页机制——区别在于用对象级检查点取代了数据库级检查点，并使用单个日志而非两个日志。

`IMS` 首先从故障前最近一次成功 `checkpoint` 中接收 `MSDB` 内容的文件重新加载 `MSDBs`。包含在检查点记录中的脏 `DEDB` 缓冲区也会重新加载到与之前相同的缓冲区中。这意味着在故障重启期间，缓冲区的数量不能更改。然后，它对日志执行一次前向扫描（见图 6）。在该遍扫描中，它按事务在内存中累积日志记录，并在必要时重做已完成事务的 FP 更新。使用多个进程并行重做 `DEDB` 更新。就 FP 而言，只需关注故障前最后一次 `checkpoint` 开始之后的更新。在该遍扫描结束时，使用一个事务一个进程的方式，并行撤销进行中事务的 FF 更新（使用内存中的日志记录）。如果为某个事务的日志记录分配的内存空间不足，则在该事务回滚期间将执行反向日志扫描以获取所需的记录。在 XRF 环境中，当 `hot-standby` 的 `IMS` 接管时，对 loser 事务的处理方式与 Tandem 的做法类似，即回滚与新事务处理并行执行。

*重启期间的页面强制刷盘（Page forces during restart）。* `OLM`、`VLM` 和 `DB2` 在重启结束时强制刷写所有脏页。关于 Encompass 和 `NonStop SQL` 的此项信息尚不可得。

*重启检查点（Restart checkpoints）。* `IMS`、`DB2`、`OLM` 和 `VLM` 仅在重启恢复结束时执行一次 `checkpoint`。关于 Encompass 和 `NonStop SQL` 的此项信息尚不可得。

*对数据的限制（Restrictions on data）。* Encompass 和 `NonStop SQL` 要求每条记录都具有唯一键。该唯一键用于确保：如果尝试撤销一个从未应用到数据非易失性存储上的已记录操作，系统能够意识到这一点并使撤销失败。换言之，操作的幂等性是通过唯一键实现的。`IMS` 实际上执行的是字节范围锁和日志记录，因此不允许记录在页面内自由移动。这会导致碎片化以及空闲空间的低效利用。`IMS` 对 FP 数据还施加了一些额外限制。`VLM` 要求对象的表示被划分为定长（小于一页大小）、不可重定位的量子（quanta）。这些限制的后果与 `IMS` 的类似。

[2, 26, 56] 没有讨论系统故障恢复，而 [33] 的理论没有包含语义丰富的锁模式（即操作日志记录）。在本文的其他章节中，我们已经指出了文献中提出的其他一些方法所存在的问题。

## 12. ARIES 的属性（ATTRIBUTES OF ARIES）

`ARIES` 对数据或其模型做出的假设极少，并且相比其他恢复方法具有多项优势。虽然 `ARIES` 很简洁，但它拥有若干有趣且有用的属性。这些属性中的大多数都已在上一节总结的一个或多个现有或拟议系统中得到验证。然而，据我们所知，没有任何一个拟议的或真实的系统同时拥有所有这些属性。`ARIES` 的一些属性包括：

(1) *支持细于页的并发控制和多粒度锁。* `ARIES` 以统一的方式支持页级锁和记录级锁。恢复不受锁粒度的影响。可以根据预期的数据争用情况选择合适的锁粒度。它还允许对同一对象（例如表空间）使用多粒度锁（例如记录级、表级和表空间级）。也可以使用锁之外的并发控制方案（例如 [2] 的方案）。

(2) *重启和正常处理期间灵活的缓冲区管理。* 只要遵循 write-ahead logging（`WAL`）协议，缓冲管理器就可以自由使用任何页面替换策略。特别是，未完成事务的脏页可以在这些事务提交之前写入非易失性存储（`steal` 策略）。此外，也不要求事务脏化的所有页面在允许事务提交之前都写回非易失性存储（即 `no-force` 策略）。这些属性降低了对缓冲存储的需求，并减少了涉及频繁更新（*hot-spot*，热点）页面的 I/O。`ARIES` 并不排除使用延迟更新和提交时强制刷盘策略并从中受益的可能性。`ARIES` 在这些方面非常灵活。

(3) *极小的空间开销——每页仅一个 `LSN`。* 该方案的永久空间开销（不包括日志）仅限于每个页面上用于存储该页面最后一次已记录操作之 `LSN` 的存储空间。页面的 `LSN` 是一个单调递增的值。

(4) *无需对数据施加限制来保证已记录操作 redo 或 undo 的幂等性。* 对数据在唯一键等方面没有任何限制。记录可以是变长的。为了进行垃圾回收，数据可以在页面内移动。由于使用每页上的 `LSN` 来确定操作是否应该重做，因此确保了操作的幂等性。

(5) *撤销某次更新时采取的动作不必是原始更新动作的精确逆操作。* 由于在 undo 期间会写入 `CLR`，因此原始操作的逆操作与 undo 期间实际必须执行的操作之间的任何差异都可以记录在 `CLR` 中。一个逆操作可能不正确的例子涉及维护在空间映射页中的空闲空间信息（例如至少 10% 空闲、20% 空闲）。由于使用了细于页粒度的锁，事务最初更新页面时可能没有发生空闲空间信息变化，但在撤销该原始更改期间，由于其他事务的介入更新活动，可能会发生空闲空间信息变化（从 20% 空闲变为 10% 空闲）（见第 10.3 节）。

该属性在基于哈希的存储方法和索引管理方面的其他好处可以在 [59, 62] 中找到。

(6) *支持操作日志记录和新颖的锁模式。* 对页面所做的更改可以以逻辑方式记录。不需要记录整个对象的 undo 信息和 redo 信息，只需记录被更改的字段就足够了。由于历史会被重复，对于递增或递减之类的操作，不需要记录字段的前像和后像；只需记录操作类型以及递减或递增的数量就足够了。垃圾回收操作以及对该页面某些字段（例如空闲空间量）的更改不需要记录日志。可以支持基于可交换性（commutativity）和其他操作属性的新颖锁模式 [2, 26, 88]。

(7) *甚至兼容仅 redo（redo-only）和仅 undo（undo-only）记录。* 虽然有时将一次更新的 undo 和 redo 信息包含在同一条日志记录中可能很高效（仅调用一次日志组件），但在其他时候，将信息记录在两条不同的记录中可能更高效（可以从原始数据构造 undo 记录，然后在数据记录上就地执行更新后，从更新后的数据构造 redo 记录），或者出于必要性（由于日志记录大小限制）而必须这样做。`ARIES` 可以处理这两种情况。在这些条件下，undo 记录必须在 redo 记录之前记录日志。

(8) *支持事务的部分回滚和完全回滚。* 除了允许完全回滚事务外，`ARIES` 还允许建立保存点（savepoints）并将事务部分回滚到这些保存点。如果不支持部分回滚，即使是逻辑上可恢复的错误（例如唯一键冲突、分布式数据库系统中过期的缓存目录信息）也需要完全回滚，并导致工作浪费。

(9) *支持跨越多个页面的对象。* 对象可以跨越多个页面（例如，由可能分散在多个页面上的多个段组成的 `IMS` “记录”）。修改对象时，如果为该更新影响的每个页面都写入日志记录，`ARIES` 就能正常工作。`ARIES` 本身不对多页对象做任何特殊处理。

(10) *允许随时从操作系统获取文件或向操作系统归还文件。* `ARIES` 提供了动态且永久地向操作系统归还文件的灵活性（实现该技术的详细描述见 [19]）。此类操作被视为不可撤销的操作。这并不妨碍将同一个文件重新分配给数据库系统。对象（表空间等）与文件之间的映射不需要像 System R 中那样静态定义。

(11) *即使整个事务被回滚，事务中的某些动作也可以被提交。* 这是指使用 `dummy CLR` 概念来实现嵌套顶层操作（nested top actions）的技术。文件扩展已被作为可受益于此的示例情形。该技术在基于哈希的存储方法和索引管理方面的其他应用可以在 [59, 62] 中找到。

(12) *高效的检查点（包括重启恢复期间）。* 通过支持 `fuzzy checkpoint`，`ARIES` 使执行检查点成为一项高效操作。即使更新活动和日志记录正在并发进行，也可以执行检查点。允许在重启处理期间也执行检查点，有助于减少重启恢复期间发生故障的影响。检查点期间写入的 `dirty_pages` 信息有助于减少在 redo 阶段从非易失性存储读取的页面数量。

(13) *支持前向处理和/或回滚中的多个事务同时访问同一页面。* 由于许多事务可以同时在给定页面上进行前向处理或回滚，因此所支持的并发访问级别可能相当高。除了在任何时刻对页面进行物理修改或检查时必须执行的短暂闩锁（latching）外，无论是在前向处理还是在回滚期间，正在回滚的事务都不会以任何异常方式相互影响。

(14) *事务回滚期间无需加锁且无死锁。* 由于事务回滚期间不需要加锁，因此涉及正在回滚的事务时不会发生死锁。在回滚期间避免加锁不仅简化了回滚逻辑，还简化了死锁检测器逻辑。死锁检测器无需担心在发生死锁时错误地选择正在回滚的事务作为牺牲品（对比 System R 和 `R*` [31, 49, 64]）。

(15) *即使在反复故障或嵌套回滚的情况下，重启期间的日志量仍然有界。* 即使重启期间反复发生故障，写入的 `CLR` 数量也不受影响。在部分回滚嵌套时也是如此。写入的日志记录数量将与正常处理期间事务回滚时写入的数量相同。后者是一个固定数量，通常等于事务前向处理期间写入的可撤销记录的数量。在重启的 redo 阶段不写入日志记录。

(16) *允许利用并行性和选择性/延迟处理来加快重启速度。* 可以通过不在处理相应日志记录时同步地逐个执行所有所需 I/O 来加快重启速度。`ARIES` 允许尽早识别需要恢复的页面，并发起异步并行 I/O 来读取这些页面。在 redo 阶段将页面读入内存时，可以并发地处理这些页面。undo 并行性要求由单个进程完整处理给定事务。部分重启处理可以推迟，以加快重启速度或适应脱机设备。如果需要，loser 事务的 undo 可以与新事务的处理并行执行。

(17) *支持用于介质恢复的模糊映像拷贝（归档转储，archive dumping）。* 介质恢复和数据的映像拷贝得到了非常高效的支持。为了利用设备几何特性，实际的拷贝动作甚至可以在事务系统外部执行（即不经过缓冲池）。即使事务系统正在访问和修改被拷贝的信息，也可以进行此操作。在介质恢复期间，只需对日志进行一次前向遍历。

(18) *系统重启后可继续执行 loser 事务。* 由于 `ARIES` 会重复历史并支持保存点概念，因此在 undo 阶段，我们可以不完全回滚 loser 事务，而是仅将每个 loser 回滚到其最新的保存点。必须获取锁以保护该事务未提交且未撤销的更新。之后，我们可以通过在特殊入口点调用其应用程序，并传入关于要从哪个保存点恢复执行的足够信息来恢复该事务。

(19) *重启或介质恢复期间只需对日志进行一次反向遍历。* 在介质恢复和重启恢复期间，对日志进行一次反向遍历就足够了。如果日志的一部分可能存储在磁带等慢速介质上，这一点尤为重要。

(20) *补偿日志记录中只需 redo 信息。* 由于补偿记录永远不会被撤销，它们只需包含 redo 信息。因此，平均而言，事务回滚期间消耗的日志空间量将是该事务前向处理期间所消耗空间的一半。

(21) *支持分布式事务。* `ARIES` 兼容分布式事务。给定站点是协调者（coordinator）还是参与者（subordinate）站点对 `ARIES` 没有影响。

(22) *事务回滚期间可提前释放锁，并支持使用部分回滚解决死锁。* 由于 `ARIES` 从不撤销 `CLR`，并且从不止一次撤销特定的非 `CLR`，因此在（部分）回滚期间，当事务对特定对象的最首次更新被撤销并为其写入 `CLR` 后，系统可以释放该对象上的锁。这使得可以考虑使用部分回滚来解决死锁。

应当指出，`ARIES` 并不妨碍在数据的选定部分上使用 `shadow page` 技术，以避免仅记录 undo 信息，或同时避免记录 undo 和 redo 信息。这在处理长字段（long fields）时可能很有用，`OS/2 Extended Edition` Database Manager 中的情况正是如此。在这种情况下，对于此类数据，修改后的页面必须在提交之前强制刷入非易失性存储。能否支持介质恢复和部分回滚，将取决于记录了哪些日志以及对哪些更新执行了影子页操作。

## 13. 总结（SUMMARY）

在本文中，我们提出了 `ARIES` 恢复方法，并展示了为什么 System R 的某些恢复范式在 `WAL` 环境中是不合适的。我们讨论了在构建和运行一个*工业级（industrial-strength）*事务处理系统时非常重要的各种特性。我们还探讨了有关操作日志记录、细粒度锁、空间管理和灵活恢复的若干问题。简而言之，`ARIES` 通过按页记录所有更新、在每个页面上使用一个 `LSN` 跟踪页面状态、在重启恢复期间先重复历史再撤销 loser 事务，以及将 `CLR` 链接到它们所补偿日志记录的前驱，达成了我们设定的目标。`ARIES` 的应用不仅限于数据库领域。它还可以用于实现持久化面向对象语言、可恢复文件系统以及基于事务的操作系统。事实上，它已被用于 `QuickSilver` 分布式操作系统 [40] 以及一个旨在辅助将工作站数据备份到主机上的系统 [44]。

在本节中，我们总结 `ARIES` 的哪些特定特性带来了为我们提供灵活性和效率的具体属性。

精确地重复历史（这反过来意味着使用 `LSN` 并在 undo 期间写入 `CLR`），无论是否使用 `UndoNxtLSN` 字段链接 `CLR`，都允许以下特性：

(1) 支持记录级锁，并允许在页面内移动记录以避免存储碎片，而无需对被移动的记录加锁，也无需记录移动操作。

(2) 每个页面仅使用一个状态变量，即日志序列号（`LSN`）。

(3) 一旦某个事务提交，即可重用该事务释放的存储空间供同一事务的后续操作或其他事务的操作使用，从而保持记录的聚集性并高效利用存储空间。

(4) 允许事务前向处理期间最初执行的操作的逆操作，不同于在撤销该原始操作时执行的动作（例如，空间映射页中的空闲空间类别变化）。也就是说，使具有恢复独立性的逻辑 undo 成为可能。

(5) 多个事务可以在同一页面上与前向进行的事务并发地执行 undo。

(6) 每个页面都可以独立于其他页面或与事务状态相关的日志记录进行恢复，尤其是在介质恢复期间。

(7) 如有必要，可以继续执行在系统故障时刻正在进行中的事务。

(8) 支持选择性或延迟重启，以及与新事务处理并发地撤销 loser 事务，以提高数据可用性。

(9) 支持事务的部分回滚。

(10) 支持页面内更改的操作日志记录和逻辑日志记录。例如，可以记录递减和递增操作，而不必记录被修改数据的前像和后像。

在同样遵循重复历史协议的前提下，使用 `UndoNxtLSN` 字段将 `CLR` 链接到前向处理期间写入的日志记录，允许以下特性：

(1) 避免撤销 `CLR` 的动作，从而避免为 `CLR` 写入 `CLR`。这也使得没有必要在 `CLR` 中存储 undo 信息。

(2) 避免对前向处理期间写入的同一条日志记录执行多次撤销。

(3) 在回滚事务时，一旦对某个对象的所有更新都已撤销，即可释放该对象上的锁。这在回滚长事务或通过部分回滚牺牲品来解决死锁时可能很重要。

(4) 无需像 System R 那样采取修补日志（patching the log）等特殊动作即可处理部分回滚。

(5) 如有必要，通过嵌套顶层操作（nested top actions）将事务进行的某些更改永久化，而无论事务本身随后是回滚还是提交。

在重复历史之前执行分析阶段（analysis pass），允许以下特性：

(1) 可以在恢复的 redo 和 undo 阶段中的任意时刻执行 `checkpoint`。

(2) 可以动态地将文件归还给操作系统，从而允许数据库对象与文件之间的动态绑定。

(3) 可以与用户数据的恢复并发地恢复与文件相关的信息，而无需对前者进行特殊处理。

(4) 可以识别可能需要 redo 的页面，以便甚至在 redo 阶段开始之前就可以为它们发起异步并行 I/O。

(5) 可以通过在注意到（例如）某些空页已被释放后将这些页面从 `dirty_pages` 表中删除，利用机会避免对这些页面执行 redo。

(6) 可以利用机会避免在 redo 期间读取某些页面，例如，在脏页写入非易失性存储后写入 `end_write` 记录，并在遇到 `end_write` 记录时从 `dirty_pages` 表中删除这些页面。

(7) 可以识别处于 `in-doubt` 和 `in-progress` 状态的事务，以便在 redo 阶段为它们重新获取锁，从而支持选择性或延迟重启、重启后继续执行 loser 事务，以及与新事务处理并行执行 loser 事务的 undo。

### 13.1 实现与扩展（Implementations and Extensions）

`ARIES` 构成了 IBM 研究原型系统 Starburst [87] 和 `QuickSilver` [40]、威斯康星大学的 EXODUS 和 Gamma 数据库机 [20]，以及 IBM 产品 `OS/2 Extended Edition` Database Manager [7] 和 Workstation Data Save Facility/VM [44] 中所使用的恢复算法的基础。`ARIES` 的一项特性——即*重复历史（repeating history）*——已在 `DB2` Version 2 Release 1 中实现，用于利用嵌套顶层操作的概念来支持分段表空间（segmented tablespaces）。[98] 报告了一项关于 `ARIES` 性能的仿真研究。该研究的以下结论值得注意：“仿真结果表明，`ARIES` 恢复方法在从由长检查点间隔引起的故障中提供快速恢复方面取得了成功；对页 `LSN`、日志 `LSN` 和 `RecLSN` 的高效利用避免了不必要地重做更新，并巧妙地降低了实际恢复负载。此外，并发控制和恢复算法给事务带来的开销非常低，这一点可以从平均事务响应时间与事务在永不发生故障的系统中单独运行的平均持续时间之间微乎其微的差异得到印证。这一观察结果也证明了该恢复方法与通过细粒度锁实现的并发控制配合良好，这是一个重要的优点。”

我们已扩展 `ARIES`，使其能在嵌套事务模型（见 [70, 85]）的上下文中工作。基于 `ARIES`，我们开发了名为 `ARIES/KVL`、`ARIES/IM` 和 `ARIES/LHS` 的新方法，以便高效地为 B+-树索引 [57, 62] 和基于哈希的存储结构 [59] 提供高并发性和恢复能力。我们还扩展了 `ARIES` 以限制为 loser 事务执行重复历史的量 [69]。我们基于 `ARIES` 为 N 路数据共享（即共享磁盘）环境设计了并发控制和恢复算法 [65, 66, 67, 68]。`Commit_LSN`（一种利用每个页面中存在的 `page_LSN` 来减少加锁、闩锁和谓词重新求值开销并提高并发性的方法）已在 [54, 58, 60] 中提出。尽管消息是事务处理的重要组成部分，但我们在本文中未讨论消息日志记录和恢复。

## ACKNOWLEDGMENTS
We
have
benefited
immensely
from
the
work
that
was
performed
in
the
System
R project
and
in
the
DB2
and
IMS
product
groups.
We
have
learned
valuable
lessons
by
looking
at the
experiences
with
those
systems.
Access
to
the
source
code
and
internal
documents
of those
systems
was
very
helpful.
The
Starburst
project
gave
us
the
opportunity
to
begin
from
scratch
and
design
some
of the
fundamental
algorithms
of a transaction
system,
taking
into
account
experiences
with
the
prior
systems.
We
would
like
to
acknowl-
edge
the
contributions
of
the
designers
of
the
other
systems.
We
would
also
like
to
thank
our
colleagues
in
the
research
and
product
groups
that
have
adopted
our
research
results.
Our
thanks
also
go to
Klaus
Kuespert,
Brian
Oki,
Erhard
Rahm,
Andreas
Reuter,
Pat
Selinger,
Dennis
Shasha,
and
Irv
Traiger
for
their
detailed
comments
on the
paper.
## REFERENCES
1. BAKER, J., CRUS, R., AND HADERLE, D.
Method
for assuring
atomicity
of multi-row
update
operations
in a database
system.
U.S.
Patent
4,498,145,
IBM,
Feb.
19S5.
2. BADRINATH, B. R., AND RAMAMRITHAM, K.
Semantics-based
concurrency
control:
Beyond
commutativity.
In
Proceedings
3rd
IEEE
International
Conference
on
Data
Engineering
(Feb.
1987).
3. BERNSTEIN, P., HADZILACOS, V.,
AND GOODMAN, N.
Concurrency
Control
and
Recovery
in
Database
Systems.
Addison-Wesley,
Reading,
Mass.,
1987.
4. BORR, A.
Robustness
to crash
in
a distributed
database:
A
non-shared-memory
multi-
processor
approach.
In
Proceedings
10th
International
Conference
on Very
Large
Data
Bases
(Singapore,
Aug.
1984).
5. CHAMBERLAIN,D., GILBERT, A., AND YOST, R.
A history
of System R and SQL)Data
System.
In
Proceedings
7th
International
Conference
on
Very
Large
Data
Bases
(Cannes,
Sept.
1981).
6. CHANG, A.,
AND MERGEN, M.
801 storage:
Architecture
and programming.
ACM Trans.
Comput. Syst., 6, 1 (Feb.
1988), 28-50.
7. CHANG, P. Y.,
AND MYRE, W.
W.
0S/2
EE
database
manager:
Overview
and
technical
highlights.
ZBM Syst. J. 27, 2 (198S).
8. COPELAND,
G.,
KHOSHAFIAN,
S.,
SMITH,
M.,
AND
VALDURIEZ,
P.
Buffering
schemes
for
permanent
data.
In
Proceedings
International
Conference
on
Data
Engineering
(Los Angeles,
Feb. 1986).
ACM Transactions
on Database Systems, Vol. 17, No. 1, March 1992.

158
.
C. Mohan
et al.
9.
CLARK, B. E., AND CORRTGAN,M. J.
Application
System/400
performance
characteristics.
IBM
S@.
J. 28, 3 (1989).
10. CHENG, J., LOOSELY, C., SHIBAMIYA, A.,
AND WORTHINGTON, P.
IBM
Database
2 perfor-
mance:
Design,
implementation,
and tuning.
IBM
Sy.st. J. 23,
2 (1984).
11. CRUS, R , HADERLE,
D.,
AND HERRON, H.
Method
for
managing
lock
escalation
in
a
multiprocessing,
multiprogramming
environment.
U.S.
Patent
4,716,528,
IBM,
Dec. 1987.
12. CRUS, R., MALKEMUS, T.,
AND PUTZOLU, G.
R.
Index
mini-pages
IBM
Tech.
Disclosure
Bull.
26,
4 (April
1983), 5460-5463.
13. CRUS, R., PUTZOLU, F., AND MORTENSON,J. A
Incremental
data base log image
copy
IBM
!l’ec~.Disclosure Bull.
25, 7B (Dec. 1982), 3730-3732.
14. CRUS, R., AND PUTZOLU, F.
Data
base allocation
table.
IBM
Tech.
Disclosure
Bull.
25,
7B
15.
16.
17.
18.
19.
20.
21.
22.
23.
24.
25.
26.
27.
28.
29.
30.
31.
32.
33.
34.
(Dec. 1982), 3722-2724.
CRUS, R.
Data
recovery
in IBM
Database2.
IBM
Syst.
J. 23,2(1984).
CURTIS,
R.
Informix-Turbo,
In
Proceedings
LZEECornpcon
Sprmg’88(Feb.
-March
l988),
DASGUPTA, P.,
LEBLANC,
R.,
JR.,
AND APPELBE, W.
The
Clouds
distributed
operating
system.
In
Proceedings
8th
International
Conference
on
Distributed
Computing
Systems
(San Jose, Calif.,
June
1988).
DATE, C.
AGuideto
INGRES.
Addison-Wesley,
Reading,
Mass.,
l987.
DEY, R., SHAN, M., AND TRAIGER, 1.
Method
fordropping
data
sets.
IBM
Tech.
Disclosure
Bull.
25, 11A (April
1983), 5453-5455.
DEWITT,
D.,
GHANDEHARIZADEH, S.,
SCHNEIDER, D.,
BRICKER,
A.,
HSIAO,
H.-I.,
AND
RASMUSSEN,R.
The Gamma
database
machine
project.
IEEE
Trans.
Knowledge
Data
Eng.
2, 1 (March
1990).
DELORME, D., HOLM, M., LEE, W., PASSE, P., RICARD, G., TIMMS, G., JR., AND YOUNGREN, L.
Database
index journaling
for enhanced
recovery.
U.S.
Patent
4,819,156,
IBM,
April
1989
DIXON, G. N., BARRINGTON,G. D., SHRIVASTAVA, S., AND WHEATER, S. M.
The treatment
of
persistent
objects in Arjuna.
Comput.
J. 32,
4 (1989).
DUCHAMP, D.
Transaction
management.
Ph.D.
dissertation,
Tech.
Rep.
CMU-CS-88-192,
Carnegie-Mellon
Univ.,
Dec. 1988,
EFFEUSBERG, W.,
AND HAERDER, T.
Principles
of
database
buffer
management,
ACM
Trans.
Database
Syst.
9, 4 (Dec.
1984).
ELHARDT, K , AND BAYER, R.
A database
cache for high
performance
and fast
restart
in
database
systems.
ACM Tram
Database Syst. 9, 4 (Dec. 1984).
FEKETE, A.,
LYNCH, N.,
MERRITT, M.,
AND WEIHL,
W.
Commutativity-based
locking
for
nested transactions.
Tech. Rep. MIT/LCS/TM-370.b,
MIT,
July
1989,
FOSSUM, B
Data
base integrity
as provided
for by
a particular
data
base management
system.
In
Data
Base
Management,
J. W. Klimbie
and K. L. Koffeman,
Eds., North-Holland,
Amsterdam,
1974.
GAWLICK, D., AND KINKADE,
D.
Varieties
of concurrency
control
in
IMS/VS
Fast
Path.
IEEE
Database
Eng.
8, 2 (June
1985).
GARZA, J., AND KIM, W.
Transaction
management
in an object-oriented
database
system.
In
Proceedings
ACM-SIGMOD
International
Conference
on Management
of Data
(Chicago,
June
1988).
GHEITH, A.,
AND SCHWAN, K.
CHAOS’%
Support
for
real-time
atomic
transactions.
In
Proceedings
19th
International
Symposium
on
Fault-Tolerant
Computing
(Chicago,
June
1989).
GRAY, J., MCJONES, P., BLASGEN, M.,
LINDSAY, B., LORIE, R., PRICE, T., PUTZOLU, F., AND
TRAIGER, I.
The
recovery
manager
of the
System
R database
manager.
ACM
Comput.
Suru.
13,
2 (June
1981).
GRAY, J.
Notes
on data
base
operating
systems.
In
Operating
Systems–An
Aduanced
Course,
R. Bayer,
R. Graham,
and G. Seegmuller,
Eds.,
LNCS
Vol.
60, Springer-Verlag,
New York,
1978.
HADZILACOS, V,
A theory
of reliability
m database
systems.
J.
ACM
35, 1 (Jan.
1988),
121-145.
HAERDER, T.
Handling
hot
spot
data
in
DB-sharing
systems.
Inf
S.yst.
13,
2
(1988),
155-166.
ACM Transactions
on Database Systems, Vol.
17, No. 1, March
1992

ARIES: A Transaction
Recovery Method
.
159
35.
HADERLE, D., AND JACKSON, R.
IBM
Database
2 overview.
IBM
Syst.
J. 23,
2 (1984).
36.
HAERDER, T.,
AND REUTER, A.
Principles
of transaction
oriented
database
recovery–A
taxonomy.
ACM CornPUt.Sure. 15, 4 (Dec.
1983).
37. HELLAND, P.
The TMF
application
programming
interface:
Program
to program
communi-
cation,
transactions,
and concurrency
in the Tandem
NonStop
system.
Tandem
Tech.
Rep.
TR89.3,
Tandem
Computers,
Feb. 1989.
38. HERLIHY,
M.,
AND WEIHL,
W.
Hybrid
concurrency
control
for
abstract
data
types.
In
Proceedings
7th
ACM
SIGAC’T-SIGMOD-SIGART
Symposium
on
Principles
of
Database
Systems
(Austin,
Tex., March
1988).
39. HERLIHY,
M.,
AND
WING,
J.
M.
Avalon:
Language
support
for
reliable
distributed
systems.
In
Proceedings
17th
International
Symposium
on
Fault-Tolerant
Computing
(Pittsburgh,
Pa., July
1987).
40. HASKIN, R., MALACHI,
Y.,
SAWDON, W.,
AND CHAN, G.
Recovery
management
in
Quick-
Silver.
ACM !/’runs. Comput. Syst. 6, 1 (Feb.
1988), 82-108.
41. IMS/
VS
Version
1 Release
3 Recovery/Restart.
Dec. GG24-1652,
IBM,
April
1984.
42.
IMS/
VS
Version
2 Application
Programming.
Dec. SC26-4178,
IBM,
March
1986.
43. IMS/
VS Extended
Recovery
Facility
(XRF):
Technical
Reference.
Dec.
GG24-3153,
IBM,
April
1987.
44. IBM
Workstation Data
Save
Facility
/ VM:
General
Information.
Dec.
GH24-5232,
IBM,
1990.
45. KORTH, H.
Locking
primitives
in a database
system.
JACM 30, 1 (Jan.
1983), 55-79.
46. LUM, V.,
DADAM, P.,
ERBE, R.,
GUENAUER, J.,
PISTOR, P., WALCH, G., WERNER, H.,
AND
WOODFILL, J.
Design
of an integrated
DBMS
to support
advanced
applications.
In
Pro-
ceedings
International
Conference
on Foundations
of Data
Organization
(Kyoto,
May
1985).
47. LEVINE, F., AND MOHAN, C.
Method
for concurrent
record
access, insertion,
deletion
and
alteration
using
an index
tree.
U.S.
Patent
4,914,569,
IBM,
April
1990.
48. LEWIS, R.
Z.
ZMS Program
Isolation
Locking.
Dec.
GG66-3193,
IBM
Dallas
Systems
Center,
Dec. 1990.
49. LINDSAY, B., HAAS, L., MOHAN, C., WILMS, P., AND YOST, R.
Computation
and communica-
tion
in R*: A distributed
database
manager.
ACM Trans. Comput. Syst. 2, 1 (Feb.
1984).
Also in
Proceedings
9th
ACM
Symposium
on Operating
Systems
Principles
(Bretton
Woods,
Oct. 1983). Also
available
as IBM
Res. Rep. RJ3740,
San Jose, Calif.,
Jan.
1983.
50. LINDSAY, B., MOHAN, C., AND PIRAHESH, H.
Method
for reserving
space needed for “roll-
back”
actions.
IBM
Tech.
Disclosure
Bull.
29,
6 (Nov.
1986).
51.
LISKOV, B.,
AND SCHEIFLER, R.
Guardians
and
actions:
Linguistic
support
for
robust,
distributed
programs.
ACM Trans. Program. Lang. Syst. 5, 3 (July
1983).
52. LINDSAY, B., SELINGER, P., GALTIERL C., GRAY, J., LORIE, R., PUTZOLU, F., TRAIGER, I., AND
WADE, B.
Notes
on distributed
databases.
IBM
Res. Rep. RJ2571,
San Jose, Calif.,
July
1979.
53. MCGEE, W. C.
The information
management
syste]m IMS/VS—Part
II:
Data
base facili-
ties; Part
V: Transaction
processing
facilities.
IBM
Syst.
J. 16,
2 (1977).
54.
MOHAN, C., HADERLE, D., WANG, Y.,
AND CHENG, J.
Single
table
access using
multiple
indexes:
Optimization,
execution,
and
concurrency
control
techniques.
In
Proceedings
International
Conference
on
Extending
Data
Base
Technology
(Venice,
March
1990).
An
expanded
version
of this
paper
is available
as IBM
Res.
Rep.
RJ7341,
IBM
Almaden
Research
Center,
March
1990.
55. MOHAN, C., FUSSELL, D., AND SILBERSCHATZ,A.
Compatibility
and commutativity
of lock
modes.
Znf
Control
61, 1 (April
1984). Also
available
as IBM
Res. Rep. RJ3948,
San Jose,
Calif.,
July
1983.
56. MOSS, E.,
GRIFFETH, N.,
AND GRAHAM, M.
Abstraction
in
recovery
management.
In
Proceedings
ACM
SIGMOD
International
Conference
on Management
of Data
(Washington,
D. C., May
1986).
57. MOHAN, C.
ARIES /KVL:
A key-value
locking
method
for concurrency
control
of multiac-
tion
transactions
operating
on B-tree
indexes.
In
Proceedings
16th
International
Conference
on Very
Large
Data
Bases
(Brisbane,
Aug.
1990). Another
version
of this
paper
is available
as IBM
Res. Rep. RJ7008,
IBM
Almaden
Research
Center,
Sept.
1989.
ACM Transactions
on Database Systems, Vol. 17, No. 1, March 1992.

160
.
C. Mohan et al
58.
MOHAN, C.
Commit
-LSN:
A novel
and simple
method
for reducing
locking
and latching
in
transaction
processing
systems
In
Proceedings
16th
International
Conference
on Very
Large
Data
l?ases
(Brisbane,
Aug.
1990). Also available
as IBM
Res. Rep. RJ7344,
IBM
Almaden
Research
Center,
Feb. 1990.
59
MOHAN, C.
ARIES/LHS:
A concurrency
control
and recovery
method
using
write-ahead
logging
for linear
hashing
with
separators.
IBM
Res. Rep., IBM
Almaden
Research
Center,
Nov.
1990.
60. MOHAN, C.
A cost-effective
method
for providing
improved
data avadability
during
DBMS
restart
recovery
after
a failure
In
Proceedings
of the 4th
International
Workshop
on HLgh
Performance
Transachon
Systems
(Asilomar,
Calif.,
Sept. 1991). Also available
as IBM
Res.
Rep. RJ81 14, IBM
Almaden
Research
Center,
April
1991.
61. Moss,
E.,
LEBAN, B.,
AND CHRYSANTHIS, P.
Fine
grained
concurrency
for
the
database
cache. In
Proceedings
3rd
IEEE
International
Conference
on Data
Engineering
(Los Angeles,
Feb. 1987),
62. MOHAN, C., AND LEVINE, F.
ARIES/IM:
An efficient
and high
concurrency
index
manage-
ment
method
using
write-ahead
logging.
IBM
Res. Rep. RJ6846,
IBM
Almaden
Research
Center,
Aug.
1989.
63. MOHAN, C., AND LINDSAY, B.
Efficient
commit
protocols
for the tree of processes model
of
distributed
transactions.
In
Proceedings
2nd
ACM
SIGACT/
SIGOPS
Sympos~um
on Pri-
nciples of Distributed
Computing
(Montreal,
Aug.
1983).
Also
available
as IBM
Res. Rep.
RJ3881,
IBM
San Jose Research
Laboratory,
June
1983.
64. MOHAN, C., LINDSAY, B.,
AND OBERMARCK, R.
Transaction
management
in
the
R*
dk-
tributed
database
management
system.
ACM
Trans.
Database
Syst.
11,
4 (Dec.
1986).
65. MOHAN, C., ANn NARANG, I.
Recovery
and coherency-control
protocols
for fast intersystem
page transfer
and tine-granularity
locking
in a shared
disks
transaction
environment.
In
Proceedings
17th
International
Conference
on
Very
Large
Data
Bases
(Barcelona,
Sept.
1991).
A longer
version
is available
as IBM
Res. Rep.
RJ8017,
IBM
Almaden
Research
Center,
March
1991.
66. MOHAN, C.,
AND NARANG, I.
Efficient
locking
and
caching
of data
in
the
multisystem
shared
disks
transaction
environment.
In
proceedings
of
the
International
Conference
on
Extending
Database
Technology
(Vienna,
Mar.
1992).
Also
available
as IBM
Res.
Rep.
RJ8301,
IBM
Almaden
Research
Center,
Aug.
1991.
67. MOHAN,
C.,
NARANG, I.,
AND PALMER, J.
A
case
study
of
problems
in
migrating
to
distributed
computing:
Page recovery
using
multiple
logs in the shared
disks
environment.
IBM
Res. Rep. RJ7343,
IBM
Almaden
Research
Center,
March
1990.
68. MOHAN,
C.,
NARANG, I.,
SILEN,
S.
Solutions
to
hot
spot
problems
in
a shared
disks
transaction
environment.
In
proceedings
of the 4th
International
Workshop
on High
Perfor-
mance
Transaction
Systems
(Asilomar,
Calif.,
Sept.
1991). Also available
as IBM
Res
Rep.
8281, IBM
Almaden
Research
Center,
Aug.
1991.
69. MOHAN, C., AND PIRAHESH, H.
ARIES-RRH:
Restricted
repeating
of history
in the ARIES
transaction
recovery
method.
In
Proceedings
7th
International
Conference
on
Data
Engi-
neering
(Kobe,
April
1991).
Also
available
as IBM
Res.
Rep.
RJ7342,
IBM
Almaden
Research
Center,
Feb. 1990
70. MOHAN, C , AND ROTHERMEL, K.
Recovery
protocol
for
nested
transactions
using
write-
ahead logging.
IBM
Tech.
Dwclosure
Bull.
31,
4 (Sept
1988).
71. Moss,
E.
Checkpoint
and restart
in distributed
transaction
systems.
In
Proceedings
3rd
Symposium
on
Reliability
in
Dwtributed
Software
and
Database
Systems
(Clearwater
Beach,
Oct. 1983).
72. Moss,
E
Log-based
recovery
for
nested
transactions.
In
Proceedings
13th
International
Conference
on
Very
Large
Data
Bases
(Brighton,
Sept.
1987).
73. MOHAN, C., TIUEBER, K.,
AND OBERMARCK, R.
Algorithms
for the management
of remote
backup
databases
for disaster
recovery.
IBM
Res. Rep. RJ7885,
IBM
Almaden
Research
Center,
Nov.
1990.
74. NETT, E., KAISER, J., AND KROGER, R.
Providing
recoverability
in a transaction
oriented
distributed
operating
system.
In
Proceedings
6th
International
Conference
on
Distributed
Computing
Systems
(Cambridge,
May
1986).
ACM Transactions
on Database Systems, Vol.
17, No, 1, March
1992

ARIES: A Transaction
Recovery Method
.
161
75. NOE, J., KAISER, J., KROGER, R., AND NETT, E.
The commit/abort
problem
in type-specific
locking.
GMD
Tech. Rep. 267, GMD
mbH,
Sankt
Augustin,
Sept.
1987.
76. OBERMARCK, R.
IMS/VS
program
isolation
feature.
IBM
Res.
Rep.
RJ2879,
San
Jose,
Calif.,
July
1980.
77. O’NEILL,
P.
The
Escrow
transaction
method.
ACM
Trans.
Database
Syst.
11,
4
(Dec. 1986).
78.
ONG, K.
SYNAPSE
approach
to database
recovery.
In
Proceedings
3rd
ACM
SIGACT-
SIGMOD
Symposium
on Principles
of Database
Systems
(Waterloo,
April
1984).
79. PEINL, P., REUTER, A.,
AND SAMMER, H.
High
contention
in a stock trading
database:
A
case study.
In
Proceedings
ACM
SIGMOD
International
Conference
on Management
of Data
(Chicago,
June
1988).
80. PETERSON,R. J., AND STRICKLAND, J. P.
Log write-ahead
protocols
and IMS/VS
logging.
In
Proceedings
2nd
ACM SIGACT-SIGMOD
Symposium on Principles
of Database Systems
(Atlanta,
Ga., March
1983).
81. RENGARAJAN, T. K.,
SPIRO, P., AND WRIGHT, W.
“High
availability
mechanisms
of VAX
DBMS
software.
Digital
Tech. J. 8 (Feb.
1989).
82. REUTER, A.
A fast transaction-oriented
logging
scheme for UNDO
recovery.
IEEE Trans.
Softw. Eng.
SE-6,
4 (July
1980).
83. REUTER, A.
Concurrency
on high-traffic
data
elements.
In
Proceedings
ACM
SIGACT-
SIGMOD
Symposium
on Principles
of Database
Systems
(Los Angeles,
March
1982).
84. REUTER, A.
Performance
analysis
of recovery
techniques.
ACM Trans. Database Syst. 9,4
(Dec. 1984), 526-559.
85. ROTHERMEL, K.,
AND MOHAN, C.
ARIES/NT:
A recovery
method
based
on write-ahead
logging
fornested
transactions.
In
Proceedings
15th
International
Conference
on
Very
Large
Data
Bases
(Amsterdam,
Aug.
1989).
Alonger
version
ofthis
paper
is available
as IBM
Res. Rep. RJ6650,
lBMAlmaden
Research
Center,
Jan.
1989.
86. ROWE, L.,
AND STONEBRAKER, M.
The
commercial
INGRES
epilogue.
Ch.
3 in
The
ZN-
GRES
Papers,
Stonebraker,
M., Ed., Addson-Wesley,
Reading,
Mass.,
1986.
87. SCHWARZ, P.,
CHANG, W.,
FREYTAG, J.,
LOHMAN, G.,
MCPHERSON, J.,
MOHAN,
C.,
AND
PIRAHESH, H.
Extensibility
in the Starburst
database
system.
In
Proceedings
Workshop
on
Object-Oriented
Data
Base Systems
(Asilomar,
Sept.
1986). Also available
as IBM
Res. Rep.
RJ5311,
San Jose, Calif.,
Sept.
1986.
88. SCHWARZ,P.
Transactions
on typed objects. Ph.D.
dissertation,
Tech. Rep. CMU-CS-84-166,
Carnegie
Mellon
Univ.,
Dec. 1984.
89. SHASHA, D.,
AND GOODMAN, N.
Concurrent
search
structure
algorithms.
ACM
Trans.
Database
Syst.
13,
1 (March
1988).
90. SPECTOR,A.,
PAUSCH, R.,
AND BRUELL, G.
Came Lot: A
flexible,
distributed
transaction
processing
system.
In
Proceedings
IEEE
Compcon
Spring
’88 (San Francisco,
Calif.,
March
1988).
91. SPRATT, L.
The transaction
resolution
journal:
Extending
the before journal.
ACM
Oper.
Syst.
Rev.
19,
3 (July
1985).
92. STONEBRAKER, M.
The
design
of the
POSTGRES
storage
system.
In
Proceedings
13th
International
Conference
on
Very
Large
Data
Bases
(Brighton,
Sept.
1987).
93. STILLWELL, J. W.,
AND RADER, P. M.
IMSj
VS Version
1 Release
3 Fast Path
Notebook.
Dec. G320-0149-0, IBM,
Sept.
1984.
94. STRICKLAND, J., UHROWCZIK, P., AND WATTS, V.
IMS/VS:
An evolving
system.
IBM
Syst.
J. 21,
4 (1982).
95.
THE
TANDEM
DATABASE
GROUP.
NonStop
SQL:
A
distributed,
high-performance,
high-availability
implementation
of SQL.
In
Lecture
Notes
in
Computer
Science
Vol.
359,
D. Gawlick,
M. Haynie,
and A. Reuter,
Eds., Springer-Verlag,
New York,
1989.
96. TENG, J., AND GUMAER, R.
Managing
IBM
Database
2 buffers
to maximize
performance.
IBM
Syst.
J. 23,
2 (1984).
97.
TRAIGER, I.
Virtual
memory
management
for database
systems.
ACM
Oper.
Syst.
Rev. 16,
4 (Oct.
1982),
26-48.
98.
VURAL,
S.
A
simulation
study
for
the
performance
analysis
of the
ARIES
transaction
recovery
method.
M. SC. thesis,
Middle
East Technical
Univ.,
Ankara,
Feb. 1990.
ACM Transactions
on Database Systems, Vol. 17, No. 1, March 1992,

162
.
C. Mohan et al.
99
WATSON, C. T., AND ABERLE, G. F
System/38
machine
database
support.
In
IBM
Syst,
38/
Tech.
Deu.,
Dec. G580-0237, IBM
July
1980.
100. WEIKUM, G.
Principles
and realization
strategies
of multi-level
transaction
management.
ACM
Trans.
Database
Syst.
16, 1 (Mar.
1991).
101. WEINSTEIN, M.,
PAGE, T., JR , LNEZEY,
B., AND POPEK, G.
Transactions
and synchroniza-
tion
in a distributed
operating
system.
In
Proceedings
10th
ACM
Symposium
on
Operating
Systems
Principles
(Orcas Island,
Dec. 1985).
Received
January
1989; revised
November
1990; accepted April
1991
ACM TransactIons
on Database Systems, Vol.
17, No. 1, March
1992
