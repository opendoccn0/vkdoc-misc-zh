# 2. 服务器端

在上一章中，我们学习了 Rust 语言的基础知识。这当然不是一门完整的 Rust 语言课程；有专门的书籍来讲述它，但我希望对于那些不熟悉 Rust 的人来说，它至少能让你掌握基础知识，以便跟上本章的编码示例。我们还开始讨论本书的目标；这将是我们深入编写代码以实现最终目标并创建一个完整的 IoT 应用程序的第一章。

接下来的几章将在此基础上构建，以创建 IoT 应用程序的 Web 应用程序部分。我们将致力于将其部署到云端，但它实际上可以部署到你的本地服务器、树莓派服务器或任何你想要的地方。我们稍后将探讨部署应用程序的不同方式。本章困难的部分在于，我们将把所有移动的部分连接在一起。我们不会深入复杂的业务逻辑，以便能够专注于将应用程序整合在一起所需的架构和框架。

我们将在接下来的几章中基于此应用程序进行构建；其中大部分将保持不变，其他部分我们将进行添加和更新。在我们深入之前，需要理解的一点是 Rust 和 Web 应用程序的现状。Rust 最初并非设计用于实现完整的 Web 功能；因此，有些库要么未得到维护，要么非常不稳定。目前，许多库的焦点都在线程处理上，当完成后它们将从中受益。然而，请不要将此视为不使用 Rust 的理由。它的设计实际上非常适合 Web，并且可以覆盖 Golang 应用程序所使用的相同范围。但正因如此，我们在这里涵盖的一些主题，一两年后使用的确切库可能会有所不同。

## 目标

本章完成后，我们将完成以下步骤：

1.  检索服务微服务。
2.  学习并实现了 `Iron` Web 框架。
3.  为 `Iron` 创建了自定义中间件。
4.  设置了我们将要使用的数据库，并将微服务与之集成。

## 微服务架构

如果你有丰富的开发经验，或者曾在更传统的公司工作，可能对传统的**单体应用**模型更为熟悉。单体应用创建一个涵盖站点所有需求的单一应用程序。该应用将包含所有内容——你的网站及生成/存储的 HTML、运行后端服务、管理数据库连接。这个应用就是你站点的全部。后来，Web 和移动应用的特性改变了一切。后端服务需要同时为 Web 和移动设备提供内容。此外，我们开始通过 React 等工具为网站采用更 MVC 的架构。这意味着后端服务器不再生成 HTML，而是生成可由移动和 Web 共享的 JSON 内容。这减少了应用服务器的规模，但它仍然相当庞大。

单体应用模型有其优缺点。优点是你只需要管理一个应用、一个 Docker 镜像，并且当 QA 测试应用时，他们能更好地保证测试的内容就是即将部署的完整内容。然而，单体应用在多团队间同步部署很困难，因为你必须协调部署。此外，应用中某一部分的故障如果导致崩溃，将使整个应用崩溃。单体应用的部署协调不仅限于应用本身，还包括数据库上线，因为通常一个应用指向一个包含多个 schema 或结构的数据库。微服务有助于解决所有这些需求甚至更多。微服务按服务区域划分你的应用。然后每个服务区域拥有自己的数据库。这种解耦将每个服务视为独立的应用。微服务之间可以通过 TLS 进行通信，因此你不会失去跨服务通信的能力。可能想到的最大缺点是从外部访问的端点问题。如果是不同的应用，它们是否是不同的端点？答案是否定的；你可以使用多种技术，例如 ingress 控制器（我们将在第 7 章介绍），或者如果你使用 `GraphQL`，可以执行 `schema stitching` 来创建一个无缝的端点。

### 为什么选择微服务？

通常，当我去授课或做演讲时，在软件领域会遇到这样的反对意见：我们是为了复杂而制造复杂；软件开发人员确实喜欢追逐闪亮的新事物。但很大程度上是因为我们试图解决的问题一直在因消费者需求和技术可用性（通过 iPhone、Alexa、Google Home 等方式）而改变。

微服务可以适用于任何环境，但它们真正适合的是云端高可用站点。以你传统的公司内部应用为例，比如一个供保险公司通过电话销售保险的应用。它有固定的用户群（他们雇佣来接听电话的人）和已知的时间表，并且他们通常在日常工作中（搜索、报价、绑定）使用整个应用，尽管绑定操作可能比其他两者少。最重要的是，你是在使用了多年的自己的内部服务器上运行和部署。

现在考虑一个你首次推出的外部应用。该应用具有注册和搜索功能，你可以从中购买商品。这里的流量并不总是已知的，但可能发生一些情况。当你推出应用时，最初通常会有一波注册高峰，然后缓慢下降，或者如果站点获得大量媒体报道，也会出现高峰。此外，如果你销售商品，在节假日前后，你会进行促销和特价活动，结账量会比一年中其他时间更高。最重要的方面是，你已经部署到了云端，因此现在你面临着可变成本。

如果你在云端创建了几个大型实例来处理正常流量，那么在这些高峰期间会发生什么？嗯，你会获得更多流量，而你的 Web 服务只能处理一定数量的并发连接，因此你将不得不将大型实例扩展到更多大型实例。而你使用大型实例是因为你的应用规模。

但如果我们把注册、搜索和结账分离成它们自己的微服务呢？你可以将每个部分放入自己的小型实例中，这样在高峰期间，你只需额外添加小型实例或增加现有实例的内存/速度。最终结果不仅是更快的吞吐量，更重要的是更低的成本。在图 2-1 中，我们有一个图形示例，展示了如何独立扩展注册。

![../images/481443_1_En_2_Chapter/481443_1_En_2_Fig1_HTML.jpg](img/481443_1_En_2_Fig1_HTML.jpg)

图 2-1
展示了大型和小型实例在扩展方面的差异

