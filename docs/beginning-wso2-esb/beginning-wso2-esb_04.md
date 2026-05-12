# 2. WSO2 ESB 入门

在本章中，你将开始使用 WSO2 ESB 构建集成场景。第一个示例通过确保你的 ESB 服务器设置正确，为后续章节奠定了基础。我们还将通过实现第 1 章中讨论的消息转换用例，从最基本的系统集成示例开始。

## 使用 WSO2 ESB 设计一个简单的集成场景

开始使用 WSO2 ESB 的最佳方式是构建一个简单但真实的集成场景。此用例的主要目标是在两种常见数据格式（JSON 和 XML）之间转换消息。

在我们的用例中，假设有一个域名为 `example.com` 的金融公司，它托管了基于 SOAP 的 Web 服务，将其业务功能作为服务公开。`StockQuoteService` 金融服务是 `example.com` 提供的关键业务功能之一，它为指定组织提供股票报价详情。但是，`example.com` 金融组织希望在不修改现有后端服务和移动客户端的情况下，将其业务功能提供给使用 JSON 作为消息格式的移动用户。

假设 JSON 请求格式如下，而移动客户端接受的响应是将后端服务的 SOAP 响应一对一转换为 JSON。

```
{
"getFinancialQuote": { "company": "WSO2" }
}
```

图 2-1 所示集成场景的关键设计步骤如下：

- 在 ESB 层为现有的 StockQuote Web 服务创建一个 HTTP 接口。
- 将传入的 JSON 请求转换为需要发送给 `example.org` 金融服务中 `SimpleStockQuote` 服务的相应 SOAP 请求，然后调用该服务。
- 处理来自 `SimpleStockQuote` 服务的 SOAP 响应消息，并在将其发送回请求方之前转换回 JSON。

![A416923_1_En_2_Fig1_HTML.jpg](img/A416923_1_En_2_Fig1_HTML.jpg)

*图 2-1. 使用 WSO2 ESB 集成基于 SOAP 的 `SimpleStockQuote` 金融服务与移动客户端*

现在，让我们继续使用 WSO2 ESB 实现上述设计步骤。

## 构建集成场景

既然你已经熟悉了我们计划使用 WSO2 ESB 构建的示例集成场景，在本节中，我将引导你完成使用 WSO2 ESB 构建该集成场景所需的所有步骤。然而，为了使我们的示例具备最低可行性，我们需要做一些准备工作来设置 `StockQuote` 服务。

如图 2-2 所示，此集成场景的实现需要你在 WSO2 ESB 中配置一个消息入口点，配置消息处理组件，最后配置响应发送逻辑。上一节讨论的关键设计步骤可以映射到你可以在 WSO2 ESB 中遵循的主要实现步骤。

1. 在 WSO2 ESB 中创建一个 HTTP 服务/API。
2. 创建需要发送给后端服务的请求。
3. 将请求发送给后端服务。
4. 转换响应并将其发送回客户端。
5. 测试并验证集成场景。

![A416923_1_En_2_Fig2_HTML.jpg](img/A416923_1_En_2_Fig2_HTML.jpg)

*图 2-2. 使用 WSO2 ESB 集成基于 SOAP 的 `StockQuote` 金融服务与移动客户端*

现在，让我们看看如何使用 WSO2 ESB 实现上述每个步骤。（在此用例中，你将使用带有 `call` 中介和 `respond` 中介的单序列消息流配置方法。）

### 在 WSO2 ESB 中创建 HTTP 服务/API

集成金融服务和移动客户端的第一步是从 ESB 层暴露一个 HTTP 接口，该接口将成为 WSO2 ESB 的消息入口点。作为 ESB 的消息入口点，你可以选择 HTTP 服务/API，并在 WSO2 ESB 中进行配置。

如你所知，WSO2 ESB 中集成场景的开发完全是配置驱动的（使用基于 XML 的配置语言）。因此，你可以通过先在文件系统的任意位置创建一个 `StockQuoteInfoProvider.xml` 文件来开始在 WSO2 ESB 中配置 HTTP 服务/API，然后可以将其复制到 WSO2 ESB 的配置文件位置。你可以使用 列表 2-1 中提供的配置在 WSO2 ESB 中配置一个 HTTP 服务/API。

```
列表 2-1. 将 StockQuoteInfoProvider HTTP 服务/API 配置为消息入口点
```

`StockQuoteInfoProvider` API 在 ESB 层暴露了一个 HTTP 接口，该接口绑定在上下文 `/StockQuoteInfo` 上。你的移动客户端可以通过向 `http://localhost:8280/StockQuoteInfo` 发送 HTTP 请求来调用此 HTTP 接口。如你所见，该 API 被配置为仅响应发送到此接口的 HTTP POST 请求。正如你在第 1 章中学到的，满足上述条件的请求会被路由到 `inSequence`。

