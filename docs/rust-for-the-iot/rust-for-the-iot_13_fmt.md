# 11. 系统集成

在本章中，我们将介绍完成集成所需的一切。我们不会向 Pi 添加任何新的传感器或任何剧烈的功能。我们添加的是将这些组件作为一个整体进行交互的能力。本章变得非常重要，因为如果没有它，我们就有许多随机的、一次性的应用程序。这将把这些部分连接成一个更具凝聚力的整体。

我们谈论的是哪些部分？Pi 的核心部分、温度传感器和视频摄像头（也可以兼作运动传感器）。我们将把功能绑定在 Pi、云端和 iPhone 之间。这将通过三种方式实现：

1.  将保存的视频上传到云端；我们需要以能够承受后端连接丢失的方式将视频上传到云端。
2.  从云端调用命令。对于录制，我们希望能够从后端控制开始和停止录制的能力。
3.  将我们的设备与 HomeKit 集成，以监控温度并充当运动传感器。

首先是保存录制；如果您还记得第 3 章，我们为云后端编写了代码，用于接收视频和图像数据、分析元数据并保存文件。在上一章中，我们设置了向 Pi 硬件本身写入的代码；现在是时候将该数据发送到云端，存储在我们的 `upload_svc` 后端了。

接着在第 4 章中，我们让后端的 MQ 向 `mqtt_service` 发送录制命令。为了告诉系统何时停止录制、开始录制，因为默认情况下，我们始终在录制。然而，有时您可能不希望摄像头录制。原因从隐私到空间不一而足。此外，我们将创建向云端发送的弹性解决方案能力，以处理云停机时间或 Pi 上没有互联网服务的情况。

最后，最后一部分连接；我们将把应用程序与 Homekit 集成。我们将允许设备传回温度，并使用人脸识别作为运动传感器，在有运动时通知 Homekit 用户。

这一切都将通过一些您以前见过的代码和技术，以及一些新的框架和技术来完成。让我们开始吧。

## 上传视频

视频已经存储在树莓派上，准备就绪；现在我们需要做的就是上传它。只要视频文件足够小，这本身是一项相对简单的任务，但我们还需要担心其他因素。在很大程度上，物联网应用可以像大多数其他后端应用一样进行通信。然而，最大的问题之一是网络连接的稳定性。虽然两台后端服务器（至少在网络层面）拥有非常高的正常运行时间可用性，但家庭网络的服务级别协议（SLA）远不及此。此外，你面对的还是家用的调制解调器和路由器硬件。最后，还有可能遭遇断电，导致连接中断。总的来说，我们不希望丢失视频上传。

我们将采用许多物联网设备解决此类问题的方法来解决这个问题，即处理希望发送数据但网络不稳定的情况。对于向服务器回传驾驶员和其他数据的车辆来说，这种情况非常常见，因为车辆经常会移动到没有连接的区域，比如车库或隧道。这个方法就是使用 **SQLite** 数据库。

请注意，还有其他问题我们可以在一本更厚的书中探讨，比如视频的大小。你可以将每个文件以异步块的方式发送，然后在 `upload_svc` 端重新组装起来。此外，还有不使用 SQLite 的其他解决方案；然而，SQLite 是微型硬件上常用的数据库，我希望能够确保至少在书中讨论它的用法。

## SQLite

SQLite 最初被设计用作导弹驱逐舰上损害控制系统的数据库。它是一个用 C 语言编写、遵循关系型数据库/ACID 原则的数据库系统，旨在供嵌入式系统使用，而不是你所熟悉的大多数数据库采用的客户端-服务器模式。这意味着它设计为由与数据库在同一系统上的应用程序访问，而不是远程应用程序。SQLite 自 2000 年开始使用，虽然它确实执行了许多与数据库相同的功能，但该数据库不保证域完整性。此外，由于并非为远程访问而设计，因此没有用户/密码访问控制；相反，访问是基于文件系统权限的。

SQLite 系统实现了大多数标准的 SQL-92 功能；主要的区别在于分配和添加列值的方式。它不是强类型；因此，你可以将整数插入字符串，也可以将字符串插入整数。当然，如果操作不当，这可能会导致意外行为。所以在设计应用时要小心；幸运的是，我们的需求相对基础。

我们将用它来存储所有已创建并准备好上传的视频和图像，此外还有一个指示视频是否已上传的标志位。SQLite 数据库将包含许多你熟悉的 SQL 调用；当然，对于我们的需求来说，它非常基础，就是一个易于更新和插入的单表。

另一个常与 SQL 数据库结合使用的场景是与消息队列配合，这样每当消息因任何原因发送失败时，它会被存储在 SQLite 数据库中，以便稍后发送。

插入之后，我们将在设定的间隔时间运行一个后台作业将其上传到我们的服务器。如果失败，我们可以在稍后重试。重试次数将存储在该数据库中，我们以后可以添加代码来通知用户进行快速上传。这将使视频的可用性不是实时的，但对我们来说没问题。

### 设计

使用 SQLite，我们将在应用程序初始化时创建数据库。这将存储所有必要信息以及关于该条目的一些元数据。我们将创建两个模块来处理上传：一个 `db` 模块，负责处理所有数据查询和失败时的更新；以及一个 `send` 模块，负责将文件上传到服务器。为了编写代码，我们将利用 SQLite 的 crate 以及用于将文件上传到服务器的 crate。在代码清单 11-1 中，列出了所需的四个 crate。

```toml
# Database Items
rusqlite = "0.21.0"
# this version is needed to work for rusqlite
time = "0.1.38"
# Used for sending the file to our server
reqwest = { version = "0.10.4", features = ["blocking"] }
## Needed for linux bindings
openssl-sys = "0.9.54"
```

**代码清单 11-1** 在 `Cargo.toml` 文件中定义 SQLite 和 reqwest crate

最后一个 crate，`openssl-sys`，是为了能够创建到上传应用程序的安全连接所必需的。此外，为了交叉编译应用程序，我们还需要在 docker 容器中安装 SQLite 和 OpenSSL。在代码清单 11-2 中，列出了应用程序所需的额外 `apt-get` 安装项。

```dockerfile
RUN apt-get install -y libsqlite3-dev:armhf
# Install Open SSL needed for communication back to the UploadService
RUN apt-get install -y libssl-dev:armhf
```

**代码清单 11-2** 在 `Dockerfile` 中定义 SQLite 和 OpenSSL

这将为我们提供创建所需应用程序接口的必要库。

要在树莓派上运行此程序，你需要在那里安装 SQLite；你可以使用 `sudo apt-get install -y sqlite3` 命令来完成。此外，在我们的 `db.rs` 文件中，我们将数据库的常量位置定义为 `/var/database`。

我们不会为记录视频创建一个复杂的数据库系统；相反，我们将使用一个表来存储录制的元数据。在表 11-1 中，我列出了数据库表中将包含的字段。

**表 11-1** 视频条目的数据库字段

| 名称 | 描述 |
| --- | --- |
| `file_name` | 视频录制器存储的文件名。 |
| `uploaded` | 保存为整数，但表示是否已上传的布尔值。 |
| `retry_count` | 我们尝试上传视频的次数。 |
| `upload_time` | 成功上传的时间。 |
| `recording_start` | 由视频模块传入的视频录制开始时间。 |
| `recording_end` | 由视频模块传入的视频录制结束时间。 |

## 创建与数据库的交互

让我们从创建初始化数据库的代码开始。在清单 11-3 中，这段代码将创建数据库的初始化，我们还将设置一个结构体来匹配数据库的结构。

### 创建结构体并初始化数据库

以下代码位于 `src/camera/db.rs`：

