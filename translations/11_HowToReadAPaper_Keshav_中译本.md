# How to Read a Paper

> S. Keshav, ACM SIGCOMM Computer Communication Review, Vol. 37, No. 3, July 2007

**作者**：S. Keshav
David R. Cheriton School of Computer Science, University of Waterloo, Waterloo, ON, Canada
keshav@uwaterloo.ca

## 摘要

研究人员要花大量时间阅读研究论文，然而这项技能却很少被正式教授，导致大量精力被白费。本文概述了一套实用且高效的 **three-pass method** 用于阅读研究论文，并介绍如何用该方法做 **literature survey**。

**Categories and Subject Descriptors**：A.1 [Introductory and Survey]
**General Terms**：Documentation
**Keywords**：Paper, Reading, Hints

## 1. 引言

研究人员必须读论文，原因有很多：为会议或课程审稿、跟进本领域的最新进展，或是对一个陌生领域做 literature survey。一名普通研究人员每年很可能要花数百小时读论文。

学会高效地读论文，是一项至关重要却很少被教授的技能。因此，刚入学的研究生只能靠「试错」自己摸索。这个过程让学生浪费了大量精力，还常常被搞得灰心丧气。

多年来，我一直用一套简单的方法来高效读论文。本文就介绍这套 **three-pass approach**，以及它在 literature survey 中的用法。

## 2. 三遍法（Three-Pass Approach）

核心思想是：你应该分**至多三个 pass** 来读一篇论文，而不是从头开始一口气读到结尾。每一个 pass 都完成特定目标，并在上一个 pass 的基础上递进：**first pass** 让你对论文有个大致了解；**second pass** 让你抓住论文的内容，但忽略其细节；**third pass** 帮你深入理解这篇论文。

### 2.1 第一遍（first pass）

first pass 是一次快速浏览，目的是对论文有一个 **bird's-eye view** 式的认识，同时判断是否需要继续往下读。这一个 pass 大约需要 5 到 10 分钟，步骤如下：

1. 认真读 title、abstract 和 introduction；
2. 读各节与小节的标题，其余内容一律跳过；
3. 读 conclusion；
4. 扫一眼 references，在心里勾出你已经读过的那些。

first pass 结束后，你应该能回答下面这 **five Cs**（五个以 C 开头的词）：

1. **Category**：这是哪类论文？是 measurement paper？对现有系统的分析？还是对某个 research prototype 的描述？
2. **Context**：它与哪些论文相关？分析问题时用到了哪些理论？
3. **Correctness**：文中的假设看起来站得住脚吗？
4. **Contributions**：论文的主要贡献是什么？
5. **Clarity**：论文写得好不好？

有了这些信息，你就可以选择不再往下读——也许是因为论文不让你感兴趣，也许是你对这个领域了解不够、读不懂，也许是作者的假设不成立。对于那些不在你研究领域内、但将来可能用得上的论文，first pass 就足够了。

顺带一提：当你自己写论文时，可以预期大多数审稿人（和读者）只会读一个 pass。所以要用心挑选前后连贯的节标题/小节标题，并写出简洁而全面的 abstract。如果审稿人读一个 pass 还抓不住要点，论文大概率会被拒；如果读者五分钟还看不出论文的亮点，这篇论文大概永远不会被读完。

### 2.2 第二遍（second pass）

second pass 要更仔细地读，但要忽略证明之类的细节。边读边记下要点、或在页边做批注，会很有帮助。

1. 仔细看论文里的图、示意图和其他插图，尤其注意图表。坐标轴标注清楚了吗？结果有没有用 **error bar** 标注，好让结论具有 **statistical significance**？这类常见错误，正是区分「赶工、粗制滥造」之作与「真正优秀」之作的分水岭。
2. 记得把相关的未读 references 标记出来，留待以后阅读（这是了解论文背景的好办法）。

second pass 最多需要一小时。这一个 pass 之后，你应该能抓住论文的内容，能够把论文的主旨连同支撑证据向别人复述清楚。这种程度的阅读，适合那些你感兴趣、但不属于你研究专长的论文。

有时候，即使做完 second pass 你还是读不懂一篇论文。原因可能是：主题对你来说是全新的，术语和缩写都不熟悉；也可能是作者用了你不懂的证明方法或实验技术，导致论文主体难以理解；还可能是论文本身写得差——断言缺乏依据、**forward references** 一大堆；又或者，只是夜深了你累了。这时你可以选择：

- (a) 把论文放到一边，寄希望于「不懂这些也不影响事业成功」；
- (b) 以后再回头读，也许先补一些背景材料；
- (c) 硬着头皮进入 third pass。

