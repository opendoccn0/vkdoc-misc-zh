# 6. 安全性

如果我们按照目前的设计部署站点，它将不是一个非常安全的站点；事实上，现在任何人都可以访问我们的消息队列，向其中添加数据，或者访问微服务中的所有端点。如果你在家庭网络上运行，这或许还能勉强工作（尽管仍然容易受到任何进入你网络的人的攻击）。事实上，我们甚至没有用户系统；这显然不适合在多客户环境中使用。即使作为家庭项目，我们也只能锁定单个用户。

无论如何，如果不讨论如何保护我们的应用程序，那就是我们的失职。有许多工具和方法可以保护现代网站的安全。对于本书，我将只为我们的应用程序重点介绍其中两种：

*   `REST`/`GraphQL` 层

*   `MQTT` 层

第一层是我们暴露在微服务上的端点，供内部应用相互通信或外部实体从此层获取信息使用。我们将利用目前创建的 `REST` 和 `GraphQL` 端点。对于这些端点，我们将添加身份验证检查，因为我们所有的端点（`health` 端点除外）都需要通过 `OAuth 2` 进行身份验证的用户，这在任何站点中都相当标准。对于消息队列，我们将使用 `SSL` 证书来保护端点之间的通信。这将是一组 `X509` 证书，确保流量不仅被加密，而且受到端点保护。如果其中有些术语令你困惑，请不要担心；稍后我们将详细解释所有内容的含义以及如何将它们整合在一起。

## 我们未涵盖的内容

要构建一个真正安全的站点，你还需要为站点添加许多其他项目。在大多数大公司，安全本身就是一个独立的部门，他们甚至会对应用程序进行正式的架构审查以确保其安全性。如果你仔细考虑我们将要存储的数据（个人视频数据），安全性就非常重要，因为你肯定不希望自己或客户的视频暴露在互联网上。我们无法涵盖应用程序中使用的所有技术。然而，无论大公司还是小公司，使用的最重要软件之一就是监控软件。监控软件可以帮助你识别拒绝服务攻击和其他试图渗透网络的行为。此外，在攻击发生后进行故障排查时，它们也很有用，可以确定攻击者试图利用哪些漏洞，以及哪些漏洞他们未能利用。市面上有许多付费和开源的解决方案，你可以自行探索。

我们最大的一个不足是微服务之间的通信将不通过 `TLS`；它将通过普通的 `HTTP` 进行。这远非理想情况，但我不想在书中设置端点之间的 `TLS` 通信。在更大的环境中，我通常会推荐像 `Istio` 这样的服务网格，它可以帮助以安全的方式控制流向服务以及服务之间的流量。使用像 `Istio` 这样的工具，双向 `TLS` 会变得自动化，这只是确保端点流量安全的另一种方式。

## 目标

唉，这两者我们都不会涉及，但我们将涵盖以下内容：

1.  设置并配置一个 `Auth0` 账户以用于安全性

2.  建立用户与我们的服务之间的登录通信

3.  在微服务之间创建经过身份验证的连接

4.  学习如何为 `MQTT` 使用证书

5.  创建自签名证书

6.  使用自签名证书启动 `eMQTT`

7.  在客户端和 `MQTT` 之间使用自签名证书



## 认证端点

在本节中，我们将探讨如何在微服务中通过认证来保护端点。这将防止用户或黑客在未经认证的情况下使用应用程序进行读/写操作。此外，在创建媒体数据和查询数据时，这将使我们能够知晓用户身份。对于我们的应用程序，我们将使用久经考验的技术来实现这一点；我们将使用开放授权 2.0 (`OAuth 2`) 授权协议，并由 `Auth0` 提供登录门户工具。首先，让我们简单谈谈我们是如何发展到使用 `OAuth 2` 和 `Auth0` 的。

在万维网成为主流的最初 10 到 15 年里，大多数应用程序都是基于 Web 的，而且这些 Web 应用程序往往与其后端服务器有着内在的紧密联系，后端服务器本身为应用程序生成 HTML 内容。一切都是高度耦合的。我们使用自己的数据库；在自己的服务器上，我们从头开始创建一切。这与早期计算机时代没有太大不同，当时每个制造商都有自己的计算机和专用语言。网站上的所有内容通常都是专为该网站独特编码的。即使我们使用了框架，数据的存储仍然集中于应用程序本身。然而，这种“大一统”的模式开始发生变化，尤其是在认证方面。

随着互联网使用的发展，我们开始拥有更复杂的网站甚至移动网站。随着 Web 的演进，我们不再创建一个包含 Web 代码和后端代码的单一应用，而是开始将这些单元分离成各自更独立的部分。再加上移动端的加入，这又成为了另一个独立的应用程序。这些应用程序中的每一个仍然与同一个后端通信，但你不再是从后端生成 HTML。甚至在后端内部，它们也必须与其他需要了解用户信息的服务器通信。所有这些因素促使我们创建一个标准的 `OAuth`，以允许跨不同系统进行认证和授权。

在认证的实际代码层面，很难做到足够安全以防被黑客攻击，而且本质上，它是相当通用的。跨业务线的登录过程相对相同。你有一个用户名和密码登录，以及找回忘记密码的功能。我自己已经多次实现了这个功能，它是相对重复性的。但如果自己实现，你必须持续担心安全问题；如果有人黑掉你的网站怎么办？你可能会暴露大量客户电子邮件，到那时你将不得不尴尬地披露他们的信息已被泄露。然而，如果你不自己管理，就能降低存储任何个人可识别数据的风险；他们只有无法关联的 `UUID`；尴尬或风险都更小。这就催生了专门提供 `OAuth` 服务的公司，它们的订阅费用低廉，为此花钱比花时间自己做更有意义。

### `授权` 与 `认证`

这两个概念相辅相成，我们将在本节中使用它们来讨论如何为给定用户保护端点。然而，我认为重要的是不要混淆这两个术语，并用它们来理解各自的含义。让我们定义一下 `认证` (`AuthN`) 和 `授权` (`AuthZ`) 的意思。

**`授权`**

`授权` 是你的系统决定你是否应该有权访问特定资源集以执行任务的过程。这可以决定一个主体（在我们的例子中，通常是用户）能否访问特定端点以及他们能做什么。它甚至用于确定两个微服务是否可以相互通信；这有助于保护你的微服务。`授权` 决定了特定主体被允许拥有哪些权限。最常用作 `授权` 的系统是 `OAuth 2`。

**`认证`**

`认证` 是识别主体的过程，最常见的是用户，定义该主体是谁并将一个唯一标识符与之关联。这个 ID 随后将用于存储在你的数据库中，并在调用应用程序时作为引用。这可以是你的轻量级目录访问协议 (`LDAP`) 系统、你的 `Azure AD`，甚至是一些自研系统。最常见的是，围绕它并与 `OAuth 2` 互操作的封装系统；最好的实现是 `OpenID Connect`。

### `OAuth 2`

`OAuth` 框架自 2006 年左右就已存在，`OAuth 2` 规范紧随其后，自那时起一直使用，没有重大变化。`OAuth` 已成为 `授权` 的行业标准，并作为 `OAuth 2` 授权框架的一部分进行开发。^(⁷)

`OAuth 2` 允许应用程序通过使用中介服务来授权请求并授予用户访问权限，从而授予对服务和资源的访问权。这使你能够在不提供未加密客户端凭据的情况下启用资源访问。用户可以使用 `JSON Web Token` (`JWT`) 或不透明令牌来从授权服务器获取访问权限，然后该令牌可用于访问各种资源。只要令牌未过期，这些令牌就可以传递给其他各种服务，并带有一个过期日期。发出请求的客户端甚至不需要在每次调用时知道令牌属于哪个资源。

#### `OpenID Connect`

`Open Id` 是一个认证层，可以轻松地建立在 `OAuth 2` 之上。^(⁸) `Open ID` 允许你进行认证，并返回在 `OAuth 2` 世界中易于使用的 `JWT`。这些 `JWT` 包含声明，告诉你有关用户的额外信息。要包含的标准属性有姓名、性别、出生日期等。`JWT` 也可以被签名。如果它们被签名了，并且你有密钥来确认签名，你通常可以信任该数据；如果没有，你可以使用 `JWT` 查询一个端点来获取此信息。

