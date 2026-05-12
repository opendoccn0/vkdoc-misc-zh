# 7. 基于文件的集成

自企业集成早期阶段以来，托管文件传输就一直存在，其中一个应用程序写入一个文件，另一个应用程序读取该文件，反之亦然。两个应用程序必须事先就文件格式、标准、位置、权限和读/写协调进行协商。此域中经常使用各种消息格式，例如逗号分隔值 (CSV)、电子数据交换 (EDI)、电子受保护健康信息 (ePHI) 等。

基于文件传输技术构建的软件应用程序必须与运行在不同协议（如 HTTP）上的其他系统或使用不同文件格式的其他系统集成。因此，ESB 必须满足与文件相关的各种集成场景，这被称为基于文件的集成。

在本章中，你将学习与使用 WSO2 ESB 进行基于文件的集成相关的各种用例。

## 读取文件

读取驻留在文件系统上的文件是基于文件的集成的基本要求之一。文件可能驻留在各种文件系统中，例如本地文件系统、FTP、SFTP 等。文件读取操作也可能根据应用程序的不同需求而触发。例如，文件读取可以是一个轮询作业（轮询文件系统中特定位置是否有可用文件）或按需作业（当 ESB 需要内容时访问文件系统并读取文件内容）。因此，ESB 必须支持基于文件集成的这些不同需求。

### 从本地文件系统读取文件

假设你想构建一个集成场景，该场景轮询文件系统，当特定文件位置出现新文件时，你读取文件内容并将内容写入日志。如图 7-1 所示，你可以使用文件入站端点来实现此用例，该端点可以定期轮询文件系统，当文件系统位置出现新文件时，它可以以消息形式将文件内容注入到一个序列中。该序列可以在该消息之上应用任意消息中介逻辑。

![A416923_1_En_7_Fig1_HTML.jpg](img/A416923_1_En_7_Fig1_HTML.jpg)

图 7-1. 文件入站端点可以轮询给定文件系统位置中的文件。当在该位置找到新文件时，读取文件内容并将其注入到一个序列中。该序列记录文件内容。

使用文件入站端点，在处理文件后，它可以将文件移动到指定位置或将其删除。请注意，文件在处理后不能保留在源目录中，否则它们将被再次处理。因此，如果你需要保留这些文件或跟踪已处理的文件，请指定处理后将它们移动而不是删除的选项。

列表 7-1 展示了此集成用例的文件入站端点配置。作为文件入站端点的主要配置元素，你可以指定消息注入序列和错误处理序列。作为入站端点的参数，你可以指定轮询间隔、已处理文件的位置、创建的消息有效负载的内容类型等。

```
true
text/xml
false
false
DELETE
true
true
MOVE
/Users/kasun/development/deployment/maestro/wso2esb-4.9.0/sample_resources/file_reading/source
false
false
/Users/kasun/development/deployment/maestro/wso2esb-4.9.0/sample_resources/file_reading/destination
enable
true
NONE
false
```

列表 7-1. 轮询文件系统上的文件

**注意**

需要注意的是，在引入 VFS 入站端点之前，WSO2 ESB 通过使用 VFS 传输的代理服务支持基于文件的集成。因此，如果你仍在使用 VFS 传输，则可以将相同的参数用于文件集成。但是，如果你需要支持集群/协调，建议你使用 VFS 文件入站端点。

#### 故障追踪

为了跟踪在资源不可用时可能发生的文件处理故障，VFS 传输会创建并维护一个失败记录文件。此文本文件包含处理失败的文件列表。当发生故障时，会在文本文件中记录包含失败文件名和时间戳的条目。当下一次轮询迭代发生时，VFS 传输会对照失败记录文件检查每个文件，如果某个文件被列为失败记录，它将跳过处理并安排移动任务以移动该文件。

与从本地机器读取文件类似，你也可以从其他类型的文件系统读取文件。



### 从 FTP 或 FTP/s 读取文件

假设图 7-1 中的场景使用了一个位于 FTP 位置的文件。在这种情况下，您可以配置 WSO2 ESB 中的文件入站端点来轮询和读取远程 FTP 服务器上的文件。主要区别在于 `FileURI` 参数现在包含了 FTP 服务器的位置，以及 `vfs.passive=true` 参数，该参数允许 FTP 连接（一旦连接后）保持打开状态并传输相当大的文件。

