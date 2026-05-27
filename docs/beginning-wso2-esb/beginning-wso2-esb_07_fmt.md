# 5. 集成 SOAP 与 RESTful Web 服务

现代软件解决方案的成功，取决于其功能能否轻松地暴露给其他软件应用程序，以及在构建新软件时能在多大程度上重用其他系统已实现的功能。Web 服务是使用最广泛的技术，它允许软件应用程序通过万维网进行交互。Web 服务通常采用两种常用方法实现，即 SOAP（简单对象访问协议）和 REST（表述性状态转移）。

## 理解 SOAP 与 RESTful Web 服务

SOAP 是一个基于标准地 web 服务访问协议，它定义了基于 XML 的消息交换的标准通信协议规范。其他相关规范，如 WSDL（Web 服务描述语言），允许你定义基于 SOAP 的 web 服务，包括服务提供的功能（操作）和所需的消息格式。例如，考虑一个提供基于 SOAP 的 web 服务来管理银行账户的银行软件解决方案，该服务名为 `AccountManagementSOAPService`（见图 5-1）。

![A416923_1_En_5_Fig1_HTML.jpg](img/A416923_1_En_5_Fig1_HTML.jpg)

图 5-1. `AccountManagementSOAPService` 通过 HTTP 暴露了一个 SOAP web 服务，允许外部方创建、检索、修改和删除账户。可用的操作、消息格式和服务端点地址在 `AccountmanagementService.wsdl` 中描述。

如图 5-1 所示，该 SOAP 服务提供四个主要功能——添加账户、更新账户、检索账户和删除账户。这些功能作为 `AccountManagementSOAPService` 的操作实现，可通过发送相应的 SOAP 消息负载到 web 服务端点 URL 来调用。这些操作的示例消息格式列于清单 5-1 中。SOAP 规范本身并未将 SOAP 服务限制在诸如 HTTP 这样的单一协议上，但在大多数情况下，SOAP web 服务是通过 HTTP 暴露的。根据 SOAP 1.1 规范，在 HTTP 协议下，`SOAPAction` HTTP 请求头字段可用于指示 SOAP HTTP 请求的意图。

```
FF FDFd
22-10-1987
USD 10

FF FDF
22-10-1987
USD 10
```

清单 5-1. 调用 `AccountManagementSOAPService` 操作的消息格式

SOAP 最初被广泛采纳为实现 web 服务的事实标准，但它存在一些固有缺点，例如协议和相关规范的复杂性。基于 SOAP 的 web 服务主要使用两种主要的 SOAP 版本，即 SOAP 1.1 和 1.2。WSO2 ESB 支持这两个版本，你可以无缝地在各个版本之间切换。

REST 作为一种旨在克服 SOAP 局限性的解决方案而出现。REST 描述了一组架构原则，通过这些原则，数据可以（例如，使用 HTTP）在互联网上传输。与 SOAP 不同，REST 没有对消息格式定义任何约束，而是专注于服务的设计规则。客户端可以使用唯一的 URI 访问资源，并返回资源的表示形式。在通过 HTTP 协议访问 RESTful 资源时，资源的 URL 作为资源标识符，而 `GET`、`PUT`、`DELETE`、`POST` 和 `HEAD` 是对该资源执行的标准 HTTP 操作。

为了理解 REST 架构的应用概念，我们尝试使用 REST 架构实现相同的银行软件解决方案的 web 服务。如图 5-2 所示，你需要识别资源以及可以对该资源执行的相应操作。`account` 是资源，可以通过 URI `http://www.xyz.com/rest/accountmanagement/account` 标识。HTTP 动词 `POST`、`GET`、`PUT` 和 `DELETE` 可分别用于实现账户的创建、检索、修改和删除。

![A416923_1_En_5_Fig2_HTML.jpg](img/A416923_1_En_5_Fig2_HTML.jpg)

图 5-2. `AccountManagementRESTService` 暴露了一个基于 REST 架构的 web 服务

## 账户管理服务与 ESB 集成

您可以定义与账户管理相关的所有四种操作，如列表 5-2 所示。对于账户创建，您可以使用`HTTP POST`请求以及创建账户所需的消息负载。REST 不限制可使用的消息格式，但 REST Web 服务中通常使用`JSON`或`XML`。作为响应，服务可以返回一个引用（例如账户 ID），稍后可使用`GET`请求通过该引用检索数据。`PUT`请求可用于修改现有账户，新内容应随请求一同发送。账户可通过发送到相应 URI 的`DELETE`请求进行删除。

