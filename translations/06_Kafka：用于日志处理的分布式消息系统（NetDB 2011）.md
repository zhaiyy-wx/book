# Kafka: a Distributed Messaging System for Log Processing

> Jay Kreps, Neha Narkhede, Jun Rao — *NetDB'11*, Jun. 12, 2011, Athens, Greece.
> Copyright 2011 ACM 978-1-4503-0652-2/11/06…$10.00.

**作者**：
- Jay Kreps，LinkedIn Corp.，`jkreps@linkedin.com`
- Neha Narkhede，LinkedIn Corp.，`nnarkhede@linkedin.com`
- Jun Rao，LinkedIn Corp.，`jrao@linkedin.com`

## 摘要

对于消费级互联网公司而言，log processing 已成为 data pipeline 中至关重要的一环。我们介绍 **Kafka**——一个我们为以低延迟收集和分发海量 log data 而开发的 distributed messaging system。我们的系统融合了现有 log aggregator 和 messaging system 的设计理念，同时适用于 offline 和 online 两种消息消费场景。为了使系统高效且可扩展，我们在 Kafka 中做了一系列非常规但务实的设计选择。实验结果表明，与两个流行的 messaging system 相比，Kafka 具有更优越的性能。我们已经在生产环境中使用 Kafka 一段时间，它每天处理数百 GB 的新增数据。

**General Terms**：Management, Performance, Design, Experimentation.
**Keywords**：messaging, distributed, log processing, throughput, online.

## 1. 引言

任何具有一定规模的互联网公司都会产生大量“log”数据。这类数据通常包括：(1) 用户行为事件（user activity events），如登录、pageview、点击、“赞”、分享、评论和搜索查询；(2) 运维指标（operational metrics），如服务调用栈、调用延迟、错误，以及每台机器上的 CPU、内存、网络或磁盘利用率等系统指标。长期以来，log data 一直是 analytics 的组成部分，用于跟踪用户参与度、系统利用率以及其他指标。然而，近期互联网应用的趋势已经使 activity data 成为生产 data pipeline 的一部分，并直接用于站点功能之中。这些用途包括：(1) 搜索相关性（search relevance）；(2) 推荐系统（recommendations），可能由物品热度或活动流中的共现关系（co-occurrence）驱动；(3) 广告定向与报表（ad targeting and reporting）；(4) 安全应用，用于防范垃圾信息或未授权数据抓取等滥用行为；以及 (5) newsfeed 功能，聚合用户的状态更新或操作供其“好友”或“联系人”阅读。

这种对 log data 的生产级、实时使用给数据系统带来了新的挑战，因为它的数据量比“真实”业务数据大几个数量级。例如，搜索、推荐和广告往往需要计算细粒度的点击率（click-through rates），这不仅会为用户的每一次点击生成 log 记录，还会为每个页面上数十个未被点击的条目生成记录。每天，中国移动（China Mobile）收集 5–8TB 的通话记录 [11]，Facebook 收集将近 6TB 的各类用户行为事件 [12]。

许多早期的这类数据处理系统依赖从生产服务器上物理抓取 log 文件进行分析。近年来，业界构建了多个专门的 distributed log aggregator，包括 Facebook 的 Scribe [6]、Yahoo 的 Data Highway [4] 和 Cloudera 的 Flume [3]。这些系统主要设计用于收集 log data 并将其加载到 data warehouse 或 Hadoop [8] 中进行 offline 消费。在 LinkedIn（一家社交网站），我们发现除了传统的 offline analytics 之外，我们还需要支持上述大部分实时应用，且延迟不超过几秒。

我们构建了一个用于 log processing 的新型 messaging system，称为 **Kafka** [18]，它结合了传统 log aggregator 和 messaging system 的优点。一方面，Kafka 是分布式且可扩展的，并提供高 throughput；另一方面，Kafka 提供类似于 messaging system 的 API，允许应用程序实时消费 log 事件。Kafka 已经开源，并在 LinkedIn 的生产环境中成功运行超过 6 个月。它极大地简化了我们的基础设施，因为我们可以只用一套软件来同时支持各类 log data 的 online 和 offline 消费。

本文其余部分组织如下。第 2 节回顾传统的 messaging system 和 log aggregator。第 3 节介绍 Kafka 的架构及其核心设计原则。第 4 节描述 Kafka 在 LinkedIn 的部署情况，第 5 节展示 Kafka 的性能测试结果。第 6 节讨论未来工作并总结全文。

## 2. 相关工作（Related Work）