在表 2-1 中，我们也列出了应用将使用的一些端点。我还要指出，使用微服务也更容易进行补丁更改，并且能够单独处理代码而不干扰他人的工作。如果你对微服务有任何进一步的疑问，我强烈推荐阅读 Martin Fowler 关于微服务的博客：[`https://martinfowler.com/articles/microservices.html`](https://martinfowler.com/articles/microservices.html)。

## 后端设计

这把我们带到了本章我们应用的设计。在接下来的几章中，我们将添加和更改端点，但这个架构是我们将要开发的基础架构。

首先是我们本章要解决的问题。从高层次来看，我们希望创建一个允许上传和下载文件（最好是媒体应用）的应用程序。此外，我们希望存储有关上传文件的信息，然后能够运行查询以按名称和上传时间查找文件，然后能够将这些应用下载回给我们。由于我们是在一个物联网 RESTful 世界中创建这些应用，所有应用都应通过 REST 命令与我们交互。

为了帮助我们习惯创建微服务，我们将创建两个基本服务：一个用于上传/下载，另一个用于数据查询。上传/下载服务还需要一个持久化存储，以便将来有地方检索数据。检索服务将是唯一调用数据库的服务。保持这些分离确实有帮助；如果一个服务被入侵，它们无法访问所有内容。在图 2-2 中，我们展示了两个微服务相互通信并独立与存储通信的基本模式。

![../images/481443_1_En_2_Chapter/481443_1_En_2_Fig2_HTML.jpg](img/481443_1_En_2_Fig2_HTML.jpg)

图 2-2
展示了我们微服务架构的基本设计


## 数据库设计

目前，这个应用的数据库设计会相当简单，不过我额外添加了一些设计，以便为未来的工作增添趣味。我们要做的只是将文件存储到数据库中，之后再检索出来。第一个表将是 `media_datas` 表，包含我们需要了解的所有媒体数据信息；此外，它还将包含媒体数据来源设备的 `uuid`。

下一个表将与第一个表建立一对多关系；`comments` 表能够存储针对该表的评论列表。最终，当我们讨论授权时，我们会向两个表中添加用户信息，以便我们知道媒体是谁创建的，评论又是谁发出的。请参见图 2-3 所示的数据库设计。

![../images/481443_1_En_2_Chapter/481443_1_En_2_Fig3_HTML.jpg](img/481443_1_En_2_Fig3_HTML.jpg)

图 2-3：展示我们数据库架构的基本设计。

为了稍微美化表格，我还添加了一些枚举类型。这些在以后会很有用，也适用于那些不常更改的数据引用。因此，我创建了这些枚举，而不是使用关系表。如果你仔细观察，会注意到有三列使用了枚举类型：`media_type`、`location_type` 和 `media_audience_type`。前两列使用标准枚举。最后一列实际上接收一个枚举数组，允许我们将媒体文件标记为朋友、家人或个人专用。

虽然这个数据库表的大部分是通用的，但其中会有一些特定于 Postgres 的枚举细节。因此，对于本书，请注意代码无需修改即可在 Postgres 上运行。

## RESTful 端点

现在我们有了数据库设计和微服务设计，服务之间如何通信呢？当然是通过 RESTful 端点。（注意：在后续章节中，其中一些将被更改为 GraphQL 端点。）

我们将在本章中进一步深入探讨每个端点的工作原理，但目前，这里是我们将要创建的端点列表。

表 2-1：RESTful 端点

| 服务 | 类型 | 端点 | 参数 |
| --- | --- | --- | --- |
| 上传服务 | POST | `/api/upload` | 多部分文件 |
| 上传服务 | GET | `/api/download/:id` | 无额外参数 |
| 查询服务 | PUT | `/api/comment/add/:media_item_id` | `comment`：评论文本 |
| 查询服务 | PUT | `/api/media/add` | `{ size: <media_size>, location: <file_loc>, uuid: <uuid> }` |

## 部署

对于本章，我们不会部署应用程序，因此还不需要担心应用程序的打包。然而，在后续章节中，我们将使用以下工具进行部署：

-   `Docker` – 用于创建应用程序的镜像
-   `Kubernetes` – 用于创建部署环境
-   `Helm` – 用于管理部署环境的包

## Docker

我们暂时不会使用 Docker；但是，在“数据库”部分，我们将使用 docker 为我们创建一个 Postgres 实例，以便在本地进行测试。因此，为了让你做好准备，你应该立即从这里下载并安装 docker：[`www.docker.com/get-started`](https://www.docker.com/get-started)。

本书后续部分将详细介绍如何使用 Docker；如果你已经通过我们的 docker 在计算机上安装了 Postgres，那么 Postgres 就是可选的。

## Web 框架

任何现代应用的核心都是运行着 Web 框架的后端服务器，它提供静态和动态数据，并允许对数据库进行更新和查询。无论移动应用、网站或设备做什么，后端不仅传输比特和字节，还处理逻辑来解析这些比特和字节。讽刺的是，我们仍然称它们为“Web 框架”，因为这些框架的主要服务并非针对网页，它们也通常不托管网站。实际上，我们应该称它们为“使用 REST 的后端 Web 暴露安全服务”；当然，这名字太长了，而且当我们谈到 CQRS 部分时，甚至不是 100% 准确。本节将是示例代码和我们直接应用于系统的代码的结合。如果你在列表中没有看到文件引用，那就意味着它并不直接存在于我们的最终应用中。

## 选择 Web 框架

过去 10-15 年间出现的许多“新”语言，如 `Elixir`、`Clojure`，或者程度稍轻的 `Kotlin`，以及像 `Ruby` 这样变得更流行的老语言，之所以流行，是因为有人为它们设计了 Web 框架。Rust 并非如此诞生。虽然最近由于它的 Web 框架而加速发展，但它最初流行是因为其纯粹的外壳端（译者注：此处原文为 `pure shell side`，可能指系统编程或命令行界面）。在 Stack Overflow 开发者调查中，Rust 一直被评为最受欢迎的编程语言第一名。我这么说是因为它的 Web 框架状态还在变化中，这使得为本书选择使用哪个框架更加困难。

**`Hyper`** 是一个用于低级 http 绑定和调用的核心框架。如果你正在编写一个需要访问 Web 服务的 CLI，它是一个很好的框架，但用它来创建一个完整的 Web 应用程序会相当困难。实际上，你需要编写大量代码，以至于最终你会写出一个 `Iron`。

**`Iron`** 基于 `Hyper`。它不是低级框架，但默认情况下功能并不像其他框架那样丰富。实际上，为了获得大多数功能，你必须引入各种专为与 `Iron` 协作而设计的中间件。这在想要编写轻量级 Web 应用程序时很好，但烦人的是你必须不断寻找与之配合使用的依赖项。此外，它的更新频率也存在问题；一年前，存在一些关于代码库贡献者不多的问题，但此后似乎有了更多的仓库提交。所以，使用 `Iron`，你得到的是一个良好、快速且高度可扩展的框架，但你必须自行选择扩展什么，对于初学者来说，这可能很难掌握。

**`Rocket`** 是一个功能齐全的 Web 框架，更符合大多数习惯于使用像 `Phoenix`、`Grails` 或 `Spring` 这样现代框架的人的期望。它快速且运行良好，但有一个巨大的注意事项。在我写这本书时，该框架是基于 Rust 的每夜构建版（nightly builds）。

这就是我问题的关键所在。我是追逐一个每夜构建版，希望到本书完成时它能稳定可用并基于稳定版？还是我选择 `Iron`？最终，我决定针对本章的目标，我们将使用 `Iron`。因此，在本书中我们将成为“铁种”（ironborn）（故意引用《权力的游戏》）。

### 启动基础 Iron

要开始使用，让我们先了解如何对 `Iron` 进行一些基本调用；然后我们将逐步进行越来越高级的调用，最终编写我们要使用的应用程序。



## Hello World

为了入门，让我们从最基础的例子开始，即代码清单 2-1 中的 Hello World 示例。

```
use iron::prelude::*;
use iron::status;
fn main() {
    Iron::new(|_: &mut Request| Ok(Response::with((status::Ok, "Hello World Rust"))))
        .http("localhost:3000");
}
```
代码清单 2-1
创建基础的 Hello World 示例

这是能创建的最基本的示例。它将启动一个服务器，将应用程序绑定到 `localhost:3000`。绑定后，你可以用 `http http://localhost:3000` 调用该端点，它将返回 `Hello World Rust`。实际上，就其创建方式而言，它只绑定到 `localhost:3000`，因此无论路径和请求类型如何，任何对该地址的调用都会返回 `Hello World Rust`。这显然对大多数应用程序来说并不理想，但适用于我们的 Hello World 示例。让我们进一步看看它是如何工作的。如果你曾经开发过 Web 应用程序，你知道其工作原理的核心是三件事：

1.  **请求** – 定义传入的请求；这包括请求类型（`get`、`post`）、主体参数、多部分数据以及路由——所有你想要用来定义应用程序的信息。我们认为服务器的路由和控制理所当然地基于这些信息，但具体如何处理则由服务器决定。

2.  **响应** – 返回值或重定向。我们的返回内容通常由状态码、标头和数据组合定义，并决定了客户端如何使用我们返回的数据。

3.  **端口绑定** – 最后是我们绑定的端口。启动时，这是每个 Web 服务器必须绑定的端口，客户端随后调用该端口。默认情况下是 `80` 端口，但也可以是任何端口。

这与前面的代码清单如何联系起来呢？因为所有这些信息都包含在内，我们将在此基础上进行扩展。`Iron::new` 只接受一个函数，该函数接收一个参数并返回一个结果。那个参数是请求，返回值是响应。这就是一个 Web 服务器所需的全部。这使得 `iron` 能够比大多数应用程序启动和运行得更快，因为它不假设你需要全套功能才能使用它。我们传入的这个请求/响应函数被称为**处理器**，`rust` 生态系统允许大量** crates **来定制其功能；随着内容的进行，我们将使用各种处理器。

我喜欢使用 [`https://httpie.org/`](https://httpie.org/) 这个应用程序来测试我的代码。它让发出请求和阅读响应变得更容易一些。因此，本书中的大多数示例都将使用它。

## 重定向

另一个特性是我们可以将端点重定向到另一个服务器，如代码清单 2-2 所示。

```
use iron::prelude::*;
use iron::{status, Url};
use iron::modifiers::Redirect;
use router::Router;
fn main() {
    let url = Url::parse("http://rustfortheiot.com").unwrap();
    Iron::new(move |_: &mut Request| {
        Ok(Response::with((status::Found, Redirect(url.clone()))))
    }).http("localhost:3000");
}
```
代码清单 2-2
将所有请求重定向到 rustfortheiot.com

你可以重定向所有或部分端点；在这个例子中，我们只创建了一个处理器来使用。

## 响应码

`Iron` 拥有标准系列的响应码，可用于响应端点。你在大多数示例应用程序中看到的默认值是 `status::Ok`；这对应于 `200` 状态码，但所有状态码都可以通过 `iron::status` 使用，它引入了底层 `hyper` 库的 `hyper::status::StatusCode`。要使用不同的状态码，你可以简单地像代码清单 2-3 中那样更改响应创建。

```
Ok(Response::with(status::Created));
```
代码清单 2-3
使用不同的状态码

或者在代码清单 2-4 中是一个更复杂的请求，它在发生内部异常时返回 `500`，当一切通过时返回 `200`。

```
extern crate iron;
use iron::prelude::*;
use iron::status;
fn echo(request: &mut Request) -> IronResult<Response> {
    // let body = request.get_body_contents().map_err(|e| {
    let body = request.body.map_err(|e| {
        IronError::new(
            e,
            (status::InternalServerError, "Error reading request"),
        )
    })?;
    Ok(Response::with((status::Ok, body.clone())))
}
fn main() {
    Iron::new(echo).http("localhost:3000");
}
```
代码清单 2-4
使用不同的状态码进行响应

## 解析参数

下一个常见概念是检索参数。在 RESTful 应用程序中，几乎所有你处理的请求都需要提交参数。`Iron` 在一些中间件 crate 的帮助下，支持以三种不同的方式检索请求参数。以下是你可以检索请求参数的三种方式：

1.  标准的 URL 编码查询或 POST 参数 – 这是转换为多个参数的标准表单数据。

2.  REST 参数 – 这些是 REST 字符串本身的参数；如果你有 `http://app/add/:id`，你希望能够访问 `id` 参数。（注意：这不是一个真实的 URL，只是一个示例。）

3.  通过主体传递的 JSON 数据 – 这正日益成为向 RESTful 端点发送数据请求的更标准的方式之一。

让我们逐一介绍如何以这些方式检索参数。

### 参数解析

让我们从第一项开始，经典老式的参数解析。但参数解析到底是什么？当我们谈论参数解析时，我们实际上指的是你在任何 Web 应用程序中接收的四种不同类型的参数：

*   JSON 数据（Content-Type: `application/json`）

*   URL 编码的 GET 参数

*   URL 编码的 Content-Type: `application/x-www-form-urlencoded` 参数

*   多部分表单数据（Content-Type: `multipart/form-data`）

这些是几十年来用于检索属性的典型参数。我们可以使用 `params` 插件来获取所有这些不同的参数；你可以用代码清单 2-5 中列出的 crate 安装该插件。

```
params = "0.8.0"
```
代码清单 2-5
添加 params 插件，在文件 Cargo.toml 中

现在我们已经安装了 `params` crate，我们可以用它来获取参数。

*   ➀ 从 `params` crate 引入 `Params` 和 `Value` 以供使用。

*   ➁ 这行代码将参数转换为键值对映射。

*   ➂ 最后一部分将遍历该映射并找到你正在使用的属性。

```
use params::{Params, Value, Map}; ①
let map = req.get_ref::<Params>().unwrap(); ②
const COMMENT_FIELD: &str = "comment";
fn get_comment(map: &Map) -> String {
    let x: &str = match map.find(&[COMMENT_FIELD]).unwrap() { ③
        Value::String(s) => s.as_ref(),
        _ => "none",
    };
    String::from(x)
}
```
代码清单 2-6
使用 params 插件检索，在文件 src/actions/comment.rs 中

就是这样了；它不像人们希望的那么简单，但你可以复用这个方法。这里需要注意一点，在这段代码序列中，我传入的是映射，而不是请求；这是因为我需要在之后复用请求来获取 REST ID，而尝试传递可变请求会导致太多的借用问题。



#### URL REST 解析

RESTful 接口的使用流行已有十多年了，我们仍然经常需要解析端点。对于我们的添加评论功能，其端点在清单 2-7 中的路由器中定义。

```
add_comment: put "/comment/add/:media_item_id" => comment::add,
清单 2-7
包含 ID 的路由器定义，位于文件 src/http.rs
```

你可以看到 URL 中传入了一个 `media_item_id`；这将是数据库的 UUID 主键。为了在评论控制器内部访问这个 ID，我们将使用请求扩展来从中提取路由器对象，如清单 2-8 所示。

```
fn find_media_id(req: &Request) -> Uuid {
let id: &str = req.extensions.get::().unwrap()
.find("media_item_id").unwrap();
Uuid::parse_str(id).unwrap()
}
清单 2-8
包含 ID 的路由器定义，位于文件 src/actions/comment.rs
```

#### JSON 解析

最后是 JSON 解析，同样有相应的库。这个库用于将请求体解析为 JSON 数据。应用程序根据需要，将传入的原始 JSON 解析为三种不同的类型：

1.  原始 – 解析为原始字符串；如果你只是将结果存储到数据库或返回给另一层，这很有用。

2.  JSON – 可以解析为 JSON 对象。如果你想以 JSON 形式重用数据、在 JSON 中创建搜索，或者更重要的是，它是非结构化数据但包含处理所需的某些字段时，这会很有用。

3.  结构体 – 对于你计划存储在数据库或在结构体上使用实现的数据，此方法非常有效。这也是我们将要展示的示例（因为将来，这个结构体将有一个 `impl` 用于保存到数据库）。

对于我们的应用程序，我们将使用 `upload_svc` 来接收媒体文件；它会将媒体处理成原始数据，然后发送给 `retrieval_svc` 进行存储。在清单 2-9 中，我们定义了媒体数据的结构体，它将 1:1 模拟我们将从中接收的 JSON 数据。

*   ➀ 仅针对图像对象填充。
*   ➁ 仅针对视频对象填充。
*   ➂ 在我们讨论数据库之前的占位符。

```
use crate::database::PgPooled;
use crate::models::metadata::{Image,Video};
use serde_derive::Deserialize;
use crate::database::{MediaEnum, LocationEnum};
#[derive(Deserialize, Debug, Clone)]
pub struct MediaDataAdd {
pub id: Uuid,
pub name: String,
pub media_type: MediaEnum,
pub location: String,
pub location_type: LocationEnum,
pub size: i32,
pub device_id: Uuid,
pub image_data: Option, ①
pub video_data: Option ②
}
#[cfg(feature = "ch02")]
impl MediaDataAdd {
fn save(self: Self, pool: &PgPooled) {} ③
}
清单 2-9
模拟将接收记录的 MediaData 结构体，位于文件 src/actions/media_data.rs
```

图像和视频字段使用 Option 类型是因为我们只会接收到图像或视频中的一种数据。现在在清单 2-10 中，我们将接收 JSON 字符串；让解析器运行，然后调用 `MediaData.save`。

*   ➀ 允许你向请求体解析器传入一个结构体，以便从请求体创建该结构体。
*   ➁ 允许我们将渲染后的结构化请求体作为对象来使用。这个方法我们尚未实现，但稍后会做。
*   ➂ 返回 400 错误代码。
*   ➃ 返回 500 错误代码。

```
pub fn add(req: &mut Request) -> IronResult {
info!("-- add media data --");
let json_body = req.get::();
info!(">>>> JSON ::: {:?}", json_body);
let struct_body = req.get::>(); ①
match struct_body {
Ok(Some(media_data)) => {
info!("Parsed body:\n{:?}", media_data);
media_data.save(&req.db_conn()); ②
Ok(Response::with((status::Ok, "OK")))
},
Ok(None) => {
warn!("No body");
Ok(Response::with(status::BadRequest)) ③
},
Err(err) => {
error!("Error parsing meta data :: {:?}", err);
Ok(Response::with(status::InternalServerError)) ④
}
}
}
清单 2-10
使用请求体解析器的 media_datas 添加函数，位于文件 src/actions/media_data.rs
```

你会注意到，这个函数有三种不同的返回状态。第一种是请求体被成功解析，我们就可以对解析后的 JSON 执行操作。下一种是我们没有收到任何 JSON 请求体，因此我们返回一个 300。最后，解析数据时出现问题；这可能是由于某些内部问题，或者更可能是数据不符合我们预期的格式。

#### 路由

我相信你已经在前面的例子中注意到，无论提供什么路径，我们都将整个站点绑定到一个处理器上。这对于示例来说很好，但在实际生活中，我们通常会有多个通往应用程序的路径。我们将使用一个插件来帮助我们进行路由。路由通过 `router` crate 处理，可以通过清单 2-11 安装。

```
router = "0.6.0"
清单 2-11
将 router crate 添加到 Cargo.toml
```

设置路由相当容易；定义一个路由只需要三样东西：一个唯一的键、实际的路径以及你路由到的服务。可以通过调用 `struct` 及其 `impl` 来创建路由器，或者使用一个宏，这样更容易阅读；我们将使用宏。在清单 2-12 中，我们将为下载服务添加路由；它们包括一个健康检查、一个将接收 JSON 和 MultiPart 文件的上传服务，以及一个仅接收 ID 的下载服务。

*   ➀ 这是返回的结构体。
*   ➁ 这允许我们使用该宏。
*   ➂ 使用 `move` 允许我们向 `upload` 传递一个除 `Request` 之外的参数。

```
use router::{Router}; ①
use router::router; ②
fn create_routes(url: &str) -> Router {
let owned_name = format!("{}", url).to_owned();
router!(
health: get "/healthz" => health,
upload: post "/upload/:device_id" => move | request: &mut Request | upload(request, &owned_name), ③
download: get "/download/:id" => download)
}
清单 2-12
上传服务的路由，位于文件 src/http.rs
```

这里创建的是一个处理器，很像我们创建单个请求时那样，但这个处理器根据请求路径将请求委派给各个处理函数。为了激活路由器，需将其设置为请求的处理器，如清单 2-13 所示。

```
Iron::new(router).http("localhost:3000").unwrap();
清单 2-13
上传服务的路由
```

当我们启动应用程序中的服务器时，我们将通过命令行向应用程序传递变量和 URL 参数，而不是硬编码。



## 中间件

最后，我们将以贯穿本章讨论的内容——**中间件**——来结束关于 Web 的讨论。中间件正是让我们能够结合宏实现所有额外功能的关键。我们将在下一节添加更多中间件到混合使用中，但让我们先通过几个中间件示例来更好地理解如何使用它以及它的作用。我们有用于处理传入请求和传出响应的**处理器**；中间件则与这些处理器协同工作，以控制请求的处理流程。中间件处理器将作为围绕你的操作控制流的普通包装器。其目的是操纵请求和响应，甚至控制是否应使用处理器。我们可以创建三种类型的中间件：

1.  `BeforeMiddleware`（前置中间件）—— 这种中间件在你的操作被处理之前运行。它可以通过`req.extensions`的`TypeMap`向请求添加功能，例如已登录用户的信息、数据库连接或任何你想要的东西。它还可以控制流向操作的流程，就像`router`中间件那样，甚至可以在授权等情况下决定你是否继续前进。
2.  `AroundMiddleware`（环绕中间件）—— 这种中间件环绕在处理器周围，用于操纵`Response`对象本身。它可以改变传递给后续处理器的`Response`。
3.  `AfterMiddleware`（后置中间件）—— 这与`AroundMiddleware`类似，不同之处在于它不是用于改变响应，而是用于更改响应头、记录日志等。

创建中间件实际上相当容易；我之前讨论的每种类型都是**特征**（trait）。你只需要创建一个结构体来实现你想要使用的那个特定特征；如果有必要，你的结构体甚至可以实现多个特征。

### 日志中间件

让我们从一个基本的例子开始，如清单 2-14 所示；它只是使用了`BeforeMiddleware`和`AfterMiddleware`来围绕请求执行日志记录。我们将在调用操作之前和之后执行`println`（我们不会在部署的代码中使用此代码，但它在这里作为我们的第一个示例）。

*   ➀ 创建一个将存储我们中间件的结构体。
*   ➁ 为该结构体实现`BeforeMiddleware`特征。
*   ➂ 为该结构体实现`AfterMiddleware`特征。

```
/// 日志示例
/// 示例来源：https://github.com/iron/iron
use iron::{typemap, BeforeMiddleware, AfterMiddleware};
use iron::prelude::*;
pub struct LoggerMiddleware; ①
impl BeforeMiddleware for LoggerMiddleware { ②
    fn before(&self, req: &mut Request) -> IronResult<()> {
        println!("Log - Before Start");
        Ok(())
    }
}
impl AfterMiddleware for LoggerMiddleware { ③
    fn after(&self, req: &mut Request, res: Response) -> IronResult<Response> {
        println!("Log - End Start");
        Ok(res)
    }
}
Listing 2-14
简单的日志中间件
```

至此，一个完整的中间件就创建好了；然而，它还没有连接到我们的系统。为此，我们将假设我们也定义了路由器。如果没有路由器，这将只是一个任意的操作处理器。但我们将使用**链**来创建一个被调用的处理器链。这将允许我们添加多个处理器。我们现有的创建应用程序的代码如清单 2-15 所示。

```
let router = create_routes();
Iron::new(router).http("localhost:3000");
Listing 2-15
基本的现有应用程序
```

现在，我们将使用`chain`来构建一个围绕处理器的前置和后置链。在清单 2-16 的`chain`中，我们需要指定我们创建的`struct`是用于前置、后置还是环绕中间件。

*   ➀ 将我们的路由器挂载到`/`路径；我们同样可以轻松地将其挂载到`"/api"`，这在 Web 应用程序中相当常见。因此，调用任何端点都将类似于`"/api/healthz"`。
*   ➁ 使用挂载点作为处理器来创建链；如果只有一个处理器，我们可以使用路由器或单个处理器。
*   ➂ 将具有`BeforeMiddleware`的结构体附加到链上，以便在链开始之前运行。
*   ➃ 将具有`AfterMiddleware`的结构体附加到链上，以便在链开始之后运行。
*   ➄ 现在，链中也包含我们的挂载点，而挂载点包含了我们的路由，我们将其绑定到端口`3000`以执行。

```
use mount::Mount;
use iron::prelude::Chain;
let router = create_router();
let mut mount = Mount::new();
mount.mount("/", router); ①
let mut chain = Chain::new(mount); ②
chain.link_before(LoggerMiddleware); ③
chain.link_after(LoggerMiddleware); ④
Iron::new(chain).http("localhost:3000"); ⑤
Listing 2-16
在处理器周围包装一个链
```

一旦这一切运行起来，你就拥有了一个支持路由并带有日志中间件的 Web 应用程序。

### 计时器中间件

让我们看一个稍微复杂点的例子，计时器示例。这个例子展示的是，在前置中间件中，我们不仅可以检索和使用请求，还可以在请求上插入值，这些值随后可以在其他中间件或我们的处理器中使用。我们实质上是将这些值存储到一个键/值存储中。如果你在请求上使用通用映射来设置属性，随着添加越来越多的中间件，这可能会带来很多问题。在编译时很难知道一个键是否被多次覆盖。我们改为使用`typemap::Key`对象，该对象随后被设置为我们模块中的一个`struct`。因此，每当我们引用这个键时，我们都会使用该结构体。这也允许我们创建可以被中间件使用的复杂对象。该`struct`本身可以包含多个值，并具有其他函数的实现。当我们下一节讲到`diesel`时，我们将看到一个更复杂的例子，它将中间件设置为在处理器中检索数据库连接，但在清单 2-17 中，我们只想启动一个计时器，然后能够在`AfterMiddleware`中检索它。

*   ➀ 创建将保存我们开始计时器的结构体。
*   ➁ 实现`typemap::Key`将允许我们使用这个结构体在`req.extensions`中设置。
*   ➂ 使用`req.extensions`添加功能，传入`ResponseTime`结构体及其当前时间（以毫秒为单位）的值。
*   ➃ 从扩展中检索我们在`BeforeMiddleware`中设置的`ResponseTime`。

```
// 复制自 https://github.com/iron/iron
use iron::prelude::*;
use iron::{typemap, AfterMiddleware, BeforeMiddleware};
use time::precise_time_ns;
pub struct ResponseTime; ①
impl typemap::Key for ResponseTime { type Value = u64; } ②
impl BeforeMiddleware for ResponseTime {
    fn before(&self, req: &mut Request) -> IronResult<()> {
        req.extensions.insert::<ResponseTime>(precise_time_ns()); ③
        Ok(())
    }
}
impl AfterMiddleware for ResponseTime {
    fn after(&self, req: &mut Request, res: Response) -> IronResult<Response> {
        let delta = precise_time_ns() - *req.extensions.get::<ResponseTime>().unwrap(); ④
        println!("Request took: {} ms", (delta as f64) / 1000000.0);
        Ok(res)
    }
}
Listing 2-17
计时器示例
```

就这样，一个简单的计时器就添加好了，用于监控你的特定路由运行了多长时间。随着章节的推进，我们将添加更多的中间件，一些是开箱即用的 crate，另一些是自定义的。



## 使用 Diesel 连接数据库

与我们在选择 Web 框架时类似，在 Rust 中调用数据库也有多种框架可供选择。许多模块都致力于连接特定的数据库。虽然在本应用程序中我们只连接到特定的数据库，但我希望使用一个功能更全面的、支持对象关系映射 (ORM) 的框架。而像大多数框架一样，有一个框架脱颖而出，那就是 Diesel。Diesel 是一个文档完善、功能齐全且可扩展的框架，非常适合我们的应用程序。

本示例应用程序使用的模式将与我们最初为应用程序使用的模式相同（我们将在添加功能的过程中进行一些更改）。但这将帮助我们在将其集成到 Web 应用程序之前，能够测试并熟悉 Diesel。大部分应用程序可以原封不动地集成进去，但我们会在此过程中进行一些细微的更改，以配合我们的工作。

作为参考，Diesel 主页 [`https://diesel.rs/`](https://diesel.rs/) 提供了出色的入门指南以及 API 文档，这对新手甚至有经验的用户来说都是无价之宝。

### 入门指南

在开始编写实际代码之前，让我们确保已安装必要的工具。根据第 1 章，你应该已经安装了 `cargo`，但还有一个 `diesel` 命令行工具，它在运行迁移和部署应用程序时非常有用。

要安装命令行界面，请运行：

```
cargo install diesel_cli
```

如果运行此命令时遇到问题，可能是因为你没有安装 `diesel` 的数据库后端库。如果是这种情况，你需要先确保已安装 `Postgres` 库文件（或 MySQL，但我们只关心 Postgres）。

由于我们使用它来连接 Postgres，你还需要安装 `Postgres`（至少是库文件）。你可以用任何你喜欢的方式安装；我最常用的安装方式是使用 Homebrew，但这只适用于 OSX 和 Linux 计算机。如果你有这些系统，我相信你已经安装了 Homebrew；如果没有，可以访问 [`https://brew.sh/`](https://brew.sh/) 获取安装说明。安装好 `brew` 后，你可以为你的 Mac 或 Linux 系统安装 `postgresql`：

```
brew install postgresql
```

之后，你可以尝试重新安装你的 `diesel_cli` 应用程序，并指定 postgres 特性：

```
cargo install diesel_cli --no-default-features --features postgres
```

最后，如果以上步骤都不起作用，也不要太担心；你仍然可以继续；只需明白当我们提到使用 `diesel` CLI 时，你将需要手动执行操作。我们将主要使用 CLI 来设置数据库并相应地运行迁移脚本。

### 配置应用程序

在一个新的或现有的应用程序中，让我们在清单 2-18 中添加 diesel 依赖项；你可以将其添加到我们已经开始构建的应用程序中。

```
# 启用 Number 特性，这允许我们使用可以替代 f64 的 big decimal
# serde_json: 使用 JSONb 所必需
# uuidv07: 更高版本的 uuid 所必需（在 master 版本中已更改为仅 uuid）
diesel = { version = "¹.4.4", features = ["postgres", "r2d2", "chrono", "uuidv07", "numeric", "serde_json"] }
dotenv = "0.15.0"
```

**清单 2-18** 在 `Cargo.toml` 中添加依赖项

你会注意到两点，除了标准的添加项，你还会看到 `features`。我们需要为你所使用的对应数据库激活相应的特性。在我们的例子中，我们使用的是 `postgres`。我还包含了 `dotenv`；这对于我们的 `diesel` 不是必须的，但我们的连接脚本将需要它来读取我们将通过环境变量设置的数据库 URL 变量。

### 创建数据库表

我们已经配置好 `cargo`；让我们开始编写一些简单的数据库插入代码。`Diesel` 有一个迁移的概念，这将有助于推动我们完成这个过程。迁移的设计允许创建和删除，因此如果你需要回滚更改，可以轻松做到。对于我们的场景，回滚操作将非常简单，只是删除表，但在一个完整的生产应用中，更新和删除操作甚至可以在列级别进行，并且可以移动数据。这取决于你来决定更新的复杂程度。

为了启动这个过程，我们首先需要创建迁移目录。迁移目录是可读的时间戳目录，末尾是我们正在创建的表的名称。我们可以手动创建这个目录，但让 `diesel` 为我们做会更容易一些。要创建第一个表，请从你的项目根目录运行以下命令：

```
diesel migration generate comment
```

这将反过来在 `migrations` 下创建一个包含时间戳 + `comment` 的目录，其中将有两个文件，即 `up.sql` 和 `down.sql`。up 文件用于 SQL 生成，down 文件用于回滚。让我们在清单 2-19 中创建一个 comments 表并为它添加两个字段。

```
CREATE TABLE comments (
id SERIAL PRIMARY KEY,
body TEXT NOT NULL,
media_item_id UUID NOT NULL references media_datas(id),
created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
)
```

**清单 2-19** 我们的用于创建 comments 表的 SQL

清单 2-20 是一个相当简化的示例，但清楚地说明了我们正在构建的内容。`down.sql` 将简单地列出我们用于删除 comments 表的语句。

```
DROP TABLE comments;
```

**清单 2-20** 用于删除 comments 表的 SQL



#### 使用 Docker 生成数据库

现在我们已经有了数据库的起点，下一步将是生成表；但要做到这一点还需要几个步骤。最重要的一步当然是我们需要一个数据库来写入数据。如果你已经安装了 Postgres 并且想使用那个实例，你可以跳过下一部分，但我个人更喜欢这种方法，而不是让 Postgres 一直运行。

如果你和我一样，你会在笔记本电脑上完成相当多的工作，但你也在那里进行相当多的项目。你可能某天在写一个 Postgres-Rust 应用；另一天，你可能想为另一个客户演示一个 Redis+Mongo+Spring 应用。你的需求在变化，而我不想养成总是要记住我配置了哪个数据库、从哪里拉取、我是用 brew 装的一个还是用另一个包管理器安装的这样的习惯。让你生活更简单的解决方案是 `docker`。`Docker` 是一个出色的镜像容器，市面上有很多自定义镜像。除了默认的 `postgres` 镜像，你甚至可以找到内嵌了数据库信息的 `postgres` 镜像，这实际上正是我们想要用于执行未来地理信息系统（GIS）查询的。你可以使用的默认镜像是 `postgres`，但我们想要一个带 GIS 的，所以我们将使用 `mdillon/postgis`。

无需过多深入 `docker`（我们将在第 7 章详细介绍），`docker` 包含远程和本地的镜像仓库。远程仓库适合存储你想分享的已知镜像，而本地则允许保存这些镜像的本地副本或你需要使用的镜像。基本上对我们来说，我们可以保存所有我们可能想运行的不同数据库、工具和应用程序的镜像。但现在，让我们坚持安装 `postgres`。在清单 2-21 中，我们在 docker 容器中运行该镜像。

*   ➀ 创建一个桥接网络，便于让多个 docker 镜像相互通信。
*   ➁ 拉取 Postgres 数据库。
*   ➂ 运行 docker 镜像命令。

```
docker network create -d bridge iot ①
docker pull postgres ②
docker run --name rust-iot-book --net=iot --volume ~/.docker/volumes/postgresgisiot:/var/lib/postgresql/data -p 5433:5432 -e POSTGRES_USER=user -e POSTGRES_PASSWORD=password -e POSTGRES_DB=rust-iot-db -d mdillon/postgis ③
Listing 2-21
下载 Postgres GIS 并运行它
```

确保你在应用程序中使用的数据库是这里创建的那个；由 `diesel` 创建的那个没有激活 GIS，会影响我们在下一章中的应用。

第 1 行会将 `postgres` GIS 数据库拉取到我们本地的 `docker` 镜像仓库。第 3 行则更有趣一些；这是实际启动数据库的地方。你本可以用简单的 `docker run mdillon/postgis` 来启动它，但那不会有太大帮助。理解这里发生了什么很重要。所创建的镜像不是作为本地应用程序运行的；它是在其自己的虚拟机（VM）中的独立镜像里运行的。因此，它写入的文件和绑定的端口默认情况下用户是无法访问的，除非我们明确说明，那么我们如何实现这一点呢？我们向 `run` 命令传递参数。让我们看看这些参数各自的作用：

`--name` – 这将为我们提供一个简便的名称，以便在初次运行容器后启动和停止服务器，并能给运行中的容器起一个名字（而不是一个 docker ID）。现在我们将能够使用名称 `rust-iot-book` 来启动/停止服务器。

`--volume` – 正如我之前所说，镜像并非运行在我们的本地环境中；然而，我们可能希望镜像能够访问本地卷。这出于多种原因。在传统应用中，你可能想共享数据，但在这里，主要是为了让我们能够在启动、停止和计算机重启之间持久化数据。在 `postgres` 中，`/var/lib/postgresql/data` 是存储数据库底层数据的地方。这就是为什么我们将一个本地文件夹映射到那个目录，这样在停止时，我们不必重新创建数据。

`-p` – 我之前提到过，容器在自己不对外部环境（即我们的本地环境）暴露的环境中运行。对于数据库来说，这对我们不可行；我们从命令行运行的 Rust 应用将永远无法读写数据库。这个参数的作用是给你一个“从”和“到”的端口映射，以暴露端口。`postgres` 应用的端口是 `5432`，所以我们必须将那个作为“到”端口，但为了简单起见，我将“从”端口也设为同样的。简单来说，可以把 `5433:5432` 理解为 `本地端口:docker 端口`。我将其设置为转发到端口 5433，因为 PostGis 可能与你已安装的现有数据库冲突，我想让这个过程无缝衔接。

`-e` – 你会注意到我们的调用中有多个 `-e`，正如你可能猜到的，这代表环境变量。这些是应用程序在启动时将使用的环境变量。对于 `postgres`，这些将创建一个名为 `diesel_demo` 的默认数据库，并创建一个名为 `user`、密码为 `password` 的用户；不过这个账户将允许我们在运行 `diesel` 脚本时在应用程序中动态创建更多的模式。

`-d` – 最后，一个更重要的选项是 `-d`；这指定了我们将用来启动虚拟机的 docker 镜像。这就是我们的 `postgres` GIS 数据库。

这组命令将启动应用程序；让我们再过一遍一些在使用 `docker` 时你会发现有用的命令。

##### Docker 运行中的容器

如果你想查看所有正在运行的 docker 容器，可以输入 `docker ps`，你将获得一个所有容器的列表，以及它们的创建时间和已运行时长。

##### 停止 Docker

如果你想停止运行的容器，可以使用 `docker stop rust-iot-book` 来停止我们之前创建的镜像。

##### 启动 Docker

如果你手动停止了 docker 容器，或者它因为重启而停止了，你可以重新启动它。（注意：重启不会自动重启容器）。幸运的是，你不需要运行前面那串长长的脚本，因为容器已经创建好了；你只需运行 `docker start rust-iot-book`，它就会使用我们之前设置的所有参数再次启动镜像。



### 运行生成脚本

现在回到 `diesel`。我们已经创建了迁移脚本并启动了一个 `postgres` 实例；我们现在已准备好设置数据库并运行迁移；只需要再做几件事来准备就绪。

Diesel 提供了相当多的机制来帮助自动化创建数据库，但要利用它们，我们必须告诉它数据库的位置。你可以通过系统上的环境变量来做到这一点，但最简单的方法是像清单 2-22 所示的那样，在项目根目录下创建一个 `.env` 文件。

```
DATABASE_URL=postgres://user:password@localhost:5433/rust-iot-db
清单 2-22
我们在文件 .env 中设置的包含数据库 URL 的环境变量
```

这会设置一个名为 `DATABASE_URL` 的环境变量，`diesel` 将读取它并用来创建数据库。前面的例子使用了我们之前创建的用户名和密码，并创建了一个名为 `diesel_db_example` 的数据库模式。现在我们已准备好使用其余的 `diesel` 命令来创建数据库。

首先需要做的是设置数据库，通过运行 `diesel setup` 命令来完成；这个命令会做几件事。它将在你的数据库中创建一个模式（假设有权限这样做），并且还会运行你的初始设置脚本。这将创建一个名为 `00000000000000_diesel_initial_setup` 的文件夹，其中包含 `up.sql` 和 `down.sql`，位于 `migrations` 文件夹内，就像我们的其他迁移一样（选择这个文件夹名称是为了确保它总是最先运行）。该文件添加了一个基本项，如清单 2-23 所示。

```
CREATE OR REPLACE FUNCTION diesel_manage_updated_at(_tbl regclass) RETURNS VOID AS $$
BEGIN
EXECUTE format('CREATE TRIGGER set_updated_at BEFORE UPDATE ON %s
FOR EACH ROW EXECUTE PROCEDURE diesel_set_updated_at()', _tbl);
END;
$$ LANGUAGE plpgsql;
CREATE OR REPLACE FUNCTION diesel_set_updated_at() RETURNS trigger AS $$
BEGIN
IF (
NEW IS DISTINCT FROM OLD AND
NEW.updated_at IS NOT DISTINCT FROM OLD.updated_at
) THEN
NEW.updated_at := current_timestamp;
END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;
清单 2-23
展示我们数据库的初始化脚本
```

这还会添加一个触发器，如果你的表中有 `updated_at` 列，它会自动更新该列。这使得让数据库自动更新你的 `updated_at` 字段变得简单而有用。

在你的应用程序中运行 `diesel setup` 后，你可以选择运行几个命令：

*   `diesel migration pending` – 这将让我们知道是否有任何需要应用到数据库但尚未应用的迁移。系统跟踪我们是否有迁移的方式是通过检查数据库表 `_diesel_schema_migrations`，该表会跟踪已运行的迁移。

*   `diesel migration run` – 此命令将运行任何待处理的迁移。

*   `diesel migration list` – 此命令列出所有已运行的迁移以及任何处于待处理状态的迁移。随着你拥有越来越多的数据库表和迁移，这变得很有用。

*   `diesel migration revert` – 最后，有时可能需要回退一个迁移；这通常发生在设计阶段，当你意识到想要更改已创建的内容，或者想要撤销某个迁移时。此命令只会回退上一次提交的更改，但可以重复运行以回退后续的更改。

还有许多其他命令，但这些是你最常使用的。

### 模式文件

运行前面的脚本会产生几个副作用。第一个是当你运行 `diesel setup` 时，它还会创建一个 `diesel.toml` 文件。这个文件包含很多我们不会在此讨论的配置，但你可以在 [`http://diesel.rs/guides/configuring-diesel-cli/`](http://diesel.rs/guides/configuring-diesel-cli/) 上了解更多信息。它的主要作用是定义 `schema.rs` 的文件路径。

`schema.rs` 实际上是一个生成的文件，它将包含基于我们数据库迁移的表定义。这些定义被封装在一个 Rust 宏中，我们将使用它来在 Rust 代码中进行 ORM 查询、更新等操作。当我们涉及到数据库枚举时，我们实际上需要直接修改这个文件。清单 2-24 展示了对手动修改后的样子。

```
table! {
comments (id) {
id -> Int4,
body -> Text,
media_item_id -> Uuid,
created_at -> Timestamp,
updated_at -> Timestamp,
}
}
table! {
health_checks (id) {
id -> Int4,
device_uuid -> Uuid,
data -> Jsonb,
user_id -> Uuid,
created_at -> Timestamp,
updated_at -> Timestamp,
}
}
清单 2-24
展示通过添加我们的评论表生成的数据库模式
```

如你所见，这告诉了 `Rust` 表名以便引用、属性及其类型，以及主键的类型。稍后，我们还会看到一个包含连接和其他属性的例子。但首先，让我们学习如何对它进行基本的查询、更新、插入和删除操作。

### 基础知识

在我们开始深入探讨如何在 `diesel` 中进行查询之前，我认为应该讨论一下 `diesel` 与其他 ORM 之间的一些根本区别。大多数 ORM 遵循一个非常典型的模型，即把数据库关系映射到具体的对象。所以，如果你有一个 `comments` 表，你就会有一个 `comment` 对象/结构体/类，无论你的系统使用什么来存储对象。这些关系往往是 1:1 的；对于每一个 `comment` 表，你对应一个 `comment` 结构体，然后你用它来完成所有事情——添加、删除、更新、修改、查询等等。但这在 `diesel` 中并不一定，也往往不是这样。你会为你试图完成的任务创建一个结构体，因为通常字段会不同；然后你使用特性（traits），这样该结构体就知道它能做什么，是否能查询、插入等等。这样做的原因之一是因为在插入时你可能没有 `id`，但在查询时你会有。乍一看，这似乎很奇怪，但在实践中，它让事情变得简单而有用，而且由于你可以轻松地将多个结构体放在一个文件中，你的代码仍然保持非常有条理。



### 插入

现在我们已经设置好了所有内容，首先要做的就是向数据库插入数据。有多种不同的方法可以实现；我们将在这里介绍其中的几种。

我们的第一个示例见清单 2-25；你可以通过单独传入列类型然后在表上设置它们来创建数据库记录。这种方法对于插入数量较少或临时执行的操作来说很简单。

*   ➀ 这段代码中的 `body` 代表 `schemas::table` 中的 `body` 字段。

*   ➁ 你可以选择要返回的列；`id` 是最常见的选择，因为它在插入时对于序列化数据库类型是未知的。

*   ➂ 你必须为 `id` 指定类型，在本例中是 `i32`。

*   ➃ 检查结果返回值，如果未创建任何内容则返回 -1。

```rust
pub fn add(conn: &PgPooled, media_id: Uuid, bod: String) -> i32 {
    use diesel::{RunQueryDsl, ExpressionMethods};
    use diesel::insert_into;
    info!("insert into the comment database");
    match insert_into(comments)
        .values((body.eq(bod), media_item_id.eq(media_id))) ①
        .returning(id) ②
        .get_result(&*conn) { ③
        Ok(val) => { ④
            val
        },
        Err(e) => {
            warn!("insertion failed, likely invalid reference : {}", e);
        }
    }
}
```
清单 2-25
创建一条评论并传入字符串，文件位于 `src/models/comment.rs`

另一种插入方式是使用宏让一个 `struct` 具备插入能力；这个结构体将是完整记录的一个子集，像序列主键、自动创建的日期这样的字段不属于该结构体。该结构体只包含我们计划插入的内容。此外，在清单 2-26 中，我们使用了一个 `diesel` 宏使其可用于插入。

```rust
use diesel::Expression;
// need to bring in the comments module for this to work
#[derive(Insertable, Queryable, PartialEq, Debug)]
#[table_name="comments"]
pub struct NewComment {
    pub body: String,
    pub media_item_id: Uuid,
}
```
清单 2-26
创建一个新结构体，其上使用了宏 `derive(Insertable)` 用于插入，文件位于 `src/models/comment.rs`

有了清单 2-27 中的那个对象，你就可以将其传递给你的函数并直接保存到表中；我们将在第 3 章中使用这种方法来插入媒体数据信息。

```rust
fn create_comment_execute(conn: &PgConnection, c: &NewComment) -> usize {
    use schema::comments::dsl::*;
    let inserted_rows = insert_into(comments)
        .values(c)
        .execute(&*conn)
        .unwrap();
    inserted_rows
}
```
清单 2-27
传入一个对象以添加到表中

或者在清单 2-28 中，我们本可以保存它，但同时也返回结果对象。

```rust
insert_into(comments)
    .values(c)
    .get_result(&*conn)
    .expect("please don’t error out")
```
清单 2-28
传入一个对象以添加到表中

### 删除

删除也是一个相当简单的任务。我们可以基于表上的任何属性进行删除。不过在清单 2-29 的示例中，我们将基于 ID 删除，因为这是最常用的场景。

```rust
pub fn delete(conn: &PgPooled, comment_id: i32) -> DbResult {
    use diesel::{QueryDsl, RunQueryDsl, ExpressionMethods};
    use diesel::delete;
    //use diesel::prelude::*;
    let result = delete(comments.filter(id.eq(comment_id)))
        .execute(&*conn);
    match result {
        // Convert since we get it as Usize
        Ok(rows_deleted) => Ok(rows_deleted as u32),
        Err(error) => Err(error),
    }
}
```
清单 2-29
从数据库中删除一个对象，`src/model/comment.rs`

你会注意到我们还捕获了结果，并使用匹配器检查结果以确定删除的行数，这样我们就知道行是否被删除。

#### 查询

数据库的另一个常见操作是查询数据。这也可以通过多种方式处理。在连接之上构建了一个 DSL 层来执行查询操作，以及查找全部或按主键查找的调用。在清单 2-30 中，我们将检索所有已发布的帖子。

```rust
use diesel_demo::schema::posts::dsl::*;
let connection = establish_connection();
let results = posts.filter(published.eq(true))
    .limit(5)
    .load(&connection)
    .expect("Error loading posts");
println!("Displaying {} posts", results.len());
for post in results {
    println!("{}", post.title);
    println!("----------\n");
    println!("{}", post.body);
}
```
清单 2-30
从数据库查询

我们将在本书中根据需要，在讲到每个查询时介绍更多示例。

你的 `Queryable` 结构体字段必须与 `table!` 定义中的顺序相同。

**字段顺序**

使用 `#[derive(Queryable)]` 假设 `Post` 结构体上的字段顺序与 `posts` 表中的列顺序一致，因此请确保按照 `schema.rs` 文件中看到的顺序来定义它们。

### 使用枚举

在创建数据库应用程序时，我们通常有用于下拉框、选择器和任何属于类型的数据。通常有两种方式来表示数据。第一种是拥有一个与主表具有一对多关系的表。这对于可能经常更改的信息很有好处。即使数据不经常更改，该数据也可能仅用于显示目的。然而，通常数据永远不会更改，更重要的是，应用程序需要该数据来做出决策。以我们的应用程序为例，我们打算将数据存储在 S3 或本地文件存储中。我们还希望为处理音频、视频或照片数据提供不同的选项。我们在代码中通常通过枚举来处理这些情况，这也是我们在这里要处理的方式。不同的数据库对枚举的支持不同。MySQL 会让你使用带有序列的 `int` 来表示数据；然而，Postgres 确实有一个我们可以映射到该类型的枚举类型。我们还可以将一个枚举数组存储到一个字段中，以执行多选存储。这将允许我们比使用多表查询和多对多关系更快地查询数据库；通常需要执行此操作。我们如何做到这一点需要几个步骤，并不超级简单但也不过于复杂。枚举本身是 Rust 语言的一部分；我们只需要使用一个库将其挂钩到数据库中。在清单 2-31 中，我们定义了我们的位置枚举。

```rust
pub enum LocationEnum {
    S3,
    Local
}
```
清单 2-31
我们的位置枚举，用于确定是写入 S3 还是本地

这是一个相当简单的枚举，我们的代码中总共有三个。我们不会在书中包含所有示例，但它们将在本书的代码中。现在我们有了一个编写的枚举，让我们看看如何在 Postgres 中创建枚举。在 Postgres 中，我们可以创建自定义枚举类型，因此我们将从在清单 2-32 中创建三个这样的类型开始。

```sql
CREATE TYPE media_enum AS ENUM ('image', 'video', 'unknown');
CREATE TYPE location_enum AS ENUM ('s3', 'local');
CREATE TYPE media_audience_enum AS ENUM ('personal', 'friends', 'family');
```
清单 2-32
为数据库创建枚举类型

在这里，我们为不同类型的媒体、存储位置和受众类型创建了枚举。现在让我们将它们应用到我们的 `media_datas` 表中。但首先是 `media_audience`，我们确实可以将不止一个应用于一个媒体，所以让我们将其设为一个数组，以便可以保存多个。在清单 2-33 中，我们将媒体类型添加到 `media_datas` 表中。

```sql
media_type media_enum NULL,
location_type location_enum NOT NULL,
media_audience_type media_audience_enum[] NULL
```
清单 2-33
将 `media_datas` 添加到表中


## Diesel 派生枚举 crate

好的，现在我们的数据库已更新，枚举也已就位，是时候使用 Diesel 来整合这些变更了。默认情况下，Diesel 并没有紧密的集成；幸运的是，有一个 Diesel 枚举 crate 可以帮上忙。`diesel-derive-enum` crate (`https://github.com/adwhit/diesel-derive-enum`) 可以被添加到我们的 `Cargo.toml` 文件的 `dependencies` 部分，如清单 2-34 所示。

```
diesel-derive-enum = { version = "0.4", features = ["postgres"] }
清单 2-34
用于 diesel-derive-enum 的 crate
```

需要记住的一点是，由于每个数据库处理枚举的方式不同，您必须为正在使用的数据库激活相应的特性。在本例中，我们将使用 `postgres`；您也可以选择前面提到的 `postgres`、`mysql` 或 `sqlite`。然后，为了使用 `diesel_derive_enum`，我们需要像清单 2-35 中那样，将 `DbEnum` trait 应用到我们的枚举上。

```
#[derive(DbEnum, Debug, Eq, PartialEq, Deserialize, Clone)]
#[DieselType = "Media_Audience_Enum_Map"]
#[derive(GraphQLEnum)]
pub enum MediaAudienceEnum {
Personal,
Friends,
Family
}
清单 2-35
用于定义枚举
```

这个 trait 的作用是创建一个自定义类型，供 `diesel` 进行 schema 映射使用。默认情况下，该 trait 会使用 `enum` 的名称作为我们必须在 schema 中定义的自定义类型。但我们也可以像清单 2-36 中那样，创建我们自己的 `diesel` 类型名称。

*   将 `DbEnum` 和其他 trait 应用到此枚举上。
*   更改将要使用的 `diesel` 类型名称。
*   定义我们的枚举。

```
#[derive(DbEnum, Debug, Eq, PartialEq, Deserialize, Clone)] ①
#[DieselType = "Media_Enum_Map"] ②
#[derive(GraphQLEnum)]
pub enum MediaEnum { ③
Image,
Video,
Unknown,
}
清单 2-36
用于定义枚举
```

使用这个的真正目的在于，如果您想使用 diesel cli 的 `print-schema` 命令，CLI 会从数据库类型派生出该类型。在数据库中，我们通常使用下划线分隔类型，但在 `Rust` 结构体中，我们使用驼峰命名法。这会将数据库中的 `media_enum` 枚举类型对应到 Rust 枚举 `Media_enum`，因此它的用处就在于此。下一部分有点棘手——如何让这一切与我们的 schema 协同工作。在大多数情况下，您的 schema 是在运行迁移时生成的，并且每次运行新的迁移时都会被覆盖。然而，由于这些类型仅在创建 trait 时生成，我们必须手动修改 `schema.rs`，特别是包含枚举的 `table!` 宏。在清单 2-37 中，我们展示了对 schema 的修改。

*   ➀ 手动引入 diesel 的 sql 类型。
*   ➁ 我们在 `mod.rs` 文件中定义的三种枚举类型。
*   ➂ 使用我们自定义的 `diesel_type` 进行映射。
*   ➃ 我们的数组直接使用 `structs` 的名称，没有使用自定义覆盖。

```
table! {
// 手动编辑
use diesel::sql_types::{Integer, Array, Text, Bool, Timestamp, Nullable, Uuid}; ①
use super::Media_Enum_Map; ②
use super::Location_Enum_Map;
use super::Media_Audience_Enum_Map;
media_datas (id) {
id -> Uuid,
name -> Text,
note -> Nullable,
media_type -> Media_Enum_Map, ③
location -> Text,
location_type -> Location_Enum_Map,
device_id -> Uuid,
media_audience_type -> Array, ④
size -> Integer,
published -> Bool,
created_at -> Timestamp,
updated_at -> Timestamp,
}
}
清单 2-37
对 schema 的手动修改
```

可能最令人惊讶的是第 ① 点引入了 `sql_types`。但这是必要的；否则，一旦我们开始创建自定义类型，就无法再找到这些类型。至此，我们现在拥有了一个包含 schema 和可执行查询的数据库。

## 关系

Diesel 支持所有标准的关系类型：一对多、多对一和多对多。当您创建具有关系的数据库条目时，它会自动反映在 `schema.rs` 中，并可用于查询。清单 2-38 展示了添加到 `schema.rs` 的引用。

```
joinable!(comments -> media_datas (media_item_id));
清单 2-38
在 diesel 中显示关系
```


### 使用 UUID

大多数时候，我们的数据库主键是序列号，通常由数据库自身创建。这确保了数据库中的主键是一个唯一的数字。然而，这只在创建的数据对象只需要在插入时知道该主键的情况下有效。如果你正在使用一个读写分离的 **CQRS** 系统（正如我们将在后面几章中所做的那样），或者你有一个系统与另一个系统通信（这在微服务中很常见），并且它们需要在存储对象之前就知道该对象的主键，该怎么办？让我们审视一下我们的选择：

1.  如果系统 1 有数据，它会为该数据创建一个本地序列主键；当它调用系统 2 时，系统 2 可以在数据库中的一列存储系统 1 的 **ID**。这样，当系统 1 需要查询系统 2 时，它就有东西可以交互。
2.  在相反的情况下，系统 2 可以用它的主键响应，然后系统 1 可以存储它。
3.  使用 **UUID**。

前两种方法极其复杂且马虎；我们真正想做的是使用相同的主键，但对于一个可能不同的序列 **id**，我们该如何做到呢？答案是全局唯一标识符 (**UUID**)。**UUID** 使我们能够来回传输和存储数据。在我们的用例中，我们将在`upload_svc`中存储我们的媒体文件，然后将包括 **UUID** 在内的数据传输到`retrieval_svc`，这样我们就能始终在两者之间保持关联。

请注意，我们会将评论的主键保留为序列 **ID**，因为它仅通过`retrieval_svc`存储数据。

**UUID** 与`cargo`配合得很好，并且有一个很好的 **crate** 可以让 **UUID** 正常工作，所以让我们的数据库使用 **UUID** 的过程相当简单。清单 2-39 中的第 1 步是将主键从 **serial** 更改为 **UUID**；**UUID** 是 **Postgres** 中的一种类型，因此不需要自定义。

```sql
CREATE TABLE media_datas (
id UUID PRIMARY KEY,
Listing 2-39
Setting our primary key for the table
```

但是，我们确实必须稍微更改配置以让`diesel`知道我们要使用 **UUID sql** 类型。在你的`diesel`依赖项中，你必须激活 **UUID** 特性并引入 **UUID crate**，尽管后者只是为了让我们可以创建 **UUID**。（注意：在前面的例子中，也列出了 **uuidv07**；我在清单 2-40 中展示它，以说明它所需的具体特性。）

```toml
diesel = { version = "¹.4.4", features = ["postgres", "uuidv07"] }
uuid = { version =  "⁰.8.0", features = ["serde", "v4"] }
Listing 2-40
Activating the UUID in our diesel app and adding the UUID crate
```

此时，当你的`schema`文件生成时，它现在应该使用 **UUID diesel** 特性；我运行它时包含了所有内容，因为它是最终副本，但你可能需要`uuid`特性才能使其完全工作。在清单 2-41 中，我们看到了它。

```rust
media_datas (id) {
id -> Uuid,
Listing 2-41
The UUID being reflected in our schema.rs file
```

最后，要做的就是使用它。如果你参考清单 2-18，你会注意到我们引入的特性之一是`v4`；这是因为 **UUID crate** 允许你使用 **UUID** 的 1-5 任何版本。**v3** 和 **v5** 用于根据给定的名称生成 **UUID**；然而，对于视频和文件上传，我们无法保证唯一性；我们只想要伪随机数，为此 **v4** 是我们的最佳选择。对于我们的应用程序，我们有一个独特的用例；因为我们正在`upload_svc`中使用 **UUID**，我们必须实例化 **UUID**，然后将其转换为字符串作为文件名；然后我们可以在创建 **JSON** 时使用该标识符并将其传递给`retrieval_svc`。在清单 2-42 中，我们看到 **UUID** 被实例化并传递给我们的 **save_data** 函数。

```rust
let uuid = Uuid::new_v4();
debug!("File to save :: {:?} to {}", filename, uuid);
match save_data(&uuid, &data, &filename,uuid.to_hyphenated().to_string()) {
Listing 2-42
Manual modifications to the schema
```

现在我们的数据库已经全部设计好了（或者至少是目前需要的部分），让我们看看如何将其集成到我们的`iron`应用程序中。

### 与应用程序集成

我们已经介绍了如何使用`diesel`，创建我们自己的模式并实现我们模式所需的查询。我们还介绍了应用程序中查询的示例以及如何使用它们。现在我们需要用`iron`把它们粘合在一起。简单地说，我们可以直接使用我们一直在编写的代码和传入的数据；它工作得很好。然而，如果你注意到，对于每次调用，我们一直在调用`get_connection`，这会在每次调用时实例化一个新的连接。如果你曾经编写过 **Web** 应用程序，你会知道大多数时候我们使用连接池。这有很多原因；首先是数据库本身连接数有限，这样我们就可以通过应用程序中的某个中心进程来控制它。另一个当然是性能，这样我们就不必每次花费时间来创建新连接。我将引导你创建你自己的`middleware`来处理池连接，之后我们将使用一个稍微开箱即用的解决方案。两个示例都将使用`r2d2` **crate** ([`https://github.com/sfackler/r2d2`](https://github.com/sfackler/r2d2))；这是一个非常强大的`crate`，旨在为`rust`中的各种不同后端和框架创建连接池。它支持所有主要数据库，以及许多 **NoSQL** 数据库的池连接。最新的列表将在我之前提到的`github`仓库中。但我们的自定义解决方案和我们将使用的解决方案都将利用`r2d2`。



## Diesel：编写你自己的中间件

我们在讨论 `iron` 时已经介绍过如何创建中间件；其中的概念和步骤同样适用于这里，只是会使用一个稍微复杂点的例子。让我们首先明确目标：

1.  使用 `r2d2` 作为机制，创建一个到数据库的连接池。
2.  在我们的应用程序的控制器层中暴露此连接，而无需直接实例化任何东西。

为此，我将从控制器开始反向推进，先创建中间件，再创建数据库连接。

我最初开始这个例子是因为 `iron_diesel_middleware` 无法与最新版本的 diesel 一起工作。然而，作者对补丁非常开放；在我写完本章后，他采纳了我的补丁。因此，我们仍然会讲解如何创建它，因为这是一个非常好的用例和学习经验，但这段代码将不会包含在完整的示例应用程序中，因为插件的最新版本已经包含了必要的修复。

让我们开始吧。首先是代码清单 2-43，扩展中间件以添加功能的最常见方式是将其添加到 `iron::Request` 上，通过 `extensions` 属性直接附加到请求本身。对于那些来自无处不在使用依赖注入语言的人来说，这有些违反直觉，但注入代价高昂且问题重重；通过添加到请求上，我们可以保证更多的编译时使用和所需的内存分配。让我们将所需的数据库连接称为 `db_conn`。

* ➀ 应用的 trait，以允许 `db_conn` 存在于请求上。
* ➁ 我们从请求 `req` 的 `db_conn` 中检索数据库连接。
* ➂ 我们将接收到的连接传递给一个函数来处理数据库插入。

```rust
use middleware::database::DieselReqExt; ①
pub fn comment(req: &mut Request) -> IronResult {
    let conn: PgPooled = req.db_conn(); ②
    insert_into_db("test", &conn); ③
    Ok(Response::with((status::Ok, "OK")))
}
```
代码清单 2-43：在请求上暴露中间件

如你所见，这使我们的控制器变得简洁清晰，只需要很少的额外工作，让我们的函数成为可读的控制器。让我们进入代码清单 2-44 的下一步；我们需要实例化中间件组件，并将该中间件组件添加到链中。

* 第一步是从 `DieselMiddlewareConnPool` 实例化中间件。
* 由于我们需要在函数之前拥有连接，我们通过 `link_before` 来设置它。

```rust
// 设置我们的中间件
let diesel_middleware = DieselMiddlewareConnPool::new("DATABASE_URL"); ①
// 用我们的中间件对象链接链
let mut chain = Chain::new(mount);
chain.link_before(diesel_middleware); ②
```
代码清单 2-44：实例化中间件

现在我们进入核心部分，创建实际的中间件结构体 `DieselMiddlewareConnPool`。这个结构体非常简单；它只需要包含一个连接池。这个连接池会被传递回我们控制器中请求所调用的 `db_conn`。简单的结构体如代码清单 2-45 所示。

```rust
pub struct DieselMiddlewareConnPool {
    pool: PgPool
}
```
代码清单 2-45：`DieselMiddlewareConnPool` 的结构体定义

此后，我们还需要执行三个额外的步骤，所有操作都围绕这个结构体进行。本质上，我们还需要做三个步骤才能让所有功能正常工作：

1.  实现一个创建到连接池的连接的方法。
2.  为 `DieselMiddlewareConnPool` 实现 `BeforeMiddleware` trait，以便链知道何时触发它。
3.  使用一个 trait，向 `Request` 添加一个函数 `db_conn`，该函数将提取 `DieselMiddlewareConnPool` 并将其返回给控制器。

### 实现连接池

让我们从创建连接池开始；代码清单 2-46 中的这部分非常简单；我们只是实现我们的结构体，并设置一个新的构造函数，传入一个环境变量字符串，我们应该通过它找到连接池。由此，我们可以建立我们的连接池。

```rust
impl DieselMiddlewareConnPool {
    /// 创建一个到 SQL 服务器的新池化连接
    pub fn new(connection_env_var: &str) -> DieselMiddlewareConnPool {
        let pg_pool: PgPool = establish_connection_pool(connection_env_var);
        DieselMiddlewareConnPool {pool: pg_pool}
    }
}
```
代码清单 2-46：在我们的结构体上实现 `new` 方法以创建连接池

代码清单 2-47 中的连接池方法看起来与我们之前创建的建立连接非常相似，只是增加了连接池管理器。

* ➀ 我们设置一个新类型来指向一个更长的类型，因为在每个函数中设置时那样写类型会太冗长。
* ➁ 这是我们之前创建的代码的主要补充，它将连接管理器放入连接池中。

```rust
pub type PgPool = Pool<ConnectionManager<PgConnection>>; ①
pub fn establish_connection_pool(db_env_var: &str) -> PgPool {
    dotenv().ok();
    let database_url = env::var(db_env_var)
        .expect("DATABASE_URL must be set");
    let manager = ConnectionManager::<PgConnection>::new(database_url);
    // 获取池化连接管理器
    Pool::new(manager).expect("Failed creating connection pool") ②
}
```
代码清单 2-47：实际创建连接池的代码

### 添加中间件

接下来我们需要在代码清单 2-48 中为 `BeforeMiddleware` 添加一个 `before` 函数实现。

* ➀ 使用 `typemap::Key` 来存储 Pool 对象的值。
* ➁ 将值对象插入到 `req.extensions` 中。

```rust
pub struct Value(PgPool);
// 为了使用 Value，我们需要为 Diesel 中间件池实现一个 typemap
// 实现该 trait
impl typemap::Key for DieselMiddlewareConnPool { type Value = Value; } ①
// 我们正在创建的中间件
// 灵感来源于 https://github.com/darayus/iron-diesel-middleware/blob/master/src/lib.rs
// 以及 git@github.com:DavidBM/rust-webserver-example-with-iron-diesel-r2d2-serde.git
impl BeforeMiddleware for DieselMiddlewareConnPool {
    fn before(&self, req: &mut Request) -> IronResult {
        req.extensions.insert::<DieselMiddlewareConnPool>(Value(self.pool.clone())); ②
        Ok(())
    }
}
```
代码清单 2-48：创建我们的 `BeforeMiddleware`

你可以看到这里我们在 `req.extensions` 上插入了连接池的一个克隆。我们需要执行 `clone`，因为这将被多次调用，如果我们一直尝试使用同一个对象，我们会不断地尝试借用它，并会得到一个 `cannot move out of borrowed content` 错误，因为你不能拥有一个被借出且永不归还的对象（很像图书馆的书）。

### 向 Request 添加方法

这些内容中的大部分你之前通过我们编写的计时器中间件已经见过，但这是让它更花哨、更易使用的点睛之笔。如果你回想代码清单 2-43，你在控制器中看到我们在调用控制器之前使用了一个 trait `DieselReqExt`；这里就是我们创建和定义该 trait 的地方。

```rust
pub trait DieselReqExt {
    fn db_conn(&self) -> PgPooled;
}
impl DieselReqExt for Request {
    fn db_conn(&self) -> PgPooled {
        let pool_conn = self.extensions.get::<DieselMiddlewareConnPool>().expect("Diesel MW Conn Pool Retrieval");
        let &Value(ref pool) = pool_conn;
        return pool.get().expect("Failed to get DB Connection in the request");
    }
}
```
代码清单 2-49：添加 trait `DieselReqExt` 并在 `Request` 上实现它

我们首先创建一个包含一个函数 `db_conn` 的 trait；然后在接下来的部分，我们为 `Request` 实现该 trait，这样当在上下文中应用该 trait 时，我们就拥有了一个连接池。



#### Diesel 中间件

到此，我们有了一个简洁的控制器，它允许我们动态创建连接池。当然，你心中最合乎逻辑的想法是将其封装成一个 crate，以便在每个项目中轻松使用。幸运的是，@darayus 已经有一个项目实现了这一点（[`https://github.com/darayus/iron-diesel-middleware`](https://github.com/darayus/iron-diesel-middleware)），名为 `iron-diesel-middleware`。然而，该项目有一个小问题：它使用了 crate `r2d2-diesel`，该 crate 是 `diesel` 的一个 `r2d2` 实现；该项目现已被弃用，其功能已被整合到 `diesel` 中，并通过添加 `r2d2` feature 来激活。我最终 fork 了该项目，并修补它以使用来自 `diesel` 的 `r2d2`。它的使用非常简单。对于依赖项，你需要像清单 2-50 中那样引用 git 仓库。

```toml
[dependencies.iron_diesel_middleware]
git = "https://github.com/nusairat/iron-diesel-middleware.git"
```
清单 2-50: 将中间件添加到 Cargo.toml

现在我们有了这个 crate，就可以应用它了；该 crate 中的结构体和函数在命名上非常相似（这是有意的）。在清单 2-51 中，你可以看到如何添加请求函数。

```rust
use iron_diesel_middleware::{DieselMiddleware, DieselReqExt};
type DieselPg = DieselMiddleware;
fn create_links(chain: &mut Chain, url: &str) {
    // 为 diesel 创建中间件
    let diesel_middleware: DieselPg = DieselMiddleware::new(url).unwrap();
    // 链接到 chain
    chain.link_before(diesel_middleware);
}
```
清单 2-51: 在我们的代码中使用 `iron-diesel-middleware`

## 更多 Web 框架

我想再深入探索一下 Web 框架的世界。我们会时不时地这样做。但我想先介绍一些额外的 crate；这些工具有望让你的任何 Rust 应用程序开发变得更轻松。其中一些是专门为 Web 设计的，但另一些更通用，可用于任何场景。

### 命令行参数

通过使用该应用程序，你已经注意到，我们从命令行运行所有内容。启动 Web 应用程序或在设备上使用应用程序时也是如此。同样，你看到我们甚至从环境变量中获取数据库 URL；这也是我们将来使用 Helm、Kubernetes 等工具进入生产环境时设置参数的方式。这意味着当我们想要运行应用程序时，我们需要使用命令行或环境变量。幸运的是，有一个强大的工具可以进行命令行解析，并支持这两种方法。那就是 `Clap Rs` ([`https://github.com/clap-rs/clap`](https://github.com/clap-rs/clap))。`Clap` 是一个很棒的工具，它不仅允许我们在命令行上传递参数，还允许我们为这些参数传递默认值和环境变量。这使得它在开发中使用起来非常方便。让我们从在清单 2-52 中导入 `clap` crate 开始。

```toml
# 用于参数匹配和应用程序
clap = "2.33.0"
```
清单 2-52: 包含 `clap` crate 的 Cargo.toml

让我们看一个清单 2-53 中的小例子，看看它提供的强大功能以及为每个命令允许的所有选项。

*   ➀ 这里设置了我们从 Cargo 文件中获取的版本号。
*   ➁ 我们将使用这个名称在后面引用调用。
*   ➂ 从命令行调用时，这是短变量。
*   ➃ 从命令行调用时，这是长变量。
*   ➄ 指定值是否在运行时提供。
*   ➅ 该值是否是必需的。
*   ➆ 可以使用 PORT 环境变量来提供值。
*   ➇ 使用的默认值；对开发非常有用。
*   ➈ 如何实际获取值；`value_of` 使用 `with_name` 设置的 `PORT`。

```rust
use clap::{App, Arg};
use iron::prelude::*;
use iron::status;
fn main() {
    let matches = App::new("Title")
        .version(env!("CARGO_PKG_VERSION")) ①
        .about("我们的描述。")
        .arg(Arg::with_name("PORT") ②
            .short("P") ③
            .long("port") ④
            .takes_value(true) ⑤
            .required(true) ⑥
            .env("PORT") ⑦
            .default_value("3000") ⑧
            .help("启动服务器的端口值"))
        .get_matches();
    let port = matches.value_of("PORT").unwrap(); ⑨
    Iron::new(|_: &mut Request| Ok(Response::with((status::Ok, "Hello World Rust"))))
        .http(format!("localhost:{}", port));
}
```
清单 2-53: 为一个参数（端口参数）进行参数匹配

现在，如果你运行该应用程序，它会正常启动。但如果你关闭默认标志会怎样？你会收到一个实际上很有用的错误。让我们在清单 2-54 中查看这个错误。

```text
error: The following required arguments were not provided:
    --port 
USAGE:
    cli --port 
```
清单 2-54: 显示没有提供默认值时的错误信息

你可以通过向可执行二进制文件传递 `--port 3000` 来重新运行此示例。在开发模式下执行此操作与拥有已编译的 Rust 二进制文件稍有不同。清单 2-55 展示了如何通过 `cargo run` 运行该命令。

```shell
➜ cargo run --bin cli -- --port 3000
```
清单 2-55: 在本地运行 `clap`



## 参数配置

随着我们深入讲解，对于任何可能需要可变配置的外部服务，我们将大量使用这种配置方式。对我们而言，几乎我们使用的每个参数都将是一个**匹配器**，其值根据参数类型组合了字符串和整数。我们的一些应用，如 `retrieval_svc`，将有九个需要匹配的属性。如果你回顾一下**清单 2-53**，再添加八个属性很快就会让代码变得非常难看。我们准备做的是在 `args` 模块下，将每个参数设置在其独立的模块中。因此，`port` 属性将存储在一个如**清单 2-56** 所示的文件中；这里我们将常量应用于这些值和设置。我们的每个参数都将有一个类似的方法。

```
use clap::Arg;
pub const HELP: &str = "The Port the App is bound to ";
pub const LONG_HELP: &str = "\
Our Port for our application";
pub const LONG: &str = NAME;
pub const NAME: &str = "port";
pub const SHORT: &str = "p";
pub const DEFAULT_VALUE: &str = "3010";
pub const TAKES_VALUE: bool = true;
pub const VALUE_NAME: &str = "PORT";
pub fn declare_arg() -> Arg {
Arg::with_name(NAME)
.short(SHORT)
.long(LONG)
.env(VALUE_NAME)
.value_name(VALUE_NAME)
.required(TAKES_VALUE)
.help(HELP)
.long_help(LONG_HELP)
.default_value(DEFAULT_VALUE)
}
```

**清单 2-56:** `src/args/port.rs` 文件中关于 PORT 的参数匹配配置

现在，当我们必须对九个参数执行参数匹配时，代码仍然具有良好的可读性。在**清单 2-57** 中，我们展示了我们的参数匹配器以及两个子命令（这个应用程序运行两次，一次作为 RPC 服务，另一次用于执行自动迁移；我们将在后面介绍这些应用程序）。但现在，请注意看看这看起来清晰了多少。

```
fn start_app_and_get_matches() -> ArgMatches {
App::new(APP_TITLE)
.version(env!("CARGO_PKG_VERSION"))
.author(env!("CARGO_PKG_AUTHORS"))
.about(APP_DESCRIPTION)
.setting(AppSettings::ColoredHelp)
.arg(args::database::declare_arg())
.arg(args::server::declare_arg())
.arg(args::port::declare_arg())
.arg(args::rpc::declare_arg())
.arg(args::auth::declare_arg())
.arg(args::event_store_host::declare_arg())
.arg(args::event_store_port::declare_arg())
.arg(args::event_store_pass::declare_arg())
.arg(args::event_store_user::declare_arg())
.arg(args::event_store_web_port::declare_arg())
.subcommand(SubCommand::with_name("migration")
.about("runs the migrations for diesel"))
.subcommand(SubCommand::with_name("rpc")
.about("runs the RPC server"))
.get_matches()
}
```

**清单 2-57:** 应用程序的参数匹配配置，文件位于 `src/main.rs`

## 错误处理

目前，我们处理错误的大部分方式就是——不处理。我们使用 `expect()` 调用，让函数直接崩溃。然而，我们通常希望为每种错误类型定制错误信息。在 Rust 中，这本身是可以实现的，但需要编写大量代码，变得很繁琐。你必须为每种错误编写错误类型，并跟踪错误发生的位置，这有点麻烦。现在引入 `error_chain` ([`https://github.com/rust-lang-nursery/error-chain`](https://github.com/rust-lang-nursery/error-chain))。这将使我们更容易地创建错误并将其返回给系统。在**清单 2-58** 中，我们为 `error.rs` 文件添加了开箱即用的格式设置。

- ➀ 定义 `error_chain` 所必需的宏。
- ➁ 一个对 `Error` 的包装，它将从链中返回并在应用程序中使用。

```
use error_chain::*;
use std::result;
// We can define our error chains in here
//https://docs.rs/error-chain/0.12.0/error_chain/
error_chain! { ①
}
// Couple custom errors
pub type MyResult = result::Result<MyError>; ②
```

**清单 2-58:** 包含 `error_chain!` 宏的错误模块

现在，这就是我们开始使用错误链所需的一切；我们可以添加自定义内容来为每个错误定义特定的响应。这为开发者提供了一个处理应用程序中错误的集中区域。随着后续进行，我们会不断补充这个模块，但对于你的生产系统来说，学会解读错误并追踪根本原因可能是无价之宝。我们可以通过将任何希望使用 `error_chain` 的错误调用中的 `.expect` 替换为 `.chain_err` 来实现这一点。在**清单 2-59** 中，我们将其添加到了 `save_text_to_file` 方法中。

```
fn save_text_to_file(path: &str, name: &String, data: &String) -> MyResult {
std::fs::write(format!("{}/{}", path, name), data)
.chain_err(|| "unable to write to file")?;
Ok(())
}
```

**清单 2-59:** 使用链式错误为错误处理添加消息

这使用消息来创建一个自定义错误。在整个应用程序中，我将使用错误链，有些地方用得多，有些地方用得少。我不会每次都深入讲解应用程序的每一处。老实说，目前错误处理领域有不少竞争者，包括看起来很有趣的 `snafu` 和 `thiserror`。`thiserror` 似乎更适用于库，但 `snafu` 看起来非常有前途 ([`https://crates.io/crates/snafu`](https://crates.io/crates/snafu))。



## 日志记录器

我们在本书的大部分内容中都使用了 `println!` 宏，但这是一种新手行为；是时候学习如何使用日志记录器了。日志记录器非常棒，因为你可以格式化显示的级别，用时区、线程 ID 等来格式化显示内容。但最重要的是，你可以在开发和生产环境之间控制这些级别，这样就不会弄乱你的错误日志。让我们从引入合适的 crate 开始。对于日志记录，我们将在清单 2-60 中使用 `log` ([`https://github.com/rust-lang-nursery/log`](https://github.com/rust-lang-nursery/log)) crate，同时也使用 `pretty-env-logger` ([`https://github.com/seanmonstar/pretty-env-logger`](https://github.com/seanmonstar/pretty-env-logger)) 来让它看起来更漂亮。

```
log = "0.4.8"
pretty_env_logger = "0.4.0"
env_logger = "0.7.1"
Listing 2-60
包含日志 crate 的 Cargo.toml
```

代码写起来相当直接；我们在这里设置了 `RUST_LOG`，但也可以通过环境变量传入，不过我们允许在开发时使用默认的 `RUST_LOG`。接下来在清单 2-61 中，我们初始化漂亮的日志记录器，这将为我们的整个应用程序启动日志记录。

*   ➀ 设置日志记录器所需的 `RUST_LOG` 环境变量。我们也可以在外部完成此操作。
*   ➁ 初始化漂亮的日志记录器。
*   ➂ 我们各种日志记录器选项。

```
use pretty_env_logger;
use std::env;
use log::*;
fn main() {
    env::set_var("RUST_LOG", env::var_os("RUST_LOG").unwrap_or_else(|| "debug".into())); ①
    pretty_env_logger::init(); ②
    debug!("Testing Debug"); ③
    info!("Testing Info");
    warn!("Testing Warn");
    error!("Testing Error");
}
Listing 2-61
初始化日志记录器并编写日志测试的示例
```

前面的代码在运行时，会产生清单 2-62 中的输出。日志实际上会在控制台上用不同颜色标记不同的级别，但这在黑白书籍中有点难看清；你得相信我或者自己运行一下。所有的日志调用都是宏，正如你通过感叹号所看到的，并且日志记录将在本书中广泛使用。

```
DEBUG logs > Testing Debug
INFO  logs > Testing Info
WARN  logs > Testing Warn
ERROR logs > Testing Error
Listing 2-62
日志的输出
```

日志记录器相当简单，但我们希望尽可能多地使用它们，而不是 `println!`；后者有进入代码后就不再离开的习惯，直到你进入生产环境，现在你的应用由于一个你忘记的 `println!` 而花费了过多的 I/O 时间来写输出，而使用日志记录器则可以更容易地控制输出流。

随着学习的深入，我们将添加额外的 crate，这些 crate 通常有助于使我们的编程更加可读和简洁。

### 总结

在本章中，我们设置了第一个基于 Iron 的微服务，它与数据库集成。这为我们提供了 RESTful 端点，能够查询和插入评论与媒体数据表。此外，我们还为现代应用程序搭建了围绕日志记录、错误捕获的所有基础设施。在未来的章节中，我们将基于此文件进行构建，并添加更多新的端点。在下一章中，我们将深入探讨上传服务，以及如何上传文件并将该元数据传回检索服务。