```
Create Account :
POST : http://www.xyz.com/rest/accountmanagement/account
Content-Type: application/json
{
"Account": {
"fullName": "FF FDF",
"dob": "22-10-1987",
"ssn": "3223434",
"initialAmount": "USD 10"
}
Retrieve Account
GET : http://www.xyz.com/rest/accountmanagement/account/12345678
Modify Account
PUT : http://www.xyz.com/rest/accountmanagement/account/12345678
Content-Type: application/json
{
"Account": {
"id": "12345678"
"fullName": "FF FDF",
"dob": "22-10-1987",
"ssn": "3223434",
"initialAmount": "USD 10"
}
Delete Account
DELETE : http://www.xyz.com/rest/accountmanagement/account/12345678
Listing 5-2.
AccountManagementRESTService Operations
```

在 ESB 的上下文中，您必须使用 ESB 来集成 SOAP 和/或 REST Web 服务。ESB 需要与 SOAP 和 REST 服务通信，并在现有的非 SOAP/非 REST 服务/系统之上暴露 SOAP 或 REST 接口。因此，我们可以识别出几个与如何使用 ESB 解决 SOAP 和 REST Web 服务集成问题相关的用例。本章主要关注处理这些用例以及如何使用 WSO2 ESB 实现它们。

## 集成 SOAP Web 服务

使用 WSO2 ESB 集成 SOAP Web 服务主要涉及在 ESB 层暴露 SOAP Web 服务或调用后端 SOAP Web 服务。在本节中，您将了解与基于 SOAP 的 Web 服务相关的几个集成用例。

### 从 WSO2 ESB 暴露 SOAP Web 服务接口

在 ESB 层代表现有后端服务和系统暴露 SOAP Web 服务接口是 ESB 最广泛使用的用例之一。

#### 在遗留非 SOAP（POX）服务前暴露 SOAP Web 服务

例如，假设存在一个银行软件系统，它暴露了一个遗留的账户管理 Web 应用程序，允许外部系统通过发送 XML 消息（POX）来添加、更新、检索和删除银行账户。但该银行希望将此遗留 Web 应用程序暴露为具有适当服务描述（WSDL）的标准 SOAP Web 服务。

如第 4 章所述，从 WSO2 ESB 暴露 SOAP Web 服务接口的标准方法是使用代理服务。此外，您需要创建要暴露给外部方的 WSDL 服务描述。根据所需操作和所需消息格式，我们可以制定一个 WSDL（`AccountManagementService.wsdl`）（创建 WSDL 不在本书范围内，因为这是一个通用的 SOAP Web 服务相关主题）。然后，如图 5-3 所示，我们可以创建代理服务`AccountManagementService`并通过该代理服务发布创建的 WSDL。

![A416923_1_En_5_Fig3_HTML.jpg](img/A416923_1_En_5_Fig3_HTML.jpg)

图 5-3.

使用代理服务在遗留 POX Web 应用程序之上在 ESB 层暴露 SOAP Web 服务接口

Web 服务客户端可以通过处理`AccountManagementService`的 WSDL 来确定可用的操作、消息格式和服务端点。请求可以是`SOAP 1.1`或`1.2`格式。由于后端服务接受`application/xml Content-Type`的 PoX 消息格式，您可以将端点的传出消息格式设置为`format="pox"`。这里，我们假设传入的 SOAP 消息格式与传出的 XML（PoX）消息格式之间存在一对一的映射。因此，我们可以简单地将端点的传出消息格式设置为`pox`。然而，在不存在这种映射的场景中，我们需要使用第 4 章讨论的消息转换技术。列表 5-3 显示了`AccountManagementService`的示例配置。

```
transports="http"                                    
startOnLoad="true"
trace="disable">

[1] 代理服务名称，作为代理服务 URL 的一部分暴露。
[2] 代理服务通过 HTTP 传输暴露，因此请求只能通过 HTTP 传输发送。
[3] 您可以指定应暴露给外部客户端的服务契约（WSDL）。
[4] 使用入站序列作为消息处理单元。
[5] 请求消息处理逻辑。
[6] 响应消息处理逻辑。
Listing 5-3.
Proxy Service to Expose a SOAP Web Service Legacy XML (POX)-Based AccountManagementWebApp
```

