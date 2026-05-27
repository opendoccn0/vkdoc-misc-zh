# 5. REST API

你刚刚用 Rust 构建了一个网页前端。但网络世界极为庞大，无论是内容类型、所用技术还是原始数量都是如此。在撰写本书时，万维网上已有超过 18 亿个网站。如果你浏览软件开发者职位，网页开发者占据了招聘岗位的很大一部分。既然你已经看到了 Rust 如何在前端替代 JavaScript 框架，那么下一个显而易见的问题是：它在后端（即服务器端）能做什么？目前已经有许多成熟的编程语言用于构建后端应用：Java、PHP、Python、Ruby、Node.js 和 Go，仅举几例流行的语言。但 Rust 在后端开发中的受欢迎程度近年来一直在增长，这主要归功于它在其他现有语言中难以同时找到的几个主要特性，如下所示：
-   **安全性**
-   **并发性**
-   **底层控制**

近年来，在多次备受瞩目的黑客攻击被新闻报道后，网络安全的重要性日益凸显。良好的开发者编码实践对可能出现的错误类型有很大影响，同样，后端开发的语言选择也至关重要。由于其强大的类型系统和借用检查器，Rust 阻止了大量漏洞，例如空指针错误或释放后使用导致的内存损坏。通过让 Rust 在编译时检查你的代码，你可以防止许多可能在运行时未被检测到、最终被恶意方利用的漏洞。安全的 Rust 保证了内存安全，这意味着如果你不在代码中使用`unsafe`关键字，就不应该出现与访问或错误解释底层计算机内存相关的任何错误（这在 C 或 C++ 等语言中是可能且常见的）。

但安全性并非让 Rust 成为优秀选择的唯一原因。流行的网站需要处理大量并发用户，因此并发性和效率对于 Web 服务器软件至关重要。Rust 对“无畏并发”的关注使得处理大量并发请求更加容易。强大的`async/await`语法也让异步输入/输出对于普通 Rust 程序员来说更加易于使用。在线程安全和异步 I/O 之上，Rust 控制底层 CPU 和内存的能力为从服务器硬件中榨取更多性能开辟了可能性。

Rust 还拥有一个充满活力的生态系统，提供了高级框架和对网络、数据库访问和类型安全模板的底层控制。很难找到任何其他编程语言能够在安全性、性能和控制方面达到 Rust 的水平，尤其是考虑到它已有的出色生态系统。我们将在探索如何用 Rust 构建 REST API 和 Web 服务器时充分利用这一点。

在上一章中，你学习了如何构建一个利用强大`yew.rs`框架的交互式前端网站。你将一组初始的猫咪信息打包到应用中，并允许用户添加新的猫咪，但刷新页面会使用户回到应用的初始状态。在大多数 Web 应用中，前端会向一个或多个后端服务器发送请求以获取信息或提交表单。从 Web 服务器检索信息或向其发送信息的最常见方式是通过 REST API，它定义了 Web 上通信的标准方法。REST API 的核心思想非常简单：服务器暴露端点，允许客户端通过 HTTP 请求发送或请求信息。关于 REST API 中应该包含什么、不应该包含什么，有很多设计原则建议，但核心点是 API 是无状态的。任何单个请求都仅基于该请求的参数接收响应，而不是基于特定的客户端或其之前的任何请求。由于数据库中的信息发生变化，API 可能拥有一些状态，但不需要一系列复杂的请求和响应来获取该数据。如果你知道在请求中放入正确的信息，你总能在单个响应中获得你想要的内容。

这种架构对开发团队的一个好处是后端和前端可以独立构建。团队只需要协商一个 API 合同，而不会互相干扰。前端也不需要由应用服务器提供服务。相反，它可以部署在单独的服务器或像 AWS S3 这样的托管服务上，并通过 CDN 提供服务以获得最佳性能。前端甚至可以异步地向后端发起 REST 调用来获取数据，同时显示漂亮的交互式屏幕，而无需重新加载整个页面。

请注意，这种设计（JavaScript 前端和 REST API 后端）并不是创建网站的唯一方式。你可以在服务器上渲染所有 HTML，并在用户访问你的网站时将其与数据一起作为单个包发送。这种服务器端渲染确实有一些好处，例如在搜索引擎优化方面。一个简单的服务器渲染的 HTML 页面也可以加载得更快，并且需要更少的客户端处理能力，并且对于快速调试信息很有用。尽管如此，大多数旗舰 Web 应用倾向于选择某种形式的 JavaScript 前端和 REST API 后端作为其 Web 服务的基础。

## 5.1 你将构建什么？
在本章中，你将构建一个提供 REST API 的 Web 服务器。此 API 将使用与你在上一前端章节中使用的相同类型的猫咪信息，但这次的重点是将该信息传输到服务器和从服务器获取。在端点正常工作后，你将使用对生产级应用重要的附加功能来更新你的服务器，例如输入验证、错误处理、日志记录和测试。你将构建以下内容：
-   一个 RESTful API，以 JSON 格式从数据库返回猫咪列表
-   一个用 HTML 和 JavaScript 编写的前端，消费该 API 以显示猫咪
-   针对猫咪列表 API 端点的集成测试
-   一个向数据库 POST 新猫咪的 API 端点
-   一个根据猫咪 ID 以 JSON 格式返回猫咪详细信息的 API 端点
-   输入验证，以检查 ID 是否有效，如果无效则返回 400 错误请求响应
-   自定义错误处理，以防止用户看到来自服务器的意外错误
-   使用`Logging`中间件进行日志记录
-   启用 HTTPS

我们将使用`Actix-web`框架（版本 4）作为我们的 Web 框架。作为一个后端 Web 框架，`Actix-web`专注于接收和响应 HTTP 请求。HTTP 响应中的数据可以采用多种形式。如果提供的是 REST API，主体通常是（但不总是）JSON 数据。如果响应是更标准的网页，主体可以包含服务器本身渲染的 HTML 和在浏览器中渲染页面的 JavaScript 的混合。在快速介绍了一个 HTML 示例之后，本章大部分时间你将专注于构建 REST API。我们还需要一个数据库来存储我们的猫咪图片。为此，我们将通过`Diesel` ORM 和`r2d2`连接池使用`PostgreSQL`数据库。由于本章的重点是后端开发，我们将用简单的原生 JavaScript 为我们的 API 编写测试页面。在生产应用中，我们可能会从某个基于框架的前端应用（比如你在上一章构建的那个）调用我们的 API，但在这里我们将专注于后端，以免分心。

## 5.2 Hello Backend World！
要启动一个 Actix 应用程序，首先需要用`cargo`创建一个空项目，然后将`actix-web`添加为依赖项。在终端中运行以下命令：
```bash
$ cargo new catdex-api
$ cd catdex-api
$ cargo add actix-web
```
一旦`cargo`添加了依赖项，你的`Cargo.toml`文件应该如代码清单 5-1 所示。如果版本号不匹配，你应该用这里列出的版本号替换文件中的版本号。
```toml
[package]
name = "catdex-api"
#### ...
[dependencies]
actix-web = "4.3.1"
```
代码清单 5-1
Hello World Actix 应用的`Cargo.toml`文件

现在，打开`src/main.rs`文件，并将代码清单 5-2 复制进去。
```rust
use actix_web::{web, App, HttpResponse, HttpServer, Responder};
async fn hello() -> impl Responder {
    HttpResponse::Ok().body("Hello world")
}
#[actix_web::main]
async fn main() -> std::io::Result<()> {
    println!("Listening on port 8080");
    HttpServer::new(|| {
        App::new()
            .route("/hello", web::get().to(hello))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```
代码清单 5-2
Hello World Actix 应用

代码清单 5-2 的核心是`main()`函数中的`App`构建器。`App`结构体使用构建器模式来构建一个新的应用实例。当你调用`route()`时，你需要指定当用户访问网站下的特定路径时，应该调用哪个处理程序。在这个例子中，当用户使用 HTTP `GET`方法（`web::get()`）访问`/hello`时，会调用`hello()`处理程序。

`hello()`处理程序是一个异步函数，它返回一个实现了`Responder` trait 的类型。`Responder`是可以转换为 HTTP 响应的东西。它在常见类型（如`&str`、`String`和`&[u8]`切片）上被实现。在这个简单的例子中，我们以`HttpResponse::Ok()`（即状态码 200）和字符串体 “Hello world” 作为响应。

`HttpServer` 包装了 `App`。它处理传入的请求并将它们传递给 `App`。你将一个地址（`127.0.0.1:8080`）绑定到服务器上，这样它就会监听特定的 IP 和端口。最后，你调用 `run()` 来启动服务器并 `await` 它。注意，`HttpServer` 并不接受一个 `App` 实例。相反，它接受一个 `App` 工厂，这是一个简单的闭包，在被调用时会创建一个新的 `App` 实例。这是因为 `HttpServer` 会创建多个工作线程，每个线程运行一个 `App` 实例。这样它可以更好地利用多个 CPU 核心，实现更高的可扩展性。

你可能还注意到，`main()` 函数被 `#[actix_web::main]` 属性宏注解了。这个属性告诉 Actix 在 `actix_rt` 运行时中执行 `main()` 函数，该运行时构建于流行的 Tokio^(⁸⁴) 运行时之上。`actix_rt::main` 宏在 `actix_web` crate 中被重新导出为 `actix_web::main`，这就是为什么我们不需要将 `actix_rt` 添加为依赖项的原因。

**注意**

你可能已经注意到，Hello World 程序中的函数前面都带有 `async`，并且在调用时需要在其后面加上 `.await`。这是一个重要的语言特性，它使得构建高效的 Web 服务器成为可能。当你调用一个普通（即阻塞）函数时，整个线程会阻塞并等待函数返回。但如果函数是 `async`，它会立即返回一个 `Future` 而不是阻塞。当你 `.await` 那个 `Future` 时，程序会异步地等待它完成，这使得同一线程上的其他任务能够继续执行。

这对于构建 Web 服务器来说极其重要。一个现代的 Web 服务器通常需要同时处理大量客户端。如果服务器一次只处理一件事，并且在等待 I/O（输入/输出）（例如在套接字通信中）时阻塞，那么它在等待单个消息时基本上会处于空闲状态。解决这个问题的一种方法是使用操作系统的一个构造，称为*进程*。进程是一个程序实例，操作系统允许你启动多个进程（就像你打开多个独立的 Web 浏览器一样）。这样，你可以让一个进程处理一个客户端。但是进程的开销很高，因此它的扩展性不会很好（就像打开许多不同的浏览器窗口会降低系统速度一样）。

另一种替代方案是使用多个*线程*。线程是一系列指令（及其周围的执行上下文），可以独立于其他线程运行。线程和进程在每个操作系统中的实现方式不同，但通常线程是进程的一个组件。同一进程中的线程共享一些公共资源，比如内存空间，因此它们的运行开销比进程低（进程通常不与其他副本进程共享任何东西）。因此，在相同的硬件上，我们可以运行比进程更多的线程，从而服务更多的客户端。

然而，由于网络 I/O 比 CPU 慢得多，大多数情况下线程都处于空闲状态，等待网络 I/O（例如等待数据库请求的结果）。虽然线程比进程更轻量，但它们仍然有一些开销。通过使用 `async`/`await`，我们可以在每个线程上潜在地服务多个客户端。当服务器正在等待客户端的网络 I/O 时，它可以将执行权交给同一线程服务的其他客户端。一旦当前任务卡在等待某些通常需要很长时间的事情（比如网络请求）上，它就会通知运行时。然后运行时可以检查是否有任何新的网络响应到来，这些响应是其他任务正在等待的。如果有，相应的任务就会用该任务的结果恢复执行。所有这些都可以在单个线程上发生，这意味着在操作系统级别没有多余的线程上下文切换。这通常会带来更好的性能。

这是对 `async`/`await` 以及它如何帮助 Web 开发的过度简化的解释。如果你想了解更多关于 Rust 的 `async`/`await` 设计的历史和原理，可以观看 Steve Klabnik 的演讲“Rust 的 Async/Await 之旅”。^(⁸⁵) 你也可以阅读《Rust 异步编程》这本书。^(⁸⁶)

要运行这个示例，只需在该项目目录下的终端中运行 `cargo run` 命令。一个 Web 服务器将按照我们指定的方式在 `127.0.0.1:8080` 上启动。服务器运行后，打开一个 Web 浏览器并访问 `http://127.0.0.1:8080/hello`，你将会看到文本“Hello world”（图 5-1）。

![一个 Web 服务器页面的屏幕截图，其中输入了 http 标签，两者都为 127.0.0.1:8080/hello，Web 服务器响应文本 hello world。](img/484794_2_En_5_Fig1_HTML.jpg)

**图 5-1** Web 服务器响应“Hello world”

构建一个 `actix-web` 项目（以及许多其他后端 Web 框架项目）的核心在于定义处理请求的函数，并将这些函数映射到主应用中的路由。在本章的剩余部分，我们将添加更多带有各自路由的处理程序。

## 5.3 提供静态文件服务

在 Hello World 示例中，我们返回了一个简单的字符串。但大多数 Web 服务都是使用 HTML（如上一章所述）或 JSON（我们将在这里看到）构建的。你可以在 Rust 代码中将 HTML 写成一个非常长的字符串并以这种方式提供，但这很快就会变得难以管理。更常见的做法是将任何 HTML 响应存储为单独的 `.html` 文件，并通过 Web 服务器提供它们。一个 HTML 文件通常还会引用其他 CSS、JavaScript 或媒体文件（例如，图片、视频）。Actix 允许你轻松地提供所有这些文件，而无需显式编写从磁盘读取文件的代码。

你可以使用 `mkdir static` 命令在项目中创建一个名为 `static` 的文件夹，该文件夹将存放静态文件。在此文件夹中，你还应该使用 `mkdir static/css` 创建一个 `css` 文件夹。然后，你可以将文件 `static/index.html`（清单 [5-3]）和 `static/css/index.css`（清单 [5-4]）添加到你的项目中。由于其中还没有 JavaScript，页面不会显示任何猫咪。

```css
.cats {
display: flex;
}
.cat {
border: 1px solid grey;
min-width: 200px;
min-height: 350px;
margin: 5px;
padding: 5px;
text-align: center;
}
.cat > img {
width: 190px;
}
```

清单 5-4 `index.css`

```html
<!DOCTYPE html>
<html>
<head>
    <title>Catdex</title>
</head>
<body>
    <h1>Catdex</h1>
    <p>No cats yet</p>
</body>
</html>
```

清单 5-3 `index.html`

**提示**

我们在与提供 REST API 的同一个服务器的 `static` 文件夹中提供静态文件。这仅仅是为了便于开发。在生产环境中，你应该考虑从另一个专门用于提供静态文件的服务器（例如 Nginx）提供静态资源（HTML、CSS、JavaScript）。这给你带来以下几个好处：

- 你可以使用 CDN（内容分发网络）对静态资源进行积极缓存。

- 你的静态服务器和 API 服务器可以独立扩展。

- 部署和维护可能更容易。

要提供 HTML 文件，你需要使用 `cargo add actix-files`（对于本项目，我们使用版本 0.6.2）安装 `actix-files` crate。接下来，将以下代码粘贴到 `src/main.rs`（清单 [5-5]）中。

```rust
use actix_files::{NamedFile};
use actix_web::{web, App, HttpServer, Result};

async fn index() -> Result<NamedFile> {
    Ok(NamedFile::open("./static/index.html")?)
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    println!("Listening on port 8080");
    HttpServer::new(|| {
        App::new()
            .route("/", web::get().to(index))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

清单 5-5 提供 `index.html` 文件

该代码与 Hello World 示例几乎相同，除了：

- 路径现在是 `/`（根）；以及

- 名为 `index()` 的处理程序现在返回一个来自 `actix-files` crate 的 `NamedFile`。

`NamedFile::open()` 函数以只读模式打开文件。由于 `NamedFile` 实现了 `Responder`，我们可以直接在处理程序中返回它。它被包装在一个 `Result` 中，以防文件读取失败。

图 5-2 在根地址提供索引页面

如果你在终端中运行 `cargo run`，服务器应在端口 8080 上启动。然后，你可以打开浏览器并访问 `http://127.0.0.1:8080/`（因为我们使用根 `/` 作为路由），并看到 `index.html` 的内容被渲染出来（图 [5-2]）。

此时我们看不到任何猫咪。由于我们正在构建一个猫咪百科全书，我们应该添加一些猫咪图片。你可以将 `static/index.html` 更新为以下 HTML（清单 [5-6]）。

```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" type="text/css" href="/static/css/index.css">
    <title>Catdex</title>
</head>
<body>
    <h1>Catdex</h1>
    <div class="cats">
        <div class="cat">
            <img src="/image/british-short-hair.jpg" alt="British short hair">
            <p>British short hair</p>
        </div>
        <div class="cat">
            <img src="/image/persian.jpg" alt="Persian">
            <p>Persian</p>
        </div>
        <div class="cat">
            <img src="/image/ragdoll.jpg" alt="Ragdoll">
            <p>Ragdoll</p>
        </div>
    </div>
</body>
</html>
```

清单 5-6 包含外部图片和 CSS 的 `index.html`

此文件现在导入了以下额外资源：

- `image/british-short-hair.jpg`
- `image/persian.jpg`
- `image/ragdoll.jpg`

你应该使用 `mkdir image` 创建一个 `image` 文件夹，然后将一些猫咪图片放入该文件夹中。完成后，你的目录结构应如下所示：

```
.
+-- Cargo.lock
+-- Cargo.toml
+-- src
|   +-- main.rs
+-- static
|   +-- css
|   |   +-- index.css
|   +-- index.html
+-- image
|   +-- british-short-hair.jpg
|   +-- persian.jpg
|   +-- ragdoll.jpg
```

如果你现在运行项目，你会看到图片加载失败。我们需要为图片路径创建路径处理程序。像为索引所做的那样为每个单独的资源编写自定义路径和处理程序是不可扩展的，因此我们将告诉 Actix 自动提供 `static` 和 `image` 文件夹下的所有文件。为此，你可以使用 `actix-file::Files` 服务，它通过一些简单配置为你处理静态文件。你需要在创建 `App` 时注册此服务。将清单 [5-7] 中的代码添加到 `src/main.rs` 中。

```rust
use actix_files::{Files, NamedFile};
use actix_web::{web, App, HttpServer, Result};

async fn index() -> Result<NamedFile> {
    Ok(NamedFile::open("./static/index.html")?)
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    println!("Listening on port 8080");
    HttpServer::new(|| {
        App::new()
            .service(
                Files::new("/static", "static")
                    .show_files_listing(),
            )
            .service(
                Files::new("/image", "image")
                    .show_files_listing(),
            )
            .route("/", web::get().to(index))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

清单 5-7 使用 `Files` 服务提供静态文件

在 `App` 工厂中，你可以使用 `.service()` 函数将服务附加到应用程序。`Files` 服务将在特定 URL 路径（第一个参数 `/static` 或 `/image`）下提供某个文件夹（第二个参数 `static` 或 `image`）中的文件。你可能注意到我们还启用了 `.show_files_listing()`。当此功能开启时，如果你打开 `/static` 或 `/image` 路径，你将看到一个包含该文件夹下所有文件的 HTML 列表（图 [5-3]）。这对于调试很方便，但在生产环境中应关闭以避免安全漏洞。

图 5-3 由 `.show_files_listing()` 生成的文件列表

图 5-4 带有硬编码图片的 Catdex

现在，如果你运行 `cargo run` 并在浏览器中访问 `http://localhost:8080/`，你会看到 Catdex 现在有了图片（图 [5-4]）。

