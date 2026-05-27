# 4. 使用 WebSocket 进行实时聊天

到目前为止，我们已经讨论了如何向 `HTTP` 端点发送请求并获取响应。然而，在这种架构下，只有客户端（即浏览器）可以发起通信。如果服务器想要通知客户端更新信息怎么办？客户端和服务器需要具备什么条件才能彼此实时发送消息？在本章中，我们将介绍另一种名为 `WebSocket` 的协议，它提供了基于 `TCP` 的全双工通信。

## WebSocket 简介

在传统的 `HTTP` 模型中，客户端（例如网页浏览器）必须发起请求，然后服务器处理该请求并返回响应。这种方式对传统网站（本质上就是文档集合）来说效果很好。然而，随着 `Web` 应用变得越来越具有交互性，人们希望能够从服务器向客户端推送数据。

一种简单的解决方案称为*轮询*。客户端会定期向服务器发送请求，以查看是否有更新。这种方法的缺点非常明显：大多数情况下，服务器并没有更新，因此我们发送大量请求，却只获得极少的有用数据，从而浪费了带宽。这还可能给服务器带来压力。

另一种能实现相同效果但开销更低的方法是*长轮询*。当客户端向服务器发送 `HTTP` 请求时，服务器会保持连接打开状态，直到有数据需要发送回去。这与传统轮询不同，传统轮询在无数据可用时，服务器会立即响应。一旦客户端收到响应，它会立即发送另一个请求来轮询下一条信息。长轮询减少了轮询的大量开销，但现在服务器需要额外负责跟踪多个打开的连接。它也无法很好地与负载均衡器配合使用。为了使长轮询生效，负载均衡器通常必须使用“粘性会话”策略，这比其他负载均衡策略更难管理。

除了这些在典型 `HTTP` 请求之上的变通方法外，`HTML5` 规范还提供了一种名为*服务器发送事件*（`SSE`）的技术。客户端使用 `EventSource` `Web API` 连接到服务器。连接建立后，服务器可以向客户端发送事件，客户端可以像处理其他 `DOM` 事件一样处理它们。由于这种方法具有明确的标准，并且有许多相关的库，其代码通常比长轮询方法更直接、更易读。然而，数据只能单向传输（从服务器到客户端），这限制了其使用场景。

您可以在图 4-1 至 4-3 中看到轮询、长轮询和 `SSE` 的对比。

接下来就是 `WebSocket`^(⁶¹)，这是本章将要讨论的协议。`WebSocket` 通过 `TCP` 连接提供全双工通信（即双向通信，消息可以同时发送）。客户端使用包含 `HTTP` 升级头部的 `HTTP` `GET` 请求向服务器发起握手。一旦服务器响应了握手，双方就从 `HTTP` 升级到 `WebSocket` 协议。握手成功且 `TCP` 连接建立后，客户端或服务器可以随时开始发送消息。您可以在 `MDN` 上找到关于握手过程和消息格式的深入解释：[`https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers`](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers)。

与我们之前解释的方法相比，`WebSocket` 有许多优点：

*   它支持实时^(⁶²)双向通信。

*   它在带宽方面的开销显著降低。

![../images/485175_1_En_4_Chapter/485175_1_En_4_Fig3_HTML.jpg](img/485175_1_En_4_Fig3_HTML.jpg)
图 4-3 SSE

![../images/485175_1_En_4_Chapter/485175_1_En_4_Fig2_HTML.jpg](img/485175_1_En_4_Fig2_HTML.jpg)
图 4-2 长轮询

![../images/485175_1_En_4_Chapter/485175_1_En_4_Fig1_HTML.jpg](img/485175_1_En_4_Fig1_HTML.jpg)
图 4-1 轮询

*   它工作在 `80` 和 `443` 端口上，这些是默认的 `HTTP` 和 `HTTPS` 端口。因此，它更容易穿透防火墙和负载均衡器。

*   它有标准（`IETF RFC 6455` 和 `RFC 7936`）。

*   它有一个 `W3C` 标准的 `Web API`（`WebSocket`），这使得使用纯 `JavaScript` 实现客户端变得容易。

## 你将构建什么？

`WebSocket` 的全双工特性解锁了许多在传统客户端/服务器 `HTTP` 模型中无法实现的用例。你将学习如何使用 `WebSocket` 构建各种应用程序。

首先，你将构建一个回显服务器。*回显服务器*会原样返回它从客户端收到的任何内容。这是一个理想的起点，因为回显服务器非常简单，并且演示了三个关键操作：握手、从客户端向服务器发送消息、以及从服务器向客户端发送消息。你将构建两个客户端来与服务器交互，一个使用 `HTML` + `JavaScript`，另一个使用 `Rust`。

但是，回显也可以在传统的 `HTTP` 客户端/服务器模型中完成。因此，你将构建一个服务器可以向客户端发送通知的应用程序。你将构建一个 `WebSocket` 服务器，每秒向所有连接的客户端发送一条“喵！”消息。有时客户端会变得无响应；例如，客户端程序可能挂起。在这种情况下，服务器可能希望主动断开客户端以节省带宽并清理连接。你将使用 `WebSocket` 的 `ping`/`pong` 控制帧构建一个健康检查系统，以检测僵死的客户端并断开其连接。