#### 使用 WS-Addressing 暴露 SOAP Web 服务

除了暴露 SOAP Web 服务外，可能还需要为给定的 SOAP Web 服务接口启用 Web 服务寻址（`WS-Addressing`）。使用`WS-Addressing`的主要原因是 SOAP 没有提供标准方式指定消息的目标地址、响应返回地址或错误报告地址。在没有`WS-Addressing`的情况下，这些大多在传输层处理（例如使用 HTTP 头），但在某些用例中并不足够。

例如，如列表 5-4 所示，使用`WS-Addressing`，您可以在 SOAP 信封中指定寻址信息，如`MessageID`、`To`、`Action`、`ReplyTo`、`FaultTo`等。请求被发送到`To`URI。`Action`URI 指示要执行的操作（`Action`URI 应代表对应于 WSDL 端口类型的服务）。顾名思义，`ReplyTo`和`FaultTo`分别指定回复和错误处理位置。

```

http://xyz.com/1234567

http://xyz.com/WSClient

http://xyz.com/FaultHandler

http://esb.prod.com:8280/services/AccoutManagementService
http://xyz.com/AddAccount

Foo Bar
22-10-1987

USD 10

Listing 5-4.
Using WS-Addressing in AccountManagementService
```

如图 5-4 所示，如果`AccountManagementService`需要支持`WS-Addressing`，那么我们可以在 ESB 代理服务级别启用`WS-Addressing`。

![A416923_1_En_5_Fig4_HTML.jpg](img/A416923_1_En_5_Fig4_HTML.jpg)

图 5-4.

为 ESB 暴露的代理服务启用 WS-Addressing

您可以通过向代理服务添加一个服务参数来简单地在代理服务级别启用`WS-Addressing`，如列表 5-5 所示。

```

true 

[1] 通过指定 enforceWSAddressing 服务参数为代理服务启用 WS-Addressing
Listing 5-5.
Using WS-Addressing in AccountManagementService Proxy Service
```

因此，所有进入`AccountManagementService`的请求都将遵循`WS-Addressing`规范进行服务。

#### 在 SOAP 1.1 Web Service 之上暴露 SOAP 1.2 Web Service

在 SOAP Web 服务的语境中，存在两种 SOAP 消息格式的变体，即 SOAP 1.1 和 SOAP 1.2。不同类型 SOAP 服务之间的集成通常是一个常见的集成难题。例如，假设我们有一个金融服务，它为给定的公司名称提供 `StockQuotes`，并且它被实现为一个 SOAP 1.1 Web 服务。但是有一个仅支持 SOAP 1.2 的客户端应用程序想要消费这个 `StockQuote` 服务。针对这种场景，你可以使用如图 5-5 所示的 WSO2 ESB。

![A416923_1_En_5_Fig5_HTML.jpg](img/A416923_1_En_5_Fig5_HTML.jpg)

图 5-5. 集成兼容 SOAP 1.2 的客户端与 SOAP 1.1 后端服务

在此场景中，以 SOAP 1.2 格式发送的请求消息格式，以及 `StockQuoteService` 所期望的请求也是不同的（不仅 SOAP 版本不同，SOAP 体的消息格式也不同）。因此，如 5-6 所示，你需要进行消息格式转换（从 `checkQuote` 请求到 `getQuote` 请求）以及 SOAP 1.2 到 SOAP 1.1 的转换。你可以通过将端点格式指定为 `format=”soap11” | “soap12”` 来将现有消息格式转换为 SOAP 1.1 或 SOAP 1.2。

```
$1

value="application/soap+xml"
scope="axis2"
type="STRING"/>

[1] 将消息从 checkQuote 请求格式转换为 getQuote 格式。
[2] 将 SOAP 1.2 转换为 SOAP 1.1 消息格式。
[3] 确保发送回客户端的响应采用 SOAP 1.2 格式。
清单 5-6. 用于转换请求消息并将消息从 SOAP 1.2 转换为 SOAP 1.1 格式的代理服务配置
```

一旦指定了出站消息格式，消息格式转换（在 SOAP 版本之间）就会自动进行。

### 从 ESB 调用 SOAP 后端 Web Services