```rust
use rusqlite::{params, Connection, OpenFlags, Result, MappedRows};
use time::Timespec;
use chrono::{DateTime, Utc};
use crate::errors::{DbResult, MyResult};
use log::{warn, error, info};

#[derive(Debug)]
pub(super) struct VideoEntry {
    file_name: String,
    uploaded: bool,
    retry_count: i32,
    upload_time: Option,
    recording_start: Timespec,
    recording_end: Timespec,
}

const PATH : &str = "rust-iot.db";

pub(super) fn initialize() -> bool {
    let conn = create_conn(OpenFlags::SQLITE_OPEN_READ_WRITE | OpenFlags::SQLITE_OPEN_CREATE).unwrap();
    let size = conn.execute(
        "CREATE TABLE IF NOT EXISTS video_entry (
            file_name         TEXT PRIMARY KEY,
            uploaded          INTEGER,
            retry_count       INTEGER NOT NULL,
            upload_time       TEXT NULL,
            recording_start   TEXT NOT NULL,
            recording_end     TEXT NOT NULL
        )",
        params![],
    ).unwrap();
    if size == 1 {
        true
    }
    else {
        false
    }
}

fn create_conn(flags: OpenFlags) -> Result {
    Connection::open_with_flags(
        PATH,
        flags
    )
}
```

*清单 11-3: 创建结构体并初始化数据库*

我们将在每次应用程序重启时运行此代码，并且它应该能应对失败情况。虽然它返回 `true`/`false`，但我们不会对结果做任何处理。接下来，让我们继续介绍应用程序运行所需的几个部分。实际上，我们需要为以下几个功能编写代码：
*   向数据库添加条目；这是从视频模块调用的。
*   上传视频文件。
*   标记成功上传的条目。
*   当未成功上传时递增计数器。

### 向数据库添加条目

第一步是向数据库添加条目；每当我们在视频模块上运行 `writer.release()` 时，我们希望向数据库记录一个条目，以便应用程序上传。在清单 11-4 中，我们在视频模块中编写数据库添加的代码。

```rust
writer.release()?;
db::add(&file_name, *start_time, Utc::now());
```

*清单 11-4: 当文件描述符被释放时，向数据库添加一个视频条目，位于 `src/camera/video.rs`*

现在让我们编写清单 11-5 中的方法代码。该方法将向 `video_entry` 插入文件引用，并默认将 `uploaded` 设为 false，`retry_count` 设为零。

```rust
pub fn add(name: &str, start: DateTime, end: DateTime) {
    let conn = create_conn(OpenFlags::SQLITE_OPEN_READ_WRITE).unwrap();
    let start_ts = Timespec {
        sec: start.timestamp_millis(),
        nsec: start.timestamp_subsec_nanos() as i32,
    };
    let end_ts = Timespec {
        sec: end.timestamp_millis(),
        nsec: end.timestamp_subsec_nanos() as i32,
    };
    let result = conn.execute(
        "INSERT INTO video_entry (file_name, recording_start, recording_end, uploaded, retry_count)
        VALUES (?1, ?2, ?3, 0, 0)",
        params![name, start_ts, end_ts],
    );
    match result {
        Ok(_) => {
            info!("Added {:?} to database", name);
        },
        Err(e) => {
            error!("Error Trying to insert into database :: {:?}", e);
        }
    }
}
```

*清单 11-5: 向数据库添加视频条目，位于 `src/camera/db.rs`*

### 上传视频文件

现在数据库中有了条目，我们将不得不上传文件。我们将编写代码来每小时上传一次文件。每小时，它会尝试上传数据库中的所有文件，其中包括之前上传失败的文件。一旦上传成功，文件将在云端可用。

如果连续失败或上传速度极慢，可能会出现文件系统空间不足的问题，或者因为上传过慢而尝试同时进行两个上传。我没有针对这些边缘情况编写处理程序，但应该考虑到。

让我们从每小时上传的代码开始；清单 11-6 中的代码将从 `main::run` 调用，并将生成一个线程，该线程每小时调用一个将未上传文件发送到服务器的函数。

```rust
use uuid::Uuid;
const HOURLY: u64 = 60 * 60;
const BI_MINUTE: u64 = 60 * 2;

// Send our videos hourly to the cloud
pub fn hourly_upload(device_id: String, url: String) {
    use tokio::time::{Duration, interval_at, Instant};
    db::initialize();
    tokio::spawn(async move {
        // every other minute duration
        let mut interval = interval_at(Instant::now(), Duration::from_secs(BI_MINUTE));
        loop {
            interval.tick().await;
            info!("Upload to the Server");
            let entries = db::retrieve_entries(device_id.as_str(), url.as_str(), VIDEO_DIR);
            info!("Received entries : {:?}", entries);
            match db::send_to_server(entries.unwrap(), device_id.as_str(), url.as_str(), VIDEO_DIR).await {
                Ok(_) => {},
                Err(e) => {
                    error!("Error Sending to the Server {:?}", e);
                }
            }
        }
    });
}
```

*清单 11-6: 每小时上传到服务器的代码，位于 `src/camera/mod.rs`*

你会注意到这里有一个间隔延迟；我们从现在开始计时；这是因为我们不需要在整点上传，只是希望将文件上传分散开。这个函数调用了 `send_to_server`，它是应用程序的核心工作函数；它将查询数据库中的条目并尝试上传它们。在清单 11-7 中，我们有查询所有未上传文件并尝试将它们上传到后端服务器的代码。
1.  从数据库中选择所有未上传的文件元数据。
2.  从数据库读取数据，并将其存储到 `VideoEntry` 结构体的 `Result<MappedRows>` 中。
3.  调用方法将条目发送到 `upload_svc` 进行存储。
4.  上传成功后调用，在数据库中将该条目标记为已上传。
5.  从 Pi 设备上移除底层的视频文件以节省空间。
6.  如果文件未能成功上传，它将在数据库中递增我们的计数器。如果服务器返回的状态码不是 `200`，就会发生这种情况。
7.  这也会递增计数器，但如果出现与 `upload_svc` 返回状态无关的任何其他错误，也会触发此操作。

将文件发送到服务器使用的`reqwest` crate，与我们在第 3 章接收上传文件时所用的是同一个。`reqwest` crate 确实具备进行异步处理的能力，但对于多部分表单，我们打算同步运行它。该 crate 将以`device_id`作为 URL 参数并附带文件进行上传。`device_id`用于在数据库中存储与正确设备关联的正确文件，以便我们后续能够从后端数据库将正确的视频与正确的设备对应起来。在代码清单 11-8 中，我们有`send_to_backend`函数。

*   ① 服务器上用于上传的路径；这是我们第 3 章中引用过的 URI。
*   ② 我们的多部分表单请求开始。
*   ③ 将绝对文件附加到多部分表单中。
*   ④ 创建格式为`api/url/<device_id>`的 URL。
*   ⑤ 同步发送多部分表单。
*   ⑥ 成功状态时返回`true`。

```rust
use crate::errors::HttpResult;
use log::info;
use reqwest::blocking::{multipart, Client};
use std::fs::File;
use std::io::Read;

const PATH : &str = "api/upload"; ①

pub(super) async fn send_to_backend_async(device_id: &str, url: &str, file_name: &String, full_path: &String) -> Result<bool> {
    use futures_util::{future, stream};
    let name = get_filename(file_name);
    println!("full_path :: {:?}", full_path);
    println!("file_name :: {:?}", file_name);
    println!("name :: {:?}", name);

    // 获取文件并以字节形式发送
    let file = std::fs::read(full_path);
    // 检查是否读取到文件，如果因为某些原因没有读到，文件可能已消失，
    // 那么就从数据库中删除它。实际上，你也可以改为进行某些错误状态提示。
    match file {
        Ok(f) => {
            // 需要设置 MIME 类型
            let part = reqwest::multipart::Part::bytes(f) ②
                // TODO: 需要更改，尽管只有文件扩展名重要
                .file_name(name)
                .mime_str("video/mp4")?;

            let form = reqwest::multipart::Form::new() ③
                .part("file", part);

            let client = reqwest::Client::new();
            info!("Sending >>> {:?}", format!("{}/{}/{}", url, PATH, device_id).as_str());
            let res = client
                .post(format!("{}/{}/{}", url, PATH, device_id).as_str()) ④
                .multipart(form)
                .send() ⑤
                .await?;

            if res.status() == 200 { ⑥
                Ok(true)
            } else {
                warn!("Status: {}", res.status());
                Ok(false)
            }
        },
        Err(e) => {
            warn!("Error Getting the File {:?}", e);
            Ok(true)
        }
    }
}

fn get_filename(filename: &String) -> String {
    if filename.contains("/") {
        let x: Vec = filename.split("/").collect();
        x.last().unwrap().to_string()
    } else {
        filename.to_string()
    }
}
```