最后，你将通过构建一个聊天服务器来体验 `WebSocket` 的全部潜力。这个聊天服务器将有一个 `HTML` 前端，允许多个用户在共享聊天室中发送和接收文本消息。你还会扩展聊天服务器，使其能够显示用户的昵称和消息发送的时间。为了发送这些额外信息，客户端和服务器都需要处理 `JSON` 格式的结构化数据。

`WebSocket` 协议有许多 `Rust` 实现。你将使用 `ws-rs`^(⁶³) `crate`，它简单但功能强大。还有许多其他的 `crate`，范围从原始协议实现到功能完备的 `Web` 框架。这些将在本章后面的“其他替代方案”部分讨论。

## WebSocket 回声服务器

我们从构建一个 `WebSocket` 回声服务器开始。这个服务器会原样返回客户端发送的任何消息。在深入实现服务器之前，我们先来看看客户端代码。虽然理论上可以用任何语言构建客户端，但我们首先要创建一个 `HTML` 和 `JavaScript` 客户端。首先，创建 `client/index.html` 文件，如代码清单 4-1 所示。`client/index.html` 文件只是一个简单的包装器，用于运行名为 `client/index.js` 的 `JavaScript` 文件（代码清单 4-2）。

```javascript
const ws = new WebSocket("ws://127.0.0.1:8080")
ws.addEventListener("open", function (event) {
console.log("Sending message to server: Meow!")
ws.send("Meow!")
})
ws.addEventListener("message", function (event) {
console.log("Message from server:", event.data)
})
```

代码清单 4-2 JavaScript WebSocket 客户端

```html
Echo client
```

代码清单 4-1 HTML 客户端

这个 `JavaScript` 文件中有几点值得注意。首先，通过创建 `WebSocket` 对象来连接 `WebSocket` 服务器。传给 `WebSocket` 构造函数的参数是服务器的 `URL`。该 `URL` 使用的是 `ws://` 协议，而非常用的 `http://`。还有一个与 `https://` 对应的协议称为 `WebSocket Secure`，即 `wss://`。为了便于开发，我们将在本地计算机上（使用 `127.0.0.1` 回环 `IP`）并通过特定端口 `8080` 运行服务器。

创建 `WebSocket` 对象后，可以为其附加事件处理程序。共有四种事件类型：

- `open`：连接已建立

- `message`：收到来自服务器的消息

- `error`：发生错误

- `close`：连接已关闭

在这个简单的示例中，可以在 `open` 事件处理程序中发送消息。当 `WebSocket` 建立连接后，它会调用 `open` 处理程序，并通过 `ws.send()` 发送一条消息。消息是一个简单的字符串 `"Meow!"`。

服务器收到消息并返回后，传入的消息会触发 `message` 事件。我们可以设置第二个事件处理程序，用 `console.log()` 打印出服务器的响应（存储在 `event.data` 中）。

现在你已经了解了客户端如何与服务器交互，那么应该如何编写 `Rust` 服务器来实际处理请求呢？首先，在命令行中运行 `cargo new echo-server` 创建一个二进制 `Rust` 项目。然后在 `Cargo.toml` 文件中添加 `ws` `crate`（代码清单 4-3）。

```toml
[package]
name = "echo-server"
edition = "2018"
[dependencies]
ws = "0.9.1"
```

代码清单 4-3 Cargo.toml

声明依赖后，打开 `src/main.rs` 文件并添加代码清单 4-4 中的代码。

```
extern crate ws;
fn main() {
ws::listen("127.0.0.1:8080", |out| {
move |msg| {
println!("Received message: {}", msg);
out.send(msg)
}
})
.unwrap()
}
```

> **注意**
>
> 本章的示例大多只包含一个 `src/main.rs` 文件。如果你在跟着操作，可以直接替换每个示例的 `src/main.rs` 文件。但在示例代码仓库中，所有这些示例文件都放在 `examples` 文件夹中，以便它们共存。要运行特定示例，请执行 `cargo run --example <示例名称>`。例如，回声服务器示例可以通过运行 `cargo run --example echo_server` 来执行。我们在脚注中提供了运行每个示例所需的命令。

这段代码的意图非常明确：

- 启动一个 TCP 服务器，监听地址 `127.0.0.1:8080`。
- 每当收到客户端的消息（`msg`）时，使用 `out.send()` 将其返回。

但你可能对这两层闭包感到困惑。为什么我们需要一个外层闭包和一个带有 `move` 的内层闭包？为此，你需要了解 `ws-rs` 的工作原理。

为了让 `ws-rs` 能够在单个线程上处理超过 10 万个连接，它像 Actix 一样使用异步 I/O。它使用了 `mio`，这是一个属于 Tokio 项目的底层 IO 库。外层闭包实现了 `Factory` trait。当 TCP 连接建立时，`ws-rs` 会创建一个请求处理程序（即内层闭包），该处理程序实现了 `Handler` trait 来处理这个请求。外层闭包中的 `out` 参数类型为 `Sender`。它提供了一个 `send()` 函数，用于发送响应。

`Handler` trait 定义了多种函数来处理 WebSocket 事件。以下是一些例子：

