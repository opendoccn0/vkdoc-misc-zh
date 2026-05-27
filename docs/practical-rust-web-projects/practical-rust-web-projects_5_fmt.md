# 3. REST API

上一章我们学习了如何构建服务端渲染的网站。然而，服务端渲染存在一些缺点。首先，当你在页面间导航或提交表单时，浏览器必须向服务器请求新页面。从用户角度来看，这意味着在新页面出现前，浏览器会有短暂的白屏。随着`React`、`Angular`或`Vue`等前端框架的兴起，这个问题可以通过在前端用 JavaScript 渲染页面来解决。前端应用向服务器发送请求以获取信息或提交表单。由于 JavaScript HTTP 客户端（例如内置的`fetch`）的异步特性，用户在请求数据时仍可与页面交互。现在服务端只需暴露一个 HTTP RESTful API。

这种架构对开发团队的好处是，后端和前端团队可以独立工作。他们只需协商好 API 契约，就不会互相干扰。前端也不再需要由应用服务器提供服务。相反，它可以部署在单独的服务器或像`AWS S3`这样的托管服务上，并通过 CDN 提供以最大化性能。

但服务端渲染仍有其优势。例如，它在 SEO（搜索引擎优化）方面表现更好。虽然如今许多搜索引擎的爬虫能在一定程度上理解 JavaScript 渲染的页面，但服务端渲染的页面仍然效果更好。另一个好处是，首屏加载后立即可交互。对于客户端渲染的页面，用户会先收到一个空页面，然后需要等待 API 调用返回数据。

在本章中，我们将展示如何构建 REST API。我们还会讨论许多上一章未提及的后端主题，比如输入验证、错误处理、日志记录和测试。

## 构建内容

在本章中，你将把 Catdex 重建为 REST API。你将学习构建以下功能：

- 一个返回 JSON 格式猫咪列表的 RESTful API。
- 一个使用 HTML 和 JavaScript 构建、调用 API 展示猫咪的前端页面。
- API 端点的集成测试。
- 一个根据猫咪 ID 返回 JSON 格式猫咪详情的 API 端点。
- 输入验证以检查 ID 是否有效，并返回 400 错误请求响应。
- 自定义错误处理，防止用户看到服务器返回的意外错误。
- 使用`Logging`中间件进行日志记录。
- 启用 HTTPS。

我们仍将使用`actix-web`框架来构建 API。我们不会使用像 React 这样的前端框架，而是用原生 JavaScript 编写页面。这是因为本章的重点不在前端。我们将在第 6 章介绍如何使用 Rust 框架编写前端。

## 将猫咪列表转换为 REST API

让我们通过运行`cargo new catdex-api`创建一个新的`actix-web`项目。在`Cargo.toml`中，添加`actix-web`以及将来需要的其他依赖项（列表 3-1）。

```
[package]
name = "catdex-api"
version = "0.1.0"
edition = "2018"
[dependencies]
actix-web = "3"
actix-files = "0.3.0"
serde = "1.0.110"
serde_json = "1.0.53"
diesel = { version = "1.4.4", features = ["postgres", "r2d2"] }
r2d2 = "0.8.8"
```

### 列表 3-1

在`src/main.rs`中，首先创建一个静态服务器，如列表 3-2 所示。

```
use actix_files::Files;
use actix_web::{App, HttpServer};
#[actix_web::main]
async fn main() -> std::io::Result {
    println!("Listening on port 8080");
    HttpServer::new(move || {
        App::new().service(
            Files::new("/", "static").show_files_listing(),
        )
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

### 列表 3-2

**提示**

我们将`static`文件夹中的静态文件与提供 REST API 的同一服务器一起提供。这仅是为了开发方便。在生产环境中，你应该考虑从另一台专门提供静态文件的服务器（例如 Nginx）提供静态资源（HTML、CSS 和 JavaScript）。这将带来以下好处：

- 你可以使用 CDN（内容分发网络）积极缓存静态资源。
- 你的静态服务器和 API 服务器可以独立扩展。
- 部署和维护可能更容易。

我们还可以添加静态文件`static/index.html`（列表 3-3）和`static/index.css`（列表 3-4）。由于其中还没有 JavaScript，页面不会显示任何猫咪。

### 列表 3-3

```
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

### 列表 3-4

```
<!DOCTYPE html>
<html>
    <head>
        <title>Catdex</title>
    </head>
    <body>
        <h1>Catdex</h1>
        <p>Add a new cat</p>
        <p>No cats yet</p>
    </body>
</html>
```

### 列表 3-5

在上一章中，服务器使用 Handlebars 渲染的 HTML 进行响应。但对于 REST API，我们需要返回结构化的数据，以便前端 JavaScript 可以轻松处理。JSON（JavaScript 对象表示法）是最流行的选择之一。要构建 JSON 响应，你可以使用`actix-web`的`web::Json`辅助函数，将任何可序列化（即`impl serde::Serialize`）的 Rust 对象转换为 HTTP 响应。例如，一个返回硬编码猫咪列表的最小 REST API 端点可以像列表 3-6 那样实现。注意，因为`web::Json`实现了`Responder`特性，你可以简单地从处理函数返回`web::Json`，`actix-web`会自动将其转换为适当的 HTTP 响应。

