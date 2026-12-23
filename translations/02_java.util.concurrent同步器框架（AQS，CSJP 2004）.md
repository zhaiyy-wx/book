# The java.util.concurrent Synchronizer Framework

> Doug Lea, CSJP'04, July 26, 2004, St John's, Newfoundland, CA.

**作者**：Doug Lea
SUNY Oswego, Oswego NY 13126
dl@cs.oswego.edu

## 摘要

J2SE1.5 的 `java.util.concurrent` 包中的大多数 **synchronizer**（如 lock、barrier 等），都是基于 `AbstractQueuedSynchronizer` 类构建的一个小型框架实现的。该框架为原子地管理 synchronization state、阻塞与解除阻塞线程以及排队提供了通用机制。本文描述了这一框架的设计动机、设计方案、实现细节、使用方法以及性能表现。

**Categories and Subject Descriptors**：D.1.3 [Programming Techniques]: Concurrent Programming – Parallel Programming
**General Terms**：Algorithms, Measurement, Performance, Design.
**Keywords**：Synchronization, Java

## 1. 引言

Java™ 发行版 J2SE-1.5 引入了 `java.util.concurrent` 包，这是一组通过 Java Community Process (JCP) 的 Java Specification Request (JSR) 166 创建的中层并发支持类。在这些组件中，包含了一组 **synchronizer**——即维护内部 synchronization state（例如表示某个 lock 当前是已锁定还是未锁定）的 abstract data type (ADT) 类，它们提供用于更新和检查该状态的操作，以及至少一个在状态需要时使调用线程阻塞、并在其他线程更改 synchronization state 允许其继续时恢复执行的方法。常见示例包括各种形式的 mutual exclusion lock、read-write lock、semaphore、barrier、future、event indicator 以及 handoff queue。

众所周知（例如见 [2]），几乎任何一种 synchronizer 都可以用来实现几乎任何另一种 synchronizer。例如，可以用 reentrant lock 构建 semaphore，反之亦然。然而，这样做通常会带来相当大的复杂性、开销和不灵活性，至多只能算是一种二流的工程选择。此外，从概念上讲这也不够优雅。如果这些结构中没有哪一个在本质上比其他的更原始，开发者就不应该被迫随意挑选其中之一作为构建其他结构的基础。相反，JSR166 建立了一个以 `AbstractQueuedSynchronizer` 类为核心的小型框架，提供了该包中大多数内置 synchronizer 以及用户自定义类共同使用的基础机制。

本文余下部分将讨论该框架的需求、设计与实现背后的核心思想、典型用法，以及展示其性能特征的测量结果。

## 2. 需求

### 2.1 功能（Functionality）

synchronizer 具有两类方法 [7]：至少一个 **acquire** 操作，用于阻塞调用线程，除非/直到 synchronization state 允许其继续执行；以及至少一个 **release** 操作，用于以可能允许一个或多个阻塞线程解除阻塞的方式更改 synchronization state。

`java.util.concurrent` 包并未为 synchronizer 定义单一统一的 API。有些通过公共接口（如 `Lock`）定义，而另一些则只包含专用版本。因此，acquire 和 release 操作在不同类中具有多种名称和形式。例如，`Lock.lock`、`Semaphore.acquire`、`CountDownLatch.await` 和 `FutureTask.get` 方法都映射到该框架中的 acquire 操作。然而，该包在不同类之间保持了一致的约定，以支持一系列常见的用法选项。只要语义上有意义，每个 synchronizer 都支持：

- **非阻塞**同步尝试（例如 `tryLock`）以及阻塞版本。
- **可选的 timeout**，使应用程序可以放弃等待。
- **通过 interrupt 实现的可取消性**（cancellability），通常拆分为两个 acquire 版本：一个可取消，一个不可取消。

synchronizer 还可以根据其管理的状态类型进行区分：一种只管理 **exclusive state**——即每次只允许一个线程通过可能的阻塞点继续执行；另一种可能管理 **shared state**，即多个线程至少在某些时候可以同时继续执行。普通的 lock 类当然只维护 exclusive state，但例如 counting semaphore 可以被许可计数范围内的任意多个线程同时获取。为了具有广泛的实用性，框架必须同时支持这两种操作模式。

`java.util.concurrent` 包还定义了 `Condition` 接口，用于支持可能与 exclusive `Lock` 类关联的 monitor 风格的 await/signal 操作，其实现与所关联的 `Lock` 类在本质上是紧密耦合的。

### 2.2 性能目标（Performance Goals）

Java 内置锁（通过 `synchronized` 方法和代码块访问）长期以来一直是性能关注的焦点，关于其构建的文献也相当丰富（例如 [1]、[3]）。然而，这类工作的主要关注点在于最小化空间开销（因为任何 Java 对象都可以充当锁），以及在 uniprocessor 上主要用于单线程上下文时最小化时间开销。这两点对于 synchronizer 来说都不是特别重要：程序员只在需要时才构造 synchronizer，因此没有必要去压缩本来会被浪费的空间；而且 synchronizer 几乎完全用于多线程设计中（且越来越多地运行在 multiprocessor 上），在这种情况下至少偶尔的 contention 是可以预期的。因此，JVM 通常采用的策略——主要针对 zero-contention 场景优化锁，而将其他情况留给不太可预测的 "slow paths" [12]——对于重度依赖 `java.util.concurrent` 的典型多线程服务器应用程序并不是正确的做法。