- `on_open()`：WebSocket 连接已打开
- `on_message()`：收到来自客户端的消息
- `on_error()`：发生错误
- `on_close()`：WebSocket 连接已关闭

`ws-rs` 在类型 `Fn(Message) -> Result<()>` 上实现了 `Handler`，因此我们可以将闭包用作 `Handler`。该闭包将作为 `on_message()` 使用，因为它在大多数情况下是最常用的方法。因此，内层闭包 `move |msg| { ... }` 就是 `Handler`。它接收一个 `Message`（`msg` 参数），并通过 `out.send(msg)` 返回消息。由于多个客户端可以连接到服务器并多次调用 `Factory`，`Handler` 需要获得它所用变量的所有权。这就是为什么我们需要为 `Handler` 闭包加上 `move`。

要测试这个服务器，可以通过运行 `cargo run` 启动服务器。然后在网页浏览器中打开 `index.html` 文件。要查看 JavaScript 的日志，需要打开浏览器的开发者控制台。

> **注意**
>
> 以下是打开开发者控制台的方法：
>
> - **Google Chrome**
>   - 点击菜单按钮（垂直排列的三个点图标）。
>   - 选择 **更多工具 ➤ 开发者工具**。
>   - 选择 **控制台** 选项卡。
>
> - **Firefox**
>   - 点击菜单按钮（垂直排列的三条线图标）。
>   - 选择 **Web 开发者 ➤ 切换工具**。
>   - 选择 **控制台** 选项卡。

你应该能在开发者工具中看到类似图 4-4 的日志输出。

## 从服务端推送通知

在回声服务器示例中，仍然是客户端发起通信。为了真正领略 WebSocket 的强大之处，我们将构建一个推送通知服务器，它能定期向客户端发送通知，而无需客户端显式请求。对于这个服务器，我们将打开一个 WebSocket 服务器，然后启动一个新线程，通过该服务器定期发送消息。你可以参照清单 4-5 修改源代码。

```
extern crate ws;
use std::{thread, time};
use ws::{Handler, Sender, WebSocket};
struct Server {
out: Sender,
}
// 实现 Handler 并使用所有默认实现
impl Handler for Server {}
fn main() {
let server = WebSocket::new(|out| Server { out }).unwrap();
let broadcaster = server.broadcaster();
let periodic = thread::spawn(move || loop {
broadcaster.send("Meow!").unwrap();
thread::sleep(time::Duration::from_secs(1));
});
server.listen("127.0.0.1:8080").unwrap();
// 阻塞等待周期线程结束，避免立即退出
periodic.join().unwrap();
}
清单 4-5
推送通知服务器
```

本例中有一些变化。首先，在`main()`函数开头，你调用`WebSocket::new()`来创建`WebSocket`实例，而不是直接调用`ws::listen()`。然后在`main()`函数末尾调用`server.listen()`函数。

传递给`WebSocket::new()`的`Factory`闭包返回一个`Server`结构体而不是闭包。定义在`main`函数前面的`Server`，是一个仅持有`Sender`的结构体。你还在其上实现了`Handler`，但没有添加任何自定义函数实现，因此它会使用`Handler`的默认实现。

![../images/485175_1_En_4_Chapter/485175_1_En_4_Fig4_HTML.jpg](img/485175_1_En_4_Fig4_HTML.jpg)

图 4-4 回声客户端日志输出

这为我们提供了灵活性，可以在后续部分中自定义各种事件处理器。

一旦初始化了`WebSocket`并将其存储在名为`server`的变量中，如何向所有客户端发送推送通知？你可以调用`server.broadcaster()`来获取`broadcaster`。`broadcaster`能让你向所有已连接的客户端一次性发送消息。

为了持续重复发送消息，你可以使用`thread::spawn()`启动一个新线程。生成的新线程运行一个无限循环，每秒广播一个`"Meow!"`字符串。

现在，你可以按照以下步骤测试服务器：

- 使用 `cargo run` 启动服务器。^((65))
- 打开客户端 HTML 文件。
- 打开开发者控制台。

你应该会看到控制台每秒打印出接收到的消息（图 4-5）。

![../images/485175_1_En_4_Chapter/485175_1_En_4_Fig5_HTML.jpg](img/485175_1_En_4_Fig5_HTML.jpg)

图 4-5 客户端接收推送通知

这个示例可以扩展以解决许多不同的用例。你可以将定期发送消息的线程替换为任何类型的事件源或输入。一些用例包括：

- 当新数据添加到数据库时，你可以向前端仪表板发送消息以更新图表。
- 当长时间运行的任务完成时，你可以向网站的通知中心发送消息。
- 当消息添加到队列时，你可以将其广播给所有已订阅的客户端。

### 清理无响应的客户端

有时，客户端会变得无响应。客户端代码可能陷入无限循环。或者它可能挂起，但连接仍保持打开状态。这些无响应的客户端占用宝贵的 TCP 连接和带宽，浪费服务器端的资源。如果服务器能够检测到此类客户端并主动断开连接，则可以将资源分配给其他有响应的客户端。

