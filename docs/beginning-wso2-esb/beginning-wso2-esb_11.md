# 9. WSO2 ESB 中的安全

在真实的集成场景中，你可能需要将现有的非安全服务作为安全服务暴露给消费者，或者你可能需要调用以某种形式保护的服务。当 ESB 用作消费者和服务之间的消息总线时，它必须支持广泛的安全模式和标准。

在本章中，我们将主要讨论 WSO2 ESB 在消息和传输层安全方面支持的安全模式。这是你在现实中可能遇到的企业安全用例的子集。ESB 的主要职责是解决消息和传输级别的安全需求，而其他安全需求，如身份联合、身份转换、用户预置、单点登录等，则是身份和访问管理产品的一部分。WSO2 提供 WSO2 Identity Server 来满足这些需求，并且它也可以与 WSO2 ESB 无缝连接。

## 传输层安全

当客户端和服务器应用程序之间进行通信时，大多数组织希望以安全的方式进行。除了实现消息级安全协议之外，还可以保护整个通信通道。

安全套接字层（SSL）用于保护网络上的通信，以便只有发送方和接收方才能访问它们之间传输的数据（以消除中间人攻击和窃听）。传输层安全（TLS）及其前身安全套接字层（SSL）都是旨在为计算机网络提供通信安全的加密协议。

证书和密钥用于在发送方和接收方之间启用 SSL 通信。证书携带用于标识与该证书关联的客户端或服务器的信息和数字签名。有不同类型的密钥，如私钥、公钥和会话密钥，你应该使用它们来启用两个实体之间的安全通信。

加密使用私钥/公钥对，这确保数据可以被一个密钥加密，但只能由另一个密钥对解密（公钥基础设施——PKI——方案）。信任是通过使用证书来实现的。证书信任可以被认为是一个从证书颁发机构（或 CA）开始的链。CA 是颁发 SSL 证书的公司或实体。当 SSL/TLS 用于客户端和服务器应用程序之间的安全数据交换时，主要使用两种机制——单向 SSL 和双向 SSL。让我们快速了解一下每种机制，然后深入探讨 WSO2 ESB 支持 SSL/TLS 通信的能力。

### 单向 SSL（服务器身份验证）

单向 SSL 协议的高级交互如图 9-1 所示。它从客户端请求访问受保护资源开始。然后服务器将其证书以及服务器的公钥呈现给客户端。客户端验证服务器的证书。如果验证成功，客户端生成一个会话密钥，用服务器的公钥加密该密钥，并将其发送回去。由于只有服务器可以解密它，因此该会话密钥可用于加密所有消息交换。



![A416923_1_En_9_Fig1_HTML.jpg](img/A416923_1_En_9_Fig1_HTML.jpg)

图 9-1. 单向 SSL

`双向 SSL`协议是单向 SSL 的轻微扩展。

### 双向 SSL（相互/客户端认证）

在双向 SSL 中，客户端请求访问受保护的资源。随后，服务器向客户端出示其证书。一旦客户端验证了服务器的证书，它就会将自己的证书发送给服务器。服务器验证客户端的凭证。完成此步骤后，客户端和服务器之间交换会话密钥，然后使用该会话密钥作为数据加密密钥开始数据交换。双向 SSL 协议的高层交互如图 9-2 所示。

![A416923_1_En_9_Fig2_HTML.jpg](img/A416923_1_En_9_Fig2_HTML.jpg)

图 9-2. 双向 SSL/相互认证

既然您现在已经对这些 SSL/TLS 协议的工作原理有了基本了解，我们接着来探讨`WSO2 ESB`提供的 SSL/TLS 支持。

## 在 WSO2 ESB 中使用 TLS/SSL

在`WSO2 ESB`的上下文中，大多数与 TLS/SSL 相关的用例都存在于`HTTP`传输空间中。因此，我们将仅关注`HTTP`特定的传输层安全特性。

`WSO2 ESB`可用于通过启用 TLS/SSL 的代理服务、`REST API`或入站端点将非安全服务暴露为安全服务。传输层安全在传输接收器/侦听器端进行配置。此外，`HTTP`入站端点允许您在入站端点配置级别进行配置，从而可以为每个入站端点使用不同的传输配置。