相反，这里的主要性能目标是 **scalability**：即使在（尤其是当）synchronizer 存在 contention 时，也能可预测地保持效率。理想情况下，无论有多少个线程试图通过一个同步点，所需开销都应当是恒定的。主要目标之一是最小化这样一段总时间：某个线程已经获准通过同步点，但实际上尚未通过。不过，这必须与资源考量相权衡，包括总 CPU 时间需求、memory traffic 和线程调度开销。例如，spinlock 通常比 blocking lock 具有更短的 acquisition 时间，但通常会浪费 CPU 周期并产生 memory contention，因此并不经常适用。

这些目标贯穿两种常见的使用风格。大多数应用程序应当最大化 aggregate throughput，最多只能容忍关于不发生 starvation 的概率性保证。然而，在资源控制等应用程序中，维持线程间访问的 **fairness** 远比吞吐量重要，宁可容忍较差的 aggregate throughput。没有任何框架能够替用户在这些相互冲突的目标之间做决定；相反，框架必须能够容纳不同的 fairness 策略。

无论内部设计得多么精良，synchronizer 在某些应用程序中仍然会成为性能瓶颈。因此，框架必须提供监控和检查基本操作的能力，使用户能够发现并缓解瓶颈。这至少（也是最有用的）意味着需要提供一种方法来确定当前有多少个线程处于阻塞状态。

## 3. 设计与实现

synchronizer 背后的基本思想非常直接。一次 acquire 操作的流程如下：

```java
while (synchronization state does not allow acquire) {
    enqueue current thread if not already queued;
    possibly block current thread;
}
dequeue current thread if it was queued;
```

一次 release 操作的流程如下：

```java
update synchronization state;
if (state may permit a blocked thread to acquire)
    unblock one or more queued threads;
```

支持这些操作需要以下三个基本组件的协调配合：

- 原子地管理 synchronization state
- 阻塞与解除阻塞线程（blocking and unblocking threads）
- 维护队列（maintaining queues）

理论上也许可以创建一个允许这三个部分各自独立变化的框架，但那样既不够高效也不够易用。例如，队列节点中保存的信息必须与解除阻塞所需的信息相契合，而导出方法的签名也取决于 synchronization state 的性质。

synchronizer 框架的核心设计决策是：为这三个组件各自选择一种具体实现，同时在使用方式上仍允许广泛的选项。这有意限制了适用范围，但提供了足够高的效率，使得在其适用的场景下，几乎没有理由不去使用该框架（转而从头构建 synchronizer）。

### 3.1 Synchronization State

`AbstractQueuedSynchronizer` 类仅使用单个（32bit）`int` 来维护 synchronization state，并导出 `getState`、`setState` 和 `compareAndSetState` 操作来访问和更新该状态。这些方法进而依赖 `java.util.concurrent.atomic` 的支持，在读写上提供符合 JSR133（Java Memory Model）规范的 volatile 语义，并通过访问原生的 compare-and-swap 或 load-linked/store-conditional 指令来实现 `compareAndSetState`——只有当状态等于给定预期值时，才将其原子地设置为给定新值。

将 synchronization state 限制为 32bit 的 `int` 是一个务实的决定。尽管 JSR166 也提供了对 64bit `long` 字段的原子操作，但在相当多的平台上这些操作仍必须通过内部锁来模拟，导致由此构建的 synchronizer 性能不佳。未来很可能会增加第二个专门用于 64bit 状态（即带有 `long` 控制参数）的基类。不过目前还没有充分的理由将其纳入该包中。当前 32 位足以满足大多数应用程序的需求。整个 `java.util.concurrent` 包中只有一个 synchronizer 类——`CyclicBarrier`——需要更多位数来维护状态，因此它改用了锁（就像该包中大多数更高级的工具类一样）。

基于 `AbstractQueuedSynchronizer` 的具体类必须依据这些导出的状态方法来定义 `tryAcquire` 和 `tryRelease` 方法，以控制 acquire 和 release 操作。如果成功获取了同步状态，`tryAcquire` 方法必须返回 `true`；如果新的 synchronization state 可能允许未来的 acquire 操作，`tryRelease` 方法必须返回 `true`。这些方法接受单个 `int` 参数，可用于传递期望的状态；例如在 reentrant lock 中，用于在从 condition wait 返回后重新获取锁时恢复递归计数（recursion count）。许多 synchronizer 不需要这样的参数，因此直接忽略它即可。

### 3.2 Blocking

在 JSR166 之前，Java 没有提供任何 API 来为不基于内置 monitor 的 synchronizer 阻塞和解除阻塞线程。仅有的候选方法是 `Thread.suspend` 和 `Thread.resume`，但它们根本无法使用，因为存在一个无法解决的竞态问题（race problem）：如果解除阻塞的线程在阻塞线程执行 `suspend` 之前调用了 `resume`，那么 `resume` 操作将不会产生任何效果。

`java.util.concurrent.locks` 包包含了一个 `LockSupport` 类，其提供的方法解决了这一问题。`LockSupport.park` 方法会阻塞当前线程，除非或直到已经发出了一次 `LockSupport.unpark`（也允许 spurious wakeup）。对 `unpark` 的调用不会进行“计数”，因此在一次 `park` 之前的多次 `unpark` 只会解除单次 `park` 的阻塞。此外，这种机制是 **per-thread** 的，而不是 **per-synchronizer** 的。线程在新的 synchronizer 上调用 `park` 时，可能会因为先前使用遗留下来的 `unpark` 而立即返回。不过，如果没有新的 `unpark`，它的下一次调用将会阻塞。虽然可以显式清除这一状态，但并不值得这么做。在确实需要时多次调用 `park` 反而更高效。