### 应用 `AuthZ` 和 `AuthN`

`认证` 对于大多数应用程序来说是相当标准的，即使不是你自己设置的，你可能也从未构建过没有它的应用程序。对于这个应用程序，不同之处可能在于你的授权方式。在你使用的大多数应用程序中，我们有一个标准的 Web 门户，甚至是通过移动应用程序转发的门户。这些允许通过标准的用户名和密码对用户进行 `认证`。这在你的 `iPhone` 或桌面上效果很好，因为你随时都有全尺寸键盘。然而，在大多数 `IoT` 设备上，即使有触摸屏，我们也不总是希望用户一直输入用户名和密码进行 `认证`。这可能耗时且容易出错，导致糟糕的用户体验。

当然还有另一种方式，你可能以前用过，即使当时没有意识到它，那就是设备认证流程。通过设备流程，你不是直接使用设备登录，而是使用一个网站。具体过程是：设备会提示我们登录；然后它会提供一个 `URL` 和设备代码。接着我们将访问该网站，并在提示时使用设备代码登录。与此同时，我们的应用程序会向授权服务器发送请求（ping），查看用户是否已被认证。一旦用户被认证，系统将收到一个用户已授权的响应，其中包括一个访问令牌和可选的用户令牌。此时，设备将认为自己已认证，并继续执行其需要执行的任何操作以获取其余数据。

在图 6-1 中，我们有一个授权流程图，展示了我们如何使用认证服务来请求数据。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig1_HTML.jpg](img/481443_1_En_6_Fig1_HTML.jpg)

图 6-1

使用设备的授权流程



#### Auth0

当结合使用带有 OpenID Connect 的 OAuth 2 时，有多种方式可以将它们组合起来。一种常见的方法是创建你自己的授权系统，但依赖 OpenID Connect 来执行认证流程。这很常见，当你访问一个网站，被要求登录，并看到重定向到 Google、Facebook 等选项时就是如此。人们采用这种方法的主要原因之一是出于安全性和可靠性的考虑。用户可能不信任将他们的用户名和密码添加到你的网站，但他们信任另一个提供商。此外，这让你无需为每个使用的网站记住用户名和密码。同时，这也免除了你持有他们用户数据的责任。如果你的网站被入侵，拥有更少的个人可识别数据比更多要好。然而，许多人仍然希望控制他们的授权需求，即 OAuth 2 部分；部分原因是有许多框架可以轻松地与之互操作。

对于我们的应用程序，我们将使用一个能为我们处理这两个方面的提供商：Auth0。并且为了我们的测试需求，Auth0 是免费供我们使用的；即使在较小的有限范围内，它仍然是免费的。Auth0 允许我们选择使用 Google 身份验证模型或其自己的个人数据库。如果你想了解有关 OpenID Connect 系统的更多信息，可以访问：`https://auth0.com/docs/protocols/oidc`。

对于我们的系统，我们将使用 Auth0 的内置数据库功能（这省去了我们设置与 Google 流程所需的一些额外步骤）。关于此的一个好处是，如果我们需要，甚至可以将我们系统中现有的数据库导入到 Auth0 中。我们接下来的示例将使用 Auth0 的身份验证/授权端点来运行我们的用户管理和安全检查点。然而，我们编写的大部分代码可以在任何系统中工作；你可能只需要调整参数，因为参数在不同的提供商之间可能不同，但一般的流程是相同的。

##### 设置 Auth0

让我们从逐步设置 Auth0 开始；这是一个相当直接的过程，但保持步骤一致总是有益的。访问 `https://auth0.com/` 并点击注册。在图 6-2 中，你需要选择你的注册方式；我使用了我的 Github 登录，但这取决于你。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig2_HTML.jpg](img/481443_1_En_6_Fig2_HTML.jpg)

图 6-2 开始

登录后，你可能需要选择计划，尽管对于大多数人来说，免费计划应该已经自动选中；在图 6-3 中，我正在选择免费计划。它限制在 7000 名活跃用户，但对于一个演示应用程序甚至一个初创应用程序来说，应该绰绰有余。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig3_HTML.jpg](img/481443_1_En_6_Fig3_HTML.jpg)

图 6-3 点击“立即开始”的 $0/月计划

现在我们将开始配置应用程序。在图 6-4 中，你将开始两个步骤中的第一步；第一步，确定你的 Auth0 应用的子域名和你的大多数客户所在的区域（你显然不能使用我的）。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig4_HTML.jpg](img/481443_1_En_6_Fig4_HTML.jpg)

图 6-4 选择我们的域名和区域

接下来在图 6-5 中，选择账户类型；这部分不重要，我几乎没怎么填写。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig5_HTML.jpg](img/481443_1_En_6_Fig5_HTML.jpg)

图 6-5 填写更多相关信息

完成后，我们将看到如图 6-6 所示的仪表板。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig6_HTML.jpg](img/481443_1_En_6_Fig6_HTML.jpg)

图 6-6 我们的 Auth0 托管应用程序的交互式仪表板

此时，我们有了仪表板和一个登录设置，但没有任何东西可以实际与应用程序交互。我们需要添加两样东西：一个是用户，另一个是创建一个要使用的应用程序。这将为我们提供一个客户端 ID，我们的框架可以与之交互。应用程序独立于我们的用户数据库，我们可以让它们与许多或少数几个应用程序交互。每个应用程序允许不同类型的认证流程，从 Web 流程、设备流程到服务间通信。让我们完成创建一个将适用于设备流程的应用程序的过程。

**创建授权**

在左侧导航栏中，你会看到`Applications`；点击该链接并选择创建，你将得到一组选项，如图 6-7 所示。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig7_HTML.jpg](img/481443_1_En_6_Fig7_HTML.jpg)

图 6-7 我们可以创建的应用程序类型列表

有四种不同的选项，我们可以使用其中的两种用于我们的应用程序：

*   本地应用程序——描述这些应用程序的最佳方式是任何需要登录且非来自网站的应用程序。这将是你的移动应用、Apple TV 应用以及任何设备应用程序，在我们的案例中就是物联网设备应用。

*   单页 Web 应用程序（SPA）——这些是你使用 React、Angular 和任何现代 Web 应用程序构建的应用。如果你想创建一个支持应用程序，你也可能会使用这种类型，但其编码超出了本书的范围。

*   常规 Web 应用程序——这些是更传统、老式的应用程序——你的 Java 和 ASP.NET 应用程序。许多更传统的公司会使用这种方法，但公平地说，如今 SPA 是创建 Web 应用程序更常见的方式。



机器对机器通信适用于微服务世界中没有关联用户的应用程序。这包括任何需要访问端点的批处理应用程序，或任何允许未经身份验证用户进行的服务到服务调用。

首先，让我们创建原生应用程序；这将允许我们针对用户进行身份验证和测试。填写任意名称，然后点击“提交”。提交后，您将进入“快速启动”页面；选择第二个标签页“设置”，其外观应类似于图 6-8。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig8_HTML.jpg](img/481443_1_En_6_Fig8_HTML.jpg)

**图 6-8：原生应用程序已创建**

这表明我们的原生应用程序已创建；在此处您将看到 `client ID` 并能够使用 `secret`。我们稍后在验证登录时将使用此 `client ID`。因此请记下它并复制到文本编辑器中，因为我们很快就会用到它。还有一个有趣的区域值得关注；滚动到页面底部，选择“高级设置”，然后选择“授权类型”。我在图 6-9 中展示了这些授权类型。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig9_HTML.jpg](img/481443_1_En_6_Fig9_HTML.jpg)

**图 6-9：我们原生身份验证的授权类型**

每种应用程序类型（存在部分重叠）的授权类型会有所不同，但它们也是使应用程序彼此独特并服务于不同目的的原因。如您所见，对于此应用程序，`Device Code` 授权将允许我们使用设备授权流作为身份验证机制。请确保它已被选中；否则，您的首次查询将返回错误，提示 `device code not allowed for the client`。

请记下此屏幕；我们将在进行首次查询时稍后回到这里。现在，让我们继续创建用户。

## 创建用户

