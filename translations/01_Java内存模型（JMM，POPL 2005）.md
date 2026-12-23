# The Java Memory Model

> Jeremy Manson, William Pugh, and Sarita V. Adve, POPL'05, January 12–14, 2005, Long Beach, California, USA. Copyright 2005 ACM 1-58113-830-X/05/0001 ...\$5.00.

**作者**：
Jeremy Manson, William Pugh
Department of Computer Science, University of Maryland, College Park, College Park, MD
`{jmanson, pugh}@cs.umd.edu`

Sarita V. Adve
Department of Computer Science, University of Illinois at Urbana-Champaign, Urbana-Champaign, IL
`sadve@cs.uiuc.edu`

> *注：Jeremy Manson 与 William Pugh 受 National Science Foundation 资助（CCR-9619808、ACI-9720199 和 CCR-0098162）以及 Sun Microsystems 捐赠支持；Sarita V. Adve 部分受 Alfred P. Sloan research fellowship 资助。*

## 摘要

本文描述了作为 Java 5.0 一部分而修订的新 Java memory model。该 model 规定了多线程程序的合法 behaviors；它定义了多线程 Java 程序的 semantics，并部分决定了 Java virtual machines 与 compilers 的合法实现。

新的 Java model 为正确同步的程序提供了一个简单的接口——它为 data-race-free 程序保证 sequential consistency。其新颖的贡献在于要求未正确同步程序的 behavior 必须受到一个明确定义的 causality 概念的约束。这一 causality 要求既足够强，以维护 Java 的 safety 与 security 性质；又足够弱，以允许标准的 compiler 与 hardware optimizations。据我们所知，其他 models 要么太弱（因为它们没有提供足够的 safety/security），要么太强（因为它们依赖于强版本的 data and control dependences，从而排除了某些标准的 compiler transformations）。

尽管当前 compilers 中的绝大多数做法都是合法的，但新 model 引入了显著的差异，并清晰地界定了合法 transformations 的边界。例如，control dependence 的普遍接受定义对 Java 来说是不正确的，基于它的 transformations 可能是无效的。

除了为 Java 提供官方的 memory model 之外，我们相信本文所描述的 model 也可以为其他目前缺乏明确定义的 models 的编程语言（如 C++ 和 C#）提供一个有用的基础。

**Categories and Subject Descriptors**: D.3.1 [Programming Languages]: Formal Definitions and Theory; D.3.0 [Programming Languages]: Standards; F.3.2 [Logics and Meanings of Programs]: Operational Semantics
**General Terms**: Design, Languages
**Keywords**: Concurrency, Java, Memory Model, Multithreading

## 1. 引言

多线程系统的 memory model 规定了程序中的 memory actions（例如 reads 和 writes）在程序员看来应该如何 execute，特别是每次对某个 memory location 的 read 可以返回哪个 value。任何允许对共享内存进行多线程访问的系统硬件或软件接口都需要一个 memory model。该 model 决定了系统（compiler、virtual machine 或 hardware）可以对在该接口上编写的程序应用的 transformations。例如，给定一个机器语言程序，针对机器语言/硬件接口的 memory model 将决定 hardware 可以执行的 optimizations。

对于像 Java 这样的高级编程语言，memory model 决定了 compiler 在生成 bytecode 时可以对程序应用的 transformations、virtual machine 在将 bytecode 编译为 native code 时可以应用的 transformations，以及 hardware 可以对 native code 执行的 optimizations。

该 model 也会影响程序员；它所允许（或禁止）的 transformations 决定了程序可能产生的 outcomes，而这又反过来决定了哪些线程间通信的 design patterns 是合法的。如果某种编程语言没有明确规范的 memory model，就不可能知道该语言中某个程序的合法结果是什么。例如，需要一个 memory model 来确定在特定语言中，double-checked locking [37] 的哪些变体（如果有的话）是有效的。

### 1.1 背景

在过去二十年中，针对硬件接口的 memory models 领域已经有了大量工作 [2, 3, 4, 12, 14, 17, 31, 40, 43]，但在编程语言层面却很少。编程语言带来了硬件世界中不会出现的两个挑战。第一，许多编程语言（如 Java）具有必须遵守的强 safety 与 security 性质。第二，compiler 执行全局且微妙分析以变换程序的能力本质上是无限的，而硬件系统在执行 optimizations 时往往采用较为受限的范围。

此前的工作 [33, 34] 表明，多线程 Java 最初的 semantics [18, §17] 存在严重问题。为了解决这些问题，Java memory model 最近经历了一次重大修订。新 model 现在为实现者提供了更大的灵活性，为“编写正确程序”的含义提供了清晰的概念，并为正确程序和错误程序都提供了清晰的 semantics。尽管这是一次根本性的改变，但它在很大程度上（虽然并非完全）与先前的良好编程实践以及现有的 JVM 实现和硬件保持一致。

memory model 必须在程序员的易用性与系统设计者的实现灵活性之间取得平衡。最容易理解的 model 是 sequential consistency [26]，它规定 memory actions 必须看起来像是在一个单一的 total order 中一次执行一个；给定 thread 的 actions 在这个 total order 中必须以它们在程序中出现的相同顺序（称为 program order）出现。

sequential consistency 本身对于高级语言程序员而言是否是一个合适的 model 仍存在争议：它确实让程序员更容易编写不使用显式 synchronization 的微妙而复杂的并发算法。不幸的是，这类算法经常被错误地设计或实现，有些人会认为几乎所有程序员都应该被劝阻不要编写微妙而复杂的 synchronization-free 并发算法。

sequential consistency 极大地限制了许多 compiler 和 hardware transformations 的使用。一般来说，sequential consistency 限制了对单个 thread 内任意一对 memory statements 的 reordering，即使这些 statements 之间不存在 data or control dependences（见 Figure 1）。这可能是一个严重的限制，因为许多重要的 optimizations 都涉及对 program statements 进行 reordering。甚至像 common subexpression elimination 和 redundant read elimination 这样无处不在的 optimizations 也可以被视为 reorderings：公共表达式的每次求值在概念上都被“移动”到了它第一次被求值的位置。在 sequentially consistent 的系统中，没有任何 compiler 或 processor reorderings 应当对程序员可见。

最近，硬件设计者开发了通过 speculatively reordering accesses 来缓解 sequential consistency 某些限制的技术 [16, 35]。只有当已知这些被重排序的 accesses 不会对程序员可见时，它们才会被 commit。也已经有人提出了用于确定何时 reordering 是安全的 compiler 技术 [38, 42]，但尚未在商业 compilers 中得到全面评估或实现。

克服 sequential consistency 限制的一个常见方法是使用 relaxed memory models，它们允许更多的 optimizations [12, 17, 19, 31, 40, 43]。其中许多 models 最初是由硬件 optimizations 推动的，并且使用诸如 buffers 和 caches 之类的底层系统属性来描述。通常，这些 models 很难用于推理，而且正如我们后面所展示的，它们也没有提供足够的实现灵活性。

为了同时实现编程简单性和实现灵活性，有人提出了称为 data-race-free models [2, 4, 6] 或 properly-labeled models [14, 15] 的替代 models。这种方法利用了这样一个观察：良好的编程实践要求程序是正确同步的（data-race-free）；data race 往往是 bug 的症状。data-race-free models 将正确程序形式化为那些 data-race-free 的程序，并为这些程序保证 sequential consistency 这种简单的 semantics。为了获得完全的实现灵活性，这些 models 不为包含 data races 的程序提供任何 guarantees。这种方法允许标准的 hardware 和 compiler optimizations，同时为按照广泛接受的实践编写的程序提供了一个简单的 model。

**Figure 1: A Violation of Sequential Consistency（违反 Sequential Consistency 的示例）**

初始状态：`x == y == 0`

| Thread 1 | Thread 2 |
| --- | --- |
| `1: r2 = x;` | `3: r1 = y` |
| `2: y = 1;` | `4: x = 2` |

`r2 == 2, r1 == 1` 违反了 sequential consistency。

在 sequential consistency 下，结果 `r2 == 2, r1 == 1` 是不可能的。这样的结果将意味着 statement 4 发生在 1 之前（因为 `r2 == 2`），1 发生在 2 之前（由于 program order），2 发生在 3 之前（因为 `r1 == 1`），3 发生在 4 之前（由于 program order），从而推出 4 发生在 4 之前。这样的环在 sequential consistency 下是被禁止的。然而，如果 hardware 或 compiler 对每个 thread 中的指令进行 reorder，那么 statement 3 可能不在 4 之前，和/或 1 可能不在 2 之前，从而使上述结果成为可能。因此，sequential consistency 限制了对同一 thread 中指令的 reordering，即使它们之间没有 data or control dependent。

### 1.2 Java Memory Model

新的 Java model 对正确程序采用了 data-race-free 方法——正确程序即 data-race-free 的程序；这些程序被保证具有 sequential consistency。不幸的是，如果一个 model 将错误程序的 semantics 留作未规定（unspecified），它就会允许违反 Java 程序所必需的 safety 和 security 性质。此次修订工作的一个关键贡献是表明：Java 的 safety 和 security 性质要求禁止一类包含 data races 且此前未被刻画过的 executions。挑战在于如何刻画并禁止这一类 executions，同时不禁止标准的 compiler 和 hardware transformations，也不至于使 model 过于复杂。在早期的 relaxed models 中，这类 executions 要么被允许，要么只能通过强制执行传统的 control and data dependences 来禁止。我们表明，后一种方法会限制标准的 compiler optimizations，对于 Java 并不可行。

修订后的 Java model 基于一种新技术，它在禁止必要 executions 的同时允许标准的 optimizations。我们的技术以迭代方式构建合法的 executions。在每次迭代中，它 commit 一组 memory actions；如果某些 actions 出现在某个 well-behaved execution 中，并且该 execution 也包含先前迭代中已 committed 的 actions，那么这些 actions 就可以被 commit。对 “well-behaved executions” 的精心定义确保了相应的 executions 被禁止，同时标准的 compiler transformations 被允许。据我们所知，这是唯一具有此性质的 model。

本文重点讨论 Java memory model 中普通 reads 和 writes、locks 以及 volatile variables 的 semantics。它还涵盖了与外部世界交互的 memory semantics 以及 infinite executions。出于篇幅原因，我们省略了对 Java memory model 中两个重要问题的讨论：final fields 的处理，以及 finalization / garbage collection。我们详细讨论了该 model 的其余部分；完整的规范可以在其他地方获取 [20]。

