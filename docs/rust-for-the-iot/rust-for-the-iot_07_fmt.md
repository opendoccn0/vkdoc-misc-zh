# 5. 性能

任何应用，尤其是物联网应用，最常见的问题之一就是成本与性能。请记住，物联网设备可能需要传输大量数据，并且根据设备类型，其互联网连接可能不佳或不稳定（例如联网的物联网车辆，或远离您家中 Wi-Fi 的屋外监控设备）。我们期望设备能快速、无延迟地通信。没有人愿意向物联网设备发送命令后，还要等待很长时间才能让设备处理该命令。这种成本不仅体现在处理时间上，也是一种实际成本：云服务提供商会对传输的数据量收费。因此，你需要降低这部分成本，主要有两种方法：

1.  减少数据传输的次数。

2.  在仍能传输所需全部信息的前提下，减少传输数据的大小。

云服务提供商的另一个成本领域是服务器的实际成本（CPU/内存的使用）。我们在第一章已经讨论过大实例和小实例的区别。这些使用都会产生实际的货币成本。所有这些都涉及性能和成本之间的平衡。你可以拥有一个处理大量并发连接的超快应用，但这可能会让你花钱。而且，除了最初的硬件销售，你可能无法从该应用中赚钱（例如，Nest 摄像头可以免费流式传输，但录制功能要收费）。有几种方法可以在保持高性能的同时控制成本。虽然优化性能涉及多个方面，但我们将讨论并优化其中两个。第一是通过数据的序列化和反序列化来优化数据的实际计算成本。这发生在将 JSON 转换为字符串（反之亦然）的过程中。这通常伴随着较高的 CPU 和 I/O 成本。另一个是发出请求时的延迟。许多请求会对数据库执行多次写入；对于像插入这样的简单操作，如果我们立即返回响应，而让应用程序在后台执行实际处理会怎样？

解决这些问题的策略有很多，但本章我们将使用的两种是 Cap’n Proto 和 CQRS。它们分别处理不同的处理环节。CQRS 将有助于解决用户响应时间的问题；其工作原理是让一部分处理先发生，其余部分异步处理。而 Cap’n Proto 则将用于降低服务间发送消息的成本，既减小消息大小，也降低服务的 CPU 和内存使用。

在开始之前，我想明确一点，这两种解决方案都不是 100% 适用于所有场景的，也不是解决所有问题的“终极方案”。许多人不赞成使用这些模型，主要是因为运行它们所需的额外框架代码量，以及可能增加的出错机会。但如果我们打算讨论现代物联网应用的后端，我认为这两个话题至关重要，因为它们反复出现。至少现在，你将能够亲自看看是否喜欢它们，并可以选择在你的物联网应用中使用它们。我也曾在物联网项目中使用过两者，所以它们是值得学习的宝贵工具集。

## 目标

完成本章后，我们将涵盖以下主题：

1.  理解我们为何以及如何在应用中使用 CQRS 和最终一致性。

2.  为评论的添加/删除实现 CQRS。

3.  使用 Eventstore 与我们的 CQRS 系统集成，作为事件的存储。

4.  理解二进制序列化数据在应用中的作用。

5.  实现 Cap’n Proto 来序列化和反序列化消息。

6.  实现 Cap’n Proto 以使用 RPC 来处理消息。

在代码中，我们将使用三个服务：消息队列服务、检索服务和一个新的健康客户端服务。

## CQRS

