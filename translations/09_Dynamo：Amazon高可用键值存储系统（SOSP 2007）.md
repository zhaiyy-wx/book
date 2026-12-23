# Dynamo: Amazon's Highly Available Key-value Store

> Giuseppe DeCandia, Deniz Hastorun, Madan Jampani, Gunavardhan Kakulapati, Avinash Lakshman, Alex Pilchin, Swaminathan Sivasubramanian, Peter Vosshall and Werner Vogels, SOSP'07, October 14–17, 2007, Stevenson, Washington, USA. Copyright 2007 ACM 978-1-59593-591-5/07/0010...$5.00.

**作者**：Giuseppe DeCandia, Deniz Hastorun, Madan Jampani, Gunavardhan Kakulapati, Avinash Lakshman, Alex Pilchin, Swaminathan Sivasubramanian, Peter Vosshall and Werner Vogels
Amazon.com

## 摘要

作为全球最大的电子商务运营商之一，在超大规模（massive scale）下保障可靠性（reliability）是 Amazon.com 面临的最大挑战之一；哪怕最轻微的宕机（outage）也会造成重大的经济损失并损害客户信任。Amazon.com 平台为全球众多网站提供服务，构建在分布于世界各地多个 data center 中的数万台服务器与网络组件构成的基础设施之上。在这一规模下，大大小小的组件都在持续发生故障，而面对这些故障时如何管理 **persistent state**，直接决定了软件系统的可靠性与可扩展性（scalability）。

本文介绍了 **Dynamo** 的设计与实现。Dynamo 是一个高可用的 **key-value storage system**，Amazon 的一些核心服务使用它来提供 “always-on” 的体验。为了达到这一级别的可用性（availability），Dynamo 在某些故障场景下牺牲了 **consistency**。它大量使用了 **object versioning** 和应用辅助的 **conflict resolution**，从而为开发者提供了一种新颖的使用接口。

**Categories and Subject Descriptors**：D.4.2 [Operating Systems]: Storage Management; D.4.5 [Operating Systems]: Reliability; D.4.2 [Operating Systems]: Performance;
**General Terms**：Algorithms, Management, Measurement, Performance, Design, Reliability.

## 1. 引言

Amazon 运营着一个全球性的电子商务平台，利用分布在全球多个 data center 的数万台服务器，在高峰期服务数千万客户。Amazon 的平台在性能、可靠性和效率方面有着严格的运维要求，并且为了支撑持续增长，平台需要具备高度的可扩展性。可靠性是最重要的要求之一，因为哪怕最轻微的宕机也会造成重大的经济损失并损害客户信任。此外，为了支撑持续增长，平台需要高度可扩展。

我们组织在运营 Amazon 平台过程中学到的一条经验是：系统的可靠性与可扩展性取决于其应用状态（application state）的管理方式。Amazon 采用高度去中心化（decentralized）、松耦合（loosely coupled）、面向服务的架构（**service oriented architecture**），由数百个服务组成。在这样的环境中，尤其需要始终可用的存储技术。例如，即便磁盘发生故障、网络路由出现抖动（flapping），或者 data center 被龙卷风摧毁，客户仍应能够查看购物车并向其中添加商品。因此，负责管理购物车的服务要求能够始终对其 data store 执行读写操作，并且其数据需要在多个 data center 之间保持可用。

在由数百万个组件构成的基础设施中应对故障，是我们的常态运行模式；在任何给定时刻，总有一小部分但数量不容忽视的服务器和网络组件发生故障。因此，Amazon 的软件系统必须以这样的方式构建：将故障处理（failure handling）视为正常情况，而不影响可用性或性能。

为了满足可靠性与扩展需求，Amazon 开发了多种存储技术，其中 Amazon Simple Storage Service（在 Amazon 外部也可用，即 Amazon S3）可能是最著名的。本文介绍了 **Dynamo** 的设计与实现，它是为 Amazon 平台构建的另一个高可用且可扩展的分布式 data store。Dynamo 用于管理那些对可靠性有极高要求，并且需要对 **availability**、**consistency**、成本效益（cost-effectiveness）和性能之间的权衡进行精细控制的服务的状态。Amazon 的平台拥有极其多样的应用，各自的存储需求也不尽相同。一部分特定的应用需要一种足够灵活的存储技术，使应用设计者能够根据这些权衡适当地配置自己的 data store，从而以最具成本效益的方式实现高可用性和有保障的性能。

Amazon 平台上有许多服务只需要对 data store 进行 **primary-key** 访问。对于许多服务——例如提供畅销榜（best seller lists）、购物车（shopping carts）、客户偏好（customer preferences）、会话管理（session management）、销售排名（sales rank）以及商品目录（product catalog）的服务——使用关系型数据库（relational database）的常见模式会导致效率低下，并限制规模与可用性。Dynamo 提供了一个简单的仅基于 primary-key 的接口，以满足这些应用的需求。

Dynamo 综合运用了多种众所周知的技术来实现可扩展性与可用性：使用 **consistent hashing** [10] 对数据进行分区和复制，并通过 **object versioning** [12] 来促进 consistency。更新期间 replica 之间的一致性由一种 **quorum-like** 技术和去中心化的 **replica synchronization** 协议来维护。Dynamo 采用基于 **gossip** 的分布式 **failure detection** 与 **membership** 协议。Dynamo 是一个完全去中心化的系统，几乎不需要人工管理。可以在不进行任何手动分区或重新分布的情况下，向 Dynamo 添加或移除存储节点。

过去一年中，Dynamo 一直是 Amazon 电子商务平台中多个核心服务的底层存储技术。在繁忙的假日购物季期间，它成功且高效地扩展到了极高的峰值负载，且未发生任何停机。例如，维护购物车的服务（Shopping Cart Service）处理了数千万次请求，单日促成了远超 300 万笔结账（checkout）；管理会话状态的服务处理了数十万个并发活跃会话。

这项工作对研究界的主要贡献在于：评估了如何将不同技术结合起来，构建一个单一的高可用系统。它证明了 **eventually-consistent** 存储系统可以在生产环境中服务于要求严苛的应用。它还就如何调优这些技术以满足性能要求极其严格的生产系统需求提供了洞见。

本文结构如下：第 2 节介绍背景，第 3 节介绍相关工作，第 4 节介绍系统架构，第 5 节描述实现，第 6 节详述在生产环境中运行 Dynamo 获得的经验与洞见，第 7 节总结全文。本文中有多处本可以提供更多信息，但出于保护 Amazon 商业利益的需要，我们减少了一定程度的细节。因此，第 6 节中的 data center 内及跨 data center 延迟、第 6.2 节中的绝对请求速率，以及第 6.3 节中的宕机时长和工作负载，均以聚合指标而非绝对细节的形式给出。

## 2. 背景

Amazon 的电子商务平台由数百个协同工作的服务组成，提供从推荐到订单履约再到欺诈检测等各种功能。每个服务都通过定义良好的接口对外暴露，并可通过网络访问。这些服务托管在由分布于全球多个 data center 的数万台服务器构成的基础设施中。其中一些服务是无状态的（stateless，即聚合其他服务响应的服务），另一些是有状态的（stateful，即通过对存储在 persistent store 中的状态执行业务逻辑来生成响应的服务）。

传统上，生产系统将状态存储在关系型数据库中。然而，对于许多更常见的状态持久化使用模式来说，关系型数据库远非理想方案。这些服务中的大多数仅通过 primary key 存储和检索数据，并不需要 RDBMS 提供的复杂查询与管理功能。这些多余的功能需要昂贵的硬件和高度熟练的运维人员，使其成为一种非常低效的方案。此外，现有的复制技术有限，且通常选择 consistency 而牺牲 availability。尽管近年来取得了许多进展，但对数据库进行 scale-out 或使用智能分区方案进行负载均衡（load balancing）仍然并非易事。

本文描述的 Dynamo 是一种高可用的数据存储技术，旨在满足这类重要服务的需求。Dynamo 具有简单的 **key/value** 接口，高可用且具有明确定义的 **consistency window**，资源使用高效，并具有简单的 scale-out 方案以应对数据集规模或请求速率的增长。每个使用 Dynamo 的服务都运行各自独立的 Dynamo 实例。

### 2.1 系统假设与需求（System Assumptions and Requirements）

针对这类服务的存储系统具有以下需求：

**Query Model**：对由 key 唯一标识的数据项执行简单的读写操作。状态以二进制对象（即 blob）的形式存储，由唯一 key 标识。没有任何操作跨越多个数据项，也不需要关系型 schema。这一需求基于以下观察：Amazon 的相当一部分服务可以使用这种简单的 query model 正常工作，而不需要任何关系型 schema。Dynamo 面向需要存储相对较小对象（通常小于 1 MB）的应用。

**ACID Properties**：ACID（Atomicity, Consistency, Isolation, Durability）是一组保证数据库事务可靠处理的属性。在数据库的语境中，对数据的一次逻辑操作称为一个事务。Amazon 的经验表明，提供 ACID 保证的 data store 往往可用性较差。这一点已得到工业界和学术界的广泛认同 [5]。如果能换取高可用性，Dynamo 面向那些可以在较弱 consistency（即 ACID 中的 “C”）下运行的应用。Dynamo 不提供任何 isolation 保证，且仅允许单 key 更新。

**Efficiency**：系统需要在商用硬件（commodity hardware）基础设施上运行。在 Amazon 的平台上，服务有着严格的延迟要求，通常在分布的 **99.9th percentile** 处衡量。鉴于状态访问在服务运行中扮演关键角色，存储系统必须能够满足如此严格的 **SLA**（见下文第 2.2 节）。服务必须能够对 Dynamo 进行配置，使其持续满足延迟和吞吐量要求。其中的权衡涉及性能、成本效益、availability 和 durability 保证。

**Other Assumptions**：Dynamo 仅由 Amazon 的内部服务使用。其运行环境假定为非敌对环境，因此不存在认证（authentication）和授权（authorization）等安全相关需求。此外，由于每个服务使用其独立的 Dynamo 实例，其初始设计面向最多包含数百台存储主机的规模。我们将在后续章节讨论 Dynamo 的可扩展性限制以及可能的相关扩展。

### 2.2 服务等级协议（Service Level Agreements, SLA）