传统的企业级 messaging system [1][7][15][17] 已经存在很长时间，通常作为处理异步数据流的 event bus 发挥关键作用。然而，有几个原因使它们往往不适合 log processing。

首先，企业级系统提供的功能存在不匹配。这些系统通常专注于提供丰富的 delivery guarantee。例如，IBM Websphere MQ [7] 提供事务支持，允许应用程序原子性地向多个队列插入消息。JMS [14] 规范允许每条消息在消费后被单独确认（acknowledged），甚至可以乱序确认。对于收集 log data 而言，这类 delivery guarantee 往往过度设计了。例如，偶尔丢失几条 pageview 事件显然不是世界末日。这些不需要的特性往往会增加系统 API 和底层实现的复杂度。

其次，许多系统没有将 throughput 作为首要设计约束。例如，JMS 没有提供让 producer 显式将多条消息 batch 到单个请求中的 API。这意味着每条消息都需要一次完整的 TCP/IP 往返（roundtrip），这对于我们所在领域的 throughput 要求而言是不可行的。

第三，这些系统在分布式支持上较弱，没有简便的方式在多台机器上 partition 和存储消息。

最后，许多 messaging system 假设消息会近乎立即被消费，因此未消费消息的队列始终很小。如果允许消息积压，它们的性能就会显著下降——而 offline consumer（例如周期性执行大批量加载而非持续消费的 data warehouse 应用）恰恰会导致这种情况。

过去几年里，业界构建了多个专门的 log aggregator。Facebook 使用名为 Scribe 的系统，每台前端机器通过 socket 将 log data 发送到一组 Scribe 机器；每台 Scribe 机器聚合 log 条目，并周期性地将其转储到 HDFS [9] 或 NFS 设备中。Yahoo 的 Data Highway 项目有类似的数据流：一组机器聚合来自客户端的事件并滚出“分钟文件（minute files）”，然后再添加到 HDFS 中。Flume 是 Cloudera 开发的一个较新的 log aggregator，它支持可扩展的“pipes”和“sinks”，使流式传输 log data 非常灵活，并且集成了更好的分布式支持。然而，这些系统大多是为 offline 消费 log data 而构建的，并且经常不必要地将实现细节（例如“minute files”）暴露给 consumer。此外，它们大多数采用“push”模型，由 broker 将数据转发给 consumer。在 LinkedIn，我们发现“pull”模型更适合我们的应用，因为每个 consumer 都可以按自己能承受的最大速率拉取消息，避免被超过其处理能力的推送速率所淹没。pull 模型还使得 rewind（回溯）一个 consumer 变得容易，我们将在 3.2 节（注：原文如此，实际详细讨论在 3.1 节末尾）末尾讨论这一好处。

更近一些，Yahoo! Research 开发了一种新的分布式 pub/sub 系统，称为 HedWig [13]。HedWig 具有高度的可扩展性和可用性，并提供强耐久性保证（strong durability guarantees）。不过，它主要用于存储 data store 的 commit log。

## 3. Kafka 架构与设计原则

鉴于现有系统的局限性，我们开发了一个基于 messaging 的新型 log aggregator——Kafka。我们先介绍 Kafka 中的基本概念：某一特定类型的消息流由一个 **topic** 定义。**producer** 可以向 topic 发布消息；发布的消息随后存储在一组称为 **broker** 的服务器上。**consumer** 可以从 broker 订阅一个或多个 topic，并通过从 broker 拉取数据来消费所订阅的消息。

messaging 在概念上是简单的，我们也尽量让 Kafka 的 API 同样简单以体现这一点。我们不直接展示精确的 API 定义，而是给出一些示例代码来说明 API 的用法。下面展示了 producer 和 consumer 的示例代码。一条消息被定义为仅包含一个字节数组 **payload**，用户可以选择自己喜欢的序列化方式对消息进行编码。为了提高效率，producer 可以在单次 publish 请求中发送一组消息。

```java
// Sample producer code:
producer = new Producer(...);
message = new Message("test message str".getBytes());
set = new MessageSet(message);
producer.send("topic1", set);

// Sample consumer code:
streams[] = Consumer.createMessageStreams("topic1", 1);
for (message : streams[0]) {
  bytes = message.payload();
  // do something with the bytes
}
```