### 5.4 将猫咪列表转换为REST API

现在你已经有了一个能提供静态 HTML 和图片的基本 web 服务器。数据全部以 HTML 格式提供，这对人类用户很友好，但对于其他可能需要检索数据的 web 服务来说并不理想。让我们将服务器改造为通过 REST API 提供数据。

使用 REST API，我们返回一些结构化数据，前端 JavaScript（或发起请求的其他 web 服务）可以轻松处理这些数据。JSON 是最流行的选择之一。要构建 JSON 响应，你可以使用 `actix-web` 的 `web::Json` 辅助工具，将任何可序列化（即实现了 `impl serde::Serialize`）的 Rust 对象转换为 HTTP 响应。例如，清单 5-8 展示了一个返回硬编码猫咪列表的最小 REST API 端点。注意，由于 `web::Json` 实现了 `Responder` trait，你只需从处理函数中返回 `web::Json`，`actix-web` 就会自动将其转换为合适的 HTTP 响应。进行以下修改，在你的 web 服务器中暴露一个 REST API 端点（注意你还需要运行 `cargo add serde --features derive` 来为项目添加带派生宏的 `serde`）。

```rust
use actix_files::{Files, NamedFile};
use actix_web::{web, App, HttpServer, Result, Responder};
use serde::Serialize;

async fn index() -> Result {
    Ok(NamedFile::open("./static/index.html")?)
}

#[derive(Serialize)]
pub struct Cat {
    pub id: i32,
    pub name: String,
    pub image_path: String,
}

async fn cats_endpoint() -> impl Responder {
    let cats = vec![
        Cat {
            id: 1,
            name: "British Short Hair".to_string(),
            image_path: "image/british-short-hair.jpg".to_string(),
        },
        Cat {
            id: 2,
            name: "Persian".to_string(),
            image_path: "image/persian.jpg".to_string(),
        },
        Cat {
            id: 3,
            name: "Ragdoll".to_string(),
            image_path: "image/ragdoll.jpg".to_string(),
        },
    ];
    return web::Json(cats);
}

#[actix_web::main]
async fn main() -> std::io::Result {
    println!("Listening on port 8080");
    HttpServer::new(|| {
        App::new()
            .service(Files::new("/static", "static").show_files_listing())
            .service(Files::new("/image", "image").show_files_listing())
            .service(web::scope("/api").route("/cats", web::get().to(cats_endpoint)))
            .route("/", web::get().to(index))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

清单 5-8：一个返回硬编码数据的最小 JSON API

现在你可以运行 `cargo run` 来启动服务器。使用 `curl` 测试 API。请注意，你看到的数据将与这里显示的 JSON 相同，但可能不会整齐地分成多行：

```bash
$ curl localhost:8080/api/cats
[{"id":1,"name":"British Short Hair","image_path":"image/british-short-hair.jpg"},
{"id":2,"name":"Persian","image_path":"image/persian.jpg"},
{"id":3,"name":"Ragdoll","image_path":"image/ragdoll.jpg"}]
```

现在我们可以重新审视前端页面，让页面调用 API（清单 5-9）。为了专注于后端，我们将纯 JavaScript 嵌入到 HTML 响应中。这段 JSON 将查询你构建的 REST API。这些 API 调用也可以从完整的前端框架（如前几章中的 `yew.rs` 示例）中进行，代码风格可以更具声明性。在许多情况下，你的 REST API 服务器可能根本不提供任何 HTML，只暴露一个返回 JSON 数据的端点供其他服务使用。这里我们将提供一个简单的页面，既展示 JavaScript 如何调用我们 API 的核心思想，也将其作为调试的有用工具。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Catdex</title>
</head>
<body>
    <h1>Catdex</h1>
    <div id="cats">No cats yet</div>
    <script>
        document.addEventListener("DOMContentLoaded", () => {
            fetch('/api/cats')
                .then((response) => response.json())
                .then((cats) => {
                    // 清除 "No cats yet"
                    document.getElementById("cats").innerText = ""
                    for (cat of cats) {
                        const catElement = document.createElement("article")
                        catElement.classList.add("cat")
                        const catTitle = document.createElement("h3")
                        const catLink = document.createElement("a")
                        catLink.innerText = cat.name
                        catLink.href = `static/cat.html?id=${cat.id}`
                        const catImage = document.createElement("img")
                        catImage.src = cat.image_path
                        catTitle.appendChild(catLink)
                        catElement.appendChild(catTitle)
                        catElement.appendChild(catImage)
                        document.getElementById("cats").appendChild(catElement)
                    }
                })
        })
    </script>
</body>
</html>
```

清单 5-9：让前端调用 API

我们使用 `fetch()` API 发起 GET 调用，并通过一系列 `document.createElement()` 和 `element.appendChild()` 调用将接收到的猫咪绘制到页面上。现在这个页面看起来如图 5-5 所示。

![一张 catdex web 服务器页面的截图，页面下方输入了 http 标签、localhost 8080 forward slash index dot html，服务器显示了三只猫咪的照片，以及带有标题链接的图片，分别是英国短毛猫、波斯猫和布偶猫。](img/484794_2_En_5_Fig5_HTML.jpg)

图 5-5：客户端渲染的 `index.html`

现在，当调用 `/api/cats` 端点时，你的服务器将以 JSON 格式提供猫咪数据。这一点可以通过网站根目录提供的 `index.html` 进行测试。

## 5.5 使用数据库

# 使用 Diesel 连接 PostgreSQL 数据库

## 为什么要使用数据库
到目前为止，我们都是将猫咪数据硬编码在 Rust 程序中。如果猫咪列表永远不会改变，这样处理没问题，但一个总是返回相同数据的 API 实用性并不高。一个功能更完备、交互性更强的 API 应该允许用户添加、更新和删除猫咪，并将所有这些变化的数据存储在某处。实现这一目标的一种简单方法是将数据存储在 `mut` 变量中。在重启服务器之前，这种方式都工作正常，但重启后所有数据都会丢失。在应用程序生命周期结束后持久化数据的最常见方法是使用数据库。它不仅能在服务器重启之间持久化数据，还能提供更高效的查询能力。

## 选择 PostgreSQL 和 Diesel
在本例中，我们将使用 PostgreSQL，一个流行的开源关系型数据库。该数据库作为独立的服务器运行，我们的 Actix 应用程序通过 TCP/IP 与之通信。理论上，我们可以编写直接通过 TCP/IP 连接数据库并发送原始 SQL 查询的代码，但这种方法非常底层，会让我们陷入大量不必要的细节中。因此，我们将使用对象关系映射（ORM）库来桥接 Rust 代码和数据库。ORM 允许你将数据库中的数据作为本地 Rust 对象（结构体和枚举）进行操作。ORM 会在底层将 Rust 代码转换为原始 SQL 并与数据库通信。它抽象了数据库，使你可以使用熟悉的 Rust 语法进行工作。它还允许你在不重写所有 Rust 代码的情况下更换 SQL 引擎（例如 MySQL、SQLite）。我们将使用的 ORM 叫做 Diesel。^(⁸⁹)

## 设置 PostgreSQL 数据库
在开始使用 Diesel 之前，你需要设置一个 PostgreSQL 数据库。大多数 Linux 发行版在其软件包仓库中都包含它，但可能不是最新版本。数据库通常作为后台守护进程自动启动并占用磁盘空间，因此将其安装在日常使用的操作系统上可能有些不便。为了简化操作，我们将使用打包为 Docker 镜像的 PostgreSQL 安装。Docker 是一种容器技术，你可以将其视为轻量级虚拟机。从 PostgreSQL 服务器的角度来看，容器提供了一个独立的操作系统环境，供其运行。但它又是轻量级的，因为容器共享宿主机的操作系统内核。这使我们能够快速启动一个预装了 PostgreSQL 的一次性 Linux 环境。在开发过程中，这种方式的设置和清理都会更容易。

### 安装 Docker
首先，你需要安装 Docker。由于不同 Linux 发行版的安装过程差异很大，你需要找到适用于你特定操作系统的说明。^(⁹⁰) 对于基于 Debian 的 Linux 发行版，你可以在添加仓库后使用 `apt-get` 安装。^(⁹¹)

### 启动 PostgreSQL 容器
Docker 就绪后，你可以使用以下命令启动一个包含 PostgreSQL 服务器的 Docker 容器（注意，根据你安装 Docker 的方式，你可能需要以 root 身份运行此命令以及所有其他 Docker 命令，即使用 `sudo`）：

```
$ docker run \
--name catdex-db \
-e POSTGRES_PASSWORD=mypassword \
-p 5432:5432 \
-d \
postgres:12.3-alpine
```

> **注意**
> 如果你在需要不断调用 `sudo` 才能使用 Docker 的平台上，可能会感到困扰。在 Ubuntu 上，你可以通过运行以下命令来解决这个问题：
> `$ sudo usermod -aG docker $USER`
> 然后你需要注销并以当前用户身份重新登录。你可以搜索其他平台的安装后步骤，以消除对 `sudo` 的需求。

这一行简单的代码包含了大量信息：
* `postgres:12.3-alpine` 是所使用的 Docker 镜像 ^(⁹²) 的名称。这是 Docker 官方提供的镜像。名称中的 “alpine” 表示它基于 Alpine Linux（一个轻量级 Linux 发行版）构建。
* `--name catdex-db` 创建了一个具有自定义名称的 Docker 容器，以便我们稍后识别它。
* `-e POSTGRES_PASSWORD=mypassword` 向容器传递了一个环境变量。在这种情况下， `POSTGRES_PASSWORD` 变量将设置 PostgreSQL 数据库的默认密码。
* `-p 5432:5432` 将宿主机的 `5432` 端口映射到容器的 `5432` 端口。 `5432` 是 PostgreSQL 使用的默认端口。
* `-d` 以后台分离模式运行容器，因此它将在后台运行，不会阻塞控制台。

你可以通过运行 `docker ps` 来验证容器是否已创建并启动。

### 测试数据库连接
在开始使用 Rust 代码与数据库交互之前，我们可以先用命令行客户端测试数据库。使用以下命令安装 PostgreSQL 命令行客户端 `psql` ^(⁹³)：

```
sudo apt install postgresql-client
```

然后，你可以通过以下命令连接到数据库：^(⁹⁴)

```
psql -h localhost -p 5432 --username=postgres
```

该命令会提示你输入密码，你可以输入 “mypassword”。然后，你应该会连接到一个带有交互式提示符的数据库。你可以输入命令 `\dt` 来查看数据库中的表（当前应该为空）。你可以使用 `\q` 命令或 `Ctrl + D` 退出。

## 设置 Diesel
数据库启动并运行后，我们就可以开始设置 Diesel 了。Diesel 提供了一个命令行工具，你可以使用以下命令进行安装（如果出现错误，请参阅下一段）：

```
cargo install diesel_cli --no-default-features --features postgres
```

Diesel 可以与不同的数据库（如 MySQL 和 SQLite）配合使用。默认情况下，CLI 支持所有这些数据库，但这里我们使用 `--no-default-features` 和 `--features postgres` 标志来告诉 Cargo 仅安装 PostgreSQL 集成。你可能会遇到一个关于 `ld` 链接器无法找到库 `pg` 的错误。