为了保证应用能够在有界时间（bounded time）内提供其功能，平台中的每一个依赖项都需要以更严格的界限提供其功能。客户端与服务之间会签订 **Service Level Agreement (SLA)**，这是一份正式协商的合同，客户端和服务在其中就若干与系统相关的特征达成一致，其中最突出的是客户端对特定 API 的预期请求速率分布以及在这些条件下的预期服务延迟。一个简单 SLA 的例子是：服务保证在每秒 500 个请求的峰值客户端负载下，对 99.9% 的请求在 300ms 内给出响应。

在 Amazon 去中心化的 service oriented 基础设施中，SLA 起着重要作用。例如，对某个电子商务网站的一次页面请求，通常需要页面渲染引擎向超过 150 个服务发送请求来构造响应。这些服务往往有多个依赖项，而这些依赖项又常常是其他服务，因此应用的调用图（call graph）具有不止一层的情况并不少见。为确保页面渲染引擎能够对页面交付时间维持明确的界限，调用链中的每个服务都必须遵守其性能合同。

![Figure 1: Service-oriented architecture of Amazon's platform](https://doc.pic.zhaiyy.cn/translations/09_Dynamo_SOSP2007/fig1_soa_architecture.png)

Figure 1 展示了 Amazon 平台架构的抽象视图，其中动态网页内容由页面渲染组件生成，而页面渲染组件又依次查询许多其他服务。一个服务可以使用不同的 data store 来管理其状态，且这些 data store 仅在该服务边界内可访问。一些服务作为聚合器（aggregator），通过调用其他几个服务来生成组合响应。通常，聚合器服务是无状态的，尽管它们会大量使用缓存。

业界制定面向性能的 SLA 时，常见的方法是使用平均值（average）、中位数（median）和预期方差（expected variance）来描述。在 Amazon，我们发现如果目标是构建一个让所有客户——而不仅仅是大多数客户——都有良好体验的系统，这些指标是不够的。例如，如果大量使用个性化技术，历史记录更长的客户需要更多处理，这会影响分布高端（high-end）的性能。以均值或中位数响应时间表述的 SLA，无法解决这一重要客户群体的性能问题。为解决这一问题，在 Amazon，SLA 在分布的 **99.9th percentile** 处表述和衡量。选择 99.9% 而非更高百分位数，是基于成本效益分析做出的决定——分析表明，要进一步大幅提升更高百分位的性能，成本将显著增加。Amazon 生产系统的经验表明，与满足基于均值或中位数定义的 SLA 的系统相比，这种方法提供了更好的整体体验。

本文中多次提及分布的 **99.9th percentile**，这反映了 Amazon 工程师从客户体验出发对性能的不懈关注。许多论文报告平均值，因此在有比较意义的地方我们也将其包含在内。然而，Amazon 的工程和优化工作并不聚焦于平均值。诸如负载均衡地选择写 **coordinator** 等多种技术，完全是以控制 99.9th percentile 处的性能为目标的。

存储系统在确立服务的 SLA 方面往往扮演重要角色，尤其是当业务逻辑相对轻量级时——许多 Amazon 服务正是如此。此时，状态管理就成为服务 SLA 的主要组成部分。Dynamo 的主要设计考量之一，就是让服务能够控制其系统属性（如 durability 和 consistency），并让服务在功能、性能和成本效益之间自行做出权衡。

### 2.3 设计考量（Design Considerations）

商业系统中传统上使用的数据复制算法会执行同步的 **replica coordination**，以提供 **strongly consistent** 的数据访问接口。为了达到这一级别的 consistency，这些算法被迫在某些故障场景下牺牲数据的 availability。例如，系统不是去处理答案正确性的不确定性，而是让数据变得不可用，直到完全确定答案是正确的。从非常早期的复制数据库研究开始就众所周知：面对网络故障的可能性时，**strong consistency** 与高数据 availability 无法同时实现 [2, 11]。因此，系统和应用需要清楚在哪些条件下可以实现哪些属性。

对于容易发生服务器和网络故障的系统，可以通过使用乐观复制（optimistic replication）技术来提高 availability：允许更改在后台传播到 replica，并容忍并发的、断连的（disconnected）工作。这种方法的挑战在于，它可能导致相互冲突的更改，必须对其进行检测和解决。这一 **conflict resolution** 过程引入了两个问题：何时解决冲突，以及由谁解决冲突。Dynamo 被设计为一个 **eventually consistent** 的 data store；也就是说，所有更新最终都会到达所有 replica。

一个重要的设计考量是决定何时执行更新冲突的解决过程，即冲突应该在读时（during reads）解决还是在写时（during writes）解决。许多传统的 data store 在写时执行 conflict resolution，以保持读操作简单 [7]。在这类系统中，如果 data store 在某一时刻无法到达所有（或大多数）replica，写操作可能会被拒绝。另一方面，Dynamo 瞄准的是 **“always writeable”** data store 的设计空间（即对写操作高度可用的 data store）。对于 Amazon 的许多服务来说，拒绝客户更新可能会导致糟糕的客户体验。例如，购物车服务必须允许客户即使在网络和服务器故障期间也能向购物车添加和移除商品。这一需求迫使我们将 conflict resolution 的复杂度推到读操作中，以确保写操作永远不会被拒绝。

下一个设计选择是由谁执行 conflict resolution 过程。这可以由 data store 完成，也可以由应用完成。如果 conflict resolution 由 data store 完成，它的选择相当有限。在这种情况下，data store 只能使用简单的策略，例如 **“last write wins”** [22]，来解决冲突更新。另一方面，由于应用了解数据 schema，它可以决定最适合其客户体验的 conflict resolution 方法。例如，维护客户购物车的应用可以选择 “合并（merge）” 冲突版本并返回一个统一的购物车。尽管有这种灵活性，一些应用开发者可能不想编写自己的 conflict resolution 机制，而是选择将其下推给 data store，由后者转而选择诸如 “last write wins” 这样的简单策略。

设计中秉持的其他关键原则包括：

**Incremental scalability**：Dynamo 应该能够每次增加一台存储主机（下文称为 “node”）来向外扩展，且对系统运维人员和系统本身的影响最小。

**Symmetry**：Dynamo 中的每个 node 都应具有与其对等节点（peer）相同的职责集合；不应该有承担特殊角色或额外职责集合的特殊节点。根据我们的经验，对称性简化了系统的部署配置与维护过程。

**Decentralization**：作为对称性的延伸，设计应偏好去中心化的 peer-to-peer 技术，而非集中式控制（centralized control）。过去，集中式控制曾导致宕机，我们的目标是尽可能避免它。这带来了一个更简单、更可扩展、更可用的系统。

**Heterogeneity**：系统需要能够利用所运行基础设施中的异构性（heterogeneity）。例如，工作负载分布必须与各个服务器的能力成比例。这对于在不一次性升级所有主机的情况下添加更高容量的新 node 至关重要。

## 3. 相关工作（Related Work）

### 3.1 Peer-to-Peer 系统

已有多个 peer-to-peer（P2P）系统研究过数据存储与分发问题。第一代 P2P 系统（如 Freenet 和 Gnutella¹）主要用作文件共享系统。这些是非结构化 P2P 网络的例子，其中 peer 之间的 overlay link 是任意建立的。在这些网络中，搜索查询通常通过泛洪（flooding）在网络中传播，以找到尽可能多共享该数据的 peer。P2P 系统随后演进到了下一代，即广为人知的结构化 P2P 网络。这些网络采用全局一致的协议，确保任何 node 都能高效地将搜索查询路由到拥有所需数据的某个 peer。像 Pastry [16] 和 Chord [20] 这样的系统使用路由机制，确保查询可以在有界跳数（bounded number of hops）内得到响应。为了减少多跳路由引入的额外延迟，一些 P2P 系统（例如 [14]）采用 $O(1)$ 路由，其中每个 peer 在本地维护足够的路由信息，以便在常数跳数内将请求（访问某个数据项）路由到合适的 peer。

在诸如此类的路由 overlay 之上，构建了多种存储系统，如 Oceanstore [9] 和 PAST [17]。Oceanstore 提供一个全局的、事务性的、持久化存储服务，支持对广泛复制的数据进行串行化更新。为了允许并发更新同时避免广域锁固有的诸多问题，它使用基于 conflict resolution 的更新模型。Conflict resolution 在 [21] 中被引入以减少事务中止的数量。Oceanstore 通过处理一系列更新、在它们之间选择一个全序（total order），然后按该顺序原子地应用它们来解决冲突。它是为数据复制到不可信基础设施上的环境构建的。相比之下，PAST 在 Pastry 之上为持久且不可变的对象提供了一个简单的抽象层。它假设应用可以在其之上构建所需的存储语义（如可变文件）。

### 3.2 分布式文件系统与数据库

为了性能、availability 和 durability 而分发数据，在文件系统和数据库系统领域已得到广泛研究。与仅支持扁平命名空间的 P2P 存储系统相比，分布式文件系统通常支持层次化命名空间。像 Ficus [15] 和 Coda [19] 这样的系统以牺牲 consistency 为代价来复制文件以获得高 availability。更新冲突通常使用专门的 conflict resolution 过程来管理。Farsite 系统 [1] 是一个分布式文件系统，它不像 NFS 那样使用任何集中式服务器。Farsite 利用复制实现了高 availability 和可扩展性。Google File System [6] 是另一个为托管 Google 内部应用状态而构建的分布式文件系统。GFS 采用简单的设计，由单个 master server 托管全部元数据，数据被拆分为 chunk 并存储在 chunkserver 上。Bayou 是一个分布式关系型数据库系统，它允许断连操作（disconnected operations）并提供 **eventual data consistency** [21]。

在这些系统中，Bayou、Coda 和 Ficus 允许断连操作，并对网络分区（network partition）和宕机等问题具有弹性。这些系统在 conflict resolution 过程上有所不同。例如，Coda 和 Ficus 执行系统级的 conflict resolution，而 Bayou 允许应用级的 resolution。不过，它们都保证 **eventual consistency**。与这些系统类似，Dynamo 允许读写操作即使在网络分区期间也能继续进行，并使用不同的 conflict resolution 机制来解决更新冲突。像 FAB [18] 这样的分布式块存储系统将大对象拆分为更小的块，并以高可用的方式存储每个块。与这些系统相比，key-value store 在此场景下更合适，因为：(a) 它旨在存储相对较小的对象（大小 < 1M），以及 (b) key-value store 更容易按应用进行单独配置。Antiquity 是一个为处理多服务器故障而设计的广域分布式存储系统 [23]。它使用安全日志来保护数据完整性，将每个日志复制到多台服务器上以实现 durability，并使用拜占庭容错（Byzantine fault tolerance）协议来保证数据一致性。与 Antiquity 相反，Dynamo 并不关注数据完整性和安全问题，而是为可信环境构建的。Bigtable 是一个用于管理结构化数据的分布式存储系统。它维护一个稀疏的、多维有序映射，允许应用使用多个属性访问其数据 [2]。与 Bigtable 相比，Dynamo 面向仅需要 key/value 访问的应用，主要关注高 availability——即使在发生网络分区或服务器故障的情况下也不拒绝更新。

传统的复制关系型数据库系统专注于为复制数据保证 **strong consistency** 的问题。尽管 strong consistency 为应用编写者提供了方便的编程模型，但这些系统在可扩展性和 availability 方面存在局限 [7]。这些系统无法处理网络分区，因为它们通常提供 strong consistency 保证。

> ¹ http://freenetproject.org/, http://www.gnutella.org

### 3.3 讨论

Dynamo 在目标需求方面与上述去中心化存储系统有所不同。首先，Dynamo 主要面向需要 **“always writeable”** data store 的应用，在此类 data store 中，不会因故障或并发写入而拒绝任何更新。这是许多 Amazon 应用的关键需求。其次，如前所述，Dynamo 是为单一管理域内的基础设施构建的，其中所有 node 都被假定为可信的。第三，使用 Dynamo 的应用不需要支持层次化命名空间（许多文件系统的常态）或复杂的关系型 schema（传统数据库所支持）。第四，Dynamo 是为延迟敏感型应用构建的，这些应用要求至少 99.9% 的读写操作在几百毫秒内完成。为了满足这些严格的延迟要求，我们必须避免通过多个 node 路由请求（这是 Chord 和 Pastry 等多个 distributed hash table 系统采用的典型设计）。这是因为多跳路由增加了响应时间的变异性（variability），从而增加了高百分位数处的延迟。Dynamo 可以被描述为一个 **zero-hop DHT**，其中每个 node 在本地维护足够的路由信息，以将请求直接路由到合适的 node。

## 4. 系统架构（System Architecture）

需要在生产环境中运行的存储系统的架构是复杂的。除了实际的数据持久化组件之外，系统还需要针对以下方面提供可扩展且健壮的解决方案：负载均衡、membership 与 failure detection、故障恢复、replica synchronization、过载处理、状态传输、并发与作业调度、请求编组（request marshalling）、请求路由、系统监控与告警，以及配置管理。由于篇幅所限，无法描述每个解决方案的细节，因此本文重点关注 Dynamo 中使用的核心分布式系统技术：分区（partitioning）、复制（replication）、版本化（versioning）、membership、故障处理（failure handling）和扩展（scaling）。Table 1 总结了 Dynamo 使用的技术列表及其各自的优势。

Table 1: Summary of techniques used in Dynamo and their advantages.

| Problem | Technique | Advantage |
| :--- | :--- | :--- |
| Partitioning | Consistent Hashing | Incremental Scalability |
| High Availability for writes | Vector clocks with reconciliation during reads | Version size is decoupled from update rates. |
| Handling temporary failures | Sloppy Quorum and hinted handoff | Provides high availability and durability guarantee when some of the replicas are not available. |
| Recovering from permanent failures | Anti-entropy using Merkle trees | Synchronizes divergent replicas in the background. |
| Membership and failure detection | Gossip-based membership protocol and failure detection. | Preserves symmetry and avoids having a centralized registry for storing membership and node liveness information. |

### 4.1 系统接口（System Interface）

Dynamo 通过一个简单的接口存储与 key 关联的对象；它暴露两个操作：`get()` 和 `put()`。`get(key)` 操作在存储系统中定位与该 key 关联的对象 replica，并返回一个对象或一个带有冲突版本的对象列表，同时返回一个 **context**。`put(key, context, object)` 操作根据关联的 key 确定对象 replica 的放置位置，并将 replica 写入磁盘。**context** 编码了关于该对象的系统元数据，对调用者是不透明的（opaque），包含对象版本等信息。context 信息随对象一起存储，以便系统验证 put 请求中提供的 context 对象的有效性。

Dynamo 将调用者提供的 key 和 object 都视为不透明的字节数组。它对 key 应用 MD5 哈希以生成一个 128 位标识符，该标识符用于确定负责服务该 key 的存储 node。

### 4.2 分区算法（Partitioning Algorithm）

Dynamo 的关键设计需求之一是必须支持增量扩展（scale incrementally）。这需要一种机制来在系统中的 node（即存储主机）集合上动态分区数据。Dynamo 的分区方案依赖 **consistent hashing** 来将负载分布到多台存储主机上。在 consistent hashing [10] 中，哈希函数的输出范围被视为一个固定的环形空间或 “环（ring）”（即最大的哈希值回绕到最小的哈希值）。系统中的每个 node 在该空间内被分配一个随机值，代表它在环上的 “位置（position）”。由 key 标识的每个数据项通过对其 key 进行哈希得出其在环上的位置，然后沿环顺时针行走，找到第一个位置大于该数据项位置的 node，从而将其分配给该 node。

![Figure 2: Partitioning and replication of keys in Dynamo ring](https://doc.pic.zhaiyy.cn/translations/09_Dynamo_SOSP2007/fig2_partitioning_ring.png)

因此，每个 node 负责环上位于它与其前驱 node 之间的区域。consistent hashing 的主要优势在于：一个 node 的离开或加入只会影响其紧邻的邻居，而其他 node 不受影响。

基本的 consistent hashing 算法存在一些挑战。首先，每个 node 在环上的随机位置分配会导致数据和负载分布不均匀。其次，基本算法忽视了 node 之间性能的异构性。为了解决这些问题，Dynamo 使用了 consistent hashing 的一种变体（类似于 [10, 20] 中使用的变体）：不是将每个 node 映射到环上的单个点，而是将每个 node 分配到环上的多个点。为此，Dynamo 使用了 **“virtual node”** 的概念。一个 virtual node 在系统中看起来像单个 node，但每个 node 可以负责不止一个 virtual node。实际上，当一个新 node 加入系统时，它会被分配环上的多个位置（下文称为 **“token”**）。关于精细调优 Dynamo 分区方案的过程将在第 6 节讨论。

使用 **virtual node** 具有以下优势：

- 如果一个 node 变得不可用（由于故障或例行维护），该 node 处理的负载会均匀分散到其余可用 node 上。
- 当一个 node 再次变为可用，或有新 node 加入系统时，新可用的 node 会从其他每个可用 node 处接管大致相等的负载。
- 一个 node 负责的 virtual node 数量可以根据其容量来决定，从而适应物理基础设施中的异构性。

### 4.3 复制（Replication）

为了实现高 availability 和 durability，Dynamo 将其数据复制到多台主机上。每个数据项被复制到 $N$ 台主机上，其中 $N$ 是按实例（“per-instance”）配置的参数。每个 key $k$ 被分配给一个 **coordinator** node（如上一节所述）。coordinator 负责复制落在其范围内的所有数据项。除了在本地存储其范围内的每个 key 之外，coordinator 还将这些 key 复制到环上顺时针方向的后 $N-1$ 个后继 node 上。这使得系统中的每个 node 都负责环上位于它与其第 $N$ 个前驱 node 之间的区域。在 Figure 2 中，node B 除了在本地存储 key $k$ 之外，还将其复制到 node C 和 node D。node D 将存储落在范围 $(A, B]$、$(B, C]$ 和 $(C, D]$ 内的 key。

负责存储特定 key 的 node 列表称为 **preference list**。如第 4.8 节所述，系统的设计使得系统中的每个 node 都能确定任何特定 key 的 preference list 中应该包含哪些 node。为了应对 node 故障，preference list 包含超过 $N$ 个 node。请注意，由于使用了 virtual node，某个特定 key 的前 $N$ 个后继位置可能由少于 $N$ 个不同的物理 node 拥有（即一个 node 可能持有前 $N$ 个位置中的不止一个）。为了解决这一问题，构建 key 的 preference list 时会跳过环上的位置，以确保列表仅包含不同的物理 node。

### 4.4 数据版本化（Data Versioning）

Dynamo 提供 **eventual consistency**，允许更新异步传播到所有 replica。一次 `put()` 调用可能在更新应用到所有 replica 之前就返回给调用者，这可能导致随后的 `get()` 操作返回一个不包含最新更新的对象。如果没有故障，更新传播时间存在一个上界。然而，在某些故障场景下（例如服务器宕机或网络分区），更新可能在很长一段时间内都无法到达所有 replica。

Amazon 平台中有一类应用可以容忍此类不一致性，并且能够被构建为在这些条件下运行。例如，购物车应用要求 “Add to Cart” 操作永远不能被遗忘或拒绝。如果购物车的最新状态不可用，而用户对较旧版本的购物车进行了修改，该修改仍然是有意义的，应该被保留。但与此同时，它不应覆盖当前不可用的购物车状态，因为后者本身可能包含需要保留的修改。请注意，“add to cart” 和 “delete item from cart” 操作都会被转换为对 Dynamo 的 put 请求。当客户想要向购物车添加（或从中移除）商品而最新版本不可用时，该商品会被添加到（或从中移除）较旧版本中，分叉的版本会在稍后进行调和（reconcile）。

为了提供这种保证，Dynamo 将每次修改的结果视为数据的一个新的、不可变的版本。它允许同一对象的多个版本同时存在于系统中。大多数情况下，新版本会涵盖（subsume）之前的版本，系统本身可以确定权威版本（**syntactic reconciliation**）。

然而，在故障与并发更新同时存在的情况下，可能会发生版本分支（version branching），导致同一对象出现冲突版本。在这些情况下，系统无法调和同一对象的多个版本，客户端必须执行调和，以将数据演进的多个分支合并回一个（**semantic reconciliation**）。合并操作的典型例子是 “merge” 客户购物车的不同版本。使用这种调和机制，“add to cart” 操作永远不会丢失。不过，已删除的商品可能会重新出现（resurface）。

必须理解的是，某些故障模式可能会导致系统中不仅有两个，而是有同一数据的多个版本。在存在网络分区和 node 故障的情况下进行更新，可能会导致对象具有不同的版本子历史，系统未来将需要对它们进行调和。这要求我们在设计应用时，显式地承认同一数据可能存在多个版本（以便永远不丢失任何更新）。

Dynamo 使用 **vector clock** [12] 来捕获同一对象不同版本之间的因果关系（causality）。一个 vector clock 实质上是一组 `(node, counter)` 对的列表。每个对象的每个版本都关联一个 vector clock。通过检查两个对象版本的 vector clock，可以判断它们是位于并行分支上还是具有因果顺序。如果第一个对象 clock 中的 counter 对于所有 node 都小于或等于第二个 clock 中的对应值，那么前者是后者的祖先，可以被遗忘。否则，这两次更改被视为存在冲突，需要进行 reconciliation。

在 Dynamo 中，当客户端希望更新一个对象时，必须指定它正在更新哪个版本。这是通过传入它从之前的读操作中获取的 **context** 来完成的，其中包含 vector clock 信息。在处理读请求时，如果 Dynamo 能够访问到无法进行 syntactic reconciliation 的多个分支，它将返回叶子节点上的所有对象，并在 context 中附带相应的版本信息。使用该 context 的更新操作被视为已经调和了分叉版本，这些分支将被合并为一个新版本。

为了说明 vector clock 的用法，我们来看 Figure 3 所示的例子。一个客户端写入一个新对象。处理该 key 写入的 node（假设为 $S_x$）递增其序列号，并用它创建数据的 vector clock。系统现在拥有对象 $D1$ 及其关联的 clock $[(S_x, 1)]$。客户端更新该对象。假设同一个 node 也处理了这个请求。系统现在还拥有对象 $D2$ 及其关联的 clock $[(S_x, 2)]$。$D2$ 衍生自 $D1$，因此覆盖了 $D1$，不过在尚未看到 $D2$ 的 node 上可能仍残留有 $D1$ 的 replica。假设同一个客户端再次更新该对象，且由另一台服务器（假设为 $S_y$）处理该请求。系统现在拥有数据 $D3$ 及其关联的 clock $[(S_x, 2), (S_y, 1)]$。

![Figure 3: Version evolution of an object over time](https://doc.pic.zhaiyy.cn/translations/09_Dynamo_SOSP2007/fig3_version_evolution.png)

接下来假设另一个客户端读取了 $D2$ 并尝试更新它，由另一个 node（假设为 $S_z$）执行写入。系统现在拥有 $D4$（$D2$ 的后代），其版本 clock 为 $[(S_x, 2), (S_z, 1)]$。一个知道 $D1$ 或 $D2$ 的 node 在收到 $D4$ 及其 clock 后，可以判断出 $D1$ 和 $D2$ 已被新数据覆盖，可以进行垃圾回收（garbage collection）。一个知道 $D3$ 并收到 $D4$ 的 node 会发现它们之间没有因果关系。换言之，$D3$ 和 $D4$ 中各自存在未反映在对方中的更改。两个版本的数据都必须保留，并在读取时呈现给客户端以进行 **semantic reconciliation**。

现在假设某个客户端同时读取了 $D3$ 和 $D4$（context 将反映出该次读取发现了这两个值）。此次读取的 context 是 $D3$ 和 $D4$ 的 clock 的汇总，即 $[(S_x, 2), (S_y, 1), (S_z, 1)]$。如果客户端执行了 reconciliation 并且由 node $S_x$ 协调此次写入，$S_x$ 将更新其在 clock 中的序列号。新数据 $D5$ 将具有以下 clock：$[(S_x, 3), (S_y, 1), (S_z, 1)]$。

vector clock 的一个潜在问题是：如果许多服务器协调过对某个对象的写入，vector clock 的大小可能会增长。在实践中，这不太可能发生，因为写入通常由 preference list 中的前 $N$ 个 node 之一处理。在发生网络分区或多服务器故障的情况下，写请求可能会由不在 preference list 前 $N$ 个 node 中的 node 处理，导致 vector clock 的大小增长。在这些场景下，需要限制 vector clock 的大小。为此，Dynamo 采用以下 clock 截断方案：除了每个 `(node, counter)` 对之外，Dynamo 还存储一个时间戳，表示该 node 上次更新该数据项的时间。当 vector clock 中的 `(node, counter)` 对数量达到阈值（例如 10）时，最旧的一对将从 clock 中移除。显然，这种截断方案可能导致 reconciliation 效率低下，因为无法准确推导出后代关系。然而，这一问题在生产环境中尚未出现，因此尚未对此进行深入研究。

### 4.5 `get()` 和 `put()` 操作的执行

Dynamo 中的任何存储 node 都有资格接收针对任何 key 的客户端 `get` 和 `put` 操作。本节中为简单起见，我们描述这些操作在无故障环境下是如何执行的；在下一节中，我们描述在故障期间如何执行读写操作。

`get` 和 `put` 操作都通过 Amazon 基础设施特有的请求处理框架在 HTTP 上调用。客户端选择 node 有两种策略：(1) 将请求路由通过一个通用负载均衡器（generic load balancer），由其根据负载信息选择一个 node；或者 (2) 使用一个分区感知（partition-aware）的客户端库，直接将请求路由到合适的 **coordinator** node。第一种方法的优势在于客户端不必在其应用中链接任何特定于 Dynamo 的代码，而第二种策略可以实现更低的延迟，因为它跳过了一次潜在的转发步骤。

处理读或写操作的 node 称为 **coordinator**。通常，这是 preference list 中前 $N$ 个 node 中的第一个。如果请求是通过负载均衡器接收的，访问某个 key 的请求可能会被路由到环上的任意随机 node。在这种情况下，如果接收请求的 node 不在所请求 key 的 preference list 的前 $N$ 个 node 中，它不会协调该请求；相反，该 node 会将请求转发到 preference list 中前 $N$ 个 node 中的第一个。

读写操作涉及 preference list 中的前 $N$ 个健康（healthy）node，跳过那些宕机或不可访问的 node。当所有 node 都健康时，访问的是 key 的 preference list 中的前 $N$ 个 node。当出现 node 故障或网络分区时，会访问 preference list 中排名更靠后的 node。

为了维护 replica 之间的一致性，Dynamo 使用类似于 quorum 系统中的一致性协议。该协议有两个关键的可配置值：$R$ 和 $W$。$R$ 是成功读操作必须参与的最小 node 数量。$W$ 是成功写操作必须参与的最小 node 数量。将 $R$ 和 $W$ 设置为满足 $R + W > N$ 会产生一个 **quorum-like** 系统。在此模型中，`get`（或 `put`）操作的延迟由最慢的那个 $R$（或 $W$）replica 决定。因此，$R$ 和 $W$ 通常被配置为小于 $N$，以提供更好的延迟。

收到针对某个 key 的 `put()` 请求后，coordinator 为新版本生成 vector clock 并将新版本写入本地。然后，coordinator 将新版本（连同新的 vector clock）发送给排名最高的 $N$ 个可达 node。如果至少有 $W - 1$ 个 node 作出响应，则认为写入成功。

类似地，对于 `get()` 请求，coordinator 向该 key 的 preference list 中排名最高的 $N$ 个可达 node 请求该 key 的所有现有数据版本，然后等待 $R$ 个响应后再将结果返回给客户端。如果 coordinator 最终收集到了数据的多个版本，它会将所有被其认为没有因果关系的版本全部返回。这些分叉的版本随后被调和，覆盖当前版本的已调和版本将被写回。

### 4.6 故障处理：Hinted Handoff

如果 Dynamo 使用传统的 quorum 方法，它在服务器故障和网络分区期间将变得不可用，甚至在最简单的故障条件下也会降低 durability。为了弥补这一点，它不强制执行严格的 quorum membership，而是使用 **“sloppy quorum”**；所有读写操作都在 preference list 中的前 $N$ 个健康 node 上执行，这些 node 并不总是沿着 consistent hashing 环行走时遇到的前 $N$ 个 node。

考虑 Figure 2 中 $N=3$ 的 Dynamo 配置示例。在这个例子中，如果 node A 在写操作期间暂时宕机或不可达，那么通常本应存放在 A 上的 replica 现在会被发送到 node D。这样做是为了维持期望的 availability 和 durability 保证。发送到 D 的 replica 在其元数据中会带有一个提示（hint），指明该 replica 原本预期的接收 node（在此例中为 A）。接收 hinted replica 的 node 会将它们保存在一个单独的本地数据库中，该数据库会被定期扫描。一旦检测到 A 已恢复，D 将尝试将该 replica 投递给 A。一旦传输成功，D 就可以从其本地存储中删除该对象，而不会减少系统中的 replica 总数。

通过使用 **hinted handoff**，Dynamo 确保读写操作不会因临时 node 或网络故障而失败。需要最高级别 availability 的应用可以将 $W$ 设置为 1，这确保只要系统中还有一个 node 能够将该 key 持久地写入其本地存储，写入就会被接受。因此，只有当系统中的所有 node 都不可用时，写请求才会被拒绝。然而，在实践中，Amazon 生产环境中的大多数服务会设置更高的 $W$ 以满足期望的 durability 级别。关于配置 $N$、$R$ 和 $W$ 的更详细讨论见第 6 节。

一个高可用存储系统必须能够应对整个 data center 的故障。data center 故障可能由于断电、冷却故障、网络故障和自然灾害而发生。Dynamo 的配置使得每个对象都在多个 data center 之间进行复制。本质上，key 的 preference list 被构建为使存储 node 分布在多个 data center 中。这些 data center 通过高速网络链路相连。这种跨多个 data center 复制的方案使我们能够应对整个 data center 的故障，而不发生数据中断。

### 4.7 处理永久故障：Replica Synchronization

在系统 membership 抖动（churn）较低且 node 故障是短暂的情况下，hinted handoff 效果最好。存在这样的场景：hinted replica 在被归还给原始 replica node 之前就变得不可用了。为了应对这种情况以及对 durability 的其他威胁，Dynamo 实现了一种 **anti-entropy**（**replica synchronization**）协议，以保持 replica 同步。

为了更快地检测 replica 之间的不一致性并最大限度地减少传输的数据量，Dynamo 使用了 **Merkle tree** [13]。Merkle tree 是一种哈希树，其叶子节点是各个 key 的值的哈希。树中较高的父节点是其各自子节点的哈希。Merkle tree 的主要优势在于，树的每个分支都可以独立检查，而无需 node 下载整棵树或整个数据集。此外，Merkle tree 有助于减少检查 replica 之间不一致性时需要传输的数据量。例如，如果两棵树的根节点哈希值相等，那么树中叶子节点的值也相等，node 不需要同步。如果不相等，则意味着某些 replica 的值不同。在这种情况下，node 可以交换子节点的哈希值，这一过程持续进行，直到到达树的叶子节点，此时主机就可以识别出 “不同步（out of sync）” 的 key。Merkle tree 最大限度地减少了同步所需传输的数据量，并减少了 anti-entropy 过程中执行的磁盘读取次数。

Dynamo 按如下方式使用 Merkle tree 进行 anti-entropy：每个 node 为它托管的每个 key range（由一个 virtual node 覆盖的 key 集合）维护一棵独立的 Merkle tree。这允许 node 比较某个 key range 内的 key 是否是最新的。在此方案中，两个 node 交换它们共同托管的 key range 对应的 Merkle tree 的根节点。随后，使用上述树遍历方案，node 确定它们之间是否存在任何差异并执行相应的同步操作。这种方案的缺点是：当有 node 加入或离开系统时，许多 key range 会发生变化，从而需要重新计算这些树。不过，这一问题可以通过第 6.2 节中描述的改进版分区方案来解决。

### 4.8 Membership 与 Failure Detection

#### 4.8.1 Ring Membership

在 Amazon 的环境中，node 宕机（由于故障和维护任务）通常是短暂的，但可能会持续较长时间。node 宕机很少意味着永久离开，因此不应导致分区分配的重新平衡（rebalancing）或不可达 replica 的修复。同样，人为失误也可能导致意外启动新的 Dynamo node。出于这些原因，使用显式机制来发起从 Dynamo 环中添加和移除 node 被认为是合适的。管理员使用命令行工具或浏览器连接到某个 Dynamo node，并发出 membership 变更指令，以将某个 node 加入环或从环中移除。服务该请求的 node 将 membership 变更及其发出时间写入 persistent store。由于 node 可以被多次移除并重新加入，membership 变更构成了一个历史记录。基于 **gossip** 的协议负责传播 membership 变更，并维护一个关于 membership 的 **eventually consistent** 视图。每个 node 每秒联系一个随机选择的 peer，两个 node 高效地调和它们持久化保存的 membership 变更历史。

当一个 node 首次启动时，它会选择其 token 集合（consistent hash 空间中的 virtual node），并将 node 映射到各自对应的 token 集合。该映射持久化保存在磁盘上，最初仅包含本地 node 和 token 集合。存储在不同 Dynamo node 上的映射，在调和 membership 变更历史的同一次通信交换中进行调和。因此，分区和放置信息也通过基于 gossip 的协议传播，每个存储 node 都知晓其 peer 所处理的 token range。这使得每个 node 能够直接将一个 key 的读写操作转发到正确的 node 集合。

#### 4.8.2 External Discovery

上述机制可能会暂时导致逻辑上被分区的 Dynamo 环。例如，管理员可能联系 node A 将 A 加入环，然后联系 node B 将 B 加入环。在这种场景下，node A 和 B 会各自认为自己是环的成员，但两者都不会立即意识到对方的存在。为了防止逻辑分区，一些 Dynamo node 扮演 **seed** 的角色。**seed node** 是通过外部机制发现且为所有 node 所知的 node。由于所有 node 最终都会与一个 seed 调和其 membership，逻辑分区极不可能发生。seed 可以从静态配置或配置服务中获取。通常，seed 是 Dynamo 环中功能完备的 node。

#### 4.8.3 Failure Detection

Dynamo 中的 **failure detection** 用于避免在 `get()` 和 `put()` 操作以及传输分区和 hinted replica 时尝试与不可达的 peer 通信。出于避免失败通信尝试的目的，纯本地的 failure detection 概念就完全足够了：如果 node B 不响应 node A 的消息，node A 可以认为 node B 已故障（即使 B 对 node C 的消息是有响应的）。在存在稳定速率的客户端请求、并在 Dynamo 环中产生 node 间通信的情况下，当 node B 未能响应消息时，node A 会很快发现 B 无响应；node A 随后使用替代 node 来服务映射到 B 的分区的请求；A 会定期重试 B 以检查后者是否恢复。在没有客户端请求驱动两个 node 之间的流量时，两个 node 实际上都不需要知道对方是否可达且有响应。

去中心化的 failure detection 协议使用简单的 gossip 风格协议，使系统中的每个 node 都能了解其他 node 的到达（或离开）。关于去中心化 failure detector 以及影响其准确性的参数的详细信息，感兴趣的读者可参阅 [8]。Dynamo 的早期设计使用了去中心化 failure detector 来维护故障状态的全局一致视图。后来发现，显式的 node 加入和离开方法消除了对故障状态全局视图的需求。这是因为永久性的 node 添加和移除会通过显式的 node 加入和离开方法通知给各个 node，而临时性的 node 故障则由各个 node 在无法与其他 node 通信时（在转发请求期间）自行检测。

### 4.9 添加/移除存储节点（Adding/Removing Storage Nodes）

当一个新 node（假设为 X）加入系统时，它会被分配多个随机散布在环上的 token。对于分配给 node X 的每个 key range，当前可能有若干个 node（少于或等于 $N$ 个）负责处理落在该 token range 内的 key。由于将 key range 分配给了 X，一些现有 node 不再需要存储其中的部分 key，这些 node 会将这些 key 传输给 X。让我们考虑一个简单的自举（bootstrapping）场景：node X 被添加到 Figure 2 所示环中 A 和 B 之间的位置。当 X 加入系统时，它负责存储落在范围 $(F, G]$、$(G, A]$ 和 $(A, X]$ 内的 key。因此，node B、C 和 D 不再需要存储这些对应范围内的 key。所以，node B、C 和 D 会主动提议并在得到 X 确认后传输相应的 key 集合。当一个 node 从系统中移除时，key 的重新分配以相反的过程进行。

运维经验表明，这种方法能够将 key 分发的负载均匀地分散到各个存储 node 上，这对于满足延迟要求以及确保快速自举至关重要。最后，通过在源 node 和目标 node 之间增加一轮确认，可以确保目标 node 不会收到针对给定 key range 的任何重复传输。

## 5. 实现（Implementation）

在 Dynamo 中，每个存储 node 有三个主要的软件组件：请求协调（request coordination）、membership 与 failure detection，以及本地持久化引擎（local persistence engine）。所有这些组件均以 Java 实现。

Dynamo 的本地持久化组件允许插入不同的存储引擎。正在使用的引擎包括 Berkeley Database (BDB) Transactional Data Store²、BDB Java Edition、MySQL 以及带持久化后备存储的内存缓冲区（in-memory buffer）。设计可插拔持久化组件的主要原因，是为了选择最适合应用访问模式的存储引擎。例如，BDB 通常可以处理数十 KB 量级的对象，而 MySQL 可以处理更大尺寸的对象。应用根据其对象大小分布来选择 Dynamo 的本地持久化引擎。Dynamo 的大多数生产实例使用 BDB Transactional Data Store。

请求协调组件构建在事件驱动的消息传递基底（event-driven messaging substrate）之上，其中消息处理流水线被拆分为多个阶段，类似于 SEDA 架构 [24]。所有通信均使用 Java NIO channel 实现。

coordinator 代表客户端执行读写请求：从多个 node 收集数据（对于读操作）或将数据存储到多个 node 上（对于写操作）。每个客户端请求都会在接收该请求的 node 上创建一个状态机（state machine）。该状态机包含用于识别负责某个 key 的 node、发送请求、等待响应、潜在的重试、处理回复以及将响应打包返回给客户端的全部逻辑。每个状态机实例恰好处理一个客户端请求。例如，一次读操作实现如下状态机：(i) 向 node 发送读请求；(ii) 等待所需的最少响应数；(iii) 如果在给定时间界限内收到的回复太少，则使请求失败；(iv) 否则收集所有数据版本并确定要返回的版本；以及 (v) 如果启用了版本化，执行 syntactic reconciliation 并生成一个不透明的写 context，其中包含涵盖所有剩余版本的 vector clock。为简洁起见，此处省略了故障处理和重试状态。在将读响应返回给调用者之后，状态机会再等待一小段时间，以接收任何尚未到达的响应。如果任何响应中返回了陈旧版本（stale version），coordinator 会用最新版本更新这些 node。这一过程称为 **read repair**，因为它在合适的时机修复了错过最近更新的 replica，从而减轻了 anti-entropy 协议的负担。

如前所述，写请求由 preference list 中前 $N$ 个 node 之一协调。尽管始终让前 $N$ 个 node 中的第一个来协调写入、从而将所有写入串行化到单一位置看起来很理想，但这种方法导致了负载分布不均，从而引发了 SLA 违约。这是因为请求负载在各个对象之间并非均匀分布。为了解决这一问题，允许 preference list 中前 $N$ 个 node 中的任意一个协调写入。特别地，由于每次写入通常紧跟在一次读操作之后，写入的 coordinator 被选为在之前那次读操作中响应最快的 node，该信息存储在请求的 context 信息中。这一优化使我们能够选中持有前一次读操作所读取数据的 node，从而提高了获得 **“read-your-writes” consistency** 的几率。它还降低了请求处理性能的变异性，从而改善了 99.9th percentile 处的性能。

> ² http://www.oracle.com/database/berkeley-db.html

## 6. 经验与教训（Experiences & Lessons Learned）

Dynamo 被多个具有不同配置的服务所使用。这些实例在版本调和（version reconciliation）逻辑和读写 quorum 特征方面有所不同。以下是 Dynamo 的主要使用模式：

- **基于业务逻辑的调和（Business logic specific reconciliation）**：这是 Dynamo 的一种流行用例。每个数据对象被复制到多个 node 上。当出现分叉版本时，客户端应用执行自己的 reconciliation 逻辑。前文讨论的购物车服务是此类模式的典型例子。其业务逻辑通过合并客户购物车的不同版本来调和对象。
- **基于时间戳的调和（Timestamp based reconciliation）**：这种情况与前一种仅在 reconciliation 机制上有所不同。当出现分叉版本时，Dynamo 执行简单的基于时间戳的 “last write wins” reconciliation 逻辑；即选择物理时间戳值最大的对象作为正确版本。维护客户会话信息的服务就是使用该模式的一个很好例子。
- **高性能读引擎（High performance read engine）**：虽然 Dynamo 是作为 “always writeable” data store 构建的，但少数服务正在调整其 quorum 特征，将其用作高性能读引擎。通常，这些服务具有很高的读请求速率和很少的更新操作。在这种配置下，通常将 $R$ 设置为 1，将 $W$ 设置为 $N$。对于这些服务，Dynamo 提供了跨多个 node 分区和复制其数据的能力，从而提供了增量可扩展性。其中一些实例充当存储在更重量级后备存储中的数据的权威持久化缓存（authoritative persistence cache）。维护商品目录和促销商品的服务属于这一类别。

Dynamo 的主要优势在于其客户端应用可以调整 $N$、$R$ 和 $W$ 的值，以达到其期望的性能、availability 和 durability 级别。例如，$N$ 的值决定了每个对象的 durability。Dynamo 用户使用的 $N$ 的典型值为 3。

$W$ 和 $R$ 的值会影响对象的 availability、durability 和 consistency。例如，如果 $W$ 设置为 1，那么只要系统中至少还有一个 node 能够成功处理写请求，系统就永远不会拒绝写请求。然而，较低的 $W$ 和 $R$ 值会增加不一致的风险，因为即使写请求尚未被大多数 replica 处理，也会被视为成功并返回给客户端。当写请求虽然仅在少数 node 上持久化但已成功返回给客户端时，这也会为 durability 引入一个脆弱窗口（vulnerability window）。

传统观念认为 durability 和 availability 是相辅相成的。然而，在这里情况未必如此。例如，可以通过增大 $W$ 来缩小 durability 的脆弱窗口。但这可能会增加拒绝请求的概率（从而降低 availability），因为需要更多存储主机处于存活状态才能处理写请求。

Dynamo 的多个实例使用的常见 $(N, R, W)$ 配置是 $(3, 2, 2)$。选择这些值是为了满足性能、durability、consistency 和 availability SLA 所需的级别。

本节展示的所有测量数据都是在运行着 $(3, 2, 2)$ 配置、包含约数百个具有同构硬件配置 node 的线上系统上采集的。如前所述，Dynamo 的每个实例都包含位于多个 data center 中的 node。这些 data center 通常通过高速网络链路相连。回想一下，要生成成功的 `get`（或 `put`）响应，需要有 $R$（或 $W$）个 node 向 coordinator 作出响应。显然，data center 之间的网络延迟会影响响应时间，因此 node（及其所在的 data center 位置）的选择应确保满足应用的目标 SLA。

### 6.1 平衡性能与 Durability（Balancing Performance and Durability）

虽然 Dynamo 的主要设计目标是构建一个高可用的 data store，但在 Amazon 平台上性能是同等重要的标准。如前所述，为了提供一致的客户体验，Amazon 的服务将其性能目标设定在较高的百分位数（例如 **99.9th** 或 **99.99th percentile**）。使用 Dynamo 的服务的典型 SLA 要求是：99.9% 的读写请求在 300ms 内执行完毕。

由于 Dynamo 运行在标准商用硬件组件上，其 I/O 吞吐量远低于高端企业级服务器，因此为读写操作提供持续的高性能并非易事。读写操作涉及多个存储 node，这使得挑战变得更大，因为这些操作的性能受限于最慢的那个 $R$ 或 $W$ replica。Figure 4 展示了在 30 天内 Dynamo 读写操作的平均值和 99.9th percentile 延迟。如图所示，延迟呈现出明显的昼夜周期模式（diurnal pattern），这是传入请求速率昼夜周期模式的结果（即白天和夜间的请求速率存在显著差异）。此外，写延迟明显高于读延迟，因为写操作总是会导致磁盘访问。同时，99.9th percentile 延迟约为 200 ms，比平均值高出一个数量级。这是因为 99.9th percentile 延迟受多种因素影响，例如请求负载、对象大小和局部性模式的变异性。

![Figure 4: Average and 99.9 percentiles of latencies for read and write requests](https://doc.pic.zhaiyy.cn/translations/09_Dynamo_SOSP2007/fig4_latency_read_write.png)

*Figure 4：2006 年 12 月峰值请求季期间读写请求的平均延迟和 99.9 percentile 延迟。x 轴上相邻刻度之间的间隔对应 12 小时。延迟遵循与请求速率相似的昼夜模式，且 99.9 percentile 延迟比平均值高出一个数量级。*

虽然这一性能水平对许多服务来说是可以接受的，但少数面向客户的服务要求更高的性能水平。对于这些服务，Dynamo 提供了以 durability 保证换取性能的能力。在该优化中，每个存储 node 在其主内存中维护一个对象缓冲区（object buffer）。每个写操作都存储在缓冲区中，并由写入线程定期写入存储。在这种方案中，读操作首先检查所请求的 key 是否存在于缓冲区中。如果存在，则从缓冲区而非存储引擎读取该对象。

![Figure 5: Comparison of performance of 99.9th percentile latencies for buffered vs. unbuffered writes](https://doc.pic.zhaiyy.cn/translations/09_Dynamo_SOSP2007/fig5_latency_buffered_writes.png)

*Figure 5：24 小时内带缓冲写入（buffered writes）与无缓冲写入（non-buffered writes）的 99.9th percentile 延迟性能对比。x 轴上相邻刻度之间的间隔对应 1 小时。*

这一优化即使对于仅包含一千个对象的非常小的缓冲区，也在峰值流量期间将 99.9th percentile 延迟降低了 5 倍（见 Figure 5）。此外，如图所示，写缓冲平滑了更高百分位数的延迟。显然，这种方案以 durability 换取了性能。在此方案中，服务器崩溃可能会导致队列中等待写入的缓冲区数据丢失。为了降低 durability 风险，写操作被改进为：coordinator 从 $N$ 个 replica 中选择一个来执行 “durable write”。由于 coordinator 仅等待 $W$ 个响应，写操作的性能不受这单个 replica 执行 durable write 性能的影响。

### 6.2 确保均匀的负载分布（Ensuring Uniform Load distribution）

Dynamo 使用 **consistent hashing** 将其 key space 分区到各个 replica 上，并确保均匀的负载分布。假设 key 的访问分布没有高度偏斜，均匀的 key 分布可以帮助我们实现均匀的负载分布。特别地，Dynamo 的设计假设：即使访问分布存在显著偏斜，分布的热门端也有足够多的 key，从而使得处理热门 key 的负载可以通过分区均匀地分散到各个 node 上。本节讨论在 Dynamo 中观察到的负载不均衡情况，以及不同分区策略对负载分布的影响。

为了研究负载不均衡及其与请求负载的相关性，我们在 24 小时内以 30 分钟为间隔测量了每个 node 收到的请求总数。在给定的时间窗口内，如果某 node 的请求负载与平均负载的偏差小于特定阈值（此处为 15%），则该 node 被视为 “均衡（in-balance）”；否则，该 node 被视为 “不均衡（out-of-balance）”。Figure 6 展示了在此期间 “不均衡” node 的比例（下文称为 “不均衡率，imbalance ratio”）。作为参考，图中还绘制了在此期间整个系统收到的对应请求负载。如图所示，不均衡率随着负载的增加而降低。例如，在低负载期间，不均衡率高达 20%，而在高负载期间，它接近 10%。直观上，这可以解释为：在高负载下，大量热门 key 被访问，由于 key 的均匀分布，负载得到了均匀分散。然而，在低负载下（负载为测量峰值负载的 1/8），被访问的热门 key 较少，导致更高的负载不均衡。

![Figure 6: Fraction of nodes that are out-of-balance](https://doc.pic.zhaiyy.cn/translations/09_Dynamo_SOSP2007/fig6_out_of_balance.png)

*Figure 6：不均衡 node（即请求负载偏离系统平均负载超过特定阈值的 node）的比例及其对应的请求负载。x 轴上刻度之间的间隔对应 30 分钟的时间段。*

本节接下来讨论 Dynamo 的分区方案如何随时间演进及其对负载分布的影响。

**Strategy 1：每个 node $T$ 个随机 token，按 token 值分区**：这是生产环境中部署的初始策略（如第 4.2 节所述）。在此方案中，每个 node 被分配 $T$ 个 token（从哈希空间中均匀随机选择）。所有 node 的 token 按其在哈希空间中的值进行排序。每两个相邻的 token 定义一个范围。最后一个 token 和第一个 token 形成一个从哈希空间最大值 “回绕（wrap）” 到最小值的范围。由于 token 是随机选择的，这些范围的大小各不相同。随着 node 加入和离开系统，token 集合发生变化，范围也随之变化。请注意，每个 node 维护 membership 所需的空间随系统中的 node 数量线性增长。

在使用此策略期间，遇到了以下问题。首先，当一个新 node 加入系统时，它需要从其他 node “窃取（steal）” 其 key range。然而，将 key range 移交给新 node 的那些 node 必须扫描其本地持久化存储，以检索适当的数据项集合。请注意，在生产 node 上执行此类扫描操作非常棘手，因为扫描是高度资源密集型的操作，且必须在后台执行而不影响客户性能。这要求我们以最低优先级运行自举任务。然而，这显著减慢了自举过程，在繁忙的购物季——当 node 每天处理数百万次请求时——自举花费了将近一天时间才完成。其次，当 node 加入/离开系统时，许多 node 处理的 key range 会发生变化，需要为新范围重新计算 Merkle tree，这在生产系统上是一项相当繁重的操作。最后，由于 key range 的随机性，没有简单的方法来对整个 key space 拍快照（snapshot），这使得归档（archival）过程变得复杂。在此方案中，归档整个 key space 需要我们分别从每个 node 检索 key，效率极低。

该策略的根本问题在于：数据分区（data partitioning）与数据放置（data placement）方案是交织在一起的。例如，在某些情况下，人们希望向系统添加更多 node 以应对请求负载的增加。然而，在此场景下，不可能在不影响数据分区的情况下添加 node。理想情况下，希望为分区和放置使用独立的方案。为此，评估了以下策略：

**Strategy 2：每个 node $T$ 个随机 token，等大分区（equal sized partitions）**：在此策略中，哈希空间被划分为 $Q$ 个等大的分区/范围，每个 node 被分配 $T$ 个随机 token。$Q$ 的设置通常满足 $Q \gg N$ 且 $Q \gg S \cdot T$，其中 $S$ 是系统中的 node 数量。在此策略中，token 仅用于构建将哈希空间中的值映射到 node 有序列表的函数，而不用于决定分区。一个分区被放置在该分区末尾沿 consistent hashing 环顺时针行走时遇到的前 $N$ 个唯一 node 上。Figure 7 说明了 $N=3$ 时的该策略。在此例中，从包含 key $k_1$ 的分区末尾沿环行走时，依次遇到 node A、B、C。此策略的主要优势在于：(i) 解耦了分区与分区放置，以及 (ii) 使得在运行时更改放置方案成为可能。

![Figure 7: Partitioning and placement of keys in the three strategies](https://doc.pic.zhaiyy.cn/translations/09_Dynamo_SOSP2007/fig7_partitioning_strategies.png)

*Figure 7：三种策略中 key 的分区与放置。A、B 和 C 表示在 consistent hashing 环上（$N=3$）构成 key $k_1$ 的 preference list 的三个唯一 node。阴影区域表示由 node A、B 和 C 构成 preference list 的 key range。深色箭头表示各个 node 的 token 位置。*

**Strategy 3：每个 node $Q/S$ 个 token，等大分区**：与 Strategy 2 类似，该策略将哈希空间划分为 $Q$ 个等大的分区，且分区的放置与分区方案解耦。此外，每个 node 被分配 $Q/S$ 个 token，其中 $S$ 是系统中的 node 数量。当一个 node 离开系统时，它的 token 会被随机分配给其余 node，以保持这些属性。类似地，当一个 node 加入系统时，它以保持这些属性的方式从系统中的 node “窃取” token。

我们在 $S=30$、$N=3$ 的系统上评估了这三种策略的效率。然而，以公平的方式比较这些不同策略是困难的，因为不同策略有不同的配置参数来调优其效率。例如，Strategy 1 的负载分布特性取决于 token 数量（即 $T$），而 Strategy 3 取决于分区数量（即 $Q$）。一种公平的比较方法是：在所有策略使用相同空间量来维护其 membership 信息时，评估其负载分布的偏斜度。例如，在 Strategy 1 中，每个 node 需要维护环上所有 node 的 token 位置；在 Strategy 3 中，每个 node 需要维护分配给每个 node 的分区信息。

在下一个实验中，我们通过改变相关参数（$T$ 和 $Q$）来评估这些策略。我们针对每个 node 需要维护的不同大小的 membership 信息，测量了每种策略的负载均衡效率（load balancing efficiency），其中负载均衡效率定义为：每个 node 服务的平均请求数与最热点 node 服务的最大请求数之比。

![Figure 8: Comparison of the load distribution efficiency](https://doc.pic.zhaiyy.cn/translations/09_Dynamo_SOSP2007/fig8_load_distribution.png)

*Figure 8：在 30 个 node、$N=3$ 且每个 node 维护相同元数据量的系统中，不同策略的负载分布效率对比。系统规模和 replica 数量的取值基于我们大多数服务部署的典型配置。*

结果如 Figure 8 所示。如图所示，Strategy 3 取得了最佳的负载均衡效率，而 Strategy 2 的负载均衡效率最差。在将 Dynamo 实例从 Strategy 1 迁移到 Strategy 3 的过程中，Strategy 2 曾短暂作为过渡方案。与 Strategy 1 相比，Strategy 3 取得了更高的效率，并将每个 node 维护的 membership 信息大小减少了三个数量级。虽然存储本身不是主要问题，但 node 会定期 gossip 该 membership 信息，因此希望尽可能保持此信息紧凑。除此之外，Strategy 3 还因以下原因具有优势且更易于部署：(i) **更快的自举/恢复（Faster bootstrapping/recovery）**：由于分区范围是固定的，它们可以存储在单独的文件中，这意味着只需传输文件即可将整个分区作为整体进行重新定位（避免了定位特定数据项所需的随机访问）。这简化了自举和恢复过程。(ii) **易于归档（Ease of archival）**：定期归档数据集是 Amazon 大多数存储服务的强制性要求。在 Strategy 3 中，归档 Dynamo 存储的整个数据集更为简单，因为分区文件可以单独归档。相比之下，在 Strategy 1 中，token 是随机选择的，归档 Dynamo 中存储的数据需要分别从各个 node 检索 key，通常效率低下且缓慢。Strategy 3 的缺点是：更改 node membership 需要进行协调，以保持分配所需的属性。

### 6.3 分叉版本：何时发生及有多少？（Divergent Versions: When and How Many?）

如前所述，Dynamo 被设计为用 consistency 换取 availability。要理解不同故障对 consistency 的精确影响，需要关于多种因素的详细数据：宕机时长、故障类型、组件可靠性、工作负载等。详细展示这些数字超出了本文的范围。然而，本节讨论一个很好的汇总指标：应用在实时生产环境中看到的分叉版本（divergent versions）数量。

数据项的分叉版本在两种场景下产生。第一种是系统面临故障场景时，例如 node 故障、data center 故障和网络分区。第二种是系统处理对单个数据项的大量并发写入，且多个 node 最终并发地协调这些更新时。从可用性和效率的角度来看，都希望在任何给定时刻将分叉版本的数量保持在尽可能低的水平。如果无法仅根据 vector clock 对版本进行 syntactic reconciliation，它们就必须被传递给业务逻辑进行 semantic reconciliation。semantic reconciliation 会给服务带来额外负载，因此尽量减少其需求是可取的。

在下一个实验中，我们在 24 小时内对返回给购物车服务的版本数量进行了画像（profile）。在此期间，99.94% 的请求恰好看到了 1 个版本；0.00057% 的请求看到了 2 个版本；0.00047% 的请求看到了 3 个版本；0.00009% 的请求看到了 4 个版本。这表明分叉版本的产生是罕见的。

经验表明，分叉版本数量的增加并非由故障引起，而是由于并发写入者数量的增加。并发写入的增加通常由繁忙的机器人（自动客户端程序）触发，很少由人类触发。由于此事的敏感性，这里不作详细讨论。

### 6.4 客户端驱动还是服务器驱动的协调（Client-driven or Server-driven Coordination）

如第 5 节所述，Dynamo 有一个使用状态机处理传入请求的请求协调组件。负载均衡器将客户端请求均匀地分配给环上的 node。任何 Dynamo node 都可以作为读请求的 coordinator。另一方面，写请求将由该 key 当前 preference list 中的某个 node 来协调。这一限制是因为这些首选 node 承担着额外责任：创建一个在因果上涵盖此次写请求所更新版本的新版本戳（version stamp）。请注意，如果 Dynamo 的版本化方案基于物理时间戳，那么任何 node 都可以协调写请求。

请求协调的另一种方法是将状态机移动到客户端 node 上。在这种方案中，客户端应用使用一个库在本地执行请求协调。客户端定期随机挑选一个 Dynamo node，下载其当前的 Dynamo membership 状态视图。利用这些信息，客户端可以确定对于任何给定 key，哪些 node 集合构成其 preference list。读请求可以在客户端 node 上协调，从而避免了请求被负载均衡器分配给随机 Dynamo node 时产生的额外网络跳数（network hop）。写请求则要么转发到 key 的 preference list 中的某个 node，要么（如果 Dynamo 使用基于时间戳的版本化）在本地进行协调。

客户端驱动协调方法的一个重要优势是：不再需要负载均衡器来均匀分配客户端负载。key 到存储 node 的近乎均匀的分配隐式地保证了公平的负载分布。显然，该方案的效率取决于客户端上 membership 信息的新鲜度。目前，客户端每 10 秒轮询一次随机 Dynamo node 以获取 membership 更新。选择基于拉取（pull based）而非基于推送（push based）的方法，是因为前者在客户端数量庞大时具有更好的可扩展性，且只需要服务器维护极少关于客户端的状态。然而，在最坏情况下，客户端可能会在 10 秒内暴露于陈旧的 membership 信息。如果客户端检测到其 membership 表已陈旧（例如某些成员不可达），它会立即刷新其 membership 信息。

Table 2 展示了在 24 小时内使用客户端驱动协调相比服务器端驱动方法在 99.9th percentile 和平均值处观察到的延迟改进。如表所示，客户端驱动协调方法将 99.9th percentile 延迟降低了至少 30 毫秒，并将平均值降低了 3 到 4 毫秒。延迟的改善是因为客户端驱动方法消除了负载均衡器的开销，以及请求被分配给随机 node 时可能产生的额外网络跳数。如表所示，平均延迟往往显著低于 99.9th percentile 延迟。这是因为 Dynamo 的存储引擎缓存和写缓冲区具有很高的命中率。此外，由于负载均衡器和网络会给响应时间带来额外的变异性，99.9th percentile 处的响应时间收益高于平均值。

Table 2: Performance of client-driven and server-driven coordination approaches.

| | 99.9th percentile read latency (ms) | 99.9th percentile write latency (ms) | Average read latency (ms) | Average write latency (ms) |
| :--- | :---: | :---: | :---: | :---: |
| Server-driven | 68.9 | 68.5 | 3.9 | 4.02 |
| Client-driven | 30.4 | 30.4 | 1.55 | 1.9 |

### 6.5 平衡后台任务与前台任务（Balancing background vs. foreground tasks）

除了正常的 `put`/`get` 前台操作外，每个 node 还执行各种类型的后台任务，用于 **replica synchronization** 和数据交接（data handoff，无论是由于 hinting 还是添加/移除 node）。在早期的生产环境中，这些后台任务引发了资源竞争问题，影响了常规 `put` 和 `get` 操作的性能。因此，必须确保后台任务仅在不显著影响常规关键操作的情况下运行。为此，后台任务与一个准入控制（admission control）机制进行了集成。每个后台任务都使用该控制器来预留由所有后台任务共享的资源（例如数据库）的运行时时间片（runtime slices）。系统采用一种基于所监控前台任务性能的反馈机制，来改变可供后台任务使用的时间片数量。

准入控制器持续监控执行 “前台” `put`/`get` 操作期间的资源访问行为。监控的方面包括：磁盘操作的延迟、由于锁竞争和事务超时导致的数据库访问失败，以及请求队列等待时间。这些信息用于检查给定追踪时间窗口内的延迟（或失败）百分位数是否接近期望阈值。例如，后台控制器检查 99th percentile 数据库读延迟（过去 60 秒内）与预设阈值（例如 50ms）的接近程度。控制器使用此类比较来评估前台操作的资源可用性。随后，它决定有多少时间片将可供后台任务使用，从而利用反馈环路限制后台活动的侵入性。请注意，管理后台任务的类似问题已在 [4] 中有过研究。

### 6.6 讨论

本节总结了在 Dynamo 实现与维护过程中获得的一些经验。

过去两年中，许多 Amazon 内部服务使用了 Dynamo，它为其应用提供了极高水平的 availability。具体而言，应用对 99.9995% 的请求收到了成功响应（未超时），且迄今为止没有发生过数据丢失事件。

此外，Dynamo 的主要优势在于它通过 $(N, R, W)$ 这三个参数提供了必要的旋钮，使服务能够根据需求调优其实例。与流行的商业 data store 不同，Dynamo 将数据 consistency 和 reconciliation 逻辑问题暴露给开发者。乍一看，人们可能会预期应用逻辑会变得更复杂。然而，从历史上看，Amazon 的平台就是为高 availability 而构建的，许多应用被设计为能够处理可能出现的不同故障模式和不一致性。因此，将此类应用迁移到 Dynamo 是一项相对简单的任务。对于想要使用 Dynamo 的新应用，需要在开发的初期阶段进行一些分析，以选择最适合业务场景的 conflict resolution 机制。

最后，Dynamo 采用了一种完整的 membership 模型（full membership model），其中每个 node 都知道其 peer 所托管的数据。为此，每个 node 都会主动与系统中的其他 node gossip 完整的路由表。这一模型对于包含数百个 node 的系统运行良好。然而，将这样的设计扩展到运行数万个 node 并非易事，因为维护路由表的开销随系统规模而增加。这一限制或许可以通过向 Dynamo 引入层次化扩展来克服。另外请注意，这一问题正在 $O(1)$ DHT 系统（例如 [14]）中得到积极研究。

## 7. 结论（Conclusions）

本文描述了 Dynamo，一个高可用且可扩展的 data store，用于存储 Amazon.com 电子商务平台多个核心服务的状态。Dynamo 提供了期望水平的 availability 和性能，并成功应对了服务器故障、data center 故障和网络分区。Dynamo 具有增量可扩展性，允许服务所有者根据当前的请求负载进行扩容和缩容。Dynamo 允许服务所有者通过调整参数 $N$、$R$ 和 $W$ 来定制其存储系统，以满足其期望的性能、durability 和 consistency SLA。

过去一年中 Dynamo 的生产使用表明：去中心化的技术可以结合起来提供一个单一的高可用系统。它在最富挑战性的应用环境之一中取得的成功表明，**eventually-consistent** 存储系统可以成为高可用应用的构建块（building block）。

## ACKNOWLEDGEMENTS

The authors would like to thank Pat Helland for his contribution to the initial design of Dynamo. We would also like to thank Marvin Theimer and Robert van Renesse for their comments. Finally, we would like to thank our shepherd, Jeff Mogul, for his detailed comments and inputs while preparing the camera ready version that vastly improved the quality of the paper.

## REFERENCES

[1] Adya, A., Bolosky, W. J., Castro, M., Cermak, G., Chaiken, R., Douceur, J. R., Howell, J., Lorch, J. R., Theimer, M., and Wattenhofer, R. P. 2002. Farsite: federated, available, and reliable storage for an incompletely trusted environment. SIGOPS Oper. Syst. Rev. 36, SI (Dec. 2002), 1-14.

[2] Bernstein, P.A., and Goodman, N. An algorithm for concurrency control and recovery in replicated distributed databases. ACM Trans. on Database Systems, 9(4):596-615, December 1984

[3] Chang, F., Dean, J., Ghemawat, S., Hsieh, W. C., Wallach, D. A., Burrows, M., Chandra, T., Fikes, A., and Gruber, R. E. 2006. Bigtable: a distributed storage system for structured data. In Proceedings of the 7th Conference on USENIX Symposium on Operating Systems Design and Implementation - Volume 7 (Seattle, WA, November 06 - 08, 2006). USENIX Association, Berkeley, CA, 15-15.

[4] Douceur, J. R. and Bolosky, W. J. 2000. Process-based regulation of low-importance processes. SIGOPS Oper. Syst. Rev. 34, 2 (Apr. 2000), 26-27.

[5] Fox, A., Gribble, S. D., Chawathe, Y., Brewer, E. A., and Gauthier, P. 1997. Cluster-based scalable network services. In Proceedings of the Sixteenth ACM Symposium on Operating Systems Principles (Saint Malo, France, October 05 - 08, 1997). W. M. Waite, Ed. SOSP '97. ACM Press, New York, NY, 78-91.

[6] Ghemawat, S., Gobioff, H., and Leung, S. 2003. The Google file system. In Proceedings of the Nineteenth ACM Symposium on Operating Systems Principles (Bolton Landing, NY, USA, October 19 - 22, 2003). SOSP '03. ACM Press, New York, NY, 29-43.

[7] Gray, J., Helland, P., O'Neil, P., and Shasha, D. 1996. The dangers of replication and a solution. In Proceedings of the 1996 ACM SIGMOD international Conference on Management of Data (Montreal, Quebec, Canada, June 04 - 06, 1996). J. Widom, Ed. SIGMOD '96. ACM Press, New York, NY, 173-182.

[8] Gupta, I., Chandra, T. D., and Goldszmidt, G. S. 2001. On scalable and efficient distributed failure detectors. In Proceedings of the Twentieth Annual ACM Symposium on Principles of Distributed Computing (Newport, Rhode Island, United States). PODC '01. ACM Press, New York, NY, 170-179.

[9] Kubiatowicz, J., Bindel, D., Chen, Y., Czerwinski, S., Eaton, P., Geels, D., Gummadi, R., Rhea, S., Weatherspoon, H., Wells, C., and Zhao, B. 2000. OceanStore: an architecture for global-scale persistent storage. SIGARCH Comput. Archit. News 28, 5 (Dec. 2000), 190-201.

[10] Karger, D., Lehman, E., Leighton, T., Panigrahy, R., Levine, M., and Lewin, D. 1997. Consistent hashing and random trees: distributed caching protocols for relieving hot spots on the World Wide Web. In Proceedings of the Twenty-Ninth Annual ACM Symposium on theory of Computing (El Paso, Texas, United States, May 04 - 06, 1997). STOC '97. ACM Press, New York, NY, 654-663.

[11] Lindsay, B.G., et. al., “Notes on Distributed Databases”, Research Report RJ2571(33471), IBM Research, July 1979

[12] Lamport, L. Time, clocks, and the ordering of events in a distributed system. ACM Communications, 21(7), pp. 558-565, 1978.

[13] Merkle, R. A digital signature based on a conventional encryption function. Proceedings of CRYPTO, pages 369–378. Springer-Verlag, 1988.

[14] Ramasubramanian, V., and Sirer, E. G. Beehive: O(1)lookup performance for power-law query distributions in peer-to-peer overlays. In Proceedings of the 1st Conference on Symposium on Networked Systems Design and Implementation, San Francisco, CA, March 29 - 31, 2004.

[15] Reiher, P., Heidemann, J., Ratner, D., Skinner, G., and Popek, G. 1994. Resolving file conflicts in the Ficus file system. In Proceedings of the USENIX Summer 1994 Technical Conference on USENIX Summer 1994 Technical Conference - Volume 1 (Boston, Massachusetts, June 06 - 10, 1994). USENIX Association, Berkeley, CA, 12-12..

[16] Rowstron, A., and Druschel, P. Pastry: Scalable, decentralized object location and routing for large-scale peer-to-peer systems. Proceedings of Middleware, pages 329-350, November, 2001.

[17] Rowstron, A., and Druschel, P. Storage management and caching in PAST, a large-scale, persistent peer-to-peer storage utility. Proceedings of Symposium on Operating Systems Principles, October 2001.

[18] Saito, Y., Frølund, S., Veitch, A., Merchant, A., and Spence, S. 2004. FAB: building distributed enterprise disk arrays from commodity components. SIGOPS Oper. Syst. Rev. 38, 5 (Dec. 2004), 48-58.

[19] Satyanarayanan, M., Kistler, J.J., Siegel, E.H. Coda: A Resilient Distributed File System. IEEE Workshop on Workstation Operating Systems, Nov. 1987.

[20] Stoica, I., Morris, R., Karger, D., Kaashoek, M. F., and Balakrishnan, H. 2001. Chord: A scalable peer-to-peer lookup service for internet applications. In Proceedings of the 2001 Conference on Applications, Technologies, Architectures, and Protocols For Computer Communications (San Diego, California, United States). SIGCOMM '01. ACM Press, New York, NY, 149-160.

[21] Terry, D. B., Theimer, M. M., Petersen, K., Demers, A. J., Spreitzer, M. J., and Hauser, C. H. 1995. Managing update conflicts in Bayou, a weakly connected replicated storage system. In Proceedings of the Fifteenth ACM Symposium on Operating Systems Principles (Copper Mountain, Colorado, United States, December 03 - 06, 1995). M. B. Jones, Ed. SOSP '95. ACM Press, New York, NY, 172-182.

[22] Thomas, R. H. A majority consensus approach to concurrency control for multiple copy databases. ACM Transactions on Database Systems 4 (2): 180-209, 1979.

[23] Weatherspoon, H., Eaton, P., Chun, B., and Kubiatowicz, J. 2007. Antiquity: exploiting a secure log for wide-area distributed storage. SIGOPS Oper. Syst. Rev. 41, 3 (Jun. 2007), 371-384.

[24] Welsh, M., Culler, D., and Brewer, E. 2001. SEDA: an architecture for well-conditioned, scalable internet services. In Proceedings of the Eighteenth ACM Symposium on Operating Systems Principles (Banff, Alberta, Canada, October 21 - 24, 2001). SOSP '01. ACM Press, New York, NY, 230-243.