```
use actix_files::Files;
use actix_web::{http, web, App, Http, HttpServer, Responder};
use serde::Serialize;

#[derive(Serialize)]
pub struct Cat {
    pub id: i32,
    pub name: String,
    pub image_path: String,
}

async fn cats() -> impl Responder {
    let cats = vec![
        Cat {
            id: 1,
            name: "foo".to_string(),
            image_path: "foo.png".to_string(),
        },
        Cat {
            id: 2,
            name: "bar".to_string(),
            image_path: "bar.png".to_string(),
        },
    ];
    return web::Json(cats);
}

#[actix_web::main]
async fn main() -> std::io::Result {
    println!("Listening on port 8080");
    HttpServer::new(move || {
        App::new()
            .service(
                web::scope("/api")
                    .route("/cats", web::get().to(cats)),
            )
            .service(
                Files::new("/", "static").show_files_listing(),
            )
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

### 列表 3-6

现在你可以运行`cargo run`来启动服务器。你可以使用`curl`测试 API。

% curl localhost:8080/api/cats
[{"id":1,"name":"foo","image_path":"foo.png"},
{"id":2,"name":"bar","image_path":"bar.png"}]

当然，我们不满足于只返回静态响应。我们需要连接数据库。只需复用我们在前一章创建的同一个 PostgreSQL 数据库即可。在 `main()` 函数中，我们需要像之前一样设置 `r2d2` 连接池和 Diesel 连接，并从 Catdex 项目（列表 3-6）中复制 `src/models.rs` 和 `src/schema.rs` 文件。请注意，`Cat` 结构体定义已移至 `src/model.rs`。

```rust
#[macro_use]
extern crate diesel;
// ...
use actix_web::{http, web, App, Http, Responder, HttpServer};
use diesel::pg::PgConnection;
use diesel::prelude::*;
use diesel::r2d2::{self, ConnectionManager};
use std::env;
mod models;
mod schema;
use self::models::*;
use self::schema::cats::dsl::*;
type DbPool = r2d2::Pool<ConnectionManager<PgConnection>>;
#[actix_web::main]
async fn main() -> std::io::Result<()> {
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
.data(pool.clone())
.service(
web::scope("/api").route(
"/cats",
web::get().to(cats_endpoint),
),
)
.service(
Files::new("/", "static").show_files_listing(),
)
})
.bind("127.0.0.1:8080")?
.run()
.await
}
// src/models.rs
use super::schema::cats;
use serde::{Deserialize, Serialize};
#[derive(Queryable, Serialize)]
pub struct Cat {
pub id: i32,
pub name: String,
pub image_path: String,
}
// src/schema.rs
table! {
cats (id) {
id -> Int4,
name -> Varchar,
image_path -> Varchar,
}
}
```
列表 3-6
在 `main()` 中设置数据库

`cats` API 端点也与之前的 `index()` 处理器非常相似（列表 3-7）。

```rust
async fn cats_endpoint(
pool: web::Data<DbPool>,
) -> Result<HttpResponse, actix_web::Error> {
let connection = pool.get()
.expect("Can't get db connection from pool");
let cats_data = web::block(move || {
cats.limit(100).load::<Cat>(&connection)
})
.await
.map_err(|_| HttpResponse::InternalServerError().finish())?;
return Ok(HttpResponse::Ok().json(cats_data));
}
```
列表 3-7
`/api/cats` 的处理器

最大的区别在于我们使用 `HttpResponse::Ok().json(cats_data)` 进行响应。由于 `cats_data` 是 `Cat` 结构体的数组，并且 `Cat` 实现了 `serde::Serialize`，`.json()` 函数可以将其序列化为 JSON 字符串。我们将函数命名为 `cats_endpoint` 而非 `cats`，是因为名称与 Diesel 模式定义的名为 `cats` 的表冲突。

如果我们重启服务器并再次使用 `curl` 调用它，可以看到 API 从数据库返回了猫咪数据：

```
% curl localhost:8080/api/cats
[{"id":1,"name":"British short hair",
"image_path":"/static/image/british-short-hair.jpg"},
{"id":2,"name":"Persian","image_path":"/static/image/persian.jpg"},
{"id":3,"name":"Ragdoll","image_path":"/static/image/ragdoll.jpg"}]
```

如果为了可读性进行格式化：

```
[
{
"id":1,
"name":"British short hair",
"image_path":"/static/image/british-short-hair.jpg"
},
{
"id":2,
"name":"Persian",
"image_path":"/static/image/persian.jpg"
},
{
"id":3,
"name":"Ragdoll",
"image_path":"/static/image/ragdoll.jpg"
}
]
```

现在我们可以重新访问前端页面，让页面调用 API（列表 3-8）。^(⁴³)

## 让前端调用 API

我们使用 `fetch()` API 发起 `GET` 调用，并通过一系列 `document.createElement()` 和 `element.appendChild()` 调用将接收到的猫咪数据绘制到页面上。你可以通过采用 React 等前端框架使这个过程更具声明性，但这超出了本章的范围。该页面现在看起来如图 3-1 所示。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Catdex</title>
</head>
<body>
    <h1>Catdex</h1>
    <h2>Add a new cat</h2>
    <div id="cats">
        No cats yet
    </div>
    <script>
        document.addEventListener("DOMContentLoaded", () => {
            fetch('/api/cats')
            .then((response) => response.json())
            .then((cats) => {
                // Clear the "No cats yet"
                document.getElementById("cats").innerText = ""
                for (cat of cats) {
                    const catElement = document.createElement("article")
                    catElement.classList.add("cat")
                    const catTitle = document.createElement("h3")
                    const catLink = document.createElement("a")
                    catLink.innerText = cat.name
                    catLink.href = '/cat.html?id=${cat.id}'
                    const catImage = document.createElement("img")
                    // This is a hack to reuse the test data from // previous chapter
                    catImage.src = cat.image_path.replace(/\/static/, "")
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

`列表 3-8`

![图 3-1](img/485175_1_En_3_Fig1_HTML.jpg)

`图 3-1` 客户端渲染的 `index.html`

### API 测试

到目前为止，我们一直在手动测试 API。将测试过程自动化不仅能帮助你减少人力投入，还会促使开发者更频繁地进行测试并提供快速反馈。Rust 自带单元测试功能。你可以用它单独对所有函数进行单元测试，相关内容可以从官方 Rust 书中了解。不过，本书将重点放在集成测试上，即启动一个真实的 HTTP 服务器，并通过测试请求对其进行测试。

`actix-web` 提供了一些辅助函数来搭建测试服务器和创建测试请求。一个调用 `/api/cats` API 的简单测试如代码清单 3-9 所示。

```rust
// ...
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

    #[actix_rt::test]
    async fn test_cats_endpoint_get() {
        let pool = setup_database();
        let mut app = test::init_service(
            App::new().data(pool.clone()).route(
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

`代码清单 3-9` 一个调用 `/api/cats` API 的集成测试

在这个示例中，有几个地方值得关注。首先，我们创建了一个测试模块（`mod tests`），并将测试用例编写为 `async` 函数。测试用例函数需要使用 `#[actix_rt::test]` 进行标注，这样它们就会在 Actix 运行时中运行。运行测试前，你需要使用 `cargo add actix_rt` 命令添加 `actix_rt` crate。

由于我们进行的是集成测试，这涉及启动一个连接到真实数据库（而非使用桩或模拟）的真实 HTTP 服务器，因此我们可以通过将数据库和连接池的设置代码抽取到名为 `setup_database` 的函数中来实现复用。

要启动测试服务器，你可以像在 `main()` 函数中一样构建一个 `App` 实例，并将其传递给 `test::init_service()`。当然，你可以省略不相关的路由，以使代码更具可读性且更易于调试。然后，你可以使用 `test::TestRequest` 构建器创建一个测试请求。这里我们为 `/api/cats` 创建了一个 `GET` 请求。你可以通过 `test::call_service` 发起调用并获取响应。最后，我们可以使用 `assert!()` 来检查响应是否成功（即状态码在 200-299 范围内）。

### 提示

为了避免一次测试运行干扰后续的测试运行，你需要在每次测试运行之间清理数据库。你可以创建一个测试用的 PostgreSQL 数据库，并使用 Rust 代码在每次测试前后进行设置和清理。但由于我们使用了 Docker，并且创建新数据库相对容易，你可以考虑每次测试运行时创建一个全新的 PostgreSQL 容器，并在测试结束后将其销毁。

你可能注意到，设置`/api/cats`路由的代码在`main()`函数和测试函数中重复了。随着服务中路由越来越多，这种重复会让维护变得更加困难。`actix-web`提供了通过`App::configure`函数复用配置的方法。你可以将一个配置函数传递给`App::new().configure()`。该函数需要接收一个`web::ServiceConfig`类型的参数。`ServiceConfig`结构体与`App`拥有相同的接口，包含`data()`、`service()`、`route()`等方法。我们可以创建一个名为`api_config`的函数，用于设置`/api`作用域下的所有内容。这个函数随后可以在`main()`函数和集成测试中复用，如代码清单3-10所示。`api_config()`函数也可以抽取到一个单独的模块中。这样你就可以将配置保存在单独的文件中，以提高可读性。

```rust
// ...
fn api_config(cfg: &mut web::ServiceConfig) {
    cfg.service(
        web::scope("/api")
            .route("/cats", web::get().to(cats_endpoint)),
    );
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    let pool = setup_database();
    // ...
    HttpServer::new(move || {
        App::new()
            .data(pool.clone())
            .configure(api_config) // 此处使用
            .service(
                Files::new("/", "static").show_files_listing(),
            )
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}

#[cfg(test)]
mod tests {
    use super::*;
    use actix_web::{test, App};

    #[actix_rt::test]
    async fn test_cats_endpoint_get() {
        let pool = setup_database();
        let mut app = test::init_service(
            App::new().data(pool.clone()).configure(api_config),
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

**代码清单 3-10** 使用`App::configure()`复用配置

## 构建猫咪详情 API

`cats`接口对于展示高级用例（如查询参数、输入验证和错误处理）来说过于简单，因此我们将重新构建`cat`接口，使其返回单只猫咪的详细信息。

首先，让我们看看前端应如何调用该接口。你可能已经注意到，在代码清单3-8中，每只猫咪的名称都是一个指向`/cat.html?id=${cat.id}`的链接。此页面尚不存在，因此你需要在`static/cat.html`中创建它，并将代码清单3-11中的代码粘贴进去。

```
猫

加载中...

返回

const urlParams = new URLSearchParams(window.location.search)
const cat_id = urlParams.get("id")
document.addEventListener("DOMContentLoaded", () => {
fetch('/api/cat/${cat_id}')
.then((response) => response.json())
.then((cat) => {
document.getElementById("name").innerText = cat.name
document.getElementById("image").src = cat.image_path
document.title = cat.name
})
})

代码清单 3-11
单只猫咪详情页面
```

上述链接会打开`cat.html`页面并传递一个查询参数（例如`?id=1`）。此`id`查询参数在JavaScript中通过创建`new URLSearchParams(window.location.search)`并调用其`.get()`函数，被提取为一个对象。有了猫咪的ID，我们就可以使用`fetch`调用`/api/cat/${cat_id}`接口。该接口有一个路径参数用于接收ID，并应返回猫咪的详细信息（包括名称和图片路径），格式为JSON。

这个接口最朴素的实现方式如代码清单3-12所示。

```rust
// ...
#[derive(Deserialize)]
struct CatEndpointPath {
id: i32,
}
async fn cat_endpoint(
pool: web::Data<DbPool>,
cat_id: web::Path<CatEndpointPath>,
) -> Result<HttpResponse, actix_web::Error> {
let connection = pool.get()
.expect("无法从连接池获取数据库连接");
let cat_data = web::block(move || {
cats.filter(id.eq(cat_id.id)).first::<Cat>(&connection)
})
.await
.map_err(|_| HttpResponse::InternalServerError().finish())?;
Ok(HttpResponse::Ok().json(cat_data))
}
// ...
fn api_config(cfg: &mut web::ServiceConfig) {
cfg.service(
web::scope("/api")
.route("/cats", web::get().to(cats_endpoint))
.route("/cat/{id}", web::get().to(cat_endpoint)),
);
}
#[actix_web::main]
async fn main() -> std::io::Result<()> {
// ...
}
代码清单 3-12
cat 接口的一个朴素实现
```

这段代码与我们在上一章中看到的代码非常相似。它使用`web::Path<CatEndpointPath>`提取器来获取`cat_id`，并尝试在PostgreSQL数据库中查找。但此实现存在几个问题：

- 如果无法从连接池获取连接，由于`expect`的使用，程序会`panic!`并返回`500`错误。
- 如果数据库中不存在该ID，我们会收到`500 Internal Server Error`。
- 如果路径中的ID不是整数（例如，`/api/cat/abc`），则会返回`404`错误，并附带消息`cannot parse "abc" to an i16`。
- 如果ID是整数，但不在正确的范围内（例如负数），我们会收到`400 Bad Request`错误。
- 在源代码中，错误发生的位置和原因不够明确。

对于前端来说，`500 Internal Server Error`提供的信息不够充分。前端只知道服务器端出了问题，但却无法生成有用的错误信息来帮助用户解决问题。有几种更好的处理方式：

- 当ID无效时（例如，不是数字或超出范围），返回`400`^(⁴⁵)错误。
- 当数据库中不存在该ID时，返回`404`错误。
- 当我们无法从连接池获取连接时，返回`500`错误。
- 能够自定义错误信息。
- 在代码中清晰标明错误发生的位置和原因。

### 输入验证

我们先来处理输入验证。我们知道猫咪的ID可能以多种方式出错。如果它不是整数，`actix-web`的类型安全提取器将返回`404`错误。这个错误是可以自定义的，但我们稍后再讨论。我们首先处理ID是整数但不在合理范围内的情况。

因为我们的猫咪 ID 使用的是`id SERIAL PRIMARY KEY`模式，所以我们知道 PostgreSQL 将从 1 开始，并且每次插入新行时递增 1。因此，ID 不能小于 1。另外，为了举例说明，如果我们只允许用户向网站添加独特的猫咪品种，那么国际猫咪协会 (TICA) 认可的标准化品种只有 71 种。如果我们留一些余量，假设未来猫咪品种数量可能翻倍，那么我们将有大约`71 × 2 = 142` ≈`150`个品种。因此，我们可以检查猫咪的 ID 是否在 1 到 150（含）之间；否则，我们可以直接拒绝请求，甚至无需查询数据库。

要以更声明式的方式验证输入参数，你可以使用`validator`和`validator_derive` crate。使用命令`cargo add validator validator_derive`添加这些 crate。让我们将其应用于猫咪 ID，如代码清单 3-13 所示。

```
use validator::Validate;
use validator_derive::Validate;
// ...
#[derive(Deserialize, Validate)]
struct CatEndpointPath {
#[validate(range(min = 1, max = 150))]
id: i32,
}
async fn cat_endpoint(
pool: web::Data<DbPool>,
cat_id: web::Path<CatEndpointPath>,
) -> Result<HttpResponse, actix_web::Error> {
cat_id
.validate()
.map_err(|_| HttpResponse::BadRequest().finish())?;
// ... 从数据库获取连接并查询
Ok(HttpResponse::Ok().json(cat_data))
}
代码清单 3-13
在猫咪 ID 上使用验证器
```

在这段代码片段中，`web::Path`提取器现在尝试从 URL 中提取`CatEndpointPath`结构体。`CatEndpointPath`被标记为拥有由`validator_derive` crate 提供的`Validate`自动派生特质。这意味着你可以调用`CatEndpointPath.validate()`来验证其所有字段。每个字段的验证规则都可以单独标注。对于我们的`id`，我们指定它应该是一个在 1 到 150 范围内的数字：`#[validate(range(min=1, max=150))]`。`validator` crate 还提供了一些常见的检查，例如字段是否为电子邮件、IP 地址、URL 或是否具有特定长度。

在`cat_endpoint`处理器内部，我们调用`cat_id.validate()`进行验证。如果验证通过，它将返回`Ok<()>`，我们让代码继续执行。如果验证失败，它将返回`Err<ValidationError>`，我们将其转换为`HttpResponse::BadRequest`，并使用`?`运算符强制提前返回。

如果你再次使用`cargo run`启动服务器，并使用超出范围的 ID 调用该接口（例如`curl –v localhost:8080/api/cat/9999`或`curl -v localhost:8080/api/cat/-1`）^(⁴⁶)，你应该会看到`400 Bad Request`响应。

```
% curl -v localhost:8080/api/cat/9999
* Trying 127.0.0.1...
Connected to localhost (127.0.0.1) port 8080 (#0)
> GET /api/cat/9999 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.47.0
> Accept: */*
>
< HTTP/1.1 400 Bad Request
< content-length: 0
< date: Tue, 21 Jul 2020 10:05:21 GMT
<
Connection #0 to host localhost left intact
```

### 错误处理

你可能已经注意到，即便是像`cat_endpoint`这样简单的处理函数，也可能会在多个环节出错：

*   参数校验可能失败。
*   从连接池获取连接可能失败。
*   从数据库查询猫咪信息可能失败，原因包括：
    *   `web::block()`因意外原因失败。
    *   Diesel ORM 因意外原因失败。
    *   由于猫咪不存在，Diesel 查询可能失败。^((47))

这些错误可能来自不同的库（`actix-web`、`r2d2`、`diesel`），我们一直在通过`.map_err()`和`?`操作符将它们转换为 HTTP 响应。但值得退一步，审视一下`actix-web`如何处理错误。

我们先来看看 API 端点处理函数的返回类型：`Result<HttpResponse, Error>`。这里的`Error`指的是`actix-web`自身的`actix_web::Error`^((48))，而不是标准库中的`std::error::Error`。`actix_web::Error`包含一个实现了`ResponseError` trait 的 trait 对象。`ResponseError`拥有元数据（例如状态码）和用于构建 HTTP 响应的辅助函数，因此`actix-web`可以轻松地将`actix_web::Error`转换为 HTTP 错误响应。

由于我们依赖的库返回的大多数错误并非`actix_web::Error`，如果我们必须用`match`处理它们并手动构造`actix_web::Error`，控制流很快就会变得非常冗长。但在之前的例子中，我们可以执行类似`.map_err(error::ErrorBadRequest)?;`或`.map_err(|_|HttpResponse::InternalServerError().finish())?;`的操作。它们是如何工作的呢？

`actix-web`提供了许多辅助函数和隐式类型转换，帮助你更流畅地处理错误。但由于方法众多，有时可能会令人困惑。因此，我们将它们分为四个主要类别：

*   使用`ResponseBuilder`对象或`Response`对象。
*   使用`actix_web::error`辅助函数，例如`actix_web::error::ErrorBadRequest`。
*   使用实现了`ResponseError` trait 的通用错误。
*   使用自定义的错误类型。

### 使用 ResponseBuilder 或 Response

第一种方式就是我们之前在代码清单 3-13 和前面例子中看到的方式。你经常会在`actix-web`的示例中看到这种代码风格：

```
async fn cat_endpoint(
    pool: web::Data<Pool>,
    cat_id: web::Path<u32>
) -> Result<HttpResponse, Error> {
    cat_id
        .validate()
        .map_err(|_| HttpResponse::BadRequest().finish())?;
    // ...
}
```

`validate()`函数返回一个`Result<(), ValidationErrors>`。我们使用`.map_err()`函数将`ValidationError`转换为`HttpResponse::BadRequest().finish()`。你可能会惊讶于我们将错误转换为`Response`。乍一看，我们似乎把返回值变成了`Result<HttpResponse, Response>`。但实际上，由于`actix_web::error`模块实现了`impl From<Response<Body>> for Error`，`Response`可以通过`Error::from(response)`（或`response.into()`）转换为`Error`。当我们使用`?`操作符在`Err`情况下提前返回时，`?`操作符会隐式地使用`From` trait 将`Response`转换为`Error`。所以，虽然看起来返回了一个响应，但它被转换成了`actix_web::Error`。

同时，还有`impl From<ResponseBuilder> for Error`的实现。因此，即使你省略了`finish()`调用，它仍然可以工作：

```
cat_id
    .validate()
    .map_err(|_| HttpResponse::BadRequest())?;
```

> **备注**

> 如果你不熟悉 `.map_err()` 函数，它的作用是将 `Result` 的 `Err` 值从一种类型转换为另一种类型，同时保持 `Ok` 值不变。例如，如果我们传入一个将类型 `E` 转换为类型 `F` 的函数，`.map_err()` 会将 `Result<T, E>` 转换为 `Result<T, F>`。这在传递 `Ok` 值并处理 `Err` 时非常有用。在我们的示例中，我们用它来将错误转换为 `actix-web` 接受的类型。

图 3-2 形象地展示了我们目前使用此方法的错误处理流程。

![../images/485175_1_En_3_Chapter/485175_1_En_3_Fig2_HTML.png](img/485175_1_En_3_Fig2_HTML.png)

`图 3-2` 当前的错误处理流程

## 使用 actix_web::error 辅助函数

第一种，可能也是最直接的方法，是使用 `actix_web::error` 辅助函数。在 `actix_web::error` 模块中，为大多数常用的 HTTP 状态码都提供了辅助函数。例如：

*   `ErrorBadRequest()`：`400`
*   `ErrorNotFound()`：`404`
*   `ErrorInternalServerError()`：`500`
*   `ErrorBadGateway()`：`502`

这些错误辅助函数会包装任何错误并返回一个 `actix_web::Error`。例如，`ErrorBadRequest` 的签名如下：

```rust
pub fn ErrorBadRequest<T>(err: T) -> Error
where
    T: Debug + Display + 'static,
```

因此，如果我们调用一个可能返回 `Result<T, E>` 的函数，我们可以使用 `.map_err()` 函数将 `E` 转换为 `actix_web::Error`。然后，我们可以使用 `?` 操作符强制处理函数以转换后的 `actix_web::Error` 提前返回。

```rust
cat_id
    .validate()
    .map_err(|e| error::ErrorBadRequest(e))?;
```

或者直接用辅助函数替换闭包：

```rust
cat_id
    .validate()
    .map_err(error::ErrorBadRequest)?;
```

## 使用实现了 ResponseError Trait 的通用错误

前两种方法是将我们遇到的错误转换（或包装）为 `actix_web::Error`。但 `Responder` 的类型定义仅要求错误实现了 `Into<Error>`。并且由于存在 `impl<T: ResponseError + 'static> From<T> for Error` 的实现，你可以返回任何实现了 `ResponseError` trait 的类型。

`actix-web` 已经为你在 Web 服务中会遇到的许多常见错误类型实现了 `ResponseError`。例如：

*   `std::io::error::Error`：读取文件时。
*   `serde_json::error::Error`：序列化/反序列化 JSON 时。
*   `openssl::ssl::error::Error`：建立 HTTPS 连接时。

因此，如果你有一些只有一个错误的非常简单的处理函数，你可以直接返回该错误。例如，如果我们通过在处理函数中使用 `NamedFile::open` 来提供 `index.html` 文件，那么我们可以简单地返回 `std::io::Result<T>`（即 `Result<T, std::io::error::Error>`），而 `io::error::Error` 无需你编写任何额外代码即可转换为 HTTP 响应错误（代码清单 3-14）。

```rust
use actix_files::NamedFile;
use std::io;

fn index(_req: HttpRequest) -> io::Result<NamedFile> {
    Ok(NamedFile::open("static/index.html")?)
}
```

`代码清单 3-14` 返回一个实现了 `ResponseError` 的 `io::Result`

### 使用自定义错误类型

如果你希望快速返回某些错误且不想处理转换逻辑，`impl ResponseError for T` 和 `impl From<T> for Error` 的内置实现会非常有用。但由于太多错误类型都能被轻易转换，你可能会意外地向用户暴露过多细节的错误。在构建 API 时，你需要仔细斟酌向用户展示的细节程度。非常详细的错误信息虽然有利于调试，但也可能暴露过多实现细节，给攻击者提供入侵系统的线索。例如，当应用服务器无法连接数据库时，你可能会倾向于返回一个描述数据库连接失败原因、数据库 IP 和端口，甚至（如果不够谨慎）数据库用户名和密码的错误响应。对于攻击者而言，这些都是基于你所用数据库的已知漏洞来策划攻击的有用信息。相反，你应该只返回一个通用的 `500 Internal Server Error`，而不让客户端知道具体原因。换句话说，区分内部错误（例如，数据库因特定原因连接失败）和面向用户的错误（例如，`500 Internal Server Error`）非常重要。

为了实现这种分离，我们可以实现一个自定义错误类型，该类型需实现 `ResponseError` 特质。错误类型可以是一个包含详细原因（有助于调试）的枚举，但 `ResponseError` 的实现可以将这些详细错误转换为通用的面向用户错误。我们也可以自定义错误消息，而无需依赖 `actix_web::error` 辅助函数或 `ResponseBuilder` 提供的默认消息。

为了定义自定义错误，我们创建一个名为 `src/errors.rs` 的新文件，并创建一个名为 `UserError` 的枚举，如代码清单 3-15 所示。

```rust
#[derive(Debug)]
pub enum UserError {
    ValidationError,
    DBPoolGetError,
    NotFoundError,
    UnexpectedError,
}
```

`代码清单 3-15` 自定义错误定义

然后我们在 `src/main.rs` 中声明这个模块，并在猫端点中使用它们（代码清单 3-16）。

```rust
// ...
mod errors;
use self::errors::UserError;
// ...
async fn cat_endpoint(
    pool: web::Data<DbPool>,
    cat_id: web::Path<CatId>,
) -> Result<HttpResponse, UserError> {
    cat_id.validate().map_err(|_| UserError::ValidationError)?;
    let connection =
        pool.get().map_err(|_| UserError::DBPoolGetError)?;
    let query_id = cat_id.id.clone();
    let cat_data = web::block(move || {
        cats.filter(id.eq(query_id)).first(&connection)
    })
    .await
    .map_err(|e| match e {
        error::BlockingError::Error(
            diesel::result::Error::NotFound,
        ) => UserError::NotFoundError,
        _ => UserError::UnexpectedError,
    })?;
    Ok(HttpResponse::Ok().json(cat_data))
}
// ...
```

`代码清单 3-16` 在 `cat_endpoint` 中声明并使用 `UserError`

注意，`cat_endpoint` 现在返回的是 `Result<HttpResponse, UserError>` 类型。`.map_err()` 现在将错误转换为 `UserError`，而不是使用错误辅助函数或 `ResponseBuilder`。我们还在数据库查询调用的 `.map_err()` 中使用了 `match`，以便能隔离 Diesel 报告找不到猫的特殊情况（`diesel::result::Error::NotFound`）。

`UserError` 尚未实现 `ResponseError` 特质，因此它还不能被转换为 HTTP 响应。我们可以在 `src/errors.rs` 中实现它，如代码清单 3-17 所示。你还会注意到我们使用了 `derive_more` crate，以便能在 `UserError` 枚举上自动派生 `Display` 特质。你可以通过运行 `cargo add derive_more` 来添加此 crate。

# 错误类型与响应处理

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
            UserError::ValidationError => {
                StatusCode::BAD_REQUEST
            }
            UserError::DBPoolGetError => {
                StatusCode::INTERNAL_SERVER_ERROR
            }
            UserError::NotFoundError => StatusCode::NOT_FOUND,
            UserError::UnexpectedError => {
                StatusCode::INTERNAL_SERVER_ERROR
            }
        }
    }
}
```

代码清单 3-17 为 `UserError` 实现 `ResponseError`

HTTP 响应有两个关键元素：状态码和响应体。状态码由 `status_code()` 函数决定。该函数是一个简单的 `match`，将枚举变体转换为相应的状态码。对于响应体，我们希望返回以下格式的 JSON：

```json
{
    "msg": "错误消息"
}
```

HTTP 响应在 `error_response()` 函数中使用 `HttpResponse` 构建器生成。消息体通过调用 `self.to_string()` 创建。我们在枚举上派生了 `Display` 特质，并用 `#[display(fmt="...")]` 注解每个变体，这样 `.to_string()` 函数就会将枚举变体转换为我们指定的字符串。JSON 响应体使用 `serde_json` 中的 `json!()` 宏进行序列化。