```
true
text/xml
false
false
DELETE
true
true
MOVE
vfs:ftp://kasun:password@ftp.server.org/test?vfs.passive=true
 vfs:ftp://kasun:password@ftp.server.org/processed?vfs.passive=true 
false
false
enable
true
NONE
false
```

清单 7-2. 轮询文件系统中的文件

其余参数对于所有文件系统类型来说或多或少是通用的。

如果只能通过 SSL 连接访问 FTP 服务器，那么您需要使用 FTPS 配置文件入站端点。同样，您可以简单地将 URL 更改为 `ftps://`，并附上用户名和密码。此外，如果您使用带证书的 FTP/s，还可以配置 SSL 参数。

```
vfs:ftps://test:test123@10.200.2.63/vfs/in?vfs.ssl.keystore=/home/user/openssl/keystore.jks&amp;vfs.ssl.truststore=/home/user/openssl/vfs-truststore.jks&amp;vfs.ssl.kspassword=importkey&amp;vfs.ssl.tspassword=wso2vfs&amp;vfs.ssl.keypassword=importkey
```

清单 7-3. 使用 SSL 的 FTPS 的文件 URI

### 从 SFTP 读取文件

使用 WSO2 ESB 文件入站端点，您还可以从远程 SFTP 读取文件。这与使用 SSH 或 SCP 访问远程资源非常相似。与其他配置类似，凭证（如果需要，可以加密形式提供）可以在连接 URL 中提供，同时提供资源的绝对路径。

```
vfs:sftp://kasun:password@host/Users/kasun/development/orders
```

清单 7-4. 用于轮询 SFTP 的文件 URI

与 FTP/s 类似，您可以通过 `vfs.ssl.*` 参数使用所需的证书和密钥库。

### 通过代理服务器连接 FTP 或 SFTP

通常需要通过代理服务器连接到 FTP 或 SFTP。在这种情况下，您可以配置您的 `FileURI`，使其包含通过代理服务器连接到 FTP/SFTP 所需的参数。例如，您可以像清单 7-5 所示，通过代理服务器配置远程 FTP 文件位置。

```
ftp://username:password@127.0.0.1/home/wso2/res?proxyServer=201.10.0.11&proxyPort=3128&proxyUsername=proxyuser&proxyPassword=proxyPass&timeout=2500&retryCount=3
```

清单 7-5. 通过代理服务器连接的 FTP 文件位置的文件 URI

这里我们使用了代理服务器地址、端口和其他参数来指定代理服务器的详细信息。相同的配置结构也适用于 SFTP。

## 写入文件

在 ESB 消息中介逻辑中，您可能需要触发各种文件系统操作，包括将内容写入文件、删除文件、重命名、移动等。WSO2 ESB 提供了两种主要方法，让您可以在给定的中介流中与文件系统进行交互。

- VFS 传输发送器：主要支持将内容写入文件。
- 文件连接器：支持各种文件操作，如写入、读取、重命名、移动等。

VFS 传输发送器是大多数 WSO2 ESB 集成用例所采用的常规方式，而文件连接器是 WSO2 ESB 文件集成能力的最新补充。您可以根据用例选择使用这两种方法中的任何一种。让我们从如何使用 VFS 传输发送器开始。

### 使用 VFS 传输写入文件

让我们通过一个简单的用例来学习如何使用 VFS 传输发送器将内容写入文件系统。假设您想设计一个 HTTP 服务/REST API，它能够接收消息并将消息内容写入文件系统。为了简化场景，假设您可以以从 HTTP 客户端接收到的相同格式（这里我们使用 `application/xml` 内容）写入内容。

如图 7-2 所示，您可以使用 WSO2 ESB 的 HTTP 服务/REST API 结构向客户端公开一个 HTTP 接口。这样，客户端可以向 ESB 的 REST API 发送包含消息的请求。而在 REST API 的中介逻辑内部，您无需担心消息转换，因为您只需要以相同格式将消息写入文件系统。因此，您只需使用一个 `call` 或 `send` 中介器，其地址端点指定了 VFS 文件 URI 即可。

![A416923_1_En_7_Fig2_HTML.jpg](img/A416923_1_En_7_Fig2_HTML.jpg)