我们可以使用 Google 或 Facebook 身份验证，但在本书中，我们将使用 Auth0 现有的身份验证模型。让我们设置一个示例用户。返回主仪表板页面，点击“用户与角色”；您将看到如图 6-10 所示的页面。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig10_HTML.jpg](img/481443_1_En_6_Fig10_HTML.jpg)

**图 6-10：要添加的用户**

在图 6-11 中，继续使用您的电子邮件地址和任意密码创建一个用户。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig11_HTML.jpg](img/481443_1_En_6_Fig11_HTML.jpg)

**图 6-11：创建用户**

创建后，您将拥有一个注册用户，并能够开始针对该用户进行身份验证。图 6-12 显示了用户创建后的最终屏幕。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig12_HTML.jpg](img/481443_1_En_6_Fig12_HTML.jpg)

**图 6-12：用户创建屏幕**

但是，如果您注意到 `EMAIL` 标题下标记为“待处理”；请访问您的电子邮件帐户，您将收到一封验证电子邮件。图 6-13 显示了您应该收到的示例电子邮件，请点击“验证您的帐户”。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig13_HTML.jpg](img/481443_1_En_6_Fig13_HTML.jpg)

**图 6-13：电子邮件验证**

现在，您的用户设置就完成了。目前，我们已在 Auth0 中设置了用户，并创建了一个应用程序来生成 Open ID 身份验证查询，以接收一个我们将用于 OAuth 2 交互的 `JWT`。

### 身份验证

我们尚未关注我们的应用程序，但我们部分必须完成的工作是将用户与记录关联起来。毕竟，我们构建这个系统不仅仅是为了处理我们自己的个人设备。我们希望它能处理大量连接到我们系统的设备和用户。我们将要介绍的是如何使用命令行触发设备流身份验证、进行身份验证，然后使用返回的 `JWT` 对我们的检索服务进行后续的用户身份验证调用。


## 设备流程

我们之前已经介绍过设备流程，现在来实现它。稍后我们将让设备进行这些调用，但现在先通过命令行调用。我们将向 Auth0 的 `device/code` 端点发出请求，其 URL 为 `https://rustfortheiot.auth0.com/oauth/device/code`。该端点需要几个参数：

*   `client_id` – 如果你记得之前提到过我们需要回到客户端 ID 这个话题，那么这里就是你需要它的地方。因为我们可以在 `rustfortheiot` 端点下拥有多个应用程序，这个参数决定了我们选择 *哪一个* 应用程序。
*   `scope` – 一个以空格分隔的声明，指定了应创建何种类型以及具有何种访问权限的令牌。

作用域有助于定义授权以及授权后将返回哪些信息以供使用。你可以包含一个或多个作用域。在表 6-1 中，我们列出了每个作用域为授权定义的内容。

表 6-1
Auth0 的各种作用域

| 作用域 | 描述 |
| --- | --- |
| `openid` | 默认情况下，此系统会返回一个可用于交换用户认证信息的访问令牌。但如果我们想要一个已包含用户信息的 JWT，可以提供 `openid`，这样我们也会收到一个 `id_token`。 |
| `offline_access` | 如果这是一个长期存在的请求（例如设备），我们将需要定期刷新访问令牌的能力；否则，用户将不得不重新认证。此作用域会使响应中包含一个可用于重新授权的 `refresh_token`。 |
| `profile` | 默认情况下，`access_token` 只能用于交换 subject 信息；如果你希望获得更多信息，请提供 `profile` 作用域。 |
| `email` | 如果你只需要 `email`，可以只提供 email 作用域以检索相关的用户信息。 |

在我们的示例请求中，我们将使用所有这些作用域，以便查看完整的响应结果。让我们把这些参数组合起来，形成一个命令行请求。在代码清单 6-1 中，我们使用 curl 向 `device/code` 端点发送带有参数的请求。这将返回一个 URL 和设备代码，我们可以访问该站点并填写请求以开始登录过程。

```
curl --request POST \
--url 'https://rustfortheiot.auth0.com/oauth/device/code' \
--header 'content-type: application/x-www-form-urlencoded' \
--data 'client_id=rsc1qu5My3QZuRPZHp5af5S0MBUcD7Jb' \
--data scope='offline_access openid profile email'
{
"device_code":"EINQsGUod_tIuDO05wW2kZ8q",
"user_code":"KSPT-LWCW",
"verification_uri":"https://rustfortheiot.auth0.com/activate",
"expires_in":900,
"interval":5,
"verification_uri_complete":"https://rustfortheiot.auth0.com/activate?user_code=KSPT-LWCW"
}
```
代码清单 6-1
用于获取设备代码和 URL 的 Curl 请求

返回的 JSON 包含几个属性；让我们看看这些属性是什么：

*   `device_code` – 这是一个唯一代码，我们将用于后续的系统调用，以接收 `access_token` 并检查用户是否已登录。
*   `user_code` – 这是用户将在 `uri` 中输入的代码，用于识别尝试进行身份验证的设备。这是一个短代码，方便用户记住并输入到网页中。
*   `verification_uri` – 这是使用用户代码进行登录的 URI。
*   `expires_in` – 这是用户必须在设备代码过期前完成登录的时间（以秒为单位）；这里是 15 分钟——时间很充裕。
*   `interval` – 这是你应重新检查用户是否已通过身份验证的间隔（以秒为单位）。
*   `verification_uri_complete` – 这是完整的验证 URI；对于可视化的设备授权来说不一定必要，但如果你的授权是由短信或其他方式触发的，它将很有用，可以转发到系统。

前面的 `device_code` 用于获取登录状态；这将是我们设备用来检查用户是否已通过身份验证的依据。我们将调用 `oauth/token` 端点，传入上述的 `device_code` 和 `grant-type` 为 `device_code`，以确定用户是否已通过身份验证。如果你还记得之前的内容，`device_code` 授权类型是专属于我们的原生应用程序的，这就是我们选择它的原因。

我们必须定期检查服务器以查看用户是否已通过身份验证；在代码清单 6-2 中，我们对 `oauth/token` 端点执行请求以进行此检查。注意：我们实际上还没有进行身份验证，因此预计它不会成功。

```
curl --request POST \
--url 'https://rustfortheiot.auth0.com/oauth/token' \
--header 'content-type: application/x-www-form-urlencoded' \
--data grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Adevice_code \
--data device_code=EINQsGUod_tIuDO05wW2kZ8q \
--data 'client_id=rsc1qu5My3QZuRPZHp5af5S0MBUcD7Jb'
{
"error":"authorization_pending",
"error_description":"User has yet to authorize device code."
}
```
代码清单 6-2
检查用户是否已通过身份验证的 Curl 请求

`grant_type` 是字符串 `urn:ietf:params:oauth:grant-type:device_code` 的 URL 编码表示，是 OAuth 2 设备访问令牌请求规范的一部分。它确实这样做了，由于我们尚未通过身份验证，它返回了一个 `authorization_pending` 响应。除了成功的情况，让我们看看在表 6-2 中可能遇到的其他错误情况。

表 6-2
OAuth 令牌的各种响应错误

| 错误代码 | 描述 |
| --- | --- |
| `authorization_pending` | 用户尚未尝试针对给定的用户代码进行授权。 |
| `slow_down` | 你的应用程序请求授权状态的频率过高；请降低请求频率。 |
| `expired_token` | 在用户授权之前令牌已过期。在我们的例子中，这意味着在 15 分钟内没有进行授权。 |
| `access_denied` | 用户被拒绝访问给定资源。 |

我们如何获得成功的响应呢？让我们回到最初提供的 URL 并访问该站点；在图 6-14 中，我们访问站点 `https://rustfortheiot.auth0.com/activate` 并输入用户代码。

![授权设备](img/481443_1_En_6_Fig14_HTML.jpg)

图 6-14
授权设备

在这里输入代码并选择“确认”；然后系统会要求你使用我们之前设置的用户名和密码登录。如果一切有效，你将收到如图 6-15 所示的确认消息。

![确认认证](img/481443_1_En_6_Fig15_HTML.jpg)

图 6-15
确认认证

你会注意到我添加了 Apress 标志；对于登录页面，你也可以在 Auth0 的仪表板中自定义这些屏幕。