通过这个自定义错误，我们可以创建任意数量的内部错误，然后将它们转换为面向用户的通用错误。此外，由于返回类型是 `Result<HttpResponse, UserError>`，类型检查将防止你意外返回一个恰好实现了 `ResponseError` 的错误。

图 3-3 展示了使用 `UserError` 后新的错误处理流程。

![../images/485175_1_En_3_Chapter/485175_1_En_3_Fig3_HTML.png](img/485175_1_En_3_Fig3_HTML.png)

图 3-3 使用 `UserError` 后的错误处理流程

### 自定义 `web::Path` 提取器错误

现在我们已经能控制大部分错误，但还遗漏了一种情况。如果 ID 无法转换为 `i32`，`web::Path` 提取器将返回一个带有默认错误消息的 `404 Not Found`。但该错误也可以通过 `web::PathConfig::error_handler()` 进行自定义。当我们构建 `App`（或 `ServiceConfig`）时，可以为 `web::Path` 提取器定义一个返回自定义错误的自定义错误处理器。我们可以将其添加到 `api_config()` 函数中，如代码清单 3-18 所示。

```rust
fn api_config(cfg: &mut web::ServiceConfig) {
    cfg.service(
        web::scope("/api")
            .app_data(web::PathConfig::default().error_handler(
                |_, _| UserError::ValidationError.into(),
            ))
            .route("/cats", web::get().to(cats_endpoint))
            .route("/cat/{id}", web::get().to(cat_endpoint)),
    );
}
```

