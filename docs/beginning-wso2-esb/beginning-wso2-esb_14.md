# 11. 管理和扩展 WSO2 ESB

本章将介绍如何管理你的 ESB 部署，以及如何为任何开箱即用不支持的自定义需求对其进行扩展。

#### WSO2 ESB 分析

在前面的章节中，你了解了 ESB 产品的三个主要组成部分——运行时、工具和分析。在本章中，我们将重点关注 ESB 分析组件。与你下载 ESB 产品或工具的方式相同，你可以下载 ESB 分析服务器。ESB 分析提供了与你的 ESB 运行时相关的两个主要功能。

*   **统计信息**：你的集成/中介流程的粗粒度和细粒度统计信息。
*   **消息追踪**：为选定的消息流启用追踪，并追踪消息路径。



ESB 运行时和分析运行时的工作方式为：ESB 通过 Thrift 协议将事件/数据发布到分析服务器。ESB 运行时与 ESB 分析服务器之间的连接配置在`<ESB_HOME>/repository/deployment/server/eventpublishers/MessageFlowConfigurationPublisher.xml`中配置。为了收集 ESB 中介统计信息和消息跟踪数据，您需要按如下方式启用统计信息和跟踪。

ESB 分析数据收集可以通过在`<ESB_HOME>/repository/conf/synapse.properties`文件中设置以下属性来配置。您可以根据需要选择收集有效载荷和属性的选项。

```
mediation.flow.statistics.enable=true
mediation.flow.statistics.tracer.collect.payloads=true
mediation.flow.statistics.tracer.collect.properties=true
```

然而，此配置参数默认不会为所有构件启用统计信息。如果您需要为特定构件（例如代理服务、REST API、序列、端点等）收集统计信息或/和跟踪信息，则必须在每个构件级别启用（如果您愿意，可以使用`mediation.flow.statistics.collect.all=true`为所有构件启用统计信息，这样您就不需要在每个构件级别启用它）。默认情况下，当您下载 ESB 运行时和 ESB 分析服务器时，您只需在 ESB 端启用这些参数，它们将自动连接到您的本地机器。但是，如果分析服务器配置在远程机器上，则需要在前面讨论的事件发布者配置中进行配置。

假设您已为图 11-1 所示的用例在`synapse.properties`文件中安装并启用了统计信息和跟踪。

![A416923_1_En_11_Fig1_HTML.jpg](img/A416923_1_En_11_Fig1_HTML.jpg)

**图 11-1.** 具有大量消息转换的示例服务编排场景

我们选择此用例是因为它具有多个端点和若干消息转换逻辑。现在假设您在`synapse.properties`级别和构件级别启用了统计信息，并启用了统计信息和跟踪。这是通过使用`statistics="enable" trace="enable"`来完成的。

您可以将其配置为收集给定构件的统计信息或/和跟踪消息。统计信息收集是轻量级的，但消息跟踪会消耗资源，因为它会在我们更改有效载荷的每个点上保留消息有效载荷。

```
Listing 11-1.
服务编排场景的 ESB 配置
```

一旦您通过此 REST API 发送请求，就可以登录到 ESB 分析服务器仪表板（`https://localhost:9444/portal/dashboards/esb-analytics/`）并观察统计信息和消息跟踪门户。

概览部分显示您的 ESB 实例的总体统计信息。如 11-2 所示，概览部分显示了总体 TPS、消息计数、成功和失败计数、每个 ESB 构件的使用情况等。

![A416923_1_En_11_Fig3_HTML.jpg](img/A416923_1_En_11_Fig3_HTML.jpg)

**图 11-3.** 构件级别统计信息

![A416923_1_En_11_Fig2_HTML.jpg](img/A416923_1_En_11_Fig2_HTML.jpg)

**图 11-2.** ESB 统计信息 - 概览

然后，您可以进一步深入分析每种构件类型的分析数据。由于我们使用了 REST API，我们可以选择 REST API 并观察针对该 API 收集的统计信息。

![A416923_1_En_11_Fig4_HTML.jpg](img/A416923_1_En_11_Fig4_HTML.jpg)

**图 11-4.** 给定 REST API/HTTP 服务的统计信息

您还可以观察通过该 API 的所有消息及其消息 ID 和状态（成功或失败）。

![A416923_1_En_11_Fig5_HTML.jpg](img/A416923_1_En_11_Fig5_HTML.jpg)

**图 11-5.** ESB 处理的消息列表及其通过 WSO2 ESB 的消息路径

然后，在底部，显示了整体消息流图，以及每个中介器/端点级别的平均处理时间。