类似地，`WSO2 ESB`可以调用受 TLS/SSL 保护的后端服务。在这种情况下，必须在`ESB`的传输发送端完成配置。

让我们深入了解与入站和出站消息场景相关的 TLS/SSL 用例。图 9-3 说明了与`WSO2 ESB` `HTTP`传输层安全相关的四种主要场景。

![A416923_1_En_9_Fig3_HTML.jpg](img/A416923_1_En_9_Fig3_HTML.jpg)

图 9-3. 双向 SSL/相互认证

### 用例 1：客户端到 ESB：单向 SSL

在此用例中，客户端与`ESB`之间的`HTTPs`通道由单向 SSL 保护。如图 9-3 中的用例 1 所示，假设`ESB`使用`esb-keystore.jks`作为其密钥库，而`inbound-truststore.jks`是`ESB`用于入站消息通道的信任库。您可以在默认传输配置中按如下方式配置这些密钥库。

您只需将密钥库放置在文件系统中，并在`ESB`传输接收端配置中引用它们。此处，我们将一个密钥库（`esb-keystore.jks`）和一个用于入站消息的信任库（`inbound-truststore.jks`）放置在`repository/resources/security`目录中，并在`axis2.xml`中的`HTTPS`传输接收器配置中对其进行了引用。

```
true
TLSv1,TLSv1.1,TLSv1.2
org.wso2.carbon.mediation.transport.handlers.PassThroughNHttpGetProcessor

repository/resources/security/esb-keystore.jks
JKS
wso2carbon
wso2carbon

repository/resources/security/inbound-truststore.jks
JKS
wso2carbon

require
supports optional|require 或默认为 none -->
```

清单 9-1. 使用 HTTPs 传输的单向 SSL

这就是您在`ESB`端为支持单向 SSL 所需要做的全部工作。在客户端，您需要将`ESB`的证书导入到客户端的信任库中。

您可以使用`keytool`按如下方式从密钥库中导出`ESB` `HTTPs`接收器的证书：

```
>> keytool -export -keystore esb-keystore.jks -alias localhost -file wso2_esb.crt
```

并将其导入到客户端信任库：

```
>> keytool -import -keystore truststore.jks -alias wso2carbon -file wso2_esb.crt
```

现在，您已准备好进行客户端与`ESB`之间的安全单向 SSL 通信。请注意`SSLVerifyClient`参数，该参数在单向 SSL 场景中被禁用。所有这些更改将应用于所有使用默认`HTTP`传输的`HTTPs`入站调用。但是，如果您想配置`HTTP`入站端点，则可以自由地为每个入站端点使用特定的密钥库。示例`HTTPs`入站端点的配置如清单 9-2 和图 9-3 所示。

```
repository/resources/security/wso2carbon.jks
JKS
wso2carbon
wso2carbon

repository/resources/security/client-truststore.jks
JKS
wso2carbon

TLSv1,TLSv1.1,TLSv1.2
SSLV3
```

清单 9-2. 使用 HTTP 入站端点的单向 SSL

### 用例 2：客户端到 ESB：双向 SSL

如图 9-3 中的用例 2 所示，客户端与`ESB`之间的通信必须通过双向 SSL 进行保护。正如您在我们之前解释的双向 SSL 交互中所了解的，此场景的唯一区别在于服务器（`ESB`）必须验证客户端证书。因此，您需要在`HTTP`的传输接收器中启用`SSLVerifyClient`参数。清单 9-3 显示了在`HTTP`的传输接收器中启用该参数的配置。

```
true
主机名或 IP 地址
https://apachehost:port/somepath
org.wso2.carbon.mediation.transport.handlers.PassThroughNHttpGetProcessor
优先级配置文件的位置-->

true
TLSv1,TLSv1.1,TLSv1.2
主机名或 IP 地址
https://apachehost:port/somepath
org.wso2.carbon.mediation.transport.handlers.PassThroughNHttpGetProcessor

repository/resources/security/esb-keystore.jks
JKS
wso2carbon
wso2carbon

repository/resources/security/inbound-truststore.jks
JKS
wso2carbon

require
require
supports optional|require 或默认为 none -->
```

清单 9-3. 使用 HTTP 传输接收器的双向 SSL