代码清单 3-18 `web::Path` 提取器错误的自定义错误处理器

我们配置了一个返回 `UserError::ValidationError` 的自定义错误处理器，得益于我们实现的 `ResponseError`，该错误将被转换为 `400 Bad Request`。

## 日志记录

良好的错误处理能帮助我们向前端提供有意义的错误状态码和消息。但要真正理解发生了什么，则需要依赖日志记录。当服务器规模较小且业务逻辑简单时，你很容易通过模拟几次请求来复现 bug。但当你有成千上万的并发用户，各自执行不同的代码路径时，就很难定位 bug 所在。借助合适的日志记录，你可以深入了解请求的处理情况，轻松识别问题和 bug。它还能让你洞察用户行为和发展趋势。

在深入了解日志记录之前，你需要理解一个核心概念：日志门面（logging facade）与日志实现（logging implementation）。日志门面定义了日志记录的“接口”，而日志实现则采用该“接口”并执行实际的日志记录（例如，写入 `STDOUT`，写入文件）。日志门面提供了一层额外的抽象，使你可以更换不同的实现而无需重写整个代码。这在构建库时尤其有用。一个 Rust 库可以使用日志门面进行记录，但不能选择具体的实现。使用这些库的应用程序可以选择一种实现，只要所有库都采用相同的日志门面，它们最终就会使用相同的实现。