这种简单机制在某种程度上类似于 Solaris-9 线程库 [11]、WIN32 的 "consumable events" 以及 Linux NPTL 线程库中的机制，因此能够高效地映射到 Java 运行的最常见平台。（不过，当前在 Solaris 和 Linux 上的 Sun Hotspot JVM 参考实现为了契合现有运行时设计，实际上使用了 pthread condvar。）`park` 方法还支持可选的相对和绝对 timeout，并与 JVM 的 `Thread.interrupt` 支持集成——中断一个线程会使其 unpark。

### 3.3 Queues

该框架的核心是维护被阻塞线程的队列，这里将其限制为 **FIFO queue**。因此，该框架不支持基于优先级的同步。

如今几乎没有什么争议：同步队列最合适的选择是 **non-blocking data structure**，它们自身不需要借助更底层的锁来构建。其中主要有两类候选方案：Mellor-Crummey and Scott (MCS) locks [9] 的变体，以及 Craig, Landin, and Hagersten (CLH) locks [5][8][10] 的变体。历史上，CLH lock 只用于 spinlock。然而，由于 CLH lock 更容易改造以处理 cancellation 和 timeout，它看起来比 MCS 更适合用于 synchronizer 框架，因此被选为基础。最终的设计已经与原始 CLH 结构相去甚远，有必要加以解释。

CLH 队列其实并不太像常规队列，因为它的入队和出队操作与其作为锁的用途紧密绑定。它是一个通过两个可原子更新的字段 `head` 和 `tail` 访问的链式队列，两者最初都指向一个 dummy node。

新节点 `node` 通过原子操作入队：

```java
do {
    pred = tail;
} while (!tail.compareAndSet(pred, node));
```

每个节点的释放状态（release status）保存在它的前驱节点（predecessor node）中。因此，spinlock 的“自旋”看起来像这样：

```java
while (pred.status != RELEASED) ; // spin
```

自旋结束后的出队操作，只需将 `head` 字段设置为刚刚获得锁的节点：

```java
head = node;
```

CLH lock 的优点包括：入队和出队快速、lock-free 且 obstruction-free（即使在 contention 下，总会有一个线程在插入竞争中胜出并继续推进）；检测是否有线程在等待也非常快速（只需检查 `head` 是否等于 `tail`）；此外，释放状态是分散存储的，避免了一定的 memory contention。

在最初版本的 CLH lock 中，节点之间甚至没有连接指针。在 spinlock 中，`pred` 变量可以作为局部变量保存。但 Scott 和 Scherer [10] 指出，通过在节点内部显式维护前驱字段（predecessor field），CLH lock 可以处理 timeout 和其他形式的 cancellation：如果某个节点的前驱取消了，该节点可以向前滑动，转而使用更前一个节点的 status 字段。

将 CLH 队列用于 blocking synchronizer 所需的主要额外修改，是为节点提供一种高效定位其后继节点（successor）的方法。在 spinlock 中，节点只需修改自身状态，其后继在下次自旋时就能注意到，因此无需链接指针。但在 blocking synchronizer 中，节点必须显式唤醒（unpark）其后继节点。

`AbstractQueuedSynchronizer` 的队列节点包含一个指向其后继节点的 `next` 链接。但因为目前没有适用于通过 `compareAndSet` 对双向链表节点进行 lock-free 原子插入的技术，这个链接并不是作为插入的一部分原子设置的，而是在插入之后简单赋值：

```java
pred.next = node;
```

这一点体现在所有使用场景中：`next` 链接仅被当作一条优化路径。如果通过某个节点的 `next` 字段看起来没有后继节点（或后继节点看起来已被取消），总是可以从链表尾部 `tail` 开始，沿着 `pred` 字段向后遍历，以准确检查是否真的存在后继节点。

第二组修改是将每个节点中保存的 `status` 字段用于控制 **阻塞** 而非自旋。在 synchronizer 框架中，排队的线程只有通过具体子类定义的 `tryAcquire` 方法后，才能从 acquire 操作返回；单个 “released” 位是不够的。但仍然需要控制，以确保活跃线程只有在位于队列头部时才被允许调用 `tryAcquire`；此时它仍可能获取失败并（重新）阻塞。这不需要 per-node 的状态标志，因为可以通过检查当前节点的前驱是否为 `head` 来确定权限。并且与 spinlock 不同，这里读取 `head` 不会产生足以需要复制副本的 memory contention。然而，cancellation 状态仍然必须保存在 `status` 字段中。

队列节点的 `status` 字段还被用来避免对 `park` 和 `unpark` 的不必要调用。虽然作为阻塞原语这些方法相对较快，但它们在 Java 与 JVM 运行时和/或操作系统之间的边界切换上仍存在可避免的开销。在调用 `park` 之前，线程会设置一个 "signal me" 位，然后再次检查同步状态和节点状态，确认无误后才调用 `park`。释放线程则会清除该状态位。这种做法经常能避免线程进行不必要的阻塞尝试，对于那些“等待下一个有资格的线程获取锁所损失的时间会放大其他 contention 效应”的 lock 类来说尤其值得。这也避免了释放线程在后继节点尚未设置 signal 位时就去定位后继节点，从而消除了大部分因为 `next` 字段看似为 null 而不得不遍历多个节点的情况（除非 signalling 恰好与 cancellation 同时发生）。

