# ...

[dependencies]

actix-web = "3"

actix-files = "0.3.0"

serde = "1.0.110"

serde_json = "1.0.53"

handlebars = { version = "3.0.1", features = ["dir_source"] }

diesel = { version = "1.4.4", features = ["postgres", "r2d2"] }

r2d2 = "0.8.8"

```

列表 2-13: 将`r2d2`添加到`Cargo.toml`

我们不仅添加了`r2d2` crate，还在`diesel`上启用了`r2d2`特性。这进而启用了`diesel::r2d2`适配器。

现在，我们需要在设置`App`之前，在`main`函数中设置连接池。来自列表 2-9 的已修改的`main()`函数在列表 2-14 中被更改。

```rust
// ...
use actix_files::Files;
use actix_web::{
    http, web, App, Error, HttpResponse, HttpServer,
};
use handlebars::Handlebars;
use diesel::pg::PgConnection;
use diesel::prelude::*;
use diesel::r2d2::{self, ConnectionManager};

async fn index(hb: web::Data<Handlebars<'_>>) -> HttpResponse {
    // ...
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    // 设置 handlebar 模板引擎
    let mut handlebars = Handlebars::new();
    handlebars
        .register_templates_directory(".html", "./static/")
        .unwrap();
    let handlebars_ref = web::Data::new(handlebars);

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
            .app_data(handlebars_ref.clone())
            .data(pool.clone())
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

代码清单 2-14 设置 `r2d2` 线程池

首先，我们使用 `env::var` 加载环境变量 `DATABASE_URL`。然后将这个数据库 URL 传递给 `ConnectionManager` 的 `new()` 函数。`ConnectionManager` 实现了 `ManageConnection` trait，`r2d2` 正是通过这个 trait 来追踪哪些连接仍然活跃。这个连接管理器随后被传递给 `r2d2::Pool::builder()`，后者构建出线程池。由 `r2d2::Pool::builder()` 创建的 `Pool` 是一个 `Arc`，因此可以被克隆并通过 `App::data` 附加到 `App` 上。

> `注意`

> `App::app_data` 和 `App::data` 有什么区别？

`App::app_data()` 和 `App::data()` 都用于在 Actix 应用中创建状态。由于 Actix 会创建一个线程池，并且每个线程运行一个 `App` 实例，你需要决定状态是否需要在多个线程间共享。

如果你只需要局部状态，即每个线程拥有自己的状态且这些状态相互独立工作，你可以使用 `App::data()`。

如果你需要一个在所有线程间共享的全局状态，则需要构建一个线程安全的指针（通常是 `Arc`）并将其 `clone()` 到所有线程。但是，`App::data()` 函数会在内部将状态包装在 `Arc` 中，这会导致另一个 `Arc` 包装原有的 `Arc`。为了避免这种双重 `Arc`，Actix 允许你使用 `web::Data::new()` 构建共享状态，并通过 `App::app_data()` 传递。`App::app_data()` 不会将你的共享状态包装在 `Arc` 中。

关于澄清甚至简化这两个 API 行为的讨论^((15))一直在进行，因此未来可能会有所改变。

`index` 处理器不再需要自己创建连接，而是从连接池中获取连接（代码清单 2-15）。

```rust
// ...
mod models;
mod schema;
use self::schema::cats::dsl::*; // 提供类似 "cats" 的别名
// ...

async fn index(
    hb: web::Data<Handlebars<'_>>,
    pool: web::Data<r2d2::Pool<ConnectionManager<PgConnection>>>,
) -> Result<HttpResponse, Error> {
    let connection = pool.get()
        .expect("Can't get db connection from pool");
    let cats_data = web::block(move || {
        cats.limit(100).load::<models::Cat>(&connection)
    })
    .await
    .map_err(|_| HttpResponse::InternalServerError().finish())?;

    let data = IndexTemplateData {
        project_name: "Catdex".to_string(),
        cats: cats_data,
    };

    let body = hb.render("index", &data).unwrap();
    Ok(HttpResponse::Ok().body(body))
}
```

代码清单 2-15 在 Index 处理器中使用连接池

## 通过表单添加猫咪

现在我们可以从数据库中动态渲染猫咪，但还没有办法通过页面将新猫咪添加到数据库中。我们将构建一个 HTML `<form>`，它可以对后端执行 HTTP `POST` 请求。这个表单包含两个字段：猫咪的名字和一张图片。在 `static` 目录下创建一个名为 `add.html` 的新文件（代码清单 2-16）。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Catdex</title>
</head>
<body>
    <h1>添加新猫咪</h1>
    <form method="post" action="add_cat_form" enctype="multipart/form-data">
        <p>名字：<input type="text" name="name"></p>
        <p>图片：<input type="file" name="image"></p>
        <p><input type="submit" value="提交"></p>
    </form>
</body>
</html>
```

代码清单 2-16 添加猫咪的表单

请注意，`<form>` 元素有几个非常重要的属性：

*   `method="post"`：这是用于提交表单的 HTTP 方法。使用 `POST` 时，值会在请求体中传输。

*   `action="add_cat_form"`：表单将向 `http://localhost:8080/add_cat_form` 发起 HTTP `POST` 请求，我们稍后会处理这个路由。

*   `enctype="multipart/form-data"`：这控制了 `POST` 请求体的编码方式。默认值是 `application/x-www-form-urlencoded`，但它更适合小型文本数据。由于我们需要上传图片文件，我们选择使用 `multipart/form-data` 编码。

虽然这个页面还没有任何动态字段，但我们仍然使用 `Handlebars` 来渲染它，以便在需要时轻松地使其动态化。你可以添加一个名为 `add` 的新处理器，并在 `App` 中将其注册为路由，如代码清单 2-17 所示。

```rust
async fn add(
    hb: web::Data<Handlebars<'_>>,
) -> Result<HttpResponse, Error> {
    let body = hb.render("add", &{}).unwrap();
    Ok(HttpResponse::Ok().body(body))
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    let mut handlebars = Handlebars::new();
    handlebars
        .register_templates_directory(".html", "./static/")
        .unwrap();
    let handlebars_ref = web::Data::new(handlebars);
    // ... 设置数据库
    let pool = // ... 创建 r2d2 连接池

    println!("监听端口 8080");
    HttpServer::new(move || {
        App::new()
            .app_data(handlebars_ref.clone())
            .data(pool.clone())
            .service(
                Files::new("/static", "static")
                    .show_files_listing(),
            )
            .route("/", web::get().to(index))
            .route("/add", web::get().to(add))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

代码清单 2-17 添加 “Add” 路由

如果你使用 `cargo run` 再次启动服务器，访问 `http://localhost:8080/add` 就可以看到这个页面了（图 2-4）。

![../images/485175_1_En_2_Chapter/485175_1_En_2_Fig4_HTML.jpg](img/485175_1_En_2_Fig4_HTML.jpg)

图 2-4 添加猫咪的表单

接下来，我们需要构建用于接收表单提交的 `/add_cat_form` 端点。与往常一样，我们添加一个 `async` 函数处理器，并将其注册到 `App` 中。在处理器中，我们需要做几件事：

1.  解析请求，获取猫咪的名字和图片文件。

2.  将图片文件保存到 `static` 文件夹中。

3.  从连接池中获取一个数据库连接。

4.  向数据库中插入新行。

5.  返回合适的 HTTP 响应。

让我们从提取请求体中的字段开始。为了以类型安全的方式从请求中提取信息，我们可以使用提取器（extractors）。我们在 `index` 处理器中使用的 `web::Data` 参数就是一个提取器的例子。其他提取器可以从路径、查询参数、JSON 请求体以及 `application/x-www-form-urlencoded` 格式的表单中获取信息。`multipart` 请求体提取器可以通过 `actix-multipart` crate 获得。然而，该 crate 提供了一个低层级的 API，使用起来相当繁琐。我们将使用一个基于 `actix-multipart` 构建的更高级的 crate，名为 `awmp`。

要添加 `awmp`，只需运行 `cargo add awmp`，或者在 `Cargo.toml` 中手动添加 `awmp = "0.5.1"`。在处理器定义中，添加 `awmp::Parts` 提取器作为参数（代码清单 2-18）。

```rust
async fn add_cat_form(
    pool: web::Data<Pool>,
    mut parts: Parts,
) -> Result<HttpResponse> {
    let file_path = parts
        .files
        .take("image")
        .pop()
        .and_then(|f| f.persist_in("./static/image").ok())
        .unwrap_or_default();
    let text_fields: HashMap<String, String> =
        parts.texts.as_pairs().into_iter().collect();
    // TODO: 获取数据库连接
    // TODO: 在数据库中插入一行数据
    // TODO: 返回合适的响应
}
```

列表 2-18 — 使用 `awmp::Parts` 提取器

由于我们的表单既包含文本字段又包含文件字段，`Parts` 提取器会将它们分别放入 `files` 和 `texts` 中。从 `files` 中我们可以通过 `take()` 获取名为 `image` 的字段，它会返回一个 `Vec<File>`。因为已知只有一个名为 `image` 的表单字段，所以我们使用 `pop()` 取出第一个 `File`。由于 `pop()` 返回的是一个 `Option`，我们通过 `and_then()` 来获取其中的文件。`Awmp` 使用 `tempfile` 包将此文件存储为临时文件，因此我们可以调用 `f.persist_in()` 将其永久保存到 `./static/image` 文件夹中。

### 注意

在本示例中，我们直接将用户上传的图片保存到 `static/image` 文件夹中，使其立即可被访问。但在生产环境中，这种做法违反了许多安全最佳实践。例如：

- 攻击者可能会上传伪装成图片的恶意可执行文件或脚本。

- 攻击者还可以通过精心构造的文件名，将文件放置到本不应存放的文件夹中。

- 攻击者还可以通过上传同名文件覆盖其他人的图片。

如果你没有足够的安全专业知识，使用第三方文件上传服务是最简单且最安全的选择。它们通常会提供某种 SDK（软件开发工具包），让你轻松集成到网站中。如果你必须自行构建此功能，可以通过以下几种方式保障网站安全：

- 仅允许特定的文件扩展名。

- 不要信任文件扩展名。检测文件类型，确认其是否与文件扩展名匹配。

- 在保存文件之前使用杀毒软件进行扫描。

- 清理文件名。

- 随机化文件名。

你可以在 OWASP 网站上题为“不受限制的文件上传”（`Unrestricted File Upload`）的页面中找到更多攻击与防御策略，链接地址为 [`https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload`](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)。

`texts` 字段包含表单中所有基于文本的输入字段。它有一个 `as_pairs()` 函数，用于将所有字段作为 `(键, 值)` 元组的 `Vec` 返回。我们可以轻松将其转换为 `HashMap`，从而无需遍历即可获取特定键的值：

```rust
let text_fields: HashMap<String, String> = parts.texts.as_pairs().into_iter().collect();
// 获取键值的示例：
text_fields.get("name").unwrap()
```

现在我们已经将文件存储在 `static/image` 文件夹中，并将所有文本字段保存到了 `HashMap` 里，下一步需要将数据行插入数据库。由于我们使用了 `diesel` ORM，因此需要构建一个 `Cat` 结构体，并使用 `diesel::insert_into().values()`。但这里很快出现一个问题：我们定义的 `Cat` 结构体有三个字段：

```rust
#[derive(Queryable, Serialize)]
pub struct Cat {
    pub id: i32,
    pub name: String,
    pub image_path: String
}
```

如果我们要构建一个用于插入的 `Cat` 结构体，就必须为其提供 `id`。但在我们的迁移脚本中，我们将 `id` 的类型声明为 `SERIAL`。当插入新行时，PostgreSQL 会自动递增 `SERIAL` 字段。如果我们手动设置 `id`，PostgreSQL 将无法追踪应用程序使用了哪些 `id`，这会导致冲突。为了让 PostgreSQL 自动生成 `id`，我们需要定义一个省略 `id` 字段的新结构体用于插入。你可以打开 `src/models.rs` 文件并添加一个如 `列表 2-19` 所示的新结构体。

## 定义用于插入的新结构体

```rust
#[derive(Insertable, Serialize, Deserialize)]
#[table_name = "cats"]
pub struct NewCat {
    // id 将由数据库自动添加
    pub name: String,
    pub image_path: String,
}
```

`列表 2-19 — 用于插入猫咪的模型`

不仅省略了 `id` 字段，我们定义的特性也有些不同。除了序列化/反序列化所需的 `Serialize` 特性和 `Deserialize` 特性外，我们还派生了 `Insertable` 特性。这告诉 `diesel` 这是一个可用于数据库插入的有效结构体。默认情况下，`diesel` 假定你的结构体名称与表名一致。但由于 `Cats` 已被占用，我们只能将其命名为 `NewCat`。因此，我们需要使用 `#[table_name = "cats"]` 进行注解，以指定它映射到哪张表。

一旦我们有了这个新结构体，将数据行插入数据库就如同 `列表 2-20` 所示那样简单。

## 实现简单的插入函数

```rust
async fn add_cat_form(
    pool: web::Data<Pool>,
    mut parts: Parts
) -> Result<HttpResponse> {
    let file_path = // ...
    let text_fields: HashMap<String, String> = // ...
    let connection = pool.get().expect("无法从连接池获取数据库连接");
    let new_cat = NewCat {
        name: text_fields.get("name").unwrap().to_string(),
        image_path: file_path.to_string_lossy().to_string()
    };
    web::block(move ||
        diesel::insert_into(cats)
            .values(&new_cat)
            .execute(&connection)
    )
    .await
    .map_err(|_| {
        HttpResponse::InternalServerError().finish()
    })?;
    // TODO: 返回合适的响应
}
```

`列表 2-20 — 将新猫咪插入数据库`

最后，我们需要返回一个合适的 HTTP 响应。我们可以简单地返回 `201 Created` 状态码，表示新资源（即猫咪）已创建成功。但这样做后网页仍会停留在同一个表单页面上。为了改善用户体验，我们可以通过返回带有 `Location` 头的 `303 See Other`^(¹⁶) 状态码，将用户重定向回首页，以便他们能看到新添加的猫咪。当浏览器收到此响应时，会自动将用户重定向到 `Location` 头中指定的 URI。因此，将所有内容整合在一起后，`add_cat_form()` 处理函数应如 `列表 2-21` 所示。

## 实现完整的插入与重定向函数

```rust
async fn add_cat_form(
    pool: web::Data<Pool>,
    mut parts: Parts
) -> Result<HttpResponse> {
    let file_path = parts
        .files
        .take("image")
        .pop()
        .and_then(|f| f.persist("./static/image").ok())
        .unwrap_or_default();
    let text_fields: HashMap<String, String> =
        parts.texts.as_pairs().into_iter().collect();
    let connection = pool.get()
        .expect("无法从连接池获取数据库连接");
    let new_cat = NewCat {
        name: text_fields.get("name").unwrap().to_string(),
        image_path: file_path.to_string_lossy().to_string(),
    };
    web::block(move || {
        diesel::insert_into(cats)
            .values(&new_cat)
            .execute(&connection)
    })
    .await
    .map_err(|_| HttpResponse::InternalServerError().finish())?;
    Ok(HttpResponse::SeeOther()
        .header(http::header::LOCATION, "/")
        .finish())
}
```

`列表 2-21 — 完整的 `add_cat_form()` 处理函数`

### 展示猫咪详情页面

我们最后遗漏的一点是如何在路径中使用参数。由于数据库中每只猫都有一个 `id`，因此我们可以通过以下 URL 模式获取猫的详情页面：`/cat/<id>`。例如，`http://localhost:8080/cat/1` 将向您展示一个关于 `id=1` 的猫咪的页面。

路径中的变量可以很容易地通过 `web::Path` 提取器提取出来。当我们注册处理器时，还需要指定路径的哪一部分是变量（`列表 2-22`）。

```rust
// ...
async fn cat(
    hb: web::Data<Handlebars>,
    pool: web::Data<Pool>,
    cat_id: web::Path<i32>,
) -> Result<HttpResponse, actix_web::Error> {
    // TODO
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    // ... 设置 Handlebars 和数据库连接池
    println!("监听端口 8080");
    HttpServer::new(move || {
        App::new()
            .app_data(handlebars_ref.clone())
            .data(pool.clone())
            .service(
                Files::new("/static", "static")
                    .show_files_listing(),
            )
            .route("/", web::get().to(index))
            .route("/add", web::get().to(add))
            .route("/add_cat_form", web::post().to(add_cat_form))
            .route("/cat/{id}", web::get().to(cat))
            //           ˆ--- 变量
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

列表 2-22
从路径中提取 ID

如您所见，在添加路由时，我们指定 URL 模式为 `/cat/{id}`。在 `cat()` 处理器参数中，我们指定 `cat_id: web::Path<i32>` 是一个 `Path` 提取器，它应该将 `{id}` 提取为一个整数。

我们需要为此页面创建一个新的 `Handlebars` 模板，如列表 2-23 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{name}}</title>
    <style>
        img {
            max-width: 90vw;
            max-height: 80vh;
        }
    </style>
</head>
<body>
    <h1>{{name}}</h1>
    <img src="{{image_url}}" alt="{{name}}">
    <br>
    <a href="/">返回</a>
</body>
</html>
```

列表 2-23
猫咪详情页面模板

`cat()` 处理器中的步骤非常直接：

1.  从连接池中获取一个连接。

2.  查询数据库中特定的猫。

3.  使用 `Handlebars` 结合数据库中的数据渲染页面。

此过程如列表 2-24 所示。

```rust
async fn cat(
    hb: web::Data<Handlebars>,
    pool: web::Data<Pool>,
    cat_id: web::Path<i32>,
) -> Result<HttpResponse, actix_web::Error> {
    let connection = pool.get()
        .expect("无法从连接池获取数据库连接");
    let cat_data = web::block(move || {
        cats.filter(id.eq(cat_id.into_inner()))
            .first::<Cat>(&connection)
    })
    .await
    .map_err(|_| HttpResponse::InternalServerError().finish())?;
    let body = hb.render("cat", &cat_data).unwrap();
    Ok(HttpResponse::Ok().body(body))
}
```

列表 2-24
猫咪详情页面处理器

`cat_id` 变量是一个包装了实际 `i32` 值的 `Path` 结构体，因此我们需要使用 `cat_id.into_inner()` 来提取整数 ID。然后我们对 `cats` 表执行一个 `.filter()` 查询，以过滤出 `id == cat_id` 的那只猫。`.filter()` 函数返回一个数组。因为我们知道 ID 是唯一的，所以可以安全地使用 `.first()` 获取第一条数据并将其传递给模板。

现在我们有了一个功能完备的网站，它可以：

*   通过表单添加猫。

*   上传猫的图片。

*   显示数据库中的猫列表。

*   显示数据库中特定的猫。

构建网站还有很多细节，比如日志记录和错误处理。但我们将在下一章讨论这些内容。

## 其他替代方案

在 Rust 中有许多服务端框架可供选择。我们将重点关注高级框架。有些人希望使用像 `hyper`^(¹⁷) 这样的底层 HTTP 库来构建 Web 服务器以获得更好的控制，但这需要对底层技术有更深入的了解，并且需要编写更多的代码。

如果您正在构建一个静态网站，您可能不需要一个功能完备的动态 Web 服务器框架。相反，您可以使用静态网站生成器。Rust 中著名的静态网站生成器包括 `Zola`^(¹⁸) 和 `Cobalt`^(¹⁹)。

如果您需要构建动态网站，除了 `actix-web` 之外还有很多选择。`Rocket`^(²⁰) 可能是最有力的竞争者之一。在撰写本文时，它刚刚从 Nightly Rust 切换到 Stable，但希望它很快会稳定下来。`Warp`^(²¹) 也因其在可组合性方面的独特设计而受到社区的广泛关注，但文档和在线资源相对较少。其他还有一些相对稳定且易于使用的框架：

*   `gotham`^(²²)

*   `tower-web`^(²³)

*   `iron`^(²⁴)

*   `nickel`^(²⁵)

*   `Tide`^(²⁶)

*   `rouille`^(²⁷)

*   `Thruster`^(²⁸)

一些框架偏好特定的模板引擎，有些则保持开放（例如 `actix-web`）。除了 `Handlebars` 之外，还有许多其他模板引擎可供选择：

*   `tera`^(²⁹)（受 Jinja2/Django 启发语法）

*   `liquid`^(³⁰)

*   `askama`^(³¹)

*   `tinytemplate`^(³²)

*   `maud`^(³³)

*   `ructe`^(³⁴)

对于通过 ORM 进行数据库访问，您也可以查看 `Rustorm`^(³⁵)。如果您不喜欢使用 ORM 而希望使用原生 SQL，那么您可以找到许多用于流行数据库和内存缓存的客户端库：

*   `mysql`^(³⁶)（用于 MySQL）

*   `postgres`^(³⁷)（用于 PostgreSQL）

*   `mongodb`^(³⁸)（用于 MongoDB）

*   `redis`^(³⁹)（用于 Redis）

*   `memcache`^(⁴⁰)（用于 Memcache）

您可以在 [`www.arewewebyet.org`](http://www.arewewebyet.org) 找到与 Web 相关的 crate 的完整列表，并了解 Rust Web 生态系统的成熟度概况。

脚注 1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16   17   18   19   20   21   22   23   24   25   26   27   28   29   30   31   32   33   34   35   36   37