为了检测无响应客户端，服务器可以使用分布式系统中常用的模式——*心跳*。服务器可以定期向客户端发送消息，并要求客户端立即响应。如果客户端连续几次未能响应心跳消息，服务器可以假定该客户端无响应。好消息是，你不需要自己实现这种心跳消息格式。WebSocket 协议定义了两种特定的消息格式（也称为控制帧）：*ping* 和 *pong*。

注意

WebSocket 中的“消息”不仅仅是普通字符串。WebSocket 标准定义了一种“帧”格式。^((66))在帧中，有几个元数据字段，告诉接收方如何解释数据。其中一个元数据字段是 4 位的 *opcode*（操作码的缩写）。操作码指示应如何解释有效负载。常用的操作码包括：

- `0x1`：文本（UTF-8 编码）
- `0x2`：二进制
- `0x9`：Ping
- `0xA`：Pong

这就是为什么我们说 ping 和 pong 帧是特殊的控制帧。

当客户端或服务器收到`ping`时，它应该回复一个具有完全相同有效负载的`pong`。大多数现代网络浏览器的WebSocket实现都实现了此协议，因此如果你向浏览器中运行的JavaScript客户端发送`ping`，它应该无需你编写任何额外代码即可响应`pong`。

为了检测无响应客户端，你需要对现有服务器进行一些修改：
1. 在连接打开时设置一个五秒计时器（`ping`计时器）。当计时器到期时，向客户端发送`ping`，并立即调度另一个五秒计时器，这样你每五秒`ping`客户端一次。
2. 在连接打开时设置一个15秒计时器（无响应计时器）。每当服务器收到`pong`时，重置此计时器。
3. 如果无响应计时器因客户端未回复`pong`而到期，则关闭与该客户端的连接。

如果你只需要`on_message()`处理器，那么将`Handler`定义为闭包的简单方法非常方便。但是，要发送定期`ping`，你需要利用其他事件处理器，如`on_frame()`、`on_connect()`和`on_timeout()`。这正是清单4-5中`impl Handler for Server`派上用场的地方。

让我们首先实现每五秒触发一次`ping`的`ping`计时器。你需要向`impl Handler for Server`部分添加一些事件处理器，如清单4-6所示。

```rust
extern crate ws;
use std::{thread, time};
use ws::util::{Timeout, Token};
use ws::{
    CloseCode, Error, ErrorKind, Handler, Handshake,
    Result, Sender, WebSocket,
};

const PING: Token = Token(0);

struct Server {
    out: Sender,
    ping_timeout: Option<Timeout>,
}

impl Handler for Server {
    fn on_open(&mut self, _: Handshake) -> Result {
        self.out.timeout(5_000, PING)
    }

    fn on_timeout(&mut self, event: Token) -> Result {
        match event {
            PING => {
                println!("Pinging the client");
                self.out.ping("".into())?;
                self.out.timeout(5_000, PING)
            }
            _ => Err(Error::new(
                ErrorKind::Internal,
                "Invalid timeout token encountered!",
            )),
        }
    }

    fn on_new_timeout(
        &mut self,
        event: Token,
        timeout: Timeout,
    ) -> Result {
        match event {
            PING => {
                if let Some(timeout) =
                    self.ping_timeout.take()
                {
                    self.out.cancel(timeout)?
                }
                self.ping_timeout = Some(timeout);
            }
            _ => {
                eprintln!("Unknown event: {:?}", event);
            }
        }
        Ok(())
    }

    fn on_close(&mut self, code: CloseCode, reason: &str) {
        println!(
            "WebSocket closing for ({:?}) {}",
            code, reason
        );
        if let Some(timeout) = self.ping_timeout.take() {
            self.out.cancel(timeout).unwrap()
        }
    }
}

fn main() {
    let server = WebSocket::new(|out| Server {
        out: out,
        ping_timeout: None,
    })
    .unwrap();
    let broadcaster = server.broadcaster();
    let periodic = thread::spawn(move || loop {
        broadcaster.send("Meow").unwrap();
        thread::sleep(time::Duration::from_secs(1));
    });
    server.listen("127.0.0.1:8080").unwrap();
    periodic.join().unwrap();
}
```

*代码清单 4-6：五秒心跳定时器*

当新客户端连接时，该事件触发`on_open()`处理器。在处理器的内部，你可以通过`Sender`类型的`timeout()`方法启动一个定时器。这将在底层的`mio`事件循环上创建一个定时器。第一个参数是你希望等待的毫秒数，此处设置为`5000`。第二个参数是一个`Token`。当稍后添加另一个定时器时，此令牌将帮助识别不同的定时器。你可以在本函数之前，文件开头附近创建一个名为`PING`的令牌。

五秒（5000毫秒）时间周期结束后，它将触发`on_timeout()`处理器。在该处理器中，你可以通过`match`匹配`Token`来得知是哪个定时器触发了此事件。当你发现`PING`定时器到期时，可以使用`self.out.ping()`向客户端发送一个心跳。你可以选择性地为其分配一个有效载荷，但在此示例中，我们仅使用一个空字符串。发送心跳后，请记得设置另一个超时，以便在五秒后再次发送心跳。