Java memory model 的修订过程涉及来自更广泛 Java 社区的持续反馈与参与；我们建议读者查阅 Java memory model mailing list archives 以获取关于该 model 演进的更多信息 [21]。

虽然该 model 是为 Java 开发的，但所涉及的许多问题适用于每一种多线程语言。我们希望本文介绍的工作能够被用来为未来的编程语言提供 safety 与 efficiency 之间的恰当平衡。

## 2. Java Memory Model 的要求

我们的主要设计目标是在以下两者之间取得平衡：(1) 足够的易用性；(2) 当前（以及理想情况下未来的）compilers 和 hardware 中使用的 transformations 和 optimizations。

鉴于当前的 hardware 和 compilers 采用的 transformations 会违反 sequential consistency，目前不可能为 Java 提供 sequentially consistent 的编程 model。因此，Java 的 memory model 是一个 relaxed model。

关于 Java model 的要求及其演进的详细描述可以在其他地方找到 [30]。这里我们提供一个简要概述。

### 2.1 正确同步的程序

让程序员去推理特定的 hardware 和 compiler transformations 是困难的。因此，为了易用性，我们在规定 model 时使得程序员在编写正确同步的代码时不必推理 hardware 或 compiler transformations，甚至不必推理我们的形式化 semantics。

我们遵循 data-race-free 方法来定义正确同步的程序（data-race-free）以及此类程序的正确 semantics（sequential consistency）。以下定义将这些概念形式化：

- **Conflicting Accesses**：对某个 variable 的一次 read 或 write 称为对该 variable 的一次 access。如果对同一个 shared field 或 array element 的两次 accesses 中至少有一次是 write，则称它们是 conflicting 的。
- **Synchronization Actions**：synchronization actions 包括 locks、unlocks、对 volatile variables 的 reads 以及对 volatile variables 的 writes。
- **Synchronization Order**：程序的每次 execution 都关联一个 synchronization order，它是对所有 synchronization actions 的一个 total order。为了正确定义 data-race-free 程序，我们只允许考虑那些同时与 program order 一致，并且其中对 volatile variable `v` 的每次 read 都返回 synchronization order 中排在该 read 之前的最后一次对 `v` 的 write 所写入之值的 synchronization orders。对 synchronization order 的这些后续要求在本文其余部分中作为 synchronization order consistency 要求被显式施加。
- **Synchronizes-With Order**：对于两个 actions $x$ 和 $y$，我们用 $x \xrightarrow{sw} y$ 表示 $x$ synchronizes-with $y$。monitor `m` 上的一个 unlock action 会 synchronizes-with 任意 thread 在 `m` 上执行的所有后续 lock actions，其中“后续”是根据 synchronization order 定义的。类似地，对 volatile variable `v` 的一次 write 会 synchronizes-with 任意 thread 对 `v` 的所有后续 reads。Java 中还有其他 synchronizes-with edges [20]，为简洁起见此处不予讨论。
- **Happens-Before Order**：对于两个 actions $x$ 和 $y$，我们用 $x \xrightarrow{hb} y$ 表示 $x$ happens-before $y$ [25]。happens-before 是 program order 与 synchronizes-with order 的 transitive closure。
- **Data Race**：如果在程序的某次 execution 中，两个 accesses $x$ 和 $y$ 来自不同的 threads、彼此 conflict，并且它们之间没有被 happens-before 排序，则它们构成一个 data race。
- **Correctly Synchronized 或 Data-Race-Free Program [4, 6]**：一个程序是 correctly synchronized 或 data-race-free 的，当且仅当该程序的所有 sequentially consistent executions 都不存在 data races。

Java model 的第一个要求是确保如上定义的 correctly synchronized 或 data-race-free 程序具有 sequential consistency。这样，程序员只有在程序包含 data races 时，才需要担心 code transformations 会对其程序的结果产生影响。

举例来说，Figure 1 中的代码是未正确同步的。该代码的任何 sequentially consistent execution 都包含对 `x` 和 `y` 的 conflicting accesses，并且这些 conflicting accesses 没有被 happens-before 排序（因为程序中没有 synchronization）。使该程序成为正确同步的一种方式是将 `x` 和 `y` 声明为 volatile variables；这样该程序在 Java model 下就能保证得到 sequentially consistent 的结果。

### 2.2 对错误程序的 Out-of-Thin-Air 保证

修订工作的大部分精力，也是本文的重点，在于理解未正确同步代码的要求。以往那种将错误程序的 semantics 留作未规定的策略，与 Java 的 security 和 safety 保证是不一致的。一些先前的语言曾采用过这种策略。例如，Ada 简单地将未同步代码定义为 “erroneous” [1]。其背后的理由是：既然这类代码（在某种层面上）是错误的，就不应当在其发生时作出任何 guarantees。这类似于某些语言处理数组越界（array bounds overflow）的策略——可能会发生不可预测的结果，避免这些场景是程序员的责任。

上述方法不利于编写 secure 和 safe 的代码。在理想世界中，每个程序员都会一直编写正确的代码。而在现实世界中，程序经常包含错误；这不仅会导致代码行为异常，还可能让攻击者违反程序中的 safety 假设（正如 buffer overflows 的情况）。我们此前的工作更详细地描述了这类场景的危险性 [28]。

程序 semantics 必须被完整定义：如果程序员不知道他们的代码在做什么，他们就不可能知道他们的代码做错了什么。Java model 的第二个广泛要求是，为未正确编写的代码应当如何表现提供一个清晰且确定的 semantics，同时不对当前的 compilers 和 hardware 产生实质性影响。

**Figure 2: An Out Of Thin Air Result（凭空产生的结果）**

初始状态：`x == y == 0`

| Thread 1 | Thread 2 |
| --- | --- |
| `r1 = x;` | `r2 = y;` |
| `y = r1;` | `x = r2;` |

未正确同步，但我们希望禁止 `r1 == r2 == 42`。

Figure 2 包含了一个需要仔细定义 semantics 的常见程序示例。它是未正确同步的；该程序的所有 sequentially consistent executions 在 Thread 1 和 Thread 2 之间都存在 data races。然而，我们需要为这段代码提供一个强保证：我们需要确保像 42 这样的值不会在 `r1` 和 `r2` 中凭空出现（out of thin air）。

目前没有任何 optimizations 会允许这种 out-of-thin-air 结果。然而，在未来某个激进的系统中，Thread 1 可能会 speculatively 向 `y` 写入值 42，这将允许 Thread 2 从 `y` 读取 42 并将其写入 `x`，而这又将允许 Thread 1 从 `x` 读取 42，从而为它最初对 `y` speculatively 写入 42 提供正当性。像这样自我证实的 write speculation 可能会造成严重的 security violations，必须予以禁止。例如，如果凭空产生的值是一个指向某个对象（该 thread 由于安全保证而不应该拥有的对象）的引用，这将会是一个严重问题。

精确地刻画什么构成一次 out-of-thin-air violation 是复杂的。并非所有看起来自我证实的 speculations 都是 security violations，有些甚至可能源于当前的 compiler transformations。我们如何刻画合适的 violations 集合是新 Java model 的核心，并将在第 4.2 节中进一步讨论。

## 3. Happens-Before Memory Model

在完整介绍 Java model 之前，我们先介绍一个更简单的 memory model，称为 happens-before memory model。

该 model 下的每次合法 execution 都具有以下几个性质/要求（第 5 节提供了这些要求的更形式化版本）：

- 存在一个覆盖所有 synchronization actions 的 synchronization order；synchronization actions 在匹配的 actions 之间诱导出 synchronizes-with edges；synchronizes-with edges 与 program order 的 transitive closure 给出了称为 happens-before order 的偏序（如第 2.1 节所述）。
- 对于每个 thread $t$，$t$ 在 execution 中执行的 actions 与给定 $t$ 的 reads 在 execution 中所见到的值时，$t$ 在隔离状态下按 program order 生成的 actions 相同。
- 一条称为 happens-before consistency 的规则（见下文）决定了 non-volatile read 可以看到哪些值。
- 一条称为 synchronization order consistency 的规则（见下文）决定了 volatile read 可以看到的值。

**Figure 3: Use of Happens-Before Memory Model with Volatiles（结合 Volatiles 使用 Happens-Before Memory Model）**

初始状态：`x == 0, ready == false`。`ready` 是一个 volatile variable。

| Thread 1 | Thread 2 |
| --- | --- |
| `x = 1;` | `if (ready)` |
| `ready = true` | `  r1 = x;` |

如果 `r1 = x;` 执行了，它将读取到 `1`。

**Happens-before consistency** 表明，在 execution 的 happens-before partial order 中，如果满足以下条件，对 variable `v` 的一次 read $r$ 就被允许观察到对 `v` 的一次 write $w$：

- $r$ 并不 happens-before $w$（即并非 $r \xrightarrow{hb} w$）—— read 不能看到发生在它之后的 write；并且
- 不存在沿着 happens-before 排序的中间 write $w'$（即不存在对 `v` 的 write $w'$ 使得 $w \xrightarrow{hb} w' \xrightarrow{hb} r$）—— write $w$ 没有沿着一条 happens-before 路径被覆盖。

**Synchronization order consistency** 表明：(i) synchronization order 与 program order 一致；(ii) 对 volatile variable `v` 的每次 read $r$ 看到的都是 synchronization order 中排在它之前的最后一次对 `v` 的 write。

happens-before memory model 是我们想要的 Java memory model semantics 的一个简单近似。例如，happens-before memory model 允许 Figure 1 中展示的 behavior。threads 之间没有 synchronizes-with 或 happens-before edges，因此每次 read 都被允许返回另一个 thread 的 write 所写入的值。

Figure 3 提供了一个如何利用 happens-before memory model 来限制 read 可以返回的值的示例。注意 `ready` 是一个 volatile boolean variable。因此，从写操作 `ready = true` 到任何看到该 write 的 read 之间存在一条 happens-before edge。

假设 Thread 2 对 `ready` 的 read 看到了对 `ready` 的 write。那么 Thread 1 对 `x` 的 write 必须 happens-before Thread 2 对 `x` 的 read（由于 program order），并且 Thread 2 的 read 必须返回 `x` 的新值。更详细地说：`x` 的初始值被假定 happens-before 所有 actions。存在一条从初始 write 出发，经过对 `x` 的 write，最终到达对 `x` 的 read 的 happens-before edges 路径。在这条路径上，初始 write 被视为已被覆盖。因此，如果 Thread 2 中对 `ready` 的 read 看到了 `true`，那么对 `x` 的 read 必须看到值 `1`。