![A416923_1_En_11_Fig6_HTML.jpg](img/A416923_1_En_11_Fig6_HTML.jpg)

**图 11-6.** 给定消息在不同消息处理组件中的深入中介统计信息

对于任何特定的消息 ID，您可以通过单击要跟踪的消息来跟踪其路径。

![A416923_1_En_11_Fig7_HTML.jpg](img/A416923_1_En_11_Fig7_HTML.jpg)

**图 11-7.** 跟踪选定消息的消息流

例如，如果您观察某条失败消息，您会发现它在调用第一个服务期间失败，此时触发了故障序列。

![A416923_1_En_11_Fig8_HTML.jpg](img/A416923_1_En_11_Fig8_HTML.jpg)

**图 11-8.** 给定消息的消息跟踪 UI

您还可以查看该失败消息的特定消息路径中与每个中介器关联的有效载荷。

![A416923_1_En_11_Fig9_HTML.jpg](img/A416923_1_En_11_Fig9_HTML.jpg)

**图 11-9.** 使用给定消息 ID 的消息跟踪，观察整个 ESB 消息中介流中的消息有效载荷和消息属性

您可以为所有构件启用统计信息，而跟踪则可以针对选定的构件在有限的时间段内应用（由于资源消耗）。消息跟踪通常有助于识别生产环境中各种请求失败的原因。

