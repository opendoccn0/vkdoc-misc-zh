# 使用数据库  

到目前为止，我们将数据硬编码为 Rust 变量。但这仅在我们构建静态网页时有用。如果我们想创建一个用户可添加、更新和删除猫咪的交互式网站，就需要将数据存储在某个地方。一种简单的实现方式是将其存储在 `mut` 变量中。但每当服务器重启时，数据就会丢失。而最常用的数据持久化方式是使用数据库。它不仅能确保服务器重启后数据依然存在，还能提供更高效的查询能力。  

在本示例中，我们将使用 PostgreSQL——一款流行的开源关系型数据库。该数据库作为独立的服务器运行，我们的 Actix 应用程序通过 TCP/IP 与其通信。理论上，我们可以编写代码直接通过 TCP/IP 连接数据库并执行原始 SQL 查询，但这对于我们的需求而言过于底层。因此，我们将使用对象关系映射（ORM）库来桥接 Rust 代码与数据库。ORM 允许你将数据库中的数据作为原生 Rust 对象进行操作。ORM 会在底层将 Rust 代码转换为原始 SQL 并与数据库通信。它抽象了数据库的细节，使你能够使用熟悉的 Rust 语法。同时，它也允许你在不重写全部代码的情况下更换 SQL 引擎（如 MySQL、SQLite）。我们将使用的 ORM 是 Diesel⁽⁹⁾。  

在开始使用 Diesel 之前，你需要设置一个 PostgreSQL 数据库。大多数 Linux 发行版的软件仓库中都有它，但可能不是最新版本。此外，数据库通常作为后台守护进程自动启动并占用磁盘空间，因此在日常使用的操作系统上安装它可能有些不便。为了简化操作，我们选择使用以 Docker 镜像形式打包的 PostgreSQL 安装包。Docker 是一种容器技术，可以将其视为轻量级的虚拟机。从 PostgreSQL 服务器的角度来看，容器提供了一个隔离的操作系统环境供其运行。但由于容器共享宿主机的操作系统内核，它非常轻量。这使我们能够快速启动一个预装 PostgreSQL 的可抛弃式 Linux 环境。在开发过程中，这样做更容易设置和清理。  

首先，你需要安装 Docker。由于不同 Linux 发行版的安装过程差异很大，你需要根据具体操作系统在 `https://docs.docker.com/engine/install/` 上查找安装说明。对于基于 Debian 的 Linux 发行版，添加仓库后可以通过 `apt-get` 进行安装⁽¹⁰⁾。  

Docker 就绪后，你可以使用以下命令启动一个包含 PostgreSQL 服务器的 Docker 容器：  

```
docker run \
--name catdex-db \
-e POSTGRES_PASSWORD=mypassword \
-p 5432:5432 \
-d \
postgres:12.3-alpine
```  

这一行简洁的代码包含了大量信息：  

- `postgres:12.3-alpine` 是所使用的 Docker 镜像的名称⁽¹¹⁾。这是 Docker 提供的官方镜像。名称中的 "alpine" 表示它基于 Alpine Linux（一种轻量级 Linux 发行版）构建。  
- `--name catdex-db` 为 Docker 容器指定自定义名称，以便后续识别。  
- `-e POSTGRES_PASSWORD=mypassword` 将环境变量传递给容器。在此例中，`POSTGRES_PASSWORD` 变量将设置 PostgreSQL 的默认密码。  
- `-p 5432:5432` 将宿主机的 `5432` 端口映射到容器的 `5432` 端口。`5432` 是 PostgreSQL 使用的默认端口。  
- `-d` 以分离模式运行容器，使其在后台运行而不阻塞控制台。  

你可以通过运行 `docker ps` 来验证容器是否已创建并启动。  

在使用 Rust 代码与数据库交互之前，我们可以先用命令行客户端测试数据库。使用以下命令安装 PostgreSQL 命令行客户端 `psql`⁽¹²⁾：  