一个常用的门面是 `log` crate，而 `env_logger` 是一个简单但有效的日志实现。名称中的 `env` 表明你可以通过环境变量来配置日志级别。`actix-web` 也提供了一个 `Logger` 中间件，它使用 `log` 门面生成访问日志。

要启用 `Logger`，你需要在 `App` 上使用 `Logger` 中间件进行 `.wrap()`，如代码清单 3-19 所示。

```rust
//...
use actix_web::middleware::Logger;
// ...

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    env_logger::init();
    // ...
    HttpServer::new(move || {
        App::new()
            .wrap(Logger::default())
            .data(pool.clone())
            .configure(api_config)
            .service(
                Files::new("/", "static").show_files_listing(),
            )
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

代码清单 3-19 使用 `Logger` 中间件

`Logger` 中间件使用了 `log` 门面，但你需要提供一个日志实现才能使其工作。为此，我们需要将 `env_logger` crate 添加到我们的依赖中（`cargo add log env_logger`），并在 `main()` 函数的开头对其进行初始化：

```rust
#[actix_web::main]
async fn main() -> std::io::Result<()> {
    env_logger::init();
    // ...
}
```

在示例中，我们使用 `Logger::default()` 来获取默认格式。但你也可以在初始化时自定义日志格式。

`log` 门面定义了五种日志级别，按优先级排序：

- **Error**：表示非常严重的错误。
- **Warn**：表示危险的情况。
- **Info**：表示有用的信息。
- **Debug**：表示较低优先级的信息。
- **Trace**：表示非常低优先级的信息，通常非常冗长。

当你选择一个日志级别时，任何优先级高于或等于该级别的日志都会显示出来。由于 `env_logger` 的日志级别是通过环境变量配置的，我们可以像这样将日志级别设置为 `debug` 来运行服务器：

```bash
RUST_LOG=debug cargo run
```

当你尝试调用 `http://localhost:8080/api/cats` API 时，`Logger` 中间件应该会记录下这个请求^(⁴⁹)。