要订阅某个 topic，consumer 首先为该 topic 创建一个或多个 **message stream**。发布到该 topic 的消息会被均匀分布到这些子流中；关于 Kafka 如何分布消息的细节将在 3.2 节中介绍。每个 message stream 在持续产生的消息流上提供一个 iterator 接口。consumer 随后遍历流中的每一条消息并处理其 payload。与传统的 iterator 不同，message stream 的 iterator 永不终止。如果当前没有更多消息可供消费，iterator 会阻塞，直到有新消息发布到该 topic。我们既支持 **point-to-point** 传递模型（多个 consumer 共同消费一个 topic 中所有消息的单一副本），也支持 **publish/subscribe** 模型（多个 consumer 各自获取该 topic 的一份完整副本）。

Kafka 的整体架构如 Figure 1 所示。由于 Kafka 本质上是分布式的，一个 Kafka cluster 通常由多个 broker 组成。为了均衡负载，一个 topic 被划分为多个 **partition**，每个 broker 存储其中的一个或多个 partition。多个 producer 和 consumer 可以同时发布和拉取消息。在 3.1 节中，我们将介绍单个 partition 在 broker 上的布局，以及我们为提高 partition 访问效率所做的几项设计选择。在 3.2 节中，我们将介绍分布式环境下 producer 和 consumer 如何与多个 broker 交互。在 3.3 节中，我们将讨论 Kafka 的 delivery guarantee。