现在我们已经获得授权，让我们回到 `oauth/token` 再发一次请求；在代码清单 6-3 中，我们得到了一个标准的 OAuth 2 响应；如果你过去使用过 OAuth 2，这将会很熟悉。

```
{
"access_token": "sHiy83rLMLEqrxydFMOxjLVyaxi-cv_z",
"refresh_token": "hnsureBL2jfb62UINDmgjt4F6vZBp0etExeoDja5qGy1Y",
"id_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1N...xTA8WsM3vxC0Hwy__2g",
"scope": "openid profile offline_access",
"expires_in": 86400,
"token_type": "Bearer"
}
```
代码清单 6-3
使用之前的 curl 命令，这是对已认证系统的新响应


但对于那些尚未了解的读者，我们不妨来看看这些属性各自意味着什么。在表 6-3 中，我们分解了令牌中的每个属性。同时请注意，`id_token`通常会更长；我将其缩短以节省空间。

**表 6-3**
用于认证的令牌

| 令牌 | 描述 |
| --- | --- |
| `access_token` | 访问令牌用作在授权阶段传递的令牌，用于验证调用应用程序的凭证。该令牌可用于告知 API，其持有者已被授权访问该 API。 |
| `refresh_token` | 当访问令牌过期时，可以使用刷新令牌来获取新的访问令牌，而无需重新对用户进行身份验证。 |
| `scope` | 令牌有权访问的范围。 |
| `id_token` | ID 令牌用于在成功认证后缓存和解析用户配置文件信息。随后可以使用这些数据来个性化用户体验。 |

在我们的令牌获取过程中，`access_token`的生命周期为 24 小时（由`expires_in`计算得出）；一旦到期，应用程序应在再次调用后端系统之前使用`refresh_token`去获取另一个`access_token`。令牌的刷新将由我们使用的框架处理，您无需自己编写代码实现。但我们会在应用程序中使用所有这些令牌。

ID 令牌并非获取用户信息所必需；您可以通过向`/userinfo`端点发送访问令牌来获取相同的信息；不过，这为我们节省了一次调用，而且由于这是我们已知的身份验证服务返回的，我们知道这是可信数据。

## 处理令牌

现在我们拿到了令牌，该如何使用呢？我们可以解析它们，并用于访问控制和决定如何处理用户。对于我们的系统，所有调用都将要求每个调用对应一个用户，这意味着我们需要将令牌转换为我们的用户，并将其用于访问控制。让我们来看看我们拥有的每个令牌，我们将如何使用它们，以及相应的代码。

### ID 令牌

首先要介绍的是 ID 令牌；正如我们之前提到的，ID 令牌仅供应用程序的身份验证部分使用，并且仅用于检索更多关于用户的数据。您不应将它们用作访问令牌发送到其他服务。该令牌在代码清单 6-3 中列出，字段为`id_token`。该令牌是一个 Java Web 令牌（JWT），它们易于分解以从中检索数据，而无需调用任何其他服务。事实上，如果您以前没有使用过，有一个网站`jwt.io`可以帮助您检查令牌的内容。请复制上述令牌内容（可能从书中复制整个令牌有点困难）并将其粘贴到`jwt.io`的 Encoded 选项卡下。您应该会得到类似于图 6-16 的输出。

![../images/481443_1_En_6_Chapter/481443_1_En_6_Fig16_HTML.jpg](img/481443_1_En_6_Fig16_HTML.jpg)

**图 6-16**
编码后的 id 令牌的分解

这揭示了相当多的数据，包括用于编码签名的算法、主体、过期时间等等。当然，最大的问题是如何信任这些数据？由于它是一个可分解的 JWT，任何人都可以创建一个：

1.  您是从一个本地化的微服务身份验证调用此服务的，并且这是直接响应。因此，它并非由任何中间人服务提供。
2.  我们可以在我们的服务中使用身份验证提供者提供的公钥来保证此令牌来自我们预期的资源。