至此，你已经在你的 WSO2 ESB 中部署了一个 HTTP 接口的骨架。所有从移动客户端发送的 JSON 请求最终都会进入 `inSequence`。



### 创建发送到后端服务的请求

我们在上一节中创建的 HTTP 服务/API 传入的请求消息，可以在 `inSequence` 中进行配置。您在 `inSequence` 中获取到的是移动客户端发送的 JSON 请求。您的目标是从该 JSON 消息中提取所需的值，然后创建一个需要发送到后端 Web 服务的新请求。关键步骤如下：

1.  创建 SOAP 消息负载。在 `StockQuoteInfoProvider` API 的 `inSequence` 内部，您可以添加清单 1-6 中所示的负载工厂中介器配置。在负载工厂中介器中，您可以添加任何任意负载，这些负载将替换传输中消息的当前负载。它允许您提取传入传输消息的任何部分，并在创建传入消息的新负载时使用该部分。在我们的用例中，您可以将调用后端 Web 服务所需的 SOAP 负载用作负载工厂中介器的负载。（要找到给定后端服务所需的消息格式，您必须使用后端服务的 WSDL 以及诸如 SOAP UI 之类的工具来生成请求消息格式。）将传入的 JSON 请求转换为需要发送到 `example.org` 金融服务 `SimpleStockQuote` 服务的适当 SOAP 请求，然后调用该服务。
2.  提取 JSON 请求中的值。要从原始 JSON 请求中提取所需的值，使用的参数是 `<arg evaluator="json" expression=" $.getFinancialQuote.company"/>`，其表达式格式允许您通过一种称为 `JSONPath` 的 JSON 消息进行查询。该表达式从原始请求中提取公司名称，并将其保存为负载工厂的 `argument-1`。稍后，当您为负载工厂指定消息格式时，我们在 `<ser:symbol>$1</ser:symbol>` 中使用该参数作为变量。
3.  配置 SOAP 操作。当我们向后端服务发送 SOAP 请求时，需要将 SOAP 操作设置为传出 HTTP 请求中的一个标头。配置 `<header name="Action" value="urn:getSimpleQuote"/>` 是为了在将请求发送到后端服务之前设置所需的 SOAP 操作。

```
$1

清单 2-2。
配置 inSequence 以构建发送到后端 Web 服务的 SOAP 请求
```

至此，您已成功将传入的 JSON 消息转换为调用后端 Web 服务所需的 SOAP 消息格式。

### 将请求发送到后端服务

现在，您必须将在 `inSequence` 中创建的请求发送到后端 Web 服务。以下是将请求消息发送到后端服务的主要步骤。相关的 WSO2 ESB 配置见清单 1-7。

*   要发送请求消息，您可以使用调用中介器，并且在发送请求时，要表示后端 Web 服务，您可以使用端点。
*   后端服务 URI 可以在端点配置内部进行配置。当您调用 Web 服务后端时，您可以使用地址端点并配置 `uri` 属性。
*   在调用中介器内部，您需要指定代表基于 SOAP 的后端服务的端点。您可以将端点地址指定为端点 `uri`。
*   通过消息入口点（HTTP 服务/API）传入的请求消息不是 SOAP 消息（而是 RESTful 消息），因此您需要向中介引擎指示您希望向后端服务进行 SOAP 1.1 调用。这可以使用端点配置的 `format="soap11"` 属性进行配置。

当您使用调用中介器时，请求被发送到后端服务，并且当前的请求消息流会停止，直到我们收到响应。

一旦收到响应，它会在调用中介器之后立即恢复，并携带新的传输中消息，即来自后端服务的响应，如清单 2-3 所示。

```
$1

清单 2-3。
将请求发送到后端 Web 服务
```

现在，您已配置了消息流，将传入的 JSON 转换为所需的 SOAP 消息格式，并将其发送到后端服务。

### 转换响应并将其发送回客户端

当后端服务响应消息到达 WSO2 ESB 时，响应消息流从我们使用调用中介器的点开始。因此，响应消息流配置紧跟在调用中介器之后。您可以按照以下步骤配置响应消息流：

*   在我们的集成场景中，需要将一个 JSON 响应发送回移动客户端。现在，在恢复消息流的那一点，您有一个来自 `StockQuote` 服务的 SOAP 响应作为传输中的消息，您需要将其转换回 JSON。
*   为简单起见，我们假设所需的 JSON 消息格式是我们作为响应获得的 SOAP 消息格式的一对一转换。因此，您可以使用属性中介器通过指定一个标志来将消息从 SOAP 转换为 JSON（实际转换发生在您将消息从 ESB 发送出去时）。
*   现在，您可以将响应发送回移动客户端。为此，您可以在消息流中使用响应中介器。响应中介器能够将给定的消息发送回向 ESB 发送请求的原始客户端。