如果 `ready` 不是 volatile 的，人们可以想象某种 compiler transformation 重排序了 Thread 1 中的两次 writes，从而导致读到 `ready` 为 `true`，但读到 `x` 为 `0`。

## 4. Causality

尽管 happens-before memory model（如第 3 节所述）很简单，但它允许了一些不可接受的 behaviors。注意，我们在 Figure 2 中希望禁止的 behavior 与 happens-before memory model 是一致的。如果两个 write actions 都写出值 42，并且两个 reads 都看到这些 writes，那么两个 reads 看到的都是它们被允许看到的值。

happens-before memory model 也未能满足我们的要求，即正确同步的程序具有 sequentially consistent 的 semantics（最早在 [6, 7] 中观察到）。

**Figure 4: Correctly Synchronized Program（正确同步的程序）**

初始状态：`x == y == 0`

| Thread 1 | Thread 2 |
| --- | --- |
| `r1 = x;` | `r2 = y;` |
| `if (r1 != 0)` | `if (r2 != 0)` |
| `  y = 42;` | `  x = 42;` |

正确同步，因此我们必须禁止 `r1 == r2 == 42`。

**Figure 5: Effects of Redundant Read Elimination（Redundant Read Elimination 的影响）**

（a）compiler transformation 之前：初始状态 `a = 0, b = 1`

| Thread 1 | Thread 2 |
| --- | --- |
| `1: r1 = a;` | `5: r3 = b;` |
| `2: r2 = a;` | `6: a = r3;` |
| `3: if (r1 == r2)` | |
| `4:   b = 2;` | |

`r1 == r2 == r3 == 2` 是否可能？

（b）compiler transformation 之后：初始状态 `a = 0, b = 1`

| Thread 1 | Thread 2 |
| --- | --- |
| `4: b = 2;` | `5: r3 = b;` |
| `1: r1 = a;` | `6: a = r3;` |
| `2: r2 = r1;` | |
| `3: if (true) ;` | |

`r1 == r2 == r3 == 2` 是 sequentially consistent 的。

例如，Figure 4 [2] 中展示的代码是正确同步的。这可能令人惊讶，因为它没有执行任何 synchronization actions。然而请记住，如果一个程序以 sequentially consistent 的方式执行时没有 data races，它就是正确同步的。如果这段代码以 sequentially consistent 的方式执行，每个 action 都将按 program order 发生，并且两个 writes 都不会发生。既然没有 writes 发生，就不可能有 data races：该程序是正确同步的。

对于上述程序，唯一 sequentially consistent 的结果是 `r1 == r2 == 0`；因此这也是我们在 Java model 下唯一希望允许的结果。然而，就像 Figure 2 中的结果一样，Figure 4 中 `r1 == r2 == 42` 的结果与 happens-before memory model 是一致的。如果两个 writes 都发生，并且两个 reads 都看到了它们，那么两个 `if` guards 都为真，并且两个 reads 看到的都是它们被允许看到的 writes。如前所述，这违反了我们希望为正确同步程序做出的 sequential consistency 保证。

尽管存在这些弱点，happens-before memory model 仍然为我们的 model 提供了一个良好的外边界（outer bound）；我们的所有 executions 都必须与它保持一致。

### 4.1 Data and Control Dependencies

我们期望的 semantics 与 happens-before memory model 之间缺失的环节是 causality。在 Figure 2 和 Figure 4 中，导致非法 writes 发生的 actions 本身是由这些 writes 所导致的。这种循环 causality 总体上似乎是不可取的，这些示例在 Java memory model 中是被禁止的。

在这两个示例中，一个对某次 read 存在 data or control dependent 的 write 看起来发生在那次 read 之前，然后又导致该 read 返回一个能够为该 write 提供正当性的值。在 Figure 2 中，write 所写入的值被用来为它实际写入的这个值提供正当性。在 Figure 4 中，write 的发生本身被用来为该 write 将要执行这一事实提供正当性。

不幸的是，“cause（导致）”这个概念非常棘手，并且不能直接采用 data and control dependencies 的概念。

**Figure 6: Using Global Analysis（使用全局分析）**

初始状态：`x = y = 0`

| Thread 1 | Thread 2 |
| --- | --- |
| `1: r1 = x;` | `4: r3 = y;` |
| `2: r2 = r1 \| 1;` | `5: x = r3;` |
| `3: y = r2;` | |

`r1 == r2 == r3 == 1` 是否可能？

例如，Java memory model 允许 Figure 5 中展示的 behavior，尽管那个示例看起来也涉及一种循环 causality。这个 behavior 必须被允许，因为 compiler 可以：

- 消除对 `a` 的冗余 read，将 `r2 = a` 替换为 `r2 = r1`，然后
- 确定表达式 `r1 == r2` 恒为真，消除条件分支 3，最后
- 将写操作 `4: b = 2` 提前。

在 compiler 执行了 redundant read elimination 之后，赋值 `4: b = 2` 保证会发生；对 `a` 的第二次 read 总是会返回与第一次相同的值。没有这一信息时，该赋值似乎导致了它自己发生。有了这一信息后，这些 reads 与 write 之间就不存在 dependency 了。对于变换后的程序（如 Figure 5(b) 所示），结果 `r1 == r2 == r3 == 2` 是 sequentially consistent 的，并且可能在许多商业系统上产生。因此，打破依赖的 optimizations（dependence-breaking optimizations）也可能导致包含表面“causal cycles（因果环）”的 executions。

Figure 6 展示了另一个应当允许 compiler 执行消除 data dependence 的全局分析的示例。要让 Figure 6 中的 behavior 发生，看起来对 `y` 的 write 必须发生在对 `x` 的 read 之前，这似乎违反了对 `y` 的 write 对 `x` 的 read 的 data dependence。然而，compiler 可以使用 interthread analysis 来确定 `x` 和 `y` 唯一可能的值是 `0` 或 `1`。知道了这一点，compiler 就可以确定 `r2` 总是 `1`。这打破了 data dependence，从而允许 Thread 1 在读取 `x` 之前向 `y` 写入常量值 `1`。Java model 同时允许这种分析和 Figure 6 中的 behavior。

### 4.2 Causality and the Java Memory Model

现在的关键问题是：如何将 causality 的概念形式化，使得我们既能限制 Figure 2 和 Figure 4 那种类型的 causal violations，又能允许 Figure 5 那种类型的 outcomes。

我们通过考虑 actions 何时能够在 execution 中发生来解决这些问题。Figure 4 和 Figure 5 都涉及将 actions（具体而言是 writes）移动到比它们在纯 sequential consistency 下原本会发生的时间更早的位置。可接受结果与不可接受结果之间的一个区别在于：在 Figure 5 中，我们提前执行的 write `4: b = 2` 即使在以 sequentially consistent 方式继续执行下去的情况下也同样会发生，并且访问相同的位置、写入相同的值。而在 Figure 4 中，提前执行的 write 在任何 sequentially consistent execution 中都不可能写入相同的值（42）。这些观察结果为某个 action 何时应当被允许出现在合法的 Java execution 中提供了直觉。

为了给 Figure 5 和 Figure 6 中提前执行 writes 提供正当性，我们寻找一个这些 writes 确实发生了的 well-behaved execution，并用该 execution 来执行正当性论证（justification）。因此，我们的 model 以迭代方式构建 execution；如果一个 action（或一组 actions）出现在某个也包含目前已 committed 的 actions 的 well-behaved execution 中，它就允许该 action（或该组 actions）被 commit。

识别什么构成 “well-behaved” execution 是我们 causality 概念的关键。我们通过考虑提前执行的 writes 是否可能发生在 sequentially consistent execution 中，将 Figure 2 和 Figure 4 中的提前 writes 与 Figure 5 和 Figure 6 中的提前 writes 区分开来。虽然使用 sequentially consistent execution 的概念来论证提前 writes 的发生似乎很直观，但事实证明，在一些微妙的情况下，这一概念过于宽松了。

在尝试了几种用于形式化能够为提前 writes 提供正当性的 “well-behaved” executions 的可能性之后，我们收敛到了以下方案。我们观察到：如果一个 action 的提前执行不依赖于某个 read 返回来自 data race 的值，那么它就不会导致不可取的 causal cycle。这一洞察引导我们提出了 “well-behaved execution” 的概念：**尚未被 committed 的 read 必须返回在 happens-before 上排在它之前的某次 write 的值**。

我们可以使用一个 “well-behaved” execution 来为 writes 提前发生的进一步 executions 提供“正当性（justify）”。给定一个 well-behaved execution，我们可以 commit 其中出现的任何尚未 committed 的 writes（具有相同的地址和值）。我们也可以 commit 在这样一个 execution 中出现的任何尚未 committed 的 reads，但额外要求该 read 在 justifying execution 和被 justified 的 execution 中都返回某次先前已 committed 的 write 的值（我们允许这两次 writes 是不同的）。

为了在连续的 justifying executions 之间保持一致性，我们还要求在所有 justifying executions 中，已 committed 的 accesses 之间的 happens-before 和 synchronization order 关系保持不变，并且已 committed 的 reads 所返回的值保持不变。

我们对 justifying executions 的选择确保了某个 committed action 的发生及其值不依赖于未 committed 的 data race。我们建立起一种 causality 概念，其中较早 committed 的 actions 可以导致较晚 committed 的 actions 发生。这种方法确保了涉及 data races 的 accesses 的后续 commits 不会导致不可取的环。

再次考虑 Figure 2 和 Figure 4 中具有不可取 causal behaviors 的 executions。为了得到不可取的 behavior，这些 executions 中的 actions 必须全部读取并写入值 42。这意味着某个 action 必须在所有 reads 都只返回 happens-before 它们的 writes 的值的 execution 中读取或写入值 42。然而，并不存在这样的 execution，因此我们无法 commit 这些 executions 中的任何 actions。

另一方面，给定 Figure 5 中的代码，存在这样一个 execution：其中所有 reads 都返回 happens-before 它们的 writes 的值，并且 write `4: b = 2` 发生了。这就是 `r1` 和 `r2` 都从 `a` 读取到值 `0` 的任意 execution。因此，我们可以 commit `4: b = 2`。这又允许我们 commit Thread 2 中对 `b` 的一次返回值为 `2` 的 read。我们为此使用相同的 justifying execution——该 read 在 justifying execution 中返回值 `1`（因为这不涉及 race），但在被 justified 的 execution 中可以返回值 `2`（因为将 `b` 写为 `2` 的 write 已经被 committed 了）。使用类似的过程，我们可以 commit 其余的 accesses。因此，该 model 允许 Figure 5 中的 execution，但不允许 Figure 4 和 Figure 2 中的 executions。