调用 SOAP 后端 Web 服务并将该服务暴露为不同的接口是一个常见的集成用例。例如，假设金融 `StockQuoteService` 是一个 SOAP Web 服务，而一个只能通过 XML (POX) 通信的外部客户端想要消费该服务。如图 5-6 所示，你可以将端点的消息格式属性设置为 `soap11`，并通过一个 HTTP API 暴露该服务，该 API 负责处理从 SOAP 到 POX 的消息转换。同样，我们考虑了一个 POX 和 SOAP 请求之间不存在一对一映射的场景。因此，你需要使用消息转换中介器来将消息转换为 SOAP 1.1。

![A416923_1_En_5_Fig6_HTML.jpg](img/A416923_1_En_5_Fig6_HTML.jpg)

图 5-6. 从 ESB 调用 SOAP 后端服务并将其暴露为 RESTful 服务

由于你正在调用一个 SOAP 后端服务，你需要将所需的 `SOAPAction` 随请求一起发送到后端服务（`SOAPAction` 作为 HTTP 标头发送）。正如你在第 4 章所学到的，你可以使用标头中介器来设置 `SOAPAction` 标头。清单 5-7 演示了实现此集成场景的 API 配置。

```
$1

[1] 将消息从 checkQuote 请求格式转换为 getQuote 格式。
[2] 在调用 SOAP 后端服务之前设置 SOAP 操作。
[3] 将响应消息格式转换回客户端期望的消息格式。
清单 5-7. 调用后端 SOAP 服务并将其暴露为 POX 接口/API 的 API 配置
```

此外，你可能想要调用一个需要 `WS-Addressing` 消息头的 SOAP 后端服务。要为出站消息启用 `WS-Addressing`，你可以在端点级别使用 `enableAddressing`，如清单 5-8 所示。

```
清单 5-8. 为出站消息启用 WS-Addressing
```

如果你想在发送到后端服务之前控制任何 `WS-Addressing` 头，你可以通过中介流中的标头中介器来实现。

## 集成 RESTful Web Services

RESTful Web 服务（基于 REST 架构实现的 Web 服务）越来越受欢迎，大多数现代 Web 服务的实现都使用 REST 设计范式。因此，对于任何 ESB 实现来说，拥有暴露 RESTful Web 服务接口以及调用后端 RESTful 服务的能力非常重要。在本节中，你将全面了解如何使用 WSO2 实现这些目标。

## 使用 WSO2 ESB 暴露 RESTful 服务/API

正如你使用代理服务在 WSO2 ESB 中暴露 SOAP Web 服务接口一样，你可以使用 API/HTTP 服务从 WSO2 ESB 暴露 RESTful Web 服务接口。让我们以本章开头讨论的一个示例场景为例。在我们讨论的银行场景中，假设该银行将其账户管理能力实现为一个名为 `AccountManagementService` 的 SOAP Web 服务，如图 5-7 所示。

![A416923_1_En_5_Fig7_HTML.jpg](img/A416923_1_En_5_Fig7_HTML.jpg)

**图 5-7.** 在现有 SOAP 后端 Web 服务之上，使用 API/HTTP 服务暴露 RESTful 服务。API 锚定在 `<host>:<esb_port>/accountmgmt`，账户被定义为一个资源。所有 SOAP Web 服务操作都映射到带有相应动词（`POST`、`GET`、`PUT`、`DELETE`）并发送到 `/account` 资源的 HTTP 请求上。

`AccountManagementService` 暴露了所有支持的功能——`addAccount`、`updateAccount`、`getAccount` 和 `deleteAccount`，这些功能在其 WSDL 中被定义为 SOAP Web 服务操作。正如我们在本章开头所讨论的，在 REST 架构中，你可以将这些 Web 服务操作映射为资源和带有不同动词的 HTTP 请求。以下是图 5-7 用例实现的主要设计要点。