命令查询职责分离（CQRS）是一项已问世一段时间的技术，但由马丁·福勒（@martinfowler）在 2011 年一篇现已著名的博客文章中介绍给了普通开发者（[https://martinfowler.com/bliki/CQRS.html](https://martinfowler.com/bliki/CQRS.html)）。福勒最初是从格雷格·杨（@gregyoung）那里了解到 CQRS 的，如果你想了解更多，格雷格·杨有很多关于 CQRS 的优秀文章和视频。CQRS 的核心在于分离关注点——以及责任的分离。

回顾 2011 年之前（甚至现在），我们的许多应用都是创建/读取/更新/删除（CRUD）应用。这些是我们在书籍、演示中经常展示的标准应用。想想你的书店模型，或者更高级一点的，税务处理。最终，我们经常将你的税务数据输入一个 CRUD 数据库。然后我们通过一组查询从该数据库中提取数据。图 5-1 展示了这种典型模型的样子。

![../images/481443_1_En_5_Chapter/481443_1_En_5_Fig1_HTML.jpg](img/481443_1_En_5_Fig1_HTML.jpg)

`图 5-1` 与数据库进行 CRUD 交互的典型模型

我写过很多次这种模型，它们对于最简单的案例确实有效，非常适合标准的管理门户或修改简单设置。问题可能出现在当你超越标准设计时。大多数更有趣的页面涉及复杂的查询，这些查询不一定完全对应我们存储的数据模型。例如，我们很少只是输入一部电影就只想要那部电影。我们可能想要搜索包含施瓦辛格的电影列表，或者 1980 年至 1990 年（动作片的黄金十年）的所有动作片。随着这些用于命令（用于更改数据）和查询的模型变得越来越复杂，我们将其分离的需求也随之增加。在图 5-2 中，我们看到如何将命令和查询分离出来。

![../images/481443_1_En_5_Chapter/481443_1_En_5_Fig2_HTML.png](img/481443_1_En_5_Fig2_HTML.png)

`图 5-2` 最典型的 CQRS 模型

这种 CQRS 模型使我们能够将读操作与写操作分离，不仅从流程角度，也从建模角度。写操作通过命令模型处理，该模型写入数据库；而查询则通过另一组服务从数据库中读取。在这里，客户端有两个进程运行：一个发送命令写入数据库；然后客户端可以在另一个线程或同一线程中发送查询以从数据中检索信息。

另一个好处是，CQRS 很容易融入其他与之配合良好的模式中。马丁·福勒指出了另外五种与 CQRS 配合良好的模式：

*   基于任务的 UI

*   基于事件的编程模型（[https://martinfowler.com/eaaDev/EventNarrative.html](https://martinfowler.com/eaaDev/EventNarrative.html)）

*   最终一致性（[https://www.allthingsdistributed.com/2008/12/eventually_consistent.html](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)）

*   急切读取派生（[https://martinfowler.com/bliki/EagerReadDerivation.html](https://martinfowler.com/bliki/EagerReadDerivation.html)）

*   事件发布者（[https://martinfowler.com/bliki/EventPoster.html](https://martinfowler.com/bliki/EventPoster.html)）

*   领域驱动设计

### CQRS 与事件溯源

我提供了一些链接供你参考；其中最符合我们需求且令我最感兴趣的是最终一致性。最终一致性的核心思想是事件最终会达成一致。这意味着当我们向应用程序提交一个事件时，它可能不会立即被持久化或处理，但最终会完成。这允许服务器快速响应调用，同时后台继续处理数据。显然，这只适用于非事务型数据。采用最终一致性时，事件首先被存储到一个写事件存储中；这可以是传统数据库，也可以是像 `eventstore` 这样的流数据库。从那里，事件被拾取并发送到标准的 CQRS 模式，数据随后被写入 CQRS 数据库。

在此场景中，你拥有一个读数据库和一个写数据库。读数据库是客户端执行查询时调用的对象，而写数据库是与 EC 关联的数据库，客户端在执行写操作时调用它。这可能有点令人困惑，但需要理解的是，读数据库是由 CQRS 写入的；只是客户端并不直接写入它。

部分设计理由也是为了创建更具可读性和可维护的代码。当我们添加 EC 时，我们将增加一个辅助数据存储。（注意：这并非必需，但我们会这样做。）其架构如图 5-3 所示。

![../images/481443_1_En_5_Chapter/481443_1_En_5_Fig3_HTML.png](img/481443_1_En_5_Fig3_HTML.png)

图 5-3 典型的 CQRS 事务模型

这在我们的事件与 CQRS 之间引入了一个异步层。事件处理器将接收事件，将其发送到数据存储，然后再向事件处理器发送命令。你最终会得到一个读数据库和一个写数据库。虽然起初可能有些令人困惑，但实际上你写入的是读数据库。如果你的系统写操作多于读操作，或读操作多于写操作，这可以帮助优化系统性能。在为已部署的应用程序开发微服务时，你总是需要考虑部署基础设施的成本；糟糕臃肿的设计很容易消耗掉这些资源。另一个有趣的方面是读/写操作如何与最终一致性协同工作；由于你所有的工作都存储在写操作中，最初它成为了过去所发生事件的目录。这还将允许你从过去的某个时间点重新运行，以重新填充你的读数据库，甚至沿途应用新的逻辑。然而，需要注意的是，如果你在此过程中更改了命令或事件的结构，这可能导致一些重复的行为。

让我们逐步分解在命令模型中发生的情况。CQRS 为每个步骤使用特定的标签和措辞。

### CQRS 步骤

每个步骤都有特定的目的；此外，在每个步骤中，当我们为其定义结构体或枚举时，我们将使用一套特定的语法、名词或动词。当然，这不是必须的，但这是大多数`CQRS`系统采用的命名法：

1.  数据将从`RESTful`或`GraphQL`端点进入你的控制器。这部分已经为我们编写好了，我们将只与现有代码集成。
2.  在控制器中，你将把它转换为一个命令。命令指示有要发生的动作；因此，命令枚举被命名为现在时态的行动动词。命令是`CQRS`命令，可以直接插入到`CQRS`系统中，或者在我们的情况下，将被发送到事件存储。这完全取决于调度器在做什么。
3.  从命令开始，你被输入到一个聚合器中。聚合器是将一切粘合在一起的纽带。聚合器获取当前状态并将命令应用于它，输出一个事件。在此过程中，聚合器可以忽略或使用先前的状态；这取决于你。我们将在示例中详细说明。
4.  聚合器将从自身返回 0 到多个事件。
5.  事件对象的名称应使用过去时态。这是已经发生的动作。我们可以用它来执行多种任务和触发器，事件是`CQRS`框架真正与应用程序交互的地方。

此外，根据你使用的`CQRS`系统，还会有处理器和管理器。理解`Command-Event-Aggregate`模型是最大的关键；我已在图 5-4 中为你分解了这个模型。该模型是大多数`CQRS + EC`应用程序在处理时所采用的流程。

![../images/481443_1_En_5_Chapter/481443_1_En_5_Fig4_HTML.png](img/481443_1_En_5_Fig4_HTML.png)

图 5-4 `Command-Event-Aggregate`模型

## 使用哪种 CQRS？

我希望这让你对`CQRS`有了基本的了解。我还建议阅读马丁关于它的博客。我已尽力涵盖足够内容，让你理解我们要解决的问题和采用的方案。其理念本质上很简单，但在实现时变得更加复杂。而这正是我们在`Rust`中遇到棘手之处。没有一个“终极解决方案”的、功能齐全的`CQRS`应用程序。其他语言有，但正如我之前所说，`Rust`在`Web`领域才刚刚起步。部分原因是线程问题直到 2019 年底才得以解决，而这对于一个好的`CQRS`解决方案至关重要。根据我的研究，我找到了三个我喜欢的解决方案：

1.  `Riker CQRS` – 看起来是一个非常基础但良好的基础模型，但仍显得原始（[`https://github.com/riker-rs/riker-cqrs`](https://github.com/riker-rs/riker-cqrs)）。
2.  `Chronicle` – 这看起来非常有潜力成为一个成熟的`CQRS`，但工作已停止，两年未有更新（[`https://github.com/brendanzab/chronicle`](https://github.com/brendanzab/chronicle)）。
3.  `Event sourcing` – 起初是`medium.com`上的一篇文章，然后后续基于第二篇文章创建了一个框架。仍然非常新鲜，作者最近对其进行了修改，使其更易于使用、更流畅（向该`crate`的作者致谢，我不得不因此重写本章）。但此外，我真的很喜欢与`Event Store`数据库的结合，这使我们更容易执行最终一致性（[`https://github.com/pholactery/eventsourcing`](https://github.com/pholactery/eventsourcing)）。

没有一个是我认为完整的`CQRS`实现，但对于本书，我们将采用第三个。它也比我们试图从头开始编写自己的实现更容易，是一个更好的起点。我喜欢`event sourcing`背后的热情，以及`eventstore`的附加部分提供了一种在事件创建后挂接其中的好方法。再次强调，最重要的是，我们在本节中讨论的是`CQRS`的概念。我们将继续使用这个。我相信真正需要的是一个公司对`CQRS`有需求，并创建一个允许公共和私有输入的开源应用程序。

## 事件溯源

`event sourcing`这个`crate`创建了一套标准的命令、聚合和事件。然而，其使用事件的方式与其他模型不同。`event sourcing`可以使用（并且我们将使用）`Event Store`数据库在底层存储我们所有的写入。`Event Store`数据库是一个开源数据库，可以支持每秒 15,000 次写入和 50,000 次读取。这将使我们的应用程序拥有可观的吞吐量，并且只有在我们必须读取事件然后处理事件时才需要担心瓶颈。该数据库是为流数据设计的，因此它非常适合事件溯源（[Event Store 官网](https://eventstore.org/)）。

### 在我们的应用中实现

这个示例应用程序中的代码将被设计为在 `retrieval_svc` 中运行，具体是在我们的 `/comment/add` 端点中。目前，这个端点是通过一个标准的 HTTP 命令调用的，该命令会调用我们的数据库并保存一条评论。这目前没有添加任何额外的业务功能，但现在可以想象其他副作用，比如调用通知服务器以告知某人他们的视频有新评论。

选择评论添加功能作为示例的另一个原因是，它是我们一个可能面临高流量的端点。因此，我们希望将其与最终一致性关联起来。EC（最终一致性）告诉我们，应用最终会变得正确并包含正确的数据。我们之所以能够做到这一点，是因为我们使用了事件存储。对事件的实际处理将通过监控事件存储流来完成，这允许我们在事件被存储到数据库之前就向用户返回响应。图 5-5 说明了我们应用程序的流程。

![../images/481443_1_En_5_Chapter/481443_1_En_5_Fig5_HTML.jpg](img/481443_1_En_5_Fig5_HTML.jpg)

图 5-5: 我们应用程序的流程

实现快速响应的关键在于，即使在控制器返回给用户之后，我们仍能继续处理。这使我们能够快速响应，向用户确认已收到他们的评论，但此时评论实际上尚未持久化，因此请确保在返回之前完成所有必要的验证。如果你在收到确认后发送了一条删除指令，事件流的魅力在于它会被排队，并在之后被简单地处理，因此你无需担心一个事件是否发生在另一个之前。这完全是一个顺序处理的问题。

### 注意事项

由于最终一致性的本质，至关重要的是，你只应在事务性状态无关紧要的场景下使用它。例如，在购物车中，你不应确认购买已完成，直到购买实际完成且信用卡确认成功。然而，我认为在许多交易中，我们并不需要这种绝对级别的控制。像调节温度或开关灯这样的功能，可以成为 EC 发挥出色作用的事件。在现实世界中，当然，这不是花费几分钟，而可能最多几秒，通常是微秒级，但如果你曾经使用过数据库，你就知道 CRUD 交互中最耗时的部分之一是数据库持久化。

关于我们使用最终一致性的另一个思考是，当你使用 GraphQL 订阅时，它能很好地契合。由于你可能希望在命令被完全处理并存储到数据库后得到确认，因此可以为用户添加一个订阅事件。通过订阅，我们可以通过套接字获得变更通知。在我们开灯的例子中，你可以请求开灯并立即得到一个回调，然后在你实际显示灯已开启的代码部分，它会向你的应用发送一个套接字请求，通知你操作成功。接着，你的应用可以相应地反映变化。这为你的应用程序带来了低延迟的良好对称性。

当然，对我来说，最好的学习方法之一就是实践，那么让我们来实现这个应用程序。

### 设置我们的环境

让我们开始吧；首先，我们提到我们使用 Event Store 作为流数据库来存储事件。就像我们的其他服务一样，我们将使用 docker 来安装它。我们现在已经做过几次了，所以你应该已经掌握了方法。在清单 5-1 中，我们获取用于本地安装的 eventstore。

```bash
docker pull eventstore/eventstore
docker run --name eventstore-node -it -p 2113:2113 -p 1113:1113 eventstore/eventstore
```

清单 5-1: 拉取并安装我们的事件流，命名为 `eventstore-node`

我们的 Event Store 将被命名为 `eventstore-node`，并会为我们暴露两个端口。`1113` 端口将用于启动并连接到我们的事件存储消费者。`2113` 端点将用于将我们的事件存储到 `eventstream` 中，同时也将用作 Web 应用程序的端口。说到 Web 应用，在运行 docker 镜像时，打开可以浏览数据的 Web 浏览器。你可以在 `http://localhost:2113` 启动应用程序；默认的管理员账户用户名是 `admin`，密码是 `changeit`。请注意，在重启 docker 或你的计算机后，你需要运行 `docker start eventstore-node` 来重新启动事件存储。

### Cargo 更新

让我们打开你的 `retrieval_svc` 应用程序；这是我们将要更新以使用 CQRS 的微服务。我们打算将 `event sourcing` crate 添加到应用程序中。在清单 `5-2` 中，我们将添加 `event sourcing` 和 `event sourcing-derive` crate。

```
event sourcing = { version = "0.1.5", features = ["orgeventstore"], git = "https://github.com/nusairat/eventsourcing.git" }
event sourcing-derive = "0.1.3"
## 用于事件存储数据库
eventstore = "0.7.4"
清单 5-2: 添加 event sourcing crates；这将位于 Cargo.toml 文件中
```

我在这里使用了我自己的分支，因为我需要添加在与 `orgeventstore` 通信时进行用户身份验证的功能。到你读到这篇文章时，这可能就不再必要了，因为那时所有者可能已经更新了它。你还会注意到我们激活了 `orgeventstore` 特性。CQRS 模式要求我们将事件存储在一个中间存储中，然后再进行处理；这就是写存储，它将被用于写入 Eventstore 流数据库。让我们开始编码吧。

### 创建我们的 CQRS 对象

首先，我们将从创建必要的命令和事件对象开始。命令和事件是驱动 CQRS 系统保存到数据库的核心。评论由三个部分组成：

*   `id` – 标识唯一评论的 UUID。
*   `body` – 实际的评论文本。
*   `media_item_id` – 评论所引用的视频或图片。

理想情况下，我们还会有一个用户，但在我们的想象世界中，所有评论都是匿名的。我们将为这个功能实现两个操作：

*   添加 – 向数据库添加一条评论
*   删除 – 从数据库删除一条评论

这两者都需要一个命令和一个相应的事件。此外，我们希望通过枚举将特定类型的所有 CQRS 命令和事件分组在一起。因此，我们将创建两个枚举 `CommentCommand` 和 `CommentEvent`，它们将分别包含用于添加和删除的条目。

### 命令与事件

在清单 `5-3` 中，我们为添加和删除评论定义了 `CommentCommand` 和 `CommentEvent`。

*   ① 导入宏和 CQRS 特性所需的包。
*   ② 我们的枚举，包含了所有不同的事件。
*   ③ 添加宏来定义这些事件类型，并为事件定义一个来源。同时定义了一个 `event_source`，你可以将其设置为唯一的值，通常反映你的 git 提交记录。
*   ④ 我们的 `CommentAdded` 事件。

```rust
use uuid::Uuid;
use event_sourcing::prelude::*; ①
use event_sourcing::Result;
use event_sourcing::eventstore::EventStore;
use serde_derive::{Serialize, Deserialize};
use crate::database::PgPooled;

const DOMAIN_VERSION: &str = "1.0";

pub enum CommentCommand { ②
    AddComment { body: String, media_item_id: Option<Uuid> },
    DeleteComment { id: Uuid }
}

#[derive(Serialize, Deserialize, Debug, Clone, Event)]
#[event_type_version(DOMAIN_VERSION)] ③
#[event_source("events://iot-rust/comment")]
pub enum CommentEvent {
    CommentAdded { id: Uuid, body: String, media_item_id: Option<Uuid> }, ④
    CommentDeleted { id: Uuid }
}
```

清单 `5-3`: 添加事件溯源命令和事件；这将位于文件 `src/domain.rs` 中

这段代码中有几点值得注意。首先你会注意到，虽然每个事件都是一个 `struct`，但它们是定义在一个 `enum` 中的 `struct`。这主要是为了允许更简洁的处理和减少样板代码。另外回想一下，我之前提到过，命令应该用现在时的动词标记，事件应该用过去时的动词标记。你可以看到我们这里 "Add" 和 "Delete" 是现在时动词，而 "Added" 和 "Deleted" 是过去时动词。

我们也将所有评论事件分组在一起；如果我们有其他类型的事件，可以创建一个 `MediaData` 枚举来分组所有媒体数据的更改。这在最初看起来可能有点令人困惑，但当我们进入聚合阶段时，它会使处理变得更容易。

在编写了相当多的 CQRS 之后，我在将命令与事件关联时遇到了两种相当常见的模式：

1.  命令 → 事件 直接关联 – 一对一比例模式。就像在我们的系统中，每个命令将精确地产生一个事件来处理该命令。
2.  命令 → 多个事件 – 并非所有系统都创建一个命令对应一个事件；在这种模式下，你的命令可能触发多个事件。对于这个特定任务我们没有这样做，但一个评论可能触发数据库添加操作，同时也可能触发通知发送给原帖作者告知有评论发布。你会希望将这些视为两个不同的事件。

但具体走哪条路线完全取决于我们在聚合器中的决定。

### 聚合器

CQRS 中的聚合器负责将命令转换为事件阶段。在我们的 `event_sourcing` 包中，它是一个我们将为评论实现的 trait（特性）。该特性在包中被定义为具有清单 `5-4` 中列出的这些函数。

```rust
pub trait Aggregate {
    type Event: Event;
    type Command;
    type State: AggregateState + Clone;

    fn apply_event(state: &Self::State, evt: Self::Event) -> Result<Self::State>;
    fn handle_command(state: &Self::State, cmd: Self::Command) -> Result<Vec<Self::Event>>;
    fn apply_all(state: &Self::State, evts: &[Self::Event]) -> Result<Self::State>;
}
```

清单 `5-4`: `Aggregate` 特性。这在事件溯源源码中定义

在这里你定义了 `Event`、`Command` 和 `State`。命令和事件我们已经讨论过，状态我们只是简单提及。状态是事件的当前状态。它在过程中被使用和修改，可用于了解上次添加评论时发生了什么。`apply_event` 会将事件应用到当前状态，产生一个新状态；这在重新记录发生的事情时被调用。`handle_command` 将根据一个命令产生 0 到多个事件。而 `apply_all` 会在包上重新应用所有事件。在我们的应用程序中，我们计划为每个命令只创建一个事件；但是，我们在清单 `5-5` 中定义了这些。

*   ① `CommentState` 是我们定义状态的 `struct`；它应该包括来自命令和事件的属性。
*   ② `AggregateState` 是来自 `event_sourcing` 的一个特性，在每个状态下产生一个序列号加一的新状态。
*   ③ `CommentAggregate` 是一个没有属性的聚合，它实现了我们之前提到的 `Aggregate` 特性。
*   ④ 我们定义 `Event`、`Command` 和 `State` 来匹配我们早期创建的 `CommentEvent`、`CommentCommand` 和 `CommentState`。这些将是事件。
*   ⑤ `apply_event` 方法；我们暂时不实现这个。
*   ⑥ `handle_comand` 将处理我们创建的命令。
*   ⑦ 命令上的一个 `into`，用于将命令转换为我们创建的事件。


```rust
#[derive(Debug, Clone)]
pub struct CommentState { // ①
    pub body: String,
    pub media_item_id: Option<Uuid>,
    pub generation: u64
}

impl AggregateState for CommentState { // ②
    fn generation(&self) -> u64 {
        self.generation
    }
}

pub struct CommentAggregate;

impl Aggregate for CommentAggregate { // ③
    type Event = CommentEvent; // ④
    type Command = CommentCommand;
    type State = CommentState;

    // 应用事件到状态，产生新状态。
    fn apply_event(state: &Self::State, event: &Self::Event) -> Result<Self::State> { // ⑤
        info!("Apply event");
        // 需要在状态本身上实现该事件
        unimplemented!()
    }

    /// 2. 处理命令，产生一个可能用于发布的出站事件向量。
    fn handle_command(_state: &Self::State, cmd: &Self::Command) -> Result<Vec<Self::Event>> { // ⑥
        info!("Handle Command");
        // 验证
        // 仅当验证通过时才返回相应的事件
        Ok(vec![cmd.into()]) // ⑦
    }
}
```

清单 5-5：我们应用程序的聚合器和状态；这将位于文件 `src/domain.rs` 中。

这里还有一些值得深入探讨的地方，在 `handle_command` 内部，我们可以添加验证器和转换器（如果需要）将命令转换为事件。由于我们依赖客户端的验证（这是由我们自己掌控的），我们这里不会定义任何验证器。第二部分是 `into`；当你在一个 `struct` 上定义 `From` 特性时，这个方法实际上会被派生出来。该特性方法将接收其 `Self` 类型，并返回另一个预定义的、已转换的 `struct`。我们将在清单 5-6 中使用这个来从枚举命令创建枚举事件。

*   ① 为 `CommentEvent` 在 `CommentCommand` 上实现 `From` 特性。
*   ② 唯一需要实现的函数是 `from`。
*   ③ 匹配 `AddComment`。
*   ④ 这里是我们为事件创建 `Uuid` 的地方。
*   ⑤ 匹配 `DeleteComment`，创建一个 `CommentDeleted` 事件。

```rust
// 用于从一种类型转换到另一种类型
impl From<&CommentCommand> for CommentEvent { // ①
    fn from(source: &CommentCommand) -> Self { // ②
        match source {
            CommentCommand::AddComment{body, media_item_id} => { // ③
                CommentEvent::CommentAdded{
                    id: Uuid::new_v4(), // ④
                    body: body.to_string(),
                    media_item_id: *media_item_id
                }
            },
            CommentCommand::DeleteComment { id } => CommentEvent::CommentDeleted { id: *id } // ⑤
        }
    }
}
```

清单 5-6：在 `CommentCommand` 上实现 `From` 特性；这将位于文件 `src/domain.rs` 中。

## 调度器

现在我们有了命令、事件、状态和聚合；将其全部联系起来所需的最后一块是调度器。调度器或其他 CQRS 框架中的路由器将负责接收事件并将其移过系统，调度的输出是一个 `CloudEvent`。我们在列表 5-7 中定义了该事件。

```rust
pub trait Dispatcher {
    type Command;
    type Event: Event;
    type State: AggregateState;
    type Aggregate: Aggregate;
    fn dispatch(
        state: &Self::State,
        cmd: Self::Command,
        store: &impl EventStore,
        stream: &str,
    ) -> Vec>;
}
```

列表 5-7：`Dispatcher` 特质；这在事件溯源源码中定义。

这是一个用户可以根据其实现定义的特质。幸运的是，这个框架会钩入事件存储（`Event Store`）；我们将使用 `derive` 宏来创建调度器，这会告诉调度器使用哪个聚合。在列表 5-8 中，我们使用 `CommentAggregate` 定义了我们的调度器。

```rust
#[derive(Dispatcher)]
#[aggregate(CommentAggregate)]
pub struct CommentDispatcher;
```

列表 5-8：`CommentDispatcher` 的实现；这将位于文件 `src/domain.rs` 中。

### 调用我们的命令端点

此时，我们已经为 CQRS 创建了所有使其功能化所需的内容，但是，要在我们的应用程序中使其工作，还剩下两个步骤。第一个也是最明显的是用我们的命令调用调度器。这将需要我们做几件事；第一个也是最明显的是创建命令本身并使其被调度。第二个不那么明显的是创建状态；这将定义初始状态，尽管对于评论来说，目前它们是累加的。如果我们添加了一个修改操作，我们会使用 UUID 来跟踪并知道之前的状态是什么。这在跟踪添加与更新时很有用，或者如果你想根据之前的属性执行不同的功能。我主要用它来跟踪状态并确定状态从一个状态移动到另一个状态时的差异。

我们将通过 GraphQL mutation 来调用事件，而不是 RESTful 端点，因此代码将取代我们在上一章创建的 `graphql/context/add_comment`，并现在调用我们自己的 CQRS 版本。

但首先，我们需要对 `Mutations` 结构本身进行一些修改；它需要一个对 `OrgEventStore` 的引用，以便我们可以将命令传递给事件流。我们需要在 `http.rs` 和 `schema.rs` 中各做一处修改；我们将把这两处都列在列表 5-9 中。

1.  将事件存储用户名、密码、主机和端口传递给函数；这将从我们之前使用的命令参数模块派生。
2.  从给定变量创建 `OrgEventStore` 结构。
3.  将该变量传递给我们的 mutations。


### 处理事件流

至此，我们已经将数据提交到事件流；我们可以验证它是否存在；现在让我们来处理它。开箱即用的 `event sourcing` 包不包含事件处理器。这在此级别的项目中很常见，但更成熟的 CQRS 系统确实包含。但这也正是我们要写入事件存储的原因，它提供了相当多的钩子，我们可以创建这些钩子来处理存储的事件。我们将讨论如何创建一个结构体来实际处理事件，以及如何构建框架来订阅我们之前为评论创建的流。我还将向你们展示这些操作是如何异步处理的，以便在我们的应用程序运行时允许持续处理。由于我们执行的是异步操作，我们将需要确保将 `tokio` 导入到我们的 `Cargo.toml` 中，如列表 5-12 所示。

```rust
tokio = { version = "0.2.17", features = [ "full" ] }
futures = "0.3"
async-std = "1.5"
```

**列表 5-12**
使用 `tokio` 依赖项；此内容将位于文件 `Cargo.toml` 中

⑦ 将为对象创建的 UUID 返回给变更操作。然后调用者可以使用此 UUID 在评论保存后对其执行订阅、查询等操作。

```rust
#[cfg(feature = "cqrs")]
pub fn start(
    server: &str, port: u16, auth_server: &str, database_url: &str, event_store_host: &str, event_store_port: u16, ①
    event_store_user: String, event_store_pass: String) {
    use juniper_iron::{GraphQLHandler, GraphiQLHandler, PlaygroundHandler};
    use juniper::{EmptyMutation, FieldResult};
    use crate::graphql::context::{Context, context_factory, Root, Mutations};
    use event_sourcing::eventstore::OrgEventStore;
    // mounts the router to the
    let mut mount = Mount::new();
    // Api Routes we will setup and support
    let router = create_routes();
    mount.mount("/api", router);
    // need to pass in the endpoint we want in the mount below
    // no subscription URL
    let playground = PlaygroundHandler::new("/graph");
    // Setup for Org EventStore
    let event_store = OrgEventStore::new_with_auth(event_store_host, event_store_port, ②
        event_store_user, event_store_pass);
    let graphql_endpoint = GraphQLHandler::new(
        context_factory, Root,
        Mutations{org_event_store: event_store} ③
    );
}
```

**列表 5-9**
实例化 `OrgEventStore` 并将其传递给 mutations，位于文件 `src/http.rs` 中。

现在，在列表 5-10 中，让我们更新 `Mutation` 结构以包含 `OrgEventStruct`。

```rust
#[cfg(feature = "cqrs")]
pub struct Mutations {
    pub org_event_store: event_sourcing::eventstore::OrgEventStore
}
```

**列表 5-10**
实例化 `OrgEventStore` 并将其传递给 mutations，位于文件 `src/graphql/context.rs` 中。

最后，让我们在列表 5-11 中更新 `add_comment`，它将获取传入的 mutation 数据，创建一个命令并执行调度器，该调度器会将其添加到事件流中。

1.  为调度器添加特质。

2.  还加载我们将用于定义事件目标的 `OrgEventStore`。

3.  定义我们的 `AddComment` 命令。

4.  我们为评论初始化的状态。

5.  运行 `Dispatcher`，传入我们的状态、命令、存储和存储评论的流名称。

6.  获取调度器的返回值，即事件，并检索我们为其创建的 id，以便我们可以将创建的 ID 返回给用户。

```rust
#[cfg(feature = "cqrs")]
fn add_comment(mutations: &Mutations, context: &Context, media_item_id: Uuid, body: String) -> Uuid {
    comment_add(&mutations.org_event_store, media_item_id, body.as_str())
}
use crate::domain::{CommentCommand, CommentState, CommentDispatcher, CommentEvent};
use crate::models::health_check::HealthData;
// 通过 CQRS 发送
pub fn comment_add(eventstore: &OrgEventStore, media_id: Uuid, comment: &str) -> Uuid {
    use uuid::Uuid;
    // dispatcher trait
    use event sourcing::Dispatcher; ①
    // 用于事件溯源
    use event sourcing::eventstore::OrgEventStore; ②
    // 创建你想要执行的命令
    let command = CommentCommand::AddComment { ③
        body: comment.to_string(),
        media_item_id: Some(media_id),
    };
    // 我们的状态，初始状态，聚合体应该发出这个。
    // 这是返回的状态，应该用于后续的调用
    let state = CommentState { ④
        body: "".to_string(),
        media_item_id: None,
        generation: 0
    };
    // 成功调用将返回事件
    debug!("Dispatch ...");
    let res =  CommentDispatcher::dispatch(&state, &command, eventstore.clone(), crate::cqrs::STREAM_ID.clone()); ⑤
    let data = &res[0].as_ref().unwrap().data; ⑥
    let id = data.get("CommentAdded").unwrap().get("id").unwrap();
    let uuid_created = match id {
        serde_json::Value::String(st) => {
            Some(Uuid::parse_str(st).unwrap())
        },
        _ => { None }
    };
    uuid_created.unwrap() ⑦
}
```

**列表 5-11**
`media_add` iron 请求；此内容将位于文件 `src/graphql/context.rs` 中

第 6 点很关键；你会注意到我们使用的最后一个参数是一个常量；它在另一个模块中设置，我们稍后会讲到。只需知道存储的值是 `my_comment`；这是流的名称，知道这个名字稍后会变得很重要。我们将使用持久化流，因此流数据将在重启期间被保存。我们稍后将再次使用此名称来检索流，以及在事件存储网站上查看流时使用。

第 7 点，如果你不熟悉 Rust，会有点混乱，原因是应用程序返回的是 `CloudEvent`，但我们真正感兴趣的数据位于埋藏在其中的向量中的事件里（记住命令可以返回 0 到多个事件）。

此时，请运行应用程序并针对评论发出一个示例请求。你将使用你在清单 4-11 中编写的变更代码来写出一个评论。你将获得一个返回的 UUID。

此外，我们可以在流本身中查看评论。当你启动 `eventstore` 时，你在 `2113` 端口暴露了一个 Web 端口。如果你访问 `http://localhost:2113/`，系统将要求你使用事件存储的通用用户名和密码进行登录，它们分别是 `admin` 和 `changeit`。登录后，点击顶部的 `Stream Browser`；你将看到一个类似于图 5-6 的图像。

![../images/481443_1_En_5_Chapter/481443_1_En_5_Fig6_HTML.jpg](img/481443_1_En_5_Fig6_HTML.jpg)
**图 5-6 事件存储浏览器流**

我们使用的是持久化流，如果我们已经向其中添加了内容，你应该在 `Recently Changed Streams` 下看到我们的流名称。点击名称 `my_comment` 以获取所有流的详细列表；如果你已经运行了几次，它应该如图 5-7 所示。

![../images/481443_1_En_5_Chapter/481443_1_En_5_Fig7_HTML.jpg](img/481443_1_En_5_Fig7_HTML.jpg)
**图 5-7 `my_comment` 的流列表**

最后，如果你点击其中一个流名称，你将看到传递到流中的数据，如图 5-8 所示。检查数据对于调试或监控很有用。

![../images/481443_1_En_5_Chapter/481443_1_En_5_Fig8_HTML.jpg](img/481443_1_En_5_Fig8_HTML.jpg)
**图 5-8 一个流事件的详细信息**

### 创建执行器

首先是我称之为 `Executor` 的东西；这是处理 `CommentAdded` 事件的实际业务逻辑发生的地方。这套逻辑对 `eventstore` 甚至 CQRS 系统都一无所知。我们将为 `CommentEvent` 创建一个带有 `run` 方法的 trait，当任何人调用它时，它将执行对评论的添加操作。在清单 5-13 中，我们有该代码。

- ① 我们的执行器 trait；它被设计为通用的，以便我们后续的处理器可以在任何实现此 trait 的枚举上 `run`。
- ② 针对 `CommentAdded` 事件的实现。
- ③ 执行实际工作的函数；这将把枚举转换到我们的数据存储中并存储它。
- ④ 将数据保存到数据库。

```rust
pub trait Executor { ①
    fn run(&self, pool: &PgPooled) -> bool;
}
impl Executor for CommentEvent {
    fn run(&self, pool: &PgPooled) -> bool {
        debug!("Execute our comment {:?}", &self);
        match &self {
            CommentEvent::CommentAdded{ id, body, media_item_id }=> { ②
                comment_add(id, body, media_item_id, pool)
            },
            _ => false
        }
    }
}
fn comment_add(id: &Uuid, body: &String, media_item_id: &Option, pool: &PgPooled) -> bool { ③
    use std::{thread, time};
    use crate::models::comment::Comment;;
    info!("Execute our add Comment '{}' / {:?}", body, media_item_id);
    info!("----> {}", id);
    // TODO 存储评论数据
    Comment::add(pool, media_item_id.unwrap(), body.to_string()) > 0 ④
}
```
*清单 5-13 执行器 trait 及其实现；此内容将位于文件 `src/domain.rs` 中*

目前这个函数没有与我们的数据库交互；你可以添加这部分，或者你会在主代码中找到它。我添加了一个临时的 5 秒延迟，这样我们就可以在代码中查看响应被处理的顺序。现在我们已经编写了用于处理我们的事件的执行器，让我们看看它在哪里被调用。

### 订阅流监控器

现在我们有了执行器，仍然需要从事件流中检索数据。这部分代码与是否使用 `event sourcing` 无关，您可以将它用于任何希望与 EventStore 数据库交互的应用程序。我们将编写一个消费者，它可以检索特定消息队列中的事件并进行处理。当从队列中检索到一个项目时，返回的数据不仅是事件本身，还包括关于事件的元数据，例如它何时被添加、属于哪个流、接收顺序等等。

创建它将需要三个步骤，并且我们将按照代码执行流程的相反顺序进行：

1.  创建我们的订阅处理器；它将监控 `my_comment` 流是否有新数据；当接收到数据时，它将检索数据并对我们刚刚创建的 `Executor` 执行相应的操作。
2.  创建与事件存储的连接；这组代码将创建一个连接并将其传递给订阅进行监控。
3.  在我们的主模块中，我们将配置 `http` 运行器来同时运行 `http` 服务和 `cqrs` 服务，因为我们需要两者都运行才能使我们的应用程序工作。

#### 读取连接流

从读取连接流开始，我们将首先创建持久连接，然后连接到它。如果连接已经存在，第一步是可选的，但拥有它似乎没有坏处。之后，我们将检索流数据，获取事件并将其转换为 `CommentEvent`，然后调用我们的执行器。在清单 5-14 中，我们有订阅函数。

-   ① 使用执行器 trait，允许我们运行接收到的结构体。
-   ② 创建持久连接流 `my_comment`。
-   ③ 订阅该流，返回一个读取器和写入器。读取器将读取事件，而写入器将用于确认事件已被读取。
-   ④ 开始我们读取流的循环。
-   ⑤ 从流中检索下一个可用事件。
-   ⑥ 将事件转换为 `JSON`，然后我们将该 `JSON` 反序列化为一个结构体。
-   ⑦ 运行我们在清单 5-13 中创建的执行器。

```rust
// Constants
pub const STREAM_ID: &str = "my_comment";
const GROUP_NAME: &str = "server_group";
async fn subscription(connection: &Connection, database_url: &str)
-> Result> {
    use crate::domain::Executor; ①
    info!("Start Subscription ...");
    // Can do programmatically or create here
    let _ = connection ②
        .create_persistent_subscription(STREAM_ID.clone(), GROUP_NAME)
        .execute()
        .await?;
    let (mut sub_read, mut sub_write) = connection ③
        .connect_persistent_subscription(STREAM_ID.clone(), GROUP_NAME)
        .execute();
    // Database Connection
    let pool = establish_conn(database_url);
    // Iterate over to send the event
    while let Some(event) = sub_read.read_next().await { ④
        let originalEvent = event.inner.get_original_event(); ⑤
        let mut data: crate::domain::CommentEvent = originalEvent.as_json().unwrap(); ⑥
        info!("Data From Stream >> {:?}", data);
        data.run(&pool); ⑦
        sub_write.ack_event(event).await;
    }
    Ok(())
}
```
*清单 5-14 创建与流的异步连接并处理针对它的任何消息；这将位于文件 `src/cqrs.rs` 中*

此订阅仅处理 `my_comment` 上的事件；如果我们有更多的事件需要监控，就必须为每个事件创建更多的订阅调用，尽管在那种情况下，我们可以创建一个更通用的方法来接收流参数。

## 创建到流的连接

接下来在清单 5-15 中，我们将创建一个到 `EventStore` 服务器的单节点连接，并传入我们的订阅流。

- ① 将 `URL` 转换为 `SocketAddr`。
- ② 创建单节点连接。
- ③ 调用订阅异步函数，等待其处理。

```rust
#[tokio::main]
pub async fn start(database_url: &str, host: &str, port: u16) {
    use std::net::ToSocketAddrs;
    let url = format!("{}:{}", host, port);
    debug!("Connect to : {:?} and database : {:?}", url, database_url);
    info!("ES Connect :: {:?}", url);
    // Create socket address.
    let endpoint = url.to_socket_addrs().unwrap().next().unwrap(); ①
    // start up our connector
    let connection = Connection::builder() ②
        .single_node_connection(endpoint)
        .await;
    // Subscription
    subscription(&connection, database_url).await; ③
}
```

**清单 5-15**

创建到服务器的订阅连接；这将位于文件 `src/cqrs.rs` 中

## 启动 CQRS 监控服务

最后，我们需要启动这个对事件存储的监控。这不是一个服务器，而是一个将监控 `CQRS` 的异步进程；此外，您还必须启动我们之前创建的 `http` 服务器。需要注意几个方面，我们在 `http` 和 `cqrs` 监控器中都使用了像事件存储主机这样的变量名（一个用于发送，一个用于接收）。我们必须克隆它们。我们还为每个运行创建了线程。这将允许我们在清单 5-16 中运行并启动这两个部分。

```rust
#[cfg(feature = "cqrs")]
fn run_http(app: Application) {
    use std::thread;
    let server = app.server;
    let port = app.port;
    let auth_server = app.auth_server;
    let database = app.database.clone();
    let es_host = app.event_store_host.clone();
    let es_port = app.event_store_port;
    let es_user = app.event_store_user;
    let es_pass = app.event_store_pass;
    let es_web_port = app.event_store_web_port;
    // For CQRS call
    let es_host_cq = app.event_store_host;
    let es_port_cq = app.event_store_port;
    let db = app.database.clone();
    let mut children = vec![];
    children.push(thread::spawn(move || {
        info!("Starting up application");
        http::start(server.as_str(), port, auth_server.as_str(), database.as_str(),
                    es_host.as_str(), es_web_port.clone(),
                    es_user, es_pass);
    }));
    children.push(thread::spawn(move || {
        info!("Starting up CQRS");
        cqrs::start(db.as_str(),es_host_cq.as_str(), es_port_cq);
    }));
    // Now join execute
    for child in children {
        // Wait for the thread to finish. Returns a result.
        let _ = child.join();
    }
}
```

**清单 5-16**

用于启动 `HTTP` 和 `EventStore` 监控器的启动器；这将位于文件 `src/main.rs` 中

## 运行全部

此时，您可以启动演示，运行应用程序，然后向应用程序发送一个 `GraphQL` 调用；您将注意到类似于清单 5-17 的输出。从输出中得到的一个重要启示是，您会注意到即使在我们返回给客户端之后，我们仍然在处理，这正是最终一致性的美妙之处。

```
INFO  cqrs > Start it up!
START!
INFO  cqrs::http > Start Server on localhost:8888
INFO  eventstore::internal::driver > Connection established: 7ede7b5c-7e87-45e6-8c9a-cb235f11e2c8 on V6([::1]:1113).
INFO  eventstore::internal::driver > Connection identified: 7ede7b5c-7e87-45e6-8c9a-cb235f11e2c8 on V6([::1]:1113).
INFO  eventstore::internal::operations > Persistent subscription connection [37d9416e-8cf1-4b9d-960a-5cd3984bb002] is confirmed
COMMENTADD!
INFO  cqrs::domain                     > Handle Command
HERE2 >> CommentAdded { id: cfd879ab-7fc3-47ae-9e18-e9610a431409, body: "Our generic comment needs to be fed in", media_item_id: Some(fdf222ba-7de4-45b8-b5e2-dcdf69d986f4) }
ITS A STRING!
INFO  cqrs::http                       > ID value :: Some(cfd879ab-7fc3-47ae-9e18-e9610a431409)
INFO  cqrs::http                       > Return to Client :: {"uuid": "cfd879ab-7fc3-47ae-9e18-e9610a431409"}
INFO  cqrs::domain                     > Execute our add Comment 'Our generic comment needs to be fed in' / Some(fdf222ba-7de4-45b8-b5e2-dcdf69d986f4)
INFO  cqrs::domain                     > ----> cfd879ab-7fc3-47ae-9e18-e9610a431409
```

**清单 5-17**

这是我们代码运行的输出概貌

我们实现了一个基本的 `CQRS` 模式，希望能为最终用户创建更流畅、更快速的评论添加和删除操作。

## Cap'n Proto

# 本章第二部分

本章第二部分将讨论我们的“极其快速的数据交换格式和基于能力的 RPC 系统”（Cap'n 中的“Cap”来自基于能力的 ACL）。^(⁵) 这是另一项已出现一段时间，但仅在近 3-5 年才真正流行起来的技术。考虑到它们的用途，这是合理的。`Cap'n Proto` 在结构和功能上受到协议缓冲区（`Protobuf`）的启发并与之相似，后者用于结构化数据的序列化和反序列化，并高效地执行此任务，意味着速度和内存使用。协议缓冲区最初是为了系统间数据交换而创建的。`Protobufs` 由 `Google` 在 2001 年首次创建，并于 2008 年首次公开发布。这使得 `Google` 能够在系统间存储和传输结构化数据。他们特别使用远程过程调用（`RPC`）作为系统间的通信机制。所有这些都是为了实现系统间的快速速度和低延迟。

它们的出现是为了取代 `XML` 作为系统间的消息数据（记住这是 2001 年），但今天它也被用作 `JSON` 的替代品。使用 `XML` 对于高度可扩展的系统来说一直是一项昂贵的操作，但它允许易于重现和验证的结构。虽然 `JSON` 逐渐取代了 `XML`，但尽管比 `XML` 更紧凑，它在性能方面仍然存在一些缺陷。仍然存在很大的序列化/反序列化成本。此外，`JSON` 的优点是它不需要是结构化数据，但这可能也是一个缺点。`Cap'n Proto` 和 `Protobufs` 都允许使用结构化数据，并且序列化和反序列化速度也快得多。两者都传递和创建 `messages`；消息不仅可以定义数据，还可以定义要执行的端点的结构。一旦创建了消息，它们就会被序列化成非自描述的二进制结构，这意味着如果没有格式转换，仅通过查看你无法知道结构中的内容。这确实使其更安全一些，但也可能使调试更困难，因为你无法直接观察传输的消息。

虽然 `Protobuf` 最初是用 `C++`编写的，但有针对其他语言的各种转换；鉴于 `Protobufs` 通过 `RPC` 或其他方式在服务之间传输数据的性质，这一点尤其需要。`Protobuf` 消息是以语言无关的方式编写的；在清单 5-18 中是一个健康检查消息的示例。

```
syntax = "proto2";
message Health {
required string uuid = 1;
required int64 timestamp = 2;
required string status = 3
optional string msg = 4;
}
Listing 5-18
Example of a simple Health message Google Protobuf
```

这里有几个重要的要点，当我们创建消息时，我们为每个属性定义类型。这是必要的，这样我们才知道如何将字节数据转换回来；另外，你会注意到后面的顺序号。这个数字用于定义字段的顺序；一个好的经验法则是始终保持增量顺序，以保持与旧消息的向后兼容性。因为如果你只是添加新字段，你仍然可以转换旧版本。正如我提到的，有各种各样的 `Protobuf` 实现；你可以在 `Protobuf` 的 GitHub 页面（[`https://github.com/protocolbuffers/protobuf`](https://github.com/protocolbuffers/protobuf)）上找到不同的实现。

## Cap'n Proto

对于我们的实现，我们不会使用 `Google` 的标准 `Protobuf`；我们将使用 `Cap'n Proto`，它是 `Protobuf` 的一个竞争者，但正如我所说的，在性质和结构上非常相似。这是一个最初由 `Kenton Varda` 设计的框架，他是协议缓冲区版本 2 的主要作者，并且是 `Sandstorm.io` 的财产，他是该公司的联合创始人之一。更酷的是，编码/解码步骤基本上不存在，使其更快、`CPU` 效率更高。`Cap'n Proto` 旨在利用 `CPU` 的运行方式，以尽可能优化数据创建。它使用小端字节序来创建固定宽度、固定偏移量和正确对齐的对象。任何没有固定大小的元素（如列表）都作为指针嵌入；然而，即使是这些也被优化为基于偏移且独立的。

正如你所料，所有这些都导致消息比你的 `JSON` 小得多，但此外，为了使其更小，还有一个 `Cap'n Proto` 压缩方案来删除所有零字节，使消息更小。在大多数测试中，这导致消息与 `Protobufs` 相同或更小（这也是我们使用 `Cap'n Proto` 的原因之一）。

一个小注释，前面的数据基于 `Cap'n Proto` 页面的文档。我还没有机会自己运行这些数据。

### Cap'n Proto 的优势

然而，这些并不是 `Cap'n Proto` 的唯一优势；`Cap'n Proto` 还有许多其他宣传的优势。你可以阅读文档以获取完整列表，但这里重点介绍几个：

*   增量读取 – 你可以在消息的所有内部对象被接收之前读取消息。这是因为对这些对象使用指针，而不是顺序读取。

*   单属性读取 – 你可以只读取一个属性而无需解析所有属性；这是因为属性具有固定的顺序和大小。

*   内存映射 – 你可以在内存中读取所有属性，而无需操作系统访问它。

*   跨语言支持 – `Cap'n Proto` 支持多种语言，这意味着它是应用程序之间通信的完美资源。

*   进程间消息传递 – 你可以通过同一台机器上运行的多个进程之间的内存共享消息，这意味着没有 `CPU` 成本。

*   内存分配 – `Cap'n Proto` 使用“竞技场”或“区域”样式的分配，以避免 `Protobuf` 遇到的内存分配拖慢系统的问题。

*   更小 – 代码生成和库在 `Cap'n` 中都比在 `Protobuf` 中更小。

*   `RPC` – `RPC` 允许在请求返回服务器之前就返回调用结果。他们称此为时间旅行 `RPC`。

如果你对 `Cap'n Proto` 还有更多疑问，请查看他们的站点 [`https://capnproto.org/`](https://capnproto.org/) 上的文档以获得更深入的了解。

### Cap’n Proto `RPC`

虽然我们可以通过任何机制传输 `Cap’n Proto` 和 `Protobuf` 消息，但其用于向其他子例程分发补丁的主要机制是通过 `RPC`。`RPC` 允许进程间通信，即使物理地址相同，也能与不同的虚拟地址通信。在 `REST` 兴起之前，`RPC` 曾经更为流行，是服务间通信的标准方式，通常表现为 `SOAP`（或 `XML-RPC`）。`RPC` 的工作原理是公开方法，只要至少一方实现了服务器端（当然，如果另一方没有实现，它只能作为客户端向该系统发送消息并接收响应），两个系统之间就可以进行通信。然而，使用 `SOAP` 传输消息数据（通常伴随 `XML`）变得很臃肿。存在额外的调用和处理，代码也更复杂。`REST` 提供了更简单、更小的有效载荷，减少了麻烦，但你也失去了在端点和有效载荷上创建可靠契约的许多能力。

`Cap’n Proto` 实现了四个不同的功能层级：

1.  使用 `promise` 和 `futures` 管道化来发起请求。

2.  恢复和保存，允许消息功能的持久性。这使你可以保存消息并返回一个令牌，之后你可以通过该令牌恢复该消息。

3.  多机交互。这允许你在 `Cap’n Proto` 容器之间进行三方交互。通过三方容器，机器 #1 可以调用机器 #2 并传递对机器 #3 的引用，而机器 #2 将能够获取该引用。

4.  这建立在第 2 层之上，但允许多台机器保证你所存储数据的完整性。这是许多分布式数据系统工作的基础；它强制所有数据指向相同的底层对象。这也使得更难以被入侵，因为如果你只访问了一台服务器，在不访问另一个容器的情况下，你将无法更改底层数据。

### Cap’n Proto for `Rust`

我之前提到过，`Protobuf` 和 `Cap’n Proto` 都有多种语言和框架支持；大多数主流语言至少实现了消息传递部分；幸运的是，`Rust` 有一个 `crate` 实现了消息传递和 `RPC`（注意，没有用于 `RPC` 的 `Java` 包）。我们将要使用的 `crate` 由 `David Renshaw` (`@dwrensha`) 开发，是一个功能相当完备的实现，代码中有一些很棒的示例。有些示例假设你对 `Cap’n Proto` 有很好的了解，所以希望在这里我们能通过一些更详细的解释，讲解如何在代码中实现它。

#### 在我们的应用中实现

我们的实现将替换我们之前编写的一个早期服务——健康检查。如果你还记得，之前的健康检查会向 `MQTT` 发送一个状态，然后我们获取该状态并转发给我们的数据库服务。在那个服务中，我们的 `MQ` 接收一个 `JSON`，将其转换为一个 `struct`，然后转发给下一个服务。

我们将调整我们为健康检查数据检索和存储到数据库所做的常规流程。之前我们执行的是从客户端到消息队列再到检索服务的常规流程，每一层之间传递 `JSON`。然而，以传统方式执行此操作不仅需要更多的处理（体现在大小上），而且我们的序列化和反序列化还会带来 `CPU` 成本。让我们看一下表 5-1 中使用 `JSON` 完成此操作与使用 `Cap’n Proto` 完成此操作在步骤上的差异。

表 5-1

`Cap’n Proto` 与 `JSON` 对比

| 区域 | `JSON` | `Cap’n Proto` |
| --- | --- | --- |
| 客户端 | 为健康检查创建 `struct`，然后序列化为 `JSON`。 | 为健康检查创建 `Cap’n Proto` 消息。 |

| 发送到 MQTT | 消息作为 JSON 发送。 | 消息作为 Cap’n Proto 发送。 |
| :--- | :--- | :--- |
| 从 MQTT 接收 | 接收到序列化为 JSON 的字节数组。 | 接收到创建 Proto 消息的字节数组（注：由于我们在此处不检查数据，因此不会序列化任何部分）。 |
| 发送到检索服务 | 通过 HTTP 请求发送到 `retrieval_svc`。 | 通过 RPC 发送到 `retrieval_svc`。 |
| 在检索服务中 | HTTP 端点被接收，序列化为 JSON。 | RPC 端点被接收。 |
| 保存到数据库 | JSON 被转换为 `struct`，并使用 `diesel` 保存到数据库。 | Proto 消息被转换为 `struct`，并保存到数据库。 |

前面的数据将作为本章我们构建内容的指南。为此，我们需要在三个微服务中添加 Cap’n Proto：

- `client` – 这将是我们通用的客户端，用于将健康数据发送到 MQ；此代码最终将用于我们的 Raspberry Pi。
- `mqtt_service` – 这将是 MQ 上的网关，用于接收客户端发送的健康数据，然后通过 RPC 将数据转发到 `retrieval_svc`。
- `retrieval_svc` – 这将通过 RPC 接收健康数据并存储到数据库；这是我们最后也是唯一的序列化步骤发生的地方。

### 安装 Cap’n Proto

无论你使用哪种 Rust 实现，它们都需要 Cap’n Proto C++ 二进制文件。`capnp` 构建器需要这些二进制文件来生成消息的源代码。这有助于使消息在应用程序之间具有通用性。有多种方法可以安装二进制文件；如果你使用的是 Mac，可以使用 `brew install capnp`；如果不是，请访问 [`https://capnproto.org/install.html`](https://capnproto.org/install.html) 并按照针对你系统的各种说明进行操作，包括下载用于安装的 git 二进制文件。

此外，让我们获取我们将用于此应用程序的所有 `capnp` Rust 库。我们不仅需要安装 `capnp` crate，还需要安装一些我们稍后将使用的辅助 crate。在代码清单 5-19 中，列出了这些 crate 及其用途。

- ① 这是主要的 `capnp` crate，将用于所有消息的构建和操作。
- ② 这两个 trait 用于将枚举数字操作为我们标准的 Rust `structs`。
- ③ 这些用于 `capnp` RPC `structs`；我们将在本章后面用到它们，用于通过 RPC 通信 `capnp` 消息。

```toml
# CANPNP
capnp = "0.9.4" ①
# For the Derive for the Enumerations
enum-primitive-derive = "0.1.2" ②
num-traits = "0.2"
# Canpn RC
capnp-rpc = "0.9.0" ③
tokio = "0.1.18"
futures = "0.1.25"
```

*代码清单 5-19*
Cap’n Proto 所需的 crate 示例；这将位于文件 `Cargo.toml` 中

### 定义消息

现在你已经安装了 Cap'n Proto，让我们开始创建我们的健康数据消息。我们可以使用之前创建的健康数据 JSON 作为起点，来反映我们将要创建的消息。在清单 5-20 中，是我们上一章创建的 JSON。

```json
{
    "uuid": "9cf81814-1df0-49ca-9bac-0b32283eb29b",
    "timestamp": 1562453750553,
    "status": "Green",
    "msg": "Here we define what could be going on with our application and its items.",
    "peripherals":[{ "name": "Camera" }, { "name": "Temp" }]
}
```

*清单 5-20*
简单健康 JSON 示例

这就是使用 JSON 的缺点之一；通过观察，我们不确定所有这些字段的类型或大小。例如，`status` 是一个枚举、一个自由格式的字符串，还是别的什么？如果 `timestamp` 传入为 nil，它会是一个长整型、一个需要解析的字符串，还是其他类型？这正是 proto 二进制消息及其结构化数据在分布式微服务流程中变得真正强大的地方。我们拥有的参数如下：

- `uuid` – 一个 UUID 字段，它是文本字段
- `timestamp` – 一个无符号 int64
- `status` – 一个枚举，允许的值为 Red、Green、Yellow
- `peripherals` – 一个 Peripheral 的列表，其中包含 `name` 字段

让我们使用 `capnp` 消息配置文件来创建一个包含所有这些字段的消息，如清单 5-21 所示；这看起来与你之前看到的 Google Protobuf 相似，但有一些差异。

- ① 这开始了我们定义的结构体，包括一个 id。
- ② 对于我们的 `status`，我们使用了一个自定义枚举。
- ③ 属性也可以是其他 `structs` 的列表。
- ④ `Status` 的枚举定义。
- ⑤ 我们之前作为列表引用的结构体 `Peripheral`。

```capnp
@0xca254782cfb5effd;
struct Health @0xdfdf80ca99cd265c { ①
    # 用作发送包更新的结构体
    uuid @0 :Text;
    timestamp @1 :UInt64;
    status @2 :Status; ②
    msg @3 :Text;
    userId @4 :Text;
    peripherals @5 :List(Peripheral); ③
    enum Status { ④
        green @0;
        red @1;
        yellow @2;
    }
    struct Peripheral { ⑤
        name @0: Text;
    }
}
```

*清单 5-21*
消息定义；这将在文件 `schema/message.capnp` 中

你会注意到我们将枚举和结构体放在了结构体内部。这是因为我们根本没有在外部使用这些结构体。如果我们计划在此结构体之外或在多个结构体中使用这些内部结构体，那么你本应将它们放在外部结构体之外。但为了可读性和简洁性，我更喜欢这种方式。

让我们回到第一行，`Health` 后面那些随机的数字；那是 Capnp id，并且是 schema 中必需的。这个 ID 是一个 64 位 id，其前 8 个字节源自父作用域 id 的 MD5 哈希值。这个 ID 用于帮助提供一种简便的方法来消除跨上下文 schema 之间的歧义。通常，这在大多数语言中是通过包或模块结构实现的。可以将其视为类似但更高级的方式。虽然仍有可能发生冲突，但很罕见。你将 capnp id 放在文件的第一行以及每个结构体/接口的行上。如果你省略了 ID，则会在 schema 生成过程中动态分配一个。如何创建这个 id？你使用我们之前安装的 `capnp` 工具；你可以在清单 5-22 中看到这个工具的使用方法。

```
➜ capnp id
@0xfeb3c1c63721c118
```

*清单 5-22*
在命令行上创建 `capnp id`

只需复制并将其放置到消息中适当的位置即可。

### 生成源代码

我们之前创建的消息被放在了 `schema/message.capnp` 中；然而，现在我们需要获取该 schema 并将其转换为我们可以使用的有意义的 rust 代码。这通过 Cap’n 编译器完成；它将获取 Protobuf 消息并生成反映该消息的源代码，同时添加必要的构建器和读取器。在清单 5-x 中，我们添加了运行应用程序所需的所有 crate，但我们还需要在 `Cargo.toml` 中添加一个我们尚未使用过的部分，那就是 `build-dependencies`。`build-dependencies` 与 `package` 的 `build` 部分结合使用。`package` 中的 build 引用用于帮助编译我们的应用程序，而 `build-dependencies` 是运行 `package` 的 `build` 部分中定义的任何 rust 文件所需的依赖项。对于我们的应用程序，我们将让 cargo 在开始编译应用程序之前，使用 `message.capnp` 作为参考来生成消息代码。构建器可以用我们在清单 5-23 中的样板代码创建。

- ① 源位置的前缀。
- ② `RustEdition`，如果未设置，默认为 `Rust2015`，这将不适用于我们的应用程序。
- ③ 我们创建的 `message.capnp` 的位置。

# 使用 Cap'n Proto 在 Rust 中构建 MQTT 消息

```rust
fn main() {
    ::capnpc::CompilerCommand::new()
        .src_prefix("schema") ①
        .edition(capnpc::RustEdition::Rust2018) ②
        .file("schema/message.capnp") ③
        .run().expect("编译 schema");
}
```
清单 5-23
这将是消息构建器；这将在文件 `build.rs` 中

为了编译 `build.rs`，我们需要 `capnpc`（`capnp` 编译器）crate。这是在清单 5-24 的 `Cargo.toml` 文件中定义的。

*   ① 我们之前创建的 `build.rs` 文件的位置。

*   ② 带有构建器编译器 crate 的构建依赖项。

```toml
[package]
name = "mqtt_service"
version = "0.1.0"
authors = ["Joseph Nusairat "]
edition = "2018"
build = "build.rs" ①
[features]
full = []
ch04 = []
[build-dependencies]
capnpc = "0.9.3" ②
```
清单 5-24
这是消息构建器配置；这将在文件 `Cargo.toml` 中

现在运行你的 `cargo build`，`message_capnp.rs` 就会被创建。生成文件的位置会有所不同，但通常你会在 `target/debug/build/<项目名称>/out/message_capnp.rs` 中找到它。试着找到这个文件并看看它；从中得到的一个要点是，它实际上并没有生成带有属性的结构体，而是生成了读取器和写入器，这有助于提高使用 Cap’n Proto 的速度。对你来说可能看起来更熟悉的唯一一段代码是 `Status` 枚举。我想在清单 5-25 中展示它，因为它有一些有趣的特征。

```rust
#[repr(u16)]
#[derive(Clone, Copy, PartialEq)]
pub enum Status {
    Green = 0,
    Red = 1,
    Yellow = 2,
}
impl ::capnp::traits::FromU16 for Status {
    #[inline]
    fn from_u16(value: u16) -> ::std::result::Result {
        match value {
            0 => ::std::result::Result::Ok(Status::Green),
            1 => ::std::result::Result::Ok(Status::Red),
            2 => ::std::result::Result::Ok(Status::Yellow),
            n => ::std::result::Result::Err(::capnp::NotInSchema(n)),
        }
    }
}
```
清单 5-25
生成的状态枚举；这将在生成的 `message_capnp.rs` 文件中

你会注意到的是，源代码自动为每个状态生成一个序列 id，并提供了一个从 int 创建 `Status` 的 trait。这使得在不导入和直接操作它的情况下，在应用程序外部引用状态变得更容易。我们只与一个数字交互即可。同时要意识到，就像我们的属性一样，Statuses 是可追加的；添加很容易，但减去则不是向后兼容的。

## 引用源代码

最后一个项目，我们需要在应用中引用这个生成的源代码，以便实际在应用中使用它。我们将创建一个模块来封装所有我们创建的源代码。我已将此放在每个服务的 `main.rs` 文件中。在清单 5-26 中，我们展示了对由项目 `out` 目录中 `build.rs` 生成的 `message_capnp.rs` 文件的引用。

```rust
pub mod message_capnp {
    include!(concat!(env!("OUT_DIR"), "/message_capnp.rs"));
}
```

清单 5-26
这将是封装生成代码的模块；它将位于文件 `src/main.rs` 中

之前我们创建的代码和消息创建逻辑将在我们需要的三个服务中使用，因此假设将该代码块添加到每个服务的 `main.rs` 中。

## 创建客户端

让我们从创建客户端开始；当客户端代码运行时，它将设置一个 MQTT 客户端，然后创建一个通用的健康数据对象，最后将其发布到我们的队列。在构建消息时，生成的代码不是创建结构体，而是使用构建器模式。构建器模式允许 Cap'n Proto 库与我们创建的对象更紧密地耦合，并能够以它希望的方式存储它们，以实现最优的序列化和反序列化。我们在这里构建此客户端代码是为了讲解和测试目的。然而，代码本身将位于 `rasp-pi-mq` 应用程序中，因为它将直接从 Raspberry Pi 运行。

让我们回顾构建消息所需的步骤：

1.  创建一个可变的构建器消息对象；这在所有我们创建的 Cap'n Proto 消息中都是相同的。

2.  使用该消息，基于 `health::Builder` 初始化一个可变的 `Health` 对象，以便我们开始向健康数据添加字段。记住，使用构建器模式有助于我们避免一些序列化成本。

3.  设置你想要在 `Health` 消息上设置的所有字段。外设将通过它们自己类型的构建器来构建。

4.  最后，将此消息转换为字节数组以发送到 MQ。

在清单 5-27 中，我们使用前述步骤创建 `Vec<u8>` 消息；你会注意到所有传入的变量都已被设置；完整代码在本书附带的示例中。

- ① 导入从我们在上一节设置的模块派生的 `capnp` 健康数据的 crate。

- ② 此导入是为了添加 `FromU16` trait，该 trait 从 id 创建状态。

- ③ 创建我们的默认构建器。

- ④ 为我们的 `health` 数据对象初始化构建器。

- ⑤ 使用 `from_u16` trait 将我们的整数转换为状态。

- ⑥ 使用我们传递的数组大小初始化外设列表。

- ⑦ 遍历我们传入的项列表，在过程中逐个设置。

- ⑧ 将我们创建的消息序列化为字节数组，并进行打包。

```rust
fn build(status: u16, msg: &str, peripherals: Vec<String>, uuid: &Uuid, time_in_sec: Duration) -> Vec<u8> {
    use crate::message_capnp::health; ①
    use crate::message_capnp::health::Status;
    use capnp::serialize_packed;
    use capnp::traits::FromU16; ②
    let mut message = ::capnp::message::Builder::new_default(); ③
    {
        // 使用作用域来限制借用的生命周期。
        let mut health = message.init_root::<health::Builder>(); ④
        // 获取用户 ID（目前硬编码）
        health.set_user_id("JOSEPH1234");
        // 给它一个唯一的 ID
        health.set_uuid(uuid.to_string().as_ref());
        health.set_timestamp(time_in_sec.as_secs());
        // 如果结果不是 1-3，这可能会出错，应该验证或包装
        health.set_status(Status::from_u16(status).unwrap()); ⑤
        health.set_msg(msg);
        // 这需要在之后执行，否则对于其他设置器会出现 "value borrowed here after move" 错误
        let mut health_peripherals = health.init_peripherals(peripherals.len() as u32); ⑥
        {
            for i in 0..peripherals.len() {
                health_peripherals.reborrow().get(i as u32).set_name(&peripherals[i]); ⑦
            }
        }
    }
    // 将消息写入标准输出
    let mut buffer = Vec::new();
    serialize_packed::write_message(&mut buffer, &message).unwrap(); ⑧
    debug!("Payload {:?} ", String::from_utf8(buffer.clone()));
    buffer
}
```

清单 5-27

## 发布消息

我们之前讨论过发布消息，但之前我们传递的是 JSON，现在我们将改为发布一个字节数组。虽然代码基本相同，但在清单 5-28 中再次回顾一下是有益的。

```rust
pub fn publish_bytes(client: &mut MqttClient, topic: &str, payload: Vec<u8>, qos: QoS) {
    info!("发布到主题 : {:?} / {:?}", topic, qos);
    client.publish(topic, qos, false, payload).unwrap();
}
```
*清单 5-28*

消息队列的客户端构建器；这将位于文件`rasp-pi-mq/src/mqtt/processor.rs`中。

我想保留另一个端点，所以这个端点发送到`/health/byte`。

我不断提到我们发送的数据包的大小，不仅是为了节省发送时间，也是为了为你——物联网创作者——节省云使用成本。虽然我无法深入探讨每个云提供商的总成本，因为公司之间差异很大，但我们可以看看消息大小的比较。我之前通过 MQTT 发送的示例消息有 JSON、Cap'n Proto 和压缩后的 Cap'n Proto。结果如下：

- JSON – 223 字节（当我们最小化 JSON 时）
- Cap'n Proto – 216 字节
- 压缩后的 Cap'n Proto – 159 字节

JSON 与压缩的 Protobuf 相比，大小节省了 29%；当消息数量达到数千或数百万条时，这是相当可观的节省。事实上，如果你想要实现更小的消息，还可以添加更多的压缩；Cap'n Proto 建议使用进一步的压缩。本书中我们不会这样做，但很容易查找 gzip、zstd 等压缩方式。

## 消息队列层

在我们的 MQTT 层，将发生重大变化。我们将不再接收 JSON 消息并通过 HTTP 发送到`retrieval_svc`，而是接收一个 Cap'n Proto 消息，并通过 RPC 将其发送到`retrieval_svc`。从逻辑上讲，这相当简单，但在编程实现上却大不相同。`monitor_notifications`将基本保持不变。之前它接收一个`Vec<u8>`并将其转换为`string`；现在我们将直接把`Vec<u8>`传递给我们的处理方法。进入处理方法后，我们将从字节数组创建我们的`health`消息，然后将`health::Reader`发送到 RPC 服务器进行处理。第一部分相当简单；在清单 5-29 中，我们获取`Vec<u8>`并转换为`health::Reader`，然后将其发送到 RPC。

*   ① 记住，我们之前使用`serialize_packed`来创建数组，因此必须使用相同的方法来读取该数组。
*   ② 现在我们已经解包了消息，可以从中获取`health::Reader`。
*   ③ 我们稍后将创建的 RPC 调用。

```rust
pub fn run_health(host: &str, port: u16, buffer: Vec<u8>) -> Result<()> {
    use capnp::serialize::OwnedSegments;
    let deserialized: capnp::message::Reader = capnp::serialize_packed::read_message( ①
        &mut buffer.as_slice(),
        capnp::message::ReaderOptions::new()
    ).unwrap();
    let health = deserialized.get_root::<health::Reader>(); ②
    run(host, port, health.unwrap()) ③
}
```
*清单 5-29 打包消息的反序列化；此代码将位于`src/rpc.rs`文件中。*

现在消息已经在 Reader 中，理论上你可以创建一个结构体并将其保存到数据库，或者直接在对象上进行处理，具体取决于消息请求的用途。对我们而言，我们是将其转发到另一个微服务。

## 创建 RPC 接口

从 MQ 创建 reader 只是成功了一半；第二部分是通过 RPC 发送它。还记得我们之前讨论 RPC 时，它是一种“穿越时间”的 RPC。这通过使用 future 和 promise 模型来实现。Promise 和 future 模型实际上是一个较老的概念，最初由 Daniel Friedman 和 David Wise 于 1976 年提出，他们想设计一个系统来获得请求的即时响应。Future 被定义为一个只读占位符，你将知道返回的值是什么。Promise 是“承诺”，它将设置 future 变量以供读取。这样做的价值在于，future 不一定需要关心谁设置了它的 promise，但承诺一定会被兑现。在我们的例子中，这导致请求被发送，但允许在等待该 future 完成时立即继续处理。我们将利用 promise 和 future 来实现 RPC 接口。

但首先，让我们谈谈这个 RPC 接口；我们需要定义我们要发送的函数及其属性。为此，客户端和服务器必须就该接口定义达成一致，因此我们回到`message.capnp`文件。在这里，我们将添加一个接口，允许我们进行 RPC 调用。然后我们将定义一个函数来发送我们的健康更新。最后，另一个接口用于读取返回值，因为这都是通过 promise 和 future 完成的。^(⁶) 你也可以在 RPC 中添加安全性，以确保接收方有权访问寻址对象；不过在我们的示例中不会这样做。我们将介绍清单 5-30 中接口的代码。

*   ① 定义我们的外层`ProcessUpdate`接口，它将包含发送`Health`消息的函数。
*   ② 我们将使用`call`方法来发送`Health`对象，返回一个`Value`接口以供将来读取。
*   ③`Value`接口；我们将其保持为内部接口，因为它仅由`call`使用。它将值包装在一个 RPC 对象中。
*   ④ 单独的`read`方法，返回一个布尔值，表示它已成功添加。

```
interface ProcessUpdate @0xeb03883f58bd9352 { ①
  # 更新项目的接口
  call @0 (update :Health) -> (passed :Value); ②
  interface Value { ③
    read @0 () -> (value :Bool); ④
  }
}
```
*清单 5-30 打包消息的反序列化；此代码将位于`schema/message.capnp`文件中。*

使用接口作为返回值是为了性能和遵循 promise/future 模型；它允许该值在后续的`evaluate`请求中使用，而无需等待客户端完成其评估。这段代码还会生成相应的源代码并放入`message_capnp.rs`中，就像消息那样。

## 创建 RPC 客户端

现在是创建 RPC 客户端的时候了。这也将利用`tokio` crate 来处理我们的异步运行时。这里需要指出的是，Cap'n Proto for Rust 仅实现了级别 1；因此，我们的示例仅适用于级别 1。

我们所做的基本工作相当简单。创建到我们的 RPC 服务器的套接字连接以流式传输数据。设置好后，我们可以在客户端和服务器 reader 之间创建一个网络进行通信。从那里，RPC 将向我们服务器上的`call`方法发出请求，发送健康数据，同时我们等待返回的 promise，其中包含成功与否的布尔值。步骤有点复杂，但我已尽力解析解释。因此，请阅读清单 5-31 中的代码，然后阅读所有要点以了解代码的作用。

*   ① 创建套接字地址；这将与我们在服务器上使用的地址相同。
*   ② 创建由操作系统事件队列支持的可变反应器。`runtime`对于使我们能够轮询 futures 和 streams 并知道它们何时完成以及响应系统至关重要。使用轮询允许我们继续运行线程而不阻塞。
*   ③ 设置到 RPC 服务器的套接字流。我们在这里阻塞，因为如果我们无法连接到服务器，那就没什么可做的了。

消息队列的客户端构建器；这将位于文件`rasp-pi-mq/src/mqtt/client.rs`中。

你之前看到的`reborrow()`是必要的，因为在创建`health_peripherals`之后，我们想再次使用这个。为了避免借用错误，项的顺序可能有点技巧。例如，如果你尝试在对象上设置属性之前执行`init_peripherals`和设置它们，你会得到一个`borrow of moved value`错误；在 Rust 中，通过控制变量的生命周期有方法可以解决这个问题。另外，请注意在第 8 点我们使用了`serialize_packed`；还有`serialize`；我选择 packed 是因为我想最小化通过互联网传输的字节数组的大小，因为 AWS、GCP 等会根据传输的数据量向我们收费，而在任何移动应用中，你都希望尽可能降低潜在成本。

# ④到⑰的解释

*   ④ `Vats` 是 Cap’n Proto 指代节点的术语。这设置了客户端和服务器之间的连接。由于此代码充当客户端，输入是 reader 流，输出是 writer 流。另请注意，我们使用了 `Box::new`，这将在堆上为此分配内存。

*   ⑤ 这是我们刚刚创建的 `VatNetwork` 的 Cap’n Proto RPC 实现。目前这相当简单，因为我们使用的是级别 1 RPC。当级别 3 被实现时，这将变得越来越复杂。

*   ⑥ `process_update::Client` 指的是我们创建的接口名称，`ProcessUpdate`；这引导并设置客户端与服务器通信。我们必须在这里定义类型，因为没有它编译器将无法推断类型。

*   ⑦ 这设置了对我们之前创建的 `call` 方法的引用；它生成的格式是 `<method>_request`。

*   ⑧ 这在请求上设置参数；由于我们在消息中将参数命名为 `update`，因此这变成了 `set_update`，并接受传递给该函数的 `health::Reader` 作为变量。

*   ⑨ 最后，我们发送请求，并在管道中获取名为 `passed` 的返回值，因此方法是 `get_passed`。这为我们返回了我们创建的 `Value` 接口。

*   ⑩ 为了从接口方法 `read` 获取值，我们使用与要点 7 相同的调用格式，即使用 `<method>_request`，也就是 `read_request`。

*   ⑰ ⑪      在这一行，我们发送获取返回值的请求；但是，为了获取该值，我们必须等待服务器发回值。因此，在这里我们将 `block_on` 以等待 promise 返回。

## 从客户端发送消息

既然这是一个 Promise，我们不能立即计算响应。这里我们使用 `pry!`，它类似于 `try`，但用于 Promise。它将我们的 `value` 包装在 `get_value()` 中返回。

```rust
fn run(host: &str, port: u16, health: health::Reader) -> Result {
    // Set up the socket
    use std::net::ToSocketAddrs;
    // Create a socket address
    let socket_address = format!("{}:{}", host, port); ①
    info!(" Start Run Client: {}", socket_address);
    let socket_addr = socket_address.to_socket_addrs().unwrap().next().expect("could not parse address");
    // this is the executor
    // runtime calls the poll on the future until its value is returned
    let mut runtime = ::tokio::runtime::current_thread::Runtime::new().unwrap(); ②
    // is a nonblocking connect call
    let stream = runtime.block_on(::tokio::net::TcpStream::connect(&socket_addr)).unwrap(); ③
    stream.set_nodelay(true)?;
    let (reader, writer) = stream.split();
    let network =
        Box::new(twoparty::VatNetwork::new(reader, std::io::BufWriter::new(writer), rpc_twoparty_capnp::Side::Client,
        Default::default())); ④
    let mut rpc_system = RpcSystem::new(network, None); ⑤
    let process_update: process_update::Client = rpc_system.bootstrap(rpc_twoparty_capnp::Side::Server); ⑥
    // This is just to capture any errors we may have gotten and acknowledge them.
    // spwans the variious tasks?
    runtime.spawn(rpc_system.map_err(|_e| ()));
    {
        // Call was dderived from us using the word call in our interface adding _request
        let mut request = process_update.call_request(); ⑦
        let mut builder = request.get().set_update(health); ⑧
        let value = request.send().pipeline.get_passed(); ⑨
        let request = value.read_request(); ➉
        runtime.block_on(request.send().promise.and_then(|response| { ⑪
            info!("Response :: {}", pry!(response.get()).get_value()); ⑫
            Promise::ok(())
        }))?;
        info!("Request sent ...");
    }
    Ok(())
}
```

**代码清单 5-31** 向我们的服务器发送消息；位于文件 `src/rpc.rs` 中。

这样就完成了客户端的设置；如果你使用的是 Unix 机器并安装了 `netcat`（大多数 Unix 系统自带），我们现在可以实际进行一个小测试。如果符合，请继续在同一台服务器和我们用于 RPC 的端口上运行 `netcat`。然后运行 `mqtt_service`，并使用 `health` 服务向 MQ 发送一条消息。如果一切设置正确，你应该会看到字节数组出现，如代码清单 5-32 所示；当然，这主要是未格式化的逻辑。

```
➜ nc -l 127.0.0.1 5555
R=689d4721-251e-4199-ade3-517b227b902aHere we define what could be going on with our application and its items: *CameraTemp
```

**代码清单 5-32** 在本地主机端口 5555 上监控流量。

# 检索服务层

现在客户端已经设置好了，让我们通过设置服务器来接收数据，然后处理并将其存储到数据库中，来完成这部分工作。虽然我们会将代码保留在 `retrieval_svc` 中，但我们实际上希望将 RPC 和 HTTP 服务器作为单独的服务运行，并使用命令行标志来区分正在运行的是哪个。你可以查看示例应用中的 `main` 函数来了解我们是如何实现的。对于我们的服务器，我们需要大约三个步骤来使这一切工作：

1.  为我们在 `message.capnp` 中创建的每个接口创建一个服务器。这意味着你需要一个用于 `ProcessUpdate` 的服务器和另一个用于 `Value` 的服务器。

2.  创建一个函数，将我们在 `health::Reader` 上接收到的数据存储到数据库中。

3.  在客户端所在的同一端口上设置 RPC 监听器。

## 创建 RPC 服务器

在设置监听器和线程之前，我们需要创建在 `message.capnp` 中定义的 Cap’n Proto 接口的实现。由于 Rust 中没有接口的概念，这些是通过代码生成器作为 traits 创建的。因此，对于接口上的每个方法，你将有一个可以任意命名的结构体，然后你必须创建一个生成的 trait 的实现，其中包含与我们在 `message.capnp` 中定义的方法签名类似的方法。这些方法接受三个参数：

1.  `Self` – 不言自明；它包含该接口的属性。

2.  `Parameters` – 传递给方法的参数。

3.  `Result` – 结果是我们为返回值设置的结果。当然，这是可变的，因为我们需要更改它来设置结果。

你可能会在逻辑上思考，为什么我们设置结果而不是像大多数方法那样直接返回结果。这是因为我们正在使用 promise/futures，而我们实际返回的是一个 `Promise`。此外，参数不是泛型的，而是基于我们创建的参数具体命名的。

### 评估方法

明确来说，我们所做的一切的最终结果是获取我们在 `health` 客户端应用程序中创建的 `health::Reader`，并将该数据存储到数据库中。在代码清单 5-33 中，我们调用数据库，将 `health::Reader` 转换为反映我们之前创建的数据库模型的 `HealthData` 模型。

```
use capnp::primitive_list;
fn persist( health_reader: health::Reader,
            conn: PgPooled,
            params: Option>)
            -> Promise
{
    use crate::models::health_check::{HealthData,Peripheral};
    use capnp::traits::ToU16;
    let peripherals: Vec = health_reader.get_peripherals().unwrap().iter().map(|p| Peripheral {name: p.get_name().unwrap().to_string()}).collect();
    let data = HealthData::new(health_reader.get_uuid().unwrap(),
                               health_reader.get_user_id().unwrap(),
                               health_reader.get_timestamp(),
                               health_reader.get_status().unwrap().to_u16(),
                               health_reader.get_msg().unwrap(),
                               peripherals);
    let id = data.save(&conn);
    Promise::ok(id)
}
```

**代码清单 5-33**

将评估健康数据并发送到我们的 diesel 应用程序以保存数据；位于文件 `src/rpc.rs` 中。

## 实现 RPC 服务器及相关接口

### 实现 Value 接口

我们创建的第一个接口是最简单的，即 `ValueImpl`；这个接口更简单，因为它不接受任何参数，并且响应一个布尔值而不是 `struct`。响应原始类型比响应需要 reader 的对象更容易。我们还将在创建的 `struct` 上设置一个布尔值；这样，我们可以让 `call` 方法为我们设置该布尔值，以便更容易知道要返回的结果。在代码清单 5-34 中，我们为 `read @0 ()` → `(value :Bool);` 方法创建了 `ValueImpl`。

① 创建一个包含布尔值作为属性的结构体。

② 创建一个辅助函数，以便后续创建 `ValueImpl` 时让代码更简洁。

③ 引入参数，目前我们没有任何参数。

④ 一个可变的 `ReadResults` 结果列表，其名称来源于方法名（首字母大写）加上 `Results`。

⑤ 在结果上设置值；`set_value` 源于参数名被命名为 `value`。

```rust
struct ValueImpl { ①
    value: bool
}
impl ValueImpl {
    fn new(value: bool) -> ValueImpl {
        ValueImpl { value: value }
    } ②
}
impl process_update::value::Server for ValueImpl {
    fn read(&mut self,
        _params: process_update::value::ReadParams, ③
        mut results: process_update::value::ReadResults) ④
        -> Promise
    {
        debug!("Read the Result");
        results.get().set_value(self.value); ⑤
        Promise::ok(())
    }
}
```

*清单 5-34. 将返回的 `value` 接口的服务器实现；此代码将位于 `src/rpc.rs` 文件中*

至此，我们实现了返回给 RPC 客户端的 `Value`；现在，让我们来设置 `ProcessUpdate::call` 方法，该方法的功能之一是调用 `ValueImpl`。

### 实现 ProcessUpdate 接口

如果你还记得，`ProcessUpdate` 接口有一个方法 `call @0 (update :Health)` → `(passed :Value);`。让我们看一下这个如何在清单 5-35 中被转化为实现。

① 创建我们的结构体；我们将在 `RPCSystem` 中使用它来为外部连接设置 `Server`。

② 实现源代码生成的 trait `process_update::Server`。

③ 与我们在消息中定义的参数签名相匹配的 `call` 方法。

④ `CallParams` 是方法名（首字母大写）加上 `Params`。

⑤ 类似地，`CallResults` 是方法名加上 `Results` 作为后缀。

⑥ 我们返回一个承诺（promise），由此开始我们返回给调用者的承诺。在此内部，我们调用一个评估（`evaluate`）方法。这个评估方法执行所有的工作。

⑦ 使用我们之前创建的 `ValueImpl` 来设置传递的布尔值。如果非 0 数字（意味着数据库行已创建），我们则评估布尔值并返回 true。

## 实现 RPC 服务器

```rust
struct ProcessUpdateImpl {
    database_pool: PgPool,
}
impl ProcessUpdateImpl {
    fn new(db: &str) -> ProcessUpdateImpl {
        ProcessUpdateImpl {
            database_pool: ProcessUpdateImpl::establish_connection_pool(db),
        }
    }
    fn get_db(&self) -> PgPooled {
        self.database_pool.clone().get().unwrap()
    }
    fn establish_connection_pool(database_url: &str) -> PgPool {
        use crate::errors::ResultExt;
        use crate::errors::DbResult;
        let manager = ConnectionManager::::new(database_url);
        // 获取池化连接管理器
        // 不可恢复的失败
        Pool::new(manager).expect("Failed creating connection pool")
    }
}
impl process_update::Server for ProcessUpdateImpl {
    fn call(&mut self, params: process_update::CallParams, mut results: process_update::CallResults) -> Promise {
        info!("** received a request for process update");
        let eval = persist( pry!(pry!(params.get()).get_update()),
                            self.get_db(), None);
        Promise::from_future(async move {
            let passed = { if eval.await? >= 0 {true} else {false}};
            info!("Evaluate future ... {}", passed);
            results.get().set_passed(
                value::ToClient::new(ValueImpl::new(passed)).into_client::());
            Ok(())
        })
    }
}
```

*清单 5-35. `process_update` 接口的服务器实现；此代码将位于 `src/rpc.rs` 文件中*

在要点 6 中，我们调用了一个 `persist` 方法；该方法将是我们执行读取器（reader）功能并将其保存到数据库的地方。我们将采用一种简单的方式，将读取器转换为一个 `struct`，然后将其序列化为 JSON 并将完整的 JSON 存储在数据库中，返回生成的 id。在清单 5-36 中，我们将 `HealthData` 保存到数据库。
*   ① 将外围设备（peripherals）转换为 `Vec<Peripheral>`。
*   ② 创建一个 `HealthData struct`。
*   ③ 将结构体的 JSON 转换持久化到数据库。

```rust
use capnp::primitive_list;
fn persist( health_reader: health::Reader,
            conn: PgPooled,
            params: Option>)
            -> Promise
{
    use crate::models::health_check::{HealthData,Peripheral};
    use capnp::traits::ToU16;
    let peripherals: Vec = health_reader.get_peripherals().unwrap().iter().map(|p| Peripheral {name: p.get_name().unwrap().to_string()}).collect();
    let data = HealthData::new(health_reader.get_uuid().unwrap(),
                               health_reader.get_user_id().unwrap(),
                               health_reader.get_timestamp(),
                               health_reader.get_status().unwrap().to_u16(), health_reader.get_msg().
                               unwrap(), peripherals);
    let id = data.save(&conn);
    Promise::ok(id)
}
```

*清单 5-36. 将健康读取器保存到数据库；此代码将位于 `src/rpc.rs` 文件中*

最后一步是创建 RPC 服务器本身；这看起来会有点像客户端，因为我们使用相同的库来建立连接；一个很大的不同是我们使用 TCP 监听器（listener）而不是 TCP 流（stream）作为套接字连接。此外，我们也将这个系统称为我们 `VatNetwork` 的服务器。让我们在清单 5-37 中查看 RPC 服务器。
*   ① 绑定我们的套接字并监听连接。
*   ② 创建 `ProcessUpdate` 服务器；这使用了我们之前创建的 `ProcessUpdateImpl`。
*   ③ 在套接字上监听传入的连接，并在接收到连接时处理内部代码。
*   ④ 创建我们的 `VatNetwork`，与我们之前创建的类似，但明显不同的是我们所在的 `side` 是 `Side::Server`。
*   ⑤ 这里我们为网络上带有 `ProcessUpdate` 引导（bootstrap）的新 RPC 在堆上创建内存。


# 服务器的接收部分

以下 Rust 代码将位于 `src/rpc.rs` 文件中：

```rust
pub fn start(host: &str, port: u16, database: &str) -> Result {
    use std::net::ToSocketAddrs;
    info!("Start RPC Server : {}:{}", host, port);
    let socket_address = format!("{}:{}", host, port);
    let socket_addr = socket_address.to_socket_addrs().unwrap().next().expect("could not parse address");
    // 生成一个本地池
    let mut exec = futures::executor::LocalPool::new();
    let spawner = exec.spawner();
    let result: Result> = exec.run_until(async move {
        // 设置套接字
        let listener = async_std::net::TcpListener::bind(&socket_addr).await?; ①
        // 设置我们实现的服务器
        let pu =
            process_update::ToClient::new(ProcessUpdateImpl::new(database)).into_client::(); ②
        // 监听传入的套接字
        let mut incoming = listener.incoming();
        while let Some(socket) = incoming.next().await { ③
            // 解包它
            let socket = socket?;
            socket.set_nodelay(true)?;
            let (reader, writer) = socket.split();
            let network =
                twoparty::VatNetwork::new(reader, writer,
                                          rpc_twoparty_capnp::Side::Server, Default::default()); ④
            let rpc_system = RpcSystem::new(Box::new(network), Some(pu.clone().client)); ⑤
            // 生成本地对象
            spawner.spawn_local_obj(Box::pin(rpc_system.map_err(|e| warn!
                ("error: {:?}", e)).map(|_|())).into()).expect("spawn")
        }
        Ok(())
    });
    info!(" Done with Run Server");
    result.expect("rpc");
    Ok(())
}
```

现在你已经完成了所有部分的构建，可以运行这个客户端-微服务应用程序了。要运行它，只需执行以下步骤：

- 启动 MQTT 服务。
- 启动检索 RPC 服务。
- 运行客户端健康应用。

然后观察所有屏幕；最后你可以在数据库中检查持久化的 JSON。

本章的目标是向你介绍物联网应用中常见的两种性能优化技术。你可以看到随之而来的额外架构复杂度，但最终，它们有助于提升吞吐量并解决瓶颈问题。有时，在实际需要之前不过度优化是好事，但通常你能预见到瓶颈可能出现在哪里。在我们为汽车开发 OTA（空中升级）功能时，我们立刻就能发现，单辆车的状态消息就数以千计，而且这些消息会在相对较短的时间内返回。而这仅仅是一辆车的情况，因此很容易看出瓶颈可能在哪里。希望这些内容对你开发自己的物联网技术栈有所帮助。

## 本章小结

在本章中，我们讨论了为了提升性能而优化现有应用程序。我们没有增加任何新功能，只是改变了现有功能的实现方式。这一章对我来说很重要，因为这两个主题虽然出现已有段时间，但最近更受关注。`CQRS`（命令查询职责分离），尤其是结合**最终一致性**模式，是处理规模化应用的良好方式。它们有助于避免用户长时间等待连接超时，同时让应用程序仍能处理所有需要的数据。基于 RPC 的序列化消息传递（如 `Cap’n Proto`）已日益流行，不仅用于后端组件之间的通信，也用于 JavaScript 前端层与后端之间的通信。目前我在其他应用中也使用 `Protobufs` 来实现 `Vue.js` 应用与后端服务器之间的通信。至少，了解这些工具是什么会对您有所裨益，无论您将来是否会使用它们。