下一节使用形式化记号来呈现我们刚才讨论的 model。causality 约束将在第 5.4 节中呈现。

## 5. 形式化规范

本节提供 Java memory model 的形式化规范。

### 5.1 Actions 和 Executions

一个 action $a$ 由一个四元组 $\langle t, k, v, u \rangle$ 描述，包括：

- $t$ —— 执行该 action 的 thread；
- $k$ —— action 的种类：volatile read、volatile write、（non-volatile）read、（non-volatile）write、lock、unlock、special synchronization action、thread divergence actions 和 external actions。volatile reads、volatile writes、locks 和 unlocks 是 synchronization actions；special synchronization actions（例如 thread 的启动、thread 的合成首个或最后一个 action，以及检测某个 thread 已终止的 actions）同样也是 synchronization actions，如第 2.1 节所述；
- $v$ —— 该 action 涉及的（运行时）variable 或 monitor；
- $u$ —— 该 action 的任意唯一标识符。

一个 execution $E$ 由一个八元组描述：

$$\langle P, A, \xrightarrow{po}, \xrightarrow{so}, W, V, \xrightarrow{sw}, \xrightarrow{hb} \rangle$$

包括：

- $P$ —— 一个程序；
- $A$ —— 一个 actions 集合；
- $\xrightarrow{po}$ —— program order，对于每个 thread $t$，它是 $A$ 中由 $t$ 执行的所有 actions 上的一个 total order；
- $\xrightarrow{so}$ —— synchronization order，它是 $A$ 中所有 synchronization actions 上的一个 total order；
- $W$ —— write-seen 函数，对于 $A$ 中的每个 read $r$，给出 $r$ 在 $E$ 中看到的 write action $W(r)$；
- $V$ —— value-written 函数，对于 $A$ 中的每个 write $w$，给出 $w$ 在 $E$ 中写入的值 $V(w)$；
- $\xrightarrow{sw}$ —— synchronizes-with，synchronization actions 上的一个 partial order；
- $\xrightarrow{hb}$ —— happens-before，actions 上的一个 partial order。

请注意，synchronizes-with 和 happens-before 是由 execution 的其他组件以及 well-formed executions 的规则唯一确定的。

有两种 action 类型需要特别说明，并将在第 7 节中进一步详述。引入这些 actions 是为了让我们能够解释为什么这样的 thread 可能会导致所有其他 threads 停滞（stall）而无法继续推进。

- **external actions** —— external action 是在 execution 外部可能可观察到的 action，并且可能具有基于 execution 外部环境的结果。external action 元组包含一个额外组件，其中记录了执行该 action 的 thread 所感知到的 external action 的结果。这可能是关于该 action 成功或失败的信息，以及该 action 读取的任何值。

  external action 的参数（例如哪些字节被写入哪个 socket）不是 external action 元组的一部分。这些参数由 thread 内的其他 actions 设置，并且可以通过检查 intra-thread semantics 来确定。memory model 中不显式讨论它们。

  在非终止（non-terminating）executions 中，并非所有 external actions 都是可观察的。non-terminating executions 和 observable actions 将在第 7 节讨论。

- **thread divergence action** —— thread divergence action 仅由处于一个无限循环中的 thread 执行，且该循环中不执行任何 memory、synchronization 或 external actions。如果一个 thread 执行了一个 thread divergence action，则该 action 在 program order 上紧接着一个由额外 thread divergence actions 组成的无限序列。

### 5.2 定义

1. **synchronizes-with 的定义**：synchronizes-with order 已在第 2.1 节中描述。一条 synchronizes-with edge 的源称为 *release*，目标称为 *acquire*。
2. **happens-before 的定义**：happens-before order 由 program order 与 synchronizes-with order 的 transitive closure 给出。这已在第 2.1 节中详细讨论。
3. **sufficient synchronization edges 的定义**：一组 synchronization edges 称为 *sufficient* 的，如果它是满足以下条件的最小集合：将这些 edges 与 program order edges 一起取 transitive closure 后，可以确定该 execution 中所有的 happens-before edges。这个集合是唯一的。
4. **partial orders 和函数的限制（Restrictions）**：我们用 $f|_d$ 表示将函数 $f$ 的定义域限制到 $d$ 后得到的函数：对于所有 $x \in d$，$f(x) = f|_d(x)$；对于所有 $x \notin d$，$f|_d(x)$ 无定义。类似地，我们用 $\xrightarrow{e}|_d$ 表示将 partial order $\xrightarrow{e}$ 限制到 $d$ 中的元素：对于所有 $x, y \in d$，$x \xrightarrow{e} y$ 当且仅当 $x \xrightarrow{e}|_d y$。如果 $x \notin d$ 或 $y \notin d$，则不存在 $x \xrightarrow{e}|_d y$。

### 5.3 Well-Formed Executions

我们只考虑 well-formed executions。如果以下条件成立，则 execution $E = \langle P, A, \xrightarrow{po}, \xrightarrow{so}, W, V, \xrightarrow{sw}, \xrightarrow{hb} \rangle$ 是 well-formed 的：

1. **对变量 `x` 的每次 read 看到的都是对 `x` 的 write。所有对 volatile variables 的 reads 和 writes 都是 volatile actions。** 对于所有 reads $r \in A$，有 $W(r) \in A$ 且 $W(r).v = r.v$。variable $r.v$ 是 volatile 的当且仅当 $r$ 是 volatile read，variable $w.v$ 是 volatile 的当且仅当 $w$ 是 volatile write。
2. **Synchronization order 与 program order 和 mutual exclusion 一致。** synchronization order 与 program order 一致意味着由 synchronizes-with edges 和 program order 的 transitive closure 给出的 happens-before order 是一个合法的 partial order：reflexive（自反）、transitive（传递）且 antisymmetric（反对称）。synchronization order 与 mutual exclusion 一致意味着在每个 monitor 上，lock 和 unlock actions 是正确嵌套的。
3. **execution 遵守 intra-thread consistency。** 对于每个 thread $t$，在给定每次 read $r$ 看到/返回值 $V(W(r))$ 的前提下，$t$ 在 $A$ 中执行的 actions 与该 thread 在隔离状态下按 program order 生成的 actions 相同，其中每次 write $w$ 写入值 $V(w)$。每次 read 看到的值由 memory model 决定。给定的 program order 必须反映根据 $P$ 的 intrathread semantics（由 JLS 中不涉及 memory model 的部分规定）这些 actions 应当被执行的 program order。
4. **execution 遵守 synchronization-order consistency。** 考虑所有 volatile reads $r \in A$。不能有 $r \xrightarrow{so} W(r)$。此外，不能存在任何 write $w$ 使得 $w.v = r.v$ 且 $W(r) \xrightarrow{so} w \xrightarrow{so} r$。
5. **execution 遵守 happens-before consistency。** 考虑所有 reads $r \in A$。不能有 $r \xrightarrow{hb} W(r)$。此外，不能存在任何 write $w$ 使得 $w.v = r.v$ 且 $W(r) \xrightarrow{hb} w \xrightarrow{hb} r$。

### 5.4 Executions 的 Causality 要求

一个 well-formed execution

$$E = \langle P, A, \xrightarrow{po}, \xrightarrow{so}, W, V, \xrightarrow{sw}, \xrightarrow{hb} \rangle$$

通过从 $A$ 中 commit actions 来进行验证。如果 $A$ 中的所有 actions 都能被 commit，那么该 execution 就满足 Java memory model 的 causality 要求。

从空集 $C_0$ 开始，我们执行一系列步骤：从 actions 集合 $A$ 中取出 actions，将它们加入到已 committed 的 actions 集合 $C_i$ 中，从而得到一个新的已 committed actions 集合 $C_{i+1}$。为了证明这样做是合理的，对于每个 $C_i$，我们需要展示一个包含 $C_i$ 且满足特定条件的 execution $E_i$。

形式化地，一个 execution $E$ 满足 Java memory model 的 causality 要求，当且仅当存在：

- 一组 actions 集合 $C_0, C_1, \dots$，满足：
  - $C_0 = \emptyset$
  - $C_i \subset C_{i+1}$
  - $A = \bigcup (C_0, C_1, C_2, \dots)$

  并且 $E$ 和 $(C_0, C_1, C_2, \dots)$ 遵守下面列出的限制。

  序列 $C_0, C_1, \dots$ 可以是有限的，最终结束于集合 $C_n = A$。然而，如果 $A$ 是无限的，那么序列 $C_0, C_1, \dots$ 也可以是无限的，并且这个无限序列的所有元素的并集必须等于 $A$。

- 一组 well-formed executions $E_1, \dots$，其中 $E_i = \langle P, A_i, \xrightarrow{po_i}, \xrightarrow{so_i}, W_i, V_i, \xrightarrow{sw_i}, \xrightarrow{hb_i} \rangle$。

给定这些 actions 集合 $C_0, \dots$ 和 executions $E_1, \dots$，$C_i$ 中的每个 action 都必须是 $E_i$ 中的 actions 之一。$C_i$ 中的所有 actions 在 $E_i$ 和 $E$ 中必须共享相同的相对 happens-before order 和 synchronization order。形式化地：

1. $C_i \subseteq A_i$
2. $\xrightarrow{hb_i}|_{C_i} = \xrightarrow{hb}|_{C_i}$
3. $\xrightarrow{so_i}|_{C_i} = \xrightarrow{so}|_{C_i}$

$C_i$ 中的 writes 所写入的值在 $E_i$ 和 $E$ 中必须相同。$C_{i-1}$ 中的 reads 在 $E_i$ 中需要看到与在 $E$ 中相同的 writes（但不要求 $C_i - C_{i-1}$ 中的 reads 也如此）。形式化地：

4. $V_i|_{C_i} = V|_{C_i}$
5. $W_i|_{C_{i-1}} = W|_{C_{i-1}}$

$E_i$ 中所有不在 $C_{i-1}$ 中的 reads 都必须看到 happens-before 它们的 writes。$C_i - C_{i-1}$ 中的每个 read $r$ 在 $E_i$ 和 $E$ 中都必须看到 $C_{i-1}$ 中的 writes，但它在 $E_i$ 中看到的 write 可以与它在 $E$ 中看到的 write 不同。形式化地：

