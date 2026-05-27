# 2. 开发网站

不可否认，网络现在是地球上最流行的平台之一。万维网上有超过 17 亿个网站。而且如果你查看开发者的招聘信息，Web 开发者占据了其中很大一部分。已经有许多成熟的编程语言用于构建后端：Java、PHP、Python、Ruby、Node.js 和 Go 等，仅举几例。但 Rust 非常适合 Web 领域，原因如下：

*   安全性
*   并发性
*   底层控制

Web 安全一直是所有参与网站建设者的一大难题。但许多漏洞是由 Rust 的类型检查器和借用检查器能够捕获的 bug 引起的。通过让 Rust 在编译时检查你的代码，你可以防止许多可能在你不经意时未被发现并被利用的运行时漏洞。

如今，流行的网站需要处理大量并发用户。因此，并发性和效率对于 Web 服务器软件处理越来越多的用户至关重要。Rust 对“无畏并发”的关注使其更容易处理大量并发请求。相对较新的 `async/await` 语法也使异步 I/O 对普通 Rust 程序员来说更易用。在线程安全和异步 I/O 之上，Rust 控制底层 CPU 和内存的能力为从服务器硬件中榨取更多性能开辟了可能。

Rust 还拥有一个充满活力的生态系统，既提供高级框架，也提供对网络、数据库访问和类型安全模板的底层控制。我们将探索如何使用 Rust 构建一个服务器端渲染的网站。

## 你在构建什么？

在游戏《宝可梦》中，有一个叫“宝可梦图鉴”的设备，它是所有宝可梦的索引/百科全书。在本章中，我们将构建一个名为 *Catdex* 的猫咪图鉴。Catdex 应具备以下功能：

*   显示猫咪列表。这演示了如何使用服务器端模板渲染列表。
*   从数据库读取猫咪数据。这演示了如何使用对象关系映射（ORM）设置数据库。
*   使用表单向数据库添加新猫咪。这演示了如何发送 `POST` 请求并将数据插入数据库。
*   为每只猫咪显示一个特定的详情页。这演示了如何从 URL 路径中读取参数。

构建网站有很多种方法。其中一个重要的区别是服务器端渲染与客户端渲染。在服务器端渲染中，当收到请求时，HTML 是在服务器端生成的。在客户端渲染中，页面主要由 React、Vue 或 Angular 等客户端框架在浏览器中生成。然后，客户端框架会向后端 API 发起 HTTP 请求，以获取应显示在页面上的数据。我们将在第 3 章讨论 RESTful API，并在第 6 章讨论客户端渲染。但在本章中，我们将专注于服务器端渲染。

我们将使用 `actix-web` 框架作为我们的 Web 框架。`actix-web` 并不规定你应该使用哪个模板引擎和数据库。我们将选择 Handlebar 作为模板引擎。对于数据库，我们将通过 Diesel ORM 和 `r2d2` 连接池使用 PostgreSQL 数据库。

## Hello World！

要启动一个 Actix 应用程序，首先需要创建一个 `cargo` 空项目，然后将 `actix-web` 添加为依赖项。在终端中运行以下命令：

```
cargo new hello-world
cd hello-world
cargo install cargo-edit
cargo add actix-web
```

> 提示：`cargo-edit` 扩展会添加一个名为 `cargo add` 的新命令。这可以帮助你添加新的 cargo 依赖项，而无需手动编辑 `Cargo.toml`。

一旦 `cargo` 添加了依赖项，你的 `Cargo.toml` 应该看起来像清单 2-1。

```
[package]
name = "hello-world"
# ...
[dependencies]
actix-web = "3"
清单 2-1
Hello World Actix 应用程序的 Cargo.toml
```

现在，打开 `src/main.rs` 文件，并将清单 2-2 复制进去。

```rust
use actix_web::{web, App, HttpResponse, HttpServer, Responder};

async fn hello() -> impl Responder {
    HttpResponse::Ok().body("Hello world")
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    println!("Listening on port 8080");
    HttpServer::new(|| {
        App::new().route("/hello", web::get().to(hello))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
清单 2-2
Hello World Actix 应用程序
```