这是因为在安装过程中，该工具需要与 PostgreSQL 头文件一起编译。对于非基于 Debian 的操作系统，你可以在 [`https://www.postgresql.org/download/`](https://www.postgresql.org/download/) 获取更多安装帮助。如果你使用的是 Debian/Ubuntu，可以通过以下方式安装头文件：

```
sudo apt-get install libpq-dev
```

我们需要通过环境变量告诉 `diesel` 命令行工具数据库的 URL。在终端中运行以下命令来设置它（注意，你需要在任何新打开的终端中重新运行此命令）：

```
export DATABASE_URL=postgres://postgres:mypassword@localhost
```

然后，在 `catdex-api` 项目目录中运行命令 `diesel setup`。这将创建一个 `migration` 文件夹来存放模式迁移文件，以及一个 `diesel.toml` 配置文件，用于告诉 `diesel` 工具在每次模式更新时更新 `src/schema.rs` 文件。

### 理解模式迁移
模式迁移是一种对数据库模式进行版本控制的方法。在过去，数据库模式的更改是由数据库管理员（DBA）或开发人员以临时 SQL 命令的形式进行的。在没有适当版本控制的情况下进行这样的更改，会阻碍快速回滚或从头重建同一个数据库。使用模式迁移时，你需要编写一个 SQL 脚本来应用模式更改（`up.sql`），以及另一个脚本来撤销更改（`down.sql`）。通过使用这样的脚本，你应该能够轻松地更改和回滚数据库模式。你还可以通过应用所有遗漏的迁移，将旧的数据库更新到最新的模式。迁移工具通常会确定哪些迁移需要应用，这样你就不必手动处理。

### 创建第一个迁移
让我们创建第一个迁移来建立初始模式。运行以下命令创建名为 `create_cats` 的迁移：

```
diesel migration generate create_cats
```

这会在 `migrations/{yyyy-mm-dd-HHMMSS}_create_cats` 文件夹中创建两个文件，分别名为 `up.sql` 和 `down.sql`。

在 `up.sql` 中，让我们编写 SQL 代码来创建 `cats` 表（列表 5-10）。

```sql
CREATE TABLE cats (
id SERIAL PRIMARY KEY,
name VARCHAR NOT NULL,
image_path VARCHAR NOT NULL
)
```
代码清单 5-10
`up.sql`

在 `down.sql` 中，我们需要编写能够撤销 `up.sql` 操作的 SQL（参见代码清单 5-11）。

```sql
DROP TABLE cats
```
代码清单 5-11
`down.sql`

请注意，为简化模型，我们只存储了磁盘上图片的文件路径。在实际生产系统中，你可能会直接将这些图片存储在数据库中，或者存储在其他针对图片数据存储优化过的数据库中（在这种情况下，这里可以存储相应的路径）。编写完迁移代码后，你可以运行 `diesel migration run` 来应用该迁移。这将会执行 `up.sql` 文件。

> **提示**
>
> 与迁移相关的另外两个有用命令如下：
>
> * `diesel migration revert`：执行最近一次迁移的 `down.sql`
> * `diesel migration redo`：依次执行最近一次迁移的 `down.sql` 和 `up.sql`。运行该命令后，你的数据库模式应保持不变（但如果 `down.sql` 删除了表，你可能会丢失一些数据！）。这对于验证你的 `down.sql` 是否按预期工作非常有用。

现在，再次使用 `psql` 连接到数据库，并执行命令 `\dt`，你应该能看到 `cats` 表，以及另一个名为 `__diesel_schema_migrations` 的表（请暂时忽略该表）。

由于我们还没有实现添加新猫的页面，让我们使用 `psql` 插入一些测试数据。在 `psql` 中运行以下 SQL 命令：

```sql
INSERT INTO cats (name, image_path)
VALUES ('Ragdoll', '/image/ragdoll.jpg');
```

数据库中有了数据后，我们需要定义代表表中一行的 Rust 结构体。创建一个新文件 `src/models.rs`，并将以下代码粘贴进去（代码清单 5-12）。同时，从 `main.rs` 中移除 `Cat` 结构体。

```rust
use serde::Serialize;
use diesel::Queryable;
#[derive(Queryable, Serialize)]
pub struct Cat {
    pub id: i32,
    pub name: String,
    pub image_path: String
}
```

代码清单 5-12

定义 ORM 模型

`Cat` 模型的字段与数据库模式相匹配。它还派生了 `Queryable` 特性，以便我们能够将此类型用于 SQL 查询结果，以及派生了 `Serializable` 特性（HTML 模板中需要使用该特性）。顺着这个思路，我们在 `models.rs` 中添加了另一个名为 `IndexTemplateData` 的结构体，它是我们为填充模板而传入的顶层结构体（它同样实现了 `Serializable`，因为这是模板输入的要求）。该结构体包含一个 `Cat` 的 `Vec` 向量，该向量将在我们查询数据库时被填充。这样，当数据从数据库传送到 HTML 模板时，我们可以以一种直观的方式组织数据结构。

为了在 `src/main.rs` 文件中使用它，请在文件开头添加模块导入指令和 `use` 指令。同时，我们还需要引入之前自动生成的 `schema.rs`，使其在 `main` 函数中可用（注意：在做出更多修改之前，项目仍然无法编译）。

```rust
mod model;
mod schema;
use self::model::*;
use self::schema::cats::dsl::*;
```

你可能会想在 `cats_endpoint()` 处理函数内部、在查询数据库之前创建一个数据库连接。但是，每当有新客户端发起请求时，服务器都会创建一个新连接。建立数据库连接的开销很大，因此，更高效的做法是维护一个由少量长期连接组成的连接池，这样每次 `cats_endpoint()` 处理函数需要执行数据库查询时，它都能从连接池中获取一个可用连接，使用完毕后再将其归还给连接池。这不仅减少了创建连接的开销，还减轻了数据库服务器的压力，因为需要管理的连接变少了。Rust 中有一个名为 `r2d2` 的连接池实现。(95) 它通过 `diesel::r2d2` 适配器箱与 Diesel 协同工作。

数据库连接的另一个低效之处在于，Diesel 仅支持同步 I/O。如果我们对 Diesel 进行同步调用，运行请求处理程序的线程将会被阻塞。线程池很快会耗尽，服务器将无法处理更多请求。为了缓解这个问题，我们可以使用 `actix_web::web::block()` 函数。该函数接受一个阻塞函数，并在一个独立的线程池上执行它——该线程池与执行请求处理程序的 Actix 线程池不同。`web::block()` 函数返回一个 future，当阻塞的数据库调用完成时，该 future 会被解析。这样一来，请求处理程序在等待 future 完成的同时，可以将执行权让给其他处理程序，从而提高了整体效率。

为了给 Rust 项目添加 `r2d2` 和 `diesel` 依赖项，你需要像代码清单 5-13 那样编辑 `Cargo.toml` 文件。你还需要添加 `serde_json`。你可以使用 `cargo add` 命令添加所有这些依赖项，但考虑到特定的版本和特性，手动更新文件可以确保版本与这里列出的完全一致。

```toml
[package]
name = "catdex"
#### ...
[dependencies]
actix-files = "0.6.2"
actix-web = "4.2.1"
diesel = { version = "2.0.2", features = ["postgres", "r2d2"] }
handlebars = { version = "4.3.5", features = ["dir_source"] }
r2d2 = "0.8.10"
serde = { version = "1.0.159", features = ["derive"] }
serde_json = "1.0.89"
```

代码清单 5-13

将 `r2d2`、`diesel` 和 `serde_json` 添加到 `Cargo.toml`

我们不仅添加了 `r2d2` 箱，还在 `diesel` 上启用了 `r2d2` 特性。这启用了 `diesel::r2d2` 适配器。

现在我们需要在 `main` 函数中、在设置 `App` 之前配置连接池。修改代码清单 5-8 中的 `main()` 函数，使其遵循代码清单 5-14。

```rust
// ...
use actix_files::{Files, NamedFile};
use actix_web::{web, App, HttpServer, HttpResponse,
                 Result, error, Error};
use diesel::pg::PgConnection;
use diesel::prelude::*;
use diesel::r2d2::{self, ConnectionManager};
use std::env;
type DbPool = r2d2::Pool<ConnectionManager<PgConnection>>;
// ...
// 将 "Cat" 结构体移至 "models.rs"
// ...
async fn cats_endpoint(
    pool: web::Data<DbPool>,
) -> Result<HttpResponse, Error> {
    //...
}
// ....
#[actix_web::main]
async fn main() -> std::io::Result<()> {
    // 设置数据库连接池
    let database_url = env::var("DATABASE_URL")
        .expect("DATABASE_URL must be set");
    let manager =
        ConnectionManager::<PgConnection>::new(&database_url);
    let pool = r2d2::Pool::builder()
        .build(manager)
        .expect("Failed to create DB connection pool.");
    println!("Listening on port 8080");
    HttpServer::new(move || {
        App::new()
            .app_data(web::Data::new(pool.clone()))
            .service(
                Files::new("/static", "static")
                    .show_files_listing(),
            )
            .service(
                Files::new("/image", "image")
                    .show_files_listing(),
            )
            .service(
                web::scope("/api")
                    .route("/cats",
                        web::get().to(cats_endpoint)),
            )
            .route("/", web::get().to(index))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

代码清单 5-14

设置 `r2d2` 线程池

我们首先使用 `env::var` 加载环境变量 `DATABASE_URL`。然后将此数据库 URL 传递给 `ConnectionManager` 的 `new()` 函数。`ConnectionManager` 实现了 `ManageConnection` 特性，`r2d2` 通过该特性来跟踪哪些连接仍然处于活动状态。这个连接管理器被传递给 `r2d2::Pool::builder()`，该构建器实际负责构建线程池。由 `r2d2::Pool::builder()` 创建的 `Pool` 位于一个 `Arc` 内部，因此它可以被克隆，并通过 `App::data` 附加到 `App` 上。

> **注意**
>
> `App::app_data` 和 `App::data` 之间有什么区别？`App::app_data()` 和 `App::data()` 都用于在 Actix 应用程序中创建状态。由于 Actix 会创建一个线程池，并为每个线程运行一个 `App` 实例，你需要决定状态是否需要在多个线程之间共享。
>
> 如果你只想要局部状态，即每个线程拥有自己的状态且状态之间相互独立，可以使用 `App::data()`。
>
> 如果你需要跨所有线程共享的全局状态，则需要构建一个线程安全的指针（通常是 `Arc`），并将其 `clone()` 到所有线程中。然而，`App::data()` 函数会在内部将状态包装在 `Arc` 中，因此会导致一个 `Arc` 包裹另一个 `Arc` 的情况。为了避免这种双重 `Arc`，Actix 允许你使用 `web::Data::new()` 构建共享状态，并通过 `App::app_data()` 传递它。`App::app_data()` 不会将共享状态包装在 `Arc` 中。
>
> 关于澄清甚至简化这两个 API 行为的讨论一直在进行，因此未来可能会发生变化。

`cats` 处理器不再需要自行创建连接，而是从连接池中获取连接（列表 5-15）。

```rust
// ...
async fn cats_endpoint(
    pool: web::Data<Pool<ConnectionManager>>,
) -> Result<HttpResponse, Error> {
    let mut connection =
        pool.get().expect("无法从连接池获取数据库连接");

    let cats_data = web::block(move || {
        cats.limit(100).load::<<&mut PgConnection>>(&mut connection)
    })
    .await
    .map_err(error::ErrorInternalServerError)?;

    Ok(HttpResponse::Ok().json(cats_data))
}
// ...
```

**列表 5-15** 在 cats 端点处理器中使用连接池

现在，如果我们重启服务器并使用 `curl` 再次调用，可以看到 API 从数据库中返回了 cat 数据（注意我们已格式化 JSON 输出，以提高可读性）：

```bash
% curl localhost:8080/api/cats
[
  {
    "id":1,
    "name":"布偶猫",
    "image_path":"/static/image/ragdoll.jpg"
  }
]
```

如果你希望通过图形界面查看此 API 的效果，可以导航至根页面 `127.0.0.1:8080`，你将看到已添加到数据库中的这只猫被显示出来。

## 5.6 使用 POST 命令添加猫

现在你可以动态从数据库检索猫，但还无法添加新猫。接下来你将创建一个端点，用于处理后端 HTTP `POST` 请求。该 `POST` 请求将使用 multipart 请求提供所需的图片和数据，并将其上传到数据库。

你可以先创建接收 HTTP `POST` 的 `/add_cat` 端点。和之前一样，我们添加一个 `async` 函数处理器，并在 `App` 中注册它。在处理器中，我们需要执行以下操作：

1.  解析请求以获取猫名称和图片文件。
2.  将图片文件保存到 `static` 文件夹。
3.  从连接池获取数据库连接。
4.  在数据库中插入新行。
5.  返回适当的 HTTP 响应。

让我们从提取载荷中的字段开始。为了以类型安全的方式从请求中提取信息，我们可以使用*提取器*。`index` 处理器中的 `web::Data` 参数就是一个提取器的例子。其他提取器可以从路径、查询参数、JSON 载荷以及 `application/x-www-form-urlencoded` 表单中获取信息。multipart 载荷提取器可以通过 `actix-multipart` crate 获得。然而，该 crate 提供了底层 API，使用起来相当繁琐。我们将使用一个基于 `actix-multipart` 构建的更高级 crate，名为 `awmp`。

要添加 `awmp`，只需运行 `cargo add awmp`，或手动将 `awmp = "0.8.1"` 添加到你的 `Cargo.toml` 中。创建一个新的 `add_cat_endpoint` 处理器，并将 `awmp::Parts` 提取器作为参数添加（列表 5-16）。

```rust
use std::collections::HashMap;
//...
async fn add_cat_endpoint(
    pool: web::Data<Pool<ConnectionManager>>,
    mut parts: awmp::Parts,
) -> Result<HttpResponse, Error> {
    let file_path = parts
        .files
        .take("image")
        .pop()
        .and_then(|f| f.persist_in("./image").ok())
        .unwrap_or_default();

    let text_fields: HashMap<String, String> =
        parts.texts.as_pairs().into_iter().collect();

    // TODO: 获取连接
    // TODO: 在数据库中插入行
    // TODO: 返回适当的响应
}
```

**列表 5-16** 使用 `awmp::Parts` 提取器

由于我们的输入将同时包含文本和文件字段（猫名称、图片路径和图片文件），`Parts` 提取器会将它们分别放入 `files` 和 `texts` 中。从 `files` 中我们可以 `take()` 一个名为 "image" 的字段，它会返回一个 `Vec<File>`。由于我们知道只有一个名为 "image" 的字段，我们使用 `pop()` 取出第一个 `File`。由于 `pop()` 返回 `Option`，我们使用 `and_then()` 来获取其中包含的文件。`Awmp` 使用 `tempfile` crate 将此文件存储为临时文件，因此我们可以调用 `f.persist_in()` 将其永久保存到 `./image` 文件夹中。

**注意**

在此示例中，我们直接将用户上传的图片保存到 `image` 文件夹，使其立即可供检索。但在生产环境中，这违反了多项安全最佳实践。例如：

*   攻击者可能能够上传伪装成图片的恶意可执行文件或脚本文件。
*   攻击者还可以使用精心构造的文件名，将文件放置到其不应所在的文件夹中。
*   攻击者还可以通过上传同名文件来覆盖他人的图片。

如果你没有足够的安全专业知识，使用第三方文件上传服务是最简单且最安全的方式。它们通常提供某种 SDK（软件开发工具包），你可以轻松将其集成到你的网站中。如果你必须自行构建，有几种方法可以保护网站安全：

*   仅允许特定的文件扩展名。
*   不要信任文件扩展名。检测文件类型以验证它们是否与文件扩展名匹配。
*   在保存前使用杀毒软件扫描文件。
*   净化文件名。
*   随机化文件名。

你可以在 OWASP 关于“不受限制的文件上传”的页面中找到更多攻击与防御策略：[`https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload`](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)。

`texts` 字段包含所有基于文本的输入字段。它有一个 `as_pairs()` 函数，可以返回所有字段，类型为 `(key, value)` 元组构成的 `Vec`。我们可以轻松地将其转换为 `HashMap`，这样无需扫描就能获取特定键的值，具体如下：

```rust
let text_fields: HashMap<String, String> = parts
    .texts
    .as_pairs()
    .into_iter()
    .collect();

// 获取某个键值的示例：
text_fields.get("name").unwrap()
```

## 5.7 API 测试

到目前为止，我们一直在手动测试 API。将测试过程自动化不仅有助于减少人力，还能促使开发者更频繁地进行测试并提供快速反馈。Rust 内置了单元测试功能，你可以用它单独对所有函数进行单元测试，相关内容可在官方 Rust 书籍中了解。不过，本书将重点放在集成测试上，即启动一个真实的 HTTP 服务器，并通过测试请求对其进行测试。

Actix-web 提供了一些辅助函数来设置测试服务器和创建测试请求。一个简单的测试，用于调用 `/api/cats` API，应如下清单 5-20 所示。

```rust
// src/main.rs
// ...
```

现在，我们已经将文件存储到`image`文件夹中，并将所有文本字段保存在`HashMap`里，接下来需要将数据行插入数据库。由于我们使用了 ORM，需要构造一个`Cat`结构体，并使用`diesel::insert_into().values()`。但很快出现了一个问题：我们定义的`Cat`结构体有三个字段：

```rust
#[derive(Queryable, Serialize)]
pub struct Cat {
    pub id: i32,
    pub name: String,
    pub image_path: String
}
```

如果为插入操作构造`Cat`结构体，就必须提供`id`。但在迁移脚本中，我们将`id`的类型声明为`SERIAL`。每当插入新行时，PostgreSQL 会自动递增`SERIAL`字段。如果我们手动设置`id`，PostgreSQL 将无法追踪应用程序使用了哪些`id`，从而产生冲突。为了让 PostgreSQL 自动生成`id`，我们需要定义一个省略了`id`字段的新结构体用于插入。你可以打开`src/models.rs`，并添加一个类似代码清单 5-17 的新结构体（更新时别忘了添加 `use` 指令）。

```rust
use serde::Serialize;
use diesel::{Queryable, Insertable};
use crate::schema::cats;

// ...
#[derive(Insertable, Serialize)]
#[diesel(table_name = cats)]
pub struct NewCat {
    // id 将由数据库自动添加
    pub name: String,
    pub image_path: String,
}
```

代码清单 5-17
用于向 `cats` 表插入数据的模型

不仅省略了`id`字段，我们定义的特征也略有不同。除了序列化所需的`Serialize`特征外，我们还派生了`Insertable`特征。这告诉`diesel`这是一个可以合法插入数据库的结构体。默认情况下，`diesel`会假定你的结构体名称与表名匹配。但由于`Cats`已被占用，我们只能将其命名为`NewCat`。因此，我们需要用`#[diesel(table_name = cats)]`进行注解，以指定它映射到哪张表。

一旦有了这个新结构体，向数据库插入数据行就变得非常简单，如代码清单 5-18 所示。

```rust
async fn add_cat_endpoint(
    pool: web::Data<DbPool>,
    mut parts: Parts
) -> Result<HttpResponse, Error> {
    let file_path = // ...
    let text_fields: HashMap<_, _> = // ...
    let mut connection = pool.get()
        .expect("无法从连接池获取数据库连接");

    let new_cat = NewCat {
        name: text_fields.get("name").unwrap().to_string(),
        image_path: file_path.to_string_lossy().to_string()
    };

    web::block(move ||
        diesel::insert_into(cats)
            .values(&new_cat)
            .execute(&mut connection)
    )
    .await
    .map_err(error::ErrorInternalServerError)?
    .map_err(error::ErrorInternalServerError)?;

    // TODO: 返回一个合适的响应
}
```

代码清单 5-18
向数据库插入一只新猫

最后，我们需要返回一个合适的 HTTP 响应。我们可以简单地返回`201 Created`状态码，表示新资源（即这只猫）已创建。现在你也可以在`main`中将该端点添加到 API 服务中。

请注意，根据你的系统情况，你可能需要更改`awmp`的临时目录才能让项目正常运行。为此，首先在项目目录中运行`mkdir tmp`，然后在你的`App`中添加以下`app_data`条目：

```rust
.app_data(
    awmp::PartsConfig::default().with_temp_dir("./tmp")
)
```

`awmp` crate 在处理临时文件时需要有一个临时目录来移动它们，这里我们将其设置为项目内的一个目录。此时，你应该已经准备好了一个完整的`add_cat`端点，可以参考代码清单 5-19 来运行。

```rust
// ...
async fn add_cat_endpoint(
    pool: web::Data<DbPool>,
    mut parts: awmp::Parts,
) -> Result<HttpResponse, Error> {
    let file_path = parts
        .files
        .take("image")
        .pop()
        .and_then(|f| f.persist_in("./image").ok())
        .unwrap_or_default();

    let text_fields: HashMap<_, _> =
        parts.texts.as_pairs().into_iter().collect();

    let mut connection = pool.get()
        .expect("无法从连接池获取数据库连接");

    let new_cat = NewCat {
        name: text_fields.get("name").unwrap().to_string(),
        image_path: file_path.to_string_lossy().to_string()
    };

    web::block(move ||
        diesel::insert_into(cats)
            .values(&new_cat)
            .execute(&mut connection)
    )
    .await
    .map_err(error::ErrorInternalServerError)?
    .map_err(error::ErrorInternalServerError)?;

    Ok(HttpResponse::Created().finish())
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    // ...
    println!("监听端口 8080");
    HttpServer::new(move || {
        App::new()
            .app_data(web::Data::new(pool.clone()))
            .app_data(
                awmp::PartsConfig::default()
                    .with_temp_dir("./tmp")
            )
            .service(
                Files::new("/static", "static")
                    .show_files_listing(),
            )
            .service(
                Files::new("/image", "image")
                    .show_files_listing(),
            )
            .service(
                web::scope("/api")
                    .route(
                        "/cats",
                        web::get().to(cats_endpoint)
                    )
                    .route(
                        "/add_cat",
                        web::post().to(add_cat_endpoint)
                    )
            )
            .route("/", web::get().to(index))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

代码清单 5-19
完整的 `add_cat_endpoint()` 处理器

要测试该 API，首先从`image`目录中删除所有尚未存入数据库的图片。然后，在包含图片的目录中，运行以下`curl`命令（确保服务器正在运行）：

```bash
curl -F "name=Persian" \
     -F "image=@persian.jpg" \
     localhost:8080/api/add_cat
```

这将向`add_cat`端点提交一张图片及其名称，该端点会将图片保存到`image`文件夹，并将元数据存入数据库。如果你访问网站，现在应该能看到这只新猫出现在首页上。注意，这是在加载猫的图片。

## 5.8 构建猫咪详情 API

`cats` API 过于简单，无法演示查询参数、输入验证和错误处理等高级用例，因此我们将重新构建用于返回单只猫咪详情的`cat` API。

首先，我们来看看前端应如何调用该 API。你可能已经注意到，在代码清单 5-9 中，每只猫咪的名字都是一个指向`/cat.html?id=${cat.id}`的链接。这个页面还不存在，因此你需要在`static/cat.html`中创建它，并将代码清单 5-22 中的代码粘贴进去。

```html
<!doctype html>
<html>
  <head>
    <title>Cat</title>
  </head>
  <body>
    <h1 id="cat-name">加载中...</h1>
    <p><a href="/cats.html">返回</a></p>

    <script>
      // ...
    </script>
  </body>
</html>
```

*清单 5-22 – `static/cat.html` 用于显示单只猫咪详情的页面骨架*

在这个示例中，有几个要点需要关注。首先，我们创建了一个测试模块（`mod tests`），并将测试用例作为 `async` 函数添加进去。测试用例函数需要使用 `#[actix_web::test]` 进行注解，以便它们在 Actix 运行时中运行。运行测试前，你需要使用命令 `cargo add actix_rt` 添加 `actix_rt` crate。

由于我们正在进行集成测试，这涉及启动一个与真实数据库通信的真实 HTTP 服务器（而非使用桩或模拟），因此我们可以通过提取代码创建 `setup_database()` 函数，来复用设置数据库和连接池的代码。

要启动测试服务器，你需要像在 `main()` 函数中那样构造一个 `App` 实例，并将其传递给 `test::init_service()`。当然，你可以省略不相关的路由，以使代码更具可读性且更易于调试。然后，你可以使用 `test::TestRequest` 构建器来创建测试请求。这里我们创建了一个针对 `/api/cats` 的 GET 请求。你可以通过 `test::call_service` 发起调用并获取响应。最后，我们可以使用 `assert!()` 宏检查响应是否表示成功（即状态码在 200–299 范围内）。

**提示**

为避免一次测试运行干扰后续的任何测试运行，你需要在每次测试运行之间清理数据库。你可以创建一个测试用的 PostgreSQL 数据库，并使用 Rust 代码在每次测试前后进行设置和清理。但由于我们使用了 Docker，且创建新数据库相对容易，你可以考虑为每次测试运行创建一个全新的 PostgreSQL 容器，并在测试完成后销毁它。

你可能注意到，设置 `/api/cats` 路由的代码在 `main()` 函数和测试函数中是重复的。随着服务的路由越来越多，这种重复将开始使维护变得困难。Actix-web 提供了一种使用 `App::configure()` 函数来重用配置的方法。你将一个配置函数传递给 `App::new().configure()`。该函数需要接受一个类型为 `web::ServiceConfig` 的参数。`ServiceConfig` 结构体拥有与 `App` 相同的接口，包含 `data()`、`service()`、`route()` 等方法。我们可以创建一个名为 `api_config()` 的函数，用于设置 `/api` 作用域下的所有内容。然后，这个函数可以在 `main()` 函数和集成测试中复用，如清单 5-21 所示。`api_config()` 函数还可以提取到单独的模块中，这样你就可以将配置保存在单独的文件中，以提高可读性。

```rust
// ...

fn api_config(cfg: &mut web::ServiceConfig) {
  cfg.service(
    web::scope("/api")
      .route("/cats", web::get().to(cats_endpoint))
      .route("/add_cat", web::get().to(add_cat_endpoint)),
  );
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
  let pool = setup_database();
  println!("Listening on port 8080");
  HttpServer::new(move || {
    App::new()
      .app_data(web::Data::new(pool.clone()))
      .app_data(
        awmp::PartsConfig::default()
          .with_temp_dir("./tmp")
      )
      .configure(api_config) // 在此处使用
      .service(
        Files::new("/static", "static")
          .show_files_listing(),
      )
      .service(
        Files::new("/image", "image")
          .show_files_listing(),
      )
      .route("/", web::get().to(index))
  })
  .bind("127.0.0.1:8080")?
  .run()
  .await
}

#[cfg(test)]
mod tests {
  use super::*;
  use actix_web::{test, App};

  #[actix_web::test]
  async fn test_cats_endpoint_get() {
    let pool = setup_database();
    let mut app = test::init_service(
      App::new().app_data(web::Data::new(pool.clone()))
        .configure(api_config),
    )
    .await;

    let req = test::TestRequest::get()
      .uri("/api/cats")
      .to_request();

    let resp = test::call_service(&mut app, req).await;
    assert!(resp.status().is_success());
  }
}
```

*清单 5-21 – 使用 `App::configure()` 重用配置*

现在，你可以像运行任何其他 Rust crate 的测试一样，通过在命令行输入 `cargo test` 来运行测试。

```rust
fn setup_database() -> DbPool {
  let database_url = env::var("DATABASE_URL")
    .expect("DATABASE_URL must be set");
  let manager =
    ConnectionManager::<PgConnection>::new(&database_url);
  r2d2::Pool::builder()
    .build(manager)
    .expect("Failed to create DB connection pool.")
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
  let pool = setup_database();
  // ...
}

#[cfg(test)]
mod tests {
  use super::*;
  use actix_web::{test, App};

  #[actix_web::test]
  async fn test_cats_endpoint_get() {
    let pool = setup_database();
    let mut app = test::init_service(
      App::new().app_data(
        web::Data::new(pool.clone())
      ).route(
        "/api/cats",
        web::get().to(cats_endpoint),
      ),
    )
    .await;

    let req = test::TestRequest::get()
      .uri("/api/cats")
      .to_request();
    let resp = test::call_service(&mut app, req).await;
    assert!(resp.status().is_success());
  }
}
```

*清单 5-20 – 调用 `/api/cats` API 的集成测试，已添加至 `src/main.rs`*

const `urlParams` = new `URLSearchParams(window.location.search)`

const `cat_id` = `urlParams.get("id")`

document.addEventListener("DOMContentLoaded", () => {

fetch('/api/cat/${cat_id}')

.then((response) => response.json())

.then((cat) => {

document.getElementById("name").innerText = cat.name

document.getElementById("image").src = cat.image_path

document.title = cat.name

})

})

## 清单 5-22 单只猫咪详情页

上述链接会打开`cat.html`页面，并传递一个查询参数（例如`?id=1`）。这个`id`查询参数通过在JavaScript中创建`new URLSearchParams(window.location.search)`并调用其`.get()`函数，被提取为一个对象。有了猫咪的ID，我们就可以使用`fetch`调用`/api/cat/${cat_id}` API。该API有一个路径参数用于接收ID，并应以JSON格式返回猫咪的详细信息（包括名称和图片路径）。

这个API最简单的实现方式如代码清单5-23所示。

```rust
use serde::Deserialize;

// ...

#[derive(Deserialize)]
struct CatEndpointPath {
    id: i32,
}

async fn cat_endpoint(
    pool: web::Data<Pool>,
    cat_id: web::Path<CatEndpointPath>,
) -> Result<HttpResponse, actix_web::Error> {
    let mut connection =
        pool.get().expect("无法从连接池获取数据库连接");
    let cat_data = web::block(move || {
        cats.filter(id.eq(cat_id.id))
            .first::<Cat>(&mut connection)
    })
    .await?
    .map_err(error::ErrorInternalServerError)?;

    Ok(HttpResponse::Ok().json(cat_data))
}

// ...

fn api_config(cfg: &mut web::ServiceConfig) {
    cfg.service(
        web::scope("/api")
            .route("/cats", web::get().to(cats_endpoint))
            .route("/add_cat", web::get().to(add_cat_endpoint))
            .route("/cat/{id}", web::get().to(cat_endpoint)),
    );
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    // ...
}
```

## 清单 5-23 猫咪 API 的简单实现

这段代码使用`web::Path<CatEndpointPath>`提取器获取`cat_id`，并尝试在PostgreSQL数据库中查找它。如果你在添加新猫咪后运行此代码，然后导航到该猫咪的页面，你会看到如图5-6所示的图像。

![](img/484794_2_En_5_Fig6_HTML.jpg)

我的新猫咪网页服务器页面的截图，下方输入了`http`标签`localhost:8080/cat/5`。它显示标题“my new cat”，并附带一张波斯猫的照片。

## 图 5-6 从 `cat` 端点检索数据渲染的猫咪详情页

但这个实现存在以下几个问题：
*   如果无法从连接池获取连接，由于使用了`expect`，程序会`panic!`并返回500错误。
*   如果数据库中不存在该ID，我们会收到500内部服务器错误。
*   如果路径中的ID不是整数（例如`/api/cat/abc`），会返回404错误，并附带消息`can not parse "abc" to a i16`。
*   如果ID是整数，但不在正确范围内（例如负数），我们会收到400错误请求。
*   在源代码中，错误发生的位置和原因不够清晰。

对于前端来说，`500 Internal Server Error`提供的信息非常有限。前端只知道服务器端出了问题，但无法生成有助于用户解决问题的错误消息。有几种更好的处理方式：
*   当ID无效时（例如不是数字、超出范围），返回400错误。
*   当数据库中不存在该ID时，返回404错误。
*   当我们无法从连接池获取连接时，返回500错误。
*   能够自定义错误消息。
*   在代码中明确错误发生的位置和原因。

# 5.9 输入验证

我们先处理输入验证。我们知道猫咪的ID可能出现多种错误。如果它不是一个整数，Actix-web的类型安全提取器会返回404错误。这个错误可以自定义，但我们稍后再处理。我们先处理ID是整数但不在合理范围内的情况。

因为我们的猫咪ID有模式`id SERIAL PRIMARY KEY`，我们知道PostgreSQL会从1开始，每次插入新行时递增1。因此，ID不能小于1。同时，出于示例目的，如果我们只允许用户向网站添加独特的猫咪品种，那么国际猫协会（TICA）只承认71个标准化品种。如果我们留出一些余量，假设未来猫咪品种可能会翻倍，那么我们大约有`71 × 2 = 142 ≈ 150`个品种。因此，我们可以检查猫咪的ID是否在1到150之间（包含边界），如果不是，我们可以直接拒绝该请求，甚至无需查询数据库。

为了以更声明式的方式验证输入参数，你可以使用`validator` crate。使用命令`cargo add validator --features derive`添加该crate。然后，将其派生到猫咪的ID上，如代码清单5-24所示。

```rust
use validator::Validate;

// ...

#[derive(Deserialize, Validate)]
struct CatEndpointPath {
    #[validate(range(min = 1, max = 150))]
    id: i32,
}

async fn cat_endpoint(
    pool: web::Data<Pool>,
    cat_id: web::Path<CatEndpointPath>,
) -> Result<HttpResponse, actix_web::Error> {
    cat_id.validate().map_err(error::ErrorBadRequest)?;
    // ... 获取连接并从数据库查询
    Ok(HttpResponse::Ok().json(cat_data))
}
```

## 清单 5-24 对猫咪 ID 使用 `validator`

在这段代码片段中，`web::Path`提取器现在尝试从URL中提取`CatEndpointPath`结构体。`CatEndpointPath`被标记为拥有由`validate` crate提供的`Validate`自动派生trait。这意味着你可以调用`CatEndpointPath.validate()`来验证其所有字段。每个字段的验证规则可以单独注解。对于我们的`id`，我们指定它应该是1到150范围内的数字：`#[validate(range(min=1, max=150))]`。`validator` crate还提供了一些常见的检查，例如字段是否为电子邮件、IP地址、URL，或者是否具有特定长度。

在`cat_endpoint`处理函数内部，我们调用`cat_id.validate()`进行验证。如果验证通过，它会返回`Ok<()>`，我们便继续执行代码。如果验证失败，它会返回`Err<ValidationError>`，我们将其转换为`HttpResponse::BadRequest`，并通过`?`运算符强制提前返回。

现在，如果你再次使用`cargo run`启动服务器，并使用超出范围的ID调用API（例如`curl -v localhost:8080/api/cat/9999`或`curl -v localhost:8080/api/cat/-1`），你应该会看到400错误请求响应。

```bash
$ curl -v localhost:8080/api/cat/9999
*   Trying 127.0.0.1:8080...
```

* Connected to localhost (127.0.0.1) port 8080 (#0)
> GET /api/cat/9999 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.81.0
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 400 Bad Request
< content-length: 95
< content-type: text/plain; charset=utf-8
< date: Mon, 03 Apr 2023 18:06:28 GMT
<
* Connection #0 to host localhost left intact
id: Validation error: range [{
"max": Number(150.0),
"min": Number(1.0),
"value": Number(9999)
}]

# 5.10 错误处理

您刚刚看到 `cat_endpoint` 处理程序中的无效输入如何导致错误，但这个简单的端点还有许多其他可能出问题的方式。我们来逐一盘点每种错误是如何被处理的：

- 参数验证可能失败（上一节已处理）。
- 从连接池获取连接可能失败。
- 从数据库查询猫的信息可能失败，原因是：
    - `web::block()` 可能因意外原因失败；
    - Diesel ORM 可能因意外原因失败；或者
    - Diesel 查询可能因猫不存在而失败。^(101)

这些错误可能来自不同的库（`actix-web`、`r2d2`、`diesel`），您一直在通过`.map_err()`和`?`将它们转换为 HTTP 响应。但值得退一步，从整体上看看 Actix-web 如何处理错误。

首先来看 API 端点处理程序的返回类型：`Result<HttpResponse, Error>`。这里的`Error`指的是 Actix-web 自身的`actix_web::Error`^(102)，而非标准库的`std::error::Error`。`actix_web::Error`包含一个 trait 对象`ResponseError`。这个`ResponseError`包含了元数据（例如状态码）和用于构造 HTTP 响应的辅助函数，使得 Actix-web 可以轻松地将`actix_web::Error`转换为 HTTP 错误响应。

由于我们依赖的库返回的大多数错误并非`actix_web::Error`，如果必须用`match`手动处理它们并构造`actix_web::Error`，控制流很快就会变得非常冗长。但在之前的示例中，我们可以这样写：`.map_err(error::ErrorBadRequest)?;`。这是如何工作的呢？

Actix-web 提供了许多辅助函数和隐式类型转换，帮助您更流畅地处理错误。由于选项众多，错误处理可能会变得令人困惑和不知所措。为了简化问题，我们将错误处理分为三大类：

- 使用`actix_web::error`辅助函数，例如`actix_web::error::ErrorBadRequest`
- 使用已实现`ResponseError` trait 的泛型错误
- 使用自定义的错误类型

## 使用 `actix_web::error` 辅助函数

第一种，也可能是最直接的方法，是使用`actix_web::error`辅助函数。在`actix_web::error`模块中，针对大多数常用的 HTTP 状态码都有对应的辅助函数。例如：

- `ErrorBadRequest()`: 400
- `ErrorNotFound()`: 404
- `ErrorInternalServerError()`: 500
- `ErrorBadGateway()`: 502

这些错误辅助函数会包装任何错误并返回一个`actix_web::Error`。例如，`ErrorBadRequest`的签名如下：
```
pub fn ErrorBadRequest(err: T) -> Error
where
    T: Debug + Display + 'static,
```
因此，如果我们调用一个可能返回`Result<T, E>`的函数，我们可以使用`.map_err()`函数将`E`转换为`actix_web::Error`。然后，使用`?`运算符强制处理程序函数提前返回转换后的`actix_web::Error`。
```
cat_id
    .validate()
    .map_err(|e| error::ErrorBadRequest(e))?;
```
或者直接用辅助函数替换闭包：
```
cat_id
    .validate()
    .map_err(error::ErrorBadRequest)?;
```

注意

如果您对`.map_err()`函数不熟悉，它的作用是将`Result`中的`Err`值从一种类型转换为另一种类型，而`Ok`值保持不变。例如，如果我们传入一个将类型`E`的值转换为类型`F`的函数，那么`.map_err()`会将`Result<T, E>`转换为`Result<T, F>`。这对于传递`Ok`值和处理`Err`非常有用。在我们的示例中，我们使用它来将错误转换为 Actix-web 接受的类型。

图 5-7 可视化展示了我们目前使用的错误处理流程。

![](img/484794_2_En_5_Fig7_HTML.jpg)

一个流程图展示了使用错误辅助函数和函数（如`cat_id.validate`、`pool.get`和`map_err`）的各个步骤，以获取诸如`200 OK`和`500 Internal Server Error`之类的结果。

`图 5-7` 当前的错误处理流程

## 使用已实现 `ResponseError` trait 的泛型错误

前面的方法将我们遇到的错误转换（或包装）成了`actix_web::Error`。但是`Responder`的类型定义只要求错误是`Into<Error>`。由于存在`impl<T: ResponseError + 'static> From<T> for Error`的实现，您可以返回任何实现了`ResponseError` trait 的类型。

Actix-web 已经为在 Web 服务中常见的许多错误类型实现了`ResponseError`，例如：

- `std::io::error::Error`：读取文件时
- `serde_json::error::Error`：序列化/反序列化 JSON 时
- `openssl::ssl::error::Error`：建立 HTTPS 连接时

因此，如果您有一些非常简单的处理程序，只包含一种错误，您可以直接返回它。例如，如果您通过在处理程序中使用`NamedFile::open`来提供`index.html`，您只需返回`std::io::Result<T>`（即`Result<T, std::io::error::Error>`），而`io::error::Error`将被转换为 HTTP 响应错误，无需编写任何额外代码（列表 5-25）。
```
use actix_files::NamedFile;
use std::io;

async fn index() -> io::Result<NamedFile> {
    Ok(NamedFile::open("./static/index.html")?)
}
```

**列表 5-25** 返回一个实现了 `ResponseError` 的 `io::Result`

#### 使用自定义错误类型

`impl ResponseError for T` 和 `impl From<T> for Error` 的内置实现在你希望快速返回某些错误、且不想处理类型转换时非常有用。但由于许多错误类型可以轻易地相互转换，你可能会不经意间返回一些向用户暴露了过多细节的错误。在构建 API 时，你需要仔细斟酌暴露多少细节。非常详细的错误有助于调试，但也可能泄漏过多实现细节，为攻击者提供入侵系统的线索。例如，如果应用服务器无法连接到数据库，你可能会忍不住返回一个描述数据库连接失败原因、数据库 IP 和端口，甚至——若你不够谨慎——数据库用户名和密码的错误响应。所有这些信息都可能帮助攻击者根据你所用数据库类型的已知漏洞来策划攻击。相反，你应当只返回一个通用的 500 内部服务器错误，不让客户端知道具体原因。换句话说，区分内部错误（例如数据库因特定原因连接失败）和面向用户的错误（例如 500 内部服务器错误）至关重要。

为了实现这种分离，我们可以实现一个自定义错误类型，让它实现 `ResponseError` trait。该错误类型可以是一个枚举，包含有助于调试的详细原因，但 `ResponseError` 的实现则可以将这些详细错误转换为通用的面向用户错误。我们还可以自定义错误消息，而不是依赖 `actix_web::error` 辅助函数或 `ResponseBuilder` 提供的默认消息。

为了定义自定义错误，我们先创建一个名为 `/src/errors.rs` 的新文件，并在其中创建一个名为 `UserError` 的枚举类型，如清单 5-26 所示。

```rust
#[derive(Debug)]
pub enum UserError {
    ValidationError,
    DBPoolGetError,
    NotFoundError,
    UnexpectedError,
}
```

清单 5-26 自定义错误定义

然后，我们在 `/src/main.rs` 中声明这个模块，并在 `cat_endpoint` 中使用它们（清单 5-27）。

```rust
// ...
mod errors;
use self::errors::UserError;
// ...

async fn cat_endpoint(
    pool: web::Data<DBPool>,
    cat_id: web::Path<CatId>,
) -> Result<HttpResponse, UserError> {
    cat_id.validate().map_err(|_| UserError::ValidationError)?;
    let mut connection = pool.get().map_err(|_| UserError::DBPoolGetError)?;
    let query_id = cat_id.id.clone();
    let cat_data = web::block(move || {
        cats.filter(id.eq(query_id))
            .first::<Cat>(&mut connection)
    })
    .await
    .map_err(|_| UserError::UnexpectedError)?
    .map_err(|e| match e {
        diesel::result::Error::NotFound => UserError::NotFoundError,
        _ => UserError::UnexpectedError,
    })?;
    Ok(HttpResponse::Ok().json(cat_data))
}
// ...
```

清单 5-27 在 `cat_endpoint` 中声明并使用 `UserError`

注意，`cat_endpoint` 现在返回的是 `Result<HttpResponse, UserError>` 类型。`.map_err()` 现在将错误转换为 `UserError`，而不是使用错误辅助函数或 `ResponseBuilder`。我们还在数据库查询调用的 `.map_err()` 中进行了 `match` 匹配，以便能够隔离 Diesel 报告找不到猫咪这一特殊情况（`diesel::result::Error::NotFound`）。

`UserError` 尚未实现 `ResponseError` trait，因此它还不能被转换为 HTTP 响应。我们可以在 `/src/errors.rs` 中实现它，如清单 5-28 所示。你还会注意到我们使用了 `derive_more` crate，以便在 `UserError` 枚举上自动派生 `Display` trait。你可以通过运行 `cargo add derive_more` 来添加这些 crate。

```rust
use actix_web::http::StatusCode;
use actix_web::{error, HttpResponse};
use derive_more::Display;
use serde_json::json;

#[derive(Display, Debug)]
pub enum UserError {
    #[display(fmt = "无效的输入参数")]
    ValidationError,
    #[display(fmt = "内部服务器错误")]
    DBPoolGetError,
    #[display(fmt = "未找到")]
    NotFoundError,
    #[display(fmt = "内部服务器错误")]
    UnexpectedError,
}

impl error::ResponseError for UserError {
    fn error_response(&self) -> HttpResponse {
        HttpResponse::build(self.status_code())
            .json(json!({ "msg": self.to_string() }))
    }
    fn status_code(&self) -> StatusCode {
        match *self {
            UserError::ValidationError => StatusCode::BAD_REQUEST,
            UserError::DBPoolGetError => StatusCode::INTERNAL_SERVER_ERROR,
            UserError::NotFoundError => StatusCode::NOT_FOUND,
            UserError::UnexpectedError => StatusCode::INTERNAL_SERVER_ERROR,
        }
    }
}
```

清单 5-28 为 `UserError` 实现 `ResponseError`

一个 HTTP 响应包含两个关键元素：状态码和响应体。状态码由 `status_code()` 函数决定。该函数是一个简单的 `match` 匹配，将枚举变体转换为相应的状态码。对于响应体，我们希望返回以下格式的 JSON 对象：

```json
{
  "msg": "错误消息"
}
```

```markdown
HTTP 响应在 `error_response()` 函数中使用 `HttpResponse` 构建器生成。消息体通过调用 `self.to_string()` 创建。我们为枚举派生 `Display` trait，并用 `#[display(fmt="...")]` 注解每个变体，以便 `.to_string()` 函数能将枚举变体转换为我们指定的字符串。JSON 响应体使用 `serde_json` 中的 `json!()` 宏进行序列化。

借助这个自定义错误，我们可以创建任意多的内部错误，同时将它们转换为面向用户的通用错误。由于返回类型是 `Result<HttpResponse, UserError>`，编译器会阻止你不经意地返回一个恰好实现了 `ResponseError` 的随机错误。

图 5-8 展示了使用 `UserError` 后的新错误处理流程。

![使用 UserError 后的错误处理流程](img/484794_2_En_5_Fig8_HTML.jpg)

一个流程图展示了使用错误辅助函数和诸如 `cat_id.validate()`、`pool.get()` 和 `map_err()` 等函数后的各个步骤，以获取 `200 OK`、`404 Not Found`、`500 Internal Server Error` 和 `400 Bad Request` 等结果。

### 自定义 `web::Path` 提取器错误

现在我们已经控制了大部分错误，但遗漏了一个情况。如果 ID 无法转换为 `i32`，`web::Path` 提取器将返回一个 404 Not Found 错误，并附带默认错误消息。但该错误也可以通过 `web::PathConfig::error_handler()` 进行自定义。当我们构建 `App`（或 `ServiceConfig`）时，我们可以为 `web::Path` 提取器定义一个自定义错误处理函数，该函数返回自定义错误。我们可以将其添加到 `api_config()` 函数中，如清单 5-29 所示。

```rust
fn api_config(cfg: &mut web::ServiceConfig) {

    cfg.service(

        web::scope("/api")

            .app_data(web::PathConfig::default().error_handler(

                |_, _| UserError::ValidationError.into(),

            ))

            .route("/cats", web::get().to(cats_endpoint))

            .route("/add_cat", web::post().to(add_cat_endpoint))

            .route("/cat/{id}", web::get().to(cat_endpoint))

    );

}
```

清单 5-29：针对 `web::Path` 提取器错误的自定义错误处理函数

因此，我们已经配置了一个自定义错误处理函数，它返回 `UserError::ValidationError`，由于我们在上一节中实现了 `ResponseError`，这将转换为一个 400 Bad Request 错误：

```rust
UserError::ValidationError => {

    StatusCode::BAD_REQUEST

}
```

## 5.12 日志记录

良好的错误处理有助于我们向前端提供有意义的错误状态码和消息。但作为开发者，要真正理解发生了什么，我们需要依赖日志记录。当服务器规模较小且业务逻辑简单时，你可以轻松尝试几个请求并重现一个缺陷。但当你有成千上万的并发用户，都经过不同的代码路径时，就很难精确定位缺陷所在。通过适当的日志记录，你可以了解请求发生了什么，并轻松识别问题和缺陷。它还可能让你了解用户行为和趋势。

在开始日志记录之前，你需要理解一个关键概念：`日志门面` 与 `日志实现`。日志门面定义了日志记录的“接口”。日志实现采用该“接口”并执行实际的日志记录（例如，写入标准输出；写入文件）。日志门面提供了一个额外的抽象层，这样你可以在不重写整个代码的情况下切换不同的实现。这在构建库时特别有用。一个 Rust 库可以使用日志门面进行日志记录，但不选择具体的实现。使用这些库的应用程序可以选择一个实现，只要所有库都采用相同的日志门面，它们就可以使用相同的所选实现。

一个常用的门面是 `log` crate，而 `env_logger` 是一个简单但有效的日志实现。名称中的 `env` 表示你可以使用环境变量配置日志级别。Actix-web 还提供了一个 `Logger` 中间件，它使用 `log` 门面生成访问日志。

要启用 `Logger`，你需要像清单 5-30 所示那样，使用 `Logger` 中间件对 `App` 进行 `.wrap()`。别忘了运行 `cargo add env_logger` 来导入该 crate。

```rust
//...

use actix_web::middleware::Logger;

// ...

#[actix_web::main]

async fn main() -> std::io::Result<()> {

    env_logger::init(); // 初始化 env_logger

    let pool = setup_database();

    println!("监听端口 8080");

    HttpServer::new(move || {

        App::new()

            .wrap(Logger::default()) // 设置日志记录器

            .app_data(web::Data::new(pool.clone()))

            .app_data(awmp::PartsConfig::default()

                .with_temp_dir("./tmp")

            )

            .configure(api_config) // 在此处使用

            .service(

                Files::new("/static", "static")

                    .show_files_listing(),

            )

            .service(

                Files::new("/image", "image")

                    .show_files_listing(),

            )

            .route("/", web::get().to(index))

    })

    .bind("127.0.0.1:8080")?

    .run()

    .await

}
```

清单 5-30：使用 Logger 中间件

`Logger` 中间件使用 `log` 门面，但你需要提供一个日志实现才能使其工作。（对于这个例子，你需要检查添加的版本是 `0.10.0`。）

```rust
#[actix_web::main]

async fn main() -> std::io::Result<()> {

    env_logger::init();

    // ...

}
```

在示例中，我们使用 `Logger::default()` 来获取默认格式。但你也可以在初始化时自定义日志格式。

`log` 门面定义了以下日志级别，按优先级排序：

-   `Error`：表示非常严重的错误。
-   `Warn`：表示危险情况。
-   `Info`：表示有用的信息。
-   `Debug`：表示优先级较低的信息。
-   `Trace`：表示优先级非常低，通常极其详细的信息。

当你选择一个日志级别时，任何优先级高于它并包含该级别的日志都会显示。由于 `env_logger` 的日志级别是通过环境变量配置的，我们可以通过以下方式以 `debug` 日志级别运行服务器：

```shell
RUST_LOG=debug cargo run
```

当你尝试调用 `http://localhost:8080/api/cats` API 时，`Logger` 中间件应该记录此请求（请注意，在你的系统上某些具体信息可能有所不同）：

```text
[2022-12-19T17:52:11Z INFO  actix_server::builder]

Starting 8 workers

[2022-12-19T17:52:11Z INFO  actix_server::server]

Actix runtime found; starting in Actix runtime

[2022-12-19T17:52:41Z INFO actix_web::middleware::logger]

127.0.0.1 "GET /api/cats HTTP/1.1" 200

712 "-" "Mozilla/5.0 (X11; Linux x86_64)

AppleWebKit/537.36 (KHTML, like Gecko)

Chrome/107.0.0.0 Safari/537.36" 0.002274
```

## 清单 5-31

### 自定义日志记录

你也可以记录自定义消息。`log` crate 暴露了用于在特定级别记录日志的宏：`error!()`，`warn!()`，`info!()`，`debug!()` 和 `trace!()`。你可以在所有处理错误的地方添加日志。请注意，我们也可以借此机会回去将 `cats_endpoint` 和 `add_cat_endpoints` 函数的错误类型更改为 `UserError`。

```rust
//...

use log::{error, info, warn};

use actix_web::{web, App, HttpServer, HttpResponse,
    Result}; // 移除 error, Error

// ...

async fn cats_endpoint(
    pool: web::Data,
) -> Result {
    let mut connection =
        pool.get().expect("无法从连接池获取数据库连接");

    let cats_data = web::block(move || {
        cats.limit(100).load(&mut connection)
    })
    .await
    .map_err(|_| {
        error!("阻塞线程池错误");
        UserError::UnexpectedError
    })?
    .map_err(|_| {
        error!("从连接池获取数据库连接失败");
        UserError::DBPoolGetError
    })?;

    return Ok(HttpResponse::Ok().json(cats_data));
}

// ...

async fn cat_endpoint(
    pool: web::Data,
    cat_id: web::Path,
) -> Result {
    cat_id.validate().map_err(|_| {
        warn!("参数验证失败");
        UserError::ValidationError
    })?;

    let mut connection =
        pool.get().map_err(|_| {
            error!("从连接池获取数据库连接失败");
            UserError::DBPoolGetError
        })?;

    let query_id = cat_id.id.clone();
    let cat_data = web::block(move || {
        cats.filter(id.eq(query_id))
            .first(&mut connection)
    })
    .await
    .map_err(|_|{
        error!("阻塞线程池错误");
        UserError::UnexpectedError
    })?
    .map_err(|e| match e {
        diesel::result::Error::NotFound => {
            error!("数据库中未找到猫 ID: {}", &cat_id.id);
            UserError::NotFoundError
        }
        _ => {
            error!("意外错误");
            UserError::UnexpectedError
        },
    })?;

    Ok(HttpResponse::Ok().json(cat_data))
}

// ...

async fn add_cat_endpoint(
    pool: web::Data,
    mut parts: awmp::Parts,
) -> Result {
    let file_path = parts
        .files
        .take("image")
        .pop()
        .and_then(|f| f.persist_in("./image").ok())
        .ok_or_else(|| {
            error!("获取图像路径时出错");
            UserError::ValidationError
        })?;

    let text_fields: HashMap =
        parts.texts.as_pairs().into_iter().collect();

    let mut connection = pool.get()
        .map_err(|_| {
            error!("从连接池获取数据库连接失败");
            UserError::DBPoolGetError
        })?;

    let new_cat = NewCat {
        name: text_fields.get("name").ok_or_else(|| {
            error!("获取名字字段时出错");
            UserError::ValidationError
        }
        )?.to_string(),
        image_path: file_path.to_string_lossy().to_string()
    };

    web::block(move ||
        diesel::insert_into(cats)
            .values(&new_cat)
            .execute(&mut connection)
    )
    .await
    .map_err(|_| {
        error!("阻塞线程池错误");
        UserError::UnexpectedError
    })?
    .map_err(|_| {
        error!("从连接池获取数据库连接失败");
        UserError::DBPoolGetError
    })?;

    Ok(HttpResponse::Created().finish())
}

// ...

#[actix_web::main]
async fn main() -> std::io::Result {
    env_logger::init();
    let pool = setup_database();
    info!("监听端口 8080"); // 新的日志记录行

    HttpServer::new(move || {
        App::new()
            .wrap(Logger::default())
            .app_data(web::Data::new(pool.clone()))
            .app_data(awmp::PartsConfig::default()
                .with_temp_dir("./tmp")
            )
            .configure(api_config)
            .service(
                Files::new("/static", "static")
                    .show_files_listing(),
            )
            .service(
                Files::new("/image", "image")
                    .show_files_listing(),
            )
            .route("/", web::get().to(index))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

这使得我们的代码更长、更详细，但对于在生产环境中调试问题至关重要。

你可以通过运行以下命令启动带日志记录的服务器：
```shell
RUST_LOG=debug cargo run
```

如果你尝试触发校验错误（例如，通过调用 `curl localhost:8080/api/cat/-1`），你应该会看到类似如下的自定义日志：
```
[2022-12-19T18:07:46Z INFO  catdex-api]
Listening on port 8080
[2022-12-19T18:07:46Z INFO  actix_server::builder]
Starting 8 workers
[2022-12-19T18:07:46Z INFO  actix_server::server]
Actix runtime found; starting in Actix runtime
[2022-12-19T18:07:49Z WARN  catdex-api]
Parameter validation failed
[2022-12-19T18:07:49Z DEBUG actix_web::middleware::logger]
Error in response: ValidationError
[2022-12-19T18:07:49Z INFO  actix_web::middleware::logger]
127.0.0.1 "GET /api/cat/-1 HTTP/1.1" 400 33 "-"
"Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36
(KHTML, like Gecko) Chrome/107.0.0.0
Safari/537.36" 0.000380
```

通过精心规划的错误处理和日志记录，你应该能够清晰地了解系统在生产环境中的运行状况。

## 5.13 启用 HTTPS

现在，我们的 API 服务器已准备好为用户提供服务。但我们一直仅使用 HTTP 协议进行测试。要在互联网上实际提供此 API，必须使用 HTTPS 协议，该协议通过 TLS（传输层安全）对通信进行加密。^(103)

启用 HTTPS 首先需要的是域名的证书。通常，你需要从证书颁发机构（CA）获取证书。你可以从 Let's Encrypt^(104) 获取免费证书，这是一家致力于创建更安全 Web 的非营利性 CA。但出于演示目的，我们将创建一个自签名证书；即，我们充当自己的 CA 并签署自己的证书。

要生成证书 `cert.pem` 和私钥 `key.pem`^(105)，可以运行以下命令：

```
sudo apt install openssl # 仅运行一次

openssl req -x509 -newkey rsa:4096 \
-keyout key.pem \
-out cert.pem \
-days 365 \
-sha256 \
-subj "/CN=localhost"
```

`openssl` 工具会要求你为 `key.pem` 文件设置密码。如果你使用这个 `key.pem`，那么每次启动 `Actix-web` 服务器时都需要重新输入密码。要移除密码，可以运行：

```
openssl rsa -in key.pem -out key-no-password.pem
```

这将生成一个新的密钥文件 `key-no-password.pem`。将该文件部署到生产服务器时，请确保使用文件系统权限保护它。

一旦我们拥有了证书和密钥，还需要额外几步来配置 SSL：

*   安装所需的头文件：`sudo apt install libssl-dev`。
*   通过 `cargo add openssl` 将 `openssl` crate 添加到依赖项。
*   通过 `cargo add actix-web --features openssl` 启用 `actix-web` 的 `openssl` 特性（清单 5-32）。

```
[package]
name = "catdex-api"

#### ...

[dependencies]
actix-web = { version = "4.3.1", features = ["openssl"] }

#### ...
openssl = "0.10.49"

Listing 5-32
Enabling the openssl feature for actix-web in Cargo.toml
```

最后，我们可以修改代码，让 `App` 构建器使用 `.bind_openssl()` 而不是 `.bind()`，如清单 5-33 所示。

```
// ...
use openssl::ssl::{SslAcceptor, SslFiletype, SslMethod};
// ...
#[actix_web::main]
async fn main() -> std::io::Result {
    env_logger::init();
    // 设置证书
    let mut builder =
        SslAcceptor::mozilla_intermediate(SslMethod::tls())
            .unwrap();
    builder
        .set_private_key_file(
            "key-no-password.pem",
            SslFiletype::PEM,
        )
        .unwrap();
    builder.set_certificate_chain_file("cert.pem").unwrap();
    let pool = setup_database();
    info!("Listening on port 8080");
    HttpServer::new(move || {
        App::new()
            .wrap(Logger::default())
            .app_data(web::Data::new(pool.clone()))
            .app_data(awmp::PartsConfig::default()
                .with_temp_dir("./tmp")
            )
            .configure(api_config) // 在此处使用
            .service(
                Files::new("/static", "static")
                    .show_files_listing(),
            )
            .service(
                Files::new("/image", "image")
                    .show_files_listing(),
            )
            .route("/", web::get().to(index))
    })
    .bind_openssl("127.0.0.1:8080", builder)? // 绑定
    .run()
    .await
}

Listing 5-33
Enabling SSL
```

现在，如果你通过`cargo run`启动服务器，你应该能够使用`https://localhost:8080`而不是`http://localhost:8080`连接到网站。由于浏览器不信任我们的自签名CA，它会显示一个警告，但对于这个测试场景，你可以告知它你已了解风险并继续访问。

## 5.14 框架备选方案

Rust 中有许多服务端框架可供选择。我们建议一些你可能会觉得有用的高层级框架。有些人想使用像`hyper`这样的底层 HTTP 库来构建 Web 服务器，以便获得更好的控制力，但这需要更深入地理解底层技术，并且需要编写更多代码。就像在编程的许多其他领域中一样，通常最好从较高层级的抽象开始，只有当你确定需要那种控制力或性能时，才向下深入到更低的层级。

如果你需要构建动态网站或强大的 REST API，除了`Actix-web`之外还有很多选择。`Rocket`可能是最有力的竞争对手之一。它虽然尚未达到 1.0 版本，但持续在取得进展。`Warp`也因其在可组合性方面的独特设计而在社区中备受关注，但其文档和在线资源相对较少。还有一些其他框架也相对稳定且易于使用：

- `gotham`
- `tower-web`
- `iron`
- `nickel`
- `Tide`
- `rouille`
- `Thruster`

对于通过 ORM 进行数据库访问，你还可以了解一下`Rustorm`和`SeaORM`。如果你不喜欢使用 ORM，而希望使用原生 SQL，你可以找到许多适用于主流数据库和内存缓存的客户端库：

- `mysql` (用于 MySQL)
- `postgres` (用于 PostgreSQL)
- `mongodb` (用于 MongoDB)
- `redis` (用于 Redis)
- `memcache` (用于 Memcached)

如果你希望你的服务器能够提供更高级、功能更全面的网页，而无需依赖前端框架，你可以依赖静态和动态 HTML 生成的 crate。如果你正在构建一个静态网站，可以使用静态站点生成器，例如`Zola`或`Cobalt`。你也可以在服务端使用各种 HTML 模板引擎动态生成 HTML。一些 Web 框架有自己偏好的特定模板引擎，而另一些则保持开放性（例如`Actix-web`）。如果你的目标是服务端 HTML 生成，有很多模板引擎可供选择：

- `handlebars`
- `tera`（语法受 Jinja2/Django 启发）
- `liquid`
- `askama`
- `tinytemplate`
- `maud`
- `ructe`

除了 REST，还有其他协议可用于构建 API。例如，gRPC 和 GraphQL 是一些流行的替代方案。对于 gRPC，有像`tonic`和`grpc`这样的 crate。对于 GraphQL，有`juniper`。`Juniper`本身不附带 Web 服务器，因此需要集成到像`Actix-web`这样的 Web 框架中。

尽管 JSON 是最流行的数据表示格式之一，但你也可以使用其他格式，例如 XML (`serde-xml-rs`) 或 Protobuf (`protobuf` 或 `prost`)。

最后，`log`允许我们以多种格式进行日志记录，但这仍然是为了供人类阅读。如果我们以机器可读的格式（例如 JSON）记录日志，许多现有的日志分析工具可以帮助我们索引和分析日志。这被称为结构化日志记录。目前，你可以使用`slog`生态系统进行结构化日志记录。也有将结构化日志记录引入到`log`中的努力。

你可以访问 [`https://www.arewewebyet.org/`](https://www.arewewebyet.org/) 找到与 Web 相关的 crate 的完整列表，并了解 Rust Web 生态系统的成熟度概况。

## 5.15 结论

在本章中，你开发了一个服务端 Web 应用程序，该应用既能提供静态页面，又能提供 REST API。你将数据库集成到你的应用程序中，以在访问之间持久化数据。你添加了用于列出猫咪、添加猫咪以及获取系统中单个猫咪更多信息的 API。你还添加了测试、输入验证、错误处理、日志记录和 HTTPS。在下一章中，你将消除对运行应用程序的特定服务器的需求，并在云中开发一个无服务器版本。

# 6. 使用 Amazon AWS Rust SDK 实现无服务器化

在上一章中，你构建了一个能够提供静态网页并与数据库交互的 REST API。当你部署在自己的机器上且仅用于低流量测试时，这种方式运行良好。但当网站需要公开访问时，服务器管理就成了一个难题。传统上，你必须购买物理服务器并在其上运行应用程序。你需要负责 IT 管理的方方面面，例如保持操作系统和系统库的最新状态，确保故障硬件得到替换，以及在停电时仍能保证服务器供电。除非你预算充足且有运维团队，否则这并非一份令人愉快的工作。

如果你不想亲自处理这些麻烦事，有许多公司可以让你将工作外包出去，使用他们的服务器。第三方网页托管和虚拟专用服务器（VPS）服务已经存在了很久。如今，你还有很多基础设施即服务（IaaS）和平台即服务（PaaS）提供商可供选择。他们为你管理服务器，并提供不同层次的抽象，以便你可以专注于你的应用程序。无服务器计算将这一理念推向了极致。通过无服务器计算，你只需编写处理业务逻辑的函数。硬件、操作系统和语言运行时都由服务提供商处理。你还可以将它们连接到托管数据库、消息队列和文件存储，而这些也都由服务提供商完全管理。无服务器计算同样非常适合扩展，既可以让用户每天仅使用几毫秒的几兆字节内存，也可以运行每秒处理数千次操作的全球级 Web 应用程序。

在本章中，你将使用亚马逊云服务（AWS）的顶级无服务器平台`AWS Lambda`作为计算服务。你还将使用`DynamoDB`，一个由 AWS 提供的完全托管的 NoSQL 数据库。AWS 为`AWS Lambda`提供了 Rust 运行时，并为 Rust 提供了 AWS 软件开发工具包（`AWS SDK`），以便你可以通过编程方式控制 AWS 服务。

## 6.1 你将构建什么？

在本章中，你将以一种无服务器的方式重新构建 Catdex REST API，并最终将其实际部署到公共互联网上。你将按照以下步骤学习如何在 AWS 上构建：

*   使用适用于`AWS Lambda`的 Rust 运行时，将 Rust 代码作为`AWS Lambda`函数运行。
*   使用 AWS 无服务器应用模型（AWS SAM）及其易于使用的模板创建 REST API 端点。
*   使用`lambda_http`crate 处理来自 AWS API Gateway 的 API 请求。
*   使用适用于 Rust 的`AWS SDK`写入`DynamoDB`，以创建新的猫条目。
*   从`DynamoDB`读取所有猫条目。
*   将图片直接上传到对象存储服务 S3。
*   从 S3 提供前端服务。
*   启用跨源资源共享（CORS），以便前端可以在不同域名下访问 API。

## 6.2 什么是 AWS Lambda？

`AWS Lambda`是一项允许你在无需预置服务器的情况下运行代码的服务。AWS 管理底层的硬件、网络、操作系统和运行时。作为开发者，你只需上传一段代码，它就会自动运行并扩展。一个 Lambda 函数可以通过手动方式（通过 Web 控制台或`AWS CLI`）触发，也可以由其他 AWS 服务生成的事件触发。对于 REST API，通常使用 API Gateway 或 Application Load Balancer 来处理请求并触发 Lambda 函数。`AWS Lambda`将开发者从配置和管理服务器中解放出来，从而让他们可以专注于代码。你按消耗的计算时间付费（以 100 毫秒为单位），因此如果你的函数处于空闲状态，则无需支付任何费用。Lambda 还可以自动扩展。如果你使用 Lambda 来驱动 REST API，它可以在流量高时自动启动更多 Lambda 实例。

`AWS Lambda`提供了许多语言运行时，例如 Java、Go、PowerShell、Node.js、C#、Python 和 Ruby。它还提供了一个运行时 API，以便你可以构建自定义运行时。^((140)) AWS 已使用此运行时机制发布了一个实验性的 Rust 运行时，因此你可以在 Lambda 上运行 Rust 代码。

注意

支撑`AWS Lambda`的底层技术是`Firecracker`VM。^((141)) 有趣的是，`Firecracker`VM 是用 Rust 编写的。因此，即使你使用其他语言编写 Lambda 函数，你的代码仍然由 Rust 驱动。该项目已由 AWS 作为开源项目发布。你可以访问其 GitHub 仓库 [`https://github.com/firecracker-microvm/firecracker`](https://github.com/firecracker-microvm/firecracker) 来寻找为其做出贡献的方法。

## 6.3 注册 AWS 账户

由于你将在亚马逊云服务（AWS）上运行你的服务，因此你需要注册一个账户。在浏览器中访问 [`https://aws.amazon.com`](https://aws.amazon.com)，点击“创建 AWS 账户”按钮。按照步骤注册一个账户。在此过程中，你可能需要提供信用卡信息。

当你首次注册时，AWS 会提供一年的免费套餐服务（适用使用限制）。这涵盖了你将要使用的大部分服务：Lambda、`DynamoDB`和 S3。因此，你应该能够以极低甚至无需成本的方式运行大部分示例。但请记住，在完成测试后清理所有资源，以防止产生任何意外账单。

## 6.4 Lambda 中的 Hello World

首先，我们将从 AWS 官方 Lambda Rust 运行时中看到 Hello World 示例。^((142)) 你将部署此 Lambda 并通过 AWS 管理控制台和`AWS CLI`进行测试。首先，你需要安装`Cargo Lambda`^((143))，它将帮助你打包和测试你的 Lambda。如果你使用的是基于 Debian 的 Linux 发行版（如 Ubuntu），则需要先安装 Python 的`pip`包管理器：

```bash
sudo apt install python3-pip
```

# 在 AWS Lambda 上部署 Rust 应用程序

首先，安装必要的包管理工具。

```bash
sudo apt install python3-pip
```

然后，你可以使用 `sudo pip3 install cargo-lambda` 安装 Cargo Lambda。其他平台请参考 Cargo Lambda 文档中的安装说明。^((144))

现在，你可以通过运行 `cargo lambda new serverless-hello-world` 来创建一个构建为简单 Lambda 函数的 Rust 项目。

```bash
$ cargo lambda new serverless-hello-world

> 此函数是否为 HTTP 函数？否

> 此函数接收的 AWS 事件类型
```

运行该命令后，会询问你几个问题。你应该对第一个问题回答“否”，对于第二个问题直接按回车键，不做任何选择。

现在，将会生成一个带有基础 `src/main.rs` 的项目。你可以将其替换为清单 6-1 中的基础 Hello World 代码。

清单 6-1 Hello Serverless World

```rust
use lambda_runtime::{run, service_fn, Error, LambdaEvent};
use serde::{Deserialize, Serialize};

#[derive(Deserialize)]
struct Request {
    first_name: String,
}

#[derive(Serialize)]
struct Response {
    message: String,
}

async fn function_handler(
    event: LambdaEvent<Request>,
) -> Result<Response, Error> {
    let name = event.payload.first_name;
    let response = Response {
        message: format!(
            "Hello, {}",
            if name == "" {"Serverless World"} else {&name}
        ),
    };
    Ok(response)
}

#[tokio::main]
async fn main() -> Result<(), Error> {
    tracing_subscriber::fmt()
        .with_max_level(tracing::Level::INFO)
        .with_target(false)
        .without_time()
        .init();

    run(service_fn(function_handler)).await
}
```

在 `main` 函数中，你可以看到我们设置了一个 `tracing_subscriber` 用于日志记录。Lambda 生成的日志将会被收集到 AWS CloudWatch（AWS 的日志和监控服务）中。然后，我们使用 `run` 和 `service_fn` 函数来设置你的处理器，此处为 `function_handler`。这意味着当事件触发 Lambda 时，它将调用 `function_handler()` 函数并传递该事件。

处理事件并返回响应是 Lambda 处理程序函数的核心操作。一个 Lambda 可以处理来自不同来源的多种类型的事件，例如 API Gateway、SQS、S3 或 DynamoDB 流。每个事件都有其自己的结构，因此你需要相应地编写代码。在此示例中，我们将使用 `struct Request` 定义一个简单的事件格式，它包含一个名为 `first_name` 的字段。该结构体实现了 Rust serde crate 中的 `Deserialize` trait。类似地，我们将定义一个 `Response` 作为 Lambda 的输出格式，并为其实现 `Serialize`，以便它可以被转换为 JSON。

![一张 AWS 服务网页的截图，其中在 AWS Lambda 下选中了函数选项。右侧的函数页面中选中了创建函数按钮。页面中有一个搜索栏和下方一个表格，表头为：函数名称、描述、运行时、代码大小和修改日期。](img/484794_2_En_6_Fig1_HTML.jpg)

图 6-1 Lambda 控制台

`function_handler` 函数非常直接：如果 `first_name` 不是空字符串，则使用它生成响应；否则使用默认的 "Serverless World"。这会用作响应消息 "Hello, <text>!" 中的文本。

至此，你已经准备好部署你的 Lambda 函数，这里有几种不同的操作方法。为了在这个第一个示例中进行最少的额外设置，我们将创建一个 Lambda 函数的 zip 归档文件，然后直接上传到 AWS 控制台。运行以下命令来创建归档文件：

```bash
cargo lambda build --release --arm64 --output-format zip
```

此命令完成后，你可以在 `target/lambda/serverless-hello-world/bootstrap.zip` 找到归档文件。

要测试这个 Lambda，你需要执行以下步骤：

1. 从浏览器访问 AWS 管理控制台 [`https://aws.amazon.com/console/`](https://aws.amazon.com/console/)。使用你的凭证登录。
2. 在“查找服务”中，搜索“Lambda”并点击结果。
3. 在 Lambda 控制台（图 6-1）中，点击“创建函数”。
4. 在函数创建页面，选择“从头开始创作”。将“函数名称”设置为 "hello-world"。在“运行时”字段中选择“自定义运行时 – 在 Amazon Linux 2 上提供您自己的引导程序”。你还需要为平台选择 `arm64`。然后点击“创建函数”。
5. 当你被重定向到 `hello-world` 函数的页面后，向下滚动到“函数代码”部分，点击“操作”。你应该能够从一个下拉菜单中选择“上传”，这将允许你上传之前创建的 `rust.zip` 文件。

要测试此 Lambda，你可以点击 Lambda 页面上的“测试”按钮（图 6-2）。如果你是第一次测试，AWS 控制台会提示你创建一个测试事件（图 6-3）。你可以为它起一个名为“test”的事件名称，并添加如下所示的测试事件主体：

![配置测试事件对话框的屏幕截图，包含测试事件操作选项（其中已选择编辑已保存事件）、事件名称输入框。下方是一个事件 JSON 脚本窗口。](img/484794_2_En_6_Fig3_HTML.jpg)

图 6-3 创建测试事件

![AWS 服务网页的屏幕截图，显示 Lambda、函数、HelloWorld 下的函数概览信息。屏幕底部，测试按钮被圈出。](img/484794_2_En_6_Fig2_HTML.jpg)

图 6-2 测试按钮

```json
{
  "first_name": "Ferris"
}
```

```
然后点击“保存”。现在下拉菜单将显示一个名为“test”的测试事件。如果你再次点击“测试”，测试事件将会被发送到 Lambda，你应该会看到输出和日志，如图 6-4 所示。

![网页截图，显示测试输出的代码行。执行结果列出如下：测试事件名称、响应、函数日志和请求 ID。](img/484794_2_En_6_Fig4_HTML.jpg)
`图 6-4`
测试输出

## 6.5 完整架构

上一节中的 Lambda 是一个简单示例，尚无法处理 HTTP 请求。为了能够接收 HTTP 请求，你需要在它前面放置一个 API Gateway REST API。完整的架构如图 6-5 所示。

![](img/484794_2_En_6_Fig5_HTML.jpg)

带图标的流程图如下：云端互联网（可选）、`Route 53` 和 `CloudFront` 指向 `API Gateway` 和 `S3` 存储桶。`API Gateway` 后方的两个 Lambda 函数指向 `DynamoDB` 和 `S3` 存储桶。

`图 6-5`
`简单的 REST API 架构`

REST API 通过 `API Gateway` 提供服务。`API Gateway` 负责处理 HTTP 连接，并为每个请求触发一个 Lambda。如果你提供两个 API（例如 `GET /cats` 和 `POST /cat`），你可以为每个 API 分配一个 Lambda。你将使用的数据库是 AWS `DynamoDB`。`DynamoDB` 是一个高性能的 NoSQL 数据库，你可以通过 `AWS SDK for Rust` 直接从 Lambda 访问 `DynamoDB`。

此外，你还有一些前端文件：HTML、CSS 和 JavaScript。这些文件可以通过 `S3` 存储桶单独提供。`S3` 存储桶是一种对象存储，不仅可以存储文件，还支持像静态 Web 服务器一样通过 HTTP 提供文件。

`API Gateway` 和 `S3` 静态文件托管暴露的 URL 是由 AWS 自动生成的，因此你无法自定义。不过，你可以添加 `CloudFront CDN`，并通过托管 DNS 服务 `Route53` 设置自定义域名。这样你就可以完全控制 API 和静态文件使用的域名。但这超出了本书的范围，且与 Rust 无关，因此我们略过此步骤。如果你有兴趣配置，可以查阅官方 AWS 文档。我们将专注于架构其余部分的搭建。

## 6.6 使用 AWS Serverless Application Model (AWS SAM)

通过 Web 控制台配置所有这些资源并非易事。很难跟踪生产环境中实际部署的内容，如果不小心破坏了整个堆栈，重新创建也非常困难。基础设施即代码（简称 IaC）是解决这一问题的方法。你可以通过代码定义基础设施和配置，然后选择一款 IaC 工具，该工具将根据代码自动配置所有内容。如果对定义进行任何更改，只需快速部署即可反映变更。这样，你就能像管理代码一样对基础设施进行版本控制，修复或重建整个堆栈也仅需一次简单的部署。

在本章中，你将使用 AWS Serverless Application Model（简称 AWS SAM）来定义基础设施。AWS SAM 不仅管理基础设施（底层使用了 `AWS CloudFormation` 的扩展），还能帮助你管理应用程序的整个生命周期，从 Lambda 代码的测试、打包到日志记录。

你将基于 SAM 模板创建一个新的无服务器 Catdex 项目。要使用 AWS SAM 模板创建项目，首先需要安装 AWS SAM CLI。请根据文档中的说明，为你的操作系统安装最新版本的 AWS SAM CLI：[`https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html`](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)。

对于 Linux 系统，你需要使用文档中的链接下载 CLI 的 ZIP 文件。然后解压 ZIP 文件并执行安装脚本：

```
$ unzip aws-sam-cli-linux-x86_64.zip -d sam-installation
$ sudo ./sam-installation/install
```

安装完成后，运行以下命令验证：

```
$ sam --version
SAM CLI, version 1.76.0 # 你应该看到版本号
```

## 6.7 设置 AWS SAM CLI 凭证

SAM CLI 需要你设置 AWS 凭证，以便它能代表你管理 AWS 资源。你可以按照以下分步说明进行设置：

[`https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/prerequisites.html`](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/prerequisites.html)

简而言之，你需要执行以下操作：

1.  创建一个具有编程访问权限的新 IAM 用户，并为其附加 `AdministratorAccess` 策略^((145))。
2.  复制新创建用户的访问密钥和秘密访问密钥。
3.  安装 AWS CLI V2（如果尚未安装），用于配置凭证。
4.  使用 `aws configure` 设置访问密钥和秘密访问密钥。

## 6.8 创建 Catdex 无服务器项目

要创建一个项目，你可以像之前一样运行相同的 `cargo lambda` 命令，并指定一个新项目名称：`catdex-serverless`。这次你需要回答你正在创建一个 HTTP 函数，并且你将创建一个 Amazon API Gateway REST API。输出结果如代码清单 6-2 所示。

```
$ cargo lambda new catdex-serverless
> 此函数是 HTTP 函数吗？y
> 此函数将从哪个服务接收事件？Amazon Api Gateway REST Api
```
代码清单 6-2
`cargo lambda` 输出

现在你应该拥有一个包含示例 HTTP Lambda 函数处理程序的项目。`cargo lambda` 非常适合设置包含 Lambda 函数的基础项目，但它不会直接设置我们刚才描述的支持架构。我们搭建基础设施的第一步是创建一个 `template.yaml` 文件，即 AWS SAM 模板，我们将在此文件中定义无服务器架构的各个组成部分。AWS SAM 模板是 `CloudFormation` 的扩展，而 `CloudFormation` 是一种 AWS 服务，它通过将基础设施视为代码，让你能够对 AWS 和第三方资源进行建模、配置和管理。`template.yaml` 文件包含 `API Gateway` 和 AWS Lambda 等服务的基础设施即代码定义，应位于 `catdex-serverless` 项目中，如下所示：

```
.
+-- template.yaml
+-- Cargo.toml
+-- src
|   +-- main.rs
```

现在，你可以使用代码清单 6-3 中的代码填充 `template.yaml` 文件。^((146)) 此 AWS SAM 模板文件使用 AWS SAM 规范定义了基础设施。^((147)) AWS SAM 模板是 AWS `CloudFormation` 模板的扩展，包含一些额外的组件，这些组件在较低的 `CloudFormation` 组件之上提供了更高层次的抽象。

```yaml
### template.yaml

AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: >
  catdex-serverless
  catdex-serverless 的示例 SAM 模板

Globals:
  Function:
    Timeout: 3

Resources:
  CatTable:
    Type: AWS::Serverless::SimpleTable
    Properties:
      PrimaryKey:
        Name: cat
        Type: String

  PostCatFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: target/lambda/catdex-serverless/
      Handler: bootstrap
      Runtime: provided.al2
      Architectures: ["arm64"]
```

# 代码清单 6-3 模板中的 `template.yaml`

## 注意

CloudFormation 是一项基础设施即代码服务。它允许你以 JSON 或 YAML 格式的模板声明你需要的 AWS 资源（即你的基础设施）。CloudFormation 将代表你创建、更新或删除资源，以匹配声明的模板。这使你无需在 AWS 控制台中点击数百个按钮即可管理复杂的基础设施。你还可以在基础设施配置上应用编码最佳实践，例如版本控制和代码审查。

## 模板结构概述

`template.yaml` 由三个部分组成：`Globals`、`Resources` 和 `Outputs`。

`Globals` 部分定义了适用于所有资源的共享配置。在此模板中，所有 AWS Lambda 函数都被配置为默认超时时间为三秒。

`Resources` 部分定义了要创建的 AWS 服务及其配置。

`Outputs` 部分允许你在 SAM 部署完成时打印出自定义信息。当你想打印出随机分配的信息（如 REST API URL、资源 ID 或 Amazon 资源名称 (ARN)）时，这非常有用，这样你就可以在 AWS 控制台中找到它们。

## 资源详解

让我们仔细看看 `Resources` 部分中定义的资源：`CatTable` 和 `PostCatFunction`。

`CatTable` 是一个 `AWS::Serverless::SimpleTable`——一个 Amazon DynamoDB 表。你可以使用 Amazon Relational Database Service (RDS) 来运行 PostgreSQL 数据库，这样你就能重用上一章中的相同代码。然而，为了展示 AWS SDK 的工作原理，你将使用 DynamoDB——AWS 提供的 NoSQL 数据库。`SimpleTable` 类型是 SAM 提供的对 DynamoDB 的抽象，它隐藏了底层配置。它为表定义了一个名为 `cat` 的主键。这将是记录哪些猫咪已加载到系统的主数据库。在许多系统中，你通常会使用 UUID、时间戳或其他能确保数据库唯一性的主键。在我们的例子中，这有点过度设计，并且会偏离我们想要展示的基础知识，因此我们直接将键设置为猫咪的名字。

`PostCatFunction` 是一个 `AWS::Serverless::Function`，这也是 SAM 提供的对 AWS Lambda 函数的抽象。它有一个指向 Rust 二进制输出路径 `target/lambda/catdex-serverless` 的 `CodeUri`，这意味着它将运行模板中提供的 Rust 代码。运行时是 `arm64` 硬件上 Amazon Linux 2 (`provided.al2`) 的自定义运行时。Rust 运行时基于 AWS Lambda 的自定义运行时特性构建。你还会看到一个 `Events` 部分，它定义了应触发此 Lambda 函数的 API 端点。SAM 会创建一个隐式的 Amazon API Gateway 来接收 HTTP Post 调用并触发 Lambda 函数。

即将解释的 Rust 代码需要写入之前定义的 DynamoDB 表。但表名是在运行时生成的，在部署之前是未知的，因此为了避免硬编码表名，你可以将其作为环境变量传递给 Lambda 函数。然后你可以使用 Rust 代码从环境变量中读取表名。

对 DynamoDB 表等 AWS 资源的访问由 AWS Identity and Access Management (IAM) 控制。默认情况下，Lambda 函数没有访问 DynamoDB 表的权限。为了授予它写入 DynamoDB 表的权限，你可以将 `DynamoDBWritePolicy` 附加到 Lambda 函数。这是一个预定义的策略，包含对你指定 DynamoDB 表的写入权限，因此你无需自己编写底层的 IAM 策略文档。

## 部署与测试

一旦你将模板文件添加到项目中，你就可以使用 AWS SAM CLI 进行引导式部署（在构建项目之后）。执行以下步骤，请注意你可能希望将 AWS 区域设置为你所在地附近的区域。你还应对任何后续没有输入项的提示（除了将参数保存到配置文件的请求）按“Enter”键，以选择默认响应（见图 6-6）。

![配置 SAM 部署的 CLI 截图](img/484794_2_En_6_Fig6_HTML.jpg)
*图 6-6* – 配置 SAM 部署的 CLI 截图，副标题为“为 SAM 部署设置默认参数”。

完成这些步骤后，你会得到一个 `samconfig.toml` 文件，该文件允许你重新运行部署，而无需重新回答前面的所有问题。你的文件应类似于下面这样。这样，将来只需运行 `sam deploy`（无需 `--guided` 标志）即可，使部署更新变得更加容易。

```toml
version = 0.1

[default]

[default.deploy]

[default.deploy.parameters]

stack_name = "sam-app"

s3_bucket = ""

s3_prefix = "sam-app"

region = "us-east-2"

capabilities = "CAPABILITY_IAM"

image_repositories = []
```

运行该命令还会提供 `Post` Lambda 函数的 ARN（图 6-7）。

![已部署堆栈的 CloudFormation 输出](img/484794_2_En_6_Fig7_HTML.jpg)
*图 6-7* – 使用 AWS SAM CLI 部署后的输出。屏幕截图包含一个标题为“已部署堆栈的 CloudFormation 输出”的表格，输出中列出了三组键、描述和值。底部消息显示：成功在 `us-east-2` 区域创建或更新了 SAM 应用堆栈。

在继续之前，最好测试一下已部署的 Lambda 函数环境。在上一节中，我们使用 AWS 控制台测试了 Lambda 函数。这里我们将展示另一个使用 AWS CLI 的测试选项。请注意，Lambda 函数的 ARN 列在 `sam deploy` 的输出中，我们可以像下面这样，使用前面 Lambda 函数输出的 `Value` 名称，从 CLI 调用该 Lambda：

```bash
$ aws lambda invoke \
  --cli-binary-format raw-in-base64-out \
  --payload '{"httpMethod": "POST"}' \
  --function-name arn:aws:lambda:us-east-2:003164948199:function:sam-app-PostCatFunction-SpBjt2nLOlpa \
  output.json
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
```

CLI 使用一个空的 HTTP POST 请求调用 Lambda 函数。由于我们的 Hello World 代码未对该请求执行任何操作，因此调用应该成功并返回一个响应。响应保存在 `output.json` 文件中。如果一切设置正确，你应该会看到类似下面的响应（尽管它会被格式化在一行中，且没有空格）：

```json
{
    "statusCode":200,
    "headers":{
        "content-type":"text/html"
    },
    "multiValueHeaders":{
        "content-type":["text/html"]
    },
    "body":"Hello AWS Lambda HTTP request",
    "isBase64Encoded":false
}
```

至此，你已经有了基本的基础设施配置，并验证了部署能够工作，同时可以调用你的 Lambda 函数。现在，你可以深入了解 Lambda 函数的具体细节了。

## 6.9 构建上传 API

现在，你可以开始自定义 Lambda 函数，以允许将猫图片上传到 DynamoDB。首先，将`src/mains.rs`移动到`src/bin/lambda/post-cat.rs`，为多个 Lambda 函数做准备。`src`文件夹中应该有一个`lib.rs`，而不是`main.rs`。更新项目结构后，你将构建`POST /cat` API 来创建新的猫并上传新图片。

移动文件后，你的项目结构应如下所示：

```
.

+-- template.yaml

+-- Cargo.toml

+-- src

|-- |-- bin

|-- |-- |-- lambda

|-- |-- |-- + -- post-cat.rs

|-- +-- lib.rs
```

你还需要更新`Cargo.toml`，将二进制文件添加到项目中：

```
[[bin]]

name = "post-cat"

path = "src/bin/lambda/post-cat.rs"
```

在实际更改代码之前，你需要引入用于 DynamoDB 的 AWS SDK 以及`serde` crate。你可以运行以下命令：

```
cargo add aws_sdk_dynamodb serde
```

然后，确保使用的版本是 0.24.0。目前，AWS SDK for Rust 处于开发者测试阶段，在完全发布之前可能还会有重大更改。因此，你需要确保使用的版本与这里的示例相同。你还需要使用`cargo add aws-config`引入`aws-config` crate，并确保在`Cargo.toml`文件中版本为 0.54.1。你还需要更改`template.yaml`中的一行，将`PostCatFunction`的`CodeUri`从`arget/lambda/catdex-serverless`更改为`target/lambda/post-cat`。将来，你可以按照相同的结构，将共享代码保留在`src/lib.rs`模块中，从而向项目中添加更多的 Lambda 函数。

安装好新的依赖项后，你可以进入`post-cat.rs`：

```
use aws_sdk_dynamodb as dynamodb;

use aws_sdk_dynamodb::model::AttributeValue;

use lambda_http::{http::StatusCode, run, service_fn,

Body, Error, Request, RequestExt, Response};

use serde::Deserialize;

#[derive(Deserialize)]

struct RequestBody {

name: String,

}

async fn function_handler(

request: Request,

client: &dynamodb::Client,

table_name: &str,

) -> Result, Error> {

let body: RequestBody = match request.payload() {

Ok(Some(body)) => body,

_ => {

return Ok(Response::builder()

.status(StatusCode::BAD_REQUEST)

.body("Invalid payload".into())

.expect("Failed to render response"))

}

};

let dynamo_request = client

.put_item()

.table_name(table_name)

.item("cat", AttributeValue::S(body.name.clone()));

dynamo_request.send().await?;

let resp = Response::builder()

.status(StatusCode::OK)

.header("content-type", "text/html")

.body(format!("Added cat {}", body.name).into())

.map_err(Box::new)?;

Ok(resp)

}

#[tokio::main]

async fn main() -> Result {

tracing_subscriber::fmt()

.with_max_level(tracing::Level::INFO)

.with_target(false)

.without_time()

.init();

let config = aws_config::load_from_env().await;

let client = dynamodb::Client::new(&config);

let table_name = std::env::var("TABLE_NAME")?.to_string();

run(service_fn(|request| {

function_handler(request, &client, &table_name)

}))

.await

}
```

新的函数处理器及其配套的`main`函数目前完成以下几件事：

1. 提取请求体（即负载），以获取猫的名字。

2. 创建一个`PutItemRequest`，在向请求对象提供猫的名字并调用`send`后，该请求将在数据库中创建新猫。

3. 调用`client.put_item()`来创建 DynamoDB 项目。

### 使用 S3 预签名 URL 处理大负载

在上一章的示例中，您通过 API 上传了猫的图片。然而，API Gateway 的有效负载大小限制为 10 MB，因此图片必须小于此限制。为了突破这一限制，我们将使用 S3 预签名 URL，稍后会详细讨论。目前，这个示例不包含文件上传部分。请注意，`function_handler()` 函数现在接收一个类型为 `Request` 的 `event`（第一个参数）；这由 `lambda_http` crate 提供。您可以调用 `request.payload()` 来获取请求体。您期望请求体具有以下格式：

```
{

"name": "Persian"

}
```

因此，您定义了一个派生自 `serde::Deserialize` trait 的 `RequestBody` 结构体，以告诉 Rust 如何反序列化它。当您调用 `request.payload()` 时，如果返回值为 `Some(RequestBody)`，您可以将其赋值给变量 `body`。

接下来，您使用传入的 DynamoDB 客户端并准备 `PutItemInput`。`PutItemInput` 需要表名和一个作为键值对的新项目，键是 `String`，值是 `AttributeValue`。因此，您使用 `body` 中指定的名称作为新猫的名称。对于每个可能失败的地方（例如，解析负载、调用 `put_item()`），您使用 `match` 处理错误并返回适当的 HTTP 响应，或者简单地使用 `?` 或 `unwrap` 向上传播错误。

请注意我们还在 `main` 函数中添加了一些内容。我们从 `TABLE_NAME` 环境变量中获取 DynamoDB 表的名称。这个环境变量实际上是由 AWS SAM 模板在 Lambda 执行环境中设置的。我们可以指定不同的环境变量，为架构中的每个 lambda 函数提供关于其他组件的信息，而无需硬编码这些组件的名称。这使得 lambda 函数非常易于使用，权限可以轻松地与代码分离。

另请注意，我们实际上也从环境中获取了 AWS 凭证，并在处理函数外部创建了 DynamoDB 客户端。这允许客户端避免在处理函数的每次运行时重新连接；如果 lambda 处于“热”状态且最近运行过，它将仍然加载了代码，并准备好为另一个请求提供服务。当 lambda 一段时间未运行时，它们需要“冷”启动，这意味着需要检索和加载初始代码。在不深入探讨底层性能细节的情况下，在处理函数外部维护连接或初始化缓慢的结构，并将函数和参数作为闭包传递，是非常有用的。

更新完代码后，您可以使用以下命令构建和更新 lambda：

```
$ cargo lambda build --release --arm64

$ sam deploy
```

此时，有两种方法可以测试您部署的 lambda。首先，您可以直接使用 AWS CLI 通过适当格式化的负载来调用 lambda（记得将函数名更新为 `sam deploy` 返回的 ARN）：

```
$ aws lambda invoke \

--cli-binary-format raw-in-base64-out \

--payload '{"httpMethod": "POST",
```

"body":"{\"name\":\"catsay\"}",
"headers": {"content-type": "application/json"}}' \

--function-name arn:aws:lambda:us-east-2:003164948199:function: sam-app-PostCatFunction-SpBjt2nLOlpa \

output.json

```

这会用 HTTP 负载直接调用 `lambda`。然而，用户不会以这种方式调用 `lambda`；他们会对 Web 上的 HTTP 端点发起 POST 请求。`sam deploy` 输出的 `PostApi` CloudFormation 结果包含一个 API Gateway 端点 URL，该 URL 可在 Web 上访问。

请注意，在您创建的 `template.yaml` 文件中，您为 POST 函数指定的路径是 `/cat`；这意味着您的 POST API 可以通过在 API Gateway URL 末尾添加 `/cat` 来访问。有了这些信息，您可以从命令行运行 `curl` 来测试您的 HTTP POST API（记得在此处使用您自己的 URL）：

```bash
$ curl \
--header "Content-type: application/json" \
--request POST \
--data '{"name": "meow"}' \
https://3m5ezvf2ui.execute-api.us-east-2.amazonaws.com/Prod/cat
```

如果您一切设置正确，您应该在终端中看到 `Added cat meow`。

## 6.10 构建 `/cats` API

您已经部署了一个位于 API Gateway 后面的简单 `lambda` 函数，它接收 POST 请求并将猫的名称添加到 DynamoDB 表中。虽然您可以向数据库中添加猫，但无法读取当前的猫列表。本节将引导您构建一个 GET API 来实现这一功能，通过向您的项目添加第二个 `lambda`。

首先，您需要创建一个新文件 `src/bin/lambda/get-cats.rs`。这将用于添加新 `lambda` 的代码。然后，您需要更新 `Cargo.toml` 文件以包含这个新的二进制文件：

```toml
[[bin]]
name = "get-cats"
path = "src/bin/lambda/get-cats.rs"
```

接下来，您需要更新 `template.yaml` 以将新的 `lambda` 函数添加到您的架构中（列表 6-4）。

```yaml
#### ...
Resources:
#### ...
  GetCatsFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: target/lambda/get-cats/
      Handler: bootstrap
      Runtime: provided.al2
      Architectures: [ "arm64" ]
      Events:
        GetCats:
          Type: Api
          Properties:
            Path: /cats
            Method: get
      Environment:
        Variables:
          TABLE_NAME: !Ref CatTable
      Policies:
        - DynamoDBReadPolicy:
            TableName: !Ref CatTable
Outputs:
#### ...
  GetCatsFunction:
    Description: "Get Cats Lambda Function ARN"
    Value: !GetAtt GetCatsFunction.Arn
#### ...
```

列表 6-4 获取猫 API 的模板更新

与之前的 `lambda` 函数相比，这里我们需要添加 DynamoDB 读取权限。我们将路径更改为 `/cats`，方法更改为 `get`，除此之外，这个新的 `lambda` 函数与之前的类似。完成 `Cargo.toml` 和 `template.yaml` 的更改后，您最终可以编写 `src/bin/lambda/get-cats.rs` 的代码（列表 6-5）。您应该运行 `cargo add serde_json` 来添加新需要的依赖项，并在复制代码时重复使用 `main` 函数，然后只关注更新后的 `function_handler` 函数。

```rust
use aws_sdk_dynamodb as dynamodb;
use lambda_http::{http::StatusCode, run, service_fn, Body,
                  Error, Request, Response};
use serde::Serialize;

#[derive(Serialize)]
struct ResponseBody {
    cats: Vec<String>,
}

async fn function_handler(
    _request: Request,
    client: &dynamodb::Client,
    table_name: &str,
) -> Result<Response<Body>, Error> {
    let scan_output = client
        .scan()
        .table_name(table_name)
        .send()
        .await;

    let scan_output = scan_output?;

    let response_body = ResponseBody {
        cats: scan_output
            .items()
            .unwrap_or_default()
            .into_iter()
            .map(|val| val.get("cat").unwrap().as_s().unwrap())
            .collect(),
    };

    let resp = Response::builder()
        .status(StatusCode::OK)
        .header("content-type", "text/html")
        .body(serde_json::to_string(&response_body)
            .unwrap()
            .into()
        )
        .map_err(Box::new)?;

    Ok(resp)
}

// .. async fn main ...
```

列表 6-5 获取猫 Lambda 函数

处理器的设置与 POST 处理器类似。在这个例子中，使用了一个自定义的 `ResponseBody` 来保存猫的列表。实际上并未使用处理器接收到的请求，而是直接使用 DynamoDB 客户端发起 `scan`，以从表中检索完整的猫列表。

> **注意**：DynamoDB 支持两种主要的查询数据方式：查询（`query`）和扫描（`scan`）。当您进行查询时，需要指定分区键，这样 DynamoDB 可以直接找到项目。而扫描则需要扫描整个表。您可以指定过滤条件来进一步细化结果。扫描比查询慢得多，但在您事先不知道分区键的情况下非常有用。如果您已经知道要查找的分区键，请始终使用查询而非扫描。

扫描完成后，会对返回的 `items` 迭代器进行转换，从而构建出一个 `ResponseBody`。这个响应随后会返回给调用该 Lambda 的客户端。我们在此处使用 `unwrap`，是因为我们知道 `cat` 是主键且永远不为空；但对于更通用的系统，您应始终妥善检查并处理所有错误。完成后，我们就能像下面这样返回一个简单的猫咪列表：

```json
[
  {
    "cats": ["Persian", "Ragdoll"]
  }
]
```

`ResponseBody` 结构体上的 `Serialize` 方法允许其通过 `serde_json` 被转换为字符串。

要测试新的 API，您可以像之前一样运行相同的构建和部署命令，然后使用 `curl` 发起 HTTP GET 请求：

```bash
$ cargo lambda build --release --arm64
$ sam deploy
$ curl --header "Content-type: application/json" \
  --request GET \
  https://3m5ezvf2ui.execute-api.us-east-2.amazonaws.com/Prod/cats
```

```

现在，您可以继续使用上一节的 `curl` 示例向数据库添加更多猫咪，这些猫咪将通过 `get-cats` 响应来检索。

## 6.11 使用 S3 预签名 URL 上传图片

到目前为止，我们仅向数据库中添加了猫咪的名称。我们也可以尝试直接将图片编码到 POST 请求中进行上传，但 API Gateway 有 10 MB 的请求大小限制，因此无法上传大于该限制的图片文件。这对于许多图片来说可行，但如果图片稍大而被拒绝，就会很麻烦。为了克服这一限制，您可以使用 S3 预签名 PUT URL。

您可以使用 AWS API 将文件上传到 S3，但由于 S3 存储桶默认是私有的，您需要提供有效的凭证，以便 AWS 验证您的身份并检查您是否具有对该存储桶的适当访问权限。然而，您将为项目添加一个漂亮的前端来上传猫咪，而前端页面中没有安全存储 AWS 凭证的方式。预签名 URL 解决了这个问题。预签名 URL 允许任何人在有限时间内将文件上传到预定义的 S3 位置，而无需提供 AWS 凭证。在创建预签名 URL 时，您需要提供 AWS 凭证，因此 URL 的使用者将获得与签名所用凭证相同的权限。预签名 URL 的生成在后端（即 Lambda 函数中）进行，因此凭证永远不会暴露给前端。

在这个用例中，您可以先让前端调用 `POST /cat` 端点在 DynamoDB 中创建猫咪记录。然后，`POST /cat` API 需要生成一个预签名 URL 并将其返回给前端。前端使用这个预签名 URL 直接将猫咪图片上传到 S3。图 6-8 展示了这一流程的时序图。

由于这是一个演示，图片将直接通过 S3 内置服务器提供服务。但在生产环境中，您可能希望将文件上传到一个单独的存储桶，并在将图片放入提供静态文件的存储桶之前对其进行清理。此外，虽然您将在项目结束时使其与前端一起工作，但您也可以像前几节一样，通过使用返回的预签名 URL 配合 `curl` 手动测试所有功能。在将各个组件连接在一起之前，单独测试它们总是好的做法，这里我们将在前端集成之前测试 S3 的功能。

![图 6-8 使用预签名 URL 添加新猫咪的时序图](img/484794_2_En_6_Fig8_HTML.jpg)

时序图如下所示：`POST /cat` 将猫咪写入数据库并向 S3 请求预签名 URL；S3 将预签名 URL 返回给 `POST /cat`，再由其返回给前端；前端使用该 URL 将文件上传到 S3。

**图 6-8** 使用预签名 URL 添加新猫咪的时序图

这种方法相比通过 API Gateway 和 Lambda 上传有几个优点。首先，S3 允许上传最大 5 GB 的文件。^((149)) 其次，您可以避免带宽经过 API Gateway，同时还节省了 Lambda 中的处理时间和内存使用，从而可能降低一些成本（因为相比之下，直接上传到 S3 可能非常便宜）。

为了能够生成预签名 URL，您需要先将存储桶添加到 `template.yaml` 中，并为 POST Lambda 函数添加相关权限：

```yaml
Resources:
  CatTable:
    # ...
  ImageBucket:
    Type: AWS::S3::Bucket
    Properties:
      AccessControl: Private
  PostCatFunction:
    Type: AWS::Serverless::Function
    Properties:
      # ...
      Environment:
        Variables:
          TABLE_NAME: !Ref CatTable
          BUCKET_NAME: !Ref ImageBucket
      Policies:
        - DynamoDBWritePolicy:
            TableName: !Ref CatTable
        - S3WritePolicy:
            BucketName: !Ref ImageBucket
```

由于预签名 URL 将获得与创建它的 AWS 角色相同的权限（这又由生成它的 lambda 函数的可用策略决定），因此你需要为 `PostCatFunction` 的 lambda 函数策略添加 `S3WritePolicy` 权限。你还需要添加一个存储桶来存储图像，并向 lambda 函数添加一个环境变量来传递存储桶名称。

在处理代码之前的最后一步，你需要使用以下命令添加 AWS S3 crate：

```
cargo add aws_sdk_s3
```

添加了这些权限、环境变量和依赖项后，让我们向 `src/bin/lambda/post-cat.rs` 添加一些代码，以便你可以生成预签名 URL（清单 6-6）。

```rust
use aws_sdk_dynamodb as dynamodb;
use aws_sdk_dynamodb::model::AttributeValue;
use aws_sdk_s3 as s3;
use aws_sdk_s3::presigning::config::PresigningConfig;
use lambda_http::{http::StatusCode, run, service_fn, Body, Error
↪ ,
Request, RequestExt, Response};
use serde::{Deserialize, Serialize};
use std::time::Duration;

#[derive(Deserialize)]
struct RequestBody {
    name: String,
}

#[derive(Serialize)]
struct ResponseBody {
    upload_url: String,
}

async fn function_handler(
    request: Request,
    dynamo_client: &dynamodb::Client,
    s3_client: &s3::Client,
    table_name: &str,
    bucket_name: &str,
) -> Result<Response<Body>, Error> {
    let body: RequestBody = match request.payload() {
        Ok(Some(body)) => body,
        _ => {
            return Ok(Response::builder()
                .status(StatusCode::BAD_REQUEST)
                .body("Invalid payload".into())
                .expect("Failed to render response"))
        }
    };

    let presigned_request = s3_client
        .put_object()
        .bucket(bucket_name)
        .key(&body.name)
        .presigned(
            PresigningConfig::expires_in(Duration::from_secs(60))?
        )
        .await?;

    let response_body = ResponseBody {
        upload_url: presigned_request.uri().to_string(),
    };

    let dynamo_request = dynamo_client
        .put_item()
        .table_name(table_name)
        .item("cat", AttributeValue::S(body.name.clone()));

    dynamo_request.send().await?;

    let resp = Response::builder()
        .status(StatusCode::OK)
        .header("content-type", "text/html")
        .body(serde_json::to_string(&response_body)?.into())
        .map_err(Box::new)?;
    Ok(resp)
}

#[tokio::main]
async fn main() -> Result<(), Error> {
    tracing_subscriber::fmt()
        .with_max_level(tracing::Level::INFO)
        .with_target(false)
        .without_time()
        .init();

    let config = aws_config::load_from_env().await;
    let dynamo_client = dynamodb::Client::new(&config);
    let s3_client = s3::Client::new(&config);
    let table_name = std::env::var("TABLE_NAME")?.to_string();
```

let `bucket_name` = `std::env::var`("BUCKET_NAME")?.to_string();

`run`(`service_fn`(|request| {
    `function_handler`(
        request,
        &`dynamo_client`,
        &`s3_client`,
        &`table_name`,
        &`bucket_name`,
    )
}))
.await
}

### 清单 6-6 预签名 URL 生成

首先需要做的是添加 S3 客户端，类似于设置 Dynamo 客户端的方式。我们将之前的 `client` 变量重命名为 `dynamo_client`，以使代码更清晰，然后将两个客户端以及 DynamoDB 表名和 S3 存储桶名称传递给函数处理器闭包。

处理器函数仍然接收 POST 请求，但在将其放入 DynamoDB 表之前，它会生成一个 S3 预签名 URL 请求。此 URL 有效期为从创建起 60 秒内，用于将文件上传到特定的存储桶和键，之后它将失效。然后执行 DynamoDB 写入操作，并在最终响应中返回上传 URL。

你可以使用通常的命令组合部署到 AWS：

```
cargo lambda build --release --arm64
sam deploy
```

如果你使用 `curl` 调用 API，则应在响应正文中收到预签名 URL：

```
$ curl \
  --header "Content-type: application/json" \
  --request POST \
  --data '{"name": "Persian"}' \
  https://3m5ezvf2ui.execute-api.us-east-2.amazonaws.com/Prod/cat
{
  "upload_url":"..."
}
```

你可以使用此 URL 上传文件，如下所示：

```
$ curl -X PUT -H "Content-Type: image/jpeg" -T persian.jpg \
  "https://sam-app-imagebucket-4wa7ymmzide3.s3.us-east-2.amazonaws.com/
  Persian?x-id=PutObject&X-Amz-Algorithm=AWS4-HMAC-SHA256&
  X-Amz-credentials=...&X-Amz-Date=20200819T095109Z&X-Amz-Expires=3600&
  X-Amz-Security-Token=...&X-Amz-Signature=...&X-Amz-SignedHeaders=host"
```

这会将本地机器上名为 `persian.jpg` 的文件上传。像 `X-Amz-credentials` 和 `X-Amz-Security-Token` 这样的字段被省略了，因为它们在你每次生成新 URL 时都会更改。

注意：有许多不同的方式可以与 AWS 服务交互并进行测试。我们从使用 AWS 控制台开始，然后切换到 AWS CLI，最后通过使用 `curl` 的面向公共的 API 运行测试。我们很快就会看到如何使用前端来测试代码。如果你遇到问题，应该记住所有这些工具并用来测试你的系统。AWS 拥有出色的文档和强大的 API，可用于在云中构建和调试系统。我们建议你花一些时间来探索这些内容，即使没有遇到困难时也是如此，因为它们对于如何大规模构建 Web 系统可以提供相当深刻的见解。

## 6.12 添加前端界面

你已经编写了一对 Lambda 函数，一个用于发布猫咪信息，另一个用于获取完整的猫咪列表。现在，API 已经准备就绪，你可以在 AWS 上提供 HTML、JavaScript 和 CSS 服务了。你需要将文件上传到 S3 存储桶，并启用该存储桶的“静态网站托管”。虽然可以手动操作，但这涉及使用 AWS 控制台在不同位置更改大量设置。如果能有一个脚本统一配置所有内容，不仅更容易迭代，还能完整记录为前端所做的所有设置变更。为了实现自动化，你将在本地编写几个使用 AWS SDK for Rust 的辅助程序，自动将所有必要文件部署到新区块。

最开始，你需要一个地方来保存前端代码，因此应在主项目目录下执行以下命令来创建一个文件夹：
```mkdir -p client/dist```

这是项目中存储客户端代码相对常见的位置和格式。然后，在其中创建以下文件：

* `index.html`：猫咪概览页面（列表 6-7）。

* `css/index.css`：`index.html` 的 CSS 样式表（列表 6-8）。

* `add.html`：添加新猫咪的表单（列表 6-9）。

请注意，在添加的列表（列表 6-7 和列表 6-8）中，你需要更新 URL，使其指向你项目对应的正确 URL。

### 列表 6-9 猫咪添加页面 HTML
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Catdex</title>
    <script>
      async function submitForm(e) {
        e.preventDefault()
        const cat_name = document.getElementById('name').value
        const cat_post_response = await fetch('', {
          method: 'POST',
          mode: 'cors',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({ name: cat_name })
        })
        const image_upload_url = (await cat_post_response.json()).upload_url
        const image = document.getElementById("image").files[0]
        const image_upload_response = await fetch(image_upload_url,
          {
            method: 'PUT',
            body: image,
          })
        if (image_upload_response.status === 200) {
          alert("成功")
        } else {
          alert("失败")
        }
        return false
      }
    </script>
  </head>
  <body>
    <h1>添加新猫咪</h1>
    <form onsubmit="submitForm(event)">
      名称：<input type="text" id="name"><br/>
      图片：<input type="file" id="image"><br/>
      <input type="submit" value="提交">
    </form>
  </body>
</html>
```

### 列表 6-8 CSS 文件
```css
.cats {
  display: flex;
}
.cat {
  border: 1px solid grey;
  min-width: 200px;
  min-height: 350px;
  margin: 5px;
  padding: 5px;
  text-align: center;
}
.cat > img {
  width: 190px;
}
```

### 列表 6-7 索引文件
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Catdex</title>
    <link rel="stylesheet" href="css/index.css">
  </head>
  <body>
    <h1>Catdex</h1>
    <h2><a href="add.html">添加新猫咪</a></h2>
    <div id="cats">
      暂无猫咪
    </div>
    <script>
      document.addEventListener("DOMContentLoaded", () => {
        fetch('')
          .then((response) => response.json())
          .then((cats) => {
            document.getElementById("cats").innerText = ""
            for (cat of cats.cats) {
              const catElement = document.createElement("article")
              catElement.classList.add("cat")
              const catTitle = document.createElement("h3")
              const catLink = document.createElement("a")
              catLink.innerText = cat
              const catImage = document.createElement("img")
              catImage.src = `images/${cat}`
              catTitle.appendChild(catLink)
              catElement.appendChild(catTitle)
              catElement.appendChild(catImage)
              document.getElementById("cats").appendChild(catElement)
            }
          })
      })
    </script>
  </body>
</html>
```

`index.html` 和 `index.css` 与前面章节中的类似。`add.html` 的逻辑略有不同。它不仅调用 `POST /cat` API，还会发起一次 `PUT` 调用来更新图片。请确保根据运行 `sam deploy` 的输出结果，在 `.html` 文件中更新了 URL 端点。

你有几种部署网站的选择。可以按照在线说明手动上传文件并通过 AWS 控制台设置权限，但这可能很慢、容易出错，并且如果需要反复操作，迭代会令人沮丧。你也可以使用其他网站部署管理器，但对于一个相当简单的任务来说，这又会增加一个大型依赖项。相反，你可以使用 AWS SDK for Rust 编写一个可执行程序来部署网站。这是一个练习 SDK 的好机会，也能让你在需要时快速迭代和重新部署网站。

## 创建和配置 S3 存储桶以托管前端网站

第一步是创建一个简单的程序，用于上传文件并为 S3 存储桶设置适当的策略。将以下内容添加到你的 `Cargo.toml` 文件中：

```toml
[[bin]]
name = "create-bucket"
path = "src/bin/create-bucket.rs"
```

此程序将创建一个新的存储桶。该存储桶必须有一个唯一的名称，因为它将在互联网上公开访问；文件中使用了“catdex-frontend”，但你可以根据需要设置任何名称。你还应该根据自己的位置正确设置区域。

### 上传文件并设置权限

创建存储桶后，你需要上传网站文件并设置正确的权限。为此，我们添加了另一个文件，详情见列表 6-10，该文件可放置在 `src/bin/put-website.rs` 中。

```rust
use aws_sdk_s3 as s3;
use aws_sdk_s3::model::{IndexDocument, WebsiteConfiguration};
use aws_sdk_s3::types::ByteStream;
use std::path::Path;

#[tokio::main]
async fn main() {
    let config = aws_config::load_from_env().await;
    let s3_client = s3::Client::new(&config);

    let body = ByteStream::from_path(Path::new("../../client/dist/index.html"))
        .await
        .unwrap();
    s3_client
        .put_object()
        .body(body)
        .bucket("catdex-frontend")
        .key("index.html")
        .content_type("text/html")
        .send()
        .await
        .unwrap();

    let body = ByteStream::from_path(Path::new("../../client/dist/add.html"))
        .await
        .unwrap();
    s3_client
        .put_object()
        .body(body)
        .bucket("catdex-frontend")
        .key("add.html")
        .content_type("text/html")
        .send()
        .await
        .unwrap();

    let body = ByteStream::from_path(Path::new("../../client/dist/css/index.css"))
        .await
        .unwrap();
    s3_client
        .put_object()
        .body(body)
        .bucket("catdex-frontend")
        .key("css/index.css")
        .content_type("text/css")
        .send()
        .await
        .unwrap();

    let cfg = WebsiteConfiguration::builder()
        .index_document(IndexDocument::builder().suffix("index.html").build())
        .build();
    s3_client
        .put_bucket_website()
        .bucket("catdex-frontend")
        .website_configuration(cfg)
        .send()
        .await
        .unwrap();

    s3_client
        .put_bucket_policy()
        .bucket("catdex-frontend")
        .policy(include_str!("../../bucket_policy.json"))
        .send()
        .await
        .unwrap();
}
```
列表 6-10 前端设置代码

该文件使用你的本地 AWS 凭证（在运行 `aws configure` 时设置）对 AWS SAM CLI 模板中指定的 `ImageBucket` 执行各种操作，我们也将在此存储桶托管网站。代码以三次 `put` 操作开始，分别为网站的三个内容文件各执行一次。上传所有文件后，你可以设置存储桶网站配置并设置策略，使存储桶可公开访问。要设置此策略，你需要在项目根目录下再创建一个文件 `bucket_policy.json`。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::catdex-frontend/*"
      ]
    }
  ]
}
```
列表 6-11 存储桶策略配置

### 解决同源策略问题与启用 CORS

然而，如果你现在打开网站，会发现 API 调用失败了。这是由于同源策略（same-origin policy）的限制。在该策略下，网页无法访问不同源的 API，这里的“源”由 URI 方案、主机名和端口共同组成。由于网页的访问地址是 `http://catdex-frontend.s3-website.us-east-2.amazonaws.com/index.html`，而 API 的地址是 `https://abc0123def.execute-api.eu-central-1.amazonaws.com/`，因此同源策略会阻止 API 调用。同源策略是一项安全功能，能够抵御多种类型的攻击。

由于你同时控制着前端和后端 API，你可以使用跨源资源共享（CORS）来突破这一限制。在后端 API 上启用 CORS 后，它可以为来自不同源的前端提供访问授权。

要启用 CORS，首先需要更新 `template.yaml` 中的全局设置：

```yaml
Globals:
  Function:
    Timeout: 3
  Api:
    Cors:
      AllowMethods: "'GET,POST'"
      AllowHeaders: "'content-type'"
      AllowOrigin: "'*'"
```

其次，两个 API 都需要在响应中包含 `Access-Control-Allow-Origin` 标头。该标头指定了允许访问的源。为简单起见，你配置了 `Access-Control-Allow-Origin: *`，这允许所有源访问。当然，这并不十分安全。如果你运行的是生产环境工作负载，请始终明确指定确切的主机。

要为 API 添加此标头，你可以像清单 6-12 所示，修改 `src/bin/lambda/get-cats.rs` 和 `src/bin/lambda/post-cat.rs`，在响应中添加额外的标头。

```rust
// ...
let resp = Response::builder()
    .status(StatusCode::OK)
    .header("content-type", "text/html")
    .header("Access-Control-Allow-Origin", "*")
    .header("Access-Control-Allow-Headers", "Content-Type")
    .header("Access-Control-Allow-Methods", "GET")
    .body(serde_json::to_string(&response_body).unwrap().into())
    .map_err(Box::new)?;
Ok(resp)
// ...
```
清单 6-12 对响应标头的 CORS 更新

最后，`sam deploy` 设置的默认 CORS 配置存在一个小问题。它允许来自 `https://*.amazonaws.com` 的 PUT 请求，但前端是通过 HTTP（而非 HTTPS）提供的。因此，你需要使用 AWS SDK 重新配置 CORS 设置。你可以将这些设置添加到 `src/bin/put-website.rs` 中（清单 6-13）。

# 6.13 关于安全性的说明

在结束本节之前，有必要快速讨论一下**安全性最佳实践**。就像初次学习大多数科目时一样，为了聚焦主题并学习一些酷炫的新技术，我们略过了几个要点。我们不想陷入在云环境中正确设置安全性最佳实践的细节中，而且有几次我们明确表示会忽略最佳实践以便让功能运行起来。这对学习来说没问题，但如果你打算在云领域学习或工作，你应该认真对待安全性，并花时间为你设置的任何基础设施学习最佳实践。其他书籍和网上有大量可用资源。忽视安全性可能导致被黑客攻击、丢失关键数据，或最终产生一笔巨额意外账单。我们不是要吓唬你，让你不敢在云端开发，但我们想明确一点：当你处理在线系统时，应该有意识地做出所有安全选择。

## 6.14 下一步

把这些讲清楚后，让我们回顾一下我们已涵盖的内容，以及你可以在无服务器之旅中采取的下一步行动。

总的来说，我们展示了如何结合几个 `Lambda` 函数、一个 `DynamoDB` 数据库表和一个 `S3` 存储桶，来创建一个在公共互联网上提供服务的功能完善的网站。你可以为前端添加更多功能，甚至可以提供我们在第 4 章看到的单页应用。你可以在后端添加额外的 `Lambda` 函数，例如用于删除可能被误添加的猫咪。你也可以在 DevOps 方面投入时间，将我们创建的多步骤部署流程和脚本合并成一个统一的部署脚本，然后就可以在 CI/CD 环境中运行它。你甚至可以研究一个完全不同的框架来替换你编写的一些 DevOps 代码，这样你就可以将主要精力集中在 Web 服务的功能上。

适用于 `Rust` 的 `AWS SDK` 目前处于开发人员预览阶段，这意味着它在未来可能会发生变化。希望你已看到它在 `Lambda` 函数和本地运行以将基础设施作为代码进行配置方面的强大能力。这些应用程序仅触及了该 SDK 及其支持的 200 多种 `AWS` 服务的皮毛。你可以尝试扩展此服务，使用前面提到的 `AWS CloudFront`，或者甚至尝试使用第 6 章的 `EC2` 和 `RDB` 来创建更传统的服务器和 SQL 数据库 Web 模型。那里有大量精彩的资料可供阅读，而 `Rust` 才刚刚开始进入这些领域，这使得它们成为一起学习的绝佳组合。而且，由于许多用户使用 `Rust` 在云中获得了更好的性能和更低的成本，它的使用量在未来很可能会继续增长。

## 6.15 结论

在本章中，你创建了一个无服务器的 `catdex` 应用程序。你从一个简单的 Hello World `Lambda` 开始，你创建了它，手动上传，并使用 `cargo lambda` 和 `AWS` 控制台运行它。然后，你设置了 `AWS SAM CLI`，以便使用基础设施即代码轻松创建多个 `AWS` 服务。你使用 `AWS SAM CLI` 创建了一个简单的 `Lambda`，然后将项目扩展到多个 `Lambda`，这些 `Lambda` 向 `AWS DynamoDB` 写入和读取数据。接着，你向项目添加了一个 `S3` 存储桶，用于生成预签名 URL 和存储图像。最后一步，你创建了一个静态网页，该网页由 `AWS S3` 提供服务，并通过 `AWS Lambda` 与 `DynamoDB` 进行交互。现在，你已经花了三章的时间使用基于 `Rust` 的 Web 技术，是时候做出改变了。在下一章中，你将使用 `Rust` 创建一个简单的桌面游戏。

脚注 1   2   3   4   5   6   7   8   9   10   11   12