6. 对于任意 read $r \in A_i - C_{i-1}$，有 $W_i(r) \xrightarrow{hb_i} r$
7. 对于任意 read $r \in C_i - C_{i-1}$，有 $W_i(r) \in C_{i-1}$ 且 $W(r) \in C_{i-1}$

给定 $E_i$ 的一组 sufficient synchronizes-with edges，如果存在一对 release-acquire pair，它 happens-before $C_i - C_{i-1}$ 中的某个 action，那么该 pair 必须存在于所有 $j \ge i$ 的 $E_j$ 中。形式化地：

8. 令 $\xrightarrow{ssw_i}$ 为处于 $\xrightarrow{hb_i}$ 的 transitive reduction 中、但不在 $\xrightarrow{po_i}$ 中的 $\xrightarrow{sw_i}$ edges。我们称 $\xrightarrow{ssw_i}$ 为 $E_i$ 的 sufficient synchronizes-with edges。如果 $x \xrightarrow{ssw_i} y \xrightarrow{hb_i} z$ 且 $z \in C_i - C_{i-1}$，那么对于所有 $j \ge i$，都有 $x \xrightarrow{sw_j} y$。

如果一个 action $y$ 被 committed，那么所有 happens-before $y$ 的 external actions 也被 committed：

9. 如果 $y \in C_i$，$x$ 是一个 external action 且 $x \xrightarrow{hb_i} y$，那么 $x \in C_i$。

## 6. 示例

作为 memory model 如何工作的一个简单示例，考虑 Figure 7。注意初始时有将默认值 `0` 写入 `x` 和 `y` 的 writes。我们希望得到结果 `r1 == r2 == 1`，如果 compiler 对 Thread 1 中的语句进行 reorder，就可能发生这个结果。该结果与 happens-before memory model 是一致的，因此我们只需要确保它符合第 5.4 节中的 causality 规则。

**Figure 7: A Standard Reordering（一个标准的 Reordering）**

初始状态：`x = y = 0`

| Thread 1 | Thread 2 |
| --- | --- |
| `r1 = x;` | `r2 = y;` |
| `y = 1;` | `x = r2;` |

`r1 == r2 == 1` 是一个合法的 behavior。

**Figure 8: Table of commit sets for Figure 7（Figure 7 的 commit sets 表）**

| Action | Final Value | First Committed In | First Sees Final Value In |
| --- | --- | --- | --- |
| `x = 0` | `0` | $C_1$ | $E_1$ |
| `y = 0` | `0` | $C_1$ | $E_1$ |
| `y = 1` | `1` | $C_1$ | $E_1$ |
| `r2 = y` | `1` | $C_2$ | $E_3$ |
| `x = r2` | `1` | $C_3$ | $E_3$ |
| `r1 = x` | `1` | $C_4$ | $E$ |

actions 集合 $C_0$ 是空集。因此，根据规则 6，在 execution $E_1$ 中，所有 reads 都必须看到 happens-before 它们的 writes 的值。也就是说，在 $E_1$ 中，两个 reads 都必须看到值 `0`。我们首先 commit 对 `x` 和 `y` 写入 `0` 的初始 writes，以及 Thread 1 对 `y` 写入 `1` 的 write；这些 writes 包含在集合 $C_1$ 中。

我们希望 action `r2 = y` 看到值 `1`。$C_1$ 不能包含看到该值的这一 action：因为此时对 `y` 的两个 writes 都尚未被 committed。$C_2$ 可以包含这个 action；然而，根据规则 6，在 $E_2$ 中对 `y` 的 read 必须返回 `0`。因此 execution $E_2$ 与 $E_1$ 相同。

在 $E_3$ 中，根据规则 7，`r2 = y` 可以看到出现在 $C_2$ 中的任何 conflicting write（只要该 write 是 happens-before consistent 的）。这个 action 现在可以看到 Thread 1 中对 `y` 写入 `1` 的 write，该 write 已在 $C_1$ 中被 committed。我们在 $C_3$ 中额外 commit 一个 action：由 `x = r2` 执行的对 `x` 写入 `1` 的 write。

作为 $E_4$ 的一部分，$C_4$ 包含了 read `r1 = x`；根据规则 6，它仍然看到 `0`。然而，在我们最终的 execution $E = E_5$ 中，规则 7 允许 `r1 = x` 看到在 $C_3$ 中被 committed 的对 `x` 写入 `1` 的 write。

## 7. 可观察行为与非终止执行

对于总是在某个有界有限时间内终止的程序，它们的 behavior 可以（非形式化地）简单地用其允许的 executions 来理解。对于可能无法在有界时间内终止的程序，则会出现更微妙的问题。

程序的 observable behavior 由该程序可能执行的 finite sets of external actions 来定义。例如，一个仅仅无限打印 “Hello” 的程序，其 behaviors 集合对于任意非负整数 $i$，都包含打印 “Hello” $i$ 次的 behavior。终止本身没有被显式建模为一个 behavior，但可以轻松地扩展程序，使其在所有 threads 都终止时生成一个额外的 external action “executionTermination”。

我们还定义了一个特殊的 *hang* action。如果一个 behavior 由一组包含 hang action 的 external actions 来描述，它表示这样一个 behavior：在观察到（非 hang 的）external actions 之后，程序可以运行无限长的时间，而不再执行任何额外的 external actions 或终止。程序可能在以下情况下 hang：

- 所有未终止的 threads 都处于 blocked 状态，且至少存在一个这样的 blocked thread；或者
- 程序可以执行无界数量的 actions 而不执行任何 external actions。

thread 在多种情况下可能处于 blocked 状态，例如当它试图获取某个 lock，或执行依赖于外部数据的 external action（例如 read）时。如果 thread 处于这种状态，`Thread.getState` 将返回 `BLOCKED` 或 `WAITING`。一次 execution 可能导致某个 thread 被无限期 blocked，从而使 execution 不终止。在这种情况下，该 blocked thread 生成的 actions 必须包含该 thread 直至并包括导致其无限期 blocked 的那个 action 为止所生成的所有 actions，而不能包含该 thread 在该 action 之后原本会生成的任何 actions。

为了推理 observable behaviors，我们需要讨论 *sets of observable actions*（可观察 actions 集合）。如果 $O$ 是 $E$ 的一个 observable actions 集合，那么集合 $O$ 必须是 $A$ 的子集，并且即使 $A$ 包含无限个 actions，$O$ 也只能包含有限个 actions。此外，如果一个 action $y \in O$，且 $x \xrightarrow{hb} y$ 或 $x \xrightarrow{so} y$，那么 $x \in O$。

注意，observable actions 集合并不局限于只包含 external actions。确切地说，只有那些位于某个 observable actions 集合中的 external actions，才被视为 observable external actions。

一个 behavior $B$ 是程序 $P$ 的一个 allowable behavior，当且仅当 $B$ 是一个 finite set of external actions，且满足以下两者之一：

- 存在 $P$ 的一个 execution $E$，以及 $E$ 的一个 observable actions 集合 $O$，并且 $B$ 是 $O$ 中的 external actions 集合（如果 $E$ 中有任何 threads 结束于 blocked 状态，且 $O$ 包含了 $E$ 中的所有 actions，那么 $B$ 也可以包含一个 hang action）；或者
- 存在一个 actions 集合 $O$ 使得：
  - $B$ 由一个 hang action 加上 $O$ 中的所有 external actions 组成；并且
  - 对于所有 $K \ge |O|$，存在 $P$ 的一个 execution $E$ 和一个 actions 集合 $O'$ 使得：
    - $O$ 和 $O'$ 都是 $A$ 的子集，且满足 observable actions 集合的要求；
    - $O \subseteq O' \subseteq A$；
    - $|O'| \ge K$；
    - $O' - O$ 不包含任何 external actions。

注意，behavior $B$ 并不描述 $B$ 中的 external actions 被观察到的顺序，但关于如何生成和执行 external actions 的其他（隐含且未陈述的）约束可能会施加此类顺序约束。

**Figure 9: Fairness Example（公平性示例）**

初始状态：`v` 是 volatile 且 `v = false`

| Thread 1 | Thread 2 |
| --- | --- |
| `while (!v);` | `v = true;` |
| `System.out.println("Thread 1 done");` | `System.out.println("Thread 2 done");` |

如果我们观察到了 Thread 2 的打印消息，Thread 1 就必须看到对 `v` 的 write、打印它的消息并终止。但程序也可以被观察到 hang 且不打印任何消息。

### 7.1 讨论

Java language specification 不保证抢占式多线程（preemptive multithreading）或任何形式的 fairness：没有硬性保证说任何 thread 会让出 CPU 并允许其他 threads 被调度。缺乏这种保证的部分原因在于，任何此类保证都会因 thread priorities 和 real-time threads（在 Real-time Java virtual machine 实现中）等问题而变得复杂。大多数 Java virtual machine 实现会提供某种 fairness 保证，但细节取决于具体实现，并且被视为服务质量（quality of service）问题，而非刚性要求。

然而，对于降低 fairness 的 compiler transformations 仍有一些限制。例如，在 Figure 9 中，如果我们观察到来自 Thread 2 的打印消息，且除了 Thread 1 和 Thread 2 之外没有其他 threads 在运行，那么 Thread 1 必须看到对 `v` 的 write、打印它的消息并终止。这防止了 compiler 将对 `v` 的 volatile read 从 Thread 1 的循环中提升（hoist）出去。

如果观察到了 Thread 2 的打印，Thread 1 就必须终止这一事实，源于关于 observable actions 的规则。如果 Thread 2 的打印位于 observable actions 集合 $O$ 中，那么对 `v` 的 write 以及所有看到值 `0` 的对 `v` 的 reads 也必须位于 $O$ 中。此外，程序不能执行无界数量的不在 $O$ 中的额外 actions。因此，该程序 hang（永远运行而不执行额外 external actions）的唯一 observable behavior，是它除了 hang 之外不执行任何 observable external actions 的那种情况。这包括打印 action。

由此可以推出，在 Figure 9 中，Thread 2 中的指令不能被任意 reorder。如果执行了这种 reordering，Thread 2 就可能先打印，之后发生上下文切换到 Thread 1；而 Thread 1 将永远不会终止。