清单 2-2 的核心是 `main()` 函数中的 `App` 构建器。`App` 结构体使用构建器模式来构建一个新的应用程序实例。当你调用 `route()` 时，你可以指定当用户访问网站下特定路径时应调用哪个处理程序。在这个例子中，当用户使用 HTTP `GET` 方法（`web::get()`）访问 `/hello` 时，它会调用 `hello()` 处理程序。

`hello()` 处理程序是一个异步函数，它返回一个实现了 `Responder` trait 的对象。`Responder` 是可以转换为 HTTP 响应的东西。它在常见类型（如 `&str`、`String` 和 `u8` 数组）上实现了。在这个简单的例子中，我们用 `HttpResponse::Ok()`（即状态码 200）和一个字符串主体 "Hello world" 来响应。

`HttpServer` 包装了 `App`。`HttpServer` 处理传入的请求并将其传递给 `App`。我们将地址（`127.0.0.1:8080`）`bind()` 到服务器，这样它就会监听指定的 IP 和端口。最后，我们调用 `run()` 来启动服务器并 `await` 它。请注意，`HttpServer` 并不接收一个 `App` 实例。相反，它接收一个 `App` 工厂，这是一个简单的闭包，每次创建一个新的 `App` 实例。这是因为 `HttpServer` 会创建多个工作线程，每个线程运行一个 `App` 实例。这样，我们可以更好地利用多个 CPU 核心，实现更高的扩展性。

你可能还会注意到，`main()` 函数被标注了 `#[actix_web::main]` 属性宏。该属性告诉 Actix 在一个名为 `actix-rt` 的特殊运行时中执行 `main()` 函数，该运行时构建在流行的 Tokio(⁴) 运行时之上。

> 注意：你可能已经注意到，“hello world”程序中的函数前面都有 `async`，并且调用时需要在其后加上 `.await`。这是一个重要的语言特性，使得构建高效 Web 服务器成为可能。当你调用一个普通（即阻塞）函数时，整个线程会阻塞并等待函数返回。但如果函数是 `async`，它会立即返回一个 `Future` 而不是阻塞。当你对该 `Future` 执行 `.await` 时，程序会异步等待它完成，这使得同一线程上的其他任务可以继续执行。
>
> 这在构建 Web 服务器时极其重要。现代 Web 服务器通常需要同时处理大量客户端。如果服务器一次只处理一件事，并且在等待 I/O（输入/输出）（如套接字通信）时阻塞，那么它一次只能服务一个客户端。解决这个问题的一种方法是使用操作系统（OS）中称为*进程*的构造。进程是你的服务器程序的一个实例，操作系统允许你启动多个进程。这样，你就可以让一个进程处理一个客户端。但进程的开销很大，因此扩展性不佳。
>
> 另一种替代方法是使用多个*线程*。线程是一系列可以独立于其他线程运行的指令（及其周围的执行上下文）。线程和进程在每个操作系统中的实现方式不同，但通常来说，线程是一个进程的组成部分。同一进程中的线程共享一些公共资源（如内存空间），因此它们的运行开销低于进程。因此，在相同硬件上，我们可以运行比进程更多的线程，从而服务更多客户端。
>
> 然而，由于网络 I/O 比 CPU 慢得多，大多数情况下，线程都处于空闲状态，等待网络 I/O。虽然线程比进程轻量，但它们仍然有一些开销。通过使用 `async/await`，我们可以在每个线程上潜在服务多个客户端。当服务器等待某个客户端的网络 I/O 时，它可以将其执行权让给同一线程服务的其他客户端。
>
> 这是对 `async/await` 及其如何帮助 Web 开发的过于简化的解释。如果你想了解更多关于 Rust 的 `async/await` 设计的历史和原理，可以观看 Steve Klabnik 的演讲《Rust 的 `async/await` 之旅》（⁵）。你也可以阅读《Rust 异步编程》这本书（⁶）。