在第 6 条说明中，你可以看到我们根据文件是否成功上传来返回`true`或`false`。而成功与否取决于后续的操作流程。

## 标记条目已成功上传

如果视频成功上传，我们将在数据库中将其标记为已上传，这样它就不会被再次上传，并且我们将删除该文件。在代码清单 11-9 中，我们将文件标记为已上传。

```rust
fn mark_uploaded(name: String) -> bool {
    let conn = create_conn(OpenFlags::SQLITE_OPEN_READ_WRITE).unwrap();
    let size_result = conn.execute(
        "UPDATE video_entry
        Set uploaded = 1
        Where name = ?1",
        params![name]
    );

    // 判断结果
    match size_result {
        Ok(size) => {
            if size > 0 {
                info!("Marked {:?} as uploaded", name);
                true
            }
            else {
                false
            }
        },
        Err(_) => {
            false
        }
    }
}
```

在这里，我们只是将`uploaded`字段设置为`1`来标记其已上传。

## 标记未成功上传的条目

对于未成功的条目，在代码清单 11-10 中，我们将当前的`retry_count`增加一。

```rust
fn increment(name: String, current_count: i32) -> bool {
    let conn = create_conn(OpenFlags::SQLITE_OPEN_READ_WRITE).unwrap();
    let size_result = conn.execute(
        "UPDATE video_entry
        Set uploaded = 0,
        retry_count = ?1
        Where name = ?2",
        params![current_count + 1, name]
    );

    // 判断结果，当然对此结果能做的处理不多
    match size_result {
        Ok(size) => {
            if size > 0 {
                true
            }
            else {
                false
            }
        },
        Err(_) => {
            false
        }
    }
}
```

虽然我们目前没有对这个返回值做任何处理，但你以后可以根据`retry_count`添加额外的逻辑；例如将文件分割成更小的块，或者甚至放弃尝试上传文件并通知用户。这些选项留给读者自行决定。

## 发送命令

任何物联网应用的关键之一，就是通过用户界面或移动设备将命令从服务器推送到设备。有几种方式可以实现这一点。根据设备与移动设备的接近程度，它们可能使用蓝牙或 Wi-Fi；这允许更快的接入。然而，由于许多设备设计为无论是否连接网络都能工作，因此必须通过后端进行通信，再由后端将通信路由到设备。我们在之前的章节中已经在后端和树莓派上设置了使用 MQTT 的基础设施。

在第 4 章中，我们介绍了如何发布到录音主题；该主题向消息队列推送了一条命令，用于告诉设备是开始还是停止录音。此外，如果你还记得，我们树莓派上的 MQ 应用程序是与主应用程序分开的，主应用程序负责与相机通信。除了连接我们的 MQ 以从 MQ 队列中检索命令外，我们还需要在应用程序之间建立通信；我们将使用进程间通信来实现它。在图 11-1 中，我绘制了所有这些部分之间交互的示意图。

![../images/481443_1_En_11_Chapter/481443_1_En_11_Fig1_HTML.jpg](img/481443_1_En_11_Fig1_HTML.jpg)

图 11-1 我们的应用程序交互示意图

# 进程间通信

我们在树莓派上的应用程序各自拥有独立的进程，通常我们需要在两者之间共享数据。在操作系统中，有多种实现方式；本书将采用进程间通信的方式来实现这些通信。进程间通信是操作系统提供的一种技术，允许进程之间通信和共享数据。通过进程间通信，每个应用程序要么是客户端，要么是服务器，你可以通过这些通道发送任意数量的通信。通常，进程间通信可以支持多个客户端和一个服务器，不过在我们使用的库中，服务器一次只接受一个客户端。

进程间通信的一个特点是，如果选择，应用程序可以异步通信，从而不必在通信时保持活跃状态。你的操作系统决定了进程间通信通道的通信方式；此外，这也取决于你的进程间通信实现。进程间通信可以通过套接字、文件描述符、消息队列、共享内存、内存映射文件等方式进行通信。具体实现可能会影响性能，但不会影响基本概念。

## Packet IPC