注意，Figure 9 中的程序只有有限 executions。由于 Thread 2 中没有阻塞操作，它在任何 execution 中都必须运行到完成。然而，我们希望允许该程序以一种无法被观察到终止的方式执行（如果运行 Thread 1 且从未执行上下文切换，就可能发生这种情况）。我们在对 observable behavior 进行形式化时需要完成的任务之一是：在“可以运行有限但无界步数”的程序和“可以运行无限步数”的程序之间不应做出区分。例如，如果 Figure 9 中对 volatile fields 的访问是通过在其周围加 locks 来实现的，那么 Thread 2 可能会 block 并且永远获取不到 lock。在这种情况下，程序将无限执行下去。

## 8. 令人惊讶且有争议的 Behaviors

Java memory model 的许多要求和目标都是直接且没有争议的（例如，正确同步的程序只表现出 sequentially consistent 的 behavior）。而关于要求的其他一些决定则引发了相当多的讨论；最终决定往往归结为品味与偏好问题，而非任何具体要求。

其中最微妙的一点是：在存在 data races 的程序中，某些类型的 behaviors 被认为表现出了一种不可接受的 “bait-and-switch（诱导偷换）” 循环推理。Figure 10 展示了一个这样的示例，其中大家决定 `r1 == r2 == r3 == 1` 这个 behavior 是不可接受的。在表现出这种 behavior 的 execution 中，只有 Thread 3 和 Thread 4 读取并写入 `x` 和 `y`。因此，这看起来是一个像 Figure 2 那样的 “out-of-thin-air” 示例。该示例与 Figure 2 的不同之处在于：在 Figure 10 中，Thread 2 *原本可能*向 `x` 写入 `1`，但它实际上并没有这么做。

**Figure 10: Prohibited “bait-and-switch” behavior（被禁止的 “bait-and-switch” behavior）**

初始状态：`x == y == z == 0`

| Thread 1 | Thread 2 | Thread 3 | Thread 4 |
| --- | --- | --- | --- |
| `1: z = 1` | `2: r1 = z` | `5: r2 = x` | `7: r3 = y` |
| | `3: if (r1 == 0)` | `6: y = r2` | `8: x = r3` |
| | `4:   x = 1` | | |

必须不允许 `r1 == r2 == r3 == 1`。

**Figure 11: A variant “bait-and-switch” behavior（一个变体的 “bait-and-switch” behavior）**

初始状态：`x == y == 0`

| Thread 1 | Thread 2 | Thread 3 |
| --- | --- | --- |
| `1: r1 = x` | `4: r2 = x` | `6: r3 = y` |
| `2: if (r1 == 0)` | `5: y = r2` | `7: x = r3` |
| `3:   x = 1` | | |

必须不允许 `r1 == r2 == r3 == 1`。

经过 Java 社区内部的大量讨论，大家决定允许此类 behaviors 会使得推理程序的 safety 性质变得过于困难。推理 Figure 10 中 Thread 3 和 Thread 4 的 behaviors 需要去推理 Thread 1 和 Thread 2，即使在我们试图推理 Thread 1 和 Thread 2 并未与 Thread 3 和 Thread 4 交互的 executions 时也是如此。

鉴于 Figure 10 中的 behavior 是不可接受的，Figure 11 中的 behavior 与之非常相似，似乎也有理由将其一并禁止（Figure 10 和 Figure 11 中的 behaviors 都被 Java memory model 所禁止）。

Figure 12 展示了一个与 Figure 11 非常相似的代码片段。然而，对于 Figure 12 中的代码，我们必须允许在 Figure 11 中被禁止的那个 behavior。我们这样做是因为该 behavior 可能源于广为人知且合理的 compiler transformations：

- compiler 可以推断出 `x` 和 `y` 唯一合法的值是 `0` 和 `1`。
- compiler 随后可以将第 4 行对 `x` 的 read 替换为读取 `1`，因为要么：
  - 在第 1 行从 `x` 读取到了 `1`，且中间没有 write；要么
  - 在第 1 行从 `x` 读取到了 `0`，在第 3 行向 `x` 赋值了 `1`，且中间没有 write。
- 通过 forward substitution，compiler 被允许将第 5 行变换为 `y = 1`。因为没有 dependencies，这一行可以成为 Thread 1 执行的第一个 action。

在执行了这些 transformations 之后，该程序的一次 sequentially consistent execution 就会产生问题中的那个 behavior。

**Figure 12: Behavior that must be allowed（必须被允许的 behavior）**

初始状态：`x == y == 0`

| Thread 1 | Thread 2 |
| --- | --- |
| `1: r1 = x` | `6: r3 = y` |
| `2: if (r1 == 0)` | `7: x = r3` |
| `3:   x = 1` | |
| `4: r2 = x` | |
| `5: y = r2` | |

compiler transformations 可以导致 `r1 == r2 == r3 == 1`。

Figure 11 中的 behavior 被禁止而 Figure 12 中的 behavior 被允许这一事实，或许令人惊讶。我们可以通过将 Thread 1 和 Thread 2 “inlining（内联）”到单个 thread 中，从 Figure 11 推导出 Figure 12。这表明，在一般情况下，thread inlining 在 Java memory model 下并不是合法的。

这是一个增加 happens-before 关系反而可能增加允许的 behaviors 数量的示例。这一性质可以被视为 Java memory model 处理 causality 方式（如第 4.2 节所述）的延伸。happens-before 关系被用来表达两个 actions 之间的因果关联；如果插入了额外的 happens-before 关系，因果关联就会发生改变。

可能还存在其他为编程语言定义可接受 memory model 的方法。然而，我们在 Java memory model 上投入了大量精力，考虑了十几种不同的方法。本文提出的方法（Java 5.0 标准的一部分）被发现是唯一可接受的方法。

## 9. 形式化 Model 的影响

第 2 节讨论了我们希望该 model 反映的一些性质。本节讨论这些性质是如何实现的。

### 9.1 面向实现者的考量

本节讨论新 Java memory model 影响 Java 平台实现者必须做出的决定的几种关键方式。请记住第 2 节中我们的关键非形式化要求之一：memory model 应允许尽可能多的 optimizations。

#### 9.1.1 Control Dependence

新 Java memory model 对实现者必须如何推理 Java 程序做出了微妙但深刻的改变。例如，control dependence 的标准定义假设 execution 总是会继续到达出口（exit）。在多线程程序中不能随意做这种假设。

考虑 Figure 13 中的程序。在 control dependence 的传统定义下，两个 thread 中的 writes 都不 control dependent 于循环 guards。这可能会导致 compiler 决定可以将这些 writes reorder 到循环之前。然而，这在 Java 中是不合法的。该程序实际上是正确同步的：在所有 sequentially consistent executions 中，两个 thread 都不会写入 shared variables，也不存在 data races（该图与 Figure 4 非常相似）。compiler 决不能 reorder 该示例中的 writes。

能够正确封装这一点的 control dependence 概念，在程序验证（program verification）语境下称为 *weak control dependence* [32]。在程序分析与变换（program analysis and transformation）语境下，这一性质也被重新表述为 *loop control dependence* [10]。

#### 9.1.2 Semantics 允许 Reordering

我们前面提到过，程序优化的一个关键概念是 reordering。我们在 Figure 1 中证明了，在单线程程序中不可观察的标准 compiler reorderings，在多线程程序中可能产生可观察的效果。然而，reorderings 在许多常见代码优化中至关重要，例如 instruction scheduling、register allocation、common subexpression elimination 和 redundant read elimination。

在本节中，我们证明这些 optimizations 所需的许多 reorderings 都是合法的。这并非合法 reorderings 的完整列表；其他 reorderings 可以从 model 中推导出来。然而，这展示了一批常见优化所使用的常见 reorderings 示例。具体而言，我们证明了：当对两个独立的 actions 进行 reordering 不会改变任何其他 actions 的 happens-before 关系时，这种 reordering 是合法的。

**Theorem 1.** 考虑程序 $P$ 以及通过将 $P$ 中两条相邻语句 $s_x$ 和 $s_y$ 进行 reorder 而得到的程序 $P'$。令 $s_x$ 为在 $P$ 中排在 $s_y$ 之前、在 $P'$ 中排在 $s_y$ 之后的语句。语句 $s_x$ 和 $s_y$ 可以是满足以下条件的任意两条语句：

- 对 $s_x$ 和 $s_y$ 进行 reordering 不会在任何有效 execution 中消除任何 transitive happens-before edges（它只会反转由 $s_x$ 和 $s_y$ 生成的 actions 之间的直接 happens-before edge）；
- 对 $s_x$ 和 $s_y$ 进行 reordering 不会将一个 action 提升（hoist）到无限循环之上；
- $s_x$ 和 $s_y$ 不是对同一个 variable 的 conflicting accesses；
- $s_x$ 和 $s_y$ 不都是 synchronization actions 或 external actions；并且
- $s_x$ 和 $s_y$ 的 intra-thread semantics 允许 reordering（例如，$s_x$ 不会写入一个被 $s_y$ 读取的寄存器）。

那么将 $P$ 变换为 $P'$ 是一个合法的 program transformation。

**Proof:**

假设我们有程序 $P'$ 的一个有效 execution $E'$。它有一个合法的 behaviors 集合 $B'$。为了证明将 $P$ 变换为 $P'$ 是合法的，我们需要表明存在 $P$ 的一个有效 execution $E$，它与 $E'$ 具有相同的 observable behaviors。

令 $x$ 为由 $s_x$ 生成的 action，$y$ 为由 $s_y$ 生成的 action。如果 $x$ 和 $y$ 被执行多次，我们对每次重复都重复此分析。

execution $E'$ 有一个 observable actions 集合 $O'$，execution $E$ 有一个 observable actions 集合 $O$。如果 $O$ 包含 $x$，那么 $O$ 也必须包含 $y$，因为 $x \xrightarrow{hb} y$ in $E$（注：此处按原文表述）。如果 $O'$ 不包含 $y$（因此 $y$ 不是 external action，因为它不得发生在无限序列的 actions 之后），我们可以改用 $O$ 作为 $E'$ 的 observable actions 集合：它们诱导出相同的 behavior。

由于 $E'$ 是合法的，我们有一个最终证明 $E$ 正当的 executions 序列 $E'_0, E'_1, \dots$。$E'_0$ 没有任何 committed actions，且对于所有 $i \ge 0$，$E'_i$ 被用来为被 commit 以产生 $E'_{i+1}$ 的额外 actions 提供正当性。

我们将证明可以使用 $E_i \equiv E'_i$ 来表明 $E \equiv E'$ 是 $P$ 的一个合法 execution。

