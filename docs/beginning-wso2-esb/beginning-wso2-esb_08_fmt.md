# 6. 使用 JMS、AMQP、MQTT 和 Kafka 的企业消息传递

现代软件解决方案由不同的软件应用组成，它们需要相互通信以实现业务用例。这些软件应用通过网络使用企业消息传递系统交换消息来进行通信。这些应用到应用的消息传递系统被称为面向消息的中间件（MoM）。

如图 6-1 所示，企业消息传递系统或 MoM 允许两个或多个软件应用以消息的形式交换信息。消息是自包含的，由业务数据以及路由消息所需的信息（消息头）组成。在企业消息传递或使用 MoM 时，消息通过网络在应用之间异步传输。因此，发送方不必等到接收方收到消息，接收方也可以在发送方离线时接收消息。

![A416923_1_En_6_Fig1_HTML.jpg](img/A416923_1_En_6_Fig1_HTML.jpg)

图 6-1. 借助企业消息传递系统或面向消息的中间件（MoM），消息在软件应用之间传输

MoM 供应商使用不同的协议和技术，但发送和接收消息的语义是相同的。它们为开发人员提供了发送和接收消息的 API，这些 API 语义的相似性促使企业采用一种厂商无关的 Java API 在 MoM 中发送和接收消息，即 Java 消息服务（JMS）。

JMS 提供了一个抽象层，用于向 MoM 发送消息和从 MoM 接收消息。如图 6-2 所示，MoM 通过 `JMS` API 公开消息接收和发送操作，并提供包含这些 API 实现的必要客户端库。想要向 MoM 发送/接收消息的客户端只需使用 `JMS` API，这样其代码就完全独立于底层 MoM。诸如 `ActiveMQ`、`IBM WebSphere MQ`、`WSO2 MB` 等 MoM 产品实现了 `JMS` API，以向客户端提供从这些 MoM 系统发送和接收消息的能力。`JNDI` 是一个与实现无关的目录和命名系统 API。目录服务为 `JMS` 客户端提供对 `ConnectionFactory` 和 `Destinations`（主题和队列）对象的访问。

![A416923_1_En_6_Fig2_HTML.jpg](img/A416923_1_En_6_Fig2_HTML.jpg)

图 6-2. `JMS` 提供了一个在发送和接收消息方面提供抽象的 API。这允许应用程序使用任何符合 `JMS` 标准的 MoM 在 Java 应用之间传递消息。`JMS` 使用核心的 Java 命名服务 `JNDI`。

在本章中，您将学习如何使用 `WSO2 ESB` 通过 `JMS` API 与企业消息传递系统集成。我们将讨论基于 `JMS` 的 MoM 的常见集成模式和使用案例，并在本章的后半部分，了解企业消息传递领域的其他标准和技术，例如 `AMQP`、`MQTT`、`Kafka` 等。

## 与基于 JMS 的 MoM 集成

集成基于 `JMS` 的企业消息传递系统（如 `ActiveMQ`、`WSO2 MB` 等）是企业集成领域常见的集成需求。通常，存在需要从基于 `JMS` 的 MoM 消费消息或向基于 `JMS` 的 MoM 发送消息的业务用例。`WSO2 ESB` 能够同时担任 `JMS` 消费者和 `JMS` 生产者的角色。

### 将 ESB 用作 JMS 消费者

您可以使用 `WSO2 ESB` 通过 `JMS` API 从企业消息系统或 MoM 消费消息。只要 MoM 支持 `JMS` API，`WSO2 ESB` 就能连接到基于 `JMS` 的 MoM（`JMS` 提供者）并从中消费消息。在 `JMS` 规范中，存在两种消息传递模型——点对点队列模型和发布-订阅消息模型。点对点模型旨在实现一对一的消息传递，而发布-订阅模型则用于一对多的消息广播。为了理解如何利用这些消息模型，通过 `WSO2 ESB` 从基于 `JMS` 的 MoM 消费消息，让我们考虑一个实际用例。

如图 6-3 所示，假设一家连锁超市使用基于 `JMS` 的企业消息系统（`Apache ActiveMQ`）来存储超市中每种商品的价格更新信息。这些包含价格更新详情的消息需要定期发送给一个基于 SOAP 的 Web 服务。由于同一商品可能存在多条有序消息，因此必须保持价格更新的顺序。所以，价格更新信息存储在 `ActiveMQ` 的 `JMS` 队列中，消费者必须按相同顺序消费它们。为实现此用例，您可以在 `WSO2 ESB` 中使用 `JMS` 消息消费组件。

![A416923_1_En_6_Fig3_HTML.jpg](img/A416923_1_En_6_Fig3_HTML.jpg)

图 6-3. `JMS` 点对点消息模型，其中 `ESB` 使用 `JMS` 入站端点消费 `JMS` 队列中的消息，并将消息发送至后端服务

如图 6-3 所示，您可以在 `WSO2 ESB` 中使用 `JMS` 入站端点从 `JMS` 提供者消费消息，并将消息注入到执行所有必要中介工作的序列中。在此示例中，消息从 `ActiveMQ` 的 `priceUpdatesQueue` 队列中出队，并通过 `HTTP` 协议传递至基于 SOAP 的 Web 服务。

在 `JMS` 入站端点配置中，您可以指定 `JMS` 提供者的详细信息以及从队列消费消息所需的其他参数。此外，在启动服务器之前，需要将相应 `JMS` 提供者的 `JMS` 客户端库复制到`$ESB_HOME/repository/components/lib`目录下。清单 6-1 展示了 `JMS` 入站端点和消息处理序列的配置。当入站端点部署在 `WSO2 ESB` 上时，它会订阅入站端点参数中指定的 `JMS` 提供者上的指定 `JMS` 队列。

