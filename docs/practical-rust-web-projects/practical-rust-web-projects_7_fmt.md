# 5. 无服务器化

在前面的章节中，我们构建了一个网站、一个 REST API 和 WebSocket 服务器。当你在本地机器上运行并用低流量测试时，它们运行良好。但当你需要让它们可以公开访问时，管理服务器就成了一件头疼的事。传统上，你需要购买物理服务器并在上面运行应用程序。你必须照顾到每一个方面，从保持操作系统和系统库的最新状态，到确保更换故障硬件，再到即使在停电时也要保持服务器供电。除非你预算充足并且拥有运维团队，否则这可不是一份有趣的工作。

如果你不想自己处理这些麻烦，有很多公司可以让你外包他们的服务器。例如，第三方网络托管和虚拟专用服务器服务已经存在很长时间了。如今，你还有很多基础设施即服务和平台即服务提供商可供选择。他们为你管理服务器并提供不同级别的抽象，因此你可以专注于你的应用程序。无服务器计算将这种理念推向了极致。通过无服务器计算，你只需编写处理业务逻辑的函数。硬件、操作系统和语言运行时都由服务提供商处理。你还可以将它们连接到托管数据库、消息队列和文件存储，这些也都由服务提供商完全管理。

大多数大型云提供商都提供某种形式的无服务器计算能力。在本章中，我们将使用亚马逊云服务的 Lambda 作为我们的计算平台。我们还将使用 DynamoDB，这是 AWS 提供的一个完全托管的 NoSQL 数据库。

## 本章将构建什么？

在本章中，你将再次以无服务器的方式重新构建 Catdex REST API。你将学习构建以下功能：

* 在 AWS Lambda 上运行 Rust 代码。
* 使用无服务器应用程序框架创建 REST API 端点。
* 使用 `lambda_http` crate 处理来自 AWS API Gateway 的 API 请求。
* 通过 `Rusoto` AWS SDK 从 DynamoDB 读取数据。
* 写入 DynamoDB 以创建新的猫咪数据。
* 将图像直接上传到 S3（一个用于存储文件的对象存储服务）。
* 从 S3 提供前端服务。
* 启用跨域资源共享，以便前端可以访问 API。

## 注册一个 AWS 账户