对于`HTTP`入站端点，您可以启用相同的参数。

除了在单向 SSL 场景中您已导入/导出的密钥之外，您还需要从`client-keystore.jks`中导出客户端证书，并将其导入到`ESB`的`inbound-truststore.jks`中。这是`ESB`验证客户端身份所需的证书。

### 用例 3：ESB 到服务：单向 SSL

这是`ESB`必须用于调用受单向 SSL 保护的后端服务的场景。我们可以为`ESB`使用相同的密钥库——`esb-keystore.jks`，并使用`outbound-truststore.jks`作为信任库。出站`HTTP`消息通道可以在`ESB`的`HTTP`传输发送端按如下方式配置。

```
true

repository/resources/security/esb-keystore.jks
JKS
wso2carbon
wso2carbon

repository/resources/security/outbound-truststore.jks
JKS
wso2carbon

DefaultAndLocalhost-->
```

清单 9-4. 使用 HTTP 传输发送器的单向 SSL

服务的证书必须导入到`ESB`的信任库（`outbound-truststore.jks`）中。完成这些配置后，您就可以通过`HTTP`传输使用单向 SSL 调用后端服务了。

### 用例 4：ESB 到服务：双向 SSL

这与用例 3 非常相似，唯一的区别是在服务端使用了`ESB`证书。您需要从`esb-keystore.jks`中导出`ESB`证书，并将该证书导入到服务的信任库中。

### SSL 配置文件

当您使用单向或相互 SSL 调用后端服务时，可能需要对不同的后端服务使用不同的密钥库/信任库。例如，假设您有一些合作伙伴服务和一项客户服务都使用了 TLS/SSL，并且您希望为合作伙伴和客户维护不同的密钥库/信任库。这可以通过在`axis2.xml`的`HTTPs`传输发送器中指定 SSL 配置文件来实现，即使用清单 9-5 所示的配置指定一个`customSSLProfiles`参数。

```
true

...

...
```



### 配置示例

`partner1.service.com:80`、`partner2.service.com:80`、`localhost:9444`

`repository/resources/security/esb-keystore.jks`
`JKS`
`密码`
`密码`

`repository/resources/security/partner-truststore.jks`
`JKS`
`密码`

`customer1.service.com:80`、`customer2.service.com:80`

`repository/resources/security/esb-keystore.jks`
`JKS`
`密码`
`密码`

`repository/resources/security/customer-truststore.jks`
`JKS`
`密码`

```
清单 9-5. 传输发送器端的 SSL 配置文件
```

在此场景中，我们为合作伙伴端点和客户端点使用了两个不同的信任库。

## 应用层安全

传输层安全保障客户端、ESB 和服务之间的整个通信通道。然而，在某些情况下，您可能需要在 ESB 暴露或调用的每个接口上实现更细粒度的安全协议。例如，ESB 中托管的某个 REST API 可以使用 `Basic-Authentication` 进行保护，而代理服务则使用 `WS-Security` 进行保护。类似地，ESB 可能需要调用受 OAuth 保护的服务，以及利用 `WS-Security`/`WS-Security Policy` 的 SOAP Web 服务。这些不同的需求在 WSO2 ESB 的应用层安全用例中得到了解决。

### 保护 REST API 安全

我们先开始讨论如何保护您在 WSO2 ESB 中创建的 REST API/HTTP 服务。您可以使用不同类型的 API 安全技术来实现这一点。

“基本”认证方案基于客户端必须为每个 REST API 使用用户名和密码进行自身认证的模型。基本认证以未加密的形式通过网络传输用户名和密码，但您可以将其与 TLS/SSL 结合使用以实现安全通信。服务器只有在能够验证请求 URI 保护空间的用户 ID 和密码时，才会处理该请求。

我们可以通过向 REST API 配置中引入一个处理器（handler），在 WSO2 ESB REST API 中使用 `Basic-Auth`。

```
...

清单 9-6. 使用 Basic-Auth Handler 保护 REST API 安全
```

使用 API 处理器，您可以使用现有处理器，或根据自身需求扩展它以处理不同的用户存储等。同样，如果您想实现 OAuth 2.0 访问令牌验证，也可以将其实现为 API 处理器。