图 7-2. 通过 HTTP 接收消息并将内容写入文件系统

当涉及到与不同文件系统交互时，文件传输发送器的行为方式与用于读取文件的文件读取器类似。因此，您只需启用 VFS 发送器，并在端点级别指定要与哪个文件系统交互的 URI。

**注意**：您需要在 `axis2.xml` 文件中启用 VFS 传输发送器，具体如下。

清单 7-6 展示了 REST API 的配置。它使用了上下文和资源 `orderproc/orders`，这是客户端发送请求的资源 URI。因此，任何到达该特定 URI 的请求都会经过消息中介逻辑，该逻辑会记录一条自定义日志消息，然后设置 `OUT_ONLY` 属性以告知引擎这是一个单向调用。您可以使用在传输层设置的 `ReplyFileName` 属性来构造要写入文件系统的文件名。在这里，我们使用消息的唯一属性（即消息 ID）来构造文件名。

然后，您可以使用 `call` 中介器，通过一个使用 `vfs:*` URI 的地址端点，将消息发送到 VFS 传输发送器。

清单 7-6. 通过 HTTP 接收消息并将内容写入文件系统的 HTTP 服务/REST API

类似地，您可以通过指定所需的 VFS URI 作为地址端点 URI，将消息内容写入不同的文件系统。例如，您可以使用清单 7-7 中所示的类似配置将文件写入 SFTP。

清单 7-7. 通过 SFTP 将消息内容写入文件系统

在某些场景中，您可能需要通过代理服务器访问远程文件系统。例如，假设您的 FTP 服务器必须通过代理服务器访问，那么您可以像清单 7-8 所示配置代理服务器参数。

清单 7-8. 通过代理服务器将消息内容写入 FTP

在这里，您可以配置代理服务器的参数以及地址端点的 URI。

到目前为止，我们已经讨论了如何从 ESB 消息流访问文件系统并将内容写入文件系统。但是，除了写入之外，您可能还需要访问文件系统并执行其他文件操作。对于此类用例，您可以使用文件连接器，我们将在本章后面部分讨论。

### 传输文件

传输或流式传输文件是基于文件集成的另一个常见需求。例如，如图 7-2 所示，假设您想要轮询本地文件系统中的某个文件系统位置，并将其传输到 FTP，而不处理文件的内容。

![A416923_1_En_7_Fig3_HTML.jpg](img/A416923_1_En_7_Fig3_HTML.jpg)

图 7-3.



### 从本地文件系统流式传输文件至 FTP

这看起来显而易见：您只需使用文件入站端点读取文件，将其注入序列和出站端点，VFS 文件 URI 即可将内容写入目标位置。但在传输大型文件时，若将整个消息加载至内存，将会消耗更多内存。若您无需处理文件内容，可通过流式传输内容来提升大型文件的传输性能。在此类场景下，您可按如下方式在 `axis2.xml` 中启用二进制构建器。

在 `<ESB_HOME>/repository/conf/axis2/axis2.xml` 的 `messageBuilders` 和 `formatters` 部分进行配置：

在入站端点中，您需要指定以下参数，以将消息内容保持为流式而非构建状态。

```
true
```

在同一代理服务中，于发送中介器之前添加以下属性：

您还需添加以下属性，以使序列在发送操作发生前保留原始线程。

```
true
application/binary
false
false
DELETE
true
true
MOVE
file:///Users/kasun/development/deployment/maestro/wso2esb-5.0.0-BETA/sample_resources/file_reading/streaming
file:///Users/kasun/development/deployment/maestro/wso2esb-5.0.0-BETA/sample_resources/file_reading/processed
false
false
enable
true
NONE
false
true
```

在清单 7-9 中，您可以找到入站端点及序列的完整配置，用于通过 ESB 流式传输文件。

**清单 7-9.** 从本地文件系统传输文件至 FTP

现在您已充分了解如何集成 WSO2 ESB 进行文件读写操作。在接下来的几个小节中，让我们深入探讨实际场景中可能遇到的更多基于文件的集成案例。

## 文件集成中的消息转换

