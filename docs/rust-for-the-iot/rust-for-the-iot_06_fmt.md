# 4. 消息传递与 GraphQL

在本章中，我们将修改一个现有服务并创建一个全新的服务。首先，我们将添加对消息队列的支持；正如你将了解到的，MQ 在物联网系统的通信中至关重要。本章我们将为一个基本的非安全消息队列搭建基础架构。但随着内容的推进，我们将在后续章节中添加安全等更多功能。此外，我们还将讨论 `GraphQL`，如果你只用过 `REST`，那你会发现它是个惊喜。`GraphQL` 有助于解决 `RESTful` 系统中的许多局限性和痛点。

## 目标

完成本章后，我们的应用程序将新增以下内容：

1.  理解消息队列（`MQTT`）在物联网设计中的关键作用。

2.  创建一个 `MQTT` 服务，其端点连接到一个健康服务主题监视器，该监视器可以将数据输入我们的数据库。

3.  理解我们的系统中对 `GraphQL` 的需求。

4.  为检索服务实现 `GraphQL`。

这段代码将在我们现有的拓扑结构上进行扩展，增加我们的第三个微服务。这样，我们就拥有了三个可以相互通信的服务。

## GraphQL

如果你还不熟悉 `GraphQL`，你应该去了解，学完本章你就会了。在过去的 20 年里，软件领域的许多技术和概念发生了变化；有些看似时髦，有些则似乎只是在追逐最新的闪亮事物（比如将 `MongoDB` 用于所有场景）。`GraphQL` 并非此类。让我们首先从它所取代的 `REST` 谈起。表述性状态传递（`REST`）在十多年间已成为构建后端 `HTTP` 应用程序的代名词。并且，随着智能手机的出现，`REST` 在过去 10 年里变得愈发重要。现在，我们需要一个后端端点能够同时为智能手表、智能手机、智能电视和网站提供服务。这对开发来说一直很棒。

### REST 的问题

然而，这一切都伴随着相当大的代价。这个代价体现在流量和复杂性上。REST 的设计初衷是为了降低处理数据的复杂性和成本，尤其是在 Web 层。我们没有让服务器处理数据并将页面转换为 HTML，而是让客户端变得更“重”。在当前需要处理数百万甚至上亿用户的生态环境中，这是一个明智之举。云服务器需要花钱；降低成本的一个好方法就是减少云端处理的工作量和流量规模。事实上，Netflix 就花费了相当多的资金和时间，通过压缩和服务数据的方式来实现这一点。

REST 的复杂性如何影响我们？让我们用我们的应用程序想一个简单的例子。我们需要进行哪些类型的调用？

*   `GET /retrieve_media/list/` – 获取给定用户的所有媒体数据。

*   `GET /retrieve_media/detail/<UUID>` – 获取给定媒体数据的详细信息。

*   `GET /comments/get/<MEDIA_UUID>` – 获取给定媒体 UUID 的评论。

此外，我们还有很多 `puts`、`deletes` 等操作来存储数据、删除数据，以及任何我们希望用户执行的操作。这种复杂性在两个方面变得越来越棘手：第一，后端团队需要跟踪的活动 URL 数量庞大，数据消费者也需要知道哪些 URL 是活动的；第二，需要公开数据细节并通知这些数据的变更。系统越复杂，这就越令人头疼。更大的问题是，如果你在一个详情页上，可能只需要详细信息，或者需要详细信息和评论。在后一种情况下，这现在变成了对系统的两次调用。对于单页应用（`SPAs`），这可能会更加烦人，因为你可能需要向系统发起数十次调用来获取所有数据。这不仅加重了服务器负担，增加了服务数据的成本，还减慢了页面的加载速度。

### GraphQL 来救援