# 启用 HTTPS

现在我们的 API 服务器已经准备好为用户提供服务了。但我们一直仅使用 HTTP 协议进行测试。要在互联网上实际提供此 API，使用 HTTPS 协议至关重要，该协议通过 TLS（传输层安全协议）对通信进行加密。^(⁵⁰)

```
[2020-07-21T11:40:32Z INFO actix_server::builder] Starting 4 workers
[2020-07-21T11:40:32Z INFO actix_server::builder]
Starting "actix-web-service-127.0.0.1:8080" service on 127.0.0.1:8080
[2020-07-21T11:41:58Z INFO actix_web::middleware::logger]
127.0.0.1:38278 "GET /api/cats HTTP/1.1" 200 764 "-"
"Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko)
Chrome/79.0.3945.88 Safari/537.36" 0.008303
[2020-07-21T11:41:59Z DEBUG actix_files]
Files: Failed to handle /favicon.ico: No such file or directory (os error 2)
[2020-07-21T11:41:59Z INFO actix_web::middleware::logger]
127.0.0.1:38278 "GET /favicon.ico HTTP/1.1" 404 0
"http://localhost:8080/api/cats" "Mozilla/5.0 (X11; Linux x86_64)
AppleWebKit/537.36 (KHTML, like Gecko) Chrome/79.0.3945.88 Safari/537.36" 0.000438
```