![CLH 队列节点结构](https://doc.pic.zhaiyy.cn/translations/02_AQS_DougLea/fig_clh_queue.png)

synchronizer 框架所使用的 CLH lock 变体与其他语言中所用版本最主要的区别，或许在于它依赖 garbage collection 来管理节点的存储回收，从而避免了复杂性和开销。不过，依赖 GC 仍然需要在确定不再需要链接字段时将其置为 null。这通常可以在出队时完成。否则，未使用的节点将仍然可达，导致无法被回收。

其他一些细微调优——包括在首次发生 contention 时对 CLH 队列所需的初始 dummy node 进行延迟初始化——在 J2SE1.5 发行版的源代码文档中有详细说明。

忽略这些细节后，基本 acquire 操作（仅限 exclusive、不可中断、无超时的情况）最终实现的一般形式如下：

```java
if (!tryAcquire(arg)) {
    node = create and enqueue new node;
    pred = node's effective predecessor;
    while (pred is not head node || !tryAcquire(arg)) {
        if (pred's signal bit is set)
            park();
        else
            compareAndSet pred's signal bit to true;
        pred = node's effective predecessor;
    }
    head = node;
}
```

而 release 操作为：

```java
if (tryRelease(arg) && head node's signal bit is set) {
    compareAndSet head's signal bit to false;
    unpark head's successor, if one exists
}
```

主 acquire 循环的迭代次数当然取决于 `tryAcquire` 的性质。除此之外，在没有 cancellation 的情况下，忽略 `park` 内部可能发生的任何操作系统线程调度，acquire 和 release 的每个组成部分在跨线程摊销后都是常数时间 $O(1)$ 的操作。

对 cancellation 的支持主要是在 acquire 循环内每次从 `park` 返回时检查 interrupt 或 timeout。因 timeout 或 interrupt 而取消的线程会设置其节点状态，并 unpark 其后继节点，以便后继重置链接。在存在 cancellation 的情况下，确定前驱和后继以及重置状态可能需要 $O(n)$ 的遍历（其中 $n$ 是队列长度）。由于线程绝不会为已取消的操作再次阻塞，链接和 status 字段往往会迅速重新稳定下来。

### 3.4 Condition Queues

synchronizer 框架为维护 exclusive 同步并遵循 `Lock` 接口的 synchronizer 提供了 `ConditionObject` 类。一个 lock 对象上可以附加任意数量的 condition 对象，提供经典的 monitor 风格的 `await`、`signal` 和 `signalAll` 操作（包括带 timeout 的版本），以及一些检查和监控方法。

`ConditionObject` 类同样通过固定一些设计决策，使 condition 能够与其他同步操作高效集成。该类仅支持 Java 风格的 monitor 访问规则：只有当拥有该 condition 的锁被当前线程持有时，condition 操作才是合法的（替代方案的讨论见 [4]）。因此，附加到 `ReentrantLock` 上的 `ConditionObject` 的行为方式与内置 monitor（通过 `Object.wait` 等）相同，区别仅在于方法名、额外功能，以及用户可以为同一个锁声明多个 condition。

`ConditionObject` 使用与 synchronizer 相同的内部队列节点，但将它们维护在单独的 **condition queue** 中。`signal` 操作实现为将节点从 condition queue 转移到 lock queue，而不必在被 signal 的线程重新获取锁之前就唤醒它。

基本的 `await` 操作为：

```java
create and add new node to condition queue;
release lock;
block until node is on lock queue;
re-acquire lock;
```

而 `signal` 操作为：

```java
transfer the first node from condition queue to lock queue;
```

由于这些操作仅在持有锁时执行，它们可以使用顺序链式队列操作（利用节点中的 `nextWaiter` 字段）来维护 condition queue。转移操作只需将第一个节点从 condition queue 中摘除，然后使用 CLH 插入将其连接到 lock queue 上。

实现这些操作的主要难点在于处理因 timeout 或 `Thread.interrupt` 导致的 condition wait 取消。几乎同时发生的 cancellation 和 signal 会遭遇一次竞态，其结果必须符合内置 monitor 的规范。根据 JSR133 修订后的规范，如果 interrupt 发生在 signal 之前，那么 `await` 方法在重新获取锁之后必须抛出 `InterruptedException`。但如果在 signal 之后被中断，该方法必须正常返回而不抛出异常，同时保持线程的 interrupt 状态为已设置。

为了维持正确的顺序，队列节点 `status` 中的一个位记录了该节点是否已经（或正在）被转移。signalling 代码和 cancelling 代码都会尝试通过 `compareAndSet` 修改这个状态位。如果 signal 操作在这场竞争中失败，它转而转移队列中的下一个节点（如果存在）。如果 cancellation 失败，它必须中止转移，然后等待重新获取锁。后一种情况引入了一个潜在的无界自旋（unbounded spin）：被取消的等待在节点成功插入 lock queue 之前无法开始重新获取锁，因此必须自旋等待 signalling 线程正在执行的 CLH 队列插入 `compareAndSet` 成功。此处需要自旋的情况非常罕见，并使用 `Thread.yield` 提供调度提示，表明应转而运行其他线程（理想情况下是正在执行 signal 的那个线程）。虽然在这里也可以实现一种 helping 策略让 cancellation 代为插入节点，但这种情况实在太罕见，不值得为此增加额外的开销。在所有其他情况下，这里以及其他地方的基本机制都不使用任何 spin 或 yield，从而在 uniprocessor 上保持了合理的性能。

## 4. 用法

`AbstractQueuedSynchronizer` 类将上述功能整合在一起，作为 synchronizer 的 "template method pattern" [6] 基类。子类只需定义那些实现控制 acquire 和 release 所需的状态检查与更新方法。然而，`AbstractQueuedSynchronizer` 的子类本身并不能直接用作 synchronizer ADT，因为该类必然会导出内部控制 acquire 和 release 策略所需的方法，而这些方法不应暴露给类的使用者。所有 `java.util.concurrent` 的 synchronizer 类都声明了一个私有的内部 `AbstractQueuedSynchronizer` 子类，并将所有同步方法委托给它。这也允许公共方法使用最适合该 synchronizer 的命名。

例如，下面是一个最小化的 `Mutex` 类，它使用 synchronization state `0` 表示未锁定，`1` 表示已锁定。该类不需要同步方法所支持的值参数，因此传入 `0` 并在内部忽略它们：

```java
class Mutex {
    class Sync extends AbstractQueuedSynchronizer {
        public boolean tryAcquire(int ignore) {
            return compareAndSetState(0, 1);
        }
        public boolean tryRelease(int ignore) {
            setState(0);
            return true;
        }
    }
    private final Sync sync = new Sync();
    public void lock()   { sync.acquire(0); }
    public void unlock() { sync.release(0); }
}
```

该示例的更完整版本及其他使用指南可以在 J2SE 文档中找到。当然也可以构造许多变体。例如，`tryAcquire` 可以采用 "test-and-test-and-set"，在尝试更改状态值之前先检查它。

像 mutual exclusion lock 这样对性能如此敏感的结构，竟然打算通过委托（delegation）和虚方法（virtual methods）的组合来定义，这或许令人惊讶。然而，这正是现代动态编译器长期以来重点优化的那类面向对象设计结构。它们往往非常擅长消除这类开销，至少在频繁调用 synchronizer 的代码中是如此。

`AbstractQueuedSynchronizer` 类还提供了一些辅助 synchronizer 类进行策略控制的方法。例如，它包含基本 acquire 方法的 timeout 版本和可中断版本。而且，尽管迄今为止的讨论集中在诸如锁这样的 exclusive-mode synchronizer 上，`AbstractQueuedSynchronizer` 类还包含一组并行的方法（例如 `acquireShared`），其不同之处在于 `tryAcquireShared` 和 `tryReleaseShared` 方法可以通过返回值通知框架是否可能进行进一步的 acquire 操作，最终通过级联 signal（cascading signals）唤醒多个线程。

虽然通常没有必要对 synchronizer 进行序列化（持久化存储或传输），但这些类经常被用来构建其他经常需要序列化的类，例如线程安全的集合类。`AbstractQueuedSynchronizer` 和 `ConditionObject` 类提供了用于序列化 synchronization state 的方法，但不会序列化底层被阻塞的线程或其他本质上属于瞬态的簿记信息。即便如此，大多数 synchronizer 类在反序列化时只是将 synchronization state 重置为初始值，这与内置锁总是反序列化为未锁定状态的隐式策略保持一致。这相当于一个 no-op，但仍必须显式支持，以便能够反序列化 `final` 字段。

### 4.1 控制 Fairness

尽管 synchronizer 基于 FIFO 队列，但它们并不一定是 fair 的。请注意在基本 acquire 算法（第 3.3 节）中，`tryAcquire` 检查是在入队**之前**执行的。因此，一个新到达的获取线程可以“窃取”本应“留给”队列头部第一个线程的访问权。

这种 **barging FIFO** 策略通常比其他技术提供更高的 aggregate throughput。它缩短了这样一个时间窗口：竞争中的锁已经可用，但因为预期的下一个线程正在解除阻塞而没有任何线程持有它。与此同时，每次 release 时只允许一个（第一个）排队的线程被唤醒并尝试获取，从而避免了过度且无意义的 contention。当 synchronizer 预期只会被短暂持有时，开发者还可以让 `tryAcquire` 在把控制权交回之前自己重试几次，以进一步增强 barging 效应。

barging FIFO synchronizer 仅具有概率性的 fairness 性质。在 lock queue 头部被 unpark 的线程与任何新来的 barging 线程竞争时具有无偏的获胜机会；如果失败，它就重新阻塞并重试。然而，如果新线程到达的速度快于 unparked 线程解除阻塞的速度，队列中的第一个线程将很少赢得竞争，因而几乎总是重新阻塞，其后继线程也会继续保持阻塞。对于持有时间极短的 synchronizer，在 multiprocessor 上，在第一个线程完成解除阻塞的这段时间内，经常会发生多次 barging 和 release。如下文所示，其净效应是在至少从概率上避免 starvation 的同时，维持一个或多个线程的高推进速率。

当需要更高的 fairness 时，安排起来也相对简单。要求严格 fairness 的程序员可以在 `tryAcquire` 中使用提供的检查方法之一 `getFirstQueuedThread`，检查当前线程是否位于队列头部，如果不是则返回 `false`（失败）。

一种更快但没那么严格的变体是：当队列（暂时）为空时，也允许 `tryAcquire` 成功。在这种情况下，遇到空队列的多个线程可以竞争成为第一个获取者，通常至少有一个线程无需入队。所有支持 "fair" 模式的 `java.util.concurrent` synchronizer 都采用了这一策略。

![Barging FIFO 队列示意图](https://doc.pic.zhaiyy.cn/translations/02_AQS_DougLea/fig_barging_fifo.png)

虽然 fairness 设置在实践中往往很有用，但它没有任何保证，因为 Java Language Specification 并不提供调度保证。例如，即使使用严格 fair 的 synchronizer，如果一组线程在其他方面从不需要彼此阻塞等待，JVM 也可以决定纯粹按顺序依次运行它们。实际上，在 uniprocessor 上，这类线程很可能各自运行一个时间片（time quantum），然后被抢占式上下文切换（pre-emptively context-switched）。如果这样一个线程持有 exclusive lock，它很快就会被短暂切换回来，只是为了在得知另一个线程需要该锁之后释放锁并阻塞，从而进一步增加了 synchronizer 可用但未被获取的时间段。synchronizer 的 fairness 设置在 multiprocessor 上往往会产生更大的影响，因为 multiprocessor 会产生更多的交错执行（interleaving），从而增加一个线程发现另一个线程需要该锁的机会。

尽管 fair lock 在保护持有时间很短的代码体且高 contention 的情况下可能表现不佳，但当它们保护相对较长的代码体和/或具有相对较长的锁间间隔时却表现良好；此时 barging 几乎没有性能优势，反而会带来更大的无限期推迟（indefinite postponement）风险。synchronizer 框架将这些工程决策留给了它的使用者。

### 4.2 Synchronizers

以下是 `java.util.concurrent` 中各个 synchronizer 类如何基于该框架定义的简要概述：

`ReentrantLock` 类使用 synchronization state 来保存（递归）锁计数。当获取锁时，它还会记录当前线程的身份，用于检查递归以及在错误线程尝试解锁时检测非法状态异常（illegal state exception）。该类还使用了框架提供的 `ConditionObject`，并导出了其他监控和检查方法。通过在内部声明两个不同的 `AbstractQueuedSynchronizer` 子类（其中 fair 版本禁用 barging）并在构造时为每个 `ReentrantLock` 实例设置相应的子类，该类支持可选的 "fair" 模式。

`ReentrantReadWriteLock` 类使用 synchronization state 的 16 位来保存写锁计数（write lock count），其余 16 位保存读锁计数（read lock count）。`WriteLock` 的其余结构与 `ReentrantLock` 相同。`ReadLock` 则使用 `acquireShared` 方法来支持多个读者同时持有。

`Semaphore` 类（counting semaphore）使用 synchronization state 来保存当前计数。它定义了 `acquireShared` 用于递减计数或在计数非正时阻塞，以及 `tryRelease` 用于递增计数并在计数变为正数时可能解除线程阻塞。

`CountDownLatch` 类使用 synchronization state 表示计数。当计数达到零时，所有 acquire 操作均通过。

`FutureTask` 类使用 synchronization state 表示 future 的运行状态（initial、running、cancelled、done）。设置或取消一个 future 会调用 release，从而解除通过 acquire 等待其计算结果的线程的阻塞。

`SynchronousQueue` 类（CSP 风格的 handoff）使用内部等待节点来配对生产者和消费者。它利用 synchronization state 在消费者取走元素时允许生产者继续执行，反之亦然。

`java.util.concurrent` 包的用户当然也可以为自定义应用程序定义自己的 synchronizer。例如，曾经被考虑过但最终未纳入该包中的类包括：提供各种 WIN32 event 语义的类、binary latch、集中管理锁（centrally managed lock）以及 tree-based barrier。

## 5. 性能

虽然 synchronizer 框架除了 mutual exclusion lock 之外还支持许多其他风格的同步，但锁性能是最容易测量和比较的。即便如此，测量方法也有很多种。这里的实验旨在揭示开销（overhead）和吞吐量（throughput）。

在每项测试中，每个线程都反复更新一个使用函数 `nextRandom(int seed)` 计算的伪随机数：

```java
int t = (seed % 127773) * 16807 -
        (seed / 127773) * 2836;
return (t > 0) ? t : t + 0x7fffffff;
```

在每次迭代中，线程以概率 $S$ 在 mutual exclusion lock 保护下更新一个共享随机数生成器，否则在无锁情况下更新其自身的本地生成器。这会产生持续时间很短的锁定区域，从而尽量减少线程在持有锁时被抢占所带来的无关干扰。函数的随机性服务于两个目的：它用于决定是否加锁（就当前目的而言它已经足够好），同时也使得循环内的代码无法被轻易优化掉。

实验对比了四种锁：`Builtin`（使用 `synchronized` 块）、`Mutex`（使用第 4 节中演示的简单 `Mutex` 类）、`Reentrant`（使用 `ReentrantLock`）以及 `Fair`（使用设置为 "fair" 模式的 `ReentrantLock`）。所有测试均在 "server" 模式下使用 Sun J2SE1.5 JDK 的 build 46（约等同于 beta2）进行。测试程序在收集测量数据之前先执行了 20 次无 contention 运行，以消除 warm-up 效应。除 Fair 模式测试每个线程运行一百万次迭代外，其余测试每个线程均运行一千万次迭代。

测试在四台基于 x86 的机器和四台基于 UltraSparc 的机器上进行。所有 x86 机器均运行使用 RedHat NPTL 2.4 内核及库的 Linux；所有 UltraSparc 机器均运行 Solaris-9。测试期间所有系统至多处于轻载状态；测试的性质并不要求机器在其他方面完全空闲。名称 `"4P"` 反映了这样一个事实：双路超线程（hyperthreaded, HT）Xeon 的行为更像一台 4 路而非 2 路机器。这里没有尝试对不同机器之间的差异进行归一化。如下文所示，同步的相对成本与处理器数量、类型或主频之间并没有简单的关系。

**Table 1 Test Platforms**

| Name | Processors | Type | Speed (Mhz) |
| :--- | :--- | :--- | :--- |
| 1P | 1 | Pentium3 | 900 |
| 2P | 2 | Pentium3 | 1400 |
| 2A | 2 | Athlon | 2000 |
| 4P | 2 HT | Pentium4/Xeon | 2400 |
| 1U | 1 | UltraSparc2 | 650 |
| 4U | 4 | UltraSparc2 | 450 |
| 8U | 8 | UltraSparc3 | 750 |
| 24U | 24 | UltraSparc3 | 750 |

### 5.1 开销（Overhead）

无 contention 开销通过只运行一个线程来测量：将 `S=1` 运行时的每次迭代耗时减去 `S=0`（访问共享随机数的概率为零）版本的耗时。Table 2 展示了这些关于同步代码相对于非同步代码的单次锁开销估计值（单位：纳秒）。`Mutex` 类最接近于测试框架的基本成本。`Reentrant` 锁的额外开销反映了记录当前持有线程以及进行错误检查的成本，而 `Fair` 锁的额外开销则反映了首先检查队列是否为空的成本。

Table 2 还展示了 `tryAcquire` 与内置锁 "fast path" 的成本对比。这里的差异主要反映了不同锁和不同机器上使用不同原子指令与 memory barrier 的成本。在 multiprocessor 上，这些指令往往完全掩盖了其他所有开销。`Builtin` 与 synchronizer 类之间的主要差异，显然是由于 Hotspot 锁在加锁和解锁时都使用了 `compareAndSet`，而这些 synchronizer 在 acquire 时使用 `compareAndSet`，在 release 时使用一次 volatile write（即在 multiprocessor 上带 memory barrier，并在所有处理器上施加指令重排约束）。两者的绝对成本和相对成本因机器而异。

在另一个极端，Table 3 展示了在 `S=1` 且运行 256 个并发线程（造成极高锁 contention）时的单次锁开销。在完全饱和状态下，barging-FIFO 锁的开销比 `Builtin` 锁低大约一个数量级（等价于吞吐量高一个数量级），并且通常比 `Fair` 锁低两个数量级。这证明了 barging-FIFO 策略即使在极端 contention 下维持线程推进的有效性。

**Table 2 Uncontended Per-Lock Overhead in Nanoseconds**

| Machine | Builtin | Mutex | Reentrant | Fair |
| :--- | :---: | :---: | :---: | :---: |
| 1P | 18 | 9 | 31 | 37 |
| 2P | 58 | 71 | 77 | 81 |
| 2A | 13 | 21 | 31 | 30 |
| 4P | 116 | 95 | 109 | 117 |
| 1U | 90 | 40 | 58 | 67 |
| 4U | 122 | 82 | 100 | 115 |
| 8U | 160 | 83 | 103 | 123 |
| 24U | 161 | 84 | 108 | 119 |

**Table 3 Saturated Per-Lock Overhead in Nanoseconds**

| Machine | Builtin | Mutex | Reentrant | Fair |
| :--- | :---: | :---: | :---: | :---: |
| 1P | 521 | 46 | 67 | 8327 |
| 2P | 930 | 108 | 132 | 14967 |
| 2A | 748 | 79 | 84 | 33910 |
| 4P | 1146 | 188 | 247 | 15328 |
| 1U | 879 | 153 | 177 | 41394 |
| 4U | 2590 | 347 | 368 | 30004 |
| 8U | 1274 | 157 | 174 | 31084 |
| 24U | 1983 | 160 | 182 | 32291 |

Table 3 还说明，即使内部开销很低，context switching 时间也完全决定了 `Fair` 锁的性能。表中列出的时间大致与各平台上阻塞和解除阻塞线程的耗时成正比。

此外，一项后续实验（仅在机器 4P 上进行）表明，对于这里这种持有时间极短的锁，fairness 设置对整体方差的影响很小。实验记录了各线程终止时间的差异作为波动性的粗粒度度量。在机器 4P 上，`Fair` 的终止时间标准差为均值的 0.7%，`Reentrant` 为 6.0%。作为对比，为了模拟长时间持有的锁，实验还运行了一个版本，其中每个线程在持有锁期间计算 16K 个随机数。此时总运行时间几乎相同（`Fair` 为 9.79s，`Reentrant` 为 9.72s）。`Fair` 模式的波动性依然很小，标准差为均值的 0.1%，而 `Reentrant` 上升到了均值的 29.5%。

### 5.2 吞吐量（Throughput）

大多数 synchronizer 的使用场景会介于无 contention 和完全饱和这两个极端之间。这可以通过两个维度进行实验考察：改变固定线程集合的 contention 概率，和/或在固定 contention 概率下向集合中增加更多线程。为了说明这些效应，实验使用不同的 contention 概率和线程数量运行了测试，全部采用 `Reentrant` 锁。随附图表使用如下的 slowdown 指标：

$$\text{slowdown} = \frac{t}{S \cdot b \cdot n + (1 - S) \cdot b \cdot \max\left(1, \frac{n}{p}\right)}$$

其中，$t$ 是观测到的总执行时间，$b$ 是单线程无 contention 且无同步时的基准时间，$n$ 是线程数，$p$ 是处理器数，$S$ 仍为共享访问的比例。该值是观测时间与理想执行时间（通常无法达到）之比，理想执行时间通过 Amdahl's law 对顺序任务与并行任务的混合进行计算。该理想时间模拟了这样一种执行：没有任何同步开销，且没有线程会因与其他线程冲突而阻塞。即便如此，在极低 contention 下，少数测试结果相比这一理想值还是显示出了极微小的加速（speedup），这大概是由于基准测试运行与正式测试运行之间在优化、流水线（pipelining）等方面存在细微差异所致。

图表使用了以 2 为底的对数刻度（base 2 log scale）。例如，值 1.0 意味着测得时间是理想可能时间的两倍，值 4.0 意味着慢 16 倍。使用对数降低了对任意基准时间（这里是计算随机数的时间）的依赖，因此采用不同基准计算的结果应当呈现类似的趋势。测试使用的 contention 概率范围从 1/128（标为 `"0.008"`）到 1，以 2 的幂递增；线程数从 1 到 1024，以 2 的半幂（half-powers of 2）递增。

在 uniprocessor（1P 和 1U）上，性能会随着 contention 增加而下降，但通常不会随着线程数增加而下降。multiprocessor 在 contention 下通常会遭遇严重得多的 slowdown。multiprocessor 的图表显示出一个早期峰值：仅仅涉及少数几个线程的 contention 通常会产生最差的相对性能。这反映了一个性能过渡区域——在此区域内，barging 线程和被 signal 的线程获得锁的可能性大致相当，从而频繁迫使对方阻塞。在大多数情况下，随后会出现一个更平滑的区域，因为锁几乎从未可用，使访问模式变得类似于 uniprocessor 上接近顺序的模式；而且在处理器更多的机器上会更早进入这一区域。例如请注意，完全 contention（标为 `"1.000"`）的值在处理器较少的机器上表现出相对更差的 slowdown。

![不同平台下的 Log2 Slowdown 对比（1U/2A/1P/4P/2P/4U）](https://doc.pic.zhaiyy.cn/translations/02_AQS_DougLea/fig_slowdown_part1.png)

![不同平台下的 Log2 Slowdown 对比（8U/24U）](https://doc.pic.zhaiyy.cn/translations/02_AQS_DougLea/fig_slowdown_part2.png)

基于这些结果，进一步调优阻塞支持（`park`/`unpark`）以减少 context switching 及相关开销，看起来很可能为该框架带来虽小但显著的改进。此外，对于 multiprocessor 上持有时间极短、高度竞争的锁，让 synchronizer 类采用某种形式的 adaptive spinning，也许有助于避免这里所观察到的部分震荡（flailing）。虽然 adaptive spin 很难在不同上下文中都表现良好，但利用该框架可以构建定制形式的锁，以针对那些出现此类使用特征的特定应用程序。

## 6. 结论

截至撰写本文时，`java.util.concurrent` synchronizer 框架还太新，尚无法在实践中充分评估。它很可能要到 J2SE1.5 正式发布相当长一段时间后才会被广泛使用，而且其设计、API、实现和性能肯定还会出现意料之外的后果。然而，就目前而言，该框架似乎成功实现了为创建新 synchronizer 提供高效基础的目标。

## 7. Acknowledgments

Thanks to Dave Dice for countless ideas and advice during the development of this framework, to Mark Moir and Michael Scott for urging consideration of CLH queues, to David Holmes for critiquing early versions of the code and API, to Victor Luchangco and Bill Scherer for reviewing previous incarnations of the source code, and to the other members of the JSR166 Expert Group (Joe Bowbeer, Josh Bloch, Brian Goetz, David Holmes, and Tim Peierls) as well as Bill Pugh, for helping with design and specifications and commenting on drafts of this paper. Portions of this work were made possible by a DARPA PCES grant, NSF grant EIA-0080206 (for access to the 24way Sparc) and a Sun Collaborative Research Grant.

## 8. References

[1] Agesen, O., D. Detlefs, A. Garthwaite, R. Knippel, Y. S. Ramakrishna, and D. White. An Efficient Meta-lock for Implementing Ubiquitous Synchronization. ACM OOPSLA Proceedings, 1999.

[2] Andrews, G. Concurrent Programming. Wiley, 1991.

[3] Bacon, D. Thin Locks: Featherweight Synchronization for Java. ACM PLDI Proceedings, 1998.

[4] Buhr, P. M. Fortier, and M. Coffin. Monitor Classification, ACM Computing Surveys, March 1995.

[5] Craig, T. S. Building FIFO and priority-queueing spin locks from atomic swap. Technical Report TR 93-02-02, Department of Computer Science, University of Washington, Feb. 1993.

[6] Gamma, E., R. Helm, R. Johnson, and J. Vlissides. Design Patterns, Addison Wesley, 1996.

[7] Holmes, D. Synchronisation Rings, PhD Thesis, Macquarie University, 1999.

[8] Magnussen, P., A. Landin, and E. Hagersten. Queue locks on cache coherent multiprocessors. 8th Intl. Parallel Processing Symposium, Cancun, Mexico, Apr. 1994.

[9] Mellor-Crummey, J.M., and M. L. Scott. Algorithms for Scalable Synchronization on Shared-Memory Multiprocessors. ACM Trans. on Computer Systems, February 1991.

[10] M. L. Scott and W N. Scherer III. Scalable Queue-Based Spin Locks with Timeout. 8th ACM Symp. on Principles and Practice of Parallel Programming, Snowbird, UT, June 2001.

[11] Sun Microsystems. Multithreading in the Solaris Operating Environment. White paper available at http://wwws.sun.com/software/solaris/whitepapers.html 2002.

[12] Zhang, H., S. Liang, and L. Bak. Monitor Conversion in a Multithreaded Computer System. United States Patent 6,691,304. 2004.