如果 $x$ 和 $y$ 在 $E'_i$ 中都是 uncommitted 的，那么 $x$ 和 $y$ 之间的 happens-before ordering 不会改变 $E_i$ 和 $E'_i$ 中 actions 的可能 behaviors。任何 happens-before $x$ 或 $y$ 的 action 都同时 happens-before 它们两者。如果 $x$ 或 $y$ 中的任何一个 happens-before 某个 action，那么它们两者都 happens-before 该 action（当然，$x$ 和 $y$ 本身除外）。因此，对 $x$ 和 $y$ 进行 reordering 不会影响任何 uncommitted read 所看到的 write。类似地，这种 reordering 不会影响在 commit 某个 read 时，该 read 可以被安排去看到哪个（如果有的话）未正确同步的 write。

如果 $E'_i$ 被用来为在 $E'_{i+1}$ 中 commit $x$ 提供正当性，那么 $E_i$ 也可以被用来为在 $E_{i+1}$ 中 commit $x$ 提供正当性。对 $y$ 同理。

如果 $x$ 或 $y$ 中的一个或两个在 $E'_i$ 中已经被 committed，它同样可以在 $E_i$ 中被 committed 而不会有任何不同表现，但有一个需要注意的地方（caveat）。如果 $y$ 是一个 lock 或 volatile read，在 $E'_i$ 中 commit $x$ 可能会迫使一些 happens-before $y$ 的 synchronization actions 在 $E'_i$ 中也被 committed。然而，我们被允许在 $E_i$ 中 commit 那些 actions，因此这不会影响 $E_i$ 的存在。

因此，用于为 $E'$ 提供正当性的 executions 序列也将为 $E$ 提供正当性，该 program transformation 是合法的。 $\square$

#### 9.1.3 其他 Code Transformations

尽管 Java memory model 并不是通过“哪些 transformations 是合法的”来定义的，但可以基于该 model 推导出某个 transformation 的合法性。例如：

- thread-local objects 上的 synchronization 可以被忽略或完全移除（需要注意的一点是，像 `wait` 和 `notify` 这样的方法调用必须遵守正确的 semantics——例如，即使 lock 是 thread-local 的，在执行 `wait` 时也必须已经获取了它）；
- 冗余的 synchronization（例如，当从同一个对象的另一个 `synchronized` 方法中调用某个 `synchronized` 方法时）可以被忽略或移除；
- thread-local objects 的 volatile fields 可以被当作普通 fields 对待。

### 9.2 面向程序员的考量

该 memory model 提供给程序员的最重要性质是：如果一个程序是正确同步的，就无需担心 reorderings。本节我们证明这一性质在 Java memory model 中成立。首先，我们证明一个引理：当每次 read 都看到一个 happens-before 它的 write 时，产生的 execution 会以 sequentially consistent 的方式运行。然后我们表明，在正确同步程序的 executions 中，reads 只能看到 happens-before 它们的 writes。因此，根据该引理，这类程序产生的 behavior 是 sequentially consistent 的。

**Figure 13: Correctly Synchronized Program（正确同步的程序）**

初始状态：`x == y == 0`

| Thread 1 | Thread 2 |
| --- | --- |
| `do { r1 = x;` | `do { r2 = y;` |
| `} while (r1 == 0);` | `} while (r2 == 0);` |
| `y = 42;` | `x = 42;` |

正确同步，因此非终止（non-termination）是唯一合法的 behavior。

#### 9.2.1 正确同步的程序只表现出 Sequentially Consistent 的 Behaviors

**Lemma 2.** 考虑正确同步程序 $P$ 的一个在 Java memory model 下合法的 execution $E$。如果在 $E$ 中每次 read 都看到一个 happens-before 它的 write，则 $E$ 具有 sequentially consistent 的 behavior。

**Proof:**

由于该 execution 在 memory model 下是合法的，该 execution 是 happens-before consistent 且 synchronization order consistent 的。

对 execution 中 actions 的 happens-before edges 进行 topological sort，会得到一个与 program order 和 synchronization order 一致的 total order。令 $r$ 为 $E$ 中第一个没有看到排序后最近的 conflicting write $w$、而是看到了 $w'$ 的 read。令 $E$ 的 topological sort 为 $\alpha w' \beta w \gamma r \delta$。

令 $\alpha w' \beta w \gamma r' \delta'$ 为某个 execution $E'$ 的 topological sort。$E'$ 的构造与 $E$ 完全相同，只是用 action $r'$ 代替了 $r$；$r'$ 与 $r$ 完全相同，除了它看到的是 $w$；$\delta'$ 是该程序的任意 sequentially consistent 补全，其中每次 read 都看到之前的 conflicting write。

execution $E'$ 是 sequentially consistent 的，并且不存在 $w' \xrightarrow{hb} w \xrightarrow{hb} r$，因此 $P$ 不是正确同步的。

故不存在这样的 $r$，该程序具有 sequentially consistent 的 behavior。 $\square$

**Theorem 3.** 如果正确同步程序的一个 execution $E$ 在 Java memory model 下是合法的，那么它也是 sequentially consistent 的。

**Proof:** 根据 Lemma 2，如果 execution $E$ 不是 sequentially consistent 的，那么必定存在一个 read $r$，它看到了一个并不 happens-before $r$ 的 write $w$。该 read 必须是 committed 的，因为否则它不可能看到一个不 happens-before 它的 write。这类 reads 可能有多个；如果是这样，令 $r$ 为其中第一个被 committed 的 read。令 $E_i$ 为用来为 commit $r$ 提供正当性的 execution。

在考虑由此产生的 committed actions 集合的所有 executions 中，committed actions 和正在被 commit 的 actions 之间的相对 happens-before order 必须保持不变。因此，如果我们在 $E$ 中没有 $w \xrightarrow{hb} r$，那么在 commit $r$ 时，我们在 $E_i$ 中也没有 $w \xrightarrow{hb} r$。

由于 $r$ 是第一个被 committed 的、且没有看到 happens-before 它的 write 的 read，因此 $E_i$ 中每个已 committed 的 read 都必须看到 happens-before 它的 write。未 committed 的 reads 总是看到 happens-before 它们的 writes。因此，$E_i$ 中的每次 read 都看到 happens-before 它的 write，并且在 $E_i$ 中存在一个 write $w$，它相对于 $r$ 没有被 happens-before ordering 排序。

根据 happens-before edges 对 $E_i$ 中的 actions 进行 topological sort，会得到一个与 program order 和 synchronization order 一致的 total order。这为一个 sequentially consistent execution 给出了一个 total order，在该 execution 中 conflicting accesses $w$ 和 $r$ 没有被 happens-before edges 排序。然而，Lemma 2 表明，正确同步程序中每次 read 都看到 happens-before 它的 write 的 executions 必须是 sequentially consistent 的。因此，该程序不是正确同步的。这是一个矛盾。 $\square$

## 10. 相关工作

硬件体系结构推动了关于 memory models 的大多数先前工作。Lamport 提供了关于 memory models 最早的讨论之一 [25]，其中给出了被广泛使用的 sequential consistency 定义。学术界和商业硬件中也提出了几种 relaxed models [4, 6, 12, 17, 19, 31, 40, 43]。Adve 和 Gharachorloo 为这项工作提供了一篇入门教程 [3]。Adve 和 Hill [4, 6] 以及 Gharachorloo 等人 [17] 首次为 memory models 形式化了 data-race-free（或 properly-labeled [17]）程序的 sequential consistency 性质。data-race-free 工作也观察到像 happens-before 这样的 models 不足以提供这一性质 [6, 7]。

在软件分布式共享内存（software distributed shared-memory）的运行时系统领域，也有大量关于 relaxed models 的工作 [9, 22]。这项工作的大部分都建立在硬件 models 的基础之上。

我们的工作主要受编程语言要求的驱动，这与硬件驱动的 memory models 有显著差异。具体而言，out-of-thin-air 要求源于编程语言的 security 和 safety 性质。以不禁止 compiler transformations 的方式将这一要求形式化是极具挑战性的。特别是，compiler 可能执行的分析和变换的数量本质上是无限的。因此，设计一个不干扰期望的 compiler transformations 的 memory model 要困难得多；干扰也是不可取的，因为这将要求对当前的 compilers 进行重大重构并招致显著的性能惩罚。

毫不奇怪，所有上述硬件驱动的 memory models，要么为未正确同步的程序允许不可接受的 out-of-thin-air behavior（例如，允许 Figure 2 中展示的 behavior），要么不允许像 Figure 5 和 Figure 6 中展示的那种打破依赖的 transformations。

在诸如 C [23] 和 C++ [41] 这样的编程语言中，threads 不是语言规范的一部分。相反，像 POSIX threads (pthreads) [27] 这样的库支持多线程。由于 C/C++ 规范不谈论 threads，而 pthreads 规范不谈论 C/C++ 语言特性，semantics 的各种元素可能被留作未规定。例如，不清楚 double-checked locking [37] 在 C 中是否像各种出版物描述的那样有效，或者是否有某种修改使其有效。相比之下，Java 规范明确指出，标准的 double-checked locking idiom 只有在被检查的 field 是 volatile 时才有效。

在原 Java memory model 的缺陷被指出之后 [33]，出现了许多替换 Java memory model 的提案。其中大多数都基于最初用于硬件 memory models 的技术。

这些修订 Java memory model 的各种提案在许多细节上存在差异，例如它们是否允许移除 thread-local objects 上的 synchronization，以及它们是否为 final fields 定义特殊的 semantics。由于篇幅限制，我们无法列举这项工作与先前提案之间的所有差异。然而，先前修订 Java memory model 的提案都没有充分处理涉及 data and control dependences 表面 reordering 的情况，如 Figure 5 和 Figure 6 所示。甚至本文两位作者先前的工作 [28] 中也存在这一缺陷。SC- model [5] 处理了 Figure 5 和 Figure 6，但没有处理 Figure 10。

Maessen、Arvind 和 Shen [8] 提出了一种基于 Commit / Reconcile / Fence 协议 [39] 的 Java threads 操作 semantics。CRF semantics 禁止对 control and data dependences 进行 reordering，因此禁止了 Figure 5 和 Figure 6 中的 behaviors。

Yang、Gopalakrishnan 和 Lindstrom [44, 45] 尝试使用一个统一的 memory model（称为 UMM）来刻画 [8, 28, 29] 中采用的方法。他们也 [44] 使用相同的记号提出了他们自己的 Java memory model。在他们的 semantics 中，只有当某个 action 保证在所有 executions 中都会发生时，它才能被提前执行。这禁止了多种可能的 optimizations，包括 Figure 5 和 Figure 6 中看到的 transformation。