-   你可以为你的 API/HTTP 服务定义一个上下文。这里我们使用了 `/accountmgmt`。这意味着客户端将向 `http://<esb_host>:<port>/accountmgmt*` 发送请求。（此示例中假设为 `http://localhost:8280`。）
-   然后，你可以在业务用例中将账户识别为一个资源。因此，你可以将其定义为 REST API 中的一个资源，资源 URI 为 `/account`。
-   然后，你可以允许客户端应用程序针对相应的资源发送 HTTP 请求（此示例中为 JSON 消息格式）。这些请求的详细信息在接下来的几点中总结。
-   添加新账户：向 `http://localhost:8280/accountmgmt/account` 发送带有创建账户所需 JSON 负载的 HTTP `POST` 请求。
-   检索或删除现有账户：向 `http://localhost:8280/accountmgmt/account/<accountNo>` 发送不带消息内容的 HTTP `GET` 或 `DELETE` 请求。
-   更新现有账户：向 `http://localhost:8280/accountmgmt/account/<accountNo>` 发送带有更新后账户详细信息 JSON 负载的 HTTP `PUT` 请求。

首先，你可以像清单 5-9 所示，在 ESB 层面定义 API 配置。这里我们定义了一个上下文以及映射到 `/account*` 和 `account/<accountNo>` 的两个资源。如前所述，创建新账户的请求在其请求中不包含账户号。因此，它们由 URI 模板为 `/account*` 的资源处理。

```
context="/accountmanagement/account">
...
uri-template="/{accountNo}">
...
[1] API/HTTP 服务的名称。但这不属于 API 上下文的一部分。
[2] API 的 URI 上下文。ESB 中的任何 API 都是基于上下文进行识别的。
[3] 账户的资源定义，用于接收所有带有指定 uri-template 的账户创建请求（POST 请求）。请求基于 URI-Template 进行过滤。
[4] 用于处理/中介到达该资源的消息的序列。
[5] 用于接收所有带有 URI 格式 /account/ 的 GET、PUT 和 DELETE 请求的资源。
[6] URI 模板用于过滤和填充匹配的变量，这些变量稍后会在中介流程中使用。
清单 5-9. 创建 API/HTTP 服务及其资源
```

URI 模板允许你指定传入请求的 URL 格式，对于任何匹配的 URL，`URI-Template` 变量都会被填充。这些值可以在中介流程中使用。你将在本节后面部分进一步了解 URI 模板。

现在，你可以继续实现账户创建资源 `/account*` 的中介流程。账户创建中介逻辑的配置如清单 5-10 所示。

```
$1
$2
$3
$4
value="http://www.xyzbank.com/accounts/addAccount"/>
value="application/json"
scope="axis2"
type="STRING"/>
...
[1] 通过从传入 JSON 消息中提取值，创建要发送给 AccountManagementService 的 SOAP 请求负载。
[2] 指定 SOAP Action。
[3] 端点需要将 format 属性设置为 soap11（或 soap12）。
[4] 将响应消息转换回 JSON 的标志。
清单 5-10. 账户创建中介逻辑的实现
```

在清单 5-10 中，中介逻辑相当直接，包含我们在类似集成场景中已经讨论过的中介器。

接下来，我们继续实现另一个资源，该资源处理所有 `GET`、`PUT` 和 `DELETE` 账户请求。清单 5-11 显示了处理 `GET`、`PUT` 和 `DELETE` 请求的资源的完整配置。在此配置中，唯一新增的是使用 `HTTP_METHOD` 通过 switch 中介器过滤 `GET`、`PUT` 和 `DELETE` 请求，并在不同的 case 条件中处理这些请求。此外，与账户创建不同，我们需要更改传出请求的 HTTP 方法。（在账户创建中，传入 HTTP 方法是 `POST`，传出 SOAP 请求也是 HTTP `POST`。）由于 SOAP HTTP 请求始终是 HTTP `POST`，对于所有 `GET`、`PUT` 和 `DELETE` 请求，我们需要将 `HTTP_METHOD`（HTTP 动词）更改为 `POST`。

```
...
$1
value="http://www.xyzbank.com/accounts/getAccount"/>
$1
$2
$3
$4
$5
$1
scope="axis2" type="STRING"/>
[1] 为每个 AccountManagementService 操作设置所需的 Action。
[2] 将所有 HTTP_METHOD 更改为 POST，因为 SOAP Web 服务只接受 HTTP POST。
清单 5-11. 账户更新、检索和删除中介逻辑的实现
```

在你了解了完整的 RESTful 集成用例之后，让我们总结一下此示例中涵盖的概念。

### REST API 基础

