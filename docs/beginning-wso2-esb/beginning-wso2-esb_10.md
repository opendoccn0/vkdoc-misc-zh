# 8. 集成应用程序、云服务与数据

正如你在第一章中学到的，ESB 设计的主要目标之一是促进各种类型的集成场景。诸如 ESB 之类的集成中间件提供通信、中介、编排、转换、QoS、安全、监控、管理和治理等关键功能，以满足这些不同的集成需求。在 ESB 作为集成技术兴起时，主要的集成需求是支持本地系统和服务的集成。然而，随着 API、移动设备和软件即服务（SaaS）的普及，ESB 必须支持更广泛的集成场景，从传统集成到云服务和 API 的集成。除了 ESB 支持的集成类型外，集成运行时本身也可以是一种云服务。这意味着你可以在云中开发、部署和运行你的集成场景。这被称为集成平台即服务（iPaaS）。

在本章中，我们重点介绍使用 WSO2 ESB 集成作为本地应用程序存在的专有系统以及集成云服务。此外，我们将在本章后面部分讨论 WSO2 ESB 如何用作集成平台即服务（iPaaS）。

让我们从讨论如何使用 WSO2 ESB 集成本地专有应用程序开始。

## 集成专有系统

在任何组织中，都可能存在帮助组织运行其关键业务功能的专有系统。例如，大多数大型组织广泛使用诸如 ERP（企业资源计划）、CRM（客户关系管理）、HRM（人力资源管理）等专有软件系统来运行其关键业务活动。然而，这些系统中的大多数都是单体架构，并且本质上使用专有技术构建。组织通常必须将这些专有系统与组织中的其他类型的软件应用程序集成。

例如，假设某个组织使用 SAP 系统来管理其零售业务，并且还有其他一些业务功能想要与 SAP 系统集成。然而，这些功能是作为 Web 服务构建的。因此，现在组织必须提出一个解决方案来将 SAP 系统与这些 Web 服务集成，这在软件开发方面是一项重大工作。因此，集成中间件供应商将此类专有集成能力作为 ESB 的一部分，以便 ESB 负责集成专有系统的所有繁重工作。

WSO2 ESB 附带多个适配器以连接这些专有系统。让我们从 WSO2 ESB 的 SAP 适配器开始。

#### SAP 集成



#### SAP ERP 与 WSO2 ESB 集成

`SAP ERP` 解决方案提供了可靠高效的平台，可轻松构建和集成企业或业务范围内的数据与信息系统。基于其 `R/3` 系统，`SAP` 应用程序提供了管理财务、资产、成本核算、生产运营与物料、人员、工厂及归档文档的能力。在实现各种业务功能时，组织通常希望将 `SAP` 应用程序与非 `SAP` 应用程序集成。例如，某项业务功能可以通过利用现有的 `SAP` 应用程序和另一个以 Web 服务形式构建的软件应用程序来共同实现。为了满足此类集成需求，`WSO2 ESB` 提供了一个 `SAP` 适配器，允许您将 `WSO2 ESB` 连接到 `SAP` 应用程序，从而使用 `WSO2 ESB` 作为 `SAP` 与非 `SAP` 应用程序之间的通信桥梁。

`SAP` 集成需要具备 `SAP` 的基础知识，这不在本书的涵盖范围之内。