你也可以记录自定义的日志消息。`log` crate 暴露了用于在特定级别记录日志的宏：`error!()`、`warn!()`、`info!()`、`debug!()` 和 `trace!()`。你可以在所有处理错误的地方添加日志（代码清单 3-20）。

```rust
//...
use log::{error, info, warn};
// ...
async fn cats_endpoint(
    pool: web::Data,
) -> Result {
    let connection = pool.get().map_err(|_| {
        error!("Failed to get DB connection from pool");
        UserError::InternalError
    })?;
    let cats_data = web::block(move || {
        cats.limit(100).load::(&connection)
    })
    .await
    .map_err(|_| {
        error!("Failed to get cats");
        UserError::InternalError
    })?;
    return Ok(HttpResponse::Ok().json(cats_data));
}
// ...
async fn cat_endpoint(
    pool: web::Data,
    cat_id: web::Path,
) -> Result {
    cat_id.validate().map_err(|_| {
        warn!("Parameter validation failed");
        UserError::ValidationError
    })?;
    let connection = pool.get().map_err(|_| {
        error!("Failed to get DB connection from pool");
        UserError::InternalError
    })?;
    let query_id = cat_id.id.clone();
    let cat_data = web::block(move || {
        cats.filter(id.eq(query_id)).first::(&connection)
    })
    .await
    .map_err(|e| match e {
        error::BlockingError::Error(
            diesel::result::Error::NotFound,
        ) => {
            error!("Cat ID: {} not found in DB", &cat_id.id);
            UserError::NotFoundError
        }
        _ => {
            error!("Unexpected error");
            UserError::InternalError
        }
    })?;
    Ok(HttpResponse::Ok().json(cat_data))
}
// ...
#[actix_web::main]
async fn main() -> std::io::Result {
    env_logger::init();
    let pool = setup_database();
    info!("Listening on port 8080");
    HttpServer::new(move || {
        App::new()
            .wrap(Logger::default())
            .data(pool.clone())
            .configure(api_config)
            .service(
                Files::new("/", "static").show_files_listing(),
            )
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```
代码清单 3-20：自定义日志记录