REST API 或 HTTP 服务可用于在 ESB 层级公开一个遵循 REST 架构的 HTTP 接口。如图 5-8 中的 REST API 设计示例所示，我们可以识别出 WSO2 ESB 中 REST API 的关键属性。

![A416923_1_En_5_Fig8_HTML.jpg](img/A416923_1_En_5_Fig8_HTML.jpg)

**图 5-8.** REST API 由一个上下文、一组为任意数量的 HTTP 动词（`GET`、`POST` 等）定义的资源，以及为每个资源定义的 URI 模板/映射组成。当消息到达某个资源时，将由一个序列进行处理。

WSO2 中的 REST API/HTTP 服务具有以下属性。

-   一个 REST API 由一个或多个资源组成（在本例中，为 `/menu`、`/order` 和 `/payments`）。
-   资源是 API 的逻辑组件，可以通过发出特定类型的 HTTP 调用来访问。
-   资源可以与用户定义的 URL 模式或 URI 模板相关联。这样，我们就可以限制特定资源处理的 HTTP 请求类型。此外，URI 模板可用于过滤和提取与模板匹配的值。
-   资源可以绑定到特定子集的 HTTP 动词和标头值。此选项提供了对给定资源处理哪些请求的额外控制。一旦请求被分派到某个资源，它将通过该资源的入站序列进行中介。
-   资源可以与 URL 映射或 URI 模板相关联。
    -   URL 映射可用于过滤到达某个资源的特定 HTTP 请求。只有匹配的请求才会由该资源处理。URL 映射可以是任何有效的 Servlet 映射。因此，根据 Servlet 规范，有三种类型的 URL 映射：
        -   路径映射（`/menu/*` 和 `/menu/pizza/*`）
        -   扩展名映射（`*.jsp` 和 `*.do`）
        -   精确映射（`/menu` 和 `/menu/pizza`）
-   URI 模板使用模式和变量表示一类 URI。正如您在 `AccountManagement` 用例中所了解到的，以下 URI 模板可用于匹配相应的 HTTP 请求。
    -   `/account/{accountNo}`：匹配的 HTTP 请求 `/account/123456`
    -   此处，变量 `accountNo` 与 `123456` 匹配，并且在中介流程中，这些值将作为属性存储。因此，您可以使用以下语法引用任何匹配的变量：`$ctx:uri.var.<VariableName>`，例如 `$ctx:uri.var.accountNo`
    -   同样，您可以使用 `$ctx:query.param.<ParameterName>` 访问请求中出现的任何查询参数。例如，如果传入请求包含 `/pizzashop/api/menu/pizza?val=thin&type=crust`，您可以通过使用属性 `$ctx:query.param.type` 来检索 `type` 查询参数的值。

现在您已经了解了如何从 WSO2 ESB 公开 RESTful 服务。在下一节中，您将学习如何从 ESB 调用 RESTful 服务。

### 从 WSO2 ESB 调用 RESTful 服务

调用基于 REST 架构的后端服务是 RESTful 集成范式的另一个关键领域。WSO2 ESB 为所有此类 RESTful 后端 Web 服务的调用提供了一种专用的端点类型，即 HTTP 端点（出站端点）。例如，让我们考虑一个 PizzaShop 软件解决方案，它允许您查看可用的比萨菜单、订购比萨和处理付款。如图 5-9 所示，后端 RESTful 服务为比萨、订单和购买定义了多个资源。

![A416923_1_En_5_Fig9_HTML.jpg](img/A416923_1_En_5_Fig9_HTML.jpg)

**图 5-9.** 使用 HTTP 端点调用后端 RESTful 服务

然后，如同您在上一节中所学到的，您可以在 ESB REST API 层级定义一个全新的上下文和一组全新的资源。定义好所需的 API 和资源后，您需要从 ESB 调用该 RESTful 服务。为此，您可以使用 HTTP 端点。例如，考虑比萨订购用例。要创建、检索和删除订单，您需要将以下 HTTP 请求及其相应的负载发送到后端服务。

```
添加订单
POST http://localhost:9764/pizzashop-rs_1.0/services/menu/order
{"order": {
"items": [
{"id": 1, "qty": 2},
{"id": 2, "qty": 1}
]
}}
获取/删除订单
GET/DELETE
http://localhost:9764/pizzashop-rs_1.0/services/menu/order/1379562336828
更新订单
PUT http://localhost:9764/pizzashop-rs_1.0/services/menu/order/1379562336828
{order: {
items: [
{id: 1, qty: 5},
{id: 3, qty: 1}
]
}}
```