### 2.3 第三遍（third pass）

要彻底理解一篇论文——尤其是当你是审稿人时——就需要 third pass。third pass 的关键在于**尝试「在脑海里虚拟地重新实现」这篇论文**：即采用与作者相同的假设，把这项工作重新做一遍。把这份「重建」与真实论文一对比，你不仅能轻松看出论文的创新点，也能看出它隐藏的缺陷与隐含假设。

这一个 pass 需要极其注重细节。你要找出并质疑每一条陈述中的每一个假设；还要想一想，如果是你自己，会如何表述某个观点。这种「实际 vs. 虚拟」的对比，能让你对论文的证明与表述技巧获得敏锐的洞察，而这些洞察很可能会成为你工具库里的新技能。在这一个 pass 中，你还应该随手记下对后续工作的想法。

这一个 pass 对初学者大约要花四五个小时，对经验丰富的读者大约一小时。third pass 之后，你应该能凭记忆重构出论文的完整结构，也能识别它的强项与弱点。尤其要能精确定位：隐含假设、漏引的相关工作，以及实验或分析技术中潜在的问题。

## 3. 文献综述（Doing a Literature Survey）

做 literature survey，正是对读论文能力的检验。它要求你读几十篇论文，而且往往是在一个陌生的领域。该读哪些论文？下面是借助 three-pass approach 来做的方法。

**第一步**，用 Google Scholar 或 CiteSeer 这类学术搜索引擎，加上几个精心挑选的关键词，找到该领域最近的三到五篇论文。对每篇各做一个 pass 以了解工作大概，然后读它们的 **related work** 部分。你会在这里找到近期工作的精炼小结，运气好的话还能找到一篇近期 **survey paper** 的线索。如果能找到这样一篇 survey，你就收工了——读完 survey，恭喜自己运气不错。

否则，进入**第二步**：在参考文献里找出 **shared citations** 和反复出现的作者名。这些就是该领域的关键论文和关键研究者。把这些关键论文下载下来放到一边，然后去这些关键研究者的主页看看他们最近在哪里发表成果。这能帮你识别出该领域的顶级会议，因为最优秀的研究者通常都在顶级会议发表。

**第三步**是去这些顶级会议的网站，浏览它们近期的 **proceedings**。快速扫一遍通常就能发现近期高质量的、相关的工作。这些论文，连同你之前放到一边的那些，就构成了你 survey 的初稿。对这些论文各做两个 pass。如果它们都引用了某篇你之前没找到的关键论文，那就找来读，并按需如此迭代。

## 4. 经验

过去 15 年，我一直用这套方法来读 conference proceedings、写评审意见、做背景调研，以及在讨论前快速浏览论文。这种有纪律的方法，让我在得到 bird's-eye view 之前不被细节淹没；让我能估算评审一组论文所需的时间；而且，我能根据自己的需求和可用时间，灵活调整对论文评估的深浅。

## 5. 相关工作（Related Work）

如果你读论文是为了写评审意见，还应该读一读 Timothy Roscoe 的《Writing reviews for systems conferences》[1]。如果你打算写技术论文，则要同时参考 Henning Schulzrinne 的综合性网站 [2] 和 George Whitesides 对该过程的精彩概述 [3]。

## 6. 一个请求

我希望把本文做成一份 **living document**，随着收到的反馈不断更新。恳请你花一点时间，把任何意见或改进建议用邮件发给我。你也可以在 CCRo（CCR 的在线版）上添加评论 [4]。

## 7. 致谢

本文的第一版由我的学生 Hossein Falaki、Earl Oliver 和 Sumair Ur Rahman 起草，在此向他们致谢。我也受益于 Christophe Diot 富有见地的评论，以及 Nicole Keshav 鹰眼般的文字校对。

这项工作得到了 National Science and Engineering Council of Canada、Canada Research Chair Program、Nortel Networks、Microsoft、Intel 和 Sprint Corporation 的资助。

## 8. 参考文献

[1] T. Roscoe, "Writing Reviews for Systems Conferences," http://people.inf.ethz.ch/troscoe/pubs/review-writing.pdf

[2] H. Schulzrinne, "Writing Technical Articles," http://www.cs.columbia.edu/~hgs/etc/writing-style.html

[3] G.M. Whitesides, "Whitesides' Group: Writing a Paper," http://www.che.iitm.ac.in/misc/dd/writepaper.pdf

[4] ACM SIGCOMM Computer Communication Review Online, http://www.sigcomm.org/ccr/drupal/