![Figure 1. Kafka Architecture](https://doc.pic.zhaiyy.cn/translations/06_Kafka_NetDB2011/fig1_kafka_architecture.png)

*Figure 1. Kafka Architecture（Kafka 架构）*

### 3.1 单个 Partition 上的效率（Efficiency on a Single Partition）

我们在 Kafka 中做出了以下几项决策，使系统保持高效。

**简单的存储（Simple storage）**：Kafka 的存储布局非常简单。topic 的每个 partition 对应一个逻辑上的 **log**。物理上，一个 log 被实现为一组大小大致相同（例如 1GB）的 **segment file**。每当 producer 向某个 partition 发布一条消息时，broker 只是简单地将该消息追加（append）到最后一个 segment file 的末尾。为了获得更好的性能，只有在发布的消息数量达到可配置的阈值或经过一定时间后，我们才将 segment file 刷写（flush）到磁盘。消息只有在被 flush 之后才会暴露给 consumer。

与典型的 messaging system 不同，存储在 Kafka 中的消息没有显式的 message id。相反，每条消息都通过其在 log 中的逻辑 **offset** 来寻址。这避免了维护辅助的、需要大量随机寻道（seek-intensive）的随机访问索引结构（用于将 message id 映射到实际消息位置）所带来的开销。需要注意的是，我们的 message id 是递增的，但不是连续的。要计算下一条消息的 id，必须将当前消息的长度加到它的 id 上。从这里开始，我们将交替使用 message id 和 offset 这两个术语。

consumer 总是按顺序消费某个特定 partition 中的消息。如果 consumer 确认了某个消息 offset，这意味着它已经收到了该 partition 中此 offset 之前的所有消息。在底层，consumer 会向 broker 发出异步 pull 请求，以预先缓冲一部分数据供应用程序消费。每个 pull 请求包含开始消费的消息 offset 以及可接受的拉取字节数。每个 broker 在内存中维护一个有序的 offset 列表，其中包含每个 segment file 中第一条消息的 offset。broker 通过查找该 offset 列表来定位所请求消息所在的 segment file，并将数据发送回 consumer。consumer 收到一条消息后，计算下一条待消费消息的 offset，并在下一次 pull 请求中使用它。Kafka log 和内存索引的布局如 Figure 2 所示，每个方框表示一条消息的 offset。

![Figure 2. Kafka log](https://doc.pic.zhaiyy.cn/translations/06_Kafka_NetDB2011/fig2_kafka_log.png)

*Figure 2. Kafka log（Kafka 日志布局与内存索引）*

**高效的传输（Efficient transfer）**：我们在数据进出 Kafka 的传输上非常谨慎。前面已经展示过，producer 可以在单次 send 请求中提交一组消息。尽管最终的 consumer API 每次迭代一条消息，但在底层，consumer 的每次 pull 请求也会检索多条消息，直到达到一定大小（通常为几百 KB）。

我们做的另一个非常规选择是：避免在 Kafka 层显式地将消息缓存在内存中。相反，我们依赖底层文件系统的 **page cache**。这样做的主要好处是避免了 **double buffering**——消息只被缓存在 page cache 中。这样做还有一个额外好处：即使 broker 进程重启，也能保留预热的缓存（warm cache）。由于 Kafka 根本不在进程内缓存消息，因此它在内存垃圾回收（garbage collection）方面的开销极小，使得在基于 VM 的语言中进行高效实现成为可能。最后，由于 producer 和 consumer 都是顺序访问 segment file，而且 consumer 往往只落后 producer 一小段距离，常规的操作系统缓存启发式策略（特别是 **write-through caching** 和 **read-ahead**）非常有效。我们发现，无论是生产还是消费，其性能都与数据大小呈一致的线性关系，即使数据规模达到数 TB 也是如此。

此外，我们还优化了 consumer 的网络访问。Kafka 是一个多订阅者系统，同一条消息可能会被不同的 consumer 应用消费多次。将本地文件中的字节发送到远程 socket 的典型方法涉及以下步骤：(1) 将数据从存储介质读取到操作系统的 page cache；(2) 将 page cache 中的数据复制到应用程序缓冲区；(3) 将应用程序缓冲区复制到另一个内核缓冲区；(4) 将内核缓冲区发送给 socket。这包含了 4 次数据拷贝和 2 次系统调用（system call）。在 Linux 和其他 Unix 操作系统上，存在一个 `sendfile` API [5]，可以直接将字节从文件通道（file channel）传输到 socket 通道（socket channel）。这通常可以避免步骤 (2) 和 (3) 引入的 2 次拷贝和 1 次系统调用。Kafka 利用 `sendfile` API 高效地将 log segment file 中的字节从 broker 传递给 consumer。

**无状态 Broker（Stateless broker）**：与大多数其他 messaging system 不同，在 Kafka 中，每个 consumer 已经消费了多少消息的信息并不是由 broker 维护，而是由 consumer 自己维护。这种设计大大降低了 broker 的复杂度和开销。然而，这也使得删除消息变得棘手，因为 broker 并不知道所有订阅者是否都已经消费了该消息。Kafka 通过采用基于时间的简单 SLA 作为保留策略（retention policy）来解决这一问题：如果一条消息在 broker 中保留的时间超过一定周期（通常为 7 天），它就会被自动删除。这个方案在实践中效果很好。大多数 consumer（包括 offline 的）都会按天、按小时或实时完成消费。Kafka 的性能不会随数据量增大而下降这一事实，使得如此长的保留时间成为可能。

这种设计还有一个重要的附带好处：consumer 可以刻意地 **rewind**（回溯）到一个旧的 offset 并重新消费数据。这违反了队列的常见契约，但事实证明它对许多 consumer 来说是一项至关重要的功能。例如，当 consumer 的应用逻辑出现 bug 时，应用程序可以在修复错误后重放（replay）某些消息。这对于将数据通过 ETL 加载到我们的 data warehouse 或 Hadoop 系统中尤为重要。再如，被消费的数据可能只是周期性地刷写到持久化存储（例如全文索引器）中；如果 consumer 崩溃，未刷写的数据会丢失。在这种情况下，consumer 可以将未刷写消息的最小 offset 做 checkpoint，并在重启时从该 offset 开始重新消费。我们注意到，在 pull 模型中支持 consumer rewind 要比在 push 模型中容易得多。

### 3.2 分布式协调（Distributed Coordination）

下面我们描述分布式环境下 producer 和 consumer 的行为。每个 producer 可以将消息发布到一个随机选择的 partition，或者根据 partitioning key 和 partitioning function 在语义上确定的 partition。我们将重点介绍 consumer 如何与 broker 交互。

Kafka 引入了 **consumer group** 的概念。每个 consumer group 由一个或多个 consumer 组成，它们共同消费一组已订阅的 topic，也就是说，每条消息只会被投递给组内的某一个 consumer。不同的 consumer group 各自独立地消费所订阅消息的完整集合，consumer group 之间不需要任何协调。同一组内的 consumer 可以位于不同的进程或不同的机器上。我们的目标是在不引入过多协调开销的前提下，将存储在 broker 中的消息均匀分配给各个 consumer。

我们的第一个决策是将 topic 内的一个 **partition** 作为并行的最小单位。这意味着在任意给定时刻，一个 partition 中的所有消息都只能由每个 consumer group 内的单个 consumer 消费。如果我们允许多个 consumer 同时消费同一个 partition，它们就必须协调谁消费哪些消息，这将带来加锁和状态维护的开销。相比之下，在我们的设计中，消费进程只需在 consumer 执行负载 **rebalance** 时才进行协调，而这是一种低频事件。为了使负载真正均衡，我们要求一个 topic 中的 partition 数量远大于每个 group 中的 consumer 数量。通过对 topic 进行 over partitioning（过度分区），我们可以轻松实现这一点。

我们的第二个决策是不设中央“master”节点，而是让 consumer 以去中心化的方式自行协调。添加 master 会使系统复杂化，因为我们还必须进一步处理 master 故障。为了便于协调，我们采用了高可用的共识服务（consensus service）**ZooKeeper** [10]。ZooKeeper 提供了一个非常简单的、类似文件系统的 API：可以创建路径、设置路径值、读取路径值、删除路径以及列出路径的子节点。它还有几个很有趣的特性：(a) 可以在路径上注册 **watcher**，当路径的子节点或路径值发生变化时收到通知；(b) 可以将路径创建为 **ephemeral**（临时节点，与 **persistent** 持久节点相对），这意味着如果创建该路径的客户端断开，ZooKeeper 服务器会自动删除该路径；(c) ZooKeeper 会将其数据复制到多台服务器上，从而使数据高度可靠和可用。

Kafka 使用 ZooKeeper 完成以下任务：(1) 检测 broker 和 consumer 的加入与移除；(2) 当上述事件发生时，在每个 consumer 中触发 rebalance 过程；以及 (3) 维护消费关系并跟踪每个 partition 已消费的 offset。

具体来说，当每个 broker 或 consumer 启动时，它会将自己的信息存储在 ZooKeeper 的 broker registry 或 consumer registry 中。**broker registry** 包含 broker 的主机名、端口，以及存储在其上的 topic 和 partition 集合。**consumer registry** 包含 consumer 所属的 consumer group 以及它订阅的 topic 集合。每个 consumer group 在 ZooKeeper 中还关联着一个 **ownership registry** 和一个 **offset registry**。**ownership registry** 为每个已订阅的 partition 设有一个路径，路径值为当前消费该 partition 的 consumer 的 id（我们用“consumer 拥有（owns）该 partition”来表述）。**offset registry** 存储每个已订阅 partition 中最后一条已消费消息的 offset。

在 ZooKeeper 中创建的路径，对于 broker registry、consumer registry 和 ownership registry 是 **ephemeral** 的，而对于 offset registry 是 **persistent** 的。如果某个 broker 发生故障，其上的所有 partition 会自动从 broker registry 中移除。如果某个 consumer 发生故障，它将丢失自己在 consumer registry 中的条目以及它在 ownership registry 中拥有的所有 partition。每个 consumer 都会在 broker registry 和 consumer registry 上注册 ZooKeeper watcher，每当 broker 集合或 consumer group 发生变化时都会收到通知。

在 consumer 初始启动时，或者当 consumer 通过 watcher 收到 broker/consumer 变更通知时，consumer 会启动一个 **rebalance** 过程，以确定自己应当消费的新 partition 子集。该过程如 Algorithm 1 所示。通过从 ZooKeeper 读取 broker 和 consumer registry，consumer 首先为每个已订阅的 topic `T` 计算可用的 partition 集合 `PT` 以及订阅 `T` 的 consumer 集合 `CT`。随后，它将 `PT` 按范围（range-partition）切分为 `|CT|` 块，并确定性地选择其中一块来拥有。对于选中的每个 partition，consumer 在 ownership registry 中将自己写入为新的 owner。最后，consumer 启动一个线程来从每个拥有的 partition 中拉取数据，起始位置为 offset registry 中存储的 offset。随着消息不断从 partition 中拉取，consumer 会周期性地在 offset registry 中更新最新消费的 offset。

```text
Algorithm 1: rebalance process for consumer Ci in group G
For each topic T that Ci subscribes to {
  remove partitions owned by Ci from the ownership registry
  read the broker and the consumer registries from Zookeeper
  compute PT = partitions available in all brokers under topic T
  compute CT = all consumers in G that subscribe to topic T
  sort PT and CT
  let j be the index position of Ci in CT and let N = |PT|/|CT|
  assign partitions from j*N to (j+1)*N - 1 in PT to consumer Ci
  for each assigned partition p {
    set the owner of p to Ci in the ownership registry
    let Op = the offset of partition p stored in the offset registry
    invoke a thread to pull data in partition p from offset Op
  }
}
```

当一个 group 中有多个 consumer 时，它们中的每一个都会收到 broker 或 consumer 变更的通知。但是，通知到达不同 consumer 的时间可能略有差异。因此，有可能出现一个 consumer 试图获取仍由另一个 consumer 拥有的 partition 的所有权的情况。发生这种情况时，前者只需释放自己当前拥有的所有 partition，稍等片刻后重试 rebalance 过程。在实践中，rebalance 过程通常只需重试几次就能稳定下来。

当创建一个新的 consumer group 时，offset registry 中还没有可用的 offset。在这种情况下，consumer 将使用我们在 broker 上提供的 API，从每个已订阅 partition 中最小或最大的可用 offset 开始消费（具体取决于配置）。

### 3.3 投递保证（Delivery Guarantees）

总的来说，Kafka 只保证 **at-least-once delivery**（至少一次投递）。**exactly-once delivery** 通常需要 **two-phase commit**，对我们的应用而言并非必需。大多数情况下，一条消息会被恰好一次地投递给每个 consumer group。但是，当某个 consumer 进程未正常关闭而崩溃时，接管该故障 consumer 所拥有 partition 的 consumer 进程，可能会收到上次成功提交到 ZooKeeper 的 offset 之后的一些重复消息。如果应用程序关心重复数据，就必须自行添加去重（de-duplication）逻辑，可以利用我们返回给 consumer 的 offset，也可以利用消息内的某个唯一键。这通常比使用 two-phase commit 更具成本效益。

Kafka 保证来自**单个 partition** 的消息会按顺序投递给 consumer。但是，对于来自**不同 partition** 的消息，不保证其顺序。

为了避免 log 损坏，Kafka 在 log 中为每条消息存储一个 **CRC**。如果 broker 上发生任何 I/O 错误，Kafka 会运行恢复过程，移除那些 CRC 不一致的消息。在消息级别保存 CRC 还使我们能够在消息被生产或消费后检查网络错误。

如果某个 broker 宕机，存储在其上但尚未消费的任何消息都会变得不可用。如果 broker 上的存储系统永久损坏，任何未消费的消息都将永久丢失。未来，我们计划在 Kafka 中添加内置的 replication（副本机制），将每条消息冗余存储在多个 broker 上。

## 4. Kafka 在 LinkedIn 的使用（Kafka Usage at LinkedIn）

本节介绍我们在 LinkedIn 是如何使用 Kafka 的。Figure 3 展示了我们部署环境的简化版本。在运行面向用户服务的每个数据中心（datacenter）中，我们都部署了一个共置的 Kafka cluster。前端服务生成各种类型的 log data，并分批（in batches）发布到本地的 Kafka broker 上。我们依赖硬件 load-balancer 将 publish 请求均匀分发到一组 Kafka broker。Kafka 的 online consumer 运行在同一数据中心内的服务中。

我们还在一个单独的数据中心部署了一套用于 offline 分析的 Kafka cluster，该数据中心在地理位置上靠近我们的 Hadoop cluster 和其他 data warehouse 基础设施。该 Kafka 实例运行一组嵌入式 consumer，从线上数据中心的 Kafka 实例拉取数据。然后，我们运行数据加载任务，将数据从这个副本 Kafka cluster 拉取到 Hadoop 和我们的 data warehouse 中，并在其上运行各种报表任务和分析流程。我们还使用这个 Kafka cluster 进行原型开发（prototyping），并能够针对原始事件流运行简单脚本以进行 ad hoc 查询。在没有过多调优的情况下，整个 pipeline 的端到端延迟平均约为 10 秒，足以满足我们的要求。

![Figure 3. Kafka Deployment](https://doc.pic.zhaiyy.cn/translations/06_Kafka_NetDB2011/fig3_kafka_deployment.png)

*Figure 3. Kafka Deployment（LinkedIn 的 Kafka 部署架构）*

目前，Kafka 每天累积数百 GB 的数据以及近十亿条消息；随着我们完成对遗留系统（legacy systems）的改造以接入 Kafka，我们预计这一规模还会显著增长。未来还会添加更多类型的消息。当运维人员为软件或硬件维护而启动或停止 broker 时，rebalance 过程能够自动重定向消费流量。

我们的跟踪体系还包含一个审计系统（auditing system），用于验证整个 pipeline 中没有数据丢失。为此，每条消息在生成时都会携带时间戳和服务器名称。我们对每个 producer 进行了埋点（instrument），使其周期性地生成一个监控事件（monitoring event），记录该 producer 在固定时间窗口内为每个 topic 发布的消息数量。producer 将监控事件发布到 Kafka 的一个单独 topic 中。随后，consumer 可以统计它们从某个给定 topic 收到的消息数量，并将这些计数与监控事件进行比对，以验证数据的正确性。

向 Hadoop cluster 加载数据是通过实现一个特殊的 Kafka input format 来完成的，它允许 MapReduce 任务直接从 Kafka 读取数据。一个 MapReduce 任务加载原始数据，然后对其进行分组和压缩，以便未来高效处理。在这里，stateless broker 以及客户端存储消息 offset 的设计再次发挥了作用，使 MapReduce 的任务管理机制（允许任务失败和重启）能够自然地处理数据加载，而在任务重启时不会重复或丢失消息。只有在任务成功完成后，数据和 offset 才会被保存到 HDFS 中。

我们选择使用 **Avro** [2] 作为序列化协议，因为它高效且支持 schema evolution（模式演进）。对于每条消息，我们在 payload 中存储其 Avro schema 的 id 以及序列化后的字节。这个 schema 允许我们强制实施契约，以确保 data producer 和 consumer 之间的兼容性。我们使用一个轻量级的 schema registry 服务将 schema id 映射到实际的 schema。当 consumer 收到一条消息时，它会在 schema registry 中查找并获取该 schema，用于将字节解码为对象（由于值是不可变的，每个 schema 只需查找一次）。

## 5. 实验结果（Experimental Results）

我们进行了一项实验研究，将 Kafka 的性能与 Apache ActiveMQ v5.4 [1]（一个流行的开源 JMS 实现）以及 RabbitMQ v2.4 [16]（一个以性能著称的 messaging system）进行了比较。我们使用了 ActiveMQ 默认的持久化消息存储 KahaDB。虽然文中没有展示，我们也测试了另一种 AMQ 消息存储，发现其性能与 KahaDB 非常相似。在可能的情况下，我们尽量在所有系统中使用可比的设置。

实验在 2 台 Linux 机器上运行，每台机器配备 8 个 2GHz 核心、16GB 内存、6 块组成 RAID 10 的磁盘。两台机器通过 1Gb 网络链路相连。其中一台机器用作 broker，另一台机器用作 producer 或 consumer。

**Producer 测试（Producer Test）**：我们将所有系统的 broker 配置为异步将消息刷写到持久化存储。对于每个系统，我们运行单个 producer 总共发布 1000 万条消息，每条消息 200 字节。我们将 Kafka producer 配置为分别以 batch size 为 1 和 50 发送消息。ActiveMQ 和 RabbitMQ 似乎没有简单的方法来对消息进行 batch，因此我们假设它们的 batch size 为 1。结果如 Figure 4 所示。x 轴表示随时间发送给 broker 的数据量（单位：MB），y 轴对应 producer throughput（单位：消息数/秒）。平均而言，Kafka 在 batch size 为 1 和 50 时，发布消息的速率分别为 50,000 和 400,000 条消息/秒。这些数字比 ActiveMQ 高出几个数量级，至少是 RabbitMQ 的 2 倍。

![Figure 4. Producer Performance](https://doc.pic.zhaiyy.cn/translations/06_Kafka_NetDB2011/fig4_producer_performance.png)

*Figure 4. Producer Performance（Producer 吞吐量对比）*

Kafka 表现好得多的原因有几个。首先，Kafka producer 目前不等待 broker 的确认（acknowledgement），而是以 broker 能处理的最快速度发送消息。这显著提高了发布者的 throughput。当 batch size 为 50 时，单个 Kafka producer 几乎跑满了 producer 与 broker 之间的 1Gb 链路。对于 log aggregation 场景而言，这是一个合理的优化，因为数据必须异步发送，以避免给线上流量服务引入任何延迟。我们注意到，由于不对 producer 进行确认，因此无法保证每条发布的消息实际上都被 broker 收到。对于许多类型的 log data 来说，只要丢弃的消息数量相对较少，用 durability 换取 throughput 是可取的。不过，我们确实计划在未来针对更关键的数据解决 durability 问题。

其次，Kafka 拥有更高效的存储格式。平均而言，Kafka 中每条消息的开销为 9 字节，而 ActiveMQ 中为 144 字节。这意味着存储同一组 1000 万条消息时，ActiveMQ 使用的空间比 Kafka 多 70%。ActiveMQ 的一部分开销来自 JMS 所要求的沉重消息头（message header）；另一部分开销来自维护各种索引结构的成本。我们观察到，ActiveMQ 中最繁忙的线程之一将大部分时间花在访问一个用于维护消息元数据和状态的 B-Tree 上。

最后，batching 通过分摊 RPC 开销极大地提升了 throughput。在 Kafka 中，50 条消息的 batch size 将 throughput 提升了近一个数量级。

**Consumer 测试（Consumer Test）**：在第二个实验中，我们测试了 consumer 的性能。同样，对于所有系统，我们使用单个 consumer 来拉取总共 1000 万条消息。我们配置所有系统，使每次 pull 请求预取（prefetch）大约相同数量的数据——最多 1000 条消息或约 200KB。对于 ActiveMQ 和 RabbitMQ，我们将 consumer 确认模式设置为自动（automatic）。由于所有消息都能装入内存，所有系统都是从底层文件系统的 page cache 或某些内存缓冲区中提供数据。结果如 Figure 5 所示。

![Figure 5. Consumer Performance](https://doc.pic.zhaiyy.cn/translations/06_Kafka_NetDB2011/fig5_consumer_performance.png)

*Figure 5. Consumer Performance（Consumer 吞吐量对比）*

平均而言，Kafka 每秒消费 22,000 条消息，是 ActiveMQ 和 RabbitMQ 的 4 倍以上。我们可以想到几个原因。首先，由于 Kafka 具有更高效的存储格式，从 broker 传输到 consumer 的字节数更少。其次，ActiveMQ 和 RabbitMQ 中的 broker 都必须维护每条消息的投递状态（delivery state）。在测试期间，我们观察到 ActiveMQ 的一个线程正忙于将 KahaDB 页面写入磁盘。相比之下，Kafka broker 上没有任何磁盘写活动。最后，通过使用 `sendfile` API，Kafka 降低了传输开销。

在本节结束时，我们要指出：实验的目的并不是证明其他 messaging system 劣于 Kafka。毕竟，ActiveMQ 和 RabbitMQ 的功能都比 Kafka 更丰富。核心要点在于说明一个专用系统所能带来的潜在性能提升。

## 6. 结论与未来工作（Conclusion and Future Works）

我们介绍了一个名为 Kafka 的新型系统，用于处理海量 log data 流。与 messaging system 类似，Kafka 采用基于 pull 的消费模型，允许应用程序按自己的速率消费数据，并在需要时 rewind 消费位置。通过专注于 log processing 应用，Kafka 实现了比传统 messaging system 高得多的 throughput。它还提供集成的分布式支持并能够水平扩展（scale out）。我们已经在 LinkedIn 成功将 Kafka 用于 offline 和 online 应用。

未来有几个方向值得我们推进。首先，我们计划在多个 broker 之间添加内置的消息 replication，以便在发生不可恢复的机器故障时仍能提供 durability 和数据可用性保证。我们希望同时支持异步和同步 replication 模型，以允许在 producer 延迟与保证强度之间进行某种权衡。应用程序可以根据自身对 durability、availability 和 throughput 的要求选择合适的冗余级别。其次，我们希望在 Kafka 中加入一定的 stream processing 能力。从 Kafka 拉取消息后，实时应用经常执行类似的操作，例如基于窗口的计数（window-based counting），以及将每条消息与辅助存储中的记录或另一条流中的消息进行 join。在最底层，这可以通过在发布时按 join key 对消息进行语义分区（semantically partitioning）来支持，使得使用特定 key 发送的所有消息都进入同一个 partition，从而到达同一个 consumer 进程。这为跨 consumer 机器集群处理分布式流奠定了基础。在此之上，我们认为提供一个包含有用流处理工具的库（如不同的窗口函数或 join 技术）将对此类应用大有裨益。

## 7. REFERENCES

[1] http://activemq.apache.org/
[2] http://avro.apache.org/
[3] Cloudera’s Flume, https://github.com/cloudera/flume
[4] http://developer.yahoo.com/blogs/hadoop/posts/2010/06/enabling_hadoop_batch_processi_1/
[5] Efficient data transfer through zero copy: https://www.ibm.com/developerworks/linux/library/j-zerocopy/
[6] Facebook’s Scribe, http://www.facebook.com/note.php?note_id=32008268919
[7] IBM Websphere MQ: http://www-01.ibm.com/software/integration/wmq/
[8] http://hadoop.apache.org/
[9] http://hadoop.apache.org/hdfs/
[10] http://hadoop.apache.org/zookeeper/
[11] http://www.slideshare.net/cloudera/hw09-hadoop-based-data-mining-platform-for-the-telecom-industry
[12] http://www.slideshare.net/prasadc/hive-percona-2009
[13] https://issues.apache.org/jira/browse/ZOOKEEPER-775
[14] JAVA Message Service: http://download.oracle.com/javaee/1.3/jms/tutorial/1_3_1-fcs/doc/jms_tutorialTOC.html.
[15] Oracle Enterprise Messaging Service: http://www.oracle.com/technetwork/middleware/ias/index-093455.html
[16] http://www.rabbitmq.com/
[17] TIBCO Enterprise Message Service: http://www.tibco.com/products/soa/messaging/
[18] Kafka, http://sna-projects.com/kafka/