然而，有一个解决方案，这个解决方案来自一家需要为拥有最庞大用户群之一的网站和手机提供呈指数级增长数据的公司，那就是 Facebook。Facebook 在 2015 年创建了 `GraphQL`，自此一直受到主流开发者的青睐。`GraphQL` 不仅减少了冗余信息，还允许消费者通过更大的界面与应用交互。首先，这是如何工作的？`GraphQL` 为客户端访问暴露了 ONE 个端点；这个端点随后允许用户发送结构化的 `JSON` 来精确告知服务器其所需内容。这是通过使用 `GraphQL` 查询语言完成的，我们将在本文介绍其语法的各个部分，但您可以在 [`https://graphql.org/learn/queries/`](https://graphql.org/learn/queries/) 找到更多信息。让我们深入看看这种查询语言的一些示例。

#### 查询

在我们的 `REST` 示例中，如果我们想查找所有媒体数据的名称（仅名称），您需要向 `/retrieve_media/list` 发起一个查询，然后它会返回一个如清单 4-1 所示的 `JSON`。

```json
{
"data": [
{
"name": "Front Door",
"id": "c0b7f4a8-debe-4f72-b075-d752d82fa69c",
"note": "Our Notes",
"media_type": "Video",
"location": "Local",
"media_audience_type": ["Family"],
"size": 3,
"created_at": 1562622727,
"updated_at": 1562622727
},
{
"name": "Kitchen",
"id": "619f0036-2241-4b95-a544-b000a83262ac",
"note": "Our Notes",
"media_type": "Video",
"location": "Local",
"media_audience_type": ["Family"],
"size": 3,
"created_at": 1562622727,
"updated_at": 1562622727
}
]
}
```

清单 4-1：RESTful 查询的示例输出

现在将其乘以 100，你会得到大量我们根本不需要的数据；在 `GraphQL` 中，这会是什么样子？清单 4-2 显示了我们用来查询所有媒体数据名称的查询。

```graphql
{
allMedia {
name
}
}
```

清单 4-2：按名称查找所有媒体数据

在这个查询中，我们只声明了我们想要的字段，而不是我们不想要的字段。这取决于消费者决定我们想要哪些字段；此查询的输出如清单 4-3 所示。

```json
{
"data": {
"allMedia": [
{
"name": "Front Door"
},
{
"name": "Kitchen"
}
]
}
}
```

清单 4-3：上一个查询的示例输出

我们当然可以向该查询添加更多字段，甚至添加可能需要单独查询的 `结构化` 字段（例如评论），但只有在指定了该字段时才执行该查询。使用 `REST` 查询，添加任何关联对象都是有风险的，因为如果你并不总是需要它们，那么你不会希望自动执行数据库连接，因为这会减慢检索速度。使用 `GraphQL`，我们有能力只使用我们想要的属性。在清单 4-4 中，我们展示了包含评论查询的输入和示例输出。

```graphql
{
allMedia {
name
updatedAt
comments {
body
}
}
}
```

```json
{
"data": {
"allMedia": [
{
"name": "Joseph",
"updatedAt": 1562625410,
"comments": [
{
"body": "Our first comment"
}
]
},
{
"name": "George",
"updatedAt": 1562625410,
"comments": []
}
]
}
}
```

清单 4-4：包含所有媒体及其评论的示例输入和输出

#### 变更

除了查询，我们还使用 `REST` 来修改数据库。`GraphQL` 使用变更来添加、更新和删除任何数据。变更多个期望一个或多个对象，包括 `GraphQLObjects`。对于变更，你通常定义带有调用参数的方法，然后查询变量是分开的。这样，你可以在需要时重用该方法。在清单 4-5 中，我展示了变更操作及其查询变量。

*   ➀ 为我们的变更定义一个名称；这可以是完全随机的。变量需要包含下一步所需的任何内容。

*   ➁ `addComment` 是我们在系统中定义的变更名称。

*   ➂ `success` 和 `value` 是我们希望从变更返回的字段。

*   ➃ 我们的查询变量，`id` 在用于变更时引用 `$id`，`bod` 引用 `$bod`。

```graphql
mutation add($id: Uuid!, $bod:String!) { ①
addComment(mediaItemId: $id, body: $bod) { ②
success ③
value
}
}
```

```json
{
"id": "fc5b6acc-816d-4afb-80ee-2c47c8c9180c", ④
"bod": "Our first comment"
}
```

清单 4-5：包含评论的变更示例输入

在该示例中，我们将创建一个新的评论，它引用媒体数据`id`并具有一个在`bod`中引用的正文值。此操作成功时的结果输出如清单4-6所示。

```json
{
"data": {
"addComment": {
"success": true,
"value": 23
}
}
}
```

清单4-6：成功结果的变更输出

#### 订阅

我想介绍的`GraphQL`的最后一个特性是订阅。订阅用于允许消费者与应用程序创建一个`socket`连接，并在数据发生变化时将更改推送给它。这对于`UI`能够动态更新而无需持续查询非常有用。本书中我们将不涵盖订阅。在撰写本章时，它们尚未完成。然而，它们现在已经完成了，我欢迎你在未来的应用程序中使用它们。

#### Playground

我要介绍的最后一个概念是Playground，有时也被称为explorer。这可能是我在GraphQL方面最喜欢的功能之一，它让我的工作变得更轻松。这也是我测试并生成前面示例输出的方式。本质上，GraphQL提供了一个Playground来测试我向服务器发送的查询。由于我们可以提交的查询可能更为复杂，它提供了一种简单的方式来运行并测试查询。当服务器启动时，Playground端点可以被公开，我将能够编写查询、变更或订阅（如果支持的话），如图4-1所示。

![../images/481443_1_En_4_Chapter/481443_1_En_4_Fig1_HTML.jpg](img/481443_1_En_4_Fig1_HTML.jpg)

图4-1：展示了`addComment`的变更操作。

此外，另一个特性是应用程序的自文档性。所有的GraphQL变更、查询和订阅都会显示出来，包括可能的参数和它们返回的对象。一些iOS和React组件可以读取这些信息，以帮助生成运行应用程序所需的查询。图4-2展示了我们的文档示例。

![../images/481443_1_En_4_Chapter/481443_1_En_4_Fig2_HTML.jpg](img/481443_1_En_4_Fig2_HTML.jpg)

图4-2：展示了可用的GraphQL查询。

另一个很棒的功能是，当我进行更改或添加时，任何使用该应用程序的人都可以轻松地看到变化，而无需编写额外的文档；这是“代码即文档”的一个例子，它永远不会像维基页面那样出现不同步的情况。

### Juniper

既然我已经看到了GraphQL的工作原理，现在让我展示如何在我们的应用程序中实际运行之前使用的查询。我将使用`Juniper` crate来在应用程序中实现GraphQL（[`graphql-rust.github.io/juniper/current/`](https://graphql-rust.github.io/juniper/current/)）。这些库似乎是现有库中最完整的，并且它们也内置了对`Iron`的支持。

#### Setting Up Juniper

为了使用`Juniper`，我需要使用`Juniper` crate，此外，还需要使用`Juniper`支持的自定义Web框架对应的crate；在我的例子中，那就是`juniper_iron`，它使我能够轻松地将端点与`iron`集成。添加`juniper` crate的代码如清单4-7所示。

```toml
[dependencies]
juniper = "0.14.2"
juniper_iron = "0.6.2"
[patch.crates-io]
juniper = { git = "https://github.com/nusairat/juniper", branch = "v14.2/add-uuid" }
```

*清单4-7：添加`Juniper`和`juniper_iron`；这将在`Cargo.toml`文件中。*

#### Creating the Context

现在让我设置上下文对象。在通常的Web流程中，我在`iron`的action函数中，并拥有对`iron::Request`对象的完全访问权限；这个对象可以包含额外的参数，或者正如我所见，我也可以从自定义中间件添加配置。为了在`Juniper`中实现同样的事情，我需要创建一个自定义的`juniper::Context`实现。我可以添加来自请求的各种字段以及我能设置到其上的任何其他内容。这将随后可在我的查询和变更中访问。

在清单4-8中，我创建了一个自定义`Context`，它将包含`remote_addr`和数据库`pool`；我并不打算使用`remote_addr`，只是添加它作为示例。

*   ➀ 我们在查询和变更中将使用的自定义上下文。

*   ➁ 设置数据库连接池，以便我可以将其传递给查询和更新。

*   ➂ 需要将创建的`Context`设置为`juniper::Context`才能与`juniper`协同工作。

*   ➃ 设置上下文工厂。

*   ➄ 使用我的`DB Pool`中间件来获取请求连接。

```rust
pub struct Context { ①
    pub pool: PgPooled ②
}
impl juniper::Context for Context {} ③
pub fn context_factory(req: &mut Request) -> IronResult<Context> { ④
    Ok(Context {
        pool: req.db_conn() ⑤
    })
}
```

*清单4-8：创建自定义上下文；这将在文件`graphql/context.rs`中。*

#### Setting Up the Schema

接下来，让我设置我的`GraphQLObjects`；这些将是`struct`，可以用作查询的返回数据，甚至可以用于传递变更的数据。对于我的两个示例，我将它们用作返回。创建它们实际上相当容易；我只需要确保该`struct`实现了`GraphQLObject` trait；我还可以添加描述，这些描述随后会在Playground中反映出来，甚至可以弃用字段，以便消费者知道最终要远离该对象或字段。在清单4-9中，我为`Media`和`Comment`实现了`GraphQLObject`。请注意，虽然我在Rust中使用蛇形命名法，但GraphQL使用驼峰命名法，因此我在这里定义的任何蛇形命名法的对象名称都将转换为GraphQL的驼峰命名法。这在GraphQL工具中非常常见；Elixir的`Absinthe`插件也做了同样的事情。

*   ➀ `Media`的`GraphQLObject`。

*   ➁ `Comment`的`GraphQLObject`。

```rust
#[derive(GraphQLObject)]
#[graphql(description = "Media objects for the application")]
pub struct Media { ①
    pub id: Uuid,
    pub name: String,
    pub note: Option<String>,
    pub media_type: MediaEnum,
    pub location: String,
    pub location_type: LocationEnum,
    pub device_id: Uuid,
    pub media_audience_type: Vec<AudienceEnum>,
    pub size: i32,
    pub published: bool,
    pub created_at: NaiveDateTime,
    pub updated_at: NaiveDateTime,
}
#[derive(GraphQLObject)]
#[graphql(description = "Comments given to the item")]
#[derive(Queryable, PartialEq, Debug)]
pub struct CommentG { ②
    pub id: i32,
    pub body: String,
    pub media_item_id: Uuid,
    pub created_at: NaiveDateTime,
    pub updated_at: NaiveDateTime
}
```

*清单4-9：创建模式；这将在文件`graphql/schema.rs`中。*

### 创建查询

# 创建查询与突变

现在，让我们进入让 GraphQL 发挥作用的核心内容，创建我们的查询，以及在此之后的突变。每个的定义方式都相对类似。我们想要的查询将是一个实现了各种函数的 `struct`。这个 `struct` 可以随意命名；为了保持一致，我会称它为 `Root` 或 `Query`。我们将把自己的称为 `Root`，然后在上面实现各种函数。这些函数将作为查询在 GraphQL 中暴露出来，其参数与我们之前在 playground 中使用的参数相同。在代码清单 4-10 中，我们创建了结构体，实现了三个不同的查询。

*   ➀ GraphQL 查询的结构体。
*   ➁ 设置之前创建的上下文以便注入。
*   ➂ 为 `Root` 创建所有不同查询的 `impl`。
*   ➃ 我们的第一个查询 `all_media`，在 GraphQL 中将被转换为 `allMedia`。
*   ➄ 查询所有媒体数据并返回媒体模型的一个向量。

```rust
use crate::graphql::schema::{CommentG, Media, MediaComment};
use crate::models::media_data::MediaData;
use crate::models::comment::Comment;
pub struct Root; ①
#[cfg(feature = "cqrs")]
#[juniper::object( ②
Context = Context,
)]
impl Root { ③
fn all_media(context: &Context) -> Vec { ④
MediaComment::all(&context.pool) ⑤
}
fn find(device_id: Uuid, context: &Context) -> Vec {
MediaComment::find(device_id, &context.pool)
}
fn comments(media_id: Uuid, context: &Context) -> Vec {
let pool = &context.pool;
Comment::all(media_id, &pool)
}
fn health(user_id: Uuid, context: &Context) -> Vec {
HealthData::find(user_id, &context.pool)
}
}
```
*Listing 4-10 创建查询；这将位于文件 `graphql/context.rs` 中*

这里你应该注意两点，首先是我们添加了之前设置的 `Context` trait。然后它被添加到每个查询调用中（请注意这部分不会在 GraphQL 中暴露）。而这正是允许我们访问数据库或消息队列连接池的原因。同时请注意命名，就像之前模式（schema）一样；蛇形命名法（`snake case`）会被转换为驼峰命名法（`camel case`）。

### 创建突变

现在，与创建查询相对应的是突变（mutations）。突变在代码中的设置格式与查询基本相同，只是它用于更改底层数据库，而不是查询。此外，你的结果通常不是对象本身，而是某种标记事务成功的方式，比如传回所创建对象的 UUID。在代码清单 4-11 中，我们添加了两个与评论相关的突变。

*   ➀ 应用该结构体使其成为一个 `GraphQLObject`。
*   ➁ `MutationResult` 将是我们为突变返回的标准结果。
*   ➂ GraphQL 突变的结构体。
*   ➃ 设置之前创建的上下文以便注入。
*   ➄ `Mutations` 的 `impl`。
*   ➅ `add_comment` 突变在我们的应用程序中将被转换为 `addComment`，`media_item_id` 同样转换为 `mediaItemId`。
*   ➆ 成功返回 `MutationResult`。

```rust
use crate::models::comment::Comment as CommentDb;
#[cfg(feature = "ch04")]
#[derive(juniper::GraphQLObject)] ①
pub struct MutationResult { ②
success: bool,
value: i32
}
#[cfg(feature = "ch04")]
pub struct Mutations; ③
#[juniper::object( ④
Context = Context,
)]
impl Mutations { ⑤
fn add_comment(&self, media_item_id: Uuid, body: String, context: &Context) -> FieldResult { ⑥
// 验证输入并将用户保存到数据库中...
info!("Add comment :: {}, {}", media_item_id, body);
let val = add_comment(self, context, media_item_id, body);
let result = MutationResult {
success: true,
value: val,
};
Ok(result) ⑦
}
fn delete_comment(comment_id: i32, context: &Context) -> FieldResult {
// 验证输入并将用户保存到数据库中...
info!("Del comment :: {}", comment_id);
let success = match CommentDb::delete(&context.pool, comment_id) {
Ok(_) => true,
Err(_) => false
};
Ok(success)
}
}
#[cfg(feature = "ch04")]
fn add_comment(mutations: &Mutations, context: &Context, media_item_id: Uuid, body: String) -> i32 {
CommentDb::add(&context.pool, media_item_id, body)
}
```
*Listing 4-11 创建突变；这将位于文件 `graphql/context.rs` 中*

### 与 Iron 路由器集成

现在我们已经为 GraphQL 设置好了一切；最后一部分是与我们创建并管理在 `http` 模块中的 `iron` 框架进行实际集成。你只需要集成到一个端点，那就是 `/graph`，即 GraphQL 处理器。然而，我们还需要访问 playground，因此我们的实现将有两个端点。我们之前引入的 `juniper_iron` 箱（crate）附带了三个不同的处理器，供我们用于应用程序：

*   `GraphQLHandler` – 主要的处理器，它将使用我们之前用的查询和突变结构体来执行所有必要的 GraphQL 功能。
*   `PlaygroundHandler` – 将创建我们之前使用的 playground UI 的处理器；它将接收指向 `GraphQLHandler` 的相对 URL。
*   `GraphiQLHandler` – 这个处理器创建另一个外观类似于 playground UI 但更简单的 UI；它同样接收指向 `GraphQLHandler` 的相对 URL。一般来说，你会使用 `PlaygroundHandler` 或 `GraphiQLHandler` 其中之一。

让我们创建处理器并将端点挂载（mount）到处理器上；我们将 `/graph` 用于 `GraphQLHandler`，`/play` 用于 `PlaygroundHandler`。在代码清单 4-12 中，我们创建了所有的处理器和端点。

*   ➀ 设置 playground，它将使用 `/graph` 端点进行交互。
*   ➁ 创建用于处理 GraphQL 请求的端点；这也引用了我们之前创建的 `Root`（查询）和 `Mutation`。
*   ➂ 我们的 playground 端点，将其处理器绑定到它。
*   ➃ GraphQL 的端点，供客户端应用使用；这同样需要与第 1 点中使用的端点相同。

```
use juniper_iron::{GraphQLHandler, GraphiQLHandler, PlaygroundHandler};
use juniper::{EmptyMutation, FieldResult};
use crate::graphql::context::{Context, context_factory, Root, Mutations};
use event sourcing::eventstore::OrgEventStore;
let playground = PlaygroundHandler::new("/graph"); ①
let graphql_endpoint = GraphQLHandler::new( ②
context_factory,
Root,
Mutations
);
mount.mount("/play", playground); ③
mount.mount("/graph", graphql_endpoint); ④
```

**Listing 4-12**
添加 Juniper 和 juniper iron；这将位于文件 `http.rs` 中

现在，如果你打开控制台并运行 `cargo run`，你将能够访问 `/play` 端点，并开始针对我们的应用程序测试查询和突变。你可以使用我们之前创建的查询和突变作为示例来开始。

## 消息传递

消息传递将是构建 IoT 系统的核心组件之一。它将驱动设备与云之间的大部分通信，并使其成为容错的服务。对于那些从未使用过消息队列的人来说，它使用的是发布-订阅协议，这种协议多年来已被用于各种异步通信。然而，最近它在 IoT 应用中变得非常受欢迎，因为通常将恒温器或车辆等终端直接暴露在开放互联网上接收指令会存在安全隐患。我们这里将使用的消息队列是基于 ISO/IEC PRF 20922 的消息队列遥测传输（MQTT）。^⁴ 消息队列涉及一个代理（broker），它作为在系统之间传递消息的高可用性系统。消息通过主题（topics）传递，客户端可以决定是否订阅或发布到特定主题。消息最常以 JSON 对象的形式发送。

### 物联网系统中的目的

对于任何物联网设备而言，云端与设备之间的通信至关重要。我们需要提供云端与硬件之间的无缝通信，同时允许停机时间。云端的停机通常可以降至接近零，但设备停机始终是更大的问题。如果设备位于家中，互联网可能随时中断；如果设备是车辆的一部分，它们经常可能超出范围或位于地下；个人物联网设备（如手机）也是如此。或者设备可能只是被关闭。你不希望仅仅因为设备超出范围或关闭而丢失发送给设备的消息。

此外，还有安全方面的考虑。假设我们希望能够远程启动和停止摄像头。如果不使用消息队列进行通信，我们将不得不在设备本身上暴露一个端点进行通信，这就会引发一系列问题。首先，如果家庭 IP 地址发生变化，就必须每次更新端点，这可以通过使用 DNS 条目来缓解，但这种做法并不完善。其次，如果你使用的是任何现代路由器，它很可能（也应该）有防火墙，你就必须在防火墙上开放我们使用的端口，这就需要为每个路由器提供配置文档供最终用户设置，最后还有黑客攻击的问题。想象一下，如果黑客入侵了端点并禁用所有安全摄像头。此外，每次在防火墙上开放一个端口，你就为黑客提供了另一种入侵途径。简而言之，消息队列更简单、更安全。

### 我们的设计

我们的设计将随着本书的进展而扩展；在本章中，我们主要关注基础设施的搭建；等到其他章节时，我们会添加更多内容。目前，我们将添加两个功能，以便平衡练习发布和订阅。我们将从健康检查监控器开始。这将监控 `health` 端点；最终，我们正在创建的设备将定期向云端发送消息，以了解系统状态。这将有助于我们在未来通知用户是否有物联网组件出现故障。目前，我们的服务将相当简单。健康主题的端点结构将是 `health/[uuid]`，其中 `uuid` 是设备的标识符。

在发布端，我们将发布命令来启动和停止物联网设备上的摄像头录制；对我们来说，每个设备可能包含不止一个摄像头，因此我们也将指定摄像头的 UUID。这个端点也将只有两级，结构为 `recording/[uuid]`，`uuid` 同样是设备的标识符。（注意：树莓派随后将相应地发布健康数据并订阅录制。）

对设计再多做一点思考。我本可以轻松地将 MQTT 接口绑定到检索或上传服务。但我喜欢保持一个与 MQTT 交互的微服务，然后将数据发送给必要的微服务进行处理。这样可以使服务不过于复杂，同时不会暴露任何可以从集群外部访问的端点。这主要是出于安全原因，这样攻击者要攻击微服务，必须先攻破另一个服务器。我们将在安全章节深入探讨这个架构；目前，只需理解这是一个独立的微服务，是刻意为之。

### 启动本地消息服务

消息队列需要一个代理来运行，与我们的数据库类似，我们将使用 Docker 在本地运行该代理。这将为我们提供最大的灵活性和便利性来创建、运行和管理用于测试的消息队列——并且在以后关闭或移除它时最为方便。

我们将创建这个镜像两次，一次在本章，另一次在安全章节中我们将添加认证机制。目前，我们不担心认证问题。

我们将使用的 Docker 镜像是 `devrealm/emqtt`；这是 MQTT 的 Erlang 实现，我选择它的主要原因是其速度和低内存占用。我在其他工作中使用过它，即使在高负载情况下也表现良好。让我们首先将 Docker 镜像拉取到本地仓库，如清单 4-13 所示。

```
docker pull devrealm/emqtt
```

**清单 4-13**

下载本地 Docker 镜像

现在镜像已经就位，在清单 4-14 中，我们将启动它，暴露一些我们将使用的默认端口以及其他一些设置。

```
docker run --restart=always -ti --name emqtt-no-auth -p 18083:18083 -p  1883:1883 -p 8083:8083 -p 8443:8443 -p 8084:8084 -p 8080:8080 -e "EMQ_LOG_LEVEL=debug" -e "EMQ_ADMIN_PASSWORD=your_password" -e "EMQ_NAME=emqtt_broker" -d devrealm/emqtt
```

**清单 4-14**

为我们的 EMQTT 服务运行 Docker 镜像

首先，我们将其命名为 `emqtt-no-auth`；这将是我们启动和停止 Docker 容器时可以引用的名称。此外，我们将管理员认证密码设置为 `your_password`；你将使用此密码以及用户名 `admin` 来访问 EMQTT 门户的 Web 控制台。我们在这里不会深入介绍控制台，但它可用于查看当前登录的会话以及哪些客户端处于活动状态。这对于调试非常有用，可以确保你的设备和云服务已连接并正在与消息队列通信。这里还暴露了相当多的端口；让我们在表 4-1 中看看它们各自的用途。

**表 4-1**

MQTT 端口映射说明

| 端口 | 说明 |
| --- | --- |
| 18083 | 我们访问 EMQTT 管理门户的 HTTP 端口。你可以通过 `http://localhost:18083` 登录。 |
| 1883 | 访问 EMQTT 代理的 TCP 端口；我们将在应用程序中使用此端口。 |
| 8083 | 访问代理的 WebSocket 端口。 |
| 8883 | 未暴露，但它是 SSL 连接到代理的端口。 |
| 8084 | 访问代理的安全 WebSocket 端口。 |
| 8080 | 访问代理的 API 套接字；可用于访问 EMQTT 以查找活动会话等项目。 |

现在你的代理已经启动并运行，接下来让我们向你展示如何在不编写任何 Rust 代码的情况下使用它。

### 本地调用消息服务

在开始编写代码之前，让我们先使用一些工具来测试消息队列；这将允许我们运行一些测试，并了解在运行代码时预期会看到什么。由于我们还没有设备在运行，稍后测试应用程序时，我们也将使用同一套工具。你可以使用任何消息队列客户端；我个人喜欢使用的是 Eclipse Mosquitto。它是一个优秀且易于使用的代理/客户端，我们可以用它来测试认证和非认证的服务。如果你的电脑上有 `brew`，你可以使用 `brew install mosquitto` 来安装它。如果没有，你可以前往 [`https://mosquitto.org/download/`](https://mosquitto.org/download/) 并根据你的系统按照说明进行安装。

安装完成后，它提供了几个不同的命令；我们将使用的两个命令是 `mosquitto_sub` 和 `mosquitto_pub`。第一个命令 `mosquitto_sub` 将我们订阅到一个主题，并会将该主题接收到的任何消息打印到控制台。这里的主题可以是固定的，也可以使用通配符来订阅可能覆盖多个主题的消息。由于我们的每个设备都将发布到自己的主题，这对于我们的应用程序来说将非常有用，可以让我们用一个服务来监控所有的健康主题。第二个命令 `mosquitto_pub` 会将特定的文件内容发布到一个主题。

让我们看一个将与我们的健康应用程序结合使用的例子。对于我们的健康应用程序，我们将让设备在每次健康检查时向 `health/[UUID]` 发送消息。我们将让它们以类似清单 4-15 中的 JSON 格式发送信息。

```json
{
"uuid":"9cf81814-1df0-49ca-9bac-0b32283eb29b",
"status": "Green",
"msg":"Here we define what could be going on with our application and its items.",
"timestamp":1562453750553,
"peripherals":[{"name":"Camera"},{"name":"Temp"}],
}
```

**清单 4-15**
健康数据的 JSON 示例；将其放入名为 `health.json` 的文件中

让我们从订阅该主题开始；我们希望我们的主题监视所有发送到 `health` 主题的消息；在消息队列中，有两种使用通配符的方法。让我们看一个主题示例 `home/[uuid]/[peripheral]/[action]`，其中 `peripheral` 可能是 `camera`、`temperature` 和 `humidity`，代表三种不同的传感器。而 `action` 可能是 `set` 或 `read`。

#### 单级通配符 (`+`)

在单一级别上，我们只替换一个级别。假设我们想对系统中返回的所有温度数据进行机器学习。我们可以用 `+` 通配符替代 uuid，并订阅 `home/+/temperature/read`；这样我们就能获取所有设备的温度读数，这对于分析非常有用。

#### 多级通配符 (`#`)

另一种方法是跨多个级别订阅主题。在设备端本身，你通常不想设置多个消息监控，而是想监控发给该给定 uuid 的所有命令。假设我们的设备 UUID 是 `24f89ac6-e53d-418b-be6d-2a7571aa483f`，我们可以使用 `#` 通配符订阅 `home/24f89ac6-e53d-418b-be6d-2a7571aa483f/#`。

请注意，要特别小心使用多级通配符，以免从代理接收过多的消息，导致你没有时间处理服务。这通常只在服务器端是个问题，因为它会接收来自所有客户端的消息，而在客户端，你只接收发给它自己的消息。

#### 订阅

现在让我们实际订阅我们的健康主题，以监控所有的输出。在清单 4-16 中，我们订阅了所有发布的 `health` UUID。

*   ➀ 我们订阅健康主题的命令。

*   ➁ 表示订阅已确认。

```
mosquitto_sub -d -h localhost -p 1883 -t "health/+" --tls-version tlsv1.2 ①
Client mosq/jvQbjjug7FK8KXaU9q sending CONNECT
Client mosq/jvQbjjug7FK8KXaU9q received CONNACK (0)
Client mosq/jvQbjjug7FK8KXaU9q sending SUBSCRIBE (Mid: 1, Topic: health/+, QoS: 0, Options: 0x00) ②
Client mosq/jvQbjjug7FK8KXaU9q received SUBACK
Subscribed (mid: 1): 0
```

**清单 4-16**
订阅本地主机的健康主题

订阅确认非常重要；如果你在控制台中没有看到它，说明 MQTT 应用程序已关闭，或者如果在真实世界中，可能是由于 VPN 或其他防火墙规则被阻止了。现在让这个窗口保持运行，并打开一个单独的窗口，以便我们可以向它发布消息。

#### 发布

让我们使用在清单 4-17 中创建的那个健康数据文件，并将其发布到主题。在一个新窗口中，我们将使用 `health.json` 数据发布到健康主题。我们应该在新窗口中看到发布的确认信息，并且内容应该会显示在你之前的订阅窗口中。

*   ➀ 我们发布到健康主题的命令。注意 `-f` 用来指定被发布的文件。

*   ➁ 表示发布已成功发送。

```
mosquitto_pub -d -h localhost -p 1883 -t "health/24f89ac6-e53d-418b-be6d-2a7571aa483f" --tls-version tlsv1.2 -f health.json ①
Client mosq/dyjKcKhXJXNet0hbt8 sending CONNECT
Client mosq/dyjKcKhXJXNet0hbt8 received CONNACK (0)
Client mosq/dyjKcKhXJXNet0hbt8 sending PUBLISH (d0, q0, r0, m1, 'health/24f89ac6-e53d-418b-be6d-2a7571aa483f', ... (82 bytes)) ②
Client mosq/dyjKcKhXJXNet0hbt8 sending DISCONNECT
```

**清单 4-17**
发布到本地主机的健康主题

验证一切是否正常工作；通过验证，你会在订阅窗口中看到如清单 4-18 所示的 JSON。

```
Client mosq/jvQbjjug7FK8KXaU9q received PUBLISH (d0, q0, r0, m0, 'health/24f89ac6-e53d-418b-be6d-2a7571aa483f', ... (82 bytes))
{
"status": "Green",
"msg": "Everything is fine",
"timestamp": 1562453750553
}
```

**清单 4-18**
包含 JSON 输出的订阅窗口

我们可以在本章和其他章节中使用这些命令来验证和测试向消息队列发布消息。现在我们已经准备好创建我们的 Rust 应用程序服务了。

### 创建消息服务

如前所述，这将是添加到我们集合中的另一个微服务；我们将使用标准的 `iron` 框架，并借助其日志和路由功能来设置应用程序。我们将不详细涉及这些部分，因为大部分初始设置都是复用之前应用程序的。我们将深入探讨的是创建客户端以及使我们的订阅和发布功能工作的部分。

市面上有几种不同的 crate 可用于创建 MQ 应用程序；它们的抽象层级从非常底层到高级封装不等。许多 crate 的一个问题是对证书的支持（我们将在后面的章节中使用）。我们将要使用的 crate 是 `rumqtt` crate（[`https://crates.io/crates/rumqtt`](https://crates.io/crates/rumqtt)）。这个 crate 可以轻松创建支持安全连接的客户端、发布、订阅以及处理来自系统的回调。我们的 MQ 应用程序将需要 `rumqtt` 和 `crossbeam-channel` crate；我们已在代码清单 4-19 中导入了它们。

```toml
# Used to generate the name of the connection
sys-info = "0.6.0"
rumqtt = { version =  "⁰.31", features = ["chrono"] }
```

**清单 4-19**
启用了 `chrono` 功能的 Rumqtt Crate

安装好这些之后，让我们回顾一下我们计划创建的内容：

1.  **客户端创建** – 我们需要一个函数，给定参数（如 URL、端口），将连接到消息队列并启动客户端。此方法将返回两样东西：一个客户端和一个通知处理器。

2.  **通知监视器** – 我们创建的客户端将返回一个通知句柄；这意味着我们需要创建一个方法来处理通知（通常在订阅时），以处理返回的通知。

3.  **订阅函数** – 给定一个客户端和主题，我们希望订阅给定的主题。

4.  **发布函数** – 给定一个客户端、主题和有效载荷，我们希望发布到给定的主题。

5.  **Iron 中间件** – 由于我们计划在 Rust 的 `iron` 操作中部分使用，我们需要在中间件中创建并暴露客户端。

我们将在本章的剩余部分逐步完成这些步骤；让我们从创建客户端开始。为了创建客户端，我们定义一个包含客户端所有必要配置的 `struct`。目前，该 `struct` 只需要包含两项：服务器和端口，如代码清单 4-20 所示。

*   ➀ 用于保存服务器 URL 的变量（在我们的例子中是 `localhost`）。

*   ➁ 用于保存服务器端口的变量（`1883`，因为我们通过 TCP 连接）。

*   ➂ 这将用于帮助我们生成客户端 ID，提供我们所在服务器的名称。

# MQTT客户端与QoS配置

## 客户端配置

```rust
#[cfg(feature = "ch04")]
#[derive(Debug, Clone)]
pub struct MqttClientConfig {
pub mqtt_server: String, ①
pub mqtt_port: u16, ②
}
#[cfg(feature = "ch04")]
impl MqttClientConfig {
pub fn server_name(&self) -> String { ③
match sys_info::hostname() {
Ok(name) => {
name
},
Err(error) => {
"server".to_string()
}
}
}
}
```

`Listing 4-20` 配置结构体；这将位于文件 `mqtt/mod.rs` 中

这些字段应通过环境变量创建，并在 `main` 中设置，就像我们在前面章节中所做的那样。创建客户端时，需要注意这个名称对于到服务器的连接应该是唯一的，并且应该有一定的意义，以便在 Web UI 上查看时，你能知道它是哪个客户端。考虑到这一点，我们将创建客户端，传入配置和客户端的唯一名称。在代码清单 4-21 中，是我们的 `create_client` 函数。

*   `rumqtt`导入项。
*   我们使用一个通用的 MQ 名称、传入的名称和服务器名称创建一个自定义客户端 ID。后者在多个开发者尝试针对远程服务进行编码且不希望发生冲突时是必需的。
*   根据我们传入的配置和其他变量创建 `MqttOptions`。
*   启动客户端，返回 `MqttClient` 和 `crossbeam_channel::Receiver<Notification>`。

```rust
use rumqtt::{MqttClient, MqttOptions, QoS, ReconnectOptions, Notification, Receiver}; ①
use super::MqttClientConfig;
const CLIENT_NAME: &str = "mqtt";
#[cfg(feature = "ch04")]
fn create_client(config: &MqttClientConfig, name: &str)
-> (MqttClient, Receiver) {
let client_id = format!("{}-{}-{}", CLIENT_NAME, name, config.server_name()); ②
debug!("Create the connection ... ");
let reconnection_options = ReconnectOptions::Always(10);
let mqtt_options = MqttOptions::new(client_id, config.mqtt_server.as_str(), config.mqtt_port) ③
.set_keep_alive(10)
.set_reconnect_opts(reconnection_options)
.set_clean_session(false);
MqttClient::start(mqtt_options).expect("Issue trying to make a client connection") ④
}
```

`Listing 4-21` `create_client`函数；这将位于文件 `mqtt/client.rs` 中

当调用此函数时，我们将拥有一个可以对其发起请求的活动客户端。

## 服务质量（QoS）

接下来我想讨论的一个主题是服务质量（QoS）。这在消息队列中很常见，如果你从未使用过，了解一下它们的工作原理是好的，更重要的是了解它们如何保证传递。以下是 MQTT 中使用的三个 QoS 级别：

*   QoS 0 – 至多一次
*   QoS 1 – 至少一次
*   QoS 2 – 恰好一次

这些 QoS 在发布和订阅时使用，可以根据网络可靠性和应用规则来选择。我们需要根据消息传递的重要性以及重复消息的危害程度来定义这些级别。请记住，对于主题，可以有多个客户端发布和多个客户端订阅。现在棘手的地方在于，订阅者和发布者不必使用相同的 QoS 级别；在这种情况下会发生什么？如果订阅者定义的 QoS 低于发布时的级别，代理会将消息降级，并以较低的 QoS 发送给订阅者。让我们看看每个 QoS 级别的含义。

### 至多一次 – QoS 0

这是我们传递系统中保证级别最低的方法，但也是开销最少的。在发布此消息时，客户端将消息发送给代理然后忘记它。不保证传递；它只是发送给代理然后继续处理自己的事务。这对于对应用程序正确运行无关紧要的消息是好的。在我们的应用程序中，`health`检查可以是 QoS 0。如果消息丢失或未传递，这并不是世界末日，而且另一个健康检查很快就会再来。

### 至少一次 – QoS 1

第二种方法，QoS 1，是双向通信。发布者发送一个数据包并等待代理通过发送一个 `PUBACK` 数据包来确认它已收到该数据包。但是，如果未收到 `PUBACK`，它将发送另一条消息。现在，消息可能由于网络拥塞、代理响应慢等原因而未被传递。在这种情况下，代理可能会看到同一条消息两次，因此任何客户端也会收到它两次。这对于像 `recording` 这样的主题来说没问题；我们希望保证当我们说开始或停止录制时，代理会收到它；然而，如果代理向客户端发送了两个 `start` 命令，这不会造成什么影响，因为它已经开始了。

`恰好一次 - 服务质量等级 2`

最后一种等级在网络流量方面开销最大，但它保证代理不仅能接收到消息，而且只会接收一次。这通过一个四部分的握手来实现。只有当客户端接收重复消息可能导致意外后果时，才应使用 QoS 2。我们的系统不会使用它，但想象一下，如果你正在向一辆遥控车发送命令，你发送了“左转”，显然接收一次“左转”与接收两次“左转”会导致非常不同的行为。

既然我们已经创建了客户端并初步理解了 QoS，现在让我们转向订阅一个主题。

## 订阅健康主题

对于我们的用例，我们将订阅健康主题。要订阅一个主题，我们需要定义一个非阻塞调用来订阅该主题，因为主题可能在任何时间点接收数据，但我们希望继续我们的处理流程。`create_client`返回的元组的一部分是一个通知接收器，它将包含来自订阅的任何通知。为了便于处理，我创建了一套通用代码，我们可以将接收器传入其中来处理订阅者的通知；该代码位于清单 4-22。

*   `monitor_notifications`函数所需的导入。
*   我们的函数签名，包含接收到的通知、一个客户端和一个用于转发消息的函数。
*   我们派生一个线程来执行一个无限的`for`循环。线程是必要的，这样我们就不会阻塞其他方法调用。
*   通知可以有多种类型，主要是确认数据包。但我们真正关心的只有实际的 `Publish` 通知。
*   将有效载荷转发给我们传入的函数。

```rust
use rumqtt::{Receiver, Notification}; ①
use rumqtt::Notification::{Publish};
use std::{thread, str};
use log::{debug, error};
// 监控通知接收器的通知。
#[cfg(feature = "ch04")]
pub fn monitor_notifications(notifications: Receiver, url: String, f: fn(&str, String, String)) { ②
    thread::spawn(move || { ③
        for notification in notifications {
            debug!("Notification {:?}", notification);
            match notification {
                Publish(p) => { ④
                    // 检索有效载荷并将其转换为字符串。
                    let pl = String::from_utf8(p.payload.to_vec());
                    debug!("The Payload :: PKID: {:?}, QOS: {:?}, Duplicate: {:?}", p.pkid, p.qos, p.dup);
                    match pl {
                        Ok(payload) => f(url.as_str(), p.topic_name, payload), ⑤
                        Err(error) => {
                            error!("Error sending the payload: {:?}", error)
                        },
                    };
                },
                _ => debug!("n/a")
            }
        }
    });
}
```

**清单 4-22**

`monitor_notifications` 函数；该代码将位于文件 `mqtt/mod.rs` 中

你会注意到，正如我之前所说，我将这个函数设计得非常通用，因为我处理消息的大部分操作都是将它们传递给其他微服务。我们同样可以轻松地将其制作成一个包含所有环境变量的 `struct` 容器，甚至是一个泛型结构体来传入。还要注意我们每次都会传入一个函数，这个函数在所有使用场景中必须具有相同的签名；它有三个函数参数：

1. `url` – 我们刚才提到的 url；如果不需要，你总是可以传入一个空字符串。
2. `topic` – 订阅的主题；这是必要的，以防主题包含重要细节，例如健康主题中的 UUID。
3. `payload` – 这是接收到的需要处理的实际消息。

监控器实际上是建立订阅这个等式的后半部分；前半部分是 `subscribe` 函数本身。在清单 4-23 中，我们在应用程序上调用 `subscribe`，传入三个必要的项：客户端、主题和我们的 QoS。

```rust
pub fn subscribe(client: &mut MqttClient, topic: &'static str, qos: QoS) {
    info!("Subscribe and process: : {:?}", topic);
    client.subscribe(topic, qos).unwrap();
}
```

**清单 4-23**

`subscribe` 函数；该代码将位于文件 `mqtt/client.rs` 中

现在我们已经拥有并理解了 `monitor_notifications` 和 `subscribe`，让我们看看如何将其用于健康订阅。在清单 4-24 中，我们设置了一个调用来监控健康订阅。

* ➀ 构成客户端 ID 的唯一名称的一部分。
* ➁ 调用 `create_client` 并返回一个包含客户端和通知的元组。
* ➂ 调用我们之前定义的 `subscribe` 函数。
* ➃ 调用我们之前定义的 `monitor_notifications`，传入我们将要使用的函数 `process`。

## 监控函数

```rust
use crate::mqtt::client::{subscribe, create_client};
use crate::mqtt::{MqttClientConfig, monitor_notifications};
const MOD_NAME: &str = "health"; ①
pub fn monitor(config: &MqttClientConfig, retrieval_svc_url: String) {
    let (mut mqtt_client, notifications) = create_client(&config, MOD_NAME); ②
    ////emqtt::subscribe(&config,"vehicle/+/pulse", &mandalore_url, heartbeat::process);
    info!("订阅设备健康状态 ...");
    subscribe(&mut mqtt_client,"health/+", QoS::AtMostOnce); ③
    debug!("监控通知 ... ");
    monitor_notifications(notifications, retrieval_svc_url,process); ④
}
```

清单 4-24：`monitor` 函数；位于文件 `actions/health.rs` 中

一个重要的收获是，我们需要创建一个 `process` 函数来处理负载。对于我们的方法，我们将获取负载，将其转换为一个 `struct`，并调用 `send_to_service` 方法。目前，这个方法只会输出内容，但在后面的章节中，我们将把它连接到 `retrieval_svc`。在清单 4-25 中，我们展示了 `process` 函数及其辅助函数。

* ➀ UUID 在主题中；我们需要提取它。
* ➁ 使用 `serde_json` 将 JSON 转换为 `struct`。
* ➂ 将主题转换为 UUID 的函数。
* ➃ 用于从主题中识别 ID 的正则表达式。
* ➄ 使用映射到 ID 的正则名称来获取 ID 并将其作为字符串切片返回。
* ➅ 输出最终对象；这是我们后面章节的占位符代码。

# Rust 代码示例与技术说明

## 代码示例与说明

清单 4-25：`process`函数；位于文件`actions/health.rs`中

```rust
pub fn process(url: &str, topic: String, pl: Vec<u8>) {
    info!("负载大小 :: {} ", pl.len());
    let pl = String::from_utf8(pl);
    match pl {
        Ok(payload) => process_and_send(url, topic, payload),
        Err(error) => {
            error!("发送负载时出错: {:?}", error)
        },
    };
}
fn process_and_send(url: &str, topic: String, payload: String) {
    info!("处理健康状态 :: {} :: {}", topic, payload);
    // UUID 和数据
    let uuid = convert_uuid_input(topic.as_ref()); ①
    let mut health_data: HealthData = serde_json::from_str(payload.as_str()).unwrap(); ②
    health_data.uuid = uuid;
    send_to_service(url, &health_data);
}
fn convert_uuid_input(input: &str) -> Option<Uuid> { ③
    match extract_uuid(input) {
        Some(uuid_str) => {
            let uuid = uuid_str;
            Some(Uuid::parse_str(uuid).unwrap())
        },
        None => {
            None
        }
    }
}
fn extract_uuid(input: &str) -> Option<&str> {
    debug!(" 输入 :: {}", input);
    lazy_static! {
        //static ref RE: Regex = Regex::new(r"health/(?P<id>[0-9a-zA-Z_-]*)/check").unwrap();
        static ref RE: Regex = Regex::new(r"health/(?P<id>(.*))").unwrap(); ④
    }
    RE.captures(input).and_then(|cap| {
        debug!("捕获: {:?}", cap);
        cap.name("id").map(|uuid| uuid.as_str()) ⑤
    })
}
pub fn send_to_service(url: &str, data: &HealthData){
    info!("我们正在发送 {:?} 到 {}", data, url); ⑥
}
```

如你所见，我们使用了正则表达式来解析字符串；正则表达式本身是静态的，不会改变。然而，我们不能定义需要函数调用来计算值的`consts`，因此我们使用了`lazy_static`；`lazy_static`宏允许我们创建需要堆分配、向量、哈希映射或在我们的情况下需要函数调用才能初始化的静态变量。让我们也看一下我们创建的结构体；它的定义在清单 4-26 中。

*   ➀ 使用内置的 serde 转换器之一`NaiveDateTime`，你也可以创建自己的自定义转换器。
*   ➁ `status`的可能值。
*   ➂ 从提供的长整型值转换为`NaiveDateTime`。

清单 4-26：`HealthData`结构体；位于文件`actions/health.rs`中

```rust
use chrono::prelude::*;
use chrono::naive::serde::ts_milliseconds::deserialize as from_milli_ts; ①
// 组合自：  use num_traits::{FromPrimitive,ToPrimitive};
use enum_primitive_derive::Primitive;
#[derive(Serialize, Deserialize, Debug, Primitive, PartialEq)]
pub enum Status { ②
    Green = 0,
    Red = 1,
    Yellow = 2
}
#[derive(Serialize, Deserialize, Debug)]
pub struct Peripheral {
    pub name: String
}
#[derive(Serialize, Deserialize, Debug)]
pub struct HealthData {
    pub uuid: Option<Uuid>,
    #[serde(deserialize_with = "from_milli_ts")] ③
    pub timestamp: NaiveDateTime,
    pub status: Status,
    pub msg: String,
    pub peripherals: Vec<Peripheral>
}
```

如果我们只是想将这个结果作为 JSON 转发到另一个端点，转换就不是必要的，但可能是有益的。转换仍然可以作为验证步骤，确保检索到的 JSON 值形式可以被下游进程理解，因为任何 JSON 格式都可能被发送到消息队列。理想情况下，我们仍然应该在这里做验证，以处理错误 JSON 的情况。我将把这个任务留给读者来添加相关代码。

## 发布到录制主题

让我们看一下订阅的另一面：发布。对于发布，我们基本上是“发射后不管”，至少从代码角度来看是这样。根据底层的 QoS，它可能会做更多事情。客户端将执行与之前相同的创建客户端调用，但现在我们将调用`publish`函数，如清单 4-27 所示。

清单 4-27：`publish`函数；位于文件`mqtt/client.rs`中

```rust
pub fn publish(client: &mut MqttClient, topic: &str, payload: String, qos: QoS) {
    info!("发布到主题 : {:?}", topic);
    client.publish(topic, qos, false, payload).unwrap();
}
```

我们所要做的就是创建客户端，并将我们的客户端、主题和负载传递过去发送，这样就完成了。然而，问题是我们计划如何让它工作。我们希望这个消息队列能被对我们服务的外部调用触发。为此，我们将暴露一个`iron`操作，供我们的服务调用，该操作随后将触发消息队列。该操作的路由器在清单 4-28 中定义。

清单 4-28：运行录制函数的操作；位于文件`http.rs`中

`recording: post "/recording/:id/:type" => recording::run,`

在这里，我们传入了设备的 UUID、类型（开始、暂停、停止）和相机的 UUID。现在，我们如何让客户端在操作中可用？答案如你所猜，与我们在上一章中通过中间件将数据库暴露给`iron`应用程序的方式相同。

## 消息队列中间件

我们将创建一个中间件，用于在 Iron action 中暴露客户端。以下是创建该中间件需要经历的步骤；由于我们已经创建过两次中间件，这里不会过度深入讲解每个部分的具体作用。但首先，初始化 MQ 中间件的主要入口点是将配置传递到应用程序中。在代码清单 4-29 中，我们设置了中间件以接收我们先前创建的 `MqttClientConfig`。

代码清单 4-29 中间件定义；此代码将位于文件 `mqtt/middleware.rs` 中

```rust
use super::MqttClientConfig;
use super::client::create_client;
pub struct MqttClientMiddleware {
    config: MqttClientConfig,
    client: Option
}
impl MqttClientMiddleware {
    pub fn new(config: MqttClientConfig) -> MqttClientMiddleware {
        MqttClientMiddleware {
            config: config,
            client: None
        }
    }
}
```

接下来，我们将为刚创建的`struct`实现`BeforeMiddleware` trait，并创建一个 trait，该 trait 将把方法调用暴露给`Request`上的扩展。所有这些都在代码清单 4-30 中编写。

*   ➀ 将值设置到配置中。
*   ➁ 在方法调用前插入配置。
*   ➂ 暴露一个可在 action 中使用的 trait，该 trait 提供了`mqtt_client()`方法。
*   ➃ 调用我们先前创建的`create_client`。
*   ➄ 一个用于客户端创建名称的随机生成器。

```rust
// 我们的元组结构体
pub struct Value(MqttClientConfig, Option); ①
// 这部分仍然让我有点困惑
impl typemap::Key for MqttClientMiddleware{ type Value = Value; }
impl BeforeMiddleware for MqttClientMiddleware {
    fn before(&self, req: &mut Request) -> IronResult {
        req.extensions.insert::(Value(self.config.clone(), None)); ②
        Ok(())
    }
}
// TODO 看看是否能搞定，如果不行就移除
//impl AfterMiddleware for MqttClientMiddleware {
//    fn after(&self, req: &mut Request,  res: Response) -> IronResult {
//        let config_val = req.extensions.get::().expect("Mqtt Client");
//        let Value(ref config, client) = config_val;
//        match client {
//            Some(mut client_val) => {
//                client_val.shutdown();
//            }
//            _ => {}
//        }
//        Ok(res)
//    }
//}
pub trait MqttRequestExt {
    fn mqtt_client(&mut self) -> (MqttClient, Receiver); ③
}
impl MqttRequestExt for Request {
    fn mqtt_client(&mut self) -> (MqttClient, Receiver) {
        debug!("Get Client Request");
        let config_val = self.extensions.get::().expect("Mqtt Client");
        let Value(ref config, _) = config_val;
        // 为每个请求在此处创建客户端
        let (client, note) = create_client(&config, random().as_str()); ④
        // 保存客户端
        self.extensions.insert::(Value(config.to_owned(), Some(client.clone())));
        return (client, note);
    }
}
fn random() -> String { ⑤
    use rand::{thread_rng, Rng};
    use rand::distributions::Alphanumeric;
    thread_rng()
        .sample_iter(&Alphanumeric)
        .take(5)
        .collect()
}
```

代码清单 4-30：中间件实现；此代码将位于文件`mqtt/middleware.rs`中。

有一个有趣的部分需要注意，那就是随机生成器。在我们的订阅者模式中，每个服务器通常只有一个订阅者，不存在名称冲突的可能性。但在这里，我们并不确定是哪个发布者在使用它，而且我们可能会同时有多个对同一发布的请求，我们不希望引起客户端冲突。这里有个小提示，我们尚未对连接进行池化处理。理想情况下我们应该这样做，因为可能会创建数量惊人的客户端。

## 录音模块

让我们在录音模块中利用这个为请求新添加的 trait。该模块将接收一个端点`/recording/:id/:type/:camera`，并负责将信息发送到 MQ，然后由 IoT 设备接收。让我们从代码清单 4-31 开始，设置我们将要将该 URL 信息转换成的`struct`。

*   ➀ 表示录音类型的枚举。
*   ➁ 我们正在创建的 Recording 结构体。

```rust
#[derive(Serialize, Deserialize, Debug)]
enum RecordingType { ①
    Start,
    Stop
}
#[derive(Serialize, Deserialize, Debug)]
struct Recording { ②
    uuid: Uuid,
    rtype: RecordingType
}
```

代码清单 4-31：中间件实现；此代码将位于文件`actions/recording.rs`中。

现在让我们实现`run`函数，它将处理 Iron 请求并将数据发送到消息队列。在代码清单 4-32 中，我们获取请求数据，将其转换为`struct`，然后以 JSON 数据的形式将其发送到`recording/`主题。

*   ➀ 根据 URL 上提供的参数创建`Recording`结构体。
*   ➁ 调用我们刚创建的中间件中的`mqtt_client`；你会注意到我们在通知元组返回上使用了“`_`”，因为我们不会用到它。
*   ➂ 将`Recording`结构体转换为 JSON 字符串。
*   ➃ 调用 MQ 客户端的`publish`方法，将我们的有效载荷发送到正确的主题。

```rust
use crate::mqtt::middleware::MqttRequestExt;
use crate::mqtt::client::publish;
use rumqtt::QoS;
pub fn run(req: &mut Request) -> IronResult {
    info!("Recording Start/Stop");
    let recording = Recording { ①
        uuid: super::get_uuid_value(req, "id"),
        rtype: get_recording_type(req)
    };
    info!("Set Recording Type to : {:?}", recording);
    // 发送数据
    let (mut client, _ ) = req.mqtt_client(); ②
    let topic = format!("recording/{}", recording.uuid);
    let json = serde_json::to_string(&recording).unwrap(); ③
    publish(&mut client, topic.as_str(), json, QoS::AtLeastOnce); ④
    Ok(Response::with((status::Ok, "OK")))
}
fn get_recording_type(req: &Request) -> RecordingType {
    match super::get_value(req, "type").as_ref() {
        "start" => RecordingType::Start,
        "stop" => RecordingType::Stop,
        _ => panic!("You have bad code")
    }
}
```

代码清单 4-32：我们的录音端点实现；此代码将位于文件`actions/recording.rs`中。

我并未包含所有进行值转换的代码；它们基于我们在前一章使用的`Router`扩展以及一些解析。这些代码确实在源材料中，但我们不需要详细讨论它。另外，如我之前提到的，我们使用了`AtLeastOnce`的 QoS（服务质量等级），因为发送多条消息不会对设备状态产生不利影响。

虽然创建中间件部分有点繁琐，但最终，我们得到了非常清晰易读的代码，可以反复复制用于其他 MQ 发布场景。

### 总结

在本章中，我们重点探讨了 GraphQL 和消息传递。GraphQL 能够取代 RESTful API，转而采用结构化格式。我们仍然可以执行所有操作，但以更具描述性的方式进行。GraphQL 在移动应用和 Web 应用之间共享数据时也非常有用。此外，我们还深入介绍了 MQTT 消息传递；MQTT 是任何 IoT 应用程序的关键组成部分之一，因为它允许我们即使在设备离线时也能支持与设备的通信。消息队列提供了有用的屏障，即使在 IoT 设备宕机时也能接受外部命令（反之亦然，但可能性较小）。在下一章中，我们将更多地致力于优化对 `retrieval_svc` 的调用。

脚注 1