在大多数基于文件的集成场景中，您需要将文件内容从一种格式转换为另一种格式。以图 7-2 为例，这里需要在现有文件系统之上实现 HTTP 接口。您向客户端暴露 HTTP 接口，使其能够以 JSON 格式向 ESB 发送 HTTP 请求。ESB 接收请求后，将其转换为 CSV 并存储至文件系统。

如图 7-4 所示，此场景的实现可基于您已掌握的概念完成。您需要使用 REST API/HTTP 服务，在消息中介逻辑中通过数据映射器将 JSON 消息转换为 CSV，并使用 VFS 端点将 CSV 内容存储至文件系统。

![A416923_1_En_7_Fig4_HTML.jpg](img/A416923_1_En_7_Fig4_HTML.jpg)

**图 7-4.** 将 HTTP/JSON 请求转换为 CSV 并存储至文件系统

清单 7-10 展示了 REST API 的配置。我们配置 REST API 以接受请求，并通过设置`FORCE_SC_ACCEPTED`属性返回 HTTP 202 已接受响应。随后，结合数据映射器配置与您在前文已学习的出站文件发送配置。

**清单 7-10.** 从本地文件系统传输文件至 FTP

如前述示例所示，您可以在实际集成场景中混合使用不同的中介技术与基于文件的集成方案。

## 文件连接器

迄今为止，我们涉及的与文件集成相关的操作仅限于读写文件。但在许多场景中，您需要执行除读写之外的文件操作，并且可能需要在消息流中执行此类操作。在深入探讨文件连接器的细节之前，让我们先了解 WSO2 ESB 中的连接器概念。

**注意**