对于高负载，您可能需要扩展 ESB 分析服务器。由于 ESB 分析服务器基于 WSO2 数据分析服务器（DAS），您可以参考[`https://docs.wso2.com/display/DAS310/Deployment+and+Clustering`](https://docs.wso2.com/display/DAS310/Deployment+and+Clustering)了解如何设置高可用性 ESB 分析集群的详细信息。

### 监控

当您在生产环境中运行 ESB 实例时，必须监控它是否有任何可能影响实时流量的异常行为。为此，WSO2 ESB 通过 JMX（Java 管理扩展）公开运行时状态。JMX 是管理和监控远程服务器运行时参数的常用方法。您也可以通过 JMX 观察与 ESB 中介流统计信息相关的几乎所有详细信息。您可以使用`JConsole`连接到 ESB 运行时以获取此信息。

![A416923_1_En_11_Fig10_HTML.jpg](img/A416923_1_En_11_Fig10_HTML.jpg)

**图 11-10.** 中介统计信息也通过 JMX 公开

除了 ESB 构件的高级统计信息外，WSO2 ESB 还公开了其传输层的低级延迟信息。

![A416923_1_En_11_Fig11_HTML.jpg](img/A416923_1_En_11_Fig11_HTML.jpg)

**图 11-11.** 低级 HTTP 传输详细信息通过 JMX 公开

您可以在[`http://docs.wso2.com/enterprise-service-bus/JMX+Monitoring`](http://docs.wso2.com/enterprise-service-bus/JMX%2BMonitoring)找到有关这些 MBean 的更多详细信息。

## 扩展 WSO2 ESB

WSO2 ESB 提供了您在大多数集成场景中所需的大多数标准功能。然而，您可能会遇到某些 WSO2 ESB 开箱即用不支持的需求，这并不罕见。这时您将需要使用 WSO2 ESB 中的扩展点。

### 类中介器

您需要实现的最常见扩展之一是类中介器。当您想在 ESB 序列中注入自定义消息处理/中介逻辑时，它非常有用。

类中介器创建自定义指定类的实例，并将其设置为中介器。该类必须实现`org.apache.synapse.api.Mediator`接口或扩展`AbstractMediator`。如果在类中介器配置中指定了任何属性，则会在初始化期间对该类调用相应的 setter 方法。

要创建类中介器，您可以选择中介器项目，它将创建一个类中介器骨架，如 11-2 所示。



`package kasun.panorama;`
`import org.apache.synapse.MessageContext;`
`import org.apache.synapse.mediators.AbstractMediator;`
`public class MyClassMediator extends AbstractMediator {`
`public boolean mediate(MessageContext context) {`
`// TODO Implement your mediation logic here`
`return true;`
`}`
`}`

列表 11-2. 类中介器结构

你可以通过消息上下文对象访问与传入消息相关的所有信息，并且可以在`mediate`方法中实现任意消息处理逻辑。

### 脚本中介器

脚本中介器用于调用各类脚本语言的函数，例如 JavaScript、Groovy 或 Ruby。你可以直接使用这些语言中的任意一种编写消息处理逻辑，并在序列内通过脚本中介器引用该脚本。

```
// test.js（作为注册表资源包含）
function testFunction(mc) {
var symbol = mc.getPayloadXML()..*::Code.toString();
mc.setPayloadXML(

{symbol}

);
}
```

列表 11-3. 脚本中介器示例

同样，任何其他脚本也可以按此方式包含。脚本中介器所关联的消息上下文 API 支持特定的方法，例如`getPayloadXML()`、`getPayloadJSON()`等。有关所有可用 API 方法及示例，请参考 [`http://docs.wso2.com/enterprise-service-bus/Script+Mediator`](https://docs.wso2.com/display/ESB500/Script%2BMediator)。

### 自定义连接器

尽管 WSO2 ESB 提供了数百个 ESB 连接器，但你仍可能需要满足某些特定的自定义需求。针对此类需求，你可以创建自己的连接器来集成任意云 API 或内部遗留系统。要构建自己的 ESB 连接器，可以使用以下 Maven 原型：

```
mvn archetype:generate -DarchetypeGroupId=org.wso2.carbon.extension.archetype -DarchetypeArtifactId=org.wso2.carbon.extension.esb.connector-archetype -DarchetypeVersion=2.0.0 -DgroupId=org.wso2.carbon.connector -DartifactId=org.wso2.carbon.connector.helloworld -Dversion=1.0.0 -DarchetypeRepository=http://maven.wso2.org/nexus/content/repositories/wso2-public/
```

这会在你机器的当前位置创建`org.wso2.carbon.esb.connector.helloworld`目录，其目录结构类似于图 11-12。

![A416923_1_En_11_Fig12_HTML.jpg](img/A416923_1_En_11_Fig12_HTML.jpg)

图 11-12. 连接器开发项目的骨架

你只需创建所需的 ESB 模板以及必要的类中介器来处理特定场景。这将生成一个连接器归档文件，可以部署到 ESB 中。更多详细信息，请参考 [`https://docs.wso2.com/display/ESBCONNECTORS/Writing+a+Connector`](https://docs.wso2.com/display/ESBCONNECTORS/Writing+a+Connector)。

### 其他扩展

你还可以将多种其他类型的扩展与 WSO2 ESB 配合使用。任务、自定义消息构建器和格式化器、自定义入站端点等，都是其他一些常用的扩展。

## 错误处理

你开发的任何中介逻辑都应具备适当的错误处理语义和逻辑。在许多 ESB 制品中，你可以关联一种称为错误序列的故障处理机制。

错误序列与其他任何序列一样，也是一组中介器的集合，并且可以与另一个序列或代理服务相关联。当序列、代理服务等在中介处理或转发消息过程中遇到错误时，触发错误的这条消息会被委托给指定的错误序列。利用可用的中介器，可以记录错误消息、将其转发到专门的错误跟踪服务，并向客户端发送自定义错误消息。在错误序列中进行适当的错误处理，可以防止 ESB 进入异常状态，同时也有助于维持合理的资源利用率。



### WSO2 ESB 中的错误处理

当 WSO2 ESB 中发生错误时，它会尽力通过 `ERROR_CODE`、`ERROR_MESSAGE`、`ERROR_DETAIL` 和 `ERROR_EXCEPTION` 属性向用户提供尽可能多的错误信息。这些值可以通过日志中介器添加到日志中。ESB 定义了一组错误代码。例如，如果你在故障序列中观察到错误代码为 `101504`，则表示“连接超时”。

所有可用的错误代码及每个错误的原因可在 [`http://docs.wso2.com/enterprise-service-bus/Error+Handling`](https://docs.wso2.com/display/ESB500/Error+Handling) 找到。

## 总结

在本章中，你学习了：

- 如何将 ESB 分析服务器与 ESB 运行时配合使用，以获取 ESB 中介流的统计数据并跟踪消息。
- JMX 监控。
- 常用的中介扩展及其实现方法（类中介器、脚本中介器和自定义连接器）。
- WSO2 ESB 中的错误处理技术。

## 索引

### A, B

- 高级消息队列协议（AMQP）
- 应用层安全
  - 基本认证和 OAuth 2.0
  - OAuth 中介器、访问令牌验证
  - 策略执行、授权中介器
  - 代理服务
  - REST API
  - 基于 WS-Security 的服务

### C

- 复合应用项目

### D

- 数据集成
  - OrderService
  - Salesforce 流连接器
  - SOAP/RESTful 服务
- 数据映射器
- 部署方法
  - 集群通信
  - 协调能力
  - 动态成员
  - ESB 集群节点
  - 共享文件系统
  - 已知成员

### E

- 企业集成
- 企业集成模式（EIP）
- 企业消息传递
  - 使用 RabbitMQ 的 AMQP
  - Kafka
  - MQTT
- 企业服务总线（ESB）
  - 后端服务
  - 基于配置的方法
  - 配置项目
  - 连接器
  - 核心功能
  - 描述
  - 基于 JSON 的移动应用
  - 移动设备
  - 现代企业
  - 组织
  - 点对点集成
  - 意大利面条式集成
- 环境相关工件
- 环境无关工件
- 错误处理
- ESB（参见企业服务总线 (ESB)）
- 扩展 WSO2 ESB
  - 类中介器
  - 自定义连接器
  - 脚本中介器

### F, G

- 快速医疗保健互操作性资源 (FHIR)
  - 描述
  - 资源
  - WebSocket 支持
- FHIR（参见快速医疗保健互操作性资源 (FHIR)）
- 基于文件的集成
  - 文件连接器
  - 文件传输
  - 消息转换
  - 协议转换，JMS
  - 读取文件
  - 故障跟踪
  - 文件系统
  - FTP
  - 本地文件系统
  - SFTP
  - 传输文件
  - 写入文件
- 文件连接器
- VFS 传输发送器

### H

- 健康水平七国际组织 (HL7)
  - HL7 版本 2.x
  - HL7 版本 3.x
  - MLLP 协议
  - 接收消息
  - 带应用 ACK
  - 带自动 ACK
  - 示例消息
  - 发送
- HL7（参见健康水平七国际组织 (HL7)）
- HTTP 到 WebSocket 的集成
- HTTP 1.x 接口
- JVM 内调用，本地传输

### I

- 入站连接器
- JVM 内服务调用
- 集成云服务
  - 数据集成
  - ESB 连接器
  - 复杂消息格式
  - 处理消息负载
  - Secure Vault
  - 结构
  - Twitter 连接器
  - 入站连接器
  - Salesforce 和 SAP
- 集成场景
  - 基于 FHIR 的
    - 资源
    - WebSocket 支持
  - HL7（参见健康水平七国际组织 (HL7)）
  - HTTP/API 服务
  - HTTP 到 WebSocket 的集成
  - 识别与实现
  - 实现、部署和运行
  - JSON 和 XML
  - JSON 消息格式
  - 移动客户端
  - 发送至后端服务的请求
  - 返回给客户端的响应
  - SAP
    - 基于 BAPI 的集成
    - 基于 IDOC 的集成
  - 向后端服务发送请求
  - 基于 SOAP 的 StockQuote 金融服务
  - 基于 SOAP 的 Web 服务
  - WebSocket 到 HTTP 的集成
  - WebSocket 到 WebSocket 的集成

### J

- Java 消息服务 (JMS)
  - 抽象层
  - ESB 消费消息
  - 入站端点
  - 消息模型
  - 点对点消息模型
  - 发布-订阅消息模型
  - 基于 SOAP 的 Web 服务
  - 生产者
  - 事务
  - 双向

### K, L

- Kafka

### M, N

- 中介调试器
  - 断点
  - 调试配置
  - ESB 运行时
  - 主机名，ESB 服务器
  - 消息属性
  - 线路日志
- 消息丰富
- 消息入口点
  - API/HTTP 服务，Pizzashop
  - 描述
  - HTTP 入站端点
  - 集成标准
  - JMS 入站端点
  - 轮询入站端点
  - 代理服务
  - 配置，银行集成场景
  - HTTP 传输接收器
  - 集成场景
  - 消息协议转换



### 协议

### 结构与消息流

#### WS-Security 与 WS-Addressing

#### 消息出口点

##### 查看出站端点

#### 消息过滤

###### 消息流

### 预定义属性

#### 设置/检索变量

### 消息格式转换

### 消息导向中间件（MoM）

#### 另请参阅企业消息传递

### JMS

#### 参阅 Java 消息服务（JMS）

#### 软件应用

### 供应商

#### 消息直通

##### 描述

#### `getQuote`功能

##### 实现，同步消息传递场景

#### 单向消息传递

#### `placeOrder`请求

#### 同步请求-响应操作

##### Web 服务

### 消息处理

#### 入口、单元和出口点

##### 序列与中介

#### 规范格式，内容感知中介

#### 内容不知情中介

#### EIP

#### 入站序列与出站序列

###### 消息流

#### 消息验证逻辑

#### 代理服务与 API

#### SOAP/JSON，内容感知中介

#### 结构

#### 技术

### 消息队列遥测传输（MQTT）

### 消息交换

### 消息转换

#### `checkStockQuote`请求消息格式

#### `data mapper`中介

#### `getQuote`请求消息格式

#### `header`中介

#### 消息处理逻辑

#### `PayloadFactory`中介

#### 与 `For-Each`中介

#### 一对一消息转换场景

#### 语法

#### 技术

#### `XSLT`中介

### 消息验证

### MoM

#### 参阅消息导向中间件（MoM）

### 监控

### MQTT

#### 参阅消息队列遥测传输（MQTT）

### 多模块项目

### O

##### 出站端点

##### 地址端点

##### 后端服务

##### 默认配置

##### 定义

##### 禁用端点挂起

##### 端点状态

###### ACTIVE 状态

####### 行为

###### 配置

###### SUSPENDED 状态

###### TIMEOUT 状态

####### 转换

##### HTTP 端点

##### HTTP 传输

##### 负载均衡与故障转移

##### 序列与中介

### P, Q

#### 消息直通

#### 参阅消息直通

#### 协议转换

### R

#### 注册表资源项目

#### 表述性状态转移（REST）

##### 账户管理

##### 架构

##### 描述

##### REST

##### 参阅表述性状态转移（REST）

#### RESTful Web 服务

###### API/HTTP 服务

###### 账户创建中介逻辑

###### `AccountManagementService`

###### 账户更新、检索和删除中介逻辑

###### 属性

###### 银行场景

###### 实现

###### 资源

##### 后端服务

##### HTTP 端点

##### 原生 JSON 支持

### S

#### Salesforce 集成

##### 复杂消息格式

##### 处理消息负载

##### 维护

##### REST/SOAP Web 服务

##### 与 SAP

##### 流式 API

#### Salesforce 流式连接器

#### SAP 集成

##### 基于 BAPI

###### 暴露

###### 调用

##### 基于 IDOC

###### 接收

###### 发送

##### SAP Java 连接器（SAP JCo）

#### 定时任务

#### 安全套接字层（SSL）

##### 证书与密钥

##### 描述

##### 加密

##### HTTP 传输层安全

##### 单向 SSL

###### HTTPS 入站端点

###### HTTPS 传输接收器

###### HTTPS 传输发送器

###### 服务器认证

##### 配置文件

##### 双向 SSL

###### HTTPS 入站端点

###### HTTPS 传输接收器

###### 双向/客户端认证

##### 服务编排

##### 克隆与聚合模式

##### 服务链

##### 拆分与聚合模式

#### 面向服务的架构（SOA）

#### 简单对象访问协议（SOAP）

##### `AccountManagementSOAPService`

###### 后端 Web 服务

##### 定义

##### 功能

##### 版本

##### Web 服务

##### 基于遗留 POX 的 Web 应用

##### SOAP 1.1 与 SOAP 1.2

##### WS-Addressing

#### SOAP

##### 参阅简单对象访问协议（SOAP）

#### 软件应用

#### 软件开发流程

#### SSL

##### 参阅安全套接字层（SSL）

#### 存储转发消息传递

##### 优势

##### 描述

##### JMS 消息存储与处理器

###### 配置

###### 转发处理器

###### 实现

##### 集成场景

###### 中介流

###### 价格更新客户端与 `PriceManagement`服务

###### 采样处理器

#### `Switch`中介

### T, U, V

#### 传输层安全（TLS）

##### 参阅安全套接字层（SSL）

### W, X, Y, Z

#### Web 服务寻址（WS-Addressing）

#### WebSocket 支持

##### 长轮询

##### 部分，协议

##### 轮询

##### 流式传输

#### WebSocket 到 HTTP 集成

#### WebSocket 到 WebSocket 集成

##### 数据映射

##### 电子商务门户

##### 帧广播

##### 入站端点与传输发送器

##### 出站端点

#### WSO2 ESB

##### 后端服务

##### 构建块

##### 配置语言

##### 描述

##### 功能组件

##### 集成场景

##### 互操作性与 EIP 支持

##### 基于 JSON 的移动客户端

##### 消息入口点

##### 消息处理单元

##### 中间件平台，优势

##### 出站端点

###### API/HTTP 服务

###### 后端 Web 服务

###### 消息流

##### 性能与稳定性

##### 基于 SOAP 的 Web 服务

#### WSO2 ESB 分析

##### API，消息 ID

##### 数据收集

##### 失败消息

##### 消息流图

##### 概览部分

##### REST API

##### 运行时

##### 服务编排

##### 特定消息 ID

##### 统计与消息追踪

##### `synapse.properties`文件

#### WSO2 ESB 开发工具

##### 组件

##### 连接器

##### 仪表板

##### 数据映射

##### 开发流程

##### 产品下载

##### 解决方案项目结构