要运行此示例，只需在该项目目录下的终端中运行 `cargo run` 命令。一个 Web 服务器将按我们的指定在 `127.0.0.1:8080` 上启动。服务器运行后，打开 Web 浏览器并访问 `http://127.0.0.1:8080/hello`，你将看到 "Hello world" 文本（图 2-1）。

![../images/485175_1_En_2_Chapter/485175_1_En_2_Fig1_HTML.jpg](img/485175_1_En_2_Fig1_HTML.jpg)

**图 2-1** Web 服务器响应 "hello world"

## 提供静态文件

在“hello world”示例中，我们使用一个简单的字符串进行响应。但大多数网页都是用 HTML（超文本标记语言）构建的。你可以在 Rust 代码中将 HTML 写成一个很长的字符串，并以这种方式提供它们，但这将难以管理。更常见的方式是将 HTML 存储为单独的 `.html` 文件，并通过 Web 服务器提供这些文件。一个 HTML 文件通常还会包含其他 CSS、JavaScript 或媒体文件（例如，图片或视频）。Actix 允许你轻松提供所有这些文件，而无需显式编写从磁盘读取文件的代码。

首先，让我们创建将要被提供的文件。我们创建一个名为 `catdex` 的新项目并添加依赖项。然后，我们将创建一个名为 `static` 的文件夹，用于存放静态文件。在 `./static/` 目录下，我们还将创建 `css` 文件夹用于存放 CSS，以及 `image` 文件夹用于存放图片：

```
cargo new catdex
cd catdex
cargo add actix-web actix-files
mkdir static
mkdir static/css
mkdir static/image
```

你可以将一些猫咪图片（JPEG 格式）放入 `static/image` 文件夹。我们还需要在 `static/css` 中创建一个 `index.css` 文件，该文件将被 `static/index.html` 使用。

```
.
+-- Cargo.lock
+-- Cargo.toml
+-- src
|   +-- main.rs
+-- static
+-- css
|   +-- index.css
+-- image
|   +-- british-short-hair.jpg
|   +-- persian.jpg
|   +-- ragdoll.jpg
+-- index.html
```

接下来，创建一个名为 `static/index.html` 的文件，并将代码清单 2-3 中的 HTML 代码粘贴进去。

```

Catdex

Catdex

代码清单 2-3
一个极简的静态 HTML
```

为了提供这个 HTML 文件，你需要安装 `actix-files` crate。我们在之前的 `cargo add` 步骤中已经完成了这一操作。接下来，我们将以下代码粘贴到 `src/main.rs` 中（代码清单 2-4）。

```
use actix_files::{NamedFile};
use actix_web::{web, App, HttpServer, Result};
async fn index() -> Result {
Ok(NamedFile::open("./static/index.html")?)
}
#[actix_web::main]
async fn main() -> std::io::Result {
println!("Listening on port 8080");
HttpServer::new(|| {
App::new()
.route("/", web::get().to(index))
})
.bind("127.0.0.1:8080")?
.run()
.await
代码清单 2-4
提供 index.html 文件
```

这段代码与“hello world”示例几乎相同，除了：

- 路径现在是 `/`（根路径）

- 名为 `index()` 的处理程序现在返回一个 `NamedFile`

`NamedFile::open()` 函数以只读模式打开文件。由于 `NamedFile` 实现了 `Responder`，我们可以直接在处理程序中返回它。它被包装在一个 `Result` 中，以防文件读取失败。

如果你在终端中运行 `cargo run`，服务器应该会在 8080 端口启动。然后，你可以打开浏览器并访问 `http://127.0.0.1:8080/`，查看 `index.html` 的内容是否已被渲染。

由于我们在构建一个猫咪百科全书，我们需要添加一些猫咪图片。你可以将以下 HTML 添加到 `static/index.html` 中（代码清单 2-5）。

```

Catdex

Catdex

British short hair

Persian

Ragdoll

)
代码清单 2-5
包含外部图片和 CSS 的 index.html
```