Kotrajaras [24] 提出了一个基于原缺陷 model 的 Java memory model。它不仅受困于该 model 的复杂性，还受困于其对单一全局共享内存的依赖。

Saraswat [36] 提出了一个基于“求解 actions 之间约束系统的唯一 fixed point”而非依赖 control and data dependence 的 Java memory model。因此，Saraswat 的 model 允许 Figure 5 中的 behavior；给定每次 read 所看到的 writes，存在唯一的 fixed point 解。然而，Saraswat 的 model 不允许 Figure 6 中的 behavior；在那个示例中，给定 reads 到 writes 的绑定，存在多个 fixed-point 解。

ECMA 关于 Common Language Infrastructure (CLI) 的规范提供了一个 memory model [13]。然而，它是模糊且非形式化的；因此，似乎不可能确定该 model 是允许还是禁止诸如 Figure 2、4–6 和 10–13 中展示的 behaviors。同样值得注意的是，一些微软工程师发表的文章 [11] 声称 CLI 规范过于宽松，并且他们作为微软核心库的一部分所编写的代码根据 ECMA 规范将无法工作。

## 11. 结论

在本文中，我们概述了编程语言 memory model 所需的性质，并概述了如何实现这些性质。由此产生的 model 平衡了两个关键需求：它为实现者在执行 code transformations 和 optimizations 的能力上提供了灵活性，同时它也为编写并发代码的程序员提供了一个清晰而简单的编程 model。

该 model 在几个关键方面满足了程序员的需求：

- 对于 data-race-free 程序，它允许程序员使用 sequential consistency 这种简单的 semantics 来推理他们的程序，而无需关心任何 compiler 和 hardware transformations。
- 它为存在 data races 时程序的行为提供了清晰的定义，包括迄今为止对 causality 的危险性及其避免方式最全面的处理。

本文澄清并形式化了这些需求，将其与 compilers 和处理器体系结构中常见的各种 optimizations 和 program transformations 进行了仔细平衡。它还提供了证明技术以确保该 model 准确而仔细地反映了这种平衡。正是这种平衡给了我们必要的信心，使我们能够将这一 model 作为 Java 编程语言并发性的基础。

## Acknowledgments

Many other people have made significant contributions to this work, all those who participated in discussions on the JMM mailing list. The total set of people that have contributed is far too large to enumerate, but certain people made particularly significant contributions, including Doug Lea, Victor Luchangco, Jan-Willem Maessen, Hans Boehm, Joseph Bowbeer, and David Holmes. We also thank Mark Hill for comments on this paper.

## 12. REFERENCES

[1] Ada Joint Program Office. Ada 95 Rationale. Intermetrics, Inc., Cambridge, Massachusetts, 1995.

[2] Sarita Adve. Designing Memory Consistency Models for Shared-Memory Multiprocessors. PhD thesis, University of Wisconsin, Madison, December 1993. Ph.D. Thesis.

[3] Sarita Adve and Kourosh Gharachorloo. Shared memory consistency models: A tutorial. IEEE Computer, 29(12):66–76, 1996.

[4] Sarita Adve and Mark Hill. Weak ordering—A new definition. In Proc. of the 17th Annual Int'l Symp. on Computer Architecture (ISCA'90), pages 2–14, 1990.

[5] Sarita V. Adve. The SC- memory model for Java, 2004. http://www.cs.uiuc.edu/∼sadve/jmm.

[6] Sarita V. Adve and Mark D. Hill. A unified formalization of four shared-memory models. IEEE Trans. on Parallel and Distributed Systems, 4(6):613–624, June 1993.

[7] Sarita V. Adve and Mark D. Hill. Sufficient conditions for implementing the data-race-free-1 memory model. Technical Report #1107, Computer Sciences Department, University of Wisconsin-Madison, September 1992.

[8] Arvind, Jan-Willem Maessen, and Xiaowei Shen. Improving the Java memory model using CRF. In OOPSLA, pages 1–12, October 2000.

[9] John K. Bennett, John B. Carter, and Willy Zwanaepoel. Adaptive software cache management for distributed shared memory architectures. In Proc. 17th Annual Intl. Symp. on Computer Architecture, May 1990.

[10] Gianfranco Bilardi and Keshav Pingali. A Framework for Generalized Control Dependence. In ACM SIGPLAN 1996 Conference on Programming Language Design and Implementation, Philadelphia, Pennsylvania, United States, June 1996.

[11] Christopher Brumme. C# memory model. http://blogs.msdn.com/cbrumme/archive/2003/05/17/51445.apx.

[12] Michel Dubois, Christoph Scheurich, and Faye A. Briggs. Memory access buffering in multiprocessors. In Proc. 13th Ann. Intl. Symp. on Computer Architecture, pages 434–442, June 1986.

[13] ECMA. Common Language Infrastructure (CLI), December 2002. http://www.ecma-international.org/publications/standards/Ecma-335.htm.

[14] Kourosh Gharachorloo. Memory consistency models for shared-memory multiprocessors. PhD thesis, Stanford University, 1996.

[15] Kourosh Gharachorloo, Sarita V. Adve, Anoop Gupta, John L. Hennessy, and Mark D. Hill. Programming for different memory consistency models. Journal of Parallel and Distributed Computing, 15(4):399–407, August 1992.

[16] Kourosh Gharachorloo, Anoop Gupta, and John Hennessy. Two techniques to enhance the performance of memory consistency models. In Proc. Intl. Conf. on Parallel Processing, pages I355–I364, 1991.

[17] Kourosh Gharachorloo, Daniel Lenoski, James Laudon, Phillip Gibbons, Anoop Gupta, and John Hennessy. Memory consistency and event ordering in scalable shared-memory multiprocessors. In Proc. 17th Ann. Intl. Symp. on Computer Architecture, pages 15–26, May 1990.

[18] James Gosling, Bill Joy, and Guy Steele. The Java Language Specification. Addison Wesley, 1996.

[19] IBM System/370 Principles of Operation, May 1983. Publication Number GA22-7000-9, File Number S370-01.

[20] Java Specification Request (JSR) 133. Java Memory Model and Thread Specification Revision, 2004. http: //jcp.org/jsr/detail/133.jsp.

[21] The Java memory model. Mailing list and web page. http://www.cs.umd.edu/ users/ pugh/ java/ memoryModel.

[22] Pete Keleher, Alan L. Cox, and Willy Zwaenepoel. Lazy release consistency for software distributed shared memory. In Proc. 19th Ann. Intl. Symp. on Computer Architecture, pages 13–21, 1992.

[23] B. W. Kernighan and D. M. Ritchie. The C Programming Language. Prentice Hall, second edition, 1988.

[24] Vishnu Kotrajaras. Towards an Improved Memory Model for Java. PhD thesis, Department of Computing, Imperial College, August 2001.

[25] Leslie Lamport. Time, clocks, and the ordering of events in a distributed system. CACM, 21(7):558–564, 1978.

[26] Leslie Lamport. How to make a multiprocessor computer that correctly executes multiprocess programs. IEEE Transactions on Computers, 9(29):690–691, 1979.

[27] Bil Lewis and Daniel J. Berg. Multithreaded programming with pthreads. Sun Microsystems, 2550 Garcia Avenue, Mountain View, CA 94043, USA, 1998.

[28] Jeremy Manson and William Pugh. Core semantics of multithreaded Java. In ACM Java Grande Conference, June 2001.

[29] Jeremy Manson and William Pugh. Semantics of Multithreaded Java. Technical Report CS-TR-4215, Dept. of Computer Science, University of Maryland, College Park, March 2001.

[30] Jeremy Manson and William Pugh. Requirements for Programming Language Memory Models. In PODC Workshop on Concurrency and Synchronization in Java Programs, St. John's, Newfoundland, Canada, July 2004.

[31] C. May et al., editors. The PowerPC Architecture: A Specification for a New Family of RISC Processors. Morgan Kaufmann, San Francisco, 1994.

[32] Andy Podgurski and Lori Clarke. A formal model of program dependences and its implications for software testing debugging and maintenance. IEEE Transactions on Software Engineering, 1990.

[33] William Pugh. Fixing the Java memory model. In ACM Java Grande Conference, June 1999.

[34] William Pugh. The Java memory model is fatally flawed. Concurrency: Practice and Experience, 12(1):1–11, 2000.

[35] Parthasarathy Ranganathan, Vijay S. Pai, and Sarita V. Adve. Using speculative retirement and larger instruction windows to narrow the performance gap between memory consistency models. In Proceedings of the 9th Annual ACM Symposium on Parallel Algorithms and Architectures, pages 199–210, 1997.

[36] Vijay Saraswat. Concurrent Constraint-based Memory Machines: A framework for Java Memory Models. Technical report, IBM TJ Watson Research Center, March 2004.

[37] Douglas Schmidt and Tim Harrison. Double-checked locking: An optimization pattern for efficiently initializing and accessing thread-safe objects. In 3rd Annual Pattern Languages of Program Design Conference, 1996.

[38] Dennis Shasha and Marc Snir. Efficient and correct execution of parallel programs that share memory. ACM Trans. on Programming Languages and Systems, 10(2):282–312, April 1988.

[39] Xiaowei Shen, Arvind, and Larry Rudolph. Commit-reconcile & fences (CRF): A new memory model for architects and compiler writers. Proceedings of the 26th International Symposium on Computer Architecture, 1999.

[40] R. L. Sites and R. T. Witek, editors. Alpha AXP Architecture Reference Manual. Digital Press, Boston, 1995. 2nd edition.

[41] Bjarne Stroustrup. The C++ Programming Language. Addison-Wesley Longman, Reading Mass. USA, 3rd edition, 1997.

[42] Z. Sura, C.-L. Wong, X. Fang, J. Lee, S. Midkiff, and D. Padua. Automatic implementation of programming language consistency models. In Proc. of the 15th International Workshop on Languages and Compilers for Parallel Computing (LCPC'02), 2002. To appear Lecture Notes in Computer Science, Springer-Verlag.

[43] David Weaver and Tom Germond. The SPARC Architecture Manual, version 9. Prentice-Hall, 1994.

[44] Yue Yang, Ganesh Gopalakrishnan, and Gary Lindstrom. Specifying Java thread semantics using a uniform memory model. In ACM Java Grande Conference, November 2001.

[45] Yue Yang, Ganesh Gopalakrishnan, and Gary Lindstrom. Formalizing the Java memory model for multithreaded program correctness and optimization. Technical Report UUCS-02-011, University of Utah, April 2002.