如果你尝试触发一个验证错误（例如，通过调用 `curl localhost:8080/api/cat/-1`），你应该能看到类似下面的自定义日志：

```
[2020-07-21T11:48:04Z INFO catdex] Listening on port 8080
[2020-07-21T11:48:04Z INFO actix_server::builder] Starting 4 workers
[2020-07-21T11:48:04Z INFO actix_server::builder]
Starting "actix-web-service-127.0.0.1:8080" service on 127.0.0.1:8080
[2020-07-21T11:48:51Z WARN    catdex] Parameter validation failed
[2020-07-21T11:48:51Z DEBUG actix_web::middleware::logger]
Error in response: ValidationError
[2020-07-21T11:48:51Z INFO actix_web::middleware::logger]
127.0.0.1:38362 "GET /api/cat/-1 HTTP/1.1" 400 33 "-" "curl/7.47.0" 0.002286
```

通过精心设计的错误处理和日志记录，你应该能够清楚地了解系统在生产环境中的运行情况。

启用 HTTPS 首先需要为你的域名准备一个证书。通常，你需要从证书颁发机构（CA）获取证书。你可以从 Let's Encrypt^(⁵¹) 获得免费证书，这是一个致力于创建更安全网络环境的非营利性 CA。但出于演示目的，我们将创建一个自签名证书，即我们自己充当 CA 并签署自己的证书。

要生成证书（`cert.pem`）和私钥（`key.pem`）^(⁵²)，可以运行以下命令：

```
sudo apt-get install openssl # 此命令只需运行一次
openssl req -x509 -newkey rsa:4096 \
    -keyout key.pem \
    -out cert.pem \
    -days 365 \
    -sha256 \
    -subj "/CN=localhost"
```

`openssl` 工具会要求你为 `key.pem` 文件设置一个密码。如果你每次启动 `actix-web` 服务器时都使用 `key.pem`，则需要再次输入密码。要移除密码，可以运行：

```
openssl rsa -in key.pem -out key-no-password.pem
```

这将生成一个名为 `key-no-password.pem` 的新密钥文件。将此文件部署到生产服务器时，请务必通过文件系统权限确保其安全。

一旦我们拥有了证书和密钥，还需要额外几步来实现 SSL：

-   安装所需的头文件：`sudo apt-get install libssl-dev`。
-   将 `openssl` crate 添加到依赖项中。

### 在 `actix-web` 上启用 `openssl` 功能

在 `actix-web` 上启用 `openssl` 功能（清单 3-21 [#485175_1_En_3_Chapter.xhtml#PC37]）。

```toml
[package]
name = "catdex"
# ...
[dependencies]
actix-web = { version = "3", features = ["openssl"] }
# ...
openssl = "0.10.30"
```
*清单 3-21 在 Cargo.toml 中为 actix-web 启用 openssl 功能*

最后，我们可以修改代码，让 `App` 构建器使用 `.bind_openssl()` 而不是 `.bind()`，如清单 3-22 [#485175_1_En_3_Chapter.xhtml#PC38] 所示。

```rust
// ...
use openssl::ssl::{SslAcceptor, SslFiletype, SslMethod};
// ...
#[actix_web::main]
async fn main() -> std::io::Result {
    env_logger::init();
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
            .data(pool.clone())
            .configure(api_config)
            .service(
                Files::new("/", "static").show_files_listing(),
            )
    })
    .bind_openssl("127.0.0.1:8080", builder)?
    .run()
    .await
}
```
*清单 3-22 启用 SSL*

如果你使用 `cargo run` 启动服务器，应该可以通过 `https://localhost:8080`（而不是 `http://localhost:8080`）连接该网站。浏览器可能会显示警告，因为它不信任自签名 CA。

### 其他备选方案

由于几乎任何 Web 框架都可以用来构建 REST API，上一章介绍的框架在此也同样适用。

除了 REST，还有其他协议可用于构建 API。例如，gRPC 和 GraphQL 是一些流行的替代方案。对于 gRPC，有 `tonic`^(⁵³) 和 `grpc`^(⁵⁴) 等 crate。对于 GraphQL，有 `juniper`^(⁵⁵)。`Juniper` 本身不包含 Web 服务器，因此需要集成到像 `actix-web` 这样的 Web 框架中。

尽管 JSON 是最流行的数据表示格式之一，但你也可以使用其他格式，如 XML (`serde-xml-rs`^(⁵⁶)) 或 Protobuf (`protobuf`^(⁵⁷) 或 `prost`^(⁵⁸))。

最后，`log` 允许我们以多种格式记录日志，但这些日志仍然是供人类阅读的。如果我们以机器可读的格式（例如 JSON）记录日志，许多现有的日志分析工具可以帮助我们索引和分析日志。这被称为结构化日志记录。目前，你可以使用 `slog`^(⁵⁹) 生态系统进行结构化日志记录。也有人致力于将结构化日志记录引入 `log`^(⁶⁰)。

脚注 1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16   17   18   19   20