由于定时器是异步运行的，很容易意外创建多个定时器，这会导致调试时非常痛苦。你可以通过监控`new_timeout`事件来防范这种情况。当你尝试调度新的超时时，将触发此事件。你需要在`Server`结构体中创建一个新字段（`ping_timeout`）来保存当前定时器。该字段的类型为`Option<Timeout>`；当其设置为`None`时，表示没有正在运行的定时器。在`on_new_timeout()`处理器中，你可以首先检查`self.ping_timeout`中是否存储了正在运行的定时器。如果是，则取消`self.ping_timeout`并将新创建的定时器赋值给`self.ping_timeout`字段。这可以确保在任意时刻只有一个定时器在运行。

最后，当客户端关闭连接时（即在`on_close()`中），不要忘记清除`self.ping_timeout`。这确保了服务器会停止向已断开连接的客户端发送心跳。

要测试这段代码，只需运行`cargo run`。然后在浏览器中打开`client/index.html`文件，你应该能看到服务器每五秒记录一次`"Pinging the client"`。

此时，服务器每五秒发送一次心跳，但它并没有对无响应的客户端采取任何措施。你可能不想在客户端未能响应一次心跳后立即断开其连接。有时网络不稳定，因此丢失一次心跳或响应是正常的。因此，你可以设置一个更长的定时器来识别客户端是否无响应。例如，如果无响应定时器设置为15秒，那么客户端需要大约三次失败的响应才会被认为无响应。每当收到一次响应，这个定时器就会被重置，并从15秒开始重新倒计时。

无响应定时器的创建方式与心跳定时器类似，但它使用一个不同的`Token`，如代码清单4-7所示。

```
extern crate ws;
use std::{thread, time};
use ws::util::{Timeout, Token};
use ws::{
    CloseCode, Error, ErrorKind, Frame, Handler, Handshake,
    OpCode, Result, Sender, WebSocket,
};

const PING: Token = Token(0);
const CLIENT_UNRESPONSIVE: Token = Token(1);

struct Server {
    out: Sender,
    ping_timeout: Option<Timeout>,
    client_unresponsive_timeout: Option<Timeout>,
}

impl Handler for Server {
    fn on_open(&mut self, _: Handshake) -> Result {
        println!("Opened a connection");
        self.out.timeout(15_000, CLIENT_UNRESPONSIVE)?;
        self.out.timeout(5_000, PING)
    }

    fn on_timeout(&mut self, event: Token) -> Result {
        println!("event: {:?}", event);
        match event {
            PING => {
                println!("Pinging the client");
                self.out.ping("".into())?;
                match self.client_unresponsive_timeout {
                    Some(_) => self.out.timeout(5_000, PING),
                    None => Ok(()), // skip
                }
            }
            CLIENT_UNRESPONSIVE => {
                println!("Client is unresponsive, \
                         closing the connection");
                self.client_unresponsive_timeout.take();
                if let Some(timeout) =
                    self.ping_timeout.take()
                {
                    println!("timeout: {:?}", timeout);
                    self.out.cancel(timeout)?;
                    println!("canceled");
                }
                self.out.close(CloseCode::Away)
            }
            _ => Err(Error::new(
                ErrorKind::Internal,
                "Invalid timeout token encountered!",
            )),
        }
    }

    fn on_new_timeout(
        &mut self,
        event: Token,
        timeout: Timeout,
    ) -> Result {
        println!("new timeout: {:?}", timeout);
        match event {
            PING => {
                if let Some(timeout) =
                    self.ping_timeout.take()
                {
                    self.out.cancel(timeout)?
                }
                match self.client_unresponsive_timeout {
                    Some(_) => {
                        self.ping_timeout = Some(timeout)
                    }
                    None => self.ping_timeout = None,
                }
            }
            CLIENT_UNRESPONSIVE => {
                if let Some(timeout) =
                    self.client_unresponsive_timeout.take()
                {
                    self.out.cancel(timeout)?
                }
                self.client_unresponsive_timeout =
                    Some(timeout)
            }
            _ => {
                eprintln!("Unknown event: {:?}", event);
            }
        }
        Ok(())
    }

    fn on_frame(
        &mut self,
        frame: Frame,
    ) -> Result<Option<Frame>> {
        if frame.opcode() == OpCode::Pong {
            println!("Received a pong");
            // Reset the CLIENT_UNRESPONSIVE timeout
            self.out.timeout(15_000, CLIENT_UNRESPONSIVE)?;
        }
        Ok(Some(frame))
    }

    fn on_close(&mut self, code: CloseCode, reason: &str) {
        println!(
            "WebSocket closing for ({:?}) {}",
            code, reason
        );
        if let Some(timeout) = self.ping_timeout.take() {
            self.out.cancel(timeout).unwrap()
        }
    }
}

fn main() {
    let server = WebSocket::new(|out| Server {
        out: out,
        ping_timeout: None,
        client_unresponsive_timeout: None,
    })
    .unwrap();
    let broadcaster = server.broadcaster();
    let periodic = thread::spawn(move || loop {
        broadcaster.send("Meow").unwrap();
        thread::sleep(time::Duration::from_secs(1));
    });
    server.listen("127.0.0.1:8080").unwrap();
    periodic.join().unwrap();
}
```

代码清单 4-7：无响应定时器

# WebSocket 服务器与客户端开发