如果您回顾图 6-4，请查看“VERIFY SIGNATURE”部分；我们有一个用于 Auth0 的 RS256 公钥，它对于您的账户是唯一的。您可以从[`http://rustfortheiot.auth0.com/.well-known/jwks.json`](http://rustfortheiot.auth0.com/.well-known/jwks.json)下载（将`rustfortheiot`替换为您的域）。我们可以使用此密钥在我们的应用程序中借助 JWKS 来解码 JSON。在我们的代码中，我们不仅能够解密 JWT 以获取主体或任何我们想要的其他字段，最重要的是它保证了 JWT 来自我们预期的来源。

### 程序化解析

能够运行`curl`脚本和从网站解码，对于测试和验证您是否拥有使一切正常工作的所有正确权限来说，都是很好的。但现在让我们深入了解一下代码。我们将从使用`alcoholic_jwt`解析 ID 令牌开始。

我们需要使用 JWKS 来验证令牌；当时没有多少 JWT 解析库支持这一点。幸运的是，我偶然发现了一个不常用于 JWT 但专门设计用于 JWKS 验证的库，那就是`alcoholic_jwt`。在代码清单 6-4 中，列出了我们将使用的已添加的 crate。

```toml
hyper = "0.10.16"
alcoholic_jwt = "1.0.0"
reqwest = "0.10.4"
http = "0.2.1"
```
**代码清单 6-4**
用于解析用户 ID JWT 的 Crates

让我们创建一个函数，它将接收我们的 JWT 切片、JWKS 和身份验证 URL，验证该切片并返回用户（存储在 subject 中）。在代码清单 6-5 中，我们解码 JWT 以从中获取用户 ID。

*   ① 设置根据`rustfortheiot` JWKS 验证颁发者。
*   ② 设置验证 subject 是否存在，因为我们需要它来获取用户 ID。
*   ③ 设置验证令牌未过期。
*   ④ 从令牌中提取`kid`部分。
*   ⑤ 使用我们之前创建的验证规则来验证令牌。
*   ⑥ 从声明中获取 subject。
*   ⑦ 将用户 ID 作为令牌的一部分返回。
*   ⑧ 用于检索和解析 JWKS 的函数。

```rust
use alcoholic_jwt::{JWKS, Validation, validate, token_kid, ValidJWT};
fn parse_id_token(jwt_slice: &str, jwks: &JWKS, auth_url: &str) -> UserResult {
    debug!("JWT Slice :: {:?}", jwt_slice);
    // 提供了几种内置的验证类型：
    let validations = vec![
        Validation::Issuer(format!("https://{}/", auth_url).into()), ①
        Validation::SubjectPresent, ②
        Validation::NotExpired, ③
    ];
    let kid = token_kid(&jwt_slice) ④
        .expect("Failed to decode token headers")
        .expect("No 'kid' claim present in token");
    let jwk = jwks.find(&kid).expect("Specified key not found in set");
    //let result: ValidJWT = validate(jwt_slice, jwk, validations).expect("Token validation has failed!");
    let user_id = validate(jwt_slice, jwk, validations)? ⑤
        .claims.get("sub").unwrap().to_string(); ⑥
    Ok(user_id) ⑦
}
async fn jwks_fetching_function(url: &str) -> JWKS { ⑧
    use std::io::Read;
    use std::collections::HashMap;
    let jwks_json: String = {
        let url_jwks = format!("https://{}/.well-known/jwks.json", url);
        let mut res = reqwest::get(url_jwks.as_str()).await.unwrap();
        res.text().await.unwrap()
    };
    let jwks: JWKS = serde_json::from_str(jwks_json.as_str()).expect("Failed to decode");
    jwks
}
```
**代码清单 6-5**
从 JWT 中解析用户 ID

这段代码不必特定于任何层级，既可以在后端用于向网站提供内容，也可以在我们的设备上用于在屏幕上显示用户。但现在让我们继续讨论访问令牌将扮演的角色。



## 访问令牌

访问令牌是在微服务之间传递的信息，因此当服务 A 正在处理某个用户时，为了告知服务 B 关于该用户的信息，服务 B 可以对令牌进行验证，以确保该用户仍然有效，然后可以将该令牌交换给授权服务，以获取有关用户的更多信息，例如电子邮件地址或其他数据。使用令牌可以使服务 B 成为独立服务且更安全，因为如果任何外部服务试图发送一个随机的访问令牌，它将无法通过验证。让其回调到授权服务器也能确保令牌仍然有效且可用。访问令牌通过请求头发送给服务器，可以是不透明令牌或 JWT，格式为：

```
Authorization: Bearer 
```

对于 Auth0，我们将以不透明令牌的形式发送令牌。一旦你的微服务或 API 网关接收到令牌，它可以检查授权服务器以确认这是一个有效的令牌，然后你就可以继续处理请求。对我们来说，我们还需要从令牌中提取 `subject`（主题），并将其作为用户 ID 存储在请求中，这样我们的控制器就可以对它执行操作。在 Auth0 上，我们的端点是 `/userinfo`，用于从不透明令牌中获取用户 ID。在清单 6-6 中，我们将使用之前获取的 `access_token` 从 `/userinfo` 端点检索数据。

```
curl --request GET \
--url 'https://rustfortheiot.auth0.com/userinfo' \
--header 'Authorization: Bearer 5BPHIDN84ciNsY4PeOWRy080mB_4R69U' \
--header 'Content-Type: application/json'
{
"sub":"auth0|5d45ceebede4920eb1a665f0",
"nickname":"nusairat",
"name":"nusairat@gmail.com",
"picture":"https://s.gravatar.com/avatar/05927361dbd43833337aa1e71fdd96ef?s=480&r=pg&d=https%3A%2F%2Fcdn.auth0.com%2Favatars%2Fnu.png",
"updated_at":"2019-10-15T03:17:11.630Z",
"email":"nusairat@gmail.com",
"email_verified":true
}
```
清单 6-6
从用户信息中检索用户数据

你会注意到我们返回的不止是 `subject`（主题）；我们还获取了昵称、姓名、头像和电子邮件；这是因为之前我们不仅请求了 `openid` 范围，还请求了 `profile` 范围，这为访问令牌带来了更多详细信息。现在让我们在代码中使用这个来检查用户 ID 及其授权级别。

用户信息检索不检查认证状态，而是获取用户。

在清单 6-7 中，我们获取请求，从请求头中解析出令牌，并使用该令牌检索用户信息，其中将包含 `subject`（主题）。

*   从请求头中检索 `Authorization Bearer` 令牌，确保其存在。
*   将令牌转换为字符串；现在它将包含 `Bearer <access_token>`。
*   调用 `/userinfo` 端点以交换令牌获取用户数据。

```
fn parse_access_token(request: &Request,  auth_url: &str) -> UserResult {
// 从传入的请求头中获取完整的 Authorization 头
let auth_header = match request.headers.get::>() { ①
Some(header) => header,
None => panic!("No authorization header found")
};
debug!("Auth Header :: {:?}", auth_header);
let jwt = header::HeaderFormatter(auth_header).to_string(); ②
debug!("JWT :: {:?}", jwt);
let jwt_slice = &jwt[7..];
debug!("JWT Slice :: {:?}", jwt_slice);
let item = block_on(retrieve_user(jwt_slice, auth_url));
Ok(item.unwrap())
}
#[derive(Deserialize, Debug)]
struct Auth0Result {
iss: String,
sub: String,
aud: String
}
async fn retrieve_user(jwt: &str, auth_url: &str) -> Result {
use std::collections::HashMap;
use http::{HeaderMap,HeaderValue};
let url = format!("https://{}/userinfo", auth_url);
// headers
let mut headers = HeaderMap::new();
headers.insert("Authorization", HeaderValue::from_str(jwt).unwrap());
headers.insert("Content-Type", HeaderValue::from_str("application/json").unwrap());
let mut json = reqwest::Client::new() ③
.get(&url)
.headers(headers)
.send()
.await?
.json::()
.await?;
Ok(json.sub)
}
```
清单 6-7
从访问令牌解析用户 ID

## 实现授权检查

让我们将这个实现到我们的 API 代码中。有了那部分代码，我们已经讨论过现在可以检索用户信息了。但我不希望每次为每个单独的 Iron 操作都进行这些调用。此外，我希望确保对于某些调用，访问令牌是**始终**必须提供的，如果没有提供，该调用应该被拒绝。让我们看看我们的需求，以使框架能够为每个服务调用自动进行验证和注入：

1.  使用中间件从访问令牌中检索用户 ID。
2.  如果没有访问令牌，让中间件返回错误。
3.  仅让此中间件被特定的端点调用。

我们现在已经创建了几次中间件，所以大部分代码应该看起来非常熟悉。我们将在清单 6-8 中开始，创建一个结构体 `AuthorizationCheck`，我们将在路由中实例化它以创建授权中间件。这将把授权 URL 作为参数，我们打算在 `args` 中设置它。

```
use futures::executor::block_on;
pub struct AuthorizationCheck {
jwks: JWKS,
// 静态的，一旦设置将永远不会改变
auth_url: String
}
impl AuthorizationCheck {
pub fn new(auth_url: &str) -> AuthorizationCheck {
// 获取 jwks
let jwks = block_on(jwks_fetching_function(auth_url));
AuthorizationCheck {
jwks: jwks,
auth_url: auth_url.to_string()
}
}
}
```
清单 6-8
为我们的授权创建授权检查结构体

现在是更大的函数集。这个集合我们以前见过。我们将创建结构体 `AuthorizedUser` 来保存我们之前创建的 `parse_access_token` 的结果。然后，这些数据将被插入到请求的扩展中（如果你还记得，这使用结构体的类型作为映射中的键来查找数据）。最后，我们将使用 `UserIdRequest` 作为一个 trait（特征），当它在我们的控制器上时，可以通过调用 `request.get_user_id` 来检索用户 ID。这段代码在清单 6-9 中列出。

*   `AuthorizedUser` 结构体，用于存储解析令牌返回的结果。
*   中间件调用将解析令牌；如果返回 `Ok`，我们将从成功中提取令牌。
*   如果不是 `Ok`，我们将向调用者返回一个 `Json` 验证错误。
*   将应用于控制器以检索用户 ID 的 trait（特征）。

```
pub struct AuthorizedUser { ①
user_id: String
}
impl AuthorizedUser {
pub fn new(user_id: String) -> AuthorizedUser {
AuthorizedUser {
user_id: user_id
}
}
}
pub struct Value(AuthorizedUser);
impl typemap::Key for AuthorizedUser { type Value = Value; }
impl BeforeMiddleware for AuthorizationCheck {
fn before(&self, req: &mut Request) -> IronResult {
let access_token = parse_access_token(&req, self.auth_url.as_str()); ②
match  access_token {
Ok(user_id) => {
req.extensions.insert::(Value(AuthorizedUser::new(user_id)));
Ok(())
},
Err(e) => {
let error = Error::from(JwtValidation(e)); ③
Err(IronError::new(error, Status::BadRequest))
}
}
}
}
pub trait UserIdRequest { ④
fn get_user_id(&self) -> String;
}
impl UserIdRequest for Request {
fn get_user_id(&self) -> String {
let user_value = self.extensions.get::().chain_err(|| "No user id, this should never happen").unwrap();
let &Value(ref user) = user_value;
// 克隆它，因为我们想把处理权交还回去
user.user_id.clone()
}
}
```
清单 6-9
为我们的授权创建授权检查结构体

这设置了所有中间件；现在我们只需要将其绑定到我们的路由器模型中。如果你还记得之前，我们将健康检查和非健康检查调用分成了两个不同的链。我们有 `/api` 链和 `/healthz`。为此，我们将在 `/api` 链上运行授权中间件。在清单 6-10 中，你可以看到修改后的 `create_links` 方法及其授权检查。


## MQTT 与设备安全通信

```
fn create_links(chain: &mut Chain, url: &str, auth_server: &str) {
    use crate::authorization::AuthorizationCheck;
    // Create the middleware for the diesel
    let diesel_middleware: DieselPg = DieselMiddleware::new(url).unwrap();
    // Authorization tier
    let auth_middleware = AuthorizationCheck::new(auth_server);
    // link the chain
    chain.link_before(auth_middleware);
    chain.link_before(diesel_middleware);
}
```
*列表 6-10*
已添加授权检查的 `create_links` 函数，位于文件 `src/http.rs` 中

如你所见，`healthz` 端点将不会添加额外的中间件，但我们的媒体和评论端点会添加。

## 刷新令牌

最后，我们来讨论刷新令牌。正如我们之前所述，访问令牌有时间限制，需要由我们的设备应用程序来判断其何时过期。当它们过期时，我们必须获取一个新的访问令牌，同时也会获得一个新的 ID 令牌。这是一个相对简单的过程，我们再次调用 `ouath/token` 端点，但这次我们将 `refresh_token` 作为授予类型传递，以便服务器知道我们传递的是一个刷新令牌。在列表 6-11 中，我们向服务器发起一个 curl 调用以获取新令牌。

```
➔ curl --request POST \
  --url 'https://rustfortheiot.auth0.com/oauth/token' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data grant_type=refresh_token \
  --data 'client_id=rsc1qu5My3QZuRPZHp5af5S0MBUcD7Jb' \
  --data client_secret=C4YMZHE9dAFaEAysRH4rrao9YAjIKBM8-FZ4iCiN8G-MJjrq7O0alAn9qDoq3YF6 \
  --data refresh_token=hnsureBL2jfb62UINDmgjt4F6vZBp0etExeoDja5qGy1Y \
  --data 'redirect_uri=undefined'
{
  "access_token":"2JbKDWr5BBqT-j5i0lYp-nRbA1nrnfjP",
  "id_token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6Ik5qSXhOek0xTmpjd05rRTNOa1E1UlVSRE1rUXpPVFV5TXpBeE1FSTBRakpGTVRnME5rTTVOQSJ9.eyJpc3MiOiJodHRwczovL3J1c3Rmb3J0aGVpb3QuYXV0aDAuY29tLyIsInN1YiI6ImF1dGgwfDVkNDVjZWViZWRlNDkyMGViMWE2NjVmMCIsImF1ZCI6InJzYzFxdTVNeTNRWnVSUFpIcDVhZjVTME1CVWNEN0piIiwiaWF0IjoxNTcxMTkwNTU1LCJleHAiOjE1NzEyMjY1NTV9.km3QnC28qqWnwvhPVO2T2oW8O0EDUFilLUOgerRAas7YHihmFrYgSnovVHBmsWjTMKbHkPmX3RCevyOH-AwqZ1DdOe7ckcFopd-lChubpkegxFBEmhdGahNQS7xZWY8_JV3y4ytiLlwfgi6LvJaWJYk0bcFKg_Sn37X7UoJkZ4hzqOs82bxLKKV01_yLJHspYry9pt_9yokj0Mo77jlGU62oZbdHvUHdYqrxZDQOasLGlrkRMNrmG83A2U-QlAotIYBbO0KoeGBRG3lTg7Vd4RazlMim9WYHzqslEHV85ksUFGu_oXiIztgN4fZEjWzWNzweCxoDJsg4JHJ7AlW_cg",
  "scope":"openid offline_access",
  "expires_in":86400,
  "token_type":"Bearer"
}
```
*列表 6-11*
使用刷新令牌作为基础，获取一组新的令牌

现在我们有了新的令牌集，使用它们并再次设置过期时间。

你可以通过代码或用户界面撤销访问令牌；你可能将其作为应用程序的一部分，用于处理设备被盗或被入侵的情况，你想阻止该设备与服务通信。

你在这里看到的大部分代码和 curl 命令，将在我们进入第 8 章并开始设备编码本身时被整合。但我不想过度地将授权和认证的概念分在两个章节中。我们稍后会重新审视其中的一些调用，但现在，我们已经有了自己的授权和认证。

## 保护 MQTT

我们第一次为应用程序使用 MQTT 时，使用 TCP 进行通信。到消息队列的 TCP 连接不仅从认证角度来看不安全，更重要的是它是未加密的。这意味着如果有人嗅探我们设备发送的数据包，他们不仅能看到我们发送的数据包，还能看到我们发送到哪里。而且之前我们使用的是 Protobuf，这意味着查看数据甚至更容易。这意味着任何人不仅可以冒充任何人发送数据，还可以接收我们部署的所有主题，泄露客户数据。这将是一个重大的数据泄露。

有多种方法可以解决设备或后端服务通信的安全和加密问题。主要有两种方式来解决这些问题：

1.  **SSL（安全套接字层）** – 像大多数后端应用程序一样，我们使用 SSL 在客户端和服务器之间创建安全通信。为此，我们将必须为消息队列服务器使用的 SSL 证书创建服务器证书。此外，我们还需要为每个连接到消息队列服务器的客户端创建证书。
2.  **认证** – 另一种保护站点安全的方法是进行认证。这使得特定用户只能访问消息队列。实际上，你可以通过只允许用户访问特定主题来进一步锁定。

有几种方法可以实现，但本质上，两种方法是让消息队列应用程序处理，或者让边车处理两者。让消息队列处理意味着使用 MQ 内置的 SSL 和认证工具来运行 SSL 和认证。市面上大多数 MQ，以及我们正在使用的那个，都内置了 SSL 处理程序以及认证。另一种方法在下一章讨论部署时更有意义，那就是使用边车注入器。边车注入器将与我们的应用程序一起运行，并拦截所有对服务的请求。你可以用它来强制你的调用都使用 SSL 并通过认证。这在认证领域尤其有用，如果你对 SSL 实现不完全满意时也很有用。此外，你可以只替换其中一部分或另一部分进行定制。

如果你对 SSL 和认证有很好的专业知识，那么边车可能适合你；然而，对于我们的实现，我们将坚持使用 MQ SSL 模型。

### 证书

证书用于在两个端点之间通信和加密数据，这样中间人不仅无法读取传输的数据，而且你可以信任发起调用的人就是你认为应该发起调用的人。证书的使用自网络早期就已存在，但在那些日子里，人们只用它们来传输信用卡和其他高度安全的数据。如今，几乎每个网站都使用它们，并且自 2014 年以来，使用证书的网站在 Google 排名中会获得更高的位置。本质上主要有两种类型的证书：证书颁发机构（CA）证书和自签名证书。

#### 证书颁发机构（CA）证书 vs. 自签名证书

我们将在接下来的两章中讨论使用 CA 证书与自签名证书。按照规则，我们将对部署的环境使用 CA 证书，对本地环境使用自签名证书。证书颁发机构证书是由公认的证书颁发机构生成和签名的证书。使用它们的主要原因是保证你连接到的域确实是它所属的人所拥有的那个域。你可以使用各种证书颁发机构；我们将使用 letsencrypt。Letsencrypt 对于我们需要的请求量是免费的，并且大多数应用程序都可以轻松集成 letsencrypt。

在本地部署时，我们无法（轻松地）使用签名证书。签名证书与可解析的域绑定，专为质量保证和生产测试或任何已部署的环境而设计。然而，我们需要在本地针对本地 MQ 和本地微服务进行测试。为此，我们将使用自签名证书，它允许我们根据需要创建和销毁证书。

你可以将自签名证书部署到已部署的环境中，但那样你必须确保你的系统不强制要求它们是 CA 签名的证书。当网站要求你继续使用未经 CA 认证的证书时，你会注意到自签名证书的使用。


#### 创建服务器证书

对我们而言，我们创建的证书主要用于 **MQTT** 通信。

在我们开始之前，本节中将使用许多不同的文件扩展名；最好先了解一下它们的区别：

1.  `.PEM` – 这是 **RFC 1421** 和 **1424** 文件格式。**PEM** 代表 *增强隐私邮件*，最初是为了安全发送电子邮件而设计的，但现在已用于许多其他安全链。这是一种 **Base64 编码的 X.509 证书**，可以包含公钥证书，也可以包含整个证书链，包括公钥、私钥和根证书。
2.  `.KEY` – `.key` 文件最常用作私钥，其格式是 **PEM** 文件，仅包含我们绝不应共享的私钥。
3.  `.CSR` – 这是 **RFC 2986** 规范中的 **PKCS#10** 格式。**CSR** 代表 *证书签名请求*，包含向证书颁发机构申请证书签名所需的所有信息。经过数字签名的证书将被签名并连同其公钥一起返回，用于数字证书。

##### 生成 CA 根证书

首先，我们需要生成用于自签名 CA 根证书的私钥。在清单 6-12 中，我们生成一个长度为 **2048** 位的 **RSA** 私钥。我们将证书命名为 `RustIOTRootCA`。

```
openssl genrsa -out RustIOTRootCA.key 2048
清单 6-12
生成 RSA 私钥
```

这就是私钥，如果这是一个生产系统，你需要将其保存在安全的地方。如果其他人获得了该密钥，他们可能会危及你的身份。通常你会使用 **CA** 提供商来管理生成的密钥。

接下来，我们将从该密钥生成根证书，并为其设置 **1826** 天（大约 **5** 年）的有效期。理论上可以更长，但 **5** 年对于测试目的来说已经足够。在清单 6-13 中，我们生成此密钥。

*   ① 使用 `sha256` 创建 `RustIOTRootCA` 证书并生成 `X509` 证书的命令。
*   ② 添加几个字段，如国家名称和省/州。
*   ③ 这通常是完全限定域名；由于我们是从 `localhost` 运行，因此使用它而不是常规名称。

```
➔ openssl req -x509 -new -nodes -key RustIOTRootCA.key -sha256 -days 1826 -out RustIOTRootCA.pem ①
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.

Country Name (2 letter code) []:US ②
State or Province Name (full name) []:CA
Locality Name (eg, city) []:SF
Organization Name (eg, company) []:
Organizational Unit Name (eg, section) []:
Common Name (eg, fully qualified host name) []:localhost ③
Email Address []:
清单 6-13
生成 x509 证书
```

根证书用作信任链的起点。我们之后生成的证书都将使用该根证书来验证向上整个链的真实性。根 **CA** 可用于在我们的站点上生成任何证书。

##### 消息队列服务器证书

但首先，让我们从为消息队列本身创建证书开始。我们将为 **MQTT** 生成私钥和证书，就像我们之前使用类似命令所做的那样。最大的区别是现在我们还有一个可以使用的根 **CA**。与前面的示例一样，让我们从清单 6-14 中生成私钥开始。

```
openssl genrsa -out EmqttIot.key 2048
清单 6-14
为消息队列生成 RSA 私钥
```

现在让我们使用该私钥创建证书请求；证书请求用于向 **CA** 创建请求数字签名证书的消息。由于我们执行的是完全自签名，我们将创建该证书请求，然后转而创建 **PEM** 文件。在清单 6-15 中，我们正在为 **MQTT** 创建 **CSR**。

*   ① 使用我们先前创建的密钥创建 **CSR** 的命令。
*   ② 标记为 `localhost`，因为我们是在本地运行此操作。

```
➔ openssl req -new -key ./EmqttIot.key -out EmqttIot.csr ①
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.

Country Name (2 letter code) []:US
State or Province Name (full name) []:CA
Locality Name (eg, city) []:San Mateo
Organization Name (eg, company) []:Apress
Organizational Unit Name (eg, section) []:IoT
Common Name (eg, fully qualified host name) []:localhost ②
Email Address []:
Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
清单 6-15
为消息队列生成 CSR
```

现在我们有了一个 `CSR` 和私钥，我们可以用它来创建实际证书的请求，该证书将用于 `MQ`。这将与之前的 `PEM` 创建类似，只是这次我们将在清单 6-16 中引用根 `CA`。

*   ① 使用先前创建的 `CSR` 作为请求基础来创建 `x509` 证书的命令。
*   ② 我们先前创建的根 `CA` 证书颁发机构文件。
*   ③ 该 `CA` 的私钥，应只有所有者拥有。
*   ④ 此标志创建一个包含序列号的文件。每次签署证书时，此数字都会递增。
*   ⑤ 定义输出 `MQ` 证书的文件。
*   ⑥ 定义此证书的有效天数以及要使用的密码。

```
➔ openssl x509 -req -in ./EmqttIot.csr \ ①
-CA RustIOTRootCA.pem \ ②
-CAkey RustIOTRootCA.key \ ③
-CAcreateserial \ ④
-out EmqttIot.pem  \ ⑤
-days 1826 -sha256  \ ⑥
Signature ok
subject=/C=US/ST=CA/L=SF/CN=localhost
Getting CA Private Key
清单 6-16
为消息队列生成证书
```

此请求将生成两个文件：我们定义为要请求的 `EmqtIot.pem` 文件，以及我们使用的 `RustIOTRootCA.srl` 序列号文件。

至此，我们已经创建了我们的根 `CA` 和 `MQTT` 证书；此外，我们不再需要先前创建的 `EmqttIot.csr` 文件，如果你愿意，现在可以删除它。我们现在可以重新审视我们的 `MQTT` 服务器本身了。


## 更新 MQTT 服务器

为此，我们需要停用之前创建的旧 MQTT 服务器，因为它们会共享一些端口号。请运行 `docker stop mqtt-no-auth`；这将关闭之前没有证书的 MQTT 服务器。

对于 MQTT 服务器，我们将使用刚创建的证书在 MQTT 服务器上设置 SSL 端口，以便只接受具有可信证书链的 SSL 调用。我们使用的 EMQTT 支持开箱即用的证书；需要我们进行配置。默认情况下，有一个 EMQTT 配置文件在运行应用程序时使用，而我们使用的 docker 命令可以通过环境变量来更新它们。

我们需要设置两点。一是设置证书以实现 SSL 连接。这将允许我们访问 MQ，只要我们的客户端也使用受信任的根 CA 进行通信。虽然这将确保我们所有的流量都通过 SSL 加密，但只要有人拥有 CA 证书，仍然允许任何人与我们的端点通信。

如果你还记得，我们也将此作为一种安全机制来控制客户端身份；因此，我们还需要告诉 MQTT 服务器只接受具有有效客户端证书的连接。那些证书只有拥有根 CA 私钥才能生成，而私钥应该只有我们持有。

让我们看看需要更新配置文件的内容；清单 6-17 列出了我们最终的设置。

- ① EMQTT 客户端的私钥文件。
- ② EMQTT 客户端证书的公钥证书。
- ③ 公共根 CA 证书。
- ④ 通过证书验证客户端身份。
- ⑤ 确保仅在存在经过验证的客户端证书时才允许 SSL。

```properties
listener.ssl.external.keyfile = /etc/certs/EmqttIot.key ①
listener.ssl.external.certfile = /etc/certs/EmqttIot.pem ②
listener.ssl.external.cacertfile = /etc/certs/RustIOTRootCA.pem ③
listener.ssl.external.verify = verify_peer ④
listener.ssl.external.fail_if_no_peer_cert = true ⑤
```
*清单 6-17：使证书正常工作所需设置的属性示例。*

这引出了两个问题：

1.  我们将文件放在哪里以便 docker 容器读取？
2.  我们如何告诉 docker 使用清单 6-17 中列出的属性来更新 `emqtt.conf` 文件？

第一个相对简单；我们可以使用 docker 中的 `-v` 标签，将本地目录挂载到正在运行的 docker 镜像中。第二个要求我们使用镜像采用的命名约定，将环境变量转换为对属性文件的更新。

当更新像 `listener.ssl.external.keyfile` 这样的引用时，它会被转换为一个以 `EMQ_` 开头的环境变量，然后将整个字符串大写，并将所有“`.`”替换为双下划线。因此，从这个例子我们将得到 `EMQ_LISTENER__SSL__EXTERNAL__KEYFILE`。这可以用于 EMQTT 中任何你想要调整的属性。在清单 6-18 中，我们为 `emqtt-auth` 创建了 docker 命令，其中包含运行安全的 EMQTT 服务器所需的环境变量设置。

- ① 添加了 8883 SSL 端口，并移除了 1883 TCP 端口的暴露，因为我们不再希望用户通过 TCP 连接。
- ② 我们本地的 `~/book_certs` 目录可以挂载到 docker 镜像的 `/etc/ssl/cert` 目录。
- ③ 引用目录时对文件路径进行了转义。

```bash
docker run --restart=always -ti --name emqtt-auth --net=iot \
-p 8883:8883 -p 18083:18083 -p 8083:8083 -p 8443:8443 -p 8084:8084 -p 8080:8080 \ ①
-v ~/book_certs:/etc/ssl/certs/ \ ②
-e EMQ_LISTENER__SSL__EXTERNAL__KEYFILE="\/etc\/ssl\/certs\/EmqttIot.key" \ ③
-e EMQ_LISTENER__SSL__EXTERNAL__CERTFILE="\/etc\/ssl\/certs\/EmqttIot.pem" \
-e EMQ_LISTENER__SSL__EXTERNAL__CACERTFILE="\/etc\/ssl\/certs\/RustIOTRootCA.pem" \
-e EMQ_LISTENER__SSL__EXTERNAL__VERIFY=verify_peer \
-e EMQ_LISTENER__SSL__EXTERNAL__FAIL_IF_NO_PEER_CERT=true \
-e "EMQ_LOG_LEVEL=debug" \
-e "EMQ_ADMIN_PASSWORD=your_password" \
-d devrealm/emqtt
```
*清单 6-18：创建启用了 SSL 并开启 SSL 验证的 EMQTT 服务器的 Docker 运行命令。*

我们的服务器已经启动并运行；最好测试一下以确保它按预期工作。我们将通过检查它是否返回正确的错误来测试它是否有效。在清单 6-19 中，我们尝试仅使用 RootCA 进行订阅。

```bash
➔ mosquitto_sub -t health/+ -h localhost -p 8883 -d --cafile ./RustIOTRootCA.pem  --insecure
Client mosq/rL5I4rEQ73Brv2ITSx sending CONNECT
OpenSSL Error: error:14094410:SSL routines:ssl3_read_bytes:sslv3 alert handshake failure
Error: A TLS error occurred.
```
*清单 6-19：尝试使用 RootCA 文件进行订阅。*

我们得到的错误是 `sslv3 alert handshake failure`；如果你收到任何其他错误，特别是 `certificate verify failed`，那意味着你证书的安装设置不正确。但现在让我们先创建客户端证书。这是因为虽然我们的服务器设置为处理证书，但我们的客户端尚未设置证书。


#### 创建客户端证书

我们的最后一步是创建客户端证书；在未来，我们需要能够为每个客户端创建一个客户端证书。在我们的案例中，每个客户端是树莓派设备。由于这些是联网设备，并且我们希望能够控制订阅，我们将设置客户端证书每次仅有效期一个月。这样，我们可以更好地控制服务器设备访问服务器的时间长度。理论上，如果我们采用按月计费，如果他们停止支付，那么过了那个月他们就无法访问了。

但这将通过编程完成；目前，我们将像处理其他证书一样通过命令行执行此操作。由于这部分内容与之前有些重复，我们将把三个步骤合并到一个清单中。像之前一样，我们将创建一个私钥，从该私钥创建一个证书签名请求，然后使用根证书颁发机构为客户端创建证书。在清单 6-20 中，我们展示了这些步骤。

*   ① 创建客户端的私钥。
*   ② 为私钥创建证书签名请求。
*   ③ 使用创建的私钥和在服务器部分创建的根证书颁发机构文件来创建客户端的 PEM 文件。

```
➔ openssl genrsa -out PiDevice.key 2048 ①
Generating RSA private key, 2048 bit long modulus
........................................+++
.........+++
e is 65537 (0x10001)
➔ openssl req -new -key ./PiDevice.key -out PiDevice.csr ②
...
Country Name (2 letter code) []:US
State or Province Name (full name) []:CA
Locality Name (eg, city) []:SF
Organization Name (eg, company) []:Apress
Organizational Unit Name (eg, section) []:IoT
Common Name (eg, fully qualified host name) []:localhost
Email Address []:
Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
➔ openssl x509 -req -in ./PiDevice.csr -CA RustIOTRootCA.pem -CAkey RustIOTRootCA.key -CAcreateserial -out PiDevice.pem -days 3650 -sha256 ③
Signature ok
subject=/C=US/ST=CA/L=San Mateo/O=Apress/OU=IoT/CN=localhost
Getting CA Private Key
清单 6-20
根据根证书颁发机构创建客户端证书
```

为客户端选择与根证书稍有不同的主题信息。如果客户端和根证书的主题信息相同，将会导致问题。当然，话说回来，颁发者信息确实需要匹配。你可以使用命令 `openssl x509 -in <filename> -subject -issuer -noout` 来仔细检查你创建的证书设置。这将显示主题和颁发者。`颁发者` 信息应在所有证书间保持一致，而客户端应拥有不同的主题信息。

现在我们已经创建了证书，让我们尝试建立连接。在清单 6-21 中，我们使用新创建的客户端证书来创建连接。

```
➔ mosquitto_sub -t health/+ -h localhost -p 8883 -d --key PiDevice.key --cert PiDevice.pem --cafile RustIOTRootCA.pem  --insecure
Client mosq/nHh8mJ922PEe6VeUSN sending CONNECT
Client mosq/nHh8mJ922PEe6VeUSN received CONNACK (0)
Client mosq/nHh8mJ922PEe6VeUSN sending SUBSCRIBE (Mid: 1, Topic: health/+, QoS: 0, Options: 0x00)
Client mosq/nHh8mJ922PEe6VeUSN received SUBACK
Subscribed (mid: 1): 0
清单 6-21
使用新客户端证书运行 mosquitto 订阅
```

现在我们有了一个安全的连接可供测试和使用；然而，我们现在必须更新我们的实际代码，从使用 TCP 连接切换到 SSL 连接。

### 创建我们的新消息队列服务

我们的消息队列已运行 SSL，并通过要求使用客户端密钥而稍微更安全，并且关闭了 TCP 访问；我们在前面章节中创建的 MQTT 服务将不再工作。此时，消息队列将拒绝任何连接。我们需要将消息队列的 `connection_method` 转换为使用 SSL 而不是 TCP。

幸运的是，这相对简单。让我们从定义我们需要哪些额外项目开始：

1.  根证书颁发机构 – 我们为站点创建的根证书颁发机构；这是公共证书。
2.  客户端证书 – 由公共/私有根证书颁发机构生成的客户端证书。
3.  客户端密钥 – 该证书的私钥。

你可以使用我们之前创建的 `PiDevice` 证书，或者为 MQ 服务创建一个新证书。我不会逐步讲解所有代码，但想重点说明两个方面。首先，我们需要在配置中添加更多引用；在清单 6-22 中，我们将上述证书添加到了 `MqttClientConfig`。

```
#[derive(Debug, Clone)]
pub struct MqttClientConfig {
pub ca_crt:  String,
pub server_crt: String,
pub server_key: String,
pub mqtt_server: String,
pub mqtt_port: u16,
// for the RPC
pub rpc_server: Option,
pub rpc_port: Option,
}
清单 6-22
更新 MqttClientConfig；这将位于文件 src/mqtt/mod.rs 中
```

现在我们需要将这些证书应用到客户端；之前我们使用的是不需要任何额外配置的 `TCP` 连接方法。在清单 6-23 中，我们将其更改为使用提供的证书的 `TLS` 连接。

```
pub fn create_client(config: &MqttClientConfig, name: &str)
-> (MqttClient, Receiver) {
let ca = read(config.ca_crt.as_str());
let server_crt = read(config.server_crt.as_str());
let server_key = read(config.server_key.as_str());
create_client_conn(config, ca, server_crt, server_key, name)
}
清单 6-23
更新；这将位于文件 src/mqtt/client.rs 中
```

就是这样；启动应用程序，你就可以使用我们之前创建的测试调用来通过 TLS 发送文件到 MQTT 并读取它们。我们现在拥有了通过安全通道而非不安全通道通信的消息队列系统。

### 总结

在本章中，我们介绍了安全性的基础知识。我认为身份验证至关重要，因为它驱动着几乎任何基于互联网的应用程序。我们各层中的集成可能不如我们本应做到的那样完善，但对于演示目的来说已经足够好。在你继续学习时，你会希望添加更多内容。MQTT 也是如此，基于证书的身份验证即使对于最基本的项目也非常常见。请记住，对于你的物联网设备，当你第一次插入它时，即使用户未经身份验证，你也会希望它能与服务器通信。这可能是为了知道它是否处于活动状态，是否需要更新等等。在第 9 章中，当我们允许用户在树莓派上通过设备流进行身份验证时，我们将对身份验证层进行更多回调。

脚注 1   2   3