因此，调用 PizzaShop RESTful 服务意味着 ESB 需要将上述 HTTP 请求发送到后端。如果您考虑 PizzaShop REST API 的 `/pizzashop/order` 资源实现，您会看到使用了 HTTP 端点，通过调用中介器将此请求发送到后端服务。

如清单 5-12 所示，使用 HTTP 端点，您可以将 HTTP 方法名称（`GET`、`POST`、`PUT` 等）和出站资源 URL 定义为带有变量的 URI 模板。这些变量需要以 `{uri.var.varaibleName}` 格式定义。您可以在中介流程中使用前缀 `uri.var.` 定义任何属性值，然后在您的 HTTP 端点 URI 模板中使用它。

```
清单 5-12.
账户更新、检索和删除的中介逻辑实现
```

清单 5-13 展示了 `/pizzashop/orders` 用例的完整集成场景。这里我们定义了两个资源：`/api/order*` 和 `/api/order/{orderId}`。

```
uri-template="http://localhost:9764/pizzashop-rs_1.0/services/menu/order">

uri-template="http://localhost:9764/pizzashop-rs_1.0/services/menu/order/{uri.var.orderId}">

[1] HTTP 端点用于调用后端 RESTful 服务。这里我们在 HTTP 端点的 URI 模板中没有使用任何变量。
[2] HTTP 端点配置了一个 URI 模板变量，该变量在资源中的 URI 模板匹配期间填充。
清单 5-13.
通过使用 HTTP 端点调用 RESTful 后端服务来实现 Pizzashop 订单 API
```

#### 使用 HTTP 端点进行 RESTful 服务调用

正如您在本章示例中所见，HTTP 端点是实际资源的逻辑表示，允许用户以 RESTful 方式指定名词和动词。因此，我们可以简单地使用 URI 模板来表示一个资源，并且也可以选择所需的 HTTP 动词。该 URI 模板完全符合 RFC 6570（[`tools.ietf.org/html/rfc6570`](https://tools.ietf.org/html/rfc6570)），变量名应以 `uri.var.*` 或 `query.param.*` 开头。在 WSO2 ESB 中定义的给定 REST API 可以将 URI 参数映射到 `uri.var.*` 或 `query.param.*`，之后在调用实际后端 RESTful 服务时可以重用它们。

##### 原生 JSON 支持

JSON 作为一种消息交换格式，在许多 RESTful 集成场景中日益流行。WSO2 ESB 提供对 JSON 的原生支持，这意味着无需在内部规范格式之间进行（反复的）消息转换，您就可以直接基于传入的 JSON 有效负载编写中介逻辑，而无需进行任何转换。清单 5-14 展示了在 WSO2 ESB 中介器中使用 JSONPath 的几种情况。

```json
{"purchaseInformation": {"amount": "$1","cc": "$2"}}
```

[1] 使用 `json-eval` 评估 JSON 消息并根据其结果进行过滤。
[2] 当您将 JSON 转换为 JSON 时，PayloadFactory 可以使用 JSONPath。
清单 5-14. 通过 JSONPath 提供原生 JSON 支持

所有基本中介器（包括属性、过滤、开关和日志中介器）都允许使用原生 JSON 支持。使用 `json-eval(json_path_expression)` 执行原生 JSON 路径（http://goessner.net/articles/JsonPath/）评估。我们演示了如何使用过滤中介器针对传入的 JSON 执行基于内容的路由，而无需将传入消息转换为规范格式。

## 小结

在本章中，您学习了：

-   SOAP 和 REST Web 服务的基本概念。
-   如何为真实场景（银行账户管理）设计 SOAP Web 服务，以及如何为相同的用例设计 REST Web 服务。
-   使用代理服务从 WSO2 ESB 公开 Web 服务接口。
-   在代理服务中使用 WSDL 和 `WS-Addressing`。
-   从 WSO2 ESB 调用后端 SOAP Web 服务。
-   使用 WSO2 ESB REST API 从 WSO2 ESB 公开 RESTful HTTP 接口。
-   使用 REST API 资源、URI 模板/映射和 HTTP 动词。
-   通过 HTTP 端点调用后端 RESTful 服务。