与代码清单 4-6 相比，最关键的新增部分是 `on_frame()` 处理器。当服务器收到可以通过其操作码识别的 pong 控制帧时，它将创建一个新的 `CLIENT_UNRESPONSIVE` 定时器。然后，在 `on_new_timeout()` 处理器中，你可以取消当前活动的 `Server.client_unresponsive_timeout` 并用新的定时器替换它。这实际上重置了无响应定时器。

你还需要修改 `on_timeout()` 和 `on_new_timeout()` 中处理 ping 定时器的方式。由于 ping 定时器和无响应定时器可能不同步，当 ping 定时器到期时，无响应定时器可能已经过期。在这种情况下，客户端已被视为无响应，因此再次发送 ping 没有意义。所以，在安排新的 ping 定时器之前，服务器应检查 `self.client_unresponsive_timeout` 是否被设置为 `None`。如果是 `None`，则不应安排另一个 ping 定时器。

目前，`ws-rs` 不支持强制断开特定连接。你最多只能调用 `self.out.close(CloseCode::Away)`，希望客户端能够收到并正常关闭连接。如果客户端没有关闭，你只能停止与客户端交互，等待因连接超时而断开连接。

## 双向聊天

到目前为止，你看到的所有示例都可以用其他技术实现：

- 回声服务器：HTTP RESTful API
- 推送通知服务器：服务器推送事件（SSE）

WebSocket 的真正优势在于其全双工能力。全双工连接最常见的用例之一是在线文本聊天。你可以用 `ws-rs` 快速搭建一个聊天室。接下来，你将构建一个公共聊天室，每个用户都连接到同一个房间，并可以与所有人交流。

你可以按照与前面示例相同的步骤创建一个新项目：
- 使用 `cargo new chat` 创建项目。
- 在 `Cargo.toml` 的 `[dependencies]` 部分添加 `ws = "0.9.1"`。
- 将清单 4-8 中的代码复制粘贴到 `src/main.rs` 中。

```rust
extern crate ws;
fn main() {
ws::listen("127.0.0.1:8080", |out| {
move |msg| {
println!("收到消息: {}", msg);
out.broadcast(msg)
}
})
.unwrap()
}
```

你可能注意到清单 4-8 中的代码看起来与清单中的回声服务器代码几乎相同，只是将 `out.send()` 替换为 `out.broadcast()`。服务器不再单独回复每个客户端，而是将接收到的任何消息广播给所有客户端。

现在，你需要为这个聊天室构建一个前端。首先，创建一个名为 `chat.html` 的文件，并将清单 4-9 中的代码粘贴进去。

```html
<html>
<head>
<style>
#messages {
width: 95vw;
height: 80vh;
}
#message {
width: 80vw;
}
</style>
</head>
<body>
<textarea id="messages" readonly></textarea><br/>
<input id="message" type="text"/>
<button id="send">发送</button>
<script src="chat.js"></script>
</body>
</html>
```

这个 HTML 在其 `body` 中定义了四个元素：
- `<textarea>`：显示所有参与者聊天消息的文本框。
- `<input>`：用于输入消息的文本框。
- `<button>`：用于提交消息的按钮。
- `<script src="chat.js">`：包含逻辑的 JavaScript 文件，稍后将讨论。

在 `<head>` 部分还有一些 CSS，以便 `<textarea>` 和 `<input>` 能够充分利用可用的屏幕空间。当你在浏览器中打开 `chat.html` 文件时，它应该看起来像图 4-6。

![../images/485175_1_En_4_Chapter/485175_1_En_4_Fig6_HTML.jpg](img/485175_1_En_4_Fig6_HTML.jpg)

现在，你可以在 `chat.html` 旁边创建另一个名为 `chat.js` 的文件。文件内容如清单 4-10 所示。

```javascript
document.addEventListener("DOMContentLoaded", function(){
const socket = new WebSocket("ws://127.0.0.1:8080");
socket.onmessage = function (event) {
// #messages 是
const messages = document.getElementById("messages");
// 将接收到的消息追加
// 到现有的消息列表中
messages.value += '${event.data}\n';
};
const sendButton= document.getElementById("send");
sendButton.addEventListener("click", (event) => {
// #message 是
const message = document.getElementById("message");
socket.send(message.value)
message.value = ""; // 清空输入框
})
});
```

清单 4-10 中的所有代码都包裹在 `DOMContentLoaded` 事件的事件处理程序中。这是因为如果 DOM 元素尚未准备就绪，调用 `document.getElementById()` 将找不到该元素。因此，我们必须等待所有 DOM 元素加载完成后才能进行其他操作。

在 `DOMContentLoaded` 事件处理程序中，你做的第一件事是连接到 WebSocket 服务器地址 `ws://127.0.0.1:8080`。一旦连接建立，你就可以在上面设置一个 `onmessage` 事件处理程序。该事件处理程序会将接收到的消息追加到 `<textarea/>` 中（我们通过 `document.getElementById("messages")` 获取这个元素）。

你还需要为 `<button/>` 添加一个事件处理程序，以便在点击时发送消息。按钮上的 `click` 事件处理程序会读取 `<input/>` 的 `value` 并将其发送到 WebSocket 服务器。最后，它会清空 `<input/>`，以便用户可以开始输入下一条消息。