为了将非 `SAP` 系统与 `SAP` 应用程序集成，`SAP` 提供了一个名为 “`SAP Java Connector (SAP JCo)`” 的 Java 连接器。`WSO2 ESB` 在其 `SAP` 适配器内部使用 `SAP JCo` 作为 Java 库。`SAP` 应用程序和非 `SAP` 应用程序可以使用 `IDoc` 或 `BAPI` 调用进行集成。`WSO2 ESB` 使用 `SAP JCo` 适配器来实现 `WSO2 SAP` 适配器。您需要将 `SAP JCo` 适配器安装到您的 `WSO2 ESB` 发行版中。请参考 [`https://docs.wso2.com/display/ESB500/SAP+Integration`](https://docs.wso2.com/display/ESB500/SAP+Integration) 的安装指南。

让我们从如何使用 `IDoc` 将 `SAP` 应用程序与 `WSO2 ESB` 集成开始。

> **注意**
> 
> 在撰写本书时，`SAP` 入站端点未包含在 GA 版本中。然而，`SAP` 集成支持以代理服务的 `SAP` 传输方式提供。因此，您可以在代理服务中使用相同的参数与 `SAP` 传输。

### 基于 IDOC 的集成

中间文档（`IDocs`）用于将数据从 `SAP` 系统传输到外部系统，以及从外部系统传输到 `SAP` 系统。`IDoc` 以电子消息的形式将业务交易数据从一个系统传送到另一个系统。从 `SAP` 到非 `SAP` 系统的传输通过 `EDI`（电子数据交换）完成。`EDI` 将 `IDoc` 中的数据转换为 `XML` 或等效格式。`IDocs` 用于异步事务。（更多信息，请参考 [`http://scn.sap.com/docs/DOC-34785`](http://scn.sap.com/docs/DOC-34785)。）

#### 接收 IDocs

让我们考虑一个与 `WSO2 ESB` 集成的基于 `IDoc` 的用例。假设一个 `SAP R/3` 系统希望将一些采购信息发送给第三方 `SOAP` Web 服务（一个采购管理服务）。采购信息可以通过 `IDoc` 异步数据交换进行传输。在这种情况下，`WSO2 ESB SAP` 适配器充当了 `SAP` 系统和采购管理服务之间的桥梁。

如图 8-1 所示，您可以使用 `SAP IDoc` 入站端点作为 `WSO2 ESB` 与 `SAP R/3` 系统之间的通信接口。

![A416923_1_En_8_Fig1_HTML.jpg](img/A416923_1_En_8_Fig1_HTML.jpg)

**图 8-1.**

`WSO2 ESB SAP` 适配器通过其 `SAP IDoc` 入站端点接收 `IDoc`，然后在 `ESB` 内部将其转换并表示为 `XML` 格式。`SAP` 和 `ESB` 之间的通信是异步单向通信。

为了连接到 `SAP` 系统以接收 `IDocs`，您需要在 `<ESB_HOME>/repository/conf/sap` 中配置 `.server` 文件。

该文件应命名为 `<SAP-GWHOST>.server`，并定义相关属性（请参考 [`https://docs.wso2.com/display/ESB500/SAP+Integration`](https://docs.wso2.com/display/ESB500/SAP+Integration)。）以下是 `SAP_01.server` 文件的示例配置。

```
jco.server.gwhost=/H//S/3299/H//S/3200
jco.server.gwserv=3300
jco.server.progid=IGS.CPT
jco.server.repository_destination=IGS.CPT
jco.server.name=IGS.CPT
jco.server.unicode=1
```

当您配置 `SAP IDoc` 入站端点时，需要使用参数 `transport.sap.serverName` 引用相应的服务器配置（此处我们使用 `SAP_01`）。成功启动 `SAP IDoc` 入站后，您应该能够看到一条包含 `SAP IDoc` 服务器名称和程序 ID 的日志消息。通过查看 `SAP` 系统，您还可以看到已成功建立从 `SAP` 系统到 `ESB` 的 `RFC` 连接。

列表 8-1 显示了此场景的 `SAP IDoc` 入站端点配置。一旦您使用此程序 ID 通过 `RFC` 连接发送 `IDoc`，`ESB` 入站端点将接收它。然后消息被注入到指定的序列中。

```
<?xml version="1.0" encoding="UTF-8"?>
<inboundEndpoint xmlns="http://ws.apache.org/ns/synapse"
                 name="SAPIDocInboundEndpoint"
                 sequence="IDocProcessingSequence"
                 onError="fault"
                 protocol="sap"
                 suspend="false">
    <parameters>
        <parameter name="transport.sap.serverName" key="SAP_01"/>
        <parameter name="transport.sap.enabled">true</parameter>
    </parameters>
</inboundEndpoint>
```

**列表 8-1.** SAP IDoc 入站端点

您可以在该序列内部执行所需的数据映射，以将 `IDoc XML` 格式匹配到后端服务所需的负载。如前所述，整个 `IDoc` 接收消息流是异步的，因此不会向 `SAP` 系统发送回响应。

#### 发送 IDocs

当您将 `SAP` 系统与非 `SAP` 系统集成时，可能需要从非 `SAP` 系统向 `SAP` 系统发送 `IDocs`。`WSO2 ESB` 通过传输发送器促进了 `IDoc` 发送，允许您将 `IDoc` 发送到任何外部 `SAP` 系统。

让我们考虑图 8-2 中描绘的集成场景。假设您想公开一个 `REST API`，用于从外部系统接收商品价格更新，然后希望基于这些价格更新来更新 `SAP R/3` 系统。您可以使用 `REST API` 通过 `HTTP` 接收 `JSON` 消息形式的价格更新。现在，您需要将这些消息转换为 `IDoc` 消息格式，并将其发送到 `SAP` 系统。

![A416923_1_En_8_Fig2_HTML.jpg](img/A416923_1_En_8_Fig2_HTML.jpg)

**图 8-2.**

可以配置 `WSO2 ESB SAP` 传输发送器以向 `SAP R/3` 系统发送 `IDocs`。您可以通过在 `repository/conf/sap` 中指定一个 `.dest` 文件来配置与目标 `SAP` 系统相关的所有参数。您可以从端点配置中引用此 `.dest` 文件。

您在这里需要做的第一件事是，在 `ESB` 配置中将 `SAP R/3` 系统配置为目标。这可以通过在 `<ESB_HOME>/repository/conf/sap` 内部创建一个配置文件 `<SAP-GWHOST>.dest` 来完成。

`*.dest` 属性文件应命名为 `<SAP-GWHOST>.dest`。例如，如果您的 `SAP` 网关名称是 `SAPSYS`，那么文件的名称应为 `SAP_02.dest`。

（请参考 [`https://docs.wso2.com/display/ESB500/SAP+Integration`](https://docs.wso2.com/display/ESB500/SAP+Integration)。）以下是 `SAP_02.dest` 文件的示例配置。

```
jco.client.client=800
jco.client.user=wso2_user_sap02
jco.client.passwd=wso2pass14
jco.client.lang=en
jco.client.ashost=/H//S/3299/H//S/3200
jco.client.gwserv=3300
jco.client.sysnr=00
jco.client.idle_timeout=300
jco.client.logon=0
jco.client.msserv=3600
jco.client.trace=0
jco.client.getsso2=0
jco.client.r3name=CPT
```

您还需要按如下方式在 `axis2.xml` 文件中启用 `IDoc` 传输发送器：

```xml
<transportSender name="sap" class="org.wso2.carbon.transports.sap.SAPTransportSender"/>
```

完成传输发送器端的配置后，您需要决定要在目标 `SAP` 系统创建的 `IDoc` 类型。例如，根据图 8-2 中的用例，价格更新请求应具有要在目标 `SAP` 系统创建的特定 `IDoc` 类型。一旦您确定了要在目标 `SAP` 系统创建的 `IDoc` 格式，您就可以在传入的 `JSON` 格式和 `IDoc XML` 格式之间进行数据映射。数据映射完成后，您可以简单地使用 `call` 中介调用 `IDoc` 端点。

```
**列表 8-2.** 向 SAP 系统发送 IDoc
```

与任何与 `IDoc` 相关的消息传递场景一样，这也是一个单向异步消息传递场景。



既然你现在已经很好地理解了如何通过 IDoc 传输将 WSO2 ESB 与 SAP R/3 系统集成，那么接下来让我们进入 SAP 与 BAPI 的集成。

### 基于 BAPI 的集成

BAPI 是标准化的编程接口或方法，使外部应用程序能够访问 SAP R/3 系统中的业务功能和数据。BAPI 在 BOR（业务对象仓库）中被定义为 SAP 业务对象类型的方法，这些方法执行特定的业务功能。BAPI 可以被视为 RFC 启用功能模块的一个子集，专门设计为 SAP 业务对象的 API。与基于 IDoc 的通信不同，BAPI 是同步调用的，并且会向客户端返回响应数据（在大多数情况下）。

一些 BAPI 和方法提供了基本功能，可用于大多数 SAP 业务对象。

```
用于读取数据的 BAPI - GetList() , GetDetail() , GetStatus() , ExistenceCheck()
用于创建或更改数据的 BAPI - Create() ,Change(),Delete() 和 Undelete() ,
用于批量处理的 BAPI - ChangeMultiple(), CreateMultiple(), DeleteMultiple().
```

让我们考虑一个 BAPI 集成场景，其中 ESB 需要调用驻留在 SAP R/3 系统中的 BAPI。

#### 调用 BAPI

假设你想将从 SAP R/3 系统中以 BAPI 形式暴露的功能，通过 WSO2 ESB 将其作为 REST API 暴露出来。REST 客户端可以调用托管在 WSO2 ESB 中的 REST API，而 ESB 则负责处理与 BAPI 集成相关的复杂性（参见图 8-3）。

![A416923_1_En_8_Fig3_HTML.jpg](img/A416923_1_En_8_Fig3_HTML.jpg)

图 8-3.

WSO2 ESB SAP 传输发送器支持从 ESB 进行远程 BAPI 调用。与 IDoc 发送用例类似，你可以配置一个 `.dest` 文件来指定 SAP 系统的详细信息，并将其用作 BAPI 端点的端点名称。

你需要做的第一件事是在 ESB 配置中，将包含这些远程 BAPI 的 SAP R/3 系统配置为目标。这可以通过在 `<ESB_HOME>/repository/conf/sap` 目录下创建一个配置文件 `<SAP-GWHOST>.dest` 来完成。

`*.dest` 属性文件应命名为 `<SAP-GWHOST>.dest`。例如，如果你的 SAP 网关名称是 `SAPSYS`，那么文件名应为 `SAP_02.dest`。

（请参考 [`https://docs.wso2.com/display/ESB500/SAP+Integration`](https://docs.wso2.com/display/ESB500/SAP+Integration) 。）以下是 `SAP_02.dest` 文件的示例配置。

```
jco.client.client=800
jco.client.user=wso2_user_sap02
jco.client.passwd=wso2pass14
jco.client.lang=en
jco.client.ashost=/H//S/3299/H//S/3200
jco.client.gwserv=3300
jco.client.sysnr=00
jco.client.idle_timeout=300
jco.client.logon=0
jco.client.msserv=3600
jco.client.trace=0
jco.client.getsso2=0
jco.client.r3name=CPT
```

你还需要在 `axis2.xml` 文件中启用 BAPI 传输发送器，具体如下：

```
```

一旦配置好了 SAP R/3 系统的目标，下一步就是决定要在远程 SAP R/3 系统中调用的 BAPI。由于 BAPI 调用是一个远程函数调用（RFC），WSO2 ESB 定义了消息与 RFC 之间的映射。这意味着，如果你需要在 SAP R/3 系统中调用一个 BAPI，你必须在 ESB 内部配置相应的消息格式来调用该 BAPI。如图 8-4 所示，你通过 REST API 接收 JSON 消息，数据映射中介负责将传入的 JSON 消息转换为 WSO2 ESB BAPI 调用消息。

![A416923_1_En_8_Fig4_HTML.jpg](img/A416923_1_En_8_Fig4_HTML.jpg)

图 8-4.

从 WSO2 ESB 暴露 BAPI 接口，使外部 BAPI 客户端能够通过原生 SAP BAPI 远程函数调用使用非 SAP 业务功能

WSO2 ESB 定义了一个通用的消息结构，对应于远程 BAPI 调用。清单 8-3 展示了该结构。你可以定义要调用的 BAPI 名称，以及导入参数、结构和表。因此，这是你必须在 ESB 消息流内部创建的消息格式，然后你可以将其发送到 BAPI 端点。接着，ESB 会将该消息格式转换为其对应的 BAPI 远程函数调用。

```
{要设置到结构字段的字段值}

{字段值}

{字段值}
```

清单 8-3. 在 ESB 中介流中你必须创建的通用 BAPI 结构，用于调用 SAP R/3 系统中的 BAPI

因此，在你的数据映射中介中，你应该创建一个类似于清单 8-3 所示的消息作为输出消息。例如，可以通过构建清单 8-4 所示的消息格式，然后将消息发送到 BAPI 端点，从 WSO2 ESB 调用 `BAPI_COMPANYCODE_GETDETAIL` 的 BAPI RFC。

```
XYZ
```

清单 8-4. 对应于 `BAPI_COMPANYCODE_GETDETAIL` RFC 调用的 WSO2 ESB 消息格式

你可以按照清单 8-5 所示配置 REST API 来调用 BAPI RFC。

```
```

清单 8-5. 通过 WSO2 ESB 将 BAPI RFC 调用暴露为 REST API

从 SAP BAPI 调用接收到的响应也会被转换为相应的 XML 结构。例如，对 `BAPI_USER_GETLIST` 的 BAPI 调用返回的响应具有以下消息格式：

```
WSO2_User
```

你可以通过执行从 BAPI 响应的 XML 结构到客户端期望的 JSON 响应的反向数据映射来完成该场景。

#### 暴露 BAPI 接口

你可以使用 WSO2 ESB 在现有 Web 服务或任何其他后端服务之上暴露 BAPI。这可能听起来像一个不常见的用例，但在 SAP 世界中，你可能需要支持 BAPI 客户端的特定需求，即通过 BAPI 远程函数调用使用非 SAP 业务功能。

正如你在 IDoc 接收用例中所做的那样，你可以配置一个 `.server` 文件，将其命名为 `<SAP-GWHOST>.server`，并定义相关属性（请参考 [`https://docs.wso2.com/display/ESB500/SAP+Integration`](https://docs.wso2.com/display/ESB500/SAP+Integration) ）。以下是 `SAP_01.server` 文件的示例配置。

```
jco.server.gwhost=/H//S/3299/H//S/3200
jco.server.gwserv=3300
jco.server.progid=IGS.CPT
jco.server.repository_destination=IGS.CPT
jco.server.name=IGS.CPT
jco.server.unicode=1
```

然后，你可以配置 SAP BAPI 入站端点。你需要使用参数 `transport.sap.serverName`（此处我们使用 `SAP_01`）引用相应的服务器配置。一旦成功启动 BAPI 端点，外部 BAPI 客户端就可以调用驻留在你的 WSO2 ESB 中的 BAPI RFC。请求消息会被转换为你在前面用例中从 ESB 调用 BAPI 时使用的相同通用 XML 格式。

清单 8-6 显示了该场景的 SAP BAPI 入站端点配置。

```
启用
SAP_01
```

清单 8-6. 通过 BAPI 入站端点从 WSO2 ESB 暴露的 SAP BAPI 接口

当你想要发送回响应时，你必须创建与前面用例中相同的响应 XML 消息结构。BAPI 入站端点会将 XML 响应消息格式转换回 BAPI 响应。

## HL7 集成

Health Level 7 International（HL7）是一套标准，用于在医院信息系统之间传输临床和管理数据。HL7 促进了电子健康信息的交换、集成、共享和检索。HL7 的关键思想是为不同的医疗软件应用程序之间的通信定义一个消息传递标准，以便交换临床和管理数据。



### HL7 消息标准

HL7 在不同版本下定义了几种消息标准。

- **HL7 版本 2.x**：HL7 2.x 版本旨在支持医院工作流程。该标准使用基于分隔符的文本型非 XML 消息格式。
- **HL7 版本 3.x**：HL7 3.x 版本旨在支持所有医疗保健工作流程。该版本使用基于 XML 的消息格式。

在本书的范围内，我们专注于使用 WSO2 ESB 进行基于 HL7 v2.x 的集成场景。HL7 v2.x 集成需求非常普遍，因为大多数现有的医疗信息系统仍在使用 HL7 v2.x。在本书编写时，WSO2 ESB 尚不支持 HL7 v3.x。不过，WSO2 ESB 上已有支持 HL7 v3 的相关工作正在进行中。因此，在本章的剩余部分，我们将专注于 HL7 v2 集成。

让我们看看 HL7 消息在两个医疗信息系统之间是如何传输的。清单 8-7 显示了一个 HL7 消息示例。

```
MSH|^∼\&|HL7SFOHealth|HIS|SFOHealth|HIS|201407271408||ADT^A04|1817457|D|2.5.1|EVN|A04|AL
PID||0493575^^²^ID 1|454721||Foo^BAR^^^^|FOO^BAR^^^^|19480203|M||B|254 E238ST^^Howick^CA³²⁵²^USA||(216)631-4359|||M|AGN|400003403∼1129086|999-|
NK1||CONROY^MARI^^^^|SPO||(216)731-4359||EC|||||||||||||||||||||||||||
PV1||O|O/R||||277^ALLEN^BONNIE^J^^^|||||||||| ||2688684|||||||||||||||||||||||||201407271408||||||002376853
```

因此，这种消息格式可以在 HL7 v2.x 的消费者和生产者之间进行序列化或反序列化。然而，该标准并未规定线路级协议。

作为 HL7 v2.x 系统之间的线路协议，使用了最小底层协议（MLLP）。MLLP 协议在 HL7 社区内有着悠久的使用历史，尽管它从未正式成为 HL7 标准的一部分。MLLP 协议是一种极简的 OSI 会话层组帧协议。假设 MLLP 协议仅在网络环境中使用。因此，在大多数情况下，HL7 v2.x 与 MLLP 一起使用，MLLP 是一种基于文本的 TCP 套接字协议。使用 MLLP 时，HL7 内容由形成数据块的特殊字符括起来。清单 8-8 显示了一个包含 MLLP 的 HL7 消息示例。请注意，`<SB>`、`<EB>` 和 `<CR>` 用于表示不可打印的 MLLP 组帧单字节值 `0x0B`、`0x1C` 和 `0x0D`。（它们不是 XML 标签。）

```
MSH|^∼\&|ZIS|1^AHospital|||199605141144||ADT^A01|20031104082400|P|2.3|||
AL|NE|||8859/15|EVN|A01|20031104082400.0000+0100|20031104082400
PID||""|10||Vries^Danny^D.^^de||19951202|M|||Rembrandlaan⁷^Leiden^⁷³⁰¹TH^""
^^P||""|""||""|||||||""|""PV1||I|3w³⁰¹^""⁰¹|S|||100^van den Berg^^A.S.
^^""^dr|""||9||||H||||20031104082400.0000+0100
```

因此，当 HL7 源系统向目标系统发送消息时，源系统会从目标系统收到一个确认消息（ACK）。HL7 v2.x 中定义了三种类型的 ACK——接受、错误和拒绝。WSO2 ESB 的 HL7 集成支持是基于 HAPI（参见 [`http://hl7api.sourceforge.net/`](http://hl7api.sourceforge.net/)）开源库实现的。

到目前为止，您已经了解了与 HL7 协议相关的基本概念，现在是时候深入了解如何使用 WSO2 ESB 实现不同的 HL7 集成场景了。

### 接收 HL7 消息

HL7 系统与非 HL7 系统之间的集成是 HL7 集成的关键部分。在此特定场景中，假设有一个医疗信息系统（ABC 医疗系统）想要将医疗相关信息发送到基于 SOAP 的医疗服务。由于这两个系统使用不同的消息协议，我们必须使用 WSO2 ESB 作为集成中间件。

在进行实际的集成场景之前，您需要配置一些先决条件。WSO2 ESB 必须能够对消息进行序列化和反序列化，以便在 HL7 和 XML 之间进行转换。为此，必须在 `axis2.xml` 中启用以下消息构建器和格式化器。

```
...
...
```

此外，您必须在 `axis2.xml` 中为 HL7 启用传输发送器，如下所示：

```
true
```

WSO2 ESB 所需的 HL7 组件并未随默认的 ESB 发行版一起提供（因为这会影响发行版大小），您需要从 WSO2 ESB 功能仓库中手动安装这些功能。更多详细信息请参见 [`https://docs.wso2.com/display/ESB500/HL7+Transport`](https://docs.wso2.com/display/ESB500/HL7+Transport)。

### 使用自动 ACK 接收 HL7 消息

我们可以使用 WSO2 ESB 的 HL7 v2 入站端点作为 ESB 层的 HL7 消息接收器。HL7 入站端点本质上在 MLLP 传输之上暴露了一个 HL7 接口，以便 HL7 消息发送方可以通过 MLLP 协议发送消息。确认处理可以通过不同的方式完成，但对于图 8-5 所示的用例，我们假设一旦 ESB 在入站端点级别收到 HL7 消息，就会发送 ACK。

![A416923_1_En_8_Fig5_HTML.jpg](img/A416923_1_En_8_Fig5_HTML.jpg)

HL7 入站端点将 HL7 消息注入指定的序列，并在 ESB 层将消息转换为 XML 规范格式。因此，数据映射发生在 XML 和后端 Web 服务的所需 SOAP 消息格式之间。由于我们配置了自动 ACK，来自后端 Web 服务的响应不会发送回源 HL7 系统，但您可以将其记录、丢弃或对其执行任何任意处理。

清单 8-9 展示了 HL7 入站端点以及处理传入 HL7 消息的序列的配置。

```
true
true
UTF-8
false
false
```

作为 HL7 入站端点的参数，您可以提供一个标志来设置自动 ACK、开始监听通过 MLLP 协议传入的 HL7 消息的 TCP 端口、超时时间（超时到期时会向源端发送自动 NACK）、将 HL7 消息转换为 XML 信息集时是否验证 HL7 消息的标志等。支持的参数列表可以在 [`https://docs.wso2.com/display/ESB500/HL7+Inbound+Protocol`](https://docs.wso2.com/display/ESB500/HL7+Inbound+Protocol) 找到。

### 使用应用 ACK 接收 HL7 消息

上一节中的相同场景可以配置为使用应用确认。在这种情况下，只有在完成整个序列逻辑后，才会将 ACK 发送回客户端。例如，如图 8-6 所示，您可以配置 WSO2 ESB，使其在完成注入序列后发送 ACK。

![A416923_1_En_8_Fig6_HTML.jpg](img/A416923_1_En_8_Fig6_HTML.jpg)



### HL7 与 WebSocket 集成

### 使用 HL7 进行应用层确认

核心思路是：在注入序列的起始阶段（即向后端发送消息之前），通过属性 `HL7_APPLICATION_ACK=true` 指定您希望进行应用层确认。收到响应后，再设置 `HL7_RESULT_MODE=ACK`。应用层确认可以是肯定确认（ACK）或否定确认（NACK），这意味着在调用后端服务时若发生故障，将触发您的故障序列，您可以配置相应的故障序列来发送 NACK。清单 8-10 展示了 HL7 入站端点和注入序列的配置，您可以使用它们来构建一个接收 HL7 消息并使用应用层确认的场景。

```
false
true

UTF-8
false
false

清单 8-10.
使用应用层确认接收 HL7
```

HL7 入站端点的配置与之前的用例非常相似，区别仅在于禁用了自动确认标志。在注入序列中，我们设置 `<property name="HL7_APPLICATION_ACK" value="true" scope="axis2"/>` 以确保这是一个应用层确认场景。然后，在执行必要的数据映射后，将消息发送到后端服务。一旦收到响应，您就可以向原始 HL7 源发回确认了。这可以通过设置 HL7 结果模式、设置用于生成确认的属性，并通过响应发送确认来完成。类似地，在故障场景中，`on-error` 序列将被触发，并且可以从相应的故障序列中触发 NACK。

### 发送 HL7 消息

您可以通过 ESB 将 HL7 消息发送到后端 HL7 系统。WSO2 ESB 既可以充当 HL7 网关，也可以充当非 HL7 到 HL7 的消息网关。假设我们需要连接两个使用 HL7 作为通信协议的不同医疗信息系统。并假设您无法直接连接这两个系统，因为它们之间需要进行一些消息级别的转换，或者您仅仅是想使用 HL7 网关进行监控和分析。因此，如图 8-7 所示，您可以使用 WSO2 ESB 作为两个医疗信息系统（ABC Healthcare 和 XYZ Healthcare）之间的 HL7 网关。

![A416923_1_En_8_Fig7_HTML.jpg](img/A416923_1_En_8_Fig7_HTML.jpg)

**图 8-7.** 使用 WSO2 ESB 连接两个基于 HL7 的医疗系统

在此场景中，HL7 传输发送器用于将消息发送到目标 HL7 信息系统。此场景的配置如清单 8-11 所示。HL7 消息通过 HL7 入站端点接收，注入序列包含与向目标 HL7 系统发送消息相关的逻辑。这里我们使用了应用层确认模式，并且在两个系统之间也使用了数据映射。消息类型配置为 `application/edi-hl7`。

```
false
true

UTF-8
false
false

清单 8-11.
在两个基于 HL7 的医疗信息系统之间接收和发送 HL7 消息
```

除了 HL7 v2.x 之外，WSO2 ESB 还支持医疗保健领域广泛使用的其他协议。

## 基于 FHIR 的集成

快速医疗互操作性资源（FHIR，参见 `hl7.org/fhir`）是由 HL7 创建的下一代标准框架。FHIR 结合了 HL7 v2、HL7 v3 和 CDA 产品系列的最佳特性，同时利用了最新的 Web 标准，并严格关注可实现性。

FHIR 解决方案由一组称为“资源”的模块化组件构建而成。这些资源可以轻松组装成能够解决实际临床和行政问题的运行系统，其成本仅为现有替代方案的一小部分。FHIR 适用于各种环境——手机应用、云端通信、基于 EHR 的数据共享、大型医疗机构中的服务器通信等等。

WSO2 ESB 提供了一个可与基于 FHIR 的系统进行通信的 FHIR 连接器（`https://docs.wso2.com/display/ESBCONNECTORS/FHIR+REST+Connector`）。关于如何在 WSO2 ESB 中使用连接器的详细信息，将在本章后面部分介绍。

#### WebSocket 支持

WebSocket 绝不是一个专有协议，但鉴于其相对于其他协议的独特特性，我们将其列在本节中。从历史上看，创建需要双向通信（客户端向服务器发送请求，服务器也可以向客户端发送请求）的 Web 应用一直是一个重大挑战。过去为了在 HTTP 等现有协议上实现这一点而使用的变通方案，结果证明效率低下。

-   **轮询：** 使用此方法，客户端定期轮询服务器，服务器立即响应（可能返回新数据或不返回数据）。当没有可用数据时，这种方法极其低效，因为它浪费了 CPU 和带宽。

-   **长轮询：** 这是轮询的改进版本，服务器不会立即响应；而是等待直到有新的数据可用。一旦新数据可用，就将其发送回客户端。客户端立即再次发送请求，长轮询继续下去。同样，随着时间推移，为打开大量连接，这种方法会浪费带宽和 CPU。

-   **流式传输：** 通过流式传输，客户端发起连接并发送初始请求。服务器等待，直到有要发送的新数据。一旦新数据可用，就会持续将其发送给客户端。连接会永久保持打开状态。此方法允许服务器无限期地发送事件，但不能支持客户端到服务器的消息（因此，这是半双工通信）。

除了这些方法本身存在的局限性之外，在每个消息中使用 HTTP 头部也是另一个主要的开销。因此，在大多数情况下，由于不必要的头部数据，大量带宽被浪费。另一方面，连接的建立和关闭也极其昂贵。因此，有必要制定一个能够满足这些需求的标准协议，并且该协议应与现有协议兼容。

WebSocket 协议通过对双向流量使用单个 TCP 连接，并使用 HTTP 作为初始握手协议来解决这些需求，从而使其能与现有基础设施协同工作。

在我们深入探讨 WSO2 ESB 的 WebSocket 集成场景之前，让我们先快速了解一下 WebSocket 协议在典型消息传递场景中的工作方式。

如图 8-8 所示，该协议主要有两个部分：握手和数据传输。

-   客户端向服务器发起连接并发送 HTTP 请求。这是一个 HTTP GET 请求，其中包含了将连接升级到 WebSocket 的请求。客户端通过发送 `Upgrade: websocket` 和 `Connection: Upgrade` 来通知服务器。客户端还会发送其他与 WebSocket 握手相关的 HTTP 头部。
-   服务器以 HTTP 101 状态码（切换协议）进行响应。至此握手过程完成。
-   现在连接已建立，客户端或服务器可以使用同一连接以全双工模式发送消息。在 WebSocket 数据传输期间，没有请求-响应消息传递的概念。
-   任何一方都可以终止已建立的连接。

![A416923_1_En_8_Fig8_HTML.jpg](img/A416923_1_En_8_Fig8_HTML.jpg)

**图 8-8.** WebSocket 协议概述

WebSocket 中使用的消息可以是文本或二进制格式。

既然您已经对 WebSocket 协议的工作原理有了基本的了解，我们可以继续探讨 WSO2 ESB 的 WebSocket 集成功能了。

### WebSocket 到 WebSocket 的集成



假设你需要集成两个基于 WebSocket 的系统——一个电子商务网站门户和一个订单管理系统。内部的基于 WebSocket 的 `OrderManagement` 服务不能直接暴露给外部客户端，必须通过一个中间 WebSocket 网关来暴露。因此，这里的核心需求是使用 WSO2 ESB 实现一个 WebSocket 网关，以促进这两个系统之间的消息传递。

WSO2 ESB 提供了一个 WebSocket 入站端点，你可以使用它从 WSO2 ESB 暴露一个 WebSocket 接口。对于出站 WebSocket 调用，你可以使用 WebSocket 传输发送器。要使用 WebSocket 发送器，你需要在 `axis2.xml` 文件中启用它。

如图 8-9 所示，通过一个 WebSocket 入站端点向电子商务网站门户暴露了一个 WebSocket 接口。出站端点与 WebSocket 传输发送器一起使用，以连接到 `OrderManager` WebSocket 服务。

![A416923_1_En_8_Fig9_HTML.jpg](img/A416923_1_En_8_Fig9_HTML.jpg)

图 8-9. 使用 WSO2 ESB 作为 WebSocket 消息网关

正如你在上一节所学，WebSocket 消息传递模式需要在数据交换之前进行握手。因此，在图 8-9 所示的场景中，我们配置消息流，使得所有握手消息和数据交换消息都通过序列独立流动。然而，有一个重要的方面需要考虑。WebSocket 不是请求-响应协议；因此，应该有特定的方式来处理服务器发起的消息或服务器推送。让我们仔细看看这个集成场景的配置，如代码清单 8-12 所示。

```
orderManagementServerPushSeq

fault

代码清单 8-12.
使用 WebSocket 入站端点和 WebSocket 传输发送器进行 WebSocket 到 WebSocket 集成
```

如代码清单 8-12 所示，WebSocket 入站端点具有 `port` 作为参数，以及注入序列（WebSocket 消息被注入到的序列）和一个用于处理服务器推送消息的分派序列。因此，正如我们之前讨论的，由于 WebSocket 不是纯粹的请求-响应协议，所有从服务器到客户端的消息都通过分派序列。

- `inbound.ws.port`：WebSocket 入站端点开始监听传入消息的 HTTP 端口。
- `sequence`（入站端点的属性）：通用入站端点参数，指定注入序列。从客户端到服务器的 WebSocket 消息通过此序列。
- `ws.outflow.dispatch.sequence`：所有从服务器流向客户端（服务器推送消息）的消息都通过此序列。
- `ws.client.side.broadcast.level`：我们使用此参数在不同订阅者之间广播消息。（值 0 表示不广播。）这将在下一个用例中进一步解释。
- 出站端点可以指定以 `ws://` 为前缀的后端 WebSocket 服务。

还要注意，注入序列启用了 `OUT_ONLY` 参数，因为消息传递不是请求-响应风格。服务器推送分派序列使用响应调解器处理服务器发送的消息（但是，这些消息并不是真正的响应）。

因此，在这个用例中，我们实际上并没有处理任何 WebSocket 消息内容（数据交换）。所有握手消息和数据交换消息都通过 ESB 层发送。

当我们进行 WebSocket 到 WebSocket 集成时，重要的是要记住，参与集成的基于 WebSocket 的系统之间的所有消息交换都通过 WSO2 ESB 发送。这包括握手消息以及全双工 WebSocket 数据帧。如果你想要专门过滤掉与握手相关的消息，你需要使用一个过滤器调解器，检查属性 `$ctx:websocket.source.handshake.present`。你可以在以下与子协议相关的用例中找到类似场景的详细用例。

### 使用帧广播的 WebSocket 到 WebSocket 集成

WebSocket 协议可用于实现发布者-订阅者消息模式，这样我们可以将 WebSocket 帧广播给基于其连接的订阅者路径而连接的 WebSocket 客户端。当我们想要通过入站端点在一组连接的客户端上分发数据帧时，这非常有用。为了理解订阅者路径和帧广播的用途，请考虑图 8-10 中描述的场景。

![A416923_1_En_8_Fig10_HTML.jpg](img/A416923_1_En_8_Fig10_HTML.jpg)

图 8-10. WebSocket 帧在已连接订阅者路径 `weatherdata` 的客户端之间广播

在这个场景中，有一个基于 WebSocket 的天气数据后端服务。而不是直接暴露天气数据服务，需要通过一个单独的 WebSocket 接口来暴露它，该接口还可以支持发布者-订阅者消息传递。这意味着，任何使用给定订阅者路径连接到 WSO2 ESB WebSocket 接口的 WebSocket 客户端都将接收到发送到该特定订阅者路径的消息。

这个场景的实现与上一个用例非常相似，但我们需要设置 `ws.client.side.broadcast.level = 2`。通过设置此参数，所有使用相同订阅者路径连接的客户端都将接收到 WebSocket 帧，但将帧发布到入站端的客户端除外。广播级别的使用可以总结如下：

- **级别 0**：只有唯一的客户端可以从 WebSocket 入站端点接收帧。
- **级别 1**：所有使用相同订阅者路径连接的客户端都将接收到 WebSocket 帧。
- **级别 2**：所有使用相同订阅者路径连接的客户端都将接收到 WebSocket 帧，但将帧发布到入站端的客户端除外。

WebSocket 入站端点的相应配置如代码清单 8-13 所示。因此，每个使用订阅者路径 `http://host:port/weatherdata` 连接到 WebSocket 入站端点的客户端都将接收到为该特定订阅者路径广播的 WebSocket 帧。注入序列和分派（服务器端消息处理）序列的配置与上一个用例非常相似。

```
weatherDataServerPush_Seq

fault

代码清单 8-13.
带订阅的 WebSocket 到 WebSocket 集成
```

到目前为止，我们讨论的用例都没有处理作为 WebSocket 帧传输的数据。相反，我们只是简单地在 ESB 层传递它。在下一节中，让我们看看需要读取和处理（即转换）WebSocket 帧内容的场景。

### 带数据映射的 WebSocket 到 WebSocket 集成

WebSocket 规范没有详细说明通过 WebSocket 通道传输的帧的内容类型。与 HTTP（一种应用层协议）不同，在 WebSocket 协议中，传入消息中没有足够的信息来处理这些消息。这些消息要么是文本帧，要么是二进制低级帧。



### WSO2 ESB 中的 WebSocket 与 HTTP 集成

正因如此，WSO2 ESB 在 WebSocket 上定义了一个自定义子协议。在 WebSocket 通道建立的初始握手阶段，我们通过 HTTP 头部交换内容类型子协议类型。这使客户端和服务器双方都能了解它们所通信帧的内容类型。

#### 子协议

- 客户端可以通过在其握手中包含 `Sec-WebSocket-Protocol` 字段来请求服务器使用特定的子协议。如果指定了该字段，服务器需要在其响应中包含相同的字段以及一个选定的子协议值，以建立连接。
- 来源：[`https://tools.ietf.org/html/rfc6455#page-4`](https://tools.ietf.org/html/rfc6455#page-4)

为了理解使用 WSO2 ESB 自定义子协议处理内容的概念，我们假设之前讨论过的电子商务和 `OrderManagement` 服务场景有一个需求，需要对 WebSocket 帧进行一些数据转换。换句话说，从电子商务门户发送的 WebSocket 帧不能直接发送给 `OrderManagement` 服务。因此，在 ESB 消息流内部，你需要使用数据映射器对其进行转换。

如图 8-11 所示，WebSocket 帧内容的消息格式是 JSON。ESB 层所需的转换是 JSON 到 JSON 的转换，转换后的消息也以 WebSocket 帧的形式发送。当电子商务门户向 WSO2 ESB 发送 WebSocket 帧时，需要有一种方法来确定 WebSocket 帧内容的内容类型。为此，WSO2 ESB 要求在握手期间拥有与内容类型相关的子协议头（由 WSO2 ESB 定义）。即 `Sec-WebSocket-Protocol: synapse(contentType='application/json')`。当电子商务门户与 WSO2 ESB WebSocket 监听器进行握手时，电子商务门户应发送此头部。

![A416923_1_En_8_Fig11_HTML.jpg](img/A416923_1_En_8_Fig11_HTML.jpg)

*图 8-11. 来自电子商务门户的 WebSocket 帧在被发送到 `OrderManagement` 服务之前，使用数据映射器进行转换。两个系统都使用自定义子协议头部来传输与内容类型相关的数据。*

一旦握手完成，WebSocket 入站端点可以根据初始握手期间指定的内容类型构建所有后续的 WebSocket 帧。因此，在 ESB 消息流（注入序列）内部，你可以使用数据映射器将消息格式映射为 `OrderManagementService` 的消息格式。

如前所述，两个系统之间与 WebSocket 通信相关的所有消息都流经 WSO2 ESB。这包括握手相关的消息以及数据帧。因此，数据映射逻辑必须仅针对 WebSocket 帧显式执行。所以，如代码清单 8-14 所示，我们使用 `$ctx:websocket.source.handshake.present` 属性过滤了 WebSocket 帧，并相应地执行了数据映射。

此外，当我们从 ESB 向 `OrderManagement` 系统发送 WebSocket 帧时，我们还必须发送带有我们在中介流中转换的内容类型（在本用例中为 JSON）的 WebSocket 帧。这通过使用在 `axis2` 作用域定义的 `websocket.accept.contenType` 属性来完成。我们使用此属性通知 WebSocket 发送器以 JSON 内容类型构建帧，并包含我们用来确定 WebSocket 帧内容的相同子协议头部。

```
orderManagementServerPushDataMapper_Seq

fault
```

*代码清单 8-14. 使用子协议支持数据映射的 WebSocket 到 WebSocket 集成*

如您所见，构建此类集成场景的主要需求之一是支持 WSO2 ESB 定义的自定义子协议头部，以满足 WebSocket 帧中内容感知场景的需求。

#### WebSocket 到 HTTP 集成

WebSocket 集成领域的主要需求之一是通过 WSO2 ESB 将非 WebSocket 的 HTTP 服务公开为支持 WebSocket 的服务。假设之前的 `OrderManagement` 不是基于 WebSocket 的，而是基于传统的 HTTP 1.x。现在您想通过 WebSocket 接口公开相同的功能。

您可以通过简单地引入一个 WebSocket 入站端点，使用 WSO2 ESB 实现此用例。如图 8-12 所示，由于您必须将 WebSocket 数据帧映射到 HTTP 请求，因此有必要在握手期间将内容类型相关的信息作为子协议头部的一部分。

![A416923_1_En_8_Fig12_HTML.jpg](img/A416923_1_En_8_Fig12_HTML.jpg)

*图 8-12. 为现有的非 WebSocket 基础的 HTTP 服务公开 WebSocket 接口*

注入序列可以简单地忽略握手相关的消息，因为无需将握手传播给不使用 WebSocket 的 HTTP `OrderManagement` 服务。如代码清单 8-15 所示，您在 WebSocket 入站端点的注入序列中需要的唯一重要逻辑是过滤并丢弃握手消息。WebSocket 帧被转换并作为 HTTP 请求发送到后端服务。响应在 WebSocket 入站端点被转换回服务器发送的消息。

```
orderManagementServerPushSeq

fault
```

*代码清单 8-15. 将 HTTP 后端服务公开为 WebSocket 接口*

然而，采用这种方法，您的 WebSocket 接口完全受底层 HTTP 服务的约束。例如，您的 WebSocket 接口不会发送任何由后端服务发起的 WebSocket 帧。相反，所有消息交换都以请求-响应风格的消息传递进行。

#### HTTP 到 WebSocket 集成

在现有 WebSocket 服务之上公开 HTTP 接口听起来像是一个不常见的要求。尽管如此，仍然可能存在这样的用例，因此我们将其作为与 WebSocket 相关的最后一个用例包含在内。与之前我们实现 WebSocket 到 HTTP 的场景不同，由于这两种协议不匹配，此场景受到的限制更多。

假设一个遗留客户端应用程序想要使用您基于 WebSocket 的 `OrderManagement` 服务。由于客户端不支持 WebSocket 协议，您需要向客户端公开一个 HTTP 1.x 接口作为 REST API。

![A416923_1_En_8_Fig13_HTML.jpg](img/A416923_1_En_8_Fig13_HTML.jpg)

*图 8-13. 在现有 WebSocket 服务之上公开 HTTP 接口*

但是，我们无法在此特定场景中实现请求-响应消息传递模式。这意味着来自 HTTP 客户端的请求应该是单向消息，并带有 202 Accepted 响应。因此，HTTP 客户端只能发送单向 HTTP 消息，这些消息会被转换回 ESB 到 `OrderManagement` 服务的 WebSocket 帧。相关配置如代码清单 8-16 所示。

```
```

*代码清单 8-16. 将 WebSocket 服务公开为 HTTP 1.x 接口*

您可以通过 WebSocket 传输发送器简单地调用 WebSocket 服务，并且通过使用 `FORCE_SC_ACCEPTED` 和 `OUT_ONLY` 属性，将入站 HTTP 请求视为单向入站消息。

## 使用本地传输的 JVM 内调用



### 使用本地传输进行内部服务调用

在某些情况下，ESB 可能需要从另一个序列、代理服务或 REST API 调用其自身的代理服务或 REST API。在这种情况下，如果你通过其 URL（例如，`http://locahost:8280/services/MyProxy`）调用代理服务或 REST API，它将通过 HTTP 传输层进行调用。因此，即使调用内部托管的 REST API 或代理服务，也必须进行冗余的网络级调用。

WSO2 ESB 通过其本地传输支持`in-jvm`/本地服务调用。你只需在 ESB 中启用本地传输，方法是在`axis2.xml`中添加以下传输发送器并移除所有“本地”发送器和接收器。

```
```

你还必须在`$SESB_HOME/repository/conf/carbon.xml`文件中配置以下`ServerURL`。

```
https://${carbon.local.ip}:${carbon.management.port}${carbon.context}/services/
```

完成此配置后，你可以简单地通过其本地/`in-jvm` URL 调用任何代理或 REST API。例如，假设你有一个托管在 WSO2 ESB 中的代理服务，地址为`http://locahost:8280/services/MyProxy`。如果你想通过本地传输调用该服务，可以使用以下配置。

建议对所有内部代理服务和 REST API 的调用使用本地传输，因为它减少了开销，因为没有了冗余的网络级调用。

## 集成云服务

正如你在前一节中学到的，集成本地系统是 ESB 的一个关键需求，因为任何组织都有这样不同的 IT 应用程序。然而，随着基于云的软件应用程序的日益普及，大多数组织将其 IT 业务的很大一部分运行在基于云的软件即服务（SaaS）应用程序上。例如，如果考虑 CRM（客户关系管理）软件，Salesforce 是其中最流行的软件解决方案之一。它完全作为 SaaS 应用程序运行，对消费者组织来说维护成本为零。除了 SaaS 解决方案的不断增长，大多数组织还利用以 API 形式公开的业务功能。例如，流行的日常软件工具如 Facebook、Twitter 等与其他软件应用程序一起被大量使用。这些软件解决方案的大部分功能都以 API 形式公开。因此，任何企业都可能希望将其软件与 SaaS 解决方案或任何公共 API 进行集成。

总之，企业集成领域已经进入一个更加动态和多样化的空间。因此，任何 ESB 都必须支持广泛的应用程序、API 和 SaaS 解决方案。

### 什么是 ESB 连接器？

大多数 SaaS 解决方案和 API 向外部方公开标准接口，以便其使用业务功能。例如，Salesforce 为其所有业务功能提供了丰富的 SOAP（和 REST）API，而 Twitter 则提供了一个 REST API，用于在其网站（`twitter.com`）之外执行所有与 Twitter 相关的活动。因此，你可以配置 ESB 基于标准技术（如 REST 或 SOAP Web 服务）直接使用这些 API。然而，如果 ESB 用户必须从头开始使用这些云服务 API 构建集成解决方案，他们将不得不投入更多精力处理每个 API/SaaS 的复杂性，而不是专注于其业务用例。

因此，ESB 必须提供一种便捷直观的方式，以便从 ESB 层使用这些云服务/API。另一方面，可能存在数百甚至数千个 API 和 SaaS 解决方案，在一个单一的 ESB 产品中包含对所有 API/SaaS 解决方案的支持几乎是不可能的。我们需要一种更加解耦和可扩展的方式来在 ESB 中支持云服务集成。

考虑到所有这些需求，WSO2 ESB 引入了具有以下特性的连接器概念。

* WSO2 ESB 连接器提供了一种简单的抽象，用于从 ESB 消息流中访问底层云服务、SaaS、API 或应用程序。调用底层云服务的所有复杂性对 ESB 用户是透明的。
* WSO2 ESB 连接器与 ESB 运行时完全解耦。相反，它们是使用 WSO2 ESB 的扩展点构建的，因此不依赖于特定的 ESB 版本。它们独立于 WSO2 ESB 版本进行开发和发布。
* 同一个 API 可以有多个连接器，这些连接器基于该 API 所暴露的不同技术。

在进入 ESB 连接器的用例之前，理解如何使用基本的 ESB 构造来实现连接器非常重要。WSO2 ESB 的所有连接器都是 100%开源的，你可以从 WSO2 连接器商店下载并使用它们，地址为`https://store.wso2.com/store/assets/esbconnector`。

### ESB 连接器的结构

ESB 连接器是使用序列和端点模板构建的，这些模板你在前面的章节中已经学习过。连接器是一个逻辑实体，包含一组模板。每个模板代表与底层云服务或应用程序相关联的一个操作。例如，假设我们正在使用 ESB Twitter 连接器。Twitter 连接器有多个操作，每个操作在连接器内部都有一个匹配的序列模板。该序列模板包含调用 Twitter API 所需的 ESB 中介逻辑。当你使用连接器时，实际上是在调用这些模板。然而，调用连接器操作的方式与调用通用模板的方式不同。连接器中可用的模板可以以不同的方式被调用。

### 使用 ESB 连接器

假设你想从你的一个 ESB 消息流（序列）中调用 Twitter 更新操作。你可以通过调用 Twitter 连接器的`updateStatus`操作来简单地完成此操作。在此之前，你必须配置`init`操作，在其中传递你账户的所有 Twitter 特定信息。也可以将此信息存储为本地条目，并从 Twitter 操作中引用相应的配置。

在清单[8-17]中，你可以找到如何初始化 Twitter 连接器，然后使用该特定账户进行状态更新。以下示例还展示了如何将`cofigKey`属性与连接器操作一起使用，你可以将连接器配置（如密钥、秘密等）与连接器操作一起使用。通过这种方法，你无需在调用连接器操作之前使用`init`操作。在以下用例中，我们首先使用 kasun 的凭据更新状态，然后第二个`updateStatus`操作使用`otherTwitterAcc`的 Twitter 账户完成。

对于每个连接器操作，你可以传递消息上下文变量（以`$ctx`开头）或任何其他硬编码参数。在清单[8-17]中，我们向第一个`updateStatus`操作传递了多个变量，而`status`作为静态参数传递。

```
{$ctx:consumerKey}
{$ctx:consumerSecret}
{$ctx:accessToken}
{$ctx:accessTokenSecret}

This is kasun's status update
{$ctx:inReplyToStatusId}
{$ctx:possiblySensitive}
{$ctx:latitude}
{$ctx:longitude}
{$ctx:placeId}
{$ctx:displayCoordinates}
{$ctx:trimUser}
{$ctx:mediaIds}

{$ctx:status}
{$ctx:inReplyToStatusId}
{$ctx:possiblySensitive}
{$ctx:latitude}
{$ctx:longitude}
{$ctx:placeId}
{$ctx:displayCoordinates}
{$ctx:trimUser}
{$ctx:mediaIds}

清单 8-17. 使用 Twitter 连接器
```



当您需要传递诸如密码、秘钥、密钥等信息时，将它们作为明文配置的一部分可不是个好做法。您必须将这些信息保存在 WSO2 ESB 的安全存储中。为此，WSO2 ESB 提供了安全库（Secure Vault）工具，用于将敏感信息存储在 ESB 的安全存储中，并通过别名来引用这些信息。

例如，假设您希望安全地存储 Twitter 操作中 `consumerSecret` 参数的值。您可以使用安全库工具将该参数的实际值存储在 WSO2 ESB 中（请参阅 [`https://docs.wso2.com/display/ESB500/Working+with+Passwords`](https://docs.wso2.com/display/ESB500/Working+with+Passwords) 了解如何配置安全库）。假设您使用别名 `kasun.consumer.secret` 将该值存储在 ESB 安全库中。现在，您可以在连接器配置中使用该别名，如清单 8-18 所示。

```
{$ctx:consumerKey}
{wso2:vault-lookup('kasun.consumer.secret')}
{$ctx:accessToken}
{$ctx:accessTokenSecret}

清单 8-18.
将安全库与连接器参数结合使用
```

有些连接器操作可能具有比简单字符串参数更复杂的负载。此外，某些连接器操作可能返回具有复杂消息结构的负载。例如，让我们考虑一个 Salesforce 集成用例。这里我们调用一个 Salesforce 查询操作，从 Salesforce 中检索一组 `Accounts`。返回的消息负载包含一个采用 XML/SOAP 消息格式的账户信息列表。因此，在调用连接器操作之后，您可以在序列内应用任何通用的中介逻辑。

```
select id,name from Account

清单 8-19.
处理从连接器操作返回的消息负载
```

类似地，您可以将复杂的消息格式作为连接器参数的一部分进行传递。在清单 8-20 所示的 Salesforce `Upsert` 操作中，我们使用了负载工厂（payload factory）来创建 Salesforce `Upsert` 操作所需的消息负载。

```
0019000000aaMkZ
newname001

newname002

Id
{//sfdc:sObjects}

清单 8-20.
使用复杂消息格式作为连接器参数
```

要使用连接器并调用连接器操作，您实际上并不需要深入理解 XML 配置层级中的所有方法和参数。相反，如果您使用 WSO2 ESB 开发工具，只需选择要使用的连接器，然后选择要执行的操作，其对应的参数就会显示在可视化编辑器中。我们将在第 10 章中介绍如何使用 ESB 开发工具处理连接器，这一章将讨论 WSO2 ESB 的开发流程。

当您将连接器与数据映射器一起使用时，可以使用连接器中可用的静态方案或动态方案。连接器方案的概念适用于每个连接器操作，它定义了连接器操作所接受的消息的消息结构（传入消息格式）以及响应的消息结构（传出/返回消息格式）。有些连接器支持静态消息格式，也有些连接器（如 Salesforce）具有动态/可变方案。对于这些连接器，开发者工具会连接到这些 API 以检索元数据，并据此确定消息格式。

#### 入站连接器

在前几章中，您已经了解了入站端点的概念。入站连接器的概念正是建立在入站端点概念之上的。让我们以 Salesforce 为例来理解入站连接器的概念。Salesforce 标准 API 允许您调用与其业务用例相关的各种操作。这是一个拉取（pull）API，客户端从 Salesforce 拉取信息。Salesforce 还提供了一个“流式（streaming）”API，消费者可以使用该 API 以安全且可扩展的方式接收符合您定义的 SQL 查询的 Salesforce 数据变更通知。

为了支持此类流式 API，WSO2 ESB 引入了入站连接器的概念。入站连接器本质上是一种入站端点，它与 ESB 运行时完全解耦，并且可以动态部署到 ESB 运行时中。入站连接器的运行时行为几乎与入站端点相同。您可以配置入站连接器，并指定一个注入序列来处理通过流式 API 接收到的消息。

在以下示例中，您会发现一个将 WSO2 ESB 连接到 Salesforce 流式 API 的用例。注入序列处理来自 Salesforce 的流式/推送消息。在使用流式 API 之前，需要在 Salesforce API 层级配置“推送主题（push topics）”。清单 8-21 展示了 Salesforce 流式连接器的示例配置。

```
true
true
xxx@gmail.com
https://login.salesforce.com
xxxxYYYY
InvoiceStatementUpdates

cometd
35.0
22.0

清单 8-21.
Salesforce 流式连接器：示例配置
```

有关如何在 Salesforce 层级执行此操作的更多详细信息，请参阅 [`https://docs.wso2.com/display/ESBCONNECTORS/Configuring+Salesforce+Streaming+Connector+Operations`](https://docs.wso2.com/display/ESBCONNECTORS/Configuring+Salesforce+Streaming+Connector+Operations)。完成该配置后，您只需在 ESB 端部署入站连接器，然后注入序列即可处理来自 Salesforce 的所有推送/流式消息。

#### 集成 Salesforce 和 SAP

现在您已经充分理解了 ESB 连接器的基本原理以及如何在 ESB 中介流中使用连接器。接下来，让我们看看如何利用 ESB 连接器实现一个真实的集成用例。假设您需要实现一个场景：将信息从 SAP 系统发送到您的 Salesforce CRM。假设客户信息存储在 SAP 中，需要将其添加并同步到您的 Salesforce CRM 的客户信息中。为此，您可以在 SAP 端使用基于 SAP IDoc 的集成，并配置 WSO2 ESB 在 ESB 层接收“客户主数据 IDoc”。一旦我们在 ESB 层接收到客户主数据 IDoc，我们就可以配置数据映射，然后调用 Salesforce 更新操作。

![A416923_1_En_8_Fig14_HTML.jpg](img/A416923_1_En_8_Fig14_HTML.jpg)

图 8-14.
通过 SAP IDoc 将 SAP 中的客户复制到 Salesforce 客户中

本节的 SAP 集成部分将讨论 SAP IDoc 集成的配置。清单 8-22 展示了 SAP 入站端点注入的注入序列的示例配置。主要亮点是从 SAP IDoc XML 格式到 Salesforce SOAP 消息格式的数据映射，以及相关 Salesforce 连接器操作的调用。

```
{$ctx:QUERY}

$1
$2
$3
$4
$5
$6
$7
$8
$9

{//sfdc:sobjects}

清单 8-22.
将 SAP 中的客户信息传输到 Salesforce
```

由于入站连接器本质上是自定义的入站端点，因此集群机制完全相同。（关于入站端点的集群部署，在第 10 章的部署模式部分有详细讨论。）

## 数据集成



在任意组织中，信息都以某种形式的持久化存储方式保存。在大多数情况下，主要的信息存储机制是数据库。因此，通常需要将数据库中驻留的数据与企业 IT 环境中的其他系统进行集成。为了将数据库与其他系统连接起来，WSO2 提供了将数据库操作暴露为 SOAP Web 服务或 RESTful 服务的能力。

该功能包含在 WSO2 DSS 特性中，你可以在 ESB 内部安装 DSS 特性并开始连接数据库。基本上，从数据服务特性暴露的服务可以从 ESB 的中介序列中进行调用。

数据服务特性提供了比仅仅暴露 SOAP 或 RESTful 服务更广泛的数据集成能力，但在本节中，我们仅关注该特性。为了理解如何构建数据服务的基本概念，请考虑以下配置。列表 8-23 展示了一个名为 `OrderService` 的数据服务配置。一旦你将以下配置作为数据服务部署，它将在你的 WSO2 ESB + DSS 实例（DSS 功能已安装到你的 ESB 中）中部署一个 SOAP Web 服务。

如果你查看数据服务配置，可以在起始元素处找到服务名称，以及一个`config`部分，你可以在其中配置要连接的数据源/数据库的所有详细信息。在`config`部分之后，你可以看到一个查询部分，其中包含你要对数据库表执行的查询。在此示例中，我们执行一个`insert`操作，所需的参数作为查询的一部分指定。然后是`operation`部分，你可以在其中配置实际的服务操作，该操作由服务暴露。通过`AddOrder`操作，引用了相应的查询并指定了参数，这些参数将成为传入 SOAP 消息的元素。基本上，一旦服务部署，你可以通过调用`AddOrder`操作来调用它，并使用与您指定的操作参数相关的 SOAP 消息格式。

```
com.mysql.jdbc.Driver
jdbc:mysql://localhost:3306/SHOP_DB
root
root

insert into ORDER_T values (:orderID, :customerID, :date,:price);

Listing 8-23.
Data Service Configuration of OrderService
```

你可以从[`https://docs.wso2.com/display/DSS350/WSO2+Data+Services+Server+Documentation`](https://docs.wso2.com/display/DSS350/WSO2+Data+Services+Server+Documentation)了解更多关于 WSO2 数据服务特性/服务器的信息。

你可以将数据服务特性用于大多数真实的集成用例。例如，考虑列表 8-23 中指定的用例，你需要集成 Salesforce 的流 API。所有推送的“发票对账单更新”都必须存储在 Oracle 数据库中。

![A416923_1_En_8_Fig15_HTML.jpg](img/A416923_1_En_8_Fig15_HTML.jpg)

图 8-15。使用 Salesforce 流连接器接收 Salesforce 发票对账单更新，并使用数据服务特性将其存储在数据库中。

因此，你可以使用 Salesforce 流连接器，它是一个入站端点。通过该入站连接器，你可以将消息注入到一个序列中。由于你需要通过数据服务特性调用数据库，因此需要在 ESB 内部安装数据服务特性。然后，你应该创建一个带有所需操作的数据服务，以便将数据插入数据库。创建并部署数据服务后，你可以从 Salesforce 流连接器的注入序列中调用该数据服务。你将需要在 Salesforce 消息格式和数据服务所需的消息格式之间进行数据映射。从注入序列到数据服务的服务调用应通过本地传输进行。

## 总结

在本章中，你了解了 WSO2 ESB 的广泛集成能力。它们是：

-   使用 IDoc 和 BAPI 的 SAP 集成
-   使用 HL7 v.2.x 的 HL7 集成
-   WebSockets 集成
-   什么是 ESB 连接器以及如何在中介流中使用连接器操作
-   与连接器和本地系统相关的真实用例，例如 SAP 到 Salesforce 的集成
-   当你从其他服务调用 ESB 本地托管的服务时，使用本地传输进行`in-jvm`服务调用
-   使用 WSO2 的数据服务特性将数据库中的数据暴露为 SOAP 或 RESTful 服务
-   从本地传输调用数据服务