```xml
<inboundEndpoint onError="priceUpdateErrorSeq"                  
                  protocol="jms"                                 
                  suspend="false">
    <parameters>
        <parameter name="interval">1000</parameter>
        <parameter name="destination">priceUpdatesQueue</parameter>
        <parameter name="sequential">true</parameter>
        <parameter name="coordination">true</parameter>
        <parameter name="java.naming.factory.initial">QueueConnectionFactory</parameter>
        <parameter name="java.naming.factory.initial">org.apache.activemq.jndi.ActiveMQInitialContextFactory</parameter>
        <parameter name="java.naming.provider.url">tcp://localhost:61616</parameter>
        <parameter name="transport.jms.SessionAcknowledgement">AUTO_ACKNOWLEDGE</parameter>
        <parameter name="transport.jms.SessionTransacted">false</parameter>
        <parameter name="transport.jms.ConnectionFactoryType">queue</parameter>
    </parameters>
    <sequence>
        <send uri="http://localhost:7070/services/PriceManagementService">
            <endpoint>
                <address uri="http://localhost:7070/services/PriceManagementService"
                         format="soap11"/>
            </endpoint>
        </send>
        <!-- [1] 出队消息被注入此序列。 -->
    </sequence>
    <errorHandler>
        <sequence onError="priceUpdateErrorSeq"/> <!-- [2] 错误处理序列。 -->
    </errorHandler>
</inboundEndpoint>
<!-- [3] 将协议指定为 'jms' 以配置 JMS 入站端点。 -->
<!-- [4] suspend 设置为 false。因此，此入站端点处于激活状态。 -->
<!-- [5] 轮询间隔。 -->
<!-- [6] 队列名称。 -->
<!-- [7] JMS 提供者的 URL。 -->
<!-- [8] 使用自动确认模式，在接收后立即通知提供者将消息出队。 -->
<!-- [9] 我们未使用启用事务的 JMS 会话。 -->
<!-- [10] 由于我们使用点对点 JMS 消息模型，因此必须将其指定为 'queue'。 -->
<!-- [11] 将消息发送至 SOAP Web 服务。 -->
```

清单 6-1. 使用 `JMS` 入站端点从队列消费消息