```markdown

安装 PostgreSQL 客户端：

```shell
sudo apt-get install postgresql-client
```

然后，你可以使用以下命令连接到数据库：

```shell
psql -h localhost -p 5432 --username=postgres --password=mypassword
```

你应该能够连接到数据库并进入交互式提示符。你可以使用`\dt`命令查看数据库中的表（目前应该为空）。你可以使用`\q`命令或按下`Ctrl+D`退出。

数据库启动并运行后，我们就可以开始设置 Diesel。Diesel 提供了一个命令行工具，你可以使用以下命令安装它：

```shell
cargo install diesel_cli --no-default-features --features postgres
```

Diesel 可以与不同的数据库（如 MySQL 和 SQLite）一起使用。默认情况下，CLI 会支持所有这些数据库，但这里我们使用`--no-default-features`和`--features postgres`标志来告诉 cargo 只安装 PostgreSQL 集成。你可能会收到关于`ld`链接器无法找到`pg`库的警告。这是因为在安装过程中，该工具需要与 PostgreSQL 头文件一起编译。你可以使用以下命令安装头文件：

```shell
sudo apt-get install libpq-dev
```

我们需要通过环境变量告诉`diesel`命令行工具数据库的 URL。在终端中运行以下命令进行设置：

```shell
export DATABASE_URL=postgres://postgres:mypassword@localhost
```

然后在 Catdex 项目目录中运行`diesel setup`命令。这将创建一个`migration`文件夹来保存模式迁移文件，以及一个`diesel.toml`配置文件，用于告诉`diesel`工具在每次模式更新时更新`src/schema.rs`文件。

模式迁移是一种对你的数据库模式进行版本控制的方法。在过去，数据库模式的更改是由数据库管理员（DBA）或开发人员通过即席 SQL 命令进行的。但是，如果没有适当的版本控制，你就无法快速回滚或从头重建数据库。使用模式迁移时，你需要编写一个 SQL 脚本（`up.sql`）来应用模式更改，以及另一个脚本（`down.sql`）来撤销更改。通过使用这些脚本，你应该能够轻松地更改和回滚你的数据库模式。你还可以通过应用所有缺失的迁移，将旧数据库更新到最新的模式。迁移工具通常会确定需要应用哪些迁移，所以你无需担心。

让我们创建第一个迁移来设置我们的初始模式。运行以下命令来创建一个名为`create_cats`的迁移：

```shell
diesel migration generate create_cats
```

这将在`migrations/{yyyy-mm-dd-HHMMSS}_create_cats`目录中创建一个文件夹，其中包含两个文件，分别命名为`up.sql`和`down.sql`。

在`up.sql`中，让我们编写 SQL 代码来创建`cats`表（列表 2-10）。

```sql
CREATE TABLE cats (
id SERIAL PRIMARY KEY,
name VARCHAR NOT NULL,
image_path VARCHAR NOT NULL
)
```

列表 2-10: `up.sql`文件

在`down.sql`中，我们需要编写能够撤销`up.sql`所做操作的 SQL（列表 2-11）。

```sql
DROP TABLE cats
```

列表 2-11: `down.sql`文件

编写完迁移代码后，你可以运行`diesel migration run`来应用它。这将运行`up.sql`文件。

**提示**

关于迁移的另外两个有用的命令是：

- `diesel migration revert`：运行最近一次迁移的`down.sql`。
- `diesel migration redo`：运行最近一次迁移的`down.sql`，然后运行`up.sql`。运行这些命令后，你的数据库应该会回到相同的状态。这对于验证你的`down.sql`是否按预期工作非常有用。

如果你再次使用`psql`连接到数据库并执行`\dt`命令，你应该能够看到`cats`表。

由于我们还没有实现添加新猫的页面，让我们使用`psql`插入一些测试数据。在`psql`中运行以下 SQL 命令：

```sql
INSERT INTO cats (name, image_path) VALUES ('Ragdoll', '/static/image/ragdoll.png');
```

一旦数据库中有了数据，我们就需要定义代表表行的 Rust 结构体。创建一个名为`src/models.rs`的新文件，并将以下代码粘贴进去（列表 2-12）。

```rust
use serde::{Deserialize, Serialize};
use super::schema::cats;

#[derive(Queryable, Serialize)]
pub struct Cat {
    pub id: i32,
    pub name: String,
    pub image_path: String,
}
```

列表 2-12: 定义 ORM 模型

该模型的字段与数据库模式匹配。它还派生自`Queryable`特征，以便我们可以将此类型用于 SQL 查询结果。

为了在`src/main.rs`文件中使用该模块，请在文件开头添加模块导入指令和`use`指令：

```rust
mod models;
use self::models::*;
```

我们可能会想在`index()`处理函数内部、在查询数据库之前创建一个数据库连接。但是，每当有新客户端发起请求时，服务器都会创建一个新连接。建立数据库连接的开销很大，因此，维护一个小的长连接池会更高效。这样，每当`index()`处理函数需要执行数据库查询时，它就可以从池中获取一个空闲连接，并在完成后将其归还给池。这不仅减少了创建连接的开销，还减轻了数据库服务器的压力，因为它需要管理的连接更少了。Rust 中有一个名为`r2d2`的连接池实现。它通过`diesel::r2d2`适配器 crate 与 Diesel 配合使用。

关于数据库连接的另一个低效之处在于，Diesel 仅支持同步 I/O。如果我们对 Diesel 进行同步调用，运行请求处理函数的线程将会被阻塞。线程池很快就会耗尽，服务器将无法再处理更多请求。为了缓解这个问题，我们可以使用`actix_web::web::block()`函数。该函数接受一个阻塞函数，并在一个单独的线程池（不同于执行请求处理函数的 Actix 线程池）上执行它。`web::block()`函数返回一个 future，当阻塞的数据库调用完成时，该 future 被解析。通过这种方式，在处理函数等待 future 解析时，它可以将其执行权让给其他处理函数，从而提高整体效率。

要将`r2d2`依赖项添加到项目中，你需要编辑`Cargo.toml`文件，如列表 2-13 所示。

```toml
[package]
name = "catdex"