由于我们将在亚马逊云服务上运行我们的服务，你需要注册一个账户。在浏览器中访问 [`https://aws.amazon.com`](https://aws.amazon.com)，然后点击“创建 AWS 账户”按钮。按照步骤注册一个账户。在此过程中，你可能需要提供信用卡信息。

首次注册时，AWS 会提供一年的免费套餐服务（有使用限制）。这涵盖了我们即将使用的大部分服务：Lambda、DynamoDB 和 S3。因此，你应该能够以最低成本甚至零成本运行大部分示例。但请务必在测试完成后清理所有资源。

## Lambda 中的 Hello World

AWS Lambda 是一项允许您在不预置服务器的情况下运行代码的服务。AWS 负责管理底层硬件、网络、操作系统和运行时。作为开发人员，您只需上传一段代码，它就能自动运行和扩展。Lambda 函数可以通过手动方式（通过 Web 控制台或 AWS CLI）触发，也可以由其他 AWS 服务生成的事件触发。对于 REST API，通常使用 API Gateway 或 Application Load Balancer 来处理请求并触发 Lambda。

AWS Lambda 使开发人员无需配置和管理服务器，从而可以专注于代码。您只需按消耗的计算时间付费，因此如果您的函数处于空闲状态，则无需支付任何费用。Lambda 还可以自动扩展。如果您使用 Lambda 来驱动 REST API，它可以在流量高峰期自动启动更多 Lambda 实例。

AWS Lambda 提供了多种语言运行时，例如 Java、Go、PowerShell、Node.js、C、Python 和 Ruby。它还提供了一个运行时 API，供您构建自定义运行时^(⁷⁵)。AWS 已使用此运行时机制发布了一个实验性的 Rust 运行时，因此我们可以在 Lambda 上运行 Rust 代码。

> **注意**
> 为 AWS Lambda 提供底层支持的技术是 Firecracker VM^(⁷⁶)。有趣的是，Firecracker VM 是用 Rust 编写的。因此，即使您用其他语言编写 Lambda 函数，您的代码仍然由 Rust 驱动。该项目由 AWS 作为开源项目发布。您可以通过访问其 GitHub 仓库：[`https://github.com/firecracker-microvm/firecracker`](https://github.com/firecracker-microvm/firecracker) 来了解如何为其做出贡献。

我们要看的第一个内容是 AWS 官方博客中的 Hello World Lambda 示例^(⁷⁷)。我们将部署此 Lambda 并通过 AWS 管理控制台进行测试。首先，通过运行 `cargo new serverless-hello-world --bin` 创建一个 Rust 项目，然后 `cd` 进入 `serverless-hello-world` 文件夹。接下来，您需要通过运行 `cargo add lambda_runtime` 来添加 `lambda_runtime` crate。还有一些用于 JSON 序列化/反序列化和日志记录的额外依赖项，因此您需要将它们也添加到 `Cargo.toml` 的依赖项部分：

```toml
lambda_runtime = "0.2.1"
serde = "ˆ1"
serde_json = "ˆ1"
serde_derive = "ˆ1"
tokio = "0.1"
log = "ˆ0.4"
simple_logger = "ˆ1"
simple-error = "ˆ0.1"
```

当您使用 AWS Lambda 自定义运行时，Lambda 服务会查找一个名为 `bootstrap` 的二进制文件，并在 Lambda 被触发时执行它。因此，我们需要将以下行添加到您的 `Cargo.toml` 中，这样当您运行 `cargo build` 时，它会将 `src/main.rs` 编译成一个名为 `bootstrap` 的二进制文件：

```toml
[[bin]]
name = "bootstrap"
path = "src/main.rs"
```

现在您的 `Cargo.toml` 文件应该类似于清单 5-1。

```toml
[package]
name = "serverless-hello-world"
version = "0.1.0"
authors = ["Shing Lyu"]
edition = "2018"
## 更多键及其定义请参阅
### https://doc.rust-lang.org/cargo/reference/manifest.html
[dependencies]
lambda_runtime = "0.2.1"
serde = "ˆ1"
serde_json = "ˆ1"
serde_derive = "ˆ1"
tokio = "0.1"
log = "ˆ0.4"
simple_logger = "ˆ1.11"
simple-error = "ˆ0.1"
[[bin]]
name = "bootstrap"
path = "src/main.rs"
```
清单 5-1 Hello World 示例的 `Cargo.toml` 配置

依赖项就绪后，我们可以查看代码。将清单 5-2 复制到 `src/main.rs` 中。

```rust
use std::error::Error;
use lambda_runtime::{error::HandlerError, lambda, Context};
use log::{self, error};
use serde_derive::{Deserialize, Serialize};
use simple_error::bail;
use simple_logger::SimpleLogger;

#[derive(Deserialize)]
struct CustomEvent {
    #[serde(rename = "firstName")]
    first_name: String,
}

#[derive(Serialize)]
struct CustomOutput {
    message: String,
}

fn main() -> Result<(), Box<dyn Error>> {
    SimpleLogger::new().with_level(log::LevelFilter::Debug).init()?;
    lambda!(my_handler);
    Ok(())
}

fn my_handler(
    e: CustomEvent,
    c: Context,
) -> Result<CustomOutput, HandlerError> {
    if e.first_name == "" {
        error!(
            "空名字，请求 ID: {}",
            c.aws_request_id
        );
        bail!("空名字");
    }
    Ok(CustomOutput {
        message: format!("Hello, {}!", e.first_name),
    })
}
```
清单 5-2 Hello World 示例的 `main.rs`

在 `main` 函数中，您可以看到我们设置了一个 `simple_logger` 用于日志记录。Lambda 生成的日志将被收集到 AWS CloudWatch（AWS 的日志记录和指标服务）中。然后，我们使用 `lambda!` 宏将 `my_handler()` 函数标记为 Lambda 处理程序。这意味着当事件触发 Lambda 时，它将调用 `my_handler()` 函数，并传递事件和某些上下文信息。

一个 Lambda 可以处理来自不同来源的不同类型事件，例如 API Gateway、SQS、S3 或 DynamoDB 流。每个事件都有自己的结构，因此您必须相应地编写代码。在此示例中，我们将定义一个自定义事件格式 `struct CustomEvent`，其中包含一个名为 `first_name` 的字段。该结构体实现了来自 `serde` 的 `Deserialize` trait。我们还使用 `serde` 的 `rename` 功能将该字段从 `firstName`（JSON 约定）重命名为 `first_name`（Rust 约定）。类似地，我们定义 `CustomOutput` 作为 Lambda 的输出格式。

`my_handler` 函数非常简单；它首先检查输入事件中的 `first_name` 字段是否非空，否则会立即通过 `bail!()` 停止。如果 `first_name` 非空，它会返回一个带有消息 `"Hello, <first_name>!"` 的自定义输出。

除了事件之外，处理程序还会接收一个 `Context` 结构体。`Context` 包含函数名称、函数版本、请求 ID 等信息。ID 对于每次调用请求都是唯一的，因此将其包含在日志中以区分来自不同调用的日志非常有用。

在编译代码之前，还有一件事需要设置。您需要通过运行以下命令来安装一个新的编译目标 `x86_64-unknown-linux-musl`^(⁷⁸)：

```
rustup target add x86_64-unknown-linux-musl
```

**注意**

如果您在 Linux 上进行交叉编译，安装 `musl` 目标就足够了。但如果您在 macOS 上编译，则还需要按照此处的说明安装一个额外的库并配置链接器：[`https://aws.amazon.com/blogs/opensource/rust-runtime-for-aws-lambda/`](https://aws.amazon.com/blogs/opensource/rust-runtime-for-aws-lambda/)。

最后，我们可以将 `src/main.rs` 编译为 `./target/x86_64-unknown-linux-musl/release/bootstrap`，然后将其压缩为名为 `rust.zip` 的 ZIP 文件：

```
cargo build --release --target x86_64-unknown-linux-musl
zip -j rust.zip ./target/x86_64-unknown-linux-musl/release/bootstrap
```

要测试该 Lambda，您需要执行以下操作：

![../images/485175_1_En_5_Chapter/485175_1_En_5_Fig2_HTML.jpg](img/485175_1_En_5_Fig2_HTML.jpg)

图 5-2  

上传 ZIP 文件

![../images/485175_1_En_5_Chapter/485175_1_En_5_Fig1_HTML.jpg](img/485175_1_En_5_Fig1_HTML.jpg)

图 5-1  

Lambda 控制台

1.  从浏览器访问 AWS 管理控制台 [`https://aws.amazon.com/console/`](https://aws.amazon.com/console/)。使用您的凭证登录。

2.  在“查找服务”中，找到 Lambda 并单击结果。

3.  在 Lambda 控制台（图 5-1）中，单击“创建函数”。

4.  在函数创建页面，选择“从头开始创建”。将函数名称设置为`hello-world`。在运行时字段中选择“自定义运行时 - 在 Amazon Linux 2 上提供您自己的引导程序”。然后点击“创建函数”。

5.  当您被重定向到`hello-world`函数的页面后，向下滚动到“函数代码”部分，点击“操作”。然后选择“上传 .zip 文件”选项，并上传您之前创建的`rust.zip`文件（图 5-2）。

要测试此 Lambda，您可以点击 Lambda 页面上的“测试”按钮（图 5-3）。如果这是您第一次测试，AWS 控制台会提示您创建一个测试事件（图 5-4）。您可以为其指定一个名为`Test`的事件名称，并添加一个如下的测试事件主体：

![../images/485175_1_En_5_Chapter/485175_1_En_5_Fig4_HTML.jpg](img/485175_1_En_5_Fig4_HTML.jpg)

图 5-4  

创建测试事件

![../images/485175_1_En_5_Chapter/485175_1_En_5_Fig3_HTML.jpg](img/485175_1_En_5_Fig3_HTML.jpg)

图 5-3  

测试按钮

```
{
"firstName": "Shing"
}
```

然后点击“创建”。现在，下拉菜单将显示一个名为`Test`的测试事件。如果您再次点击“测试”按钮，测试事件将被发送到 Lambda，您应该会看到输出和一些日志，如图 5-5 所示。

![../images/485175_1_En_5_Chapter/485175_1_En_5_Fig5_HTML.jpg](img/485175_1_En_5_Fig5_HTML.jpg)

图 5-5  

测试输出

您可以看到 Lambda 按预期工作。

## 使用 Lambda 创建 REST API

上一节中的 Lambda 还不能处理 HTTP 请求。为了能够接收 HTTP 请求，我们需要在其前面放置一个 API Gateway REST API。完整的架构如图 5-6 所示。

![../images/485175_1_En_5_Chapter/485175_1_En_5_Fig6_HTML.png](img/485175_1_En_5_Fig6_HTML.png)

图 5-6  

简单的 REST API 架构

REST API 通过 API Gateway 提供服务。API Gateway 处理 HTTP 连接，并为每个请求触发一个 Lambda。如果我们提供两个 API（例如，`GET /cats`和`POST /cat`），我们可以为每个 API 设置一个 Lambda。我们选择的数据库是 AWS DynamoDB。DynamoDB 是一个高性能且完全托管的 NoSQL 数据库。我们可以通过 AWS SDK 从 Lambda 直接访问 DynamoDB。

我们还有一些前端文件：HTML、CSS 和 JavaScript。这些文件可以从一个 S3 存储桶中单独提供。S3 存储桶是一个对象存储，我们可以在其中存储文件。S3 还提供了一个选项，可以像静态 Web 服务器一样通过 HTTP 提供文件服务。

API Gateway 和 S3 静态文件托管公开的 URL 是由 AWS 自动生成的，因此您无法真正自定义它们。您可以添加 CloudFront CDN，并通过 Route53（一个托管 DNS 服务）添加自定义域名。这样，您就可以完全控制 API 和静态文件使用的域名。但这部分内容超出了本书的范围，且与 Rust 无关，因此我们在此不做介绍。您可以查阅官方的 AWS 文档了解如何实现。

## 使用 Serverless 框架

通过 Web 控制台配置所有这些资源并非易事。跟踪生产环境中实际部署的内容很困难。如果不小心破坏了整个堆栈，从头重新创建也非常困难。基础设施即代码（Infrastructure-as-Code，IaC）是一个可以解决此问题的概念。您可以通过代码定义基础设施和配置，然后您选择的 IaC 工具将根据您的代码配置所有内容。如果您对定义做了任何更改，也可以通过快速部署来反映这些更改。这样，您就可以像管理代码一样对基础设施进行版本控制，修复或重新创建整个堆栈只需一次简单的部署。

每个云平台都有自己的 IaC 服务，例如 AWS CloudFormation、Azure Resource Manager 和 Google Cloud Platform Deployment Manager。还有一些可以跨平台工作的第三方服务，例如 Terraform 和 Pulumi。在本章中，我们将使用 Serverless 应用程序框架（简称 Serverless）。Serverless 不仅管理基础设施（底层使用 AWS CloudFormation），还帮助您管理应用程序的整个生命周期，例如测试、打包 Lambda 代码和日志记录。

我们将使用预构建的模板`serverless-aws-rust-multi`作为我们新的无服务器 catdex 的基础。Serverless 框架模板包含一个 Serverless 框架配置和示例代码，可帮助您快速入门。因为我们需要创建多个 Lambda 函数（每个 API 对应一个），所以我们选择`serverless-aws-rust-multi`。此模板使用 Cargo 工作空间来管理一个代码仓库中的多个包。要使用此模板，您首先需要安装最新版本的 Node.js 和 NPM。`npm`工具也有许多不同的版本。您可以使用 Node 版本管理器（`nvm`^(⁷⁹)）轻松地在版本之间切换。`nvm`也提供了一个安装脚本：
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
```
脚本成功完成后，`nvm`应该会在您的 shell 配置文件（例如，`~/.bash_profile`，`~/.bashrc`或`~/.zshrc`）中添加一些命令，以便`nvm`命令可用：
```bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && \
printf %s "${HOME}/.nvm" || \
printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh" # This loads nvm
```
如果它们不存在，请自行添加并重启您的 shell。
一旦`nvm`准备就绪，安装最新的 Node.js 和 NPM（我使用`v13.11.0`）：
```bash
nvm install v13.11.0
```
最后，您可以运行以下命令来使用该模板创建一个名为`serverless-catdex`的新项目：
```bash
npx serverless install \
--url https://github.com/softprops/serverless-aws-rust-multi \
--name serverless-catdex
```
`npx`命令随`npm`一起提供。它允许您运行一次性命令（在我们的例子中是`serverless`），而无需显式安装该包。
`serverless install`命令会创建一个名为`serverless-catdex`的项目文件夹。您可以`cd`进入该文件夹并运行`npm install`来安装所有依赖项。
此生成的项目文件夹的核心是`serverless.yml`文件（清单 5-3）。这是 Serverless 框架的主配置文件。

### `serverless.yml` 配置文件
```yaml
# ...
service: serverless-catdex
provider:
  name: aws
  runtime: rust
  memorySize: 128
  ### 你可以在此覆盖默认配置
  #### stage: dev
  #### region: us-east-1
  ### 你可以在此向 Lambda 函数的 IAM 角色添加声明
# ...
package:
  individually: true
plugins:
  - serverless-rust
functions:
  hello:
    ### handler 值的语法是 '{cargo-package-name}.{bin-name}'
    ### 或者当您为特定包构建默认二进制文件时，简写为 '{cargo-package-name}'
    handler: hello
    # ...
  world:
    handler: world
    events:
      - http:
          path: /
          method: get
  ### 你可以在此添加 CloudFormation 资源模板
  #resources:
  # ...
```
`serverless.yml`文件中的大多数字段名称都是自解释的。不过，有几个字段需要我们特别强调：
- `provider.region`: 你可以选择离你较近的区域以减少网络延迟。例如，我使用的是`eu-central-1`（德国法兰克福）。
- `plugins: serverless-rust`: 这允许我们为 lambda 函数使用 Rust 运行时。
- `functions`: 这里有两个函数，`hello`和`world`，每个函数都是顶层文件夹中同名的一个 cargo 包。
`hello`lambda 是一个独立的函数，没有配置事件触发器。而`world`lambda 通过`events.http`配置接收来自 API Gateway 的事件。另外，请注意`world`lambda 使用的是`lambda_http`crate 而非`lambda`crate。`lambda_http`crate 是一个专门用于构建 API Gateway 事件驱动型 lambda 函数的 crate。
Serverless 框架需要访问你的 AWS 账户，以便代表你创建资源。你可以按照[`https://www.serverless.com/framework/docs/providers/aws/guide/credentials/`](https://www.serverless.com/framework/docs/providers/aws/guide/credentials/)上的分步说明进行设置。简而言之，你需要：
1. 使用你的根账户登录 AWS 控制台，并进入“身份与访问管理”（IAM）页面。
2. 创建一个具有编程访问权限的新用户。为其附加`AdministratorAccess`策略^(⁸⁰)。
3. 复制新创建用户的访问密钥（Access Key）和秘密访问密钥（Secret Access Key）。
然后运行以下命令以授予 serverless 访问权限：
```bash
npx serverless config credentials \
--provider aws \
--key  \
--secret 
```

## 构建 `/cats` API
我们终于准备好要在 AWS lambda 和 Serverless 框架上构建一个 REST API 了。我们将重新利用`world`lambda 来作为我们的`/cats`API。首先，让我们重命名文件夹：
```bash
mv world cats
```
然后我们需要更改`cats/Cargo.toml`中的包名：
```toml
[package]
name = "cats"
# ...
```
在根级文件夹中，我们还需要更改`Cargo.toml`文件和`serverless.yml`。
```toml
### Cargo.toml
[workspace]
members = ["hello", "cats"]
# ...
```
```yaml
functions:
  hello:
    handler: hello
  cats: # 重命名此项
    handler: cats # 以及此项
    events:
      - http:
          path: /cats # 添加此项
          method: get
```
我们需要一个数据库来存储猫的信息。我们可以使用 Amazon 的关系数据库服务（RDS）来运行一个 PostgreSQL 数据库，这样我们就可以复用前一章的代码。然而，为了展示 AWS SDK 的工作方式，我们将使用 DynamoDB，这是 AWS 提供的一种 NoSQL 数据库。
为了配置数据库，我们需要在`serverless.yml`文件中声明它，如列表 5-4 所示。
```yaml
service: serverless-catdex
provider:
  name: aws
  runtime: rust
  memorySize: 128
  region: eu-central-1
  iamRoleStatements:
    - Effect: "Allow"
      Action:
        - "dynamodb:Scan"
      Resource:
        Fn::Join:
          - ""
          - - "arn:aws:dynamodb:*:*:table/"
          - "Ref": "CatdexTable"
# ...
functions :
  # ...
resources:
  Resources:
    CatdexTable:
      Type: AWS::DynamoDB::Table
      Properties:
        TableName: shing_catdex
        AttributeDefinitions:
          - AttributeName: name
            AttributeType: S
        KeySchema:
          - AttributeName: name
            KeyType: HASH
        ProvisionedThroughput:
          ReadCapacityUnits: 1
          WriteCapacityUnits: 1
```

我们先集中关注一下 `resources` 部分。我们声明了一个名为 `CatdexTable` 的资源，其 `Type` 为 `AWS::DynamoDB::Table`。Serverless 框架将使用 CloudFormation（一种基础设施即代码服务）来为我们创建 DynamoDB。我们还定义了一些表属性，比如用于在 AWS 中标识该表的名称 `shing_catdex`。由于 DynamoDB 的设计，数据被分区到多个物理存储单元中。因此，你必须为每个项目定义一个唯一的分区键，以便它们能被正确分区。我们定义了一个名为 `name` 的属性，并使用 `KeySchema` 将其标记为分区键。最后，我们预配置了表的期望吞吐量。由于这只是一个演示数据库，我们将读写容量都设置为 1 以最小化成本。

> **注意**
>
> CloudFormation 是一种基础设施即代码服务。它允许你以 JSON 或 YAML 格式的模板声明你需要的 AWS 资源（即你的基础设施）。CloudFormation 将代表你创建、更新或删除资源，以匹配声明的模板。这使你无需在 AWS 控制台上点击数百个按钮即可管理复杂的基础设施。你还可以在你的基础设施配置上利用所有编码最佳实践，如版本控制和代码审查。

默认情况下，lambda 函数没有使用 DynamoDB 的权限。你需要使用 AWS 身份与访问管理（IAM）显式地授予此权限。因此，在 `provider` 部分，我们添加了一个 `iamRoleStatement`，它授予 lambda 函数在 `CatdexTable` 上执行 `dynamodb::Scan` 操作的权限。现在你可以运行 `npx serverless deploy`，Serverless 将在你的 AWS 账户中创建 DynamoDB。

为了从代码中访问 DynamoDB，我们需要使用 Rusoto^(⁸¹) AWS SDK。由于 AWS 拥有超过 175 项服务^(⁸²)，Rusoto 为每项服务提供了一个单独的 crate。因此，我们需要将 `rusoto_core` 和 `rusoto_dynamodb` crate 添加到我们的 `cats` crate 中。你可以通过以下方式实现：

```
cd cats
cargo add rusoto_core rusoto_dynamodb
```

一旦依赖项准备就绪，我们终于可以为 `cats/src/main.rs` 编写代码了，如列表 5-5 所示。

### `/cats` API 的代码

```
use lambda_http::http::{Response, StatusCode};
use lambda_http::{
handler, lambda, Context, IntoResponse, Request,
};
use rusoto_core::Region;
use rusoto_dynamodb::{DynamoDb, DynamoDbClient, ScanInput};
use serde_json::json;
use std::collections::HashMap;
type Error = Box;
#[tokio::main]
async fn main() -> Result {
lambda::run(handler(cats)).await?;
Ok(())
}
async fn cats(
_: Request,
_: Context,
) -> Result {
let client = DynamoDbClient::new(Region::EuCentral1);
let scan_input = ScanInput {
table_name: "shing_catdex".to_string(),
limit: Some(100),
..Default::default()
};
let response = match client.scan(scan_input).await {
Ok(output) => match output.items {
Some(items) => json!(items
.into_iter()
.map(|item| item
.into_iter()
.map(|(k, v)| (k, v.s.unwrap()))
.collect())
.collect::>>())
.into_response(),
None => Response::builder()
.status(StatusCode::NOT_FOUND)
.body("No cat yet".into())
.expect("Failed to render response"),
},
Err(error) => Response::builder()
.status(StatusCode::INTERNAL_SERVER_ERROR)
.body(format!("{:?}", error).into())
.expect("Failed to render response"),
};
Ok(response)
}
```

`main()` 函数简单地调用 `lambda::run(handler(cats))` 并等待其结果。`cats` 函数才是核心所在。在 `cats` 函数中，我们首先创建一个由 Rusoto 提供的 `DynamoDBClient`。我们想使用 `client.scan()` 来获取猫咪列表。因为 `scan` 操作允许你过滤结果，所以我们需要将这些筛选条件指定为 `ScanInput`，并将其传递给 `client.scan()`。我们的 `ScanInput` 指定了所需的 `table_name` 以及 `limit` 为 `100`，因此我们最多获取 100 只猫咪。对于 `ScanInput` 中的其他可选字段，我们直接使用默认值。

> **注意**
>
> DynamoDB 支持两种主要的查询数据方式：`query` 和 `scan`。进行 `query` 时，你需要指定分区键，这样 DynamoDB 就能直接找到该项目。而 `scan` 则需扫描整个表。你可以指定筛选条件来进一步细化结果。
>
> `scan` 的速度明显慢于 `query`，但在事先不知道分区键的情况下非常有用。如果你已经知道要查找的分区键，请始终使用 `query` 而不是 `scan`。

然后，我们调用 `client.scan()` 并等待其结果。我们使用 `match` 块来处理可能的错误。如果扫描结果是 `Err`，则说明发生了意外情况。我们使用 `Response::builder()` 来构造一个 `500 Internal Server Error` 响应。

如果扫描返回 `Ok`，那么我们可以查看输出（类型为 `ScanOutput`）的 `items` 字段中是否包含内容。如果没有内容，我们返回 `404 Not Found`。如果有一些项目，我们需要在返回它们之前转换其格式。`items` 字段的结构如下：

```
[
{
image_path: {
s: Some("/image/persian.png")
// ...
},
"name":{
s: Some("Persian")
// ...
}
}
]
```

通过一系列 `map` 和 `collect` 操作，我们可以将其转换为：

```
[
{
"image_path": "/image/persian.png",
"name": "Persian"
}
]
```

最后，我们使用 `json!()` 将其转换为 JSON（`serde_json::value::Value`）。由于 `lambda_http` crate 为 `Value` 实现了 `IntoResponse` trait，我们可以通过调用 `into_response()` 轻松将其转换为 HTTP 响应。

要测试新的 API，运行 `npx serverless deploy`。在日志末尾，你会看到新 API 的 URL：

```
$ npx serverless deploy
Serverless: Building Rust hello func...
Serverless: Running containerized build
// ...
Serverless: Packaging service...
Serverless: Creating Stack...
Serverless: Checking Stack create progress...
........
Serverless: Stack create finished...
Serverless: Uploading CloudFormation file to S3...
Serverless: Uploading artifacts...
Serverless: Uploading service hello.zip file to S3 (1001.3 KB)...
Serverless: Validating template...
Serverless: Updating Stack...
Serverless: Checking Stack update progress...
...........................
Serverless: Stack update finished...
Service Information service: serverless-catdex stage: dev
region: eu-central-1
stack: serverless-catdex-dev resources: 10
api keys:
None
endpoints:
GET - https://abc0123def.execute-api.eu-central-1.amazonaws.com/dev/cats
functions:
hello: serverless-catdex-dev-hello
layers:
None
```

你可以使用 `curl` 进行测试：

```
curl https://abc0123def.execute-api.eu-central-1.amazonaws.com/dev/cats
```

但目前数据库中没有任何数据，所以你应该会看到它返回一个空对象。

### 构建上传 API

让我们构建一个 `POST /cat` API，以便创建新猫咪并上传新图片。由于 `hello` lambda 函数已无用途，将其文件夹删除（`rm -rf hello`），并从根目录的 `Cargo.toml` 和 `serverless.yml` 中移除相关配置。

要为这个新 API 创建新的 lambda 函数，只需使用 `cp -r cats cat_post` 复制 `cats` API。然后在以下几个地方更改或添加 `cat_post` 名称：

*   根目录 `Cargo.toml` (`Cargo.toml`)：
    ```toml
    [workspace]
    members = ["cats", "cat_post"]
    ```

*   `serverless.yml`：
    ```yaml
    # ...
    functions:
      cats:
        handler: cats
        events:
          - http:
              path: /cats
              method: get
      cat_post:
        handler: cat_post
        events:
          - http:
              path: /cat
              method: post
    ```

*   `cats_post/Cargo.toml`：
    ```toml
    [package]
    name = "cat_post"
    # ...
    ```

在这个新 API 中，我们需要向 DynamoDB 写入数据，因此需要在 `serverless.yml` 的 IAM 角色中添加 `dynamodb:PutItem` 权限：

```yaml
provider:
  # ...
  iamRoleStatements:
    - Effect: "Allow"
      Action:
        - "dynamodb:Scan"
        - "dynamodb:PutItem"
      Resource:
        Fn::Join:
          - ""
          - - "arn:aws:dynamodb:*:*:table/"
            - "Ref": "CatdexTable"
```

添加新权限后，我们就可以在 `cat_post/src/main.rs` 中编写代码（代码清单 5-6）。新代码使用了 `serde` 和 `serde_json` 库进行 JSON 序列化/反序列化，因此记得在 `cat_post` 文件夹中运行 `cargo add serde serde json`。

```rust
use lambda_http::http::{Response, StatusCode};
use lambda_http::{
    handler, lambda, Context, IntoResponse, Request, RequestExt,
};
use rusoto_core::Region;
use rusoto_dynamodb::{
    AttributeValue, DynamoDb, DynamoDbClient, PutItemInput,
};
use serde::Deserialize;
use serde_json::json;
use std::collections::HashMap;

type Error = Box<dyn std::error::Error + Send + Sync + 'static>;

#[derive(Deserialize)]
struct RequestBody {
    name: String,
}

#[tokio::main]
async fn main() -> Result<(), Error> {
    lambda::run(handler(cat_post)).await?;
    Ok(())
}

async fn cat_post(
    request: Request,
    _: Context,
) -> Result<impl IntoResponse, Error> {
    let body: RequestBody = match request.payload() {
        Ok(Some(body)) => body,
        _ => {
            return Ok(Response::builder()
                .status(StatusCode::BAD_REQUEST)
                .body("Invalid payload".into())
                .expect("Failed to render response"))
        }
    };

    let client = DynamoDbClient::new(Region::EuCentral1);
    let mut new_cat = HashMap::new();
    new_cat.insert(
        "name".to_string(),
        AttributeValue {
            s: Some(body.name.clone()),
            ..Default::default()
        },
    );

    let put_item_input = PutItemInput {
        table_name: "shing_catdex".to_string(),
        item: new_cat,
        ..Default::default()
    };

    match client.put_item(put_item_input).await {
        Ok(_)=> (),
        _ => {
            return Ok(Response::builder()
                .status(StatusCode::INTERNAL_SERVER_ERROR)
                .body("Something went wrong when writing to the database".into())
                .expect("Failed to render response"))
        }
    }

    Ok(json!(format!("created cat {}", body.name))
        .into_response())
}
```

**代码清单 5-6: `POST /cat` API 代码**

目前 `cat_post()` 函数执行以下操作：

1.  提取请求体（即 `payload`）以获取猫咪名称。

2.  创建 DynamoDB 客户端。

3.  创建 `PutItemInput`，当传递给 `client.put_item()` 时，将在数据库中创建新猫咪条目。

4.  调用 `client.put_item()` 创建 DynamoDB 项目。

在上一章的示例中，我们通过 API 上传了猫咪图片。然而，API Gateway 的 payload 大小限制为 10MB，因此图片必须小于该值。为克服此限制，我们将使用 S3 预签名 URL，稍后会详细讨论。目前，本示例不包含文件上传部分。

注意，`cat_post()` 函数现在接收 `Request` 类型的事件（第一个参数）；这是由 `lambda_http` 库提供的。你可以调用 `request.payload()` 获取请求体。我们期望请求体格式如下：

```json
{
  "name": "Persian"
}
```

因此，我们定义了一个`RequestBody`结构体，它继承了`serde::Deserialize` trait，告知 Rust 如何反序列化。当我们调用`request.payload()`时，如果返回值是`Some(RequestBody)`，则可将其赋值给变量`body`。

接着，我们创建 DynamoDB 客户端并准备`PutItemInput`。`PutItemInput`需要表名和新的项目（作为`HashMap`）。因此，我们使用`body`中指定的猫咪名称作为新猫咪的名字。对于每个可能失败的地方（例如解析 payload 或调用`put_item()`），我们使用`match`来处理错误并返回适当的 HTTP 响应。

## 使用 S3 预签名 URL 上传图片

如前所述，API Gateway 的请求大小限制为 10MB，因此无法上传大于此限制的图片文件。为克服此限制，我们可以使用 S3 预签名`PUT` URL。你可以使用 AWS API 将文件上传到 S3，但由于 S3 存储桶默认是私有的，你需要提供有效凭证，以便 AWS 验证你的身份并检查你是否拥有对存储桶的适当访问权限。然而，在前端页面安全存储 AWS 凭证是不可行的。预签名 URL 可以解决此问题。预签名 URL 允许任何人在限定时间内上传文件到预定义的 S3 位置，而无需提供 AWS 凭证。创建预签名 URL 时，需要提供你的 AWS 凭证，因此使用该 URL 的用户将获得与用于签名的凭证相同的权限。预签名 URL 的生成在后端（即 lambda 函数中）完成，因此凭证永远不会暴露给前端。

在我们的用例中，可以让前端调用`POST /cat`端点，在 DynamoDB 中创建猫咪条目。然后，`POST /cat`API 需要生成一个预签名 URL 并返回给前端。随后前端使用此预签名 URL 直接将猫咪图片上传到 S3。图 5-7 展示了此流程的时序图。由于这是一个演示，图片随后将通过 S3 内置的服务器直接提供。但在生产环境中，你可能希望先将文件上传到单独的存储桶，再对图片进行安全处理，最后将其放入提供静态文件的存储桶。

![../images/485175_1_En_5_Chapter/485175_1_En_5_Fig7_HTML.png](img/485175_1_En_5_Fig7_HTML.png)
图 5-7：使用预签名 URL 添加新猫咪的时序图

这种方法相比通过 API Gateway 和 Lambda 上传有几个优势。首先，S3 允许上传高达 5GB 的文件。其次，我们节省了通过 API Gateway 的带宽，同时也节省了 lambda 中的处理时间和内存使用，从而可能节省一些成本。

为了能够生成预签名 URL，我们需要通过运行`cargo add rusoto_s3 rusoto_credentials`来添加`rusoto_s3`和`rusoto_credentials`库。然后，我们需要在`serverless.yml`中创建一个 S3 存储桶：

```
# ...
resources:
Resources:
CatdexTable:
# ...
FrontendBucket:
Type: AWS::S3::Bucket
Properties:
BucketName: shing-catdex-frontend
AccessControl: Private
```

提示：S3 存储桶名称必须在全球范围内唯一，甚至跨账户也不能重复。因此你需要选择一个不同的存储桶名称，例如`your-name-catdex-frontend`。

由于预签名 URL 将获得与创建它的 AWS 角色相同的权限，我们需要在 IAM 角色中添加`PutObject`权限，以便预签名 URL 可以上传文件。按如下方式修改`serverless.yml`中的 IAM 角色：

```
iamRoleStatements:
- Effect: "Allow"
Action:
- "dynamodb:Scan"
- "dynamodb:PutItem"
Resource:
Fn::Join:
- ""
- - "arn:aws:dynamodb:*:*:table/"
- "Ref": "CatdexTable"
- Effect: "Allow"
Action:
- "s3:PutObject"
- "s3:PutObjectAcl"
Resource:
Fn::Join:
- ""
- - "arn:aws:s3:::"
- "Ref": "FrontendBucket"
- "/*"
```

如你所见，我们添加了一个`Allow`块，授予对 S3 存储桶中所有内容的`s3:PutObject`和`s3:PutObjectAcl`权限。现在，让我们在`cat_post/src/main.rs`中添加一些代码，以便生成预签名 URL（代码清单 5-7）。

## 生成预签名 URL

```rust
use lambda_http::http::{HeaderValue, Response, StatusCode};
use lambda_http::{
handler, lambda, Context, IntoResponse, Request, RequestExt,
};
use rusoto_core::Region;
use rusoto_credential::{
ChainProvider, ProvideAwsCredentials
};
use rusoto_dynamodb::{
AttributeValue, DynamoDb, DynamoDbClient, PutItemInput,
};
use rusoto_s3::util::PreSignedRequest;
use rusoto_s3::PutObjectRequest;
use serde::Deserialize;
use serde_json::json;
use std::collections::HashMap;
type Error = Box;
#[derive(Deserialize)]
struct RequestBody {
name: String,
}
#[tokio::main]
async fn main() -> Result {
lambda::run(handler(cat_post)).await?;
Ok(())
}
async fn cat_post(
request: Request,
_: Context,
) -> Result {
let body: RequestBody = match request.payload() {
Ok(Some(body)) => body,
_ => {
return Ok(
// ... 生成错误请求响应
);
}
};
let client = DynamoDbClient::new(Region::EuCentral1);
let mut new_cat = HashMap::new();
new_cat.insert(
"name".to_string(),
AttributeValue {
s: Some(body.name.clone()),
..Default::default()
},
);
let image_path = format!("image/{}.jpg", &body.name);
new_cat.insert(
"image_path".to_string(),
AttributeValue {
s: Some(image_path.clone()),
..Default::default()
},
);
let put_item_input = PutItemInput {
table_name: "shing_catdex".to_string(),
item: new_cat,
..Default::default()
};
match client.put_item(put_item_input).await {
Ok(_) => (),
_ => {
return Ok(
// ... 生成内部服务器错误响应
);
}
};
let credentials =
ChainProvider::new().credentials().await.unwrap();
let put_request = PutObjectRequest {
bucket: "shing-catdex-frontend".to_string(),
key: image_path,
content_type: Some("image/jpeg".to_string()),
..Default::default()
};
let presigned_url = put_request.get_presigned_url(
&Region::EuCentral1,
&credentials,
&Default::default(),
);
let mut response =
json!({ "upload_url": presigned_url }).into_response();
Ok(response)
}
```

我们做的第一件事是在将要插入数据库的 `new_cat` 中添加一个 `image_path`。`image_path` 被硬编码为 `image/<cat_name>.jpg`^(⁸⁶)。稍后生成预签名 URL 时，这个名称将被固定，因此无论用户上传什么文件，在 S3 中它都会被重命名为 `image/<cat_name>.jpg`。
要创建预签名 URL，我们首先需要创建一个 `PutObjectRequest`。`PutObjectRequest` 代表一次向 S3 上传文件的尝试。我们可以通过调用 `PutObjectRequest` 上的 `.get_presigned_url()` 方法获取预签名 URL。我们需要向 `.get_presigned_url()` 提供 AWS 凭证。任何使用此 URL 的人将获得与用于签署它的凭证相同的权限。因此，我们使用 `rusoto_credentials::ChainProvider` 获取 lambda 的执行角色凭证。使用这些凭证，用户将获得我们在 `serverless.yml` 文件中定义的 `s3::PutObject` 权限。然后我们将该 URL 添加到响应体中，以便前端能够接收它。
**注意：** `ChainProvider` 会按照优先级顺序尝试从多个来源查找 AWS 凭证。例如，通过查找 `AWS_ACCESS_KEY_ID` 和 `AWS_SECRET_ACCESS_KEY_ID` 环境变量，或 AWS 凭证文件，或 EC2 中的 IAM 实例配置文件。Lambda 运行时会默认向 lambda 提供 `AWS_ACCESS_KEY_ID` 和 `AWS_SECRET_ACCESS_KEY` 环境变量（用于 lambda 的执行角色），因此 `ChainProvider` 可以获取这些凭证。
你可以使用 `npx serverless deploy` 部署到 AWS。如果你使用 `curl` 调用该 API，你应该会在响应体中收到预签名 URL：

```bash
$ curl --header "Content-Type: application/json" \
--request POST \
--data '{"name": "Persian"}' \
https://abc0123def.execute-api.eu-central-1.amazonaws.com/dev/cat
{
"upload_url":"https://s3.eu-central-1.amazonaws.com/shing-catdex-frontend/image/Persian.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-credentials=...&X-Amz-Date=20200819T095109Z&X-Amz-Expires=3600&X-Amz-Security-Token=...&X-Amz-Signature=...&X-Amz-SignedHeaders=host"
}
```

你可以使用此 URL 上传文件，如下所示：

```bash
$ curl –X PUT –T persian.jpg –L –v "https://s3.eu-central-1.amazonaws.com/shing-catdex-frontend/image/Persian.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-credentials=...&X-Amz-Date=20200819T095109Z&X-Amz-Expires=3600&X-Amz-Security-Token=...&X-Amz-Signature=...&X-Amz-SignedHeaders=host"
```

这会从本地机器上传一个名为 `persian.jpg` 的文件。像 `X-Amz-credentials` 和 `Amx-Security-Token` 这样的字段被省略了，因为它们在你每次生成新 URL 时都会发生变化。

## 添加前端
现在 API 已经就绪，我们也可以在 AWS 上提供 HTML、JavaScript 和 CSS 服务了。我们可以将文件上传到 S3 存储桶，并在该存储桶上启用“静态网站托管”功能。为了实现自动化，我们将使用 `serverless-finch` 插件。该插件能为我们上传文件，并进行所有必要的配置以启用静态网站托管。
要安装此插件，请运行 `npm install --save serverless-finch`。安装插件后，将 `serverless.yml` 修改为清单 5-8 所示，这样插件就会使用我们之前创建的 `shing-catdex-frontend` S3 存储桶来提供静态文件。

# 服务器配置

```yaml
# ...
plugins:
- serverless-rust
- serverless-finch
resources:
Resources:
# ...
FrontendBucket:
Type: AWS::S3::Bucket
Properties:
BucketName: shing-catdex-frontend # 将此更改为 your-name-catdex-frontend
AccessControl: Private
custom:
client:
bucketName: shing-catdex-frontend
```

默认情况下，`serverless-finch` 插件会在 `client/dist` 文件夹中查找文件并上传到 S3。因此，我们需要使用 `mkdir -p client/dist` 创建该文件夹。然后在该文件夹中创建以下文件：
- `index.html`：猫咪概览页面（清单 5-9）
- `css/index.css`：`index.html` 的 CSS 样式表（清单 5-10）
- `add.html`：添加新猫咪的表单（清单 5-11）

## 前端文件准备

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Catdex</title>
    <link rel="stylesheet" href="css/index.css">
</head>
<body>
    <h1>Catdex</h1>
    <a href="add.html">添加新猫咪</a>
    <div id="cats">
        <p>暂无猫咪</p>
    </div>
    <script>
        document.addEventListener("DOMContentLoaded", () => {
            fetch('https://abc0123def.execute-api.eu-central-1.amazonaws.com/dev/cats')
            .then((response) => response.json())
            .then((cats) => {
                document.getElementById("cats").innerText = "" // 清除“暂无猫咪”
                for (cat of cats) {
                    const catElement = document.createElement("article")
                    catElement.classList.add("cat")
                    const catTitle = document.createElement("h3")
                    const catLink = document.createElement("a")
                    catLink.innerText = cat.name
                    catLink.href = `/cat.html?id=${cat.id}`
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

```css
.cats {
    display: flex;
}
.cat {
    border: 1px solid grey;
    min-width: 200px;
    min-height:  350px;
    margin: 5px;
    padding: 5px;
    text-align: center;
}
.cat > img {
    width: 190px;
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>添加新猫咪</title>
</head>
<body>
    <h1>Catdex</h1>
    <a href="index.html">返回首页</a>
    <h2>添加新猫咪</h2>
    <form onsubmit="submitForm(event)">
        <label for="name">名称：</label>
        <input type="text" id="name" required>
        <br>
        <label for="image">图片：</label>
        <input type="file" id="image" accept="image/*" required>
        <br>
        <button type="submit">提交</button>
    </form>
    <script>
        async function submitForm(e) {
            e.preventDefault()
            const cat_name = document.getElementById('name').value
            const cat_post_response = await fetch(
                'https://abc0123def.execute-api.eu-central-1.amazonaws.com/dev/cat',
                {
                    method: 'POST',
                    mode: 'cors',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({ name: cat_name })
                }
            )
            const image_upload_url = (await cat_post_response.json()).upload_url
            const image = document.getElementById("image").files[0]
            const image_upload_response = await fetch(image_upload_url,
                {
                    method: 'PUT',
                    body: image,
                }
            )
            if (image_upload_response.status === 200) {
                alert("成功")
            } else {
                alert("失败")
            }
            return false
        }
    </script>
</body>
</html>
```

`index.html` 和 `index.css` 文件与前面章节中的文件基本相同。`add.html` 文件的逻辑与之前略有不同。我们不只是调用 `POST /cat` API，还进行了第二次 `PUT` 调用来更新图片。

## 部署与调试

现在你可以运行 `npx serverless client deploy` 将这些静态文件上传到 S3。部署完成后，你应该能在日志输出中看到 URL：

```
$ npx serverless client deploy
Serverless: 本次部署将：
Serverless: - 将 'client/dist' 中的所有文件上传到存储桶 'shing-catdex-frontend'
# ...
Serverless: 成功！您的网站应可通过以下地址访问：
http://shing-catdex-frontend.s3-website.eu-central-1.amazonaws.com/
```

然而，如果你现在打开网站，你会注意到 API 调用失败了。这是由于**同源策略**（same-origin policy）导致的。根据该策略，我们的网页无法访问不同源（即 URI 方案、主机名和端口的组合）下的 API。因为网页是通过 `http://shing-catdex-frontend.s3-website.eu-central-1.amazonaws.com/` 提供的，而 API 位于 `https://abc0123def.execute-api.eu-central-1.amazonaws.com/`，所以同源策略会阻止 API 调用。同源策略是一种安全功能，可以阻止多种类型的攻击。

由于我们同时控制前端和后端 API，我们可以使用**跨域资源共享**（CORS）来克服这一限制。在我们的后端 API 上启用 CORS，可以允许来自不同源的前端进行访问。

### 跨域资源共享配置

要启用 CORS，首先我们需要在 `serverless.yml` 中为所有 API 端点添加 `cors: true`：

```yaml
# ...
functions:
  cats:
    handler: cats
    events:
      - http:
          path: /cats
          method: get
          cors: true
  cat_post:
    handler: cat_post
    events:
      - http:
          path: /cat
          method: post
          cors: true
```

其次，两个 API 都需要响应一个 `Access-Control-Allow-Origin` 头。该头指定允许访问的源。为简单起见，我们指定 `Access-Control-Allow-Origin: *`，这允许所有源访问。当然，这并不十分安全。如果你正在运行生产工作负载，请始终明确指定确切的主机。

要将此头添加到 API，我们可以修改 `cats/src/main.rs` 文件，如清单 5-12 所示。

```rust
use lambda_http::http::{HeaderValue, Response, StatusCode};
// ...
#[tokio::main]
async fn main() -> Result<(), lambda_http::Error> {
    lambda::run(handler(cats)).await?;
    Ok(())
}

async fn cats(
    _: Request,
    _: Context,
) -> Result<Response<String>, lambda_http::Error> {
    // ...
    let mut response = match client.scan(scan_input).await {
        // ...
    };
    response.headers_mut().insert(
        "Access-Control-Allow-Origin",
        HeaderValue::from_static("*"),
    );
    Ok(response)
}
```

对 `cat_post/src/main.rs` 进行类似的修改，如清单 5-13 所示。

```
use lambda_http::http::{HeaderValue, Response, StatusCode};
// ...
#[tokio::main]
async fn main() -> Result {
lambda::run(handler(cat_post)).await?;
Ok(())
}
async fn cat_post(
request: Request,
_: Context,
) -> Result {
// ...
let mut response =
json!({ "upload_url": presigned_url }).into_response();
response.headers_mut().insert(
"Access-Control-Allow-Origin",
HeaderValue::from_static("*"),
);
Ok(response)
}
```

最后，`serverless-fchein` 设置的默认 CORS 配置有一个小问题。它允许来自 `https://*.amazonaws.com` 的 `PUT` 请求，但我们的前端是通过 `HTTP`（而非 `HTTPS`）提供的。因此，你需要使用 AWS 控制台手动重新配置 CORS 设置：

1. 打开 AWS 控制台。

2. 转到 S3。

3. 点击 `shing-catdex-frontend` 存储桶。

4. 转到“权限”选项卡，然后点击“CORS 配置”。

5. 将 `https://*.amazonaws.com` 更改为 `http://*.amazonaws.com`（清单 5-14）。

```
http://*.amazonaws.com
PUT
POST
DELETE

*

*
GET

*
```

因为 `serverless-fchein` 默认会覆盖你的 CORS 配置，所以你需要使用一个额外的标志 `--no-cors-change` 来进行部署。另外，`serverless-fchein` 在部署过程中会删除存储桶中的所有文件，因此所有已上传的猫咪图片都会丢失。你可以使用 `--no-delete-contents` 标志告诉 `serverless-fchein` 保留这些文件。因此，现在部署前端的命令变为：

```
npx serverless client deploy --no-delete-contents --no-cors-change
```

现在，如果你运行 `npx serverless deploy` 和 `npx serverless client deploy --no-delete-con--no-cors-change` 命令，catdex 网站应该可以像前几章中的网站一样正常工作。

## 其他替代方案

在前三大云服务提供商（AWS、Google Cloud Platform 和 Microsoft Azure）中，正如我们在本章所介绍的，只有 AWS 对 Rust 提供了实验性支持。有一个非官方的、由社区驱动的 Azure SDK for Rust^(⁸⁷)。此外，也有人尝试在 Azure Function 中运行 Rust^(⁸⁸)，但这些同样是官方之外的尝试。

脚注 1 2 3 4 5 6 7 8 9 10 11 12 13 14