连接器允许您从 ESB 消息流中与第三方产品的功能和数据进行交互，使您能够连接到 Twitter、Salesforce 和 JIRA 等服务的 API 并进行交互。连接器独立于特定 WSO2 ESB 产品，您需要将其作为独立实体下载/安装。您可以从 WSO2 商店[`https://store.wso2.com/store/assets/esbconnector`](https://store.wso2.com/store/assets/esbconnector)下载并安装 WSO2 ESB 连接器。所有连接器均为 100%免费开源。我们将在下一章详细讨论 ESB 连接器。

您可以在 WSO2 ESB 运行环境中下载并安装文件连接器。随后，您可以从中介流中调用各种文件操作。安装可通过开发者工作室完成，或将连接器 ZIP 文件复制至`ESB_HOME/repository/deployment/server/synapse-lib`目录（同时将导入文件放置于`/imports`目录）。

为理解文件连接器的用法，让我们考虑图 7-5 所示的用例。假设您需要为订单处理系统构建一个 REST API。每个订单可通过 REST API 进行检索、添加、修改或删除。然而，后端系统是一个仅接受文件形式订单的遗留系统。因此，对于执行的每个操作，REST API 都需调用相应的文件操作。

![A416923_1_En_7_Fig5_HTML.jpg](img/A416923_1_En_7_Fig5_HTML.jpg)

**图 7-5.** 从中介流使用文件连接器执行各种文件系统操作

为构建此集成场景，您可以在 WSO2 ESB 中使用 REST API/HTTP 接口，并在消息中介逻辑内部调用所需的文件操作。在中介逻辑中使用连接器的方式与您已学习的使用中介器类似。每个连接器操作均可从中介逻辑中调用。例如，若要从文件系统读取文件内容并将其设置为中介流中的当前消息，可使用以下逻辑。

```
/file_path/orders/A234R.json
application/json
```

一旦调用此特定序列，您将看到文件内容作为日志消息显示。清单 7-11 展示了该用例的完整配置。这里我们可以使用带资源的 REST API，在该资源的入站序列内，我们针对不同 HTTP 操作设置了开关条件。为简化示例，此处仅使用`GET`和`POST`操作。

```
{$ctx:order_file_name}
{json-eval($.orders.order[0])}

{$ctx:order_file_name}
application/json
```

**清单 7-11.** 使用文件连接器实现文件系统操作并通过 REST API 暴露

如清单 7-11 所示，对于`POST`条件，我们从 HTTP `POST`消息中提取了内容。以下是客户端发送至 ESB REST API 的示例 JSON 消息。

```json
{
"orders": {
"order": [
{
"id": "A234R",
"name": "iPhone 6S",
"description": "Apple Inc. 2016, unlocked",
"unitPrice": "USD 700",
"quantity": "1"
}]
}
}
```

如清单 7-11 所示，文件名根据从`POST`消息中提取的内容构建，随后我们使用文件连接器的`create`操作，以该文件名和传递的内容作为参数创建文件。此操作会在文件系统中创建一个与 HTTP `POST`请求对应的文件。



## 内容排版

对于`GET`消息，我们从查询参数中提取了文件名，将其用作 File Connector 的`read`操作的参数，并将文件内容作为响应负载传递。为了使用例更简洁，我们假设文件内容格式和 HTTP 消息使用相同的内容类型（JSON）。类似地，你可以将此用例扩展到其他 HTTP 动词，如`PUT`和`DELETE`，并使用相关的 File Connector 操作来实现映射文件系统操作。

File Connector 支持许多其他文件操作，例如：

*   `Append`：向现有文件追加内容。
*   `Archive`：归档文件或文件夹。
*   `Copy`：复制文件或文件夹。
*   `Create`：创建文件或文件夹。
*   `Delete`：删除文件或文件夹。
*   `isFileExist`：检查文件是否存在。
*   `listFileZip`：列出 ZIP 文件内的所有文件。
*   `Move`：移动文件或文件夹。
*   `Read`：从文件中读取内容。
*   `Search`：基于文件和目录模式查找文件。
*   `Unzip`：解压缩 ZIP 文件。
*   `ftpOverProxy`：通过代理连接到 FTP 服务器。
*   `Send`：发送文件。

利用这些操作，你可以从中介流中调用几乎所有的文件操作。如果你希望以周期性方式使用这些文件操作，而不是在消息流中按需执行（当收到请求时），你可以使用 File Connector 在序列中配置文件操作逻辑，并通过计划任务定期调用该序列。

## 从文件到 JMS 的协议转换

在某些文件集成用例中，你可能需要将文件系统与消息队列技术集成。例如，图 7-6 展示了一个集成场景，其中订单以文件形式接收，你需要将所有此类订单添加到 JMS 队列中，以便其他系统可以通过消费该队列来处理订单。通过结合本章学习的文件集成技术和第 6 章介绍的 JMS 集成技术，可以轻松实现此场景。

![A416923_1_En_7_Fig6_HTML.jpg](img/A416923_1_En_7_Fig6_HTML.jpg)

图 7-6. 轮询文件系统以获取订单文件，并将这些订单请求入队到 WSO2 消息代理（WSO2 MB）中的 JMS 队列

假设我们使用 WSO2 消息代理进行消息队列。因此，你可以创建一个文件入站端点，以便轮询接收订单的文件系统位置。然后，通过 ESB 中介逻辑，你可以简单地配置 JMS 发送器，并通过带有 JMS URI 的寻址端点的`call`中介器发送消息。

此集成场景的配置如清单 7-12 所示。正如你已经学到的，文件入站端点用于轮询文件系统以获取以文件形式创建的新订单。然后，入站端点将文件内容作为消息注入到序列中。该序列负责处理消息，并将其发送到 JMS 端点，该端点最终将消息入队到 WSO2 消息代理的`PersistentOrderQueue`中。

```
true
text/xml
false
false
DELETE
true
true
MOVE
file:///Users/kasun/development/deployment/maestro/wso2esb-5.0.0-SNAPSHOT_RC/sample_resources/file_reading/source
 file:///Users/kasun/development/deployment/maestro/wso2esb-5.0.0-SNAPSHOT_RC/sample_resources/file_reading/processed
false
false
enable
true
NONE
false
```

清单 7-12. 将文件从本地文件系统传输到 FTP

同样，你可以将各种协议集成场景与文件集成技术混合搭配，以解决实际集成问题。

## 总结

在本章中，你学习了：

*   为什么基于文件的集成在现代企业中仍然被使用。
*   如何使用文件入站端点轮询、读取文件，并将内容作为消息注入到 ESB 消息流中。
*   如何使用 VFS 发送器将消息内容从 ESB 消息流写入文件。
*   如何将大文件作为二进制内容通过 ESB 流式传输，以构建文件传输集成场景。
*   如何从中介流中使用 File Connector 调用各种文件操作。
*   如何在基于文件的集成技术中使用数据映射和协议切换。