我们用于实现的库是 `packet-ipc` ([`https://github.com/dbcfd/packet-ipc`](https://github.com/dbcfd/packet-ipc))。`Packet IPC` 封装了 `crossbeam-channel` 和 `ipc-channel`，以创建易于使用的代码来构建我们的进程间通信通道。这两个底层库的使用是我选择使用 packet IPC 的主要动机。`ipc-channel` 是 Rust 中通信顺序进程的原生实现；它是 Rust 通道的多进程替代方案。它使用 Unix 的文件描述符和 Mac 的 Mach 端口作为其通道的底层实现。（注意：目前不支持 Windows。）使用这个封装库将使我们的应用程序编写起来更容易一些。

## 应用程序

让我们深入编写本节的代码。我将其大致分为四个部分：

*   接收 – 从消息队列接收录音命令
*   消息队列应用程序 – 设置进程间通信服务器
*   主应用程序 – 设置进程间通信客户端
*   进程间通信客户端与相机模块通信

一旦这四个部分连接完成，我们就能够通过后端服务器控制相机的录音。为了使用进程间通信通道，我们将在两个应用程序中添加库定义。在代码清单 11-11 中，我们定义了导入。

```
packet-ipc = "0.9.0"
```

清单 11-11 在 `Cargo.toml` 文件中定义要使用的库

### 订阅消息队列

我们为在 MQ 上订阅和发布所编写的大部分代码，与为微服务编写的代码相同。相同的代码此处不再重复，但我们会编写更新的代码。我们在编写心跳功能时已添加了发布代码，但尚未添加订阅代码。对于第 4 章中编写的 `monitor_notifications` 和 `subscribe` 函数，我们可以将其剪切并粘贴到需要的模块中。

剩下要做的就是创建一个 `recording` 模块，该模块订阅主题，允许我们检索录音，然后将其发送到 IPC 服务器。在清单 11-12 中，我们将复制并复用我们之前分解出的结构体。

```rust
#[derive(Serialize, Deserialize, Debug)]
pub enum RecordingType {
    Start,
    Stop
}
#[derive(Serialize, Deserialize, Debug)]
struct Recording {
    uuid: Uuid,
    rtype: RecordingType
}
```

清单 11-12 在 `src/actions/recording.rs` 文件中定义我们的 Recording 结构体

在这里，我们将有一个录音类型，它告诉设备是启动还是停止应用程序。在清单 11-13 中，我们将订阅主题 `recording/<uuid>`；UUID 是设备 ID。这是区分器，允许设备只接收针对该特定设备的通信，而不是所有设备的通信。JSON 会被带回并解码，然后将 `Start`/`Stop` 录音类型发送给 IPC。

虽然我们这里不会实现，但在实际应用中，你应该在证书级别应用更多的认证，确保只有该证书才能访问该设备 ID。这是因为你不希望用户弹出 Pi，然后使用证书订阅所有的录音命令。这可能会带来严重的隐私问题。

*   ① 使用唯一模块名实例化客户端。
*   ② 要订阅的主题名称是 `recording` 加上设备 ID。
*   ③ 订阅该主题。
*   ④ 使用返回的通知进行监控，并传递给 `process` 函数处理通知响应。
*   ⑤ 当有消息发送到该主题时将调用的函数。
*   ⑥ 将消息分解为字符串。
*   ⑦ 将字符串转换成我们的 `Recording` 结构体。
*   ⑧ 调用尚未构建的 `ipc` 处理程序，仅发送 `Start` 或 `Stop` 命令。

```rust
const MOD_NAME: &str = "recording";
pub fn monitor(config: &MqttClientConfig, device_id: &Uuid) {
    let (mut mqtt_client, notifications) = create_client(&config, MOD_NAME).unwrap(); ①
    info!("Subscribe to recording monitor ...");
    let topic = format!("recording/{:?}", device_id); ②
    subscribe(&mut mqtt_client, topic.as_str(), QoS::AtMostOnce); ③
    debug!("Monitor the notifications ... ");
    monitor_notifications(notifications, process); ④
}
/**
* 将录音提交给其他应用程序
*/
pub fn process(topic: String, pl: Vec<u8>) { ⑤
    use serde_json::{Value};
    info!("Process Recording :: {}", topic);
    let pl = String::from_utf8(pl); ⑥
    match pl {
        Ok(payload) => {
            let mut recording: Recording = serde_json::from_str(payload.as_str()).unwrap(); ⑦
            crate::ipc::send(recording.rtype) ⑧
        },
        Err(error) => {
            error!("Error sending the payload: {:?}", error)
        },
    };
}
```

清单 11-13 在 `src/actions/recording.rs` 文件中定义录音的订阅

你会注意到我们这里处理的是 JSON 而不是 Protobuf；原因是我们只将心跳代码转换成了 Protobuf，而没有转换录音代码。但如你所见，复制消息比复制结构体更简洁。这里要意识到我们只处理两个命令；如果我们想扩展或拥有一个完整的命令模块，我们可以将其放在这里。

我们在这里分解字符串；稍后你会看到，我们在 IPC 上发送了一个字符串，因此如果命令是更复杂的 JSON，我们本可以在 IPC 的客户端分解消息。

### IPC 服务器端

IPC 服务器创建一个服务器，但在有客户端连接之前无法发送任何数据。我们将在 MQ 一侧设置服务器，然后以数据包的形式发送数据。当客户端创建服务器连接时，它会创建一个唯一的文件描述符；客户端需要知道这个文件描述符才能检索数据包。这允许我们在同一系统上拥有多个客户端/服务器架构（尽管我们只使用一个）。为了确定这种架构，我们将把文件位置写入一个文件描述符，客户端稍后可以检索并使用它来订阅客户端。

在清单 11-14 中，我们创建服务器连接，将字符串转换为字节数组，并在服务器上发送数据包，等待客户端连接并检索。

*   ① 定义包含我们文件描述符的文件位置。
*   ② 创建到服务器的连接。
*   ③ 将字符串转换为用作有效载荷的字节数组。
*   ④ 从服务器发送数据包，将时间戳设置为当前时间。
*   ⑤ 创建一个新的服务器连接。

# IPC 服务器与客户端实现

```rust
const file_location: &str = "/tmp/pi_upc_server_name_file"; ①
pub fn send(recording: RecordingType) {
    // 锁定服务器并使用
    let mut server_tx = init().expect("Failed to accept connection"); ②
    let payload = format!("{:?}", recording); ③
    let x = payload.as_bytes();
    server_tx
        .send(&vec![Packet::new(std::time::SystemTime::now(), x.to_vec())]) ④
        .expect("Failed to send");
}
/**
* 初始化将要使用的服务器连接。
*/
pub fn init() -> Result<ServerTx, Error> {
    // 启动服务器
    let server = Server::new().expect("Failed to create server"); ⑤
    let server_name = server.name().clone();
    file::write(file_location.to_string(), &server_name);
    info!("Server Name :: {:?}", server_name);
    return server.accept()
}
```

清单 11-14
在 `src/ipc.rs` 文件中定义 IPC 服务器

在第 4 点中，我们发送数据包的地方，我们本可以发送多个数据包。这在你要堆叠发送给客户端的命令或需要解析成单独字符串发送的场景下很有效。现在 Pi MQ 已经工作，我们将把注意力转向客户端。

## 客户端

在客户端，我们需要更新 `video` 模块，以监听 IPC 通道，从而了解如何更新录制状态。让我们梳理一下需要做什么以及如何实现。我们已经编写了代码来对视频进行持续循环。这段视频负责录制并保存文件。以下是集成开始和停止视频功能的步骤：
1.  创建一个变量来指示我们是否正在录制。
2.  创建另一个变量来指示我们是否应该录制（即，来自 IPC 的停止录制消息）。
3.  生成一个循环来监视该 IPC 客户端。
4.  在循环中根据录制变量执行操作。

这两个变量的用途稍后会变得清晰，使用它们可以让我们在收到停止命令时，无限地将视频写入文件。因为如果不这样做，视频可能会因重启而丢失，或者可能永远无法上传。

让我们从在上一章创建的公开函数 `run_face_detect()` 开始。在启动我们制作的视频循环之前，我们将创建两个变量。第一个将用 `Arc<Mutex<String>>` 包装。这将允许我们为字符串创建一个线程安全的包装器。现在我们需要让多个线程访问它，此外，我们还需要在主录制循环之外更新它。为此，我们将克隆 `Arc<Mutex<String>>`；克隆它使我们能够保留对底层字符串的引用，但克隆的是 Arc 包装器。在清单 11-15 中，我们摘录了 `run_face_detect()` 的一部分。

*   ① 创建围绕字符串变量的 `Arc<Mutex<String>>` 包装器，默认值为开始视频录制。
*   ② 克隆该变量，以便在想要监视 IPC 服务器并进行更新时使用。
*   ③ 调用一个函数，该函数将创建 IPC 客户端以连接到服务器。
*   ④ 处理录制的函数，传递一个对 `recording_execute` 的引用，我们可以用它来测试是否已录制。

```rust
let recording_execute: Arc<Mutex<String>> = Arc::new(Mutex::new(START.to_string())); ①
let recording_monitor = recording_execute.clone(); ②
monitor_controls(recording_monitor); ③
match handle_video(face, show_window, ④
    writer, frames_per_file, last_face_detect_time,
    face_tx, size, window, fps,
    cam, &recording_execute) {
    // 仅在出错时返回
    Ok(_) => {},
    Err(e) => {
        error!("处理视频时出错 :: {:?}", e);
    }
};
```

清单 11-15：为我们的视频监控更新 `run_face_detect()`，位于 `src/camera/video.rs` 文件中。

现在我们只需要编写 `monitor_controls()` 的代码，并更新 `handle_video()` 中检查是否已录制的部分。

### IPC 客户端

让我们从编写 IPC 客户端代码开始。客户端将生成一个线程，该线程将持续尝试连接到服务器并接收来自服务器的数据包。如果检索到数据包，我们将数据包的内容设置到我们刚才讨论的 `recording_monitor` 变量中。通常情况下，我们可能没有任何东西可以连接，因此客户端连接会失败；这是正常现象，我们会让错误优雅地退出。由于我们希望这在虚拟实时中发生，我们将每秒检查一次线程；我们可以根据性能增加这个间隔，实际上，我们可以将时间间隔设置得更长，并在存储到 Pi 之前先修剪视频。

连接到客户端并接收数据包是一个两步过程：
1.  我们将客户端连接到服务器并从它那里接收数据包，将每个数据包推送到一个堆栈上，然后返回该堆栈。
2.  我们将所有数据包连接在一起，得到一个结果向量，然后处理这些数据包。

第一部分处理客户端连接和检索，第二部分处理对数据包执行操作。对我们来说，操作只是返回存储的值，因为我们只期望并允许从 MQ 的每条消息对应一个数据包。我们提到服务器可以发送多个数据包；因此，在客户端代码中，我们可以期望一次接收多个数据包，并将所有这些数据包推送到等待的异步处理器。在清单 11-16 中，我们定义了 `monitor_controls()` 函数，并连接和处理数据包。

*   ① 生成一个持续的线程来循环创建客户端以连接到服务器，检查是否有任何数据包被推送。
*   ② 让线程休眠一秒，以免我们试图终止该进程。
*   ③ 检索服务器文件描述符以了解要连接到什么。
*   ④ 基于服务器文件描述符名称创建客户端连接。
*   ⑤ 从已连接的客户端接收数据包。
*   ⑥ 使用来自已接收连接的值，并将返回的字符串推送到我们的数据包上。
*   ⑦ 迭代客户端接收的数据包。
*   ⑧ 检索第一个数据包，这也将是我们唯一拥有的数据包。
*   ⑨ 在 `Arc<Mutex<String>>` 上将锁定该值以便写入。
*   ⑩ 将数据包中的值写入解引用后的位置。

```rust
fn monitor_controls(recording_monitor: Arc<Mutex<String>>) {
    use std::{str,fs};
    use packet_ipc::{AsIpcPacket, Client, Error, IpcPacket, Packet, Server};
    use std::{thread, time};
    let one_second = time::Duration::from_secs(1);
    thread::spawn(move || { ①
        loop {
            thread::sleep(one_second); ②
            let server_name = fs::read_to_string(file_location.to_string()).unwrap(); ③
            let client_res = Client::new(server_name.clone()).map(|mut cli| { ④
                let mut packets = vec![];
                // 推送一个数据包
                // 这包含了从客户端接收到的信息
                let val = cli.recv(1); ⑤
                info!("推送一个数据包! :: {:?}", val);
                // 可以持续接收直到返回"无数据包"
                packets.push(val); ⑥
                packets
            });
            match client_res {
                Ok(res) => {
                    info!("等待 ...");
                    let res: Result<Vec<IpcPacket>, Error> = res.into_iter().collect(); ⑦
                    let res = res.expect("获取数据包失败");
                    let packets = res[0].as_ref().expect("无消息"); ⑧
                    let data = packets[0].data();
                    info!(">> {:?}", str::from_utf8(data).unwrap());
                    let value = str::from_utf8(data).unwrap();
                    let mut guard = recording_monitor.lock().unwrap(); ⑨
                    *guard = value.to_string(); ⑩
                },
                Err(e) => {}
            }
        }
    });
}
```

### 清单 11-16: 定义 IPC 客户端，位于 `src/camera/video.rs` 文件中。

将数据包写入解引用后的位置，将允许 `recording_execute` 获取该值并进行处理。此线程将持续运行，并且仅在接收到新值时更新开始或停止的命令。

#### 在视频循环中集成

最后，我们将把 `recording_execute` 的使用集成到视频循环中，以确定何时开始和停止录制。我们需要针对几种不同的场景进行编码。当此循环运行时，你拥有当前是否正在录制的状态，以及我们是否应该录制的状态，我们需要在多种场景下协调这两种情况；这些场景如下：
1.  **应用程序当前正在录制且应用程序应该录制**。这是正常的录制状态；不要更改我们之前编码的任何内容。在这里，你只需检查是否已达到 `frames_per_file`，如果达到，则开始新的录制。如果未达到，则继续。
2.  **应用程序当前正在录制但应用程序不应该录制**。在这种情况下，你需要停止循环录制，并释放文件以将文件写入到 Pi。
3.  **应用程序当前没有录制但应用程序应该录制**。在这种情况下，开始录制并将录制状态设置为 true。

在清单 11-17 中，我们在现有的视频写入代码周围封装实现了这些规则。
*   ① 处理应用程序正在录制且应该录制的第一种用例。
*   ② 处理应用程序正在录制但不应该录制的第二种用例。
*   ③ 处理应用程序没有录制但应该录制的第三种用例。

## HomeKit

如果你不熟悉 HomeKit，那可能是因为你没有 iPhone。HomeKit 是苹果公司用于连接智能家居设备的软件。HomeKit 作为一个令人印象深刻且雄心勃勃的项目启动，旨在以安全的方式连接所有设备。该项目首次发布时，任何硬件设备都需要一个加密协处理器才能连接和使用。这保证了设备之间的安全通信，并提供了更高的隐私性。我们显然没有加密协处理器，但在 iOS 11 中，这一点发生了改变，允许使用加密的软件认证。HomeKit 的工作原理是通过蓝牙或 Wi-Fi 连接设备和中枢。中枢整合了有关设备的所有信息，不仅让你能够控制它们，还可以通过定时器、规则等创建场景来激活或停用它们。

与竞争对手谷歌和亚马逊相比，苹果 HomeKit 的独特之处在于中枢与设备的交互方式。虽然其他系统也有中枢，但它们通常只是作为通往后端服务器的通道。你所有的数据和记录都会被发送到这些服务器，你所有的操作都会被记录；因此，其他提供商能够更容易地追踪你。这也是为什么他们能够更容易地构建和了解你的互动、你的进出时间等等。而使用 HomeKit，这是一个完全安全的世界。对于注重隐私的人来说，这很有吸引力，因为它仍然提供了优秀的用户界面和生态系统，而无需放弃你的安全性。

通常，要创建一个完全稳定、可商业销售的系统，你必须经历更多苹果的繁琐流程。但是，他们确实允许测试和个人使用自己的一套工具。我们将利用这一点来为我们的 Raspberry Pi 添加 HomeKit。

正如我们之前提到的，我们将使用 HomeKit 来添加温度和运动传感器读数。温度来自我们的 Pi，与我们在 LED 屏幕上显示的温度相同。运动传感器则有点棘手。虽然我们可以添加一些代码来确定帧与帧之间甚至每隔五帧的变化，但我们打算使用运动传感器指示器来指示何时进行人脸检测。这提供了一个有趣的用例，也让我们更容易地在已经编写的代码中进行拦截。

### HomeKit Accessory Protocol (hap-rs)

`hap-rs` 主要是一个用纯 Rust 构建的项目，用于通过 Wi-Fi（基于 IP）让 Rust 代码与 HomeKit 设备通信。目前不支持蓝牙协议。我说“主要是纯 Rust 应用程序”，是因为虽然这个 crate 是用 Rust 编写的，但它确实使用了 `ring` 作为依赖项来执行与 HomeKit 中枢通信所需的所有加密/解密操作。而 `ring` 在底层使用了 Rust、C 和汇编语言的混合。该 crate 的当前版本 ([`https://github.com/ewilken/hap-rs`](https://github.com/ewilken/hap-rs)) 确实使用了 `ring` 14.x；我已经 fork 了该仓库并将代码更新到了 `ring` 16.x，以便我们可以将代码用于我们现有的 Pi 应用程序中。我们可以通过清单 11-18 使用该依赖项。

```toml
hap = "0.0.10"
```

*清单 11-18: 在 `Cargo.toml` 文件中定义 `hap-rs`。*

该代码使用了自定义代码和自动生成代码的组合。大部分自定义代码用于配置和通信，而自动生成代码用于定义配件及其特性。在 `hap-rs` 代码库中，目前支持通过代码生成支持 31 种配件。除了四种外，其余的都得到了完整特性的全面支持。已定义但当前不支持的配件如下：

### 配件

*   IP 摄像头
*   光传感器
*   恒温器
*   视频门铃

这些功能未完全支持的主要原因是其实现需要的不仅仅是自动生成代码所能提供的。如果你好奇，可以在 [`https://github.com/ewilken/hap-rs/issues/11`](https://github.com/ewilken/hap-rs/issues/11) 追踪相关问题，甚至可以提交你自己的补丁。你会注意到 IP 摄像头是其中之一，这就是为什么我们在 Pi 交互中使用运动传感器作为设备，而不是 IP 摄像头。

```rust
fn is_record(command: &Arc<Mutex<String>>) -> bool{
    let c = &*command.lock().unwrap();
    let cmd = c.as_str();
    match cmd {
        START => true,
        STOP => false,
        _ => false
    }
}
fn dont_record(command: &Arc<Mutex<String>>) -> bool {
    let c = &*command.lock().unwrap();
    let cmd = c.as_str();
    match cmd {
        START => false,
        STOP => true,
        _ => true
    }
}
fn record(writer: &mut VideoWriter, frames_per_file: f64, size: core::Size, fps: f64,
          recording_execute: &Arc<Mutex<String>>, i: &mut f64, start_time: &mut DateTime<Utc>,
          is_recording: &mut bool, mut frame: &mut Mat, file_name: &mut String) -> opencv::Result<()> {
    // 当前正在录制，且未收到停止命令
    if *is_recording
        && is_record(&recording_execute) { ①
        // 释放并重新启动文件
        // 使用该文件在本地写入
        writer.write(frame)?;
        if *i == frames_per_file {
            info!("Created File : from {:?} to {:?}", start_time, Utc::now());
            writer.release()?;
            *file_name = create_file_name();
            *writer = videoio::VideoWriter::new(&file_name.as_str(), fourcc(), fps, size, true)?;
            db::add(&file_name, *start_time, Utc::now());
            *start_time = Utc::now();
            *i = 1f64;
        }
        else {
            *i = 1f64 + *i;
        }
    }
    // 正在录制但收到了停止命令
    // 因此将 is_recording 设置为 false 并释放文件
    else if *is_recording
        && dont_record(&recording_execute) { ②
        // 停止录制并保存到文件
        *is_recording = false;
        writer.release()?;
        db::add(&file_name, *start_time, Utc::now());
    }
    // 当前没有录制，但需要再次开始
    else if !*is_recording
        && is_record(&recording_execute) { ③
        *is_recording = true;
        *start_time = Utc::now();
        *file_name = create_file_name();
        *writer = videoio::VideoWriter::new(&file_name.as_str(), fourcc(), fps, size, true)?;
        *i = 1f64;
    }
    else {
        warn!("Not supported.");
    }
    Ok(())
}
```

*清单 11-17: 在 `src/camera/video.rs` 文件中，使用 `recording_exercise` 变量更新 `record` 函数。*

至此，后端服务器就可以与我们的 Pi 进行通信，并开始和停止摄像头录制了。

# HAP 与 HomeKit 集成

我在这里已经多次提到`配件`；让我们来谈谈 HAP 的工作原理以及我们与之通信的接口点是很有益处的。在文档中，每个`配件`由多个`服务`组成，而每个服务又由多个`特征`组成。这可能会让人有点困惑，因为我们在抽象概念中称为`配件`的东西在代码中是手动定义的，而我们在这里称为`服务`的东西在代码中却被称为`配件`。

让我们以像 Ecobee 这样的恒温器为例。Ecobee 恒温器由两个配件组成：一个`thermostat`（恒温器）配件和一个`motion`（运动）配件，每个配件都会在 Homekit 上显示为一个独立的设备。这些配件本身又由多个`特征`组成。这些特征用于设备的显示和控制。

在表 11-2 中，我们列出了`thermostat`的特征。

**表 11-2**

恒温器的特征

| 名称 |
| --- |
| `current_temperature` |
| `cooling_threshold_temperature` |
| `current_relative_humidity` |
| `heating_threshold_temperature` |
| `target_heating_cooling_state` |
| `target_relative_humidity` |
| `target_temperature` |
| `temperature_display_units` |

所有这些单元都将可以访问；此外，`motion`传感器的特征在表 11-3 中。

**表 11-3**

运动传感器的特征

| 名称 |
| --- |
| `motion_detected` |
| `status_active` |
| `status_fault` |
| `status_low_battery` |
| `status_tampered` |

这些特征各自与 HomeKit 应用程序交互，并且是 Rust crate 与应用程序交互的方式。每个特征可以定义两种方法：一个`on_read`和一个`on_update`。每当 Homekit 需要从代码中读取当前状态时，就会使用`on_read`。一个例子是温度；当需要读取温度时，Homekit 会调用`on_read`方法并获取返回的值。

每当 Homekit 需要向 Rust 代码发送一个值时，就会使用`on_update`。例如，在恒温器上，你想要设置温度；你在 HomeKit 上设置的温度将被发送到 Rust 代码。结合使用这两者，使我们能够创建与 Rust 代码和 HomeKit 交互的完整闭环。

## 创建我们的 HomeKit

对于我们的 Homekit Pi 设备，我们将在一个新的`homekit`模块中实现运动传感器和温度传感器。为了创建 Homekit 集成，在代码清单 11-19 中，我们需要定义每个配件，然后创建一个配置文件来定义 Pi。

- ① 创建总体配置，定义设备在添加到 Homekit 时显示的名称。
- ② 使用该配置创建一个 IP 传输层。
- ③ 添加恒温器配件。
- ④ 添加运动配件。

```rust
let config = Config { ①
    name: "Rasp Pi".into(),
    category: Category::Thermostat,
    ..Default::default()
};
debug!("What's the pin :: {:?}", config.pin);
// 添加我们的传输层以启动
let mut ip_transport = IpTransport::new(config).unwrap(); ②
ip_transport.add_accessory(thermo).unwrap(); ③
ip_transport.add_accessory(motion).unwrap(); ④
// 生成 Homekit 监控的启动任务
tokio::spawn(async move {
    debug!("IP Transport started");
    ip_transport.start().unwrap(); ⑤
});
```

**代码清单 11-19**

在`src/homekit.rs`文件中定义 Pi 配置。

我们稍后会定义那两个配件，但配置的第一部分很有趣；还有一个`pin`字段，用于连接设备时使用。如果未设置，默认为`11122333`。我们这里没有设置它，因为它不起作用（在[`https://github.com/ewilken/hap-rs/issues/15`](https://github.com/ewilken/hap-rs/issues/15)中有简要提及）。所以目前就使用默认值吧。

## 实现通用温度传感器

我们通常在本书中不会这样做；通常我们会直接进入该章节的代码，但这次由于涉及的活动部件比较复杂，我们将稍微分解一下。让我们看看温度传感器功能是如何工作的。你所有可用的配件都将在`hap::accessory`中。

我们可以在代码清单 11-20 中从该配件实例化一个温度传感器结构体开始。

```rust
let mut thermo = temperature_sensor::new(Information {
    name: "Thermostat".into(),
    ..Default::default()
}).unwrap();
```

**代码清单 11-20**

定义温度传感器。

这创建了恒温器传感器，并结合前一个代码清单中的代码，它被连接起来以显示在 Homekit 中。但仅此而已；没有设置或传输任何值。为了与 Homekit 交互，你需要实现两个特质（trait）之一：

- `hap::characteristic::Readable` – 用于处理任何从 Homekit 读取的事件
- `hap::characteristic::Updatable` – 用于处理任何由 Homekit 更新的事件

在代码清单 11-21 中，我们将创建一个结构体来保存温度读数，并允许通过我们提到的两个特质进行设置和更新。

- ① 设置一个结构体，以 32 位浮点数形式保存温度值。
- ② 使用`f32`类型值实现`Readable`特质。
- ③ 实现读取温度并读取结构体值的函数。
- ④ 使用`f32`类型值实现`Updatable`特质。
- ⑤ 实现读取温度并更新结构体值的函数。
- ⑥ 该函数仅在值被更改时更新，并将`self.temp`更改为新值。

```rust
#[derive(Clone)]
pub struct Temperature {
    temp: f32, ①
}
impl Readable for Temperature { ②
    fn on_read(&mut self, _: HapType) -> Option<f32> { ③
        println!("On read temp.");
        Some(self.temp)
    }
}
impl Updatable for Temperature { ④
    fn on_update(&mut self, old_val: &f32, new_val: &f32, _: HapType) { ⑤
        println!("On updated temp from {} to {}.", old_val, new_val);
        if new_val != old_val { self.temp = *new_val; } ⑥
    }
}
```

**代码清单 11-21**

定义温度结构体。

需要注意的一点是`f32`；为什么是`f32`？这完全取决于我们要应用特质的对象类型。温度使用`f32`；如果这是一个运动传感器，我们会使用布尔值。

最后一步是将其与我们最初创建的配置连接起来。在代码清单 11-22 中，我们连接应用程序。

```rust
let thermometer = Temperature { temp : 22.2 };
// 还有一个 status_active
thermo.inner.temperature_sensor.inner.current_temperature.set_readable(thermometer.clone()).unwrap();
thermo.inner.temperature_sensor.inner.current_temperature.set_updatable(thermometer.clone()).unwrap();
```

**代码清单 11-22**

将我们的温度结构体与 Homekit 集成。

我们使用默认值实例化结构体。`set_readable`和`set_updatable`各自接受一个参数，该参数是实现了`Readable`和`Updatable`特质的结构体，在我们的例子中，我们创建的`Temperature`结构体满足这两个特质。

通过这一步，我们将拥有一个可以更新和显示默认值的温度计。如果你深入研究这段代码，可能会问一个问题：我们该如何设置它呢？运动检测基于我们视频代码中的人脸检测，而温度则基于我们应用到`manager`模块的大气传感器。为了实现这一点，我们将利用更多的`tokio`通道来创建交互，这样基本上我们就可以创建发送和接收命令的机制。

## 实现温度传感器

让我们从温度配件开始，首先实现相应的代码。为了让配件正常工作，我们将在 `on_read` 调用中请求管理器为我们查找数据。为此，我们将利用现有的通道并添加一个额外的命令。但我们还将创建一组新的通道，使管理器能够在收到请求后向 HomeKit 广播数据。我在图 11-2 中图示了这种交互。

![图 11-2](img/481443_1_En_11_Fig2_HTML.png)

图 11-2 HomeKit 与大气温度交互示意图

我们将向管理器发送一个专用于温度的发射器，并将相应的接收器发送给 HomeKit，以便这两个通道能够通信。由于这是一次性的通信通道，我们不需要像 `mpsc` 那样笨重的机制；相反，我们将使用另一个通道 `toko::sync::watch`；这种单生产者、多消费者通道只保留最后发送的值，这对我们来说很好，因为我们只关心最近的温度读数。在你的 `main.rs` 中，你需要将清单 11-23 中的代码添加到 `run` 函数中。

```rust
let (temp_tx, mut temp_rx) = watch::channel(25f32);
```

清单 11-23 在文件 src/main.rs 中创建一个默认值为 25 的新通道

然后你需要将 `temp_rx` 传递给 HomeKit 模块，将 `temp_tx` 传递给管理器模块。在 HomeKit 内部，我们不需要 `on_update`，因为更新不是由 HomeKit 设备驱动的；相反，我们只需要一个 `on_read`，此外，该结构体将不保留温度的任何值状态，因为我们不需要接收该信息。该结构体需要维护的是允许跨模块通信的 `rx` 和 `tx` 值。在清单 11-24 中，我们创建了结构体和 `on_read` 调用。

*   `①` 用发送器和接收器实例化结构体。
*   `②` 调用我们的方法来接收温度。
*   `③` 向管理器发送我们的温度发送请求。
*   `④` 接收返回的值，解包并返回。

```rust
pub struct Temperature {
    rx: TempRx,
    tx: Tx,
}
impl Temperature {
    fn new(mut tx: Tx, rx: TempRx) -> Temperature {
        Temperature { ①
            tx,
            rx
        }
    }
}
impl Readable for Temperature {
    fn on_read(&mut self, _: HapType) -> Option {
        debug!("On read temp.");
        //let value = get_temperature(self.tx, &mut self.rx);
        let val : f32 = get_temperature(&mut self.tx, &mut self.rx); ②
        Some(val)
    }
}
#[tokio::main]
async fn get_temperature(tx: &mut Tx, rx: &mut TempRx) -> f32 {
    send(tx, Action::SendTemperature).await; ③
    let val = rx.recv().await; ④
    val.unwrap()
}
```

清单 11-24 `Temperature` 结构体和 `Readable` 实现，位于文件 src/homekit.rs

这里的 `send` 与我们之前章节中使用的发送操作命令的 `send` 相同。这使我们能够在不违反任何借用规则的情况下进行跨线程通信，从而保证线程和内存安全。此外，我们还需要在清单 11-25 中的 `initialize` 函数里实例化该结构体。

```rust
let thermometer = Temperature::new(temp_cmd_tx, temp_rx);
thermo.inner.temperature_sensor.inner.current_temperature.set_readable(thermometer).unwrap();
```

清单 11-25 在文件 src/homekit.rs 中实例化温度结构体

回想一下，在之前的清单中，我们已经使用 `thermo` 添加了配件。最后需要完成的是实现管理器。这需要两处更新，一处是在清单 11-26 中创建 `send_temperature` 方法。

```rust
fn send_temperature(atmospheric: &Arc>, temp_tx: &TempTx) {
    let mut atmo = atmospheric.lock().unwrap();
    let temp = atmo.get_temperature_in_c();
    temp_tx.broadcast(temp);
}
```

清单 11-26 在文件 src/homekit.rs 中创建 `send_temperature` 函数

现在，在我们之前创建的匹配器中，为 `SendTemperature` 动作添加一个捕获，调用我们刚创建的函数，如清单 11-27 所示。

```rust
Action::SendTemperature => {
    send_temperature(&atmospheric, &temp_tx)
},
```

清单 11-27 在文件 src/homekit.rs 中创建 `send_temperature` 函数（匹配部分）

至此，你的 HomeKit 将能够从树莓派获取温度并返回到你 iOS 设备上的 HomeKit 应用。

## 实现运动传感器

让我们继续实现运动传感器；运动传感器将检测摄像头捕捉到的任何面部运动。因此，当它检测到运动时，意味着你正在看摄像头，当没有检测到时，则没有。这段代码看起来与温度代码非常相似，正如你在图 11-3 中看到的，它具有相同的基本调用框架。

![图 11-3](img/481443_1_En_11_Fig3_HTML.png)

图 11-3 HomeKit 与运动检测交互示意图

更大的差异在于管理器本身。管理器无法访问其他模块来查询是否检测到人脸。相反，人脸检测是在视频循环中处理的。为了解决这个问题，我们将在视频循环中添加另一个通道，允许从传感器回传通信到管理器，告诉管理器当前是否检测到人脸。在图 11-4 中，我们展示了这个循环。

![图 11-4](img/481443_1_En_11_Fig4_HTML.png)

图 11-4 人脸检测信号示意图

这将要求我们在 `main` 中再定义两个通道：

1.  用于通知管理器检测到人脸
2.  用于 HomeKit 请求了解是否检测到人脸

在清单 11-28 中，我们添加了这两个通道。

```rust
let motion_cmd_tx: Tx = tx.clone();
// 基本上类似于一个观察者，但我们需要观察者未提供的某些功能
// 此设置为单生产者/消费者
let (face_tx, face_rx) = mpsc::channel(1);
// 人脸检测器，用于单生产者单消费者
// oneshot 不能在循环中使用，它是为一次性操作设计的
// let (motion_tx, motion_rx) = oneshot::channel::();
let (motion_tx, motion_rx) = watch::channel(false);
```

清单 11-28 在文件 src/homekit.rs 中添加两个用于传递人脸和运动信息的额外通道

你会注意到我们确实对人脸检测使用了 `mpsc::channel`；这是因为其工作所需的某些特性在 `watch::channel` 中没有；我们确实将其保持为一个容量为一的通道，因为我们只关心最近的请求。有了这个，我们还将传递这些变量：

*   `face_tx` – 发送到视频模块的人脸发送器，以便我们可以发送人脸检测更新。
*   `face_rx` – 发送到管理器模块的人脸接收器，用于从视频接收人脸检测状态。
*   `motion_tx` – 发送回 HomeKit 的运动状态发射器。

# 运动检测模块

## 视频模块

从视频模块开始，我们将在每次循环中向管理器发送一个异步请求，询问是否检测到人脸。在清单 11-29 中，我们展示了 `handle_video` 函数的一部分。

*   ① 如果未检测到人脸，发送 `false`；如果检测到，则发送 `true`。

```rust
face.detect_multi_scale(
...
    // 如果检测到任何人脸，在此处发送人脸检测结果
    if faces.len() == 0 { ①
        send(&mut face_tx, false);
    } else {
        send(&mut face_tx, true);
    }
```

清单 11-29

在文件 `src/camera/video.rs` 中添加用于传递人脸和运动信息的额外通道（代码片段）

## 管理器模块

这段代码将直接馈送到管理器模块，但不在与我们的动作相同的循环中执行。相反，我们将借鉴之前使用命令对象的方式，设置一个变量供两个循环使用。在运行常规的管理器接收器之前，我们将在 `run` 函数中启动一个线程，该线程等待面部发送器并相应地更新运动变量。在代码清单 11-30 中，我们展示了将放置在 `run` 函数开头的代码。

*   设置两个变量：一个供面部接收器使用，另一个用于运动检测。

*   设置运动变量以记录是否检测到面部。

```
let motion = Arc::new(Mutex::new(false)); ①
let motion_set = motion.clone();
// 接收运动信息
// 生成一个任务来管理计数器
tokio::spawn(async move {
while let Some(movement) = face_rx.recv().await {
let mut m = motion_set.lock().unwrap(); ②
*m = movement;
}
});
代码清单 11-30
在管理器中检查运动，文件位于 src/manager.rs
```

现在我们已经检测到运动，让我们趁还在管理器模块中，添加类似于 `SendTemperature` 的代码来返回运动检测结果。由于之前已经介绍过温度相关的实现，这里就不详细展开了。在代码清单 11-31 中，我们展示了运动动作以及 `send_motion` 函数。

```
Action::SendMotion => {
send_motion(&motion, &motion_tx);
}
...
fn send_motion(motion: &Arc<Mutex<bool>>, mut tx: &MotionTx) {
let m = motion.lock().unwrap();
tx.broadcast(*m);
}
代码清单 11-31
在管理器中接收运动请求并发送，文件位于 src/manager.rs
```

## Homekit 模块

现在来看最后一部分，即 Homekit 模块的更新。在这里，我们需要为我们的结构体实现 `Readable` trait 并接收返回的运动检测。这段代码与温度相关的代码几乎完全相同，只是名称略有不同，并且我们使用的是布尔值而不是浮点数（`float32`）。在代码清单 11-32 中，我们展示了运动检测的代码。

```
pub struct Motion {
rx: MotionRx,
tx: Tx,
}
impl Motion {
fn new(mut tx: Tx, rx: MotionRx) -> Motion {
Motion {
rx,
tx
}
}
}
impl Readable for Motion {
fn on_read(&mut self, _: HapType) -> Option<bool> {
debug!("On read motion.");
//let value = get_temperature(self.tx, &mut self.rx);
let val : bool = get_motion(&mut self.tx, &mut self.rx);
Some(val)
}
}
#[tokio::main]
async fn get_motion(tx: &mut Tx, rx: &mut MotionRx) -> bool {
send(tx, Action::SendMotion).await;
let val = rx.recv().await;
val.unwrap()
}
fn initialize(...) {
...
let mut motion = motion_sensor::new(Information {
name: "Motion".into(),
..Default::default()
}).unwrap();
let motion_detect = Motion::new(motion_cmd_tx, motion_rx);
motion.inner.motion_sensor.inner.motion_detected.set_readable(motion_detect).unwrap();
...
}
代码清单 11-32
为 Homekit 实现运动检测，文件位于 src/homekit.rs
```

以上包含了运动检测的代码及其实例化。至此，我们已经将所有代码和部件整合在一起，以创建我们的 Homekit 环境；接下来是将其连接到我们的 Homekit。

### 添加到 Homekit

最后，让我们将其与 Homekit 整合；我将通过一些截图逐步指导你如何操作。首先，在本地启动你的应用程序，或者部署到树莓派（Pi）上并从那里启动。

打开 Homekit，在右上角点击 “+” 按钮；你将看到 “添加配件” 或 “添加场景” 的选项，如图 11-5 所示。

![../images/481443_1_En_11_Chapter/481443_1_En_11_Fig5_HTML.jpg](img/481443_1_En_11_Fig5_HTML.jpg)

图 11-5

显示添加配件选项的屏幕截图

点击 “添加配件”；这将带你到一个提供多个选项的屏幕。在我们的情况下，由于这是一个自定义的非认证设备，我们没有代码可以扫描；点击 “我没有代码或无法扫描”，如图 11-6 所示。

![../images/481443_1_En_11_Chapter/481443_1_En_11_Fig6_HTML.jpg](img/481443_1_En_11_Fig6_HTML.jpg)

图 11-6

添加你的配件的屏幕截图

这里将显示从本地网络广播的多个选项。确保你的 iOS 设备与树莓派（Pi）位于同一网络上，它应该会显示出来。在图 11-7 中，你将看到 “Rasp Pi”。

![../images/481443_1_En_11_Chapter/481443_1_En_11_Fig7_HTML.jpg](img/481443_1_En_11_Fig7_HTML.jpg)

图 11-7

可供添加的设备

你会注意到它有一个恒温器图标；这是我们通过配置中选择的类别决定的。点击它后，你会看到一个警告，提示它是 “未经认证的配件”，这是因为它是一个自研的应用程序。

添加后，你将看到一条消息，如图 11-8 所示，提示正在添加树莓派；此时，我们的树莓派和 Homekit 之间的通信开始建立（如果你以调试模式运行应用程序，你会看到相关的消息）。

![../images/481443_1_En_11_Chapter/481443_1_En_11_Fig8_HTML.jpg](img/481443_1_En_11_Fig8_HTML.jpg)

图 11-8

添加 Rasp Pi 的显示消息

接受后，你将看到两个屏幕，提示添加传感器以及你想将传感器添加到哪个房间。在图 11-9 中，我们正在添加恒温器传感器。

![../images/481443_1_En_11_Chapter/481443_1_En_11_Fig9_HTML.jpg](img/481443_1_En_11_Fig9_HTML.jpg)

图 11-9

添加 Rasp Pi 恒温器传感器

在图 11-10 中，我们正在添加运动传感器。

![../images/481443_1_En_11_Chapter/481443_1_En_11_Fig11_HTML.jpg](img/481443_1_En_11_Fig11_HTML.jpg)

图 11-11

我们的 Rasp Pi 传感器已添加到 Homekit 应用程序

![../images/481443_1_En_11_Chapter/481443_1_En_11_Fig10_HTML.jpg](img/481443_1_En_11_Fig10_HTML.jpg)

图 11-10

添加 Rasp Pi 运动传感器

最后，传感器现在会显示在 Homekit 应用程序的其余部分，如图 11-11 所示；这将是可交互的，并且在返回时与你的树莓派进行通信。

# 集成与总结

需要注意的是，在撰写本文时，一些用户注意到在断开连接（即设备重启）后，Homekit 和树莓派之间的通信会中断，你必须重新添加它。这是一个已知的错误，正在被关注；然而，这个项目对开发者来说是一个副业项目，所以我相信他们会感谢任何帮助。虽然我不一定认为它已准备好用于生产环境，但对于爱好者来说，它足够好用，并帮助你扩展树莓派的功能。

### 总结

在本章中，我们主要将之前章节创建的组件与我们的云端后端集成，既通过将文件发送到`upload_svc`中的 http 端点进行同步集成，也通过我们的消息队列为树莓派处理命令进行异步集成。使用消息队列（MQ）使我们即使在树莓派当时处于离线状态也能接收这些命令。最后，我们提供了一种在树莓派外部通过 Homekit 查看我们传感器的机制。