这个文件现在引入了四个额外的资源：

- `static/css/index.css`

- `static/image/british-short-hair.jpg`

- `static/image/persian.jpg`

- `static/image/ragdoll.jpg`

为每个单独的资源编写自定义路径和处理程序是不可扩展的。因此，我们需要告诉 Actix 自动提供 `static` 文件夹下的每个文件。为了实现这一点，你可以使用 `actix-file::Files` 服务，它通过一些简单的配置为你处理静态文件。你需要在创建 `App` 时注册此服务。将代码清单 2-6 中的代码添加到你的 `src/main.rs` 中。

```
use actix_files::{Files, NamedFile};
use actix_web::{web, App, HttpServer, Result};
async fn index() -> Result {
Ok(NamedFile::open("./static/index.html")?)
}
#[actix_web::main]
async fn main() -> std::io::Result {
println!("Listening on port 8080");
HttpServer::new(|| {
App::new()
.service(
Files::new("/static", "static")
.show_files_listing(),
)
.route("/", web::get().to(index))
})
.bind("127.0.0.1:8080")?
.run()
.await
}
代码清单 2-6
使用 Files 服务提供静态文件
```

在 `App` 工厂中，你可以使用 `.service()` 函数将一个服务附加到应用。`Files` 服务将在特定 URL 路径（第一个参数，`/static`）下提供某个文件夹（第二个参数，`static`）中的静态文件。你可能注意到了，我们还启用了 `.show_files_listing()`。当此功能开启时，如果你打开 `/static` 路径，你将看到该文件夹下所有文件的 HTML 列表（图 2-2）。这对于调试很方便，但在生产环境中应将其关闭以避免安全漏洞（⁷）。

![../images/485175_1_En_2_Chapter/485175_1_En_2_Fig2_HTML.jpg](img/485175_1_En_2_Fig2_HTML.jpg)

图 2-2

由 `.show_files_listing()` 生成的文件列表

如果你运行 `cargo run` 并在浏览器中访问 `http://localhost:8080/`，你会看到 Catdex 现在有了图片（图 2-3）。

![../images/485175_1_En_2_Chapter/485175_1_En_2_Fig3_HTML.jpg](img/485175_1_En_2_Fig3_HTML.jpg)

图 2-3

带有硬编码图片的 Catdex

## 渲染动态模板

你可能会发现清单 2-5 中有一个规律：每个猫咪条目都是一个 `<article>`，其中包含一个 `<h3>` 和一个 `<img>`。唯一的区别在于名称和图片路径。可以想象，当猫咪数量增加时，这种方法就不太可扩展了。最终你会编写大量重复代码。我们可以通过使用模板来重用 HTML 结构。在模板中，我们定义 HTML 结构，但通过编程方式填充图片名称和图片路径。另一个附带好处是，你可以将展示层与数据分离。定义页面外观的 HTML 结构存储在模板中，这样你就可以专注于在 Rust 中处理数据。

有许多可用的模板引擎和语法。我们选择 Handlebars，因为它在 crates.io 上很受欢迎。Handlebars 最初是一个 JavaScript 模板引擎，后来被移植到了 Rust。

# 使用Handlebars

## 安装Handlebars

要安装 Handlebars，请将以下 crate 添加到你的 `Cargo.toml` 文件中（清单 2-7）。

```
[package]
name = "catdex"
```

清单 2-7 用于 Handlebars 的 `Cargo.toml`

```
# ...
[dependencies]
# ...
serde_json = "1.0.53"
handlebars = { version = "3.0.1", features = ["dir_source"] }
```

## 创建模板

然后，你可以将 `static/index.html` 文件转换为模板，如清单 2-8 所示。

```
{{project_name}}

{{project_name}}

{{#each cats}}

{{this.name}}

{{/each}}
```

清单 2-8 Catdex 的 Handlebars 模板

被 `{{}}` 包裹的变量是我们稍后将从 Rust 代码中提供的变量。注意，这里有一个 `{{#each}}...{{/each}}` 块。这个 `#each` 块会遍历一个数组，并使用模板渲染每个元素一次。

## 在Actix中集成

要在 Actix 代码中使用此模板，你需要将清单 2-9 中的代码粘贴到 `src/main.rs` 中。

```
use actix_files::Files;
use actix_web::{web, App, HttpResponse, HttpServer};
use handlebars::Handlebars;
async fn index(hb: web::Data<Handlebars<'_>>) -> HttpResponse {
let data = json!({
"project_name": "Catdex",
"cats": [
{
"name": "British short hair",
"image_path":    "/static/image/british-short-hair.jpg"
},
{
"name": "Persian",
"image_path": "/static/image/persian.jpg"
},
{
"name": "Ragdoll",
"image_path": "/static/image/ragdoll.jpg"
}
]
});
let body = hb.render("index", &data).unwrap();
HttpResponse::Ok().body(body)
}
#[actix_web::main]
async fn main() -> std::io::Result<()> {
let mut handlebars = Handlebars::new();
handlebars
.register_templates_directory(".html", "./static/")
.unwrap();
let handlebars_ref = web::Data::new(handlebars);
println!("Listening on port 8080");
HttpServer::new(move || {
App::new()
.app_data(handlebars_ref.clone())
.service(
Files::new("/static", "static")
.show_files_listing(),
)
.route("/", web::get().to(index))
})
.bind("127.0.0.1:8080")?
.run()
.await
}
```

清单 2-9 在 Actix 中使用 Handlebars

## 工作原理

我们首先关注模板是如何加载的。Handlebars 在使用模板之前会先加载并编译它们。并且它会缓存编译后的模板，这样你每次使用时就不需要重新编译了。因此，我们可以在 `main()` 函数中初始化 Handlebars 模板引擎。要初始化一个 Handlebars 实例，调用 `Handlebars::new()`。然后，我们使用 `register_templates_directory()` 函数来注册 `./static/` 文件夹中所有扩展名为 `.html` 的模板。该函数由 `dir_source` 特性保护，我们在 `Cargo.toml` 中启用了该特性（清单 2-7）。

如前所述，Actix 会在多个线程中创建多个 `App` 实例。为了避免在每个线程中重新编译模板，我们需要一种方法来跨线程共享这个 Handlebars 实例。要在线程间共享状态，你可以使用 Actix 提供的 `web::Data`。包裹在 `web::Data` 内部的共享状态必须能够在线程间共享。幸运的是，Handlebars 是 `Send + Sync` 的，因此它可以被用在 `web::Data` 中。我们调用 `web::Data::new()` 函数并将 Handlebars 实例传递给它。

`web::Data` 对象通过 `.app_data()` 函数提供给 `App` 构建器。因为 `web::Data` 在内部使用 `Arc` 包裹了这个 Handlebars，我们可以低成本地克隆它，以便给每个 `App` 对象提供一个副本。`App` 工厂闭包现在需要获取克隆后的 `web::Data` 对象的所有权，所以你需要为闭包添加 `move`。

`index` 处理函数从其参数中获取共享状态。你可能会注意到该参数的类型是 `web::Data<Handlebars<' _>>`。在处理函数中，你可以使用 `hb.render()` 调用来渲染模板。请记住，模板需要数据来填充动态字段。`render` 函数可以接受任何实现了 `serde`^(⁸) crate 中 `Serialize` trait 的数据。这意味着任何可以序列化的数据都是可以的。为了快速演示，我们使用 `json!` 宏，这样我们可以用 JSON 格式编写一些测试数据。`json!` 宏会将其转换为一个 `serde_json::Value`，该类型实现了 `Serialize` trait。

正如你在代码中所见，我们提供的数据有两个键：

*   `project_name`：一个字符串，用于 HTML 的 `<title>` 和 `<h1>`。

*   `cats`：一个包含猫咪名称和图片路径的数组。这用于生成猫咪列表。

你会发现这些键在模板中也被使用了（清单 2-8）。