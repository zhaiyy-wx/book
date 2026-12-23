# Dapper, a Large-Scale Distributed Systems Tracing Infrastructure

> Google Technical Report dapper-2010-1, April 2010

**作者**：Benjamin H. Sigelman, Luiz André Barroso, Mike Burrows, Pat Stephenson, Manoj Plakal, Donald Beaver, Saul Jaspan, Chandan Shanbhag

## 摘要

现代互联网服务通常被实现为复杂的大规模分布式系统。这些应用由多个软件模块构建而成，这些模块可能由不同团队开发，可能使用不同的编程语言编写，并可能横跨多个物理机房的数千台机器。在这样的环境中，有助于理解系统行为和推理性能问题的工具极具价值。

本文介绍了 Google 生产环境中的分布式系统追踪基础设施 Dapper 的设计，并阐述了我们如何实现低开销（low overhead）、应用层透明（application-level transparency）以及超大规模系统上的普遍部署（ubiquitous deployment）这三项设计目标。Dapper 在概念上与其他追踪系统——尤其是 Magpie [3] 和 X-Trace [12]——有相似之处，但我们做出了一些在我们环境中至关重要的设计抉择，例如使用采样（sampling），以及将插桩（instrumentation）限制在相当少量的通用库中。

本文的主要目标是报告我们两年多来构建、部署和使用该系统的经验，因为衡量 Dapper 成功与否的首要标准是它对开发团队和运维团队的实用价值。Dapper 最初只是一个独立的追踪工具，后来演变为一个监控平台，催生了许多不同的工具，其中一些甚至超出了设计者最初的预料。我们介绍了一些基于 Dapper 构建的分析工具，分享了它在 Google 内部的使用统计数据，展示了一些典型的使用案例，并讨论了迄今为止获得的经验教训。

## 1. 引言

我们构建 Dapper 是为了向 Google 的开发者提供关于复杂分布式系统行为的更多信息。这类系统之所以尤为值得关注，是因为大量小型服务器组成的集群是互联网服务负载中极具成本效益的平台 [4]。在这样的语境下，理解系统行为需要观察跨多个不同程序和机器的相关活动。

一个网页搜索的例子可以说明此类系统需要应对的一些挑战。前端服务（front-end service）可能会将一条网页查询分发给数百台查询服务器（query servers），每台服务器在各自负责的索引分片中检索。该查询还可能被发送到许多其他子系统，用于处理广告、拼写检查，或查找图片、视频、新闻等专门结果。所有这些服务的结果会被有选择地合并到结果页面中；我们称这种模型为 “universal search” [6]。总计下来，处理一次 universal search 查询可能需要数千台机器和许多不同的服务。此外，网页搜索用户对延迟非常敏感，而任何子系统的性能不佳都可能导致延迟升高。仅查看整体延迟的工程师可能知道出了问题，但未必能猜出是哪个服务出了故障，也不知道它为何表现不佳。首先，工程师可能并不清楚当前究竟用到了哪些服务；每周都可能新增或修改服务与组件，既为了添加用户可见的新特性，也为了改进性能或安全性等其他方面。其次，工程师不可能是每个服务内部实现细节的专家；每个服务都由不同的团队构建和维护。第三，服务和机器可能被多个不同客户端同时共享，因此某种性能异常可能源于另一个应用的行为。例如，前端可能处理多种不同类型的请求，而像 Bigtable [8] 这样的存储系统在多个应用之间共享时往往效率最高。

上述场景为 Dapper 带来了两项根本需求：普遍部署（ubiquitous deployment）和持续监控（continuous monitoring）。普遍性之所以重要，是因为哪怕系统中只有一小部分未被监控，tracing infrastructure 的实用性也可能受到严重损害。此外，监控必须始终处于开启状态，因为异常或值得注意的系统行为往往难以甚至无法复现。由这两项需求衍生出了三个具体的设计目标：

- **低开销（Low overhead）**：追踪系统对运行中服务的性能影响必须微乎其微。在一些高度优化的服务中，即使很小的监控开销也容易被察觉，并可能迫使部署团队关闭追踪系统。
- **应用层透明（Application-level transparency）**：程序员不应该需要感知追踪系统的存在。如果一个追踪基础设施依赖应用层开发者的主动配合才能工作，它就会变得极其脆弱，而且往往会因为插桩 bug 或遗漏而失效，从而违背普遍性需求。在我们这样快节奏的开发环境中，这一点尤为重要。
- **可扩展性（Scalability）**：它需要能够应对至少未来几年内 Google 服务和集群的规模。

此外还有一项设计目标：追踪数据在生成后应能很快用于分析，理想情况下在一分钟内可用。虽然基于数小时前数据的 trace 分析系统依然很有价值，但获取新鲜信息能够让我们更快地对生产异常做出响应。

真正的应用层透明或许是最具挑战性的设计目标，我们通过将 Dapper 的核心追踪插桩限制在一小组普遍使用的 threading、control flow 和 RPC 库代码中实现了它。借助 adaptive sampling（详见第 4.4 节），我们使系统具备了可扩展性并降低了性能开销。最终的系统还包括收集 trace 的代码、可视化 trace 的工具，以及用于分析大规模 trace 集合的库和 API（Application Programming Interfaces）。尽管有时候仅凭 Dapper 就足以让开发者定位性能异常的根源，但它并不打算取代所有其他工具。我们发现，Dapper 的系统级数据往往能将性能调查聚焦到局部，从而让其他工具可以在局部发挥作用。

### 1.1 贡献总结

许多出色的前人文章已经探索了分布式系统追踪工具的设计空间，其中与 Dapper 最为相关的是 Pinpoint [9]、Magpie [3] 和 X-Trace [12]。这些系统在研究文献中通常是在开发的非常早期阶段被描述的，彼时尚无机会对重要的设计抉择进行清晰评估。由于 Dapper 已经在生产环境中大规模运行了多年，我们认为本文最适合聚焦于：Dapper 的部署教会了我们什么、我们的设计决策在实际中表现如何，以及它在哪些方面最为有用。在回顾性评估中，我们发现有几个意料之外的成果，其中之一就是 Dapper 作为性能分析工具开发平台的价值，并不亚于它本身作为监控工具的价值。

尽管 Dapper 在高层理念上与 Pinpoint、Magpie 等系统有很多共同之处，但我们的实现在这一领域包含若干新的贡献。例如，我们发现 sampling 对于实现低开销是必需的，尤其是在对延迟极其敏感的高度优化的 Web 服务中。或许更令人惊讶的是，我们发现仅对数千次请求中的一次进行采样，就足以满足追踪数据的许多常见用途。

我们系统的另一个重要特征是我们所实现的应用层透明程度。我们的插桩被限制在软件栈足够低的层次，以至于像 Google web search 这样大规模的分布式系统无需额外 annotations 就能被追踪。尽管我们的部署环境具有一定程度的同构性（homogeneity），使这一目标更容易达成，但我们的实践结果展示了实现这种透明程度的一些充分条件。

![Figure 1: The path taken through a simple serving system](https://doc.pic.zhaiyy.cn/translations/10_Dapper_Google2010/fig1_serving_system.png)

*图 1：用户请求 X 经过一个简单 serving system 的路径。标有字母的节点代表分布式系统中的进程。*

## 2. Dapper 中的分布式追踪（Distributed Tracing in Dapper）

分布式服务的追踪基础设施需要记录系统中代表某个发起者（initiator）所完成的全部工作的信息。例如，图 1 展示了一个包含 5 台服务器的服务：一个前端（A）、两个中间层（B 和 C）以及两个后端（D 和 E）。当一个用户请求（即此例中的发起者）到达前端时，前端向服务器 B 和 C 发送两个 RPC。B 可以立即响应，但 C 需要后端 D 和 E 完成工作后才能回复 A，然后 A 再响应原始请求。对于这个请求，一条简单却有用的分布式 trace 将是每台服务器上每次发送和接收消息的消息标识符以及带时间戳事件的集合。

为了聚合这些信息，使所有记录条目都能与某个发起者（例如图 1 中的 RequestX）关联起来，业界提出了两类方案：black-box monitoring 和 annotation-based monitoring。black-box 方案 [1, 15, 2] 假设除了上述消息记录之外没有任何额外信息，并使用统计回归技术来推断这种关联关系。annotation-based 方案 [3, 12, 9, 16] 则依赖应用或中间件显式地为每条记录打上一个全局标识符，将这些消息记录链接回原始请求。虽然 black-box 方案比 annotation-based 方法更具可移植性，但由于依赖统计推断，它们需要更多数据才能获得足够的精度。annotation-based 方法的主要缺点显然是需要给程序插桩。在我们的环境中，由于所有应用都使用相同的 threading 模型、control flow 和 RPC 系统，我们发现可以把插桩限制在一小组通用库中，从而实现一个对应用开发者实际上透明的监控系统。

我们通常将一条 Dapper trace 视为一棵嵌套的 RPC 树。然而，我们的核心数据模型并不局限于我们特定的 RPC 框架；我们还追踪 Gmail 中的 SMTP 会话、来自外部世界的 HTTP 请求，以及发往 SQL 服务器的出站查询等活动。形式化地说，我们使用 tree、span 和 annotation 来为 Dapper trace 建模。

### 2.1 Trace Tree 和 Span

在一棵 Dapper trace tree 中，树节点是被称为 **span** 的基本工作单元。边表示一个 span 与其 parent span 之间的因果关系。不过，即使抛开其在更大 trace tree 中的位置，一个 span 本身也是一个带时间戳记录的简单日志，它编码了 span 的开始与结束时间、任意 RPC 计时数据，以及零个或多个特定于应用的 annotations（详见第 2.3 节）。

![Figure 2: The causal and temporal relationships between five spans](https://doc.pic.zhaiyy.cn/translations/10_Dapper_Google2010/fig2_causal_temporal.png)

*图 2：Dapper trace tree 中五个 span 之间的因果关系与时间关系。*

图 2 展示了 span 如何构成更大 trace 的结构。Dapper 为每个 span 记录一个人类可读的 span name，以及一个 span id 和 parent id，以便重建单条分布式 trace 中各个 span 之间的因果关系。创建时没有 parent id 的 span 被称为 **root span**。与某条特定 trace 相关联的所有 span 还共享一个公共的 **trace id**（图中未显示）。所有这些 id 都是概率上唯一的 64 位整数。在典型的 Dapper trace 中，我们预计每个 RPC 对应一个 span，每增加一层基础设施，trace tree 的深度就增加一层。

![Figure 3: A detailed view of a single span from Figure 2](https://doc.pic.zhaiyy.cn/translations/10_Dapper_Google2010/fig3_single_span.png)

*图 3：图 2 中单个 span 的详细视图。*

图 3 提供了典型 Dapper trace span 中所记录事件的更详细视图。这个特定的 span 描述了图 2 中两个 “Helper.Call” RPC 里较长的那一个。span 的开始和结束时间以及任何 RPC 计时信息均由 Dapper 的 RPC 库插桩记录。如果应用所有者选择用自己的 annotations（例如图中的 “foo” annotation）来丰富 trace，这些 annotations 也会与其余 span 数据一起被记录。

需要指出的是，一个 span 可以包含来自多台主机的信息；事实上，每个 RPC span 都包含来自 client 和 server 两个进程的 annotations，这使得跨两台主机的 span 成为最常见的类型。由于 client 和 server 上的时间戳来自不同的宿主机，我们必须留意 clock skew（时钟偏移）。在我们的分析工具中，我们利用了这样一个事实：RPC client 总是在 server 收到请求之前发送请求，对于 server 响应则反之。通过这种方式，我们可以为 RPC server 端的 span 时间戳确定下界和上界。

### 2.2 插桩点（Instrumentation Points）

Dapper 几乎完全依赖对少数通用库的插桩，从而能在应用开发者近乎零干预的情况下跟踪分布式控制路径：

- 当一个线程处理一条被追踪的控制路径时，Dapper 会将一个 **trace context** 附加到 thread-local storage 中。trace context 是一个小巧且易于复制的容器，用于存放诸如 trace id 和 span id 之类的 span 属性。
- 当计算被推迟或异步执行时，大多数 Google 开发者会使用一个通用的 control flow 库来构建 callback，并将其调度到线程池或其他 executor 中。Dapper 确保所有此类 callback 都存储其创建者的 trace context，并且当 callback 被调用时，这个 trace context 会被关联到相应的线程上。这样一来，用于 trace 重建的 Dapper id 就能够透明地跟踪异步控制路径。
- Google 几乎所有的进程间通信都构建在同一个 RPC 框架之上，该框架同时提供 C++ 和 Java 绑定。我们已经对该框架进行了插桩，以在所有 RPC 周围定义 span。对于被追踪的 RPC，span id 和 trace id 会从 client 传递到 server。对于像 Google 这样广泛使用 RPC 的系统来说，这是一个至关重要的插桩点。随着非 RPC 通信框架的演进并形成用户群，我们也计划对它们进行插桩。

Dapper trace 数据是与语言无关的，生产环境中的许多 trace 都组合了来自 C++ 和 Java 编写进程的数据。在第 3.2 节中，我们将讨论在实践中实现的应用层透明程度。

### 2.3 Annotations

上述插桩点足以推导出复杂分布式系统的详细 trace，使未做任何修改的 Google 应用也能直接获得核心 Dapper 功能。不过，Dapper 也允许应用开发者用额外信息来丰富 Dapper trace，这些信息可能有助于监控更高层的系统行为或辅助调试问题。我们允许用户通过一个简单的 API 定义带时间戳的 annotations，其核心用法如图 4 所示。这些 annotations 可以包含任意内容。为了防止 Dapper 用户意外地过度记录日志，单个 trace span 的 annotation 总量设有可配置的上限。无论应用行为如何，应用层 annotations 都无法覆盖或挤掉结构化的 span 或 RPC 信息。

```cpp
// C++:
const string& request = ...;
if (HitCache())
  TRACEPRINTF("cache hit for %s", request.c_str());
else
  TRACEPRINTF("cache miss for %s", request.c_str());
```

```java
// Java:
Tracer t = Tracer.getCurrentTracer();
String request = ...;
if (hitCache())
  t.record("cache hit for " + request);
else
  t.record("cache miss for " + request);
```

*图 4：C++ 和 Java 中 Dapper annotation API 的常见使用模式。*

除了简单的文本 annotations 外，Dapper 还支持一个 key-value annotations 映射表，为开发者提供更强的追踪能力，例如维护计数器、记录二进制消息，以及在进程内随被追踪请求传递任意用户定义的数据。这些 key-value annotations 可用于在分布式 trace 的上下文中定义特定于应用的等价类（equivalence classes）。

### 2.4 Sampling

低开销是 Dapper 的关键设计目标，因为如果一个尚未证明自身价值的新工具会对性能产生任何显著影响，服务运维人员自然会不愿部署它。此外，我们希望允许开发者放心使用 annotation API，而不必担心额外开销。我们也确实发现，某些类型的 Web 服务对插桩开销非常敏感。因此，除了尽可能降低 Dapper 采集的基本插桩开销外，我们还通过仅记录所有 trace 的一部分来进一步控制开销。第 4.4 节将更详细地讨论这一 trace sampling 方案。

### 2.5 Trace 收集（Trace Collection）

Dapper 的 trace 日志记录与收集流水线是一个三阶段过程（见图 5）。首先，span 数据被写入（1）本地日志文件。然后，Dapper daemons 和收集基础设施从所有生产主机拉取（2）这些数据，最后将其写入（3）若干区域性 Dapper Bigtable [8] 仓库中的某一个 cell。每条 trace 存储为 Bigtable 中的单行，每一列对应一个 span。Bigtable 对稀疏表布局的支持在这里非常有用，因为每条 trace 可以包含任意数量的 span。trace 数据收集的中位延迟——即数据从插桩的应用二进制文件传播到中心仓库所需的时间——小于 15 秒。第 98 百分位延迟随时间呈双峰分布：大约 75% 的时间内，第 98 百分位收集延迟小于两分钟；但在其余大约 25% 的时间内，它可能会增长到数小时。

![Figure 5: An overview of the Dapper collection pipeline](https://doc.pic.zhaiyy.cn/translations/10_Dapper_Google2010/fig5_collection_pipeline.png)

*图 5：Dapper 收集流水线概览。*

Dapper 还提供了一个 API，用于简化对仓库中 trace 数据的访问。Google 的开发者使用这个 API 来构建通用和特定于应用的分析工具。第 5.1 节包含了关于它迄今为止使用情况的更多信息。

#### 2.5.1 Out-of-Band Trace Collection

如前所述，Dapper 是在请求树之外进行 **out-of-band** 的 trace 日志记录和收集的。这样做有两个彼此独立的原因。首先，in-band collection 方案（即在 RPC 响应头中回传 trace 数据）可能会影响应用的网络动态。在 Google 的许多大型系统中，出现包含数千个 span 的 trace 并不罕见。然而，即使是在如此庞大的分布式 trace 根节点附近，RPC 响应本身也可能相对较小，通常不到 10 KB。在这种情况下，in-band Dapper trace 数据会淹没应用数据，并使后续分析结果产生偏差。其次，in-band collection 方案假设所有 RPC 都是完美嵌套的。我们发现，许多中间件系统会在自己的所有后端都返回最终结果之前，就先向调用方返回结果。in-band collection 系统无法处理这种非嵌套的分布式执行模式。

### 2.6 安全与隐私考量

记录一定数量的 RPC payload 信息可以丰富 Dapper trace，因为分析工具可能能够从中发现解释性能异常的模式。然而，在许多情况下，payload 数据可能包含不应向未经授权的内部用户（包括进行性能调试的工程师）披露的信息。由于安全与隐私关切是不可妥协的，Dapper 只存储 RPC 方法名，目前不记录任何 payload 数据。相反，应用层 annotations 提供了一种方便的 opt-in 机制：应用开发者可以选择将其认为有助于后续分析的任何数据与 span 关联起来。

Dapper 还带来了一些设计者未曾预料到的安全收益。例如，通过追踪公开的安全协议参数，Dapper 被用来监控应用是否通过适当级别的认证或加密来满足安全策略。Dapper 还可以提供信息以确保基于策略的系统隔离按预期得到执行，例如确保携带敏感数据的应用没有与未经授权的系统组件进行交互。这类度量比源代码审计提供了更有力的保障。

## 3. Dapper 部署现状

Dapper 作为我们的生产追踪系统已经运行了两年多。本节报告该系统的现状，重点关注它在多大程度上达成了普遍部署和应用层透明的目标。

### 3.1 Dapper 运行时库

Dapper 代码库中或许最关键的部分，就是对基础 RPC、threading 和 control flow 库的插桩，这其中包括 span 创建、sampling 以及写入本地磁盘。除了轻量之外，这段代码还需要稳定且健壮，因为它被链接到了海量应用中，使得维护和修复 bug 变得困难。核心插桩代码在 C++ 中不到 1000 行，在 Java 中不到 800 行。key-value annotations 的实现另外增加了 500 行代码。

### 3.2 生产覆盖率

Dapper 的渗透率可以从两个维度进行评估：能够生成 Dapper trace 的生产进程比例（即链接了经 Dapper 插桩的运行时库的进程），以及运行 Dapper trace 收集 daemon 的生产机器比例。Dapper daemon 是我们基础机器镜像的一部分，因此几乎存在于 Google 的每一台服务器上。由于不生成任何 trace 信息的进程对 Dapper 来说是不可见的，所以很难确定支持 Dapper 的进程的精确比例。不过，考虑到经 Dapper 插桩的库无处不在，我们估计几乎每一个 Google 生产进程都支持追踪。

也有一些情况下 Dapper 无法正确跟踪控制路径。这些情况通常源于使用了非标准的 control flow 原语，或者 Dapper 错误地将因果关系归因于不相关的事件。作为变通方案，Dapper 提供了一个简单的库来帮助开发者手动控制 trace 传播。目前有 40 个 C++ 应用和 33 个 Java 应用需要某种程度的手动 trace 传播，这在总数以千计的应用中只占很小的比例。此外还有极少数程序使用了未插桩的通信库（例如原始 TCP socket 或 SOAP RPC），因此不支持 Dapper 追踪。如果认为有必要，也可以为这些应用添加 Dapper 支持。

作为一种生产安全措施，Dapper 追踪是可以关闭的。事实上，在早期阶段它默认是关闭的，直到我们对它的稳定性和低开销建立了信心。Dapper 团队会不定期进行审计，查找服务所有者关闭追踪的配置变更。这类变更很罕见，通常源于对监控开销的担忧。迄今为止，经过进一步调查并对实际开销进行测量后，所有这些变更都已被回滚，因为实际开销微不足道。

### 3.3 Trace Annotations 的使用

程序员倾向于将特定于应用的 annotations 用作一种分布式调试日志文件，或者用于根据某个特定于应用的特征对 trace 进行分类。例如，所有 Bigtable 请求都会被标上正在访问的表名。目前，70% 的 Dapper span 和 90% 的 Dapper trace 至少包含一个应用指定的 annotation。

已有 41 个 Java 应用和 68 个 C++ 应用添加了自定义应用 annotations，以便更好地理解其服务中的 span 内部活动。值得注意的是，迄今为止，采用 annotation API 的 Java 开发者平均在每个 span 上添加的 annotations 数量多于 C++ 开发者。这可能是因为我们的 Java 工作负载往往更接近终端用户；这类应用通常处理更多样化的请求，因此具有相对更复杂的控制路径。

## 4. 管理追踪开销（Managing Tracing Overhead）

追踪系统的成本体现为被监控系统因 trace 生成和收集开销而出现的性能下降，以及存储和分析 trace 数据所需的资源量。虽然有人可能会认为，一个有价值的追踪基础设施值得付出一定的性能代价，但我们相信，如果能够证明基线开销微不足道，初期的推广采纳就会顺利得多。本节介绍 Dapper 主要插桩操作的开销、trace 收集的开销，以及 Dapper 对生产工作负载的影响。我们还将描述 Dapper 的 adaptive trace sampling 机制如何帮助我们在低开销需求和获取代表性 trace 的愿望之间取得平衡。

### 4.1 Trace 生成开销

Trace 生成开销是 Dapper 性能足迹中最关键的部分，因为在紧急情况下收集和分析可以更容易地被关闭。在 Dapper 运行时库中，trace 生成开销的主要来源是创建和销毁 span 与 annotations，以及将它们写入本地磁盘以供后续收集。root span 的创建和销毁平均耗时 204 纳秒，而非 root span 的相同操作耗时 176 纳秒。两者的差异在于为 root span 分配全局唯一 trace id 的额外成本。

如果某个 span 未被采样进行追踪，额外 span annotations 的成本几乎可以忽略不计——只需要在 Dapper 运行时中执行一次 thread-local 查找，平均约 9 纳秒。如果它被采样了，那么像图 4 那样用字符串字面量标注 trace 的平均成本为 40 纳秒。这些测量是在一台 2.2GHz x86 服务器上进行的。

写入本地磁盘是 Dapper 运行时库中最昂贵的操作，但它的可见开销被大大降低了，因为每次磁盘写入都会合并多个日志文件写操作，并且相对于被追踪应用是异步执行的。尽管如此，日志写入活动仍可能对高吞吐应用的性能产生可察觉的影响，尤其是在追踪所有请求的情况下。我们将在第 4.3 节中对一个 Web search 工作负载里的此类开销进行量化。

| Process Count (per host) | Data Rate (per process) | Daemon CPU Usage (single CPU core) |
| ---: | ---: | ---: |
| 25 | 10K/sec | 0.125% |
| 10 | 200K/sec | 0.267% |
| 50 | 2K/sec | 0.130% |

*表 1：负载测试期间 Dapper daemon 的 CPU 资源使用情况。*

| Sampling frequency | Avg. Latency (% change) | Avg. Throughput (% change) |
| ---: | ---: | ---: |
| 1/1 | 16.3% | −1.48% |
| 1/2 | 9.40% | −0.73% |
| 1/4 | 6.38% | −0.30% |
| 1/8 | 4.12% | −0.23% |
| 1/16 | 2.12% | −0.08% |
| 1/1024 | −0.20% | −0.06% |

*表 2：不同的（非自适应）Dapper sampling frequency 对 Web search 集群延迟和吞吐量的影响。延迟和吞吐量测量的实验误差分别为 2.5% 和 0.15%。*

### 4.2 Trace 收集开销

读出本地 trace 数据也可能干扰被监控的前台工作负载。表 1 展示了基于一个不切实际的高负载测试基准测得的 Dapper daemon 进程的最坏情况 CPU 使用率。在收集过程中，daemon 消耗的 CPU 从未超过生产机器单个核心的 0.3%，内存占用也非常小（在堆碎片的噪声范围内）。为了防止高负载宿主机上出现 CPU 争用，我们还将 Dapper daemon 限制在内核调度器中可能的最低优先级。

Dapper 消耗的网络资源也很少，我们仓库中的每个 span 平均仅占 426 字节。作为被监控应用网络活动的一部分，Dapper trace 数据收集占 Google 生产环境网络流量的比例不到 0.01%。

### 4.3 对生产工作负载的影响

每次请求会动用大量机器的高吞吐在线服务，是最难以高效追踪的服务之一；它们往往产生最大体量的追踪数据，同时对性能干扰也最为敏感。在表 2 中，我们以我们的 web search 集群为例，测量了不同 trace 采样比例下 Dapper 对平均延迟和吞吐量的性能影响。

我们可以看到，尽管对吞吐量的影响并不十分显著，但为了避免明显的延迟恶化，trace sampling 确实是必要的。然而，当采样频率低于 1/16 时，延迟和吞吐量的损失都在实验误差范围之内。在实践中，我们发现对于高流量服务，即使使用低至 1/1024 的采样率，仍然能获得充足的 trace 数据。保持 Dapper 基线开销极低非常重要，因为这为应用预留了余量，使它们可以毫无顾虑地充分利用 annotation API 而不必担心性能惩罚。使用较低的采样频率还有一个额外的好处：它允许数据在被垃圾回收之前在宿主机的本地磁盘上保留更长时间，从而为收集基础设施提供了更大的灵活性。

### 4.4 自适应采样（Adaptive Sampling）

归属于任何给定进程的 Dapper 开销，都与该进程单位时间内采样的 trace 数量成正比。Dapper 的第一个生产版本对 Google 的所有进程使用统一的采样概率，平均每 1024 个候选请求采样一条 trace。这个简单方案对我们的高吞吐在线服务很有效，因为绝大多数受关注的事件仍然极有可能足够频繁地出现而被捕获。

然而，较低流量的工作负载在如此低的采样率下可能会错过重要事件，同时它们其实能够容忍更高的采样率并维持可接受的性能开销。对于此类系统，解决办法是覆盖默认采样率，而这正是我们在 Dapper 中一直试图避免的那种手动干预。

我们正在部署一种 **adaptive sampling** 方案，它的参数不再是统一的采样概率，而是单位时间内期望采样的 trace 速率。这样一来，低流量工作负载会自动提高其采样率，而极高流量工作负载则会降低采样率，从而使开销始终处于可控范围内。实际使用的采样概率会随 trace 一同记录下来；这有助于基于 Dapper 数据构建的分析工具准确核算 trace 频率。

### 4.5 应对激进的采样

新的 Dapper 用户经常会怀疑，较低的采样概率——对于高流量服务往往低至 0.01%——是否会妨碍他们的分析。我们在 Google 的经验使我们相信，对于高吞吐服务而言，激进的采样不会阻碍大多数重要分析。如果一个值得注意的执行模式在这类系统中出现一次，它就会出现数千次。而流量较低的服务——比如每秒只有几十次而非数万次请求——则完全负担得起追踪每一次请求；这正是推动我们转向 adaptive sampling 速率的原因。

### 4.6 收集过程中的额外采样

上述采样机制旨在将集成了 Dapper 运行时库的应用中的可感知开销降至最低。不过，Dapper 团队还需要控制写入中心仓库的数据总量，因此我们为此引入了第二轮采样。

我们的生产集群目前每天生成超过 1 TB 的已采样 trace 数据。Dapper 用户希望 trace 数据在最初从生产进程记录后至少能保留两周。因此，必须将提高 trace 数据密度带来的收益，与 Dapper 仓库所需的机器和磁盘存储成本进行权衡。对高比例请求进行采样，也会让 Dapper collector 逼近 Dapper Bigtable 仓库的写入吞吐量极限，令人不安。

为了在硬件资源需求和累计 Bigtable 写入吞吐量两方面保持灵活性，我们在收集系统本身中增加了对额外采样的支持。我们利用了这样一个事实：一条 trace 的所有 span——尽管它们可能分散在数千台不同的宿主机上——都共享同一个 trace id。对于收集系统看到的每个 span，我们将其关联的 trace id 哈希为一个标量 $z$，其中 $0 \le z \le 1$。如果 $z$ 小于我们的收集采样系数，我们就保留该 span 并将其写入 Bigtable；否则就丢弃它。由于采样决策依赖于 trace id，我们要么采样要么丢弃整条 trace，而不是 trace 中的单个 span。我们发现，这个额外的配置参数使收集流水线的管理变得简单得多，因为我们只需修改配置文件中的一个参数，就能轻松调整全局写入速率。

如果整个追踪与收集系统只有一个采样参数当然会更简单，但在所有已部署的二进制文件中快速调整运行时采样配置并不可行。因此，我们选择了一个运行时采样率，使其产生的数据量略高于我们能写入仓库的容量，然后通过收集系统中的二次采样系数来节流该写入速率。由于只需修改一次二次采样配置就能立即扩大或缩小全局覆盖率和写入速率，Dapper 流水线的维护变得更加容易。

## 5. 通用 Dapper 工具（General-Purpose Dapper Tools）

几年前 Dapper 还是原型时，只有在 Dapper 开发者的耐心协助下才能使用它。从那以后，我们迭代构建了收集基础设施、编程接口和一个交互式 Web 用户界面，帮助 Dapper 用户独立解决问题。在本节中，我们总结了哪些方法行之有效、哪些不行，并提供这些通用分析工具的基本使用信息。

### 5.1 Dapper Depot API

Dapper “Depot API”（简称 **DAPI**）提供对区域性 Dapper 仓库（或称 “Depots”）中分布式 trace 记录的直接访问。DAPI 与 Dapper trace 仓库是协同设计的，DAPI 旨在向这些 Dapper 仓库中的原始数据暴露一个简洁而直观的接口。我们的使用场景催生了以下三种访问 trace 数据的方式：

- **按 trace id 访问（Access by trace id）**：只要给定全局唯一的 trace id，DAPI 就能按需加载任意 trace。
- **批量访问（Bulk access）**：DAPI 可以利用 MapReduce 并行访问数十亿条 Dapper trace。用户只需重写一个虚函数（该方法接受一条 Dapper trace 作为唯一参数），框架就会为指定时间窗口内收集到的每一条 trace 调用一次该函数。
- **索引访问（Indexed access）**：Dapper 仓库支持一个专门挑选以匹配常见访问模式的单一索引。该索引将常用的 trace 特征（见下文）映射到具体的 Dapper trace。由于 trace id 是伪随机分配的，这是快速访问与特定服务或宿主机相关联的 trace 的最佳方式。

这三种访问模式最终都向用户提供独立的 Dapper trace 记录。正如第 2.1 节所述，Dapper trace 被建模为 trace span 的树，因此 `Trace` 数据结构相应地就是一棵易于遍历的 `Span` 结构树。这些 span 通常对应于 RPC 调用，在这种情况下可以获取 RPC 计时信息。带时间戳的应用 annotations 也可以通过 `Span` 结构访问。

DAPI 设计中最具挑战性的部分是选择合适的自定义索引。trace 数据的索引压缩后所需的存储空间，仅比实际 trace 数据本身少 26%，因此成本相当可观。最初，我们部署了两个索引：一个用于宿主机，一个用于服务名。然而，我们发现用户对基于机器的索引兴趣不足，无法证明其存储成本的合理性。当用户关注单台机器时，他们同时也关注某个特定服务，因此我们最终将两者合并为一个复合索引，支持按服务名、宿主机和时间戳的顺序进行高效查找。

#### 5.1.1 DAPI 在 Google 内部的使用情况

Google 内部有三类 DAPI 使用方式：使用 DAPI 的常驻在线 Web 应用、可按需从命令行运行的维护良好的 DAPI 工具，以及写完即运行且随后大多被遗忘的一次性分析工具。据我们所知，目前分别有 3 个常驻 DAPI 应用、另外 8 个按需运行的 DAPI 分析工具，以及约 15–20 个基于 DAPI 框架构建的一次性分析工具。后一类工具很难统计，因为开发者可以在 Dapper 团队不知情的情况下构建、运行和放弃这些项目。

### 5.2 Dapper 用户界面（The Dapper User Interface）

大多数 Dapper 的使用都发生在交互式 Web 用户界面中。受篇幅限制，我们无法展示其中的所有功能，但图 6 展示了典型的工作流。

1. 用户指定他们感兴趣的服务和时间窗口，以及用于区分 trace 模式的任意信息（在此例中为 span name）。他们还需要指定与调查最相关的成本指标（在此例中为服务延迟）。
2. 界面会出现一张大型表格，汇总与该服务相关的所有分布式执行模式的性能摘要。用户可以根据需要排序这些执行模式，并选择其中一个查看更详细的信息。
3. 一旦选定了单个分布式执行模式，用户就会看到该执行模式的图形化描绘。正在检查的服务会高亮显示在图的中央。
4. 在创建了与步骤 1 中所选成本指标空间的细分区间相对应的分桶（buckets）后，Dapper 用户界面会呈现一个关于该指标空间的简单频率直方图。在此例中，我们可以看到所选执行模式的延迟大致呈 log normal distribution。同时界面还会向用户展示落入直方图不同范围的具体示例 trace 列表。在此例中，用户点击第二条示例 trace，进入 Dapper 用户界面的 trace 检查视图。
5. 许多（如果不是大多数）Dapper 用户最终都旨在检查特定的 trace，希望从中获取有关系统行为根源的信息。我们没有足够的篇幅来充分展示 trace 视图的细节，但它的特点是顶部有一条全局时间线（global time line），并且可以交互式地展开和折叠子树。分布式 trace tree 的连续层级由嵌套的彩色矩形表示。每个 RPC span 会进一步拆分为在服务器进程内花费的时间（绿色）和在网络上花费的时间（蓝色）。此截图中未显示用户 annotations，但它们可以按 span 粒度有选择地包含在全局时间线中。

对于寻求实时数据的用户，Dapper 用户界面能够直接与每台生产机器上的 Dapper daemons 通信。在该模式下，无法查看上面所示的系统级图表，但依然可以轻松根据延迟或网络特征选择单条 trace。在该运行模式下，数据在生成后几秒内即可用。

根据我们的日志，一个典型工作日大约有 200 名不同的 Google 工程师使用 Dapper UI；相应地，在一周内大约有 750–1000 名独立用户。除了内部发布新功能公告外，这些数字每个月都保持稳定。用户经常会发出指向特定感兴趣 trace 的链接，这不可避免地会在 trace 检查器中产生许多一次性、短时的流量。

![Figure 6: A typical user workflow in the general-purpose Dapper UI](https://doc.pic.zhaiyy.cn/translations/10_Dapper_Google2010/fig6_dapper_ui.png)

*图 6：通用 Dapper 用户界面中的典型用户工作流。*

## 6. 实践经验（Experiences）

Dapper 在 Google 内部得到了广泛应用，既包括直接通过 Dapper 用户界面使用，也包括通过编程接口或构建在这些接口之上的应用间接使用。本节不打算列举 Dapper 的每一个已知用例，而是试图涵盖 Dapper 用法的 “基向量（basis vectors）”，以说明哪些类型的应用最为成功。

### 6.1 在开发期间使用 Dapper

Google AdWords 系统围绕一个庞大的关键词定向条件及相关文本广告数据库构建。当插入或修改新关键词或广告时，必须检查它们是否符合服务政策条款（例如是否存在不当语言）；这一过程通过自动化审核系统变得更高效。

当需要从头重构 Ads Review 的一个服务时，团队从最初的系统原型一直到上线，以及随后的系统维护期间，都迭代地使用了 Dapper。Dapper 帮助他们通过以下方式改进了服务：

- **性能（Performance）**：开发者对照请求延迟目标跟踪进度，并精准定位容易优化的机会。Dapper 还被用来识别 critical path 上不必要的串行请求——这些请求往往源自开发者自己并未编写的子系统——并促使团队随后修复了它们。
- **正确性（Correctness）**：Ads Review 服务围绕一个大型数据库系统展开。该系统既有只读副本（访问开销低），也有读写主库（访问开销高）。Dapper 被用来识别许多原本完全可以访问副本却不必要地发往主库的查询。现在，团队可以核查所有直接访问主库的情况，并保证重要的系统不变量。
- **理解（Understanding）**：Ads Review 查询会扇出到多种类型的系统，包括 Bigtable、上述数据库、多维索引服务以及各种其他 C++ 和 Java 后端服务。Dapper trace 被用来评估总查询成本，并推动了操作重新设计，以尽量减少对其系统依赖的负载。
- **测试（Testing）**：新代码发布要经过 Dapper trace QA 流程，以验证正确的系统行为和性能。该流程发现了许多问题，既有 Ads Review 代码本身中的，也有支撑库中的。

Ads Review 团队广泛使用了 Dapper annotation API。他们使用 Guice [13] 开源 AOP 框架将重要软件组件标记为 `@Traced`。trace 还进一步标注了重要子例程的输入输出大小、状态消息，以及其他本应发送到日志文件的调试信息。

对于 Ads Review 团队来说，Dapper 也有不足之处。例如，他们希望能够在交互式时间内搜索所有的 trace annotations，但目前却必须运行自定义 MapReduce 或手动检查单个 trace。此外，Google 内部还有其他收集和集中通用调试日志的系统，将这些系统中的海量数据与 Dapper 仓库集成起来并非易事。

不过总体而言，Ads Review 团队估计，借助从 Dapper 追踪平台获得的数据，他们的延迟指标改善了两个数量级。

#### 6.1.1 与异常监控的集成

Google 维护着一个持续收集和集中运行进程异常报告的服务。如果这些异常发生在某条被采样的 Dapper trace 上下文中，相应的 trace id 和 span id 会作为元数据包含在异常报告中。异常监控服务的前端随后会提供从特定异常报告到其相应分布式 trace 的链接。Ads Review 团队使用这一功能来理解异常监控服务所识别 bug 的更广泛的取证上下文（forensic context）。通过导出围绕简单唯一 id 构建的接口，Dapper 平台能够相对容易地集成到其他事件监控系统中。

### 6.2 解决长尾延迟（Long Tail Latency）

由于涉及的组件众多以及代码库和部署的规模与范围庞大，调试像 universal search（详见第 1 节）这样的服务非常具有挑战性。这里我们描述为削减 universal search 延迟分布长尾所做的努力。

Dapper 能够验证关于端到端延迟——更具体地说，是 universal search 请求的 critical path——的假设。当系统不仅涉及数十个子系统，还涉及数十个工程团队时，即使是我们最优秀、经验最丰富的工程师，也常常会猜错端到端性能不佳的根本原因。在这种情形下，Dapper 可以提供急需的事实依据，并能决定性地回答许多重要的性能问题。

一位从事长尾延迟调试的工程师构建了一个小型库，用于从 DAPI `Trace` 对象中推断分层的 critical path。这些 critical path 结构随后被用来诊断问题，并确定 universal search 潜在性能改进的优先级。这项基于 Dapper 的工作带来了以下发现：

- critical path 上瞬间的网络性能下降不会影响系统吞吐量，但可能对异常高延迟产生深远影响。如图 7 所示，大多数缓慢的 Universal Search trace 都在其 critical path 上经历了网络退化。
- 存在许多由服务间意外交互导致的有问题且昂贵的查询模式。这些问题一旦被识别出来往往很容易修复，但在有 Dapper 之前，识别本身非常困难。
- 从 Dapper 之外的安全日志仓库中收集常见查询，并利用 Dapper 的唯一 trace id 将其与 Dapper 仓库进行关联（join）。然后利用这一映射为 universal search 中的每个子系统构建慢查询示例列表。

![Figure 7: Latency histogram from Dapper](https://doc.pic.zhaiyy.cn/translations/10_Dapper_Google2010/fig7_latency_histogram.png)

*图 7：在 critical path 上某处遭遇异常高网络延迟的 universal search trace 占比，按端到端请求延迟的函数展示。*

### 6.3 推断服务依赖（Inferring Service Dependencies）

在任何给定时刻，Google 的一个典型计算集群上都运行着数千个逻辑 “job”，即执行共同功能的一组进程。当然，Google 维护着许多这样的集群，而且我们确实发现一个计算集群中的 job 常常依赖其他集群中的 job。由于 job 之间的依赖关系是动态变化的，仅通过配置信息不可能推断出所有服务间依赖关系。然而，公司内部的许多流程都需要准确的服务依赖信息，以便识别瓶颈和规划服务迁移等。Google 名副其实的 “Service Dependencies” 项目利用了 trace annotations 和 DAPI MapReduce 接口，致力于实现服务依赖判定的自动化。

通过结合 Dapper 的核心插桩和 Dapper trace annotations，Service Dependencies 项目能够推断单个 job 之间的依赖关系，以及这些 job 对其所使用共享软件基础设施的依赖关系。例如，所有 Bigtable 操作都会标上受影响的表名。因此，借助 Dapper 平台，Service Dependencies 团队能够在不同的服务粒度上自动推断对具名资源的依赖关系。

### 6.4 不同服务的网络使用情况

Google 在其网络基础设施上投入了大量的人力和物力。毫不奇怪，网络运维人员长期以来都可以访问来自单个硬件设备的监控信息，并且构建了定制工具和仪表板来鸟瞰全局网络利用率。网络运维人员对我们广域网的整体健康状况拥有相当不错的可见性，但是当出现问题时，他们几乎没有工具能把网络负载准确归因到应用层的罪魁祸首。

虽然 Dapper 并不是为链路级监控而设计的，但我们发现它非常适合对跨集群网络活动进行应用层分析。Google 利用 Dapper 平台构建了一个持续更新的控制台，显示跨集群网络流量最活跃的应用层端点。此外，利用 Dapper 我们能够指出这些昂贵网络请求的因果 trace 根节点，而不必局限于孤立地查看对等的两台机器。该仪表板在不到 2 周的时间内就基于 Dapper API 构建完成。

### 6.5 分层和共享存储系统

Google 的许多存储系统由多层各自独立的复杂分布式基础设施组成。例如，Google App Engine [5] 构建在一个可扩展的实体存储系统之上。该实体存储系统在底层的 Bigtable 之上暴露了某些 RDBMS 功能。而 Bigtable 又同时使用了 Chubby [7]（一种分布式锁系统）和 GFS。此外，像 Bigtable 这样的系统是作为共享服务进行管理的，以简化部署并提高计算资源利用率。

在这样的分层系统中，确定终端用户的资源消耗模式并不总是容易的。例如，来自某个 Bigtable cell 的高 GFS 流量可能主要源自单个用户，也可能源自多个用户，而在 GFS 层面，这两种截然不同的使用模式之间的差异被掩盖了。此外，在缺乏像 Dapper 这样的工具时，这类共享服务的争用问题同样难以调试。

第 5.2 节中介绍的 Dapper 用户界面可以跨任何共享服务的各个客户端对 trace 性能信息进行分组和聚合。这使得共享服务的所有者可以轻松地按各种指标（例如入站网络负载、出站网络负载或处理请求的总时间）对其用户进行排名。

### 6.6 使用 Dapper 进行救火（Firefighting with Dapper）

Dapper 对部分但并非所有救火任务都有用。这里的 “救火” 指的是代表处于危急状态中的分布式系统所采取的行动。通常，正在救火的 Dapper 用户需要访问新鲜数据，没有时间编写新的 DAPI 代码或等待定期报告运行。

对于在正常负载下出现高延迟甚至超时的服务，Dapper 用户界面通常能够隔离出延迟瓶颈的位置。通过直接与 Dapper daemons 通信，可以毫不费力地获取关于特定高延迟 trace 的新鲜数据。在灾难性故障期间，通常不需要查看聚合统计数据就能确定根本原因，示例 trace 就足够了。

然而，对于像第 6.5 节中描述的那种共享存储服务，在用户活动突然激增时，需要尽快获得聚合信息。对于事件事后复盘（post-mortems），共享服务仍然可以利用聚合的 Dapper 数据，但在收集到的 Dapper 数据的批量分析能够在事件发生后 10 分钟内完成之前，Dapper 在应对共享存储服务救火问题上的作用还未能发挥到极致。

## 7. 其他经验教训（Other Lessons Learned）

尽管迄今为止我们对 Dapper 的经验总体上符合预期，但也存在一些我们未曾充分预料到的积极方面。我们对数量众多的意外用例感到尤为欣喜。除了第 6 节描述的若干经验外，这些用例还包括资源核算系统、检查敏感服务是否符合指定通信模式的工具，以及对 RPC 压缩策略的分析等等。我们将这些意外用途部分归功于我们决定通过一个简单的编程接口将 trace 数据存储向开发者开放，因为这使我们能够利用更广泛社区的创造力。为遗留工作负载添加 Dapper 支持也比预期的简单，对于使用通用受支持 threading、control flow 和 RPC 框架的程序，只需用新版本的现有库重新编译即可。

Dapper 在 Google 内部的广泛应用也为我们提供了关于其一些局限性的宝贵反馈。下面我们描述迄今为止识别出的一些最重要的局限性。

- **合并效应（Coalescing effects）**：我们的模型隐含地假设各个子系统一次只为一个被追踪请求执行工作。但在某些情况下，先缓冲几个请求再对一批请求一次性执行操作会更高效（磁盘写入合并就是一个例子）。在这种情形下，某一条被追踪请求可能会被错怪成承担了一个大得具有欺骗性的工作单元。此外，如果多个被追踪请求被批处理在一起，由于我们对每条 trace 依赖单个唯一 trace id，其中只有一条请求看起来应对该 span 负责。我们正在考虑能够识别这些情况并记录消除歧义所需最小信息量的解决方案。
- **追踪批处理工作负载（Tracing batch workloads）**：Dapper 的设计目标是针对在线 serving system，最初目的是理解发往 Google 的用户请求所引发的系统行为。然而，离线数据密集型工作负载——例如符合 MapReduce [10] 模型的工作负载——也可以从更好的性能洞察中获益。在这种情况下，我们需要将 trace id 与其他有意义的工作单元关联起来，例如输入数据中的 key（或 key 范围），或是一个 MapReduce shard。
- **查找根本原因（Finding a root cause）**：Dapper 在确定系统哪个部分正在经历减速方面非常有效，但并不总是足以找到根本原因。例如，一个请求变慢可能不是因为自身行为，而是因为其他请求排在它前面。程序可以利用应用层 annotations 将队列大小或过载情况传递给追踪系统。此外，如果此类效应很常见，ProfileMe [11] 中提出的配对采样（paired sampling）技术可能会被证明是有用的。它包括对两个时间上重叠的请求进行采样，并观察它们在整个系统中的相对延迟。
- **记录内核级信息（Logging kernel-level information）**：关于内核可见事件的详细信息有时对确定根本原因很有用。我们有许多能够追踪或分析内核执行的工具，但要以一种通用且无侵入的方式将这些信息绑定到驻留在用户层的 trace context 上是很困难的。我们正在研究一种可能的折衷方案，即从用户层对少数内核级活动参数进行快照，并将其与活动 span 关联起来。

## 8. 相关工作（Related Work）

分布式系统追踪领域已有大量研究成果，其中一些系统主要侧重于定位故障，而另一些则旨在优化性能。Dapper 已被用于故障发现，但总体上它在发现性能问题以及增进对大型复杂工作负载行为的整体理解方面更为有用。

Dapper 与诸如 Project5 [1]、WAP5 [15] 和 Sherlock 系统 [2] 等 black-box monitoring 系统相关，这些系统不依赖运行时库插桩，可以说能实现更高程度的应用层透明。black-box 方案的缺点是存在一定程度的不精确性，并且在统计推断因果路径时可能带来更大的开销。

对中间件或应用本身进行显式的 annotation-based 插桩或许是分布式系统监控中更流行的方法。Pip [14] 和 Webmon [16] 是更重度依赖应用层 annotations 的系统示例，而 X-Trace [12]、Pinpoint [9] 和 Magpie [3] 则主要侧重于库和中间件的修改。Dapper 与后一组最为接近。与 Pinpoint、X-Trace 以及早期的 Magpie 版本一样，Dapper 使用全局标识符将来自分布式系统各个部分的相关事件串联在一起。同样与这些系统类似，Dapper 试图通过将插桩隐藏在通用软件模块中来免去给应用加 annotations 的需要。Magpie 放弃了全局 ID 的使用以及正确传播它们所带来的挑战，转而采用一种为每个应用编写并显式描述事件间关系的事件模式（event schema）。我们不确定 schema 在实践中实现透明性的效果如何。X-Trace 的核心 annotation 需求比 Dapper 更具野心，它不仅在节点边界收集 trace，还在节点内不同软件层之间传递控制权时收集 trace。我们对低开销插桩的严格要求使我们避开了这种模型，转而创建最小的一组机制，以便将代表某个原始请求完成的所有工作串联在一起。Dapper trace 仍然可以通过可选的应用 annotations 进行丰富。

## 9. 结论（Conclusions）

本文介绍了 Google 的生产分布式系统追踪平台 Dapper，并报告了我们开发和使用它的经验。Dapper 部署在几乎所有的 Google 系统中，使我们绝大多数规模最大的负载无需任何应用层修改即可被追踪，且没有可察觉的性能影响。Dapper 对开发团队和运维团队的实用性，既体现在主追踪用户界面的受欢迎程度上，也通过本文列举的使用案例得到说明——其中一些甚至超出了设计者的预期。

据我们所知，这是第一篇报告大型生产环境分布式系统追踪框架的文章。事实上，我们的主要贡献源于我们回顾性地报告了一个已经运行两年多的系统。例如，我们发现将最小化的应用透明追踪功能与供程序员增强 trace 的简单 API 相结合的决策是值得的。我们相信，Dapper 实现了比以往 annotation-based 分布式追踪系统更高程度的应用层透明，这一点从需要手动干预的工作负载数量极少即可得到证明。虽然这得益于我们计算部署中某种不寻常的同构性，但依然是一项重大挑战。最重要的是，我们的设计提出了一些实现应用层透明的充分条件，我们希望这能帮助他人为更异构的环境开发解决方案。

最后，通过向内部开发者开放 Dapper 的 trace 仓库，我们催生了远超 Dapper 团队独自所能生产的分析工具数量，极大地放大了设计和实现的投入回报。

## Acknowledgments

We thank Mahesh Palekar, Cliff Biffle, Thomas Kotzmann, Kevin Gibbs, Yonatan Zunger, Michael Kleber, and Toby Smith for their experimental data and feedback about Dapper experiences. We also thank Silvius Rus for his assistance with load testing. Most importantly, though, we thank the outstanding team of engineers who have continued to develop and improve Dapper over the years; in order of appearance, Sharon Perl, Dick Sites, Rob von Behren, Tony DeWitt, Don Pazel, Ofer Zajicek, Anthony Zana, Hyang-Ah Kim, Joshua MacDonald, Dan Sturman, Glenn Willen, Alex Kehlenbeck, Brian McBarron, Michael Kleber, Chris Povirk, Bradley White, Toby Smith, Todd Derr, Michael De Rosa, and Athicha Muthitacharoen. They have all done a tremendous amount of work to make Dapper a day-to-day reality at Google.

## References

[1] M. K. Aguilera, J. C. Mogul, J. L. Wiener, P. Reynolds, and A. Muthitacharoen. Performance Debugging for Distributed Systems of Black Boxes. In Proceedings of the 19th ACM Symposium on Operating Systems Principles, December 2003.

[2] P. Bahl, R. Chandra, A. Greenberg, S. Kandula, D. A. Maltz, and M. Zhang. Towards Highly Reliable Enterprise Network Services Via Inference of Multi-level Dependencies. In Proceedings of SIGCOMM, 2007.

[3] P. Barham, R. Isaacs, R. Mortier, and D. Narayanan. Magpie: online modelling and performance-aware systems. In Proceedings of USENIX HotOS IX, 2003.

[4] L. A. Barroso, J. Dean, and U. Hölzle. Web Search for a Planet: The Google Cluster Architecture. IEEE Micro, 23(2):22–28, March/April 2003.

[5] T. O. G. Blog. Developers, start your engines. http://googleblog.blogspot.com/2008/04/developers-start-your-engines.html, 2007.

[6] T. O. G. Blog. Universal search: The best answer is still the best answer. http://googleblog.blogspot.com/2007/05/universal-search-best-answer-is-still.html, 2007.

[7] M. Burrows. The Chubby lock service for loosely-coupled distributed systems. In Proceedings of the 7th USENIX Symposium on Operating Systems Design and Implementation, pages 335 – 350, 2006.

[8] F. Chang, J. Dean, S. Ghemawat, W. C. Hsieh, D. A. Wallach, M. Burrows, T. Chandra, A. Fikes, and R. E. Gruber. Bigtable: A Distributed Storage System for Structured Data. In Proceedings of the 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI’06), November 2006.

[9] M. Y. Chen, E. Kiciman, E. Fratkin, A. fox, and E. Brewer. Pinpoint: Problem Determination in Large, Dynamic Internet Services. In Proceedings of ACM International Conference on Dependable Systems and Networks, 2002.

[10] J. Dean and S. Ghemawat. MapReduce: Simplified Data Processing on Large Clusters. In Proceedings of the 6th USENIX Symposium on Operating Systems Design and Implementation (OSDI’04), pages 137 – 150, December 2004.

[11] J. Dean, J. E. Hicks, C. A. Waldspurger, W. E. Weihl, and G. Chrysos. ProfileMe: Hardware Support for Instruction-Level Profiling on Out-of-Order Processors. In Proceedings of the IEEE/ACM International Symposium on Microarchitecture, 1997.

[12] R. Fonseca, G. Porter, R. H. Katz, S. Shenker, and I. Stoica. X-Trace: A Pervasive Network Tracing Framework. In Proceedings of USENIX NSDI, 2007.

[13] B. Lee and K. Bourrillion. The Guice Project Home Page. http://code.google.com/p/google-guice/, 2007.

[14] P. Reynolds, C. Killian, J. L. Wiener, J. C. Mogul, M. A. Shah, and A. Vahdat. Pip: Detecting the Unexpected in Distributed Systems. In Proceedings of USENIX NSDI, 2006.

[15] P. Reynolds, J. L. Wiener, J. C. Mogul, M. K. Aguilera, and A. Vahdat. WAP5: Black Box Performance Debugging for Wide-Area Systems. In Proceedings of the 15th International World Wide Web Conference, 2006.

[16] P. K. G. T. Gschwind, K. Eshghi and K. Wurster. WebMon: A Performance Profiler for Web Transactions. In E-Commerce Workshop, 2002.