由于我们使用了点对点 `JMS` 消息模型，消息的接收顺序与其在队列中的存储顺序相同。可用于 `JMS` 入站端点的参数详情，请参见 [`https://docs.wso2.com/display/ESB490/JMS+Inbound+Protocol`](https://docs.wso2.com/display/ESB490/JMS+Inbound+Protocol)。

在某些 `JMS` 消费者场景中，您可能需要使用发布-订阅 `JMS` 消息模型。例如，假设存在一个天气数据预警系统，该系统发布天气预警，而订阅者可以接收这些预警。天气预警发布系统可以使用 `JMS` 提供者发布预警，但由于可能存在多个订阅者，它需要使用发布-订阅 `JMS` 消息模型。如图 6-4 所示，假设有两个 Web 服务希望订阅天气预警，即 `WeatherAlertReceiver-1` 和 `WeatherAlertReceiver-2`。但它们都可以通过 `HTTP` 协议接收 SOAP 格式的消息。因此，您可以使用 `WSO2 ESB` 订阅 `weatherAlerts` `JMS` 主题，接收天气预警，然后将其发送至天气预警接收者 SOAP Web 服务。

![A416923_1_En_6_Fig4_HTML.jpg](img/A416923_1_En_6_Fig4_HTML.jpg)

图 6-4. `JMS` 发布者-订阅者消息模型，其中两个 `JMS` 入站端点订阅了同一个主题，接收到的天气预警消息被发送至两个不同的服务

如图 6-4 所示，您可以使用两个 `JMS` 入站端点作为 `WeatherAlert` `JMS` 主题的两个订阅者，当天气预警系统向主题发布消息时，两个入站端点都将接收到天气预警消息。每个 `JMS` 入站端点可以将消息注入到一个序列中，该序列将天气预警消息发送至 `WeatherAlertReceiver-1` 和 `WeatherAlertReceiver-2`。

清单 6-2 展示了两个 `JMS` 入站端点的配置，它们订阅了同一个主题以接收天气预警。任何其他订阅了该主题的外部订阅者也将收到相同的天气预警消息。

```xml
<inboundEndpoint onError="alertErrorSeq"
                  protocol="jms"
                  suspend="false">
    <parameters>
        <parameter name="interval">1000</parameter>
        <parameter name="destination">weatherAlerts</parameter>
        <parameter name="sequential">true</parameter>
        <parameter name="coordination">true</parameter>
        <parameter name="java.naming.factory.initial">TopicConnectionFactory</parameter>
        <parameter name="java.naming.factory.initial">org.apache.activemq.jndi.ActiveMQInitialContextFactory</parameter>
        <parameter name="java.naming.provider.url">tcp://localhost:61616</parameter>
        <parameter name="transport.jms.SessionAcknowledgement">AUTO_ACKNOWLEDGE</parameter>
        <parameter name="transport.jms.SessionTransacted">false</parameter>
        <parameter name="transport.jms.ConnectionFactoryType">topic</parameter>
    </parameters>
    <sequence>
        <sequence key="WeatherAlertsReceiver-1-Seq"/>
        <!-- [4] 用于处理来自入站端点 WeatherAlertsReceiver-1 的消息的序列 -->
    </sequence>
</inboundEndpoint>
<!-- [1] 入站端点 – WeatherAlertsReceiver-1 已订阅 weatherAlerts 主题。 -->
<!-- [2] 您可以将连接工厂类型指定为主题。 -->

<inboundEndpoint onError="alertErrorSeq"
                  protocol="jms"
                  suspend="false">
    <parameters>
        <parameter name="interval">1000</parameter>
        <parameter name="destination">weatherAlerts</parameter>
        <parameter name="sequential">true</parameter>
        <parameter name="coordination">true</parameter>
        <parameter name="java.naming.factory.initial">TopicConnectionFactory</parameter>
        <parameter name="java.naming.factory.initial">org.apache.activemq.jndi.ActiveMQInitialContextFactory</parameter>
        <parameter name="java.naming.provider.url">tcp://localhost:61616</parameter>
        <parameter name="transport.jms.SessionAcknowledgement">AUTO_ACKNOWLEDGE</parameter>
        <parameter name="transport.jms.SessionTransacted">false</parameter>
        <parameter name="transport.jms.ConnectionFactoryType">topic</parameter>
    </parameters>
    <sequence>
        <sequence key="WeatherAlertsReceiver-2-Seq"/>
        <!-- [5] 用于处理来自入站端点 WeatherAlertsReceiver-2 的消息的序列 -->
    </sequence>
</inboundEndpoint>
<!-- [3] 入站端点 – WeatherAlertsReceiver-2 也订阅了同一个主题。 -->
```

清单 6-2. 使用 `JMS` 入站端点订阅 `JMS` 主题

从每个入站端点，天气预警消息被发送至相应的序列，每个序列负责将消息发送至 `WeatherAlertReceiver` 服务。

### ESB 作为 JMS 生产者

到目前为止，您已经了解了如何使用 `WSO2 ESB` 消费 `JMS` 队列或主题中的消息（作为 `JMS` 消息消费者）。同样地，您可能还需要从 `WSO2 ESB` 向 `JMS` 队列或主题生成消息。在这种情况下，`WSO2 ESB` 必须充当 `JMS` 生产者。

在本节中，您将学习如何使用 `WSO2 ESB` 基于 `JMS` API 向外部 `JMS` MoM 生成消息。例如，假设一家连锁超市使用基于 `JMS` 的 MoM 系统（`WSO2 Message Broker`）来存储其销售每个商品的价格更新。这些价格更新需要以 SOAP 消息格式添加到基于 `JMS` 的 MoM，但价格更新信息是通过 `HTTP/REST` API 以 `JSON` 消息格式传入的。如图 6-5 所示，您可以在 `WSO2 ESB` 中使用 `REST` API 来暴露一个基于 `JSON` 的 `HTTP` 接口以接收价格更新，并在中介逻辑中将消息转换为 `SOAP 1.1` 格式，然后将其存储在 `JMS` 队列中。

![A416923_1_En_6_Fig5_HTML.jpg](img/A416923_1_En_6_Fig5_HTML.jpg)

图 6-5. 使用 `JMS` 发送器向 `JMS` 队列生成消息

正如您在第五章中学到的，`REST` API 的配置会将传入的基于 `REST` 的消息转换为所需的 SOAP 消息格式。当我们通过带有 `jms:/..` 协议的地址端点发送消息时，`JMS` 生产者的相关配置就会生效。当您使用该协议时，底层会调用 `WSO2 ESB` 的 `JMS` 传输发送器（您需要在启动服务器之前在 `axis2.xml` 中取消注释并启用 `JMS` 发送器）。您可以在清单 6-3 中找到相关配置，其中您可以将所有 `JMS` 相关参数作为 `JMS` 发送器 URL 的一部分提供。

```xml
...
<address uri="jms:/PriceUpdatesQueue?transport.jms.ConnectionFactory=QueueConnectionFactory">
    <!-- [1] 您可以指定此属性以在接收到请求后立即返回 HTTP 202 接受消息。 -->
    <enableForOneWay>true</enableForOneWay>
    <!-- [2] 由于这是一个异步单向消息，消息流不需要等待响应。此标志用于指示这一点。 -->
</address>
...
<!-- [3] 生成 JMS 消息时，地址端点可以与所有必需的 JMS 连接参数一起使用。请求通过 JMS 传输发送器生成到 JMS Broker。 -->
```

清单 6-3. 使用 `JMS` 发送器向 `JMS` 队列生成消息

在此示例中，我们已向一个队列生成消息。类似地，您可以通过将目标类型更改为主题来向主题发布消息。与生产者一样，您可以使用 `JMS` 发送器向任何符合 `JMS` 规范的消息代理/MoM 产品生成消息。

### 双向 JMS

在大多数消息传递场景中，`JMS` 被用作异步单向消息传递的 API。但可能存在需要在 `JMS` API 之上支持请求-响应消息传递语义的消息需求。基于 `JMS` 的双向消息传递可以通过使用另一个队列/主题来接收响应来实现。`JMS` 提供了 `JMSReplyTo` 消息头字段，用于指定应将消息的回复发送到的目标（队列/主题）。回复中的 `JMSCorrelationID` 头字段可用于将响应与其原始请求关联起来。因此，当 `JMS` 客户端向 `JMS` Broker 发送消息时，它还可以随消息一起发送 `ReplyTo` 头，以便 Broker 可以将响应发送回指定的 `ReplyTo` 队列/主题。`JMS` 客户端可以轮询响应队列以获取响应消息。

在 `JMS` 双向消息传递场景中，可以使用 `ESB` 暴露一个 `JMS` 接口来服务 `JMS` 请求-响应消息传递场景，或者向外部基于 `JMS` 的 MoM 发送消息并从中接收响应。为了进一步理解这些场景，让我们考虑图 6-6 所示的示例。

![A416923_1_En_6_Fig6_HTML.jpg](img/A416923_1_En_6_Fig6_HTML.jpg)

图 6-6. `JMS` 入站端点轮询 `StockquoteQueue` 并将请求注入中介流，该流程通过 `HTTP` 将响应发送到 SOAP Web 服务。响应被发送回 `StockquoteResponseQueue`。

假设一个 `JMS` 客户端应用程序将一个股票报价请求放入 `JMS` 队列（`StockquoteQueue`）中，并随请求一起发送 `JMSReplyTo` 头，该头指定了将等待响应消息的队列（`StockquoteResponseQueue`）。但后端服务仅支持基于 `HTTP` 的 SOAP Web 服务，无法直接接受来自 `JMS` MoM 的请求。这正是您可以使用 `ESB` 从 `JMS` 队列（`StockquoteQueue`）中获取消息、将其发送到 SOAP Web 服务，并将响应放入响应队列（`StockquoteResponseQueue`）的场景。

您可以在 `WSO2 ESB` 中使用 `JMS` 入站端点从队列中获取消息，并通过 `HTTP` 协议将其发送到 SOAP 后端服务。由于 `ESB` 接收到包含响应队列名称的 `JMSReplyTo` 头，`ESB` 知道将响应消息发送到哪里。`JMS` 入站端点的配置将与之前的 `JMS` 消费者场景非常相似，但响应队列是从 `JMSReplyTo` 头中读取的。如果客户端未指定响应队列，您可以在如清单 6-4 所示的入站配置中配置 `transport.jms.ReplyDestination`。

```xml
<inboundEndpoint onError="stockErrorSeq"
                  protocol="jms"
                  suspend="false">
    <parameters>
        <parameter name="interval">1000</parameter>
        <parameter name="destination">StockquoteQueue</parameter>
        <parameter name="transport.jms.ReplyDestination">StockquoteResponseQueue</parameter>
        <!-- [1] 配置用于从入站端点发送响应消息的响应队列。 -->
        ...
    </parameters>
    <sequence>
        <sequence key="StockquoteProcessor-Seq"/>
        <!-- [2] 用于发送从 JMS 入站端点接收到的请求并发送回响应的序列。 -->
    </sequence>
</inboundEndpoint>
```

清单 6-4. 将 `WSO2 ESB` 用作双向 `JMS` 消费者

现在您已经了解了如何使用 `JMS` 入站端点消费队列中的消息并将响应消息发送回响应队列。在某些 `JMS` 集成场景中，您可能还需要在 `JMS` 生产者端进行双向消息传递。

### 集成场景示例

例如，我们考虑图 6-7 中描绘的集成场景。在该场景中，`stockquote`后端 Web 服务只能消费来自 JMS 队列（`StockquoteQueue`）的`stockquote`消息，并且该服务会将`stockquote`响应放入另一个 JMS 队列（`StockquoteResponseQueue`）中。但是客户端应用程序基于 SOAP/HTTP，无法直接与后端服务通信。因此，你可以使用 ESB 通过 HTTP 协议接受来自 Web 服务客户端的请求，并将该请求添加到 JMS 队列（`StockquoteQueue`）中。由于我们需要通过 JMS 将响应接收到一个单独的队列中，因此在通过 JMS 传输发送器发送请求时，你可以指定 `transport.jms.ReplyDestination` 参数。

![A416923_1_En_6_Fig7_HTML.jpg](img/A416923_1_En_6_Fig7_HTML.jpg)

图 6-7. ESB 通过 HTTP 接受 SOAP Web 服务请求，将该请求发送到 JMS 队列，并指定 JMS 响应队列。一旦响应队列中有可用的响应，它就会被发送回 Web 服务客户端。

双向 JMS 生产者场景的配置与之前的 JMS 生产者配置类似；唯一的区别在于，除了 `jms` 端点 URI 之外，你还需要指定 `transport.jms.ReplyDestination=StockquoteResponseQueue` 参数，如清单 6-5 所示。

```
/>
format="soap11"/>

[1] 使用 transport.jms.ReplyDestination=StockquoteResponseQueue 参数来指定响应队列。
[2] 在将响应发送回 Web 服务客户端之前，移除所有 JMS 传输头。
清单 6-5.
使用 WSO2 ESB 作为双向 JMS 生产者
```

由于你在 JMS 连接 URL 中指定了响应队列，一旦有新的响应可用，发送器就会将响应返回给中介流。在中介流中，你可以移除所有 JMS 传输头，因为 HTTP SOAP Web 服务客户端不需要它们。

到目前为止，我们已经讨论了将 WSO2 ESB 与基于 JMS API 的企业消息产品集成的几个用例。它们主要基于 JMS 入站端点和 JMS 发送器术语，只需在配置中进行少量简单变化，你就可以实现这些 JMS 集成场景。在这些场景中，你可能还需要确保 JMS 消费或生产是以事务方式进行的。这将在 JMS 事务规范中讨论，在下一节中，你将学习如何在 WSO2 ESB 中使用 JMS 事务。

### 使用 JMS 事务

JMS 事务旨在确保消息以“全有或全无”的方式接收或发送。例如，在从 JMS 队列消费消息时，当你使用事务性消费消息时，如果处理消息后发送了 `commit()` 消息，JMS 提供者/服务器将不会从队列中删除这些消息。如果发生故障或发出了 `rollback()`，则 JMS 提供者将尝试重新传递消息，在这种情况下，消息将设置重新传递标志。同样，你也可以在 JMS 发送端使用事务。

你可以在 WSO2 ESB 中将 JMS 事务与 JMS 消费者和 JMS 生产者一起使用。以下示例展示了超市场景的一个修改版本，其中价格更新请求必须以事务方式消费。如图 6-8 所示，JMS 入站端点被用作事务性 JMS 消费者。价格更新请求从 JMS 队列中取出，经过处理后发送到 `PriceManagementService`。如果整个消息处理和传递成功，则消费者发送一个提交请求，该请求会从 JMS 队列中移除该消息。但如果发生错误，则会调用故障序列，在故障序列内部，你可以设置回滚标志，这将使消息保留在队列中并尝试重新传递。

![A416923_1_En_6_Fig8_HTML.jpg](img/A416923_1_En_6_Fig8_HTML.jpg)

图 6-8. 使用 JMS 消费者端事务从 JMS 队列获取消息，处理它们，并发送到后端服务

为了配置事务性 JMS 消费者场景，你只需要启用 `SessionTransacted` 属性，并将回滚标志添加到故障序列中，如清单 6-6 所示。重要的是要记住，当你使用 JMS 事务时，你需要确保使用带有阻塞模式的 `Call` 中介，以确保发送发生在同一个线程中，这样你就可以控制事务的提交或回滚。

```
...

true                             
CLIENT_ACKNOWLEDGE

...

...

[1] 配置 JMS 入站消费者以使用事务会话，并将会话确认设置为客户端确认。
[2] 使用带有阻塞模式 `true` 的调用中介，以确保消息发送发生在同一个线程中。
[3] 在故障序列中，指定回滚标志以回滚事务。
清单 6-6.
使用带有 JMS 入站端点的 JMS 消费者端事务
```

我们将 `SessionAcknowledgement` 设置为 `CLIENT_ACKNOWLEDGE`。默认情况下，JMS 消费者使用默认确认模式，该模式通过 `AUTO_ACKNOWLEDGE` 参数指定。`CLIENT_ACKNOWLEDGE` 参数为消费者提供了对消息何时被确认的更多控制权。消费者可以对一组消息进行分组，然后调用消息的确认方法，以指示 JMS 提供者该消息以及在此点之前收到的所有其他消息都已被消费。

因此，如果在消息处理过程中出现问题，这些消息将不会从队列中移除，并且将准备好被重新传递。

### 使用消息存储和消息处理器实现存储转发

在两个系统之间传递消息时，可能存在若干制约因素阻碍流程的顺畅进行。例如，当消息发送方准备发送消息时，接收方可能处于离线状态，或者接收方的消息消费速率与发送方差异很大。在这种情况下，我们需要在发送方和接收方之间存储消息，并允许消息发送方和接收方以完全异步的方式工作。这种消息传递模式称为存储转发消息。

存储转发模式用于存储传入的消息，随后将其转发给预期的接收方。这种方法的主要优势在于，它允许你以异步且可靠的方式将消息发送到后端服务。这些消息可以存储在任何可靠的存储介质中，例如数据库和文件系统，或者两者的组合。

在 WSO2 ESB 中，存储转发消息模式是通过使用两种主要消息结构来实现的，即`消息存储`和`消息处理器`。为了理解在 WSO2 ESB 中实现存储转发模式，我们考虑同一个超市软件解决方案场景。这里有一个 Web 服务客户端，它将价格更新发送给价格管理服务。价格更新是按顺序发送的，因此整个消息系统必须保持顺序传递。但是，价格管理服务的可用性无法得到保证。我们有一个严格的要求：不能丢失任何价格更新，同时价格更新消息的顺序必须得到保持。现在，我们的挑战是使用 WSO2 ESB 实现这个场景。如图 6-9 所示，你可以使用 WSO2 ESB 的`消息存储`和`处理器`来实现此集成场景。

![A416923_1_En_6_Fig9_HTML.jpg](img/A416923_1_En_6_Fig9_HTML.jpg)

图 6-9. 使用消息存储和处理器在价格更新客户端和 `PriceManagement` 服务之间实现有保证的消息传递

在 WSO2 ESB 中，你可以定义一个消息存储来存储消息。但`消息存储`代表一个虚拟的消息存储，它指向一个实际的消息存储介质，例如 JMS 队列或数据库表。消息存储有多种实现方式，在本例中我们使用了一个 JMS 消息存储。JMS 消息存储可以使用任何 JMS 提供者作为底层消息存储介质，在配置消息存储时，你可以提供所有连接到外部 JMS 提供者的详细信息。在清单 6-7 中，展示了 JMS 消息存储的配置。

```
name="java.naming.factory.initial">
org.apache.activemq.jndi.ActiveMQInitialContextFactory
tcp://localhost:61616
1.1
```

[1] 消息存储的名称以及消息存储的实现
[2] JMS 消息存储连接到外部 JMS 提供者所需的参数。
清单 6-7. 定义 JMS 消息存储

一旦此 JMS 消息存储被部署到 ESB 中，它会在 JMS 代理（本例中为 ActiveMQ）中创建一个与该消息存储同名的队列（`JMSMS`）。现在，你可以通过使用 `Store` 中介器，从调解流程中将消息添加到消息流中。在清单 6-8 中，你可以找到一个代理服务，它接收来自 SOAP Web 服务客户端的消息，并将接收到的请求添加到我们之前创建的消息存储中。

```
scope="default" type="STRING">
```

[1] 配置代理服务以接收请求并立即返回 HTTP `202 Accepted` 消息。
[2] 由于这是一个单向消息传递场景，你需要指定此标志。
[3] 使用 `store` 中介器，你可以将消息存储在 JMS 消息存储中，这会将当前请求添加到 JMS 队列。
清单 6-8. 从调解流程向消息存储添加消息

此时，你已经将接收到的请求添加到 JMS 消息存储中，并向 HTTP Web 服务客户端回复了 HTTP `202 Accepted` 响应。现在所有消息都驻留在 JMS 队列中。当需要消费消息存储中存储的消息时，你可以使用消息处理器。消息处理器用于从消息存储中消费消息，然后将它们传递给已配置的后端。当消息处理器向后端发送消息时，我们对消息发送部分拥有更多的控制权。例如，我们可以控制消息传递的速度，或者我们可以可靠地将消息传递到已配置的后端。

根据消息处理器发送消息的特性，WSO2 ESB 提供了两种类型的消息处理器。

*   **转发处理器**：主要用于有保证的消息传递场景。转发处理器从消息存储中获取消息，并将它们发送到已配置的端点。如果消息成功传递给端点，则会将其从消息存储中移除。如果未成功传递，它会根据配置的重试间隔持续重试发送消息。
*   **采样处理器**：适用于速率匹配场景，即客户端的生成速率与消费者的消费速率不同。它的性能优于转发处理器，但不保证可靠传递。

在我们的价格更新场景中，由于我们需要有保证的消息传递，因此必须使用转发消息处理器。由于我们为 JMS 存储使用了队列，这也保证了顺序传递。因此，你可以配置一个转发消息处理器，如清单 6-9 所示。在转发消息处理器的配置中，你可以选择它应从中获取消息的消息存储以及目标端点名称。

```
name="PriceUpdateMP"
targetendpoint=" PriceMgmtServiceEP"     
messagestore="JMSMS">

true
```

[1] 配置一个转发消息处理器
[2] 包含后端服务地址的目标端点名称。
[3] 关联的消息存储实例。
[4] 在失败的情况下，每次消息重试之间的持续时间。
[5] 处理器消费消息的时间间隔（毫秒）。
[6] 后端服务的端点定义。
清单 6-9. 使用转发消息处理器处理消息存储中的消息

你已经了解了如何通过使用基于 JMS 的持久化消息存储，并借助消息存储和处理器来实现存储转发消息模式。但是，消息存储和处理器的使用并不仅限于 JMS 协议。你还可以使用其他消息存储实现，例如 JDBC 消息存储，你可以配置一个数据库来存储来自调解流程的消息。

在利用消息存储和处理器实现有保证的传递场景时，你可能还需要在消息存储层面使用故障转移功能。原始消息存储可能因网络故障、消息存储崩溃或因维护而系统关闭而失败，故障转移消息存储被用作原始消息存储故障的解决方案。因此，通过故障转移消息存储的概念，`store`中介器会将消息发送到故障转移消息存储。然后，当原始消息存储再次可用时，之前发送到故障转移消息存储的消息需要被转发回原始消息存储。计划中的故障转移消息转发处理器正是为此目的而使用的。有关如何使用故障转移消息存储的详细信息，请参见 [`http://docs.wso2.com/enterprise-service-bus/Guaranteed+Delivery+with+Failover+Message+Store+and+Scheduled+Failover+Message+Forwarding+Processor`](http://docs.wso2.com/enterprise-service-bus/Guaranteed%2BDelivery%2Bwith%2BFailover%2BMessage%2BStore%2Band%2BScheduled%2BFailover%2BMessage%2BForwarding%2BProcessor)。

### 与 AMQP、MQTT 和 Kafka 集成

到目前为止，我们讨论了使用 JMS API 的企业级消息传递。但还有许多其他日益流行的企业级消息传递标准和协议。因此，在本节中，您将了解一些在企业集成领域流行的常见企业级消息传递技术。

# 使用 RabbitMQ 集成 AMQP

使用 JMS，您可以用任何其他兼容 JMS 的代理替换任何兼容 JMS 的消息代理。这是使用 JMS API 的主要优势之一。但顾名思义，JMS 本质上是为 Java 应用程序设计的。因此，换句话说，JMS 仅允许我们在 Java 平台内实现消息互操作性，但不允许跨平台互操作性。

AMQP（高级消息队列协议）的主要目标是实现企业级消息传递的跨平台互操作性。例如，图 6-10 说明了基于 JMS 和 AMQP 的系统如何互操作。

![A416923_1_En_6_Fig10_HTML.jpg](img/A416923_1_En_6_Fig10_HTML.jpg)

图 6-10. JMS 与 AMQP。使用 JMS，应用程序 X 和 Y 使用 Java 实现；而使用 AMQP，应用程序 X 和 Y 分别使用 Java 和 C++ 实现

正如您在前一节中所见，使用 JMS，您可以通过 JMS API 使用其客户端库连接到任何兼容 JMS 的消息代理/消息中间件 (MoM)。但这两个应用程序都需要使用 Java 平台实现。然而，使用 AMQP，只要平台兼容 AMQP，您就可以将基于任何平台的应用程序连接到它。在图 6-10 中，您可以观察到基于 Java 的应用程序使用其客户端库 (`RabbitMQ`) 连接到 AMQP 提供者 (`RabbitMQ`)。类似地，另一个基于 C++ 的应用程序可以使用其 AMQP 客户端 (`Qpid`) 连接到 AMQP 提供者。

AMQP 提供了一个行业标准线级二进制协议的规范，用于描述消息应如何结构化和通过网络发送。使用 AMQP，您可以使用任何想要的兼容 AMQP 的客户端库以及任何兼容 AMQP 的代理。

现在让我们看看如何使用 WSO2 ESB 集成基于 AMQP 的企业级消息传递系统。作为示例，考虑一个稍加修改的超市价格更新场景。假设价格更新请求存储在一个全局消息代理——`RabbitMQ`（基于 AMQP）中。每个门店本地的 `RabbitMQ` 代理需要获取价格更新请求。为了实现这个集成场景，您可以使用 WSO2 ESB 作为 AMQP 消费者和生产者，如图 6-11 所示。

![A416923_1_En_6_Fig11_HTML.jpg](img/A416923_1_En_6_Fig11_HTML.jpg)

图 6-11. `RabbitMQ` 入站端点可以从全局价格更新系统消费消息，然后通过 `RabbitMQ` AMQP 发送器将消息添加到本地价格更新系统中

对于消费者端，您可以使用 `RabbitMQ` 入站端点，它可以消费来自 `GlobalPriceUpdates` 队列的消息。`RabbitMQ` 发送器可用于使用 AMQP 协议将消息发送到 `LocalPriceUpdatesQueue`。由于我们使用的是 AMQP，全局或本地的代理或 MoM 都可以替换为任何兼容 AMQP 的代理。此场景的配置（如清单 6-10 所示）与您在上一节中了解的 JMS 生产者-消费者场景非常相似。

```
<endpoint onError="amqpPriceUpdateErrorSeq" protocol="rabbitmq" suspend="false">
    <address uri="rabbitmq:/AMQPProxy?rabbitmq.server.host.name=localhost&amp;rabbitmq.server.port=5672&amp;rabbitmq.queue.name=GlobalPriceUpdates&amp;rabbitmq.queue.route.key=route&amp;rabbitmq.exchange.name=exchange"/>
</endpoint>
```

[1] 消息处理序列。
[2] 将协议指定为 `rabbitmq`
[3] 轮询间隔
[4] `RabbitMQ` 服务器主机名 (AMQP 服务器)
[5] `RabbitMQ` 服务器端口
[6] 消费者目标指向 `GlobalPriceUpdates` 队列。
[7] 处理从 `GlobalPriceUpdates` 队列获取的消息的序列。
[8] 用于向 `LocalPriceUpdates` 队列生成消息的 `RabbitMQ` 发送器。

**清单 6-10.** 使用 `RabbitMQ` 的 AMQP 消费者与生产者场景

除了少数特定于 AMQP/`RabbitMQ` 的配置外，其配置参数与 JMS 非常相似。还有一些其他参数可用于 `RabbitMQ` 入站端点或 `RabbitMQ` 发送器。您可以在以下网址找到每个配置参数的详细信息：[`https://docs.wso2.com/display/ESB490/WSO2+Enterprise+Service+Bus+Documentation`](https://docs.wso2.com/display/ESB490/WSO2+Enterprise+Service+Bus+Documentation)。

如前所述，基于 AMQP 的消息传递相比 JMS 提供了多项优势，例如能够使用单一客户端库自由选择任何兼容 AMQP 的 MoM，以及作为线级协议带来的性能提升。因此，它在现代企业级消息传递标准中变得越来越流行。在下一节中，您将了解另一种消息传递标准——MQTT，它在移动和物联网 ([`https://en.wikipedia.org/wiki/Internet_of_Things`](https://en.wikipedia.org/wiki/Internet_of_Things)) 领域非常流行。

# 集成 MQTT

MQTT（消息队列遥测传输）是一种机器对机器（M2M）/“物联网（IoT）”连接协议。它被设计为一种极其轻量级的发布/订阅消息传输方式。在需要较小代码占用空间和/或网络带宽有限的情况下，该协议对于与远程位置的连接非常有用。

那么，MQTT 与物联网和设备息息相关，但我们为何要关心在企业服务总线（ESB）中使用 MQTT 呢？在许多物联网场景中，通常需要将传统企业应用与基于 MQTT 的系统和设备进行集成。

让我们看一个示例，其中我们使用 WSO2 ESB 作为 MQTT 消费者。假设有一个温度传感器，它每小时收集温度信息并将其发布到 MQTT 代理（例如 `Mosquitto` ([`http://mosquitto.org/`](http://mosquitto.org/))）。并且有一个名为 `WeatherService` 的 RESTful Web 服务，需要根据传感器感知到的最新温度信息进行更新。如图 6-12 所示，您可以使用 WSO2 ESB 从 MQTT 入站端点订阅 MQTT 主题：`TemperatureData`。当该主题上有新数据发布时，它会被馈送到 ESB。ESB 负责通过 HTTP/JSON 将该信息发送给 `WeatherService`。

![A416923_1_En_6_Fig12_HTML.jpg](img/A416923_1_En_6_Fig12_HTML.jpg)

图 6-12. 温度传感器将温度数据发布到 MQTT 主题。一个 MQTT 入站端点订阅了该主题，并在 WSO2 ESB 的中介流程中接收温度更新。然后 ESB 通过 HTTP 将该温度数据发送给天气服务。

此 MQTT 入站端点的配置结构再次与任何 JMS/AMQP 配置类似，但包含一些 MQTT 协议特有的参数。清单 6-11 显示了 MQTT 入站端点的配置。

```
<endpoint sequence="TemperatureDataProcessor" suspend="false">
    <address uri="mqtt:/TemperatureData?mqtt.host.name=localhost&amp;mqtt.host.port=1883&amp;mqtt.topic.name=TemperatureData&amp;mqtt.message.format=json&amp;mqtt.subscription.cleanSession=true&amp;mqtt.subscription.qos=1&amp;mqtt.session.clean=true&amp;mqtt.connection.autoRetry=true">
    </address>
</endpoint>
```

[1] 使用 MQTT 作为入站端点的协议。
[2] MQTT 代理的主机名。
[3] MQTT 代理的端口。
[4] ESB 入站端点已订阅的主题。
[5] 来自该主题的消息格式。
清单 6-11.
使用 MQTT 入站端点订阅并接收来自 MQTT 主题的消息

类似地，在需要向主题发布 MQTT 消息的场景中，ESB 可能也很有用。例如，在图 6-13 所示的场景中，新闻警报必须发送给所有已订阅该主题的移动设备。为了最大限度地减少设备的功耗，它们通过订阅 MQTT 主题来接收新闻警报。REST Web 服务客户端只知道 JSON，并通过 HTTP 发送新闻警报更新。因此，ESB 的任务是将接收到的新闻警报发布到移动设备已订阅的 MQTT 主题。

![A416923_1_En_6_Fig13_HTML.jpg](img/A416923_1_En_6_Fig13_HTML.jpg)

图 6-13. ESB 通过 HTTP 接收 JSON 格式的天气警报，并将消息发送到 MQTT 主题。所有其他订阅者将立即收到该消息。

要将内容发布到 `NewsAlerts` 主题，您可以简单地使用 MQTT 发送器，如清单 6-12 所示。

```
<send>
    <endpoint>
        <address uri="mqtt:/NewsAlerts?mqtt.host.name=localhost&amp;mqtt.host.port=1883&amp;mqtt.topic.name=NewsAlerts&amp;mqtt.message.format=json&amp;mqtt.session.clean=true">
        </address>
    </endpoint>
</send>
```
清单 6-12.
向 MQTT 主题发布消息

配合此 MQTT 发送器，您可以使用与之前在单向消息传递场景中相同的中介逻辑。您可以在 [`http://docs.wso2.com/enterprise-service-bus`](https://docs.wso2.com/display/ESB490/WSO2%2BEnterprise%2BService%2BBus%2BDocumentation) 找到有关 MQTT 相关配置参数的更多详细信息。

到目前为止，您已经了解了两种流行的消息传递标准——AMQP 和 MQTT。值得注意的是，这两个标准针对的是截然不同的应用领域，因此您应该选择最适合自己的方法。WSO2 ESB 对这两种标准提供同等的支持。除了这两个标准之外，还有其他一些流行的企业消息传递标准，例如 Kafka。

# 集成 Kafka

Kafka 是一个分布式消息系统，通过发布者-订阅者模式提供快速、高可扩展且冗余的消息传递。消息生产者可以将数据写入主题，消费者可以从主题读取数据。这些主题被分区并跨多个节点复制，这使 Kafka 成为一个完全分布式的消息代理。

Kafka 允许大量永久或临时的消费者，并支持高可用性和从故障中自动恢复节点。在现实世界的数据系统中，这些特性使 Kafka 成为大规模数据系统组件之间通信和集成的理想选择。Kafka 与其他使用 JMS、AMQP 等的消息代理之间的主要区别在于，Kafka 针对有序的发布订阅进行了优化，而传统代理虽然功能集庞大，但其中许多功能很少使用，反而会降低性能。WSO2 ESB 通过 Apache Kafka 消息系统同时支持消息消费能力和消息生成能力。

![A416923_1_En_6_Fig14_HTML.jpg](img/A416923_1_En_6_Fig14_HTML.jpg)

图 6-14. 使用 WSO2 ESB 作为 Kafka 消费者和生产者。

WSO2 ESB 提供了一个 Kafka 入站端点，允许您订阅 Kafka 主题并将接收到的消息注入到序列中。这与我们迄今为止讨论的所有其他入站端点类似。清单 6-13 显示了从 Kafka 主题接收消息的入站端点的示例配置。此外，WSO2 ESB 可用于向 Kafka 主题发布消息。可以使用 Kafka 连接器在 ESB 序列内部进行发布。您可以使用 WSO2 ESB 的 Kafka 连接器，并在 ESB 消息序列内启动它。启动后，您就可以向给定主题发布消息。与 ESB 连接器概念相关的详细信息将在第 8 章中讨论。

```
<endpoint>
    <kafkaMessageConsumer>
        <property name="bootstrap.servers" value="localhost:9092"/>
        <property name="group.id" value="test-group"/>
        <property name="topic.name" value="test,sampletest"/>
        <property name="enable.auto.commit" value="true"/>
        <property name="auto.commit.interval.ms" value="1000"/>
        <property name="auto.offset.reset" value="highlevel"/>
        <property name="content.type" value="application/xml"/>
        <property name="zookeeper.connect" value="localhost:2181"/>
    </kafkaMessageConsumer>
</endpoint>
...
<endpoint>
    <kafkaMessageProducer>
        <property name="bootstrap.servers" value="localhost:9092"/>
        <property name="topic.name" value="nasdaq"/>
    </kafkaMessageProducer>
</endpoint>
```
清单 6-13.
使用 Kafka 入站端点从 WSO2 ESB 订阅 Kafka 主题，过滤该主题接收到的消息，然后通过 Kafka 连接器将过滤后的消息发布到另一个 Kafka 主题

WSO2 ESB 的企业消息传递能力可用于各种用例，您可以选择最适合您用例的消息代理系统。每个消息传递系统都提供了广泛的参数，您可以在 ESB 入站端点级别或传输发送器/连接器级别进行配置。所有这些参数的详细信息可以在 [`http://docs.wso2.com/enterprise-service-bus`](http://docs.wso2.com/enterprise-service-bus) 找到。

## 总结

在本章中，你学习了：

- 企业消息传递/面向消息的中间件 (MoM) 的基础知识。
- 使用 JMS，你可以构建可互操作的 Java 应用程序，该应用程序可以使用任何符合 JMS 规范的 MoM 来与其他应用程序进行互操作。
- JMS 是一个 API，它允许你编写与消息代理无关的代码，并且你的应用程序可以与任何符合 JMS 规范的 MoM 进行交互。
- 你可以使用 JMS 入站端点从队列或主题消费消息。类似地，可以使用 JMS 发送器向 JMS 队列/主题生成消息。
- JMS 主要设计用于单向异步消息传递，但通过使用单独的队列来处理响应（`JMSReplyTo` 标头），你可以实现 JMS 请求-响应场景。
- JMS 入站端点可以支持双向 JMS，如果客户端未发送 `JMSReplyTo` 标头，那么你可以将响应队列名称指定为 JMS 入站配置的一部分。
- 类似地，使用 JMS 发送器，你可以指定回复目的地并在生产者端执行双向 JMS。
- 存储转发消息模式在企业集成领域中被广泛使用。
- WSO2 ESB 提供了两个主要结构——消息存储和处理器。消息存储是实际消息存储的逻辑表示，通常使用 JMS 进行 JMS 消息存储配置。转发处理器用于实现保证交付的场景，采样处理器用于控制消息处理速率。
- 除了 JMS，其他消息传递技术如 AMQP 和 MQTT 也很流行。
- AMQP 试图定义一个与平台无关的消息传递标准。MQTT 专为设备、机器对机器通信而设计，通常用于低功耗和低带宽的场景。
- AMQP 和 MQTT 的集成是通过在消费者端使用入站端点和在生产端使用 AMQP/MQTT 发送器来完成的。