如果你用 `cargo run` 启动服务器，然后在两个浏览器窗口中打开 `chat.html`，你现在就可以在两个浏览器窗口之间发送消息了（图 4-7）。

![../images/485175_1_En_4_Chapter/485175_1_En_4_Fig7_HTML.jpg](img/485175_1_En_4_Fig7_HTML.jpg)

## 发送结构化 JSON 数据

你刚刚构建的聊天应用缺少一些聊天应用中常见的功能：
* 显示消息发送者
* 显示消息发送（或被服务器接收）的时间

目前，客户端和服务器之间发送的唯一内容是消息文本。但为了同时携带发送者和时间的信息，你需要发送类似 JSON 的结构化数据。`ws-rs` 可以轻松发送序列化后的 JSON 字符串。为了使 JSON 字符串的序列化和反序列化更容易，你将使用 `serde` 和 `serde_json` 这两个 crate。

为了显示发送者，我们必须在发送文本消息的同时发送发送者的名字。格式应该是一个如下的 JSON 结构：

```json
{
  "name": "Simba",
  "message": "Meow!"
}
```

为了允许用户选择自己的名字，你可以使用 `window.prompt()`（简称 `prompt()`）来询问用户他们喜欢的昵称。我们可以将代码清单 4-10 中的代码稍作调整，得到代码清单 4-11。

```javascript
document.addEventListener("DOMContentLoaded", function(){
  const name = prompt("What is your name?")
  document.getElementById("name").innerText = name;
});
```

*代码清单 4-11 - 使用 `prompt()` 询问用户昵称*

你还可以在 `<input/>` 之前添加一个 `<span id="name"/>` 来显示用户选择的昵称，如代码清单 4-12 所示。代码清单 4-11 中的代码将名字设置为这个 span 的 `innerText`。

```html
<html>
  <head>
    <title>WebSocket Chat</title>
  </head>
  <body>
    <!-- ... -->
    <span id="name"/> <input type="text" id="message"/>
    <button id="send">Send</button>
  </body>
</html>
```

`代码清单 4-12 - JSON 聊天客户端的 HTML 代码`

一旦获取到用户的名字，你就可以修改提交按钮的 `click` 事件处理器，使其发送 JSON 格式的数据，而不仅仅是文本消息。如代码清单 4-13 所示。

```javascript
document.addEventListener("DOMContentLoaded", function(){
  const name = prompt("What is your name?")
  document.getElementById("name").innerText = name;
  const socket = new WebSocket("ws://localhost:8080");
  // socket.onmessage 将在后续实现
  const sendButton = document.getElementById("send");
  sendButton.addEventListener("click", (event) => {
    const message = document.getElementById("message");
    socket.send(
      JSON.stringify({
        name: name,
        message: message.value
      })
    )
    message.value = "";
  })
});
```

`代码清单 4-13 - 发送包含名字的 JSON 消息`

服务器如何在后台解析这个 JSON 字符串并将其作为一个 Rust 结构体进行操作呢？你将不得不使用 `serde`、`serde_json` 和 `serde_derive` 这几个 crate。将这些依赖添加到你的 `Cargo.toml` 文件中，如代码清单 4-14 所示。

```toml
[package]
# ...
[dependencies]
ws = "0.9.1"
serde = "1.0.104"
serde_json = "1.0.48"
serde_derive = "1.0.104"
```

`代码清单 4-14 - JSON 聊天服务器的 `Cargo.toml` 文件`

然后在代码中（代码清单 4-15），我们可以定义一个结构体来表示我们期望的 JSON 格式。你需要在这个结构体上 `derive` 出 `Serialize` 和 `Deserialize` trait，这样我们就可以使用以下代码来序列化和反序列化这种 JSON 格式：

*   `serde_json::from_str()`：接收一个 `&str` 并将其反序列化为一个 `JSONMessage` 结构体。

*   `json!()`：接收一个 `JSONMessage` 结构体并将其序列化。

```rust
extern crate serde;
#[macro_use]
extern crate serde_json;
#[macro_use]
extern crate serde_derive;

#[derive(Serialize, Deserialize)]
struct JSONMessage {
    name: String,
    message: String,
}
```

`代码清单 4-15 - 定义 JSON 结构体格式`

在 `main()` 函数中，你可以编写一个与上一节中聊天服务器类似的事件处理器。但除了广播接收到的消息之外，你还需要做一些额外的事情：

1.  将接收到的 JSON 对象反序列化为一个 `JSONMessage` 结构体。

2.  获取当前时间。

3.  构建一个新的结构体，包含 `JSONMessage` 中的所有字段以及时间。

4.  序列化这个新结构体并将其广播给客户端。

在 `serde` 的帮助下，序列化和反序列化的代码非常简单，如代码清单 4-16 所示。