至此，集成了集成场景的整个端到端消息流配置；完整配置见清单 2-4。

```
$1

清单 2-4。
转换响应并将其发送回客户端
```

完整的消息流图如图 2-3 所示。您可以尝试将该图的相关组件与我们迄今为止遵循的配置元素对应起来。

![A416923_1_En_2_Fig3_HTML.jpg](img/A416923_1_En_2_Fig3_HTML.jpg)

图 2-3。

将基于 SOAP 的 StockQuote 金融服务与移动客户端通过 WSO2 ESB 集成

一旦您按照清单 1-8 所示配置了 `StockQuoteInfoProvider.xml`，您就可以将该 HTTP 服务/API 部署到 WSO2 ESB 中。



### 动手实践

现在，是时候在您的 WSO2 ESB 中实现、部署并运行这个用例了。为此，您需要遵循以下步骤：

- 所有关于 WSO2 ESB 用例的说明和示例配置都可以在 [`https://github.com/kasun04/maestro`](https://github.com/kasun04/maestro) 找到。
- 按照 [`https://github.com/kasun04/maestro/blob/master/src/main/resources/SETUP.txt`](https://github.com/kasun04/maestro/blob/master/src/main/resources/SETUP.txt) 中提供的说明，安装并启动 WSO2 ESB。
- 按照第 2 章的 `README.txt`（请参见 [`https://github.com/kasun04/maestro/blob/master/src/main/resources/ch_02/README.txt`](https://github.com/kasun04/maestro/blob/master/src/main/resources/ch_02/README.txt) ）中的说明启动后端服务。
- 通过运行 `deploy.sh deploy.bat` 来复制并部署 ESB 配置。（这会将 `StockQuoteInfoProvider.xml` 文件复制到 `ESB_HOME/repository/deployment/server/synapse-configs/default/api` 目录，随后 ESB 会自动部署新配置。）
- HTTP 服务/API 的成功部署将会在控制台输出中显示为一条 `INFO` 日志，如下所示：

```
INFO - APIDeployer API named 'StockQuoteInfoProvider' has been deployed from file :
```

您刚刚在 WSO2 ESB 中部署了第一个集成场景。现在，一切就绪，可以测试并验证这个场景了。

因此，您需要通过一个客户端来调用我们在 WSO2 ESB 内部创建的 HTTP 服务。客户端将发送给 ESB 的 JSON 消息格式如代码清单 2-5 所示。

```
{
"getFinancialQuote": { "company": "WSO2" }
}
代码清单 2-5.
从移动客户端到 ESB 的请求消息格式：getQuoteMobileClientRequest.json
```

现在，您需要将此 JSON 消息发送到我们开发的 WSO2 ESB HTTP 接口。您需要发送一个包含上述 JSON 格式的请求，并使用 `http://localhost:8280/StockQuoteInfo` 作为 WSO2 ESB HTTP 接口/API 的 URI。`Content-Type` 应为 `application/json`。您可以使用任何工具，例如 Chrome 浏览器中的 "Advanced REST client"、SOAP UI、POSTMAN-REST Client 等，将此请求发送给 ESB。或者，您也可以在包含 `getQuoteMobileClientRequest.json` 文件的同一目录下使用 `curl` 命令。

```
curl -X POST -H 'Content-Type: application/json' -d @getQuoteMobileClientRequest.json http://localhost:8280/StockQuoteInfo
```

这将返回一个类似于以下格式的 JSON 响应。

```
{
"getSimpleQuoteResponse": {
"return": {
"@type": "ax21:GetQuoteResponse",
"change": -2.361885589227761,
"earnings": 13.698995171522952,
"high": 152.16537214923102,
"last": 145.7558347576971,
"lastTradeTimestamp": "Thu Mar 05 12:18:33 IST 2015",
"low": 152.63811443571913,
"marketCap": 56473296.64839228,
"name": "WSO2 Company",
"open": -144.60242264890434,
"peRatio": 25.94446951878229,
"percentageChange": 1.722243455583964,
"prevClose": -137.14005308424368,
"symbol": "WSO2",
"volume": 7821
}
}
}
```

此外，您还可以通过观察后端服务的控制台输出来验证该场景是否成功运行；可以在控制台中看到以下输出。

```
...SimpleStockQuoteService :: Generating quote for : WSO2
```

恭喜！您已成功使用 WSO2 ESB 实现并测试了您的第一个集成场景。

## 小结

在本章中，您学习了如何在开发环境中安装和运行 WSO2 ESB。同时，您也了解了如何利用 WSO2 ESB 来设计、实现和测试一个真实的集成场景。通过学习本章，您实践了在第 1 章中学到的基础知识。您在本书后续章节中将对本章所学的所有概念进行详细讨论。

在下一章中，我们将深入探讨 WSO2 ESB 的基础知识，这些知识可用于实现各种集成场景。