> **注意：** 尽管您可以在 ESB 层使用 API 安全技术，但需要注意的是，在大多数情况下，这些 API 是通过 API 管理解决方案作为托管 API 暴露的。因此，安全、限流、缓存等都在该层应用。大多数 WSO2 用户在 ESB 层实现非安全服务，并通过 WSO2 API Manager 将其作为托管 API 暴露。更多详情请参阅 [`https://docs.wso2.com/display/AM200/Getting+Started`](https://docs.wso2.com/display/AM200/Getting+Started)。

### 保护代理服务安全

您在 ESB 层实现的代理服务可以使用 SOAP 安全技术进行保护。假设您想实现一个使用 `WS-Security` 签名和加密以及 `WS-Policy` 的代理服务。那么，您需要做的第一件事是确定要在代理服务级别应用所需的安全策略。有多种安全策略可供使用，从头编写安全策略是一项繁琐的任务。因此，WSO2 ESB 开发工具（WSO2 开发工具的详细信息在第 10 章讨论）提供了一个向导来配置代理服务的安全场景。

WSO2 ESB 开发者工具提供了 20 个预定义的常用安全场景供选择。要创建安全策略，请创建一个注册表资源工件（`MySecurityPolicy`-Resource 类型应为 `WS-Policy`）。为 `MySecurityPolicy.xml` 文件选择设计视图。您可以在图 9-4 所示的安全向导中看到所有预定义的安全场景列表。在此示例中，我使用了 `UserNameToken` 场景。在此场景下，我们需要选择允许访问此特定代理服务的用户角色，这样只有拥有这些角色的用户才能访问该服务。

![A416923_1_En_9_Fig4_HTML.jpg](img/A416923_1_En_9_Fig4_HTML.jpg)

图 9-4. WSO2 ESB 工具的 Web 服务安全向导

创建策略文件后，您可以创建代理服务并启用该代理服务的安全性。清单 9-7 显示了一个代理服务配置，该配置通过您创建的安全策略启用了安全性。有关如何使用安全向导的更多详情，请参阅 [`https://docs.wso2.com/display/ESB500/Applying+Security+to+a+Proxy+Service`](https://docs.wso2.com/display/ESB500/Applying+Security+to+a+Proxy+Service)。由于此示例使用 Apache Rampart 进行后端安全实现，您可能还需要在使用 Apache Rampart 之前为您的 JDK 下载并安装无限制强度策略文件。详情请参阅 [`http://docs.wso2.com/enterprise-service-bus/Securing+APIs`](http://docs.wso2.com/enterprise-service-bus/Securing+APIs)。

```
清单 9-7. 已保护的代理服务
```

在此配置中，您可以看到在代理服务配置中引用了策略资源，并且在将请求发送到非安全服务之前，我们使用 `header` 中介（mediator）移除了不需要的安全头。

## 调用安全服务

从 ESB 中介层，您可能需要调用那些受应用层安全保护的服务。后端服务/REST API 可能通过基本认证、OAuth 访问令牌或使用 `WS-Security` 标准来保护。

### 调用基本认证和 OAuth 2.0 服务

假设您想调用一个受基本认证保护的服务。您可以通过 HTTP 简单地调用该服务，并生成所需的 “Authorization” 头作为传输范围头。您需要使用 `base64Encode` 函数来编码用户名和密码。

```
...

清单 9-8. 从 ESB 调用受基本认证保护的后端服务
```

类似地，您可以访问一个受 OAuth 2.0 保护的资源，并使用所需的访问令牌（带有前缀 `Authorization: Bearer`）。

### 调用基于 WS-Security 的服务

保护基于 SOAP 的 Web 服务的常用方法之一是使用 `WS-Security`/`WS-Security Policy`。任何利用 SOAP 安全标准的服务都可以通过指定端点级别的安全策略从 WSO2 ESB 调用。清单 9-9 显示了此场景的配置。在端点配置中，我们使用 `enableSec` 参数设置了安全策略资源。出站消息还启用了寻址（Addressing）。

```
...

清单 9-9. 为出站消息启用安全策略以调用受保护的后端服务
```

在响应路径中，在发送回响应之前，我们移除了安全头，因为它们在客户端侧是不需要的。

## OAuth 中介：中介流内的访问令牌验证