```rust
extern crate serde;
extern crate ws;
#[macro_use]
extern crate serde_json;
#[macro_use]
extern crate serde_derive;

use std::time::{SystemTime, UNIX_EPOCH};
use ws::{listen, Message};

#[derive(Serialize, Deserialize)]
struct JSONMessage {
    name: String,
    message: String,
}

fn main() {
    listen("127.0.0.1:8080", |out| {
        move |msg: Message| {
            let msg_text = msg.as_text().unwrap();
            if let Ok(json_message) =
                serde_json::from_str::<JSONMessage>(msg_text)
            {
                let now = SystemTime::now()
                    .duration_since(UNIX_EPOCH)
                    .expect("Time went backwards");
                println!(
                    "{} said: {} at {:?}",
                    json_message.name,
                    json_message.message,
                    now.as_millis()
                );
                let output_msg = json!({
                    "name": json_message.name,
                    "message": json_message.message,
                    "received_at": now.as_millis().to_string()
                });
                out.broadcast(Message::Text(
                    output_msg.to_string(),
                ))?;
            }
            Ok(())
        }
    })
    .unwrap();
}
```

`代码清单 4-16 - JSON 聊天服务器的主事件处理器`

你会注意到消息是使用 `as_text()` 转换为 `&str` 的，因为 `serde_json::from_str()` 只接受 `&str`。然后 `msg_text` 被反序列化为 `JSONMessage` 结构体。

为了获取时间，你可以使用 `std::time::SystemTime::now()` 函数。这会返回一个 `SystemTime` 结构体，它对序列化器来说不太友好。因此，你可以通过使用 `duration_since(UNIX_EPOCH)` 将其转换为 UNIX 时间戳。

> **注意**

> *`UNIX` 时间*是计算机系统中描述时间点的一种常见方式。`UNIX` 时间的定义是从 1970 年 1 月 1 日 00:00:00 UTC（称为 *`UNIX` 纪元*）开始经过的秒数。这种将时间描述为单个数字的方式非常适用于 JSON 的序列化和反序列化。Rust 的 `SystemTime` 和 JavaScript 的 `Date` 都能很好地处理这种表示法。

接着，你使用 `json!()` 宏来构建一个新的 `serde_json::Value`。这个 `Value` 将包含名字、消息以及我们设置为当前时间（以 `UNIX` 纪元毫秒为单位）的 `received_at` 时间戳。最后，你可以调用 `out.broadcast()` 来广播该消息。注意，我们在 `Value` 上调用了 `output_msg.to_string()`，它在发送前被序列化为一个字符串。

一旦客户端接收到广播，它就可以反序列化 JSON 消息并正确地显示它。你可以将 WebSocket 消息处理器添加到代码清单`4-13`的代码中，如代码清单`4-17`所示。

```javascript
document.addEventListener("DOMContentLoaded", function(){
  const name = prompt("What is your name?")
  document.getElementById("name").innerText = name;
  const socket = new WebSocket("ws://localhost:8080");
  socket.onmessage = function (event) {
    const messages = document.getElementById("messages");
    const msg = JSON.parse(event.data);
    const time = (new Date(Number(msg.received_at)))
      .toLocaleString("en-US")
    messages.value +=
      '[' + time + '] ' + msg.name + ': ' + msg.message + '\n';
  };
  const sendButton = document.getElementById("send");
  sendButton.addEventListener("click", (event) => {
    // ...
  })
});
```

*代码清单 4-17 - 接收并显示 JSON 消息*

在 `socket.onmessage` 处理器中，你使用 `JSON.parse()` 将 JSON 字符串解析成一个 JavaScript 对象。时间首先从 UNIX 毫秒时间戳转换为一个 JavaScript `Date` 对象，然后使用 `Date.toLocaleString("en-US")` 转换为人类可读的字符串。最后，你可以将消息格式化为如下格式并追加到 `<textarea/>` 中：

```
[8/8/2020, 8:00:00 PM] Simba: Meow!
```

一个完整的工作示例将如图 `4-8` 所示。

![../images/485175_1_En_4_Chapter/485175_1_En_4_Fig8_HTML.jpg](img/485175_1_En_4_Fig8_HTML.jpg)

*图 4-8 - 实际运行的 JSON 聊天*

## 其他备选方案

除了 `ws-rs` 之外，Rust 生态中还有几个 WebSocket 实现。其中最活跃的几个是：

* `tungstenite`^(⁶⁹)：这个 crate 使用了与 `ws-rs` 相同的 `mio` 事件循环。虽然它诞生于 `ws-rs` 之后，但发展势头似乎很猛。此外还有一个 `tokio-tungstenite`^(⁷⁰) crate，你可以在基于 `mio` 的高层异步 I/O 运行时 Tokio 中使用它。

* `actix-web`^(⁷¹)：`actix-web` 不仅仅是一个 WebSocket 库，它是一个构建在 Actix actor 框架之上的全功能 Web 框架。你可以用它构建普通的 HTTP/HTTPS Web 服务器，也可以构建 WebSocket 服务器。如果你正在构建一个包含 WebSocket 功能的大型 Web 服务，不妨试试 Actix。

还有一些不那么活跃的实现。虽然它们可能已经不再积极维护，但如果你对 WebSocket 协议本身感兴趣，比较它们的实现与其他实现会很有意思：

* `websocket`^(⁷²)
* `twist`^(⁷³)
* `soketto`^(⁷⁴)，它是 `twist` 的一个分支

脚注 1 2 3 4 5 6 7 8 9 10 11 12 13 14