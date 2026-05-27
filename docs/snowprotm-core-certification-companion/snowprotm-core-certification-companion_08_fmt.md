# 4. 账户访问与安全

Snowflake 是为云端构建的，因此它受到许多云安全漏洞的影响。为保护其免受未经授权的访问，Snowflake 提供了确保每个账户高度安全的功能。

本章讨论与 Snowflake 安全相关的功能。首先描述账户标识符和账户参数。接着介绍允许或拒绝从特定 IP 地址访问 Snowflake 的网络策略。然后概述用户认证方法。最后，深入探讨通过角色向用户授予权限的更多细节。

许多涉及设置和管理安全的任务由 Snowflake 管理员执行。对于 SnowPro Core 认证考试，你不需要了解管理任务的所有细节，例如设置联合认证。但作为 Snowflake 用户，你必须理解安全功能并知道如何恰当地使用它们。这将在 SnowPro Core 考试中进行测试，并在本章中涵盖。

## 账户标识符

账户标识符唯一地标识一个 Snowflake 账户。它们用于指定账户的场合，例如：

*   访问 Snowflake Web 界面的 URL 中

*   SnowSQL 以及其他连接器或驱动程序中，用于连接到 Snowflake

*   与 Snowflake 交互的第三方应用程序和服务中

*   与外部系统的 API 调用中

*   Snowflake 功能中，例如安全数据共享或数据库复制

Snowflake 账户的 URL 格式如下：

```
account_identifier.snowflakecomputing.com
```

如果你正在使用 30 天免费的 Snowflake 试用账户，你已经知道你的账户标识符。它是你注册账户时分配给你的 URL 的一部分。

Snowflake 支持两种格式的账户标识符：

*   传统格式

*   组织内的账户名称

以下各节将更详细地回顾每种格式。

### 传统格式

你可以通过账户定位符以及可选的云区域和云名称的组合来识别一个 Snowflake 账户。账户定位符是在创建账户时由 Snowflake 分配的一串随机字符和数字，之后无法更改。

根据账户所在区域和云平台，以下任何传统格式的账户标识符都是有效的：

```
account_locator.cloud_region.cloud
account_locator.cloud_region
account_locator
```

尽管使用账户定位符的传统格式仍然支持用于在 Snowflake 中识别账户，但它已不再是首选。现在首选的方法是使用组织内的账户名称。

### 组织内的账户名称

组织是一个与业务实体关联的 Snowflake 对象。组织名称是在为该组织配置第一个 Snowflake 账户时选定的。该组织名称必须相对于 Snowflake 中的所有其他组织是唯一的。

组织管理员管理其组织中的所有账户。例如，他们可以在组织中创建额外的账户。账户名称在组织内必须是唯一的，并且可以根据需要更改。

组织中账户的账户标识符由组织名称和账户名称组成。组织名称和账户名称之间的分隔符可以是连字符、下划线或点，具体取决于标识符的使用场景和方式：

*   当账户标识符用于 URL 和其他通用场景时，使用连字符作为分隔符，例如：`organization_name-account_name`

*   当账户标识符用于 URL 中不支持连字符的功能中时，使用下划线作为分隔符，例如：`organization_name_account_name`

*   当账户标识符用于 SQL 命令中时，使用点作为分隔符，例如：`organization_name.account_name`

## 参数管理

每个 Snowflake 账户都提供可在不同层级设置的参数：

*   影响整个账户的账户参数

*   影响用户和会话的会话参数

*   影响特定对象的对象参数，例如虚拟仓库、数据库、模式和表

所有参数最初都设置了默认值，随后可以在每个层级被覆盖。拥有足够权限的 Snowflake 管理员可以在账户层级覆盖参数值。用户可以在自己的会话层级覆盖参数值。拥有对象足够权限的用户可以覆盖对象参数值。

要查看账户中的参数及其值以及它们的默认值列表，请执行带有 `ACCOUNT` 关键字的 `SHOW PARAMETERS` 命令：

```
SHOW PARAMETERS IN ACCOUNT;
```

此命令输出的一个子集如表 4-1 所示。

**表 4-1**

账户参数及其当前值和默认值的子集

| 键 | 值 | 默认值 | 类型 |

| --- | --- | --- | --- |

| `GEOGRAPHY_OUTPUT_FORMAT` | `GeoJSON` | `GeoJSON` | `STRING` |

| `JDBC_TREAT_DECIMAL_AS_INT` | `TRUE` | `TRUE` | `BOOLEAN` |

| `JDBC_USE_SESSION_TIMEZONE` | `TRUE` | `TRUE` | `BOOLEAN` |

| `JSON_INDENT` | `2` | `2` | `NUMBER` |

| `LANGUAGE` | `en` | `en` | `STRING` |

| `LOCK_TIMEOUT` | `43200` | `43200` | `NUMBER` |

如果您正在使用 30 天免费的 Snowflake 试用账户，则不需要覆盖参数值。您可能想查看的一个参数是 `TIMEZONE` 参数，它最初设置为 `America/Los_Angeles`。如果它与您的本地时区不同，您可以将其覆盖为您的本地时区。您可以使用 `ACCOUNTADMIN` 角色在账户级别执行此操作，或使用您当前的角色在会话级别执行此操作。

要覆盖会话的参数值，请使用 `ALTER SESSION` 命令。例如，要将 `TIMEZONE` 参数的值设置为 `Europe/London`，请使用以下命令：

```
ALTER SESSION SET TIMEZONE = 'Europe/London';
```

要查看会话中的参数及其值以及它们的默认值列表，请执行带有 `SESSION` 关键字的 `SHOW PARAMETERS` 命令：

```
SHOW PARAMETERS IN SESSION;
```

此命令输出的一个子集如表 4-2 所示。

**表 4-2**

会话参数及其当前值和默认值的子集

| 键 | 值 | 默认值 | 层级 |

| --- | --- | --- | --- |

| `DATE_INPUT_FORMAT` | `AUTO` | `AUTO` | |

| `LANGUAGE` | `en` | `en` | |

| `TIMEZONE` | `Europe/London` | `America/Los_Angeles` | `SESSION` |

| `TIME_INPUT_FORMAT` | `AUTO` | `AUTO` | |

| `TRACE_LEVEL` | `OFF` | `OFF` | |

| `USE_CACHED_RESULT` | `TRUE` | `TRUE` | |

## 网络安全与策略

默认情况下，允许用户从任何 IP 地址连接到 Snowflake。为了更高的安全性，安全管理员可以创建一个网络策略，以允许或拒绝访问指定的 IP 地址。这可以通过创建 IP 允许列表或 IP 阻止列表或两者来实现。

要创建网络策略，用户必须具有以下任一权限：

*   `SECURITYADMIN` 角色

*   高于 `SECURITYADMIN` 的角色

*   拥有全局 `CREATE NETWORK POLICY` 权限的角色

网络策略可以分配给 Snowflake 账户或特定用户。虽然可以创建多个网络策略，但一次只能为一个账户或用户分配一个网络策略。

一旦网络策略与账户或用户关联，Snowflake 会根据允许的 IP 地址列表或阻止的 IP 地址列表限制对该账户或用户的访问。尝试从位于 IP 阻止列表上或不在 IP 允许列表上的 IP 地址登录的用户将被拒绝访问。此外，当网络策略在用户已连接到 Snowflake 时分配给账户或用户，如果他们的 IP 地址不符合网络策略，他们将无法执行进一步的语句。

**注意**

当网络策略同时包含允许 IP 地址列表和阻止 IP 地址列表的值时，Snowflake 会首先检查阻止 IP 地址列表。

作为没有管理权限的 Snowflake 用户，您将无法创建、分配或管理网络策略。但您可以使用 `SHOW PARAMETERS` 命令查看您的账户是否设置了网络策略：

```
SHOW PARAMETERS LIKE 'network_policy' IN ACCOUNT;
```

您还可以使用以下命令查看在您的用户级别是否设置了网络策略，您需要提供用于登录 Snowflake 的用户名：

```
SHOW PARAMETERS LIKE 'network_policy' IN USER <用户名>;
```

当需要更高的安全性时，Snowflake Business Critical 版本（或更高版本）支持 AWS PrivateLink 服务。这是一项 AWS 服务，用于创建私有 VPC（虚拟私有云）端点，允许 AWS VPC 与 Snowflake VPC 之间直接、安全的连接，而无需经过公共互联网。要利用此功能，您的 Snowflake 账户必须与 AWS VPC 位于相同的 AWS 区域。

## 用户认证

认证是识别用户并验证他们声称身份的过程。Snowflake 提供了多种安全认证功能，将在以下各节中更详细地描述：
* 多因素认证 (MFA)
* 联合认证
* 单点登录 (SSO)

具有 `ACCOUNTADMIN`、`SYSADMIN` 或 `SECURITYADMIN` 角色的 Snowflake 管理员设置联合认证。本章不详细描述管理任务，因为它们会在 Snowflake 高级考试中进行测试。然而，它确实从用户角度描述了认证功能，这些功能应为 Snowflake 用户所熟悉，并且包含在 SnowPro Core 考试中。

### 多因素认证

Snowflake 支持多因素认证（简称 MFA），为连接 Snowflake 的用户提供增强的登录安全性。MFA 由 Duo Security 提供，并作为 Snowflake 服务的一部分包含在内。

您无需专门在 Duo Security 注册即可在 Snowflake 中使用 MFA，因为此支持是无缝集成的。您只需在支持的平台之一（包括 iOS、Android、Windows 等）上安装 Duo Mobile 应用程序。

您可以通过网页界面自行注册 MFA。注册成功后，您即可通过网页界面或任何客户端登录 Snowflake。输入用户凭证（登录名和密码）后，您还必须提供由 Duo Mobile 应用程序生成的认证验证码。

#### 重要注意事项

当您使用 Snowflake 30 天免费试用账户练习注册 MFA 时，请在您的账户中创建一个新用户，并使用这个新用户进行练习。这只是一个预防措施，以防出现问题，这样您就不会将自己锁定在自己的账户之外。

要创建一个名为 `FIRSTUSER` 的新用户来练习 MFA，请使用以下命令（创建用户和分配角色将在本章后面更详细地解释）：

```sql
create user FirstUser
first_name = 'First'
last_name = 'User'
password = 'Password123!';
```

#### 注册步骤

用户创建后，以 `FIRSTUSER` 身份登录您的 Snowflake 账户。要注册 MFA，请点击 Snowsight 左侧导航栏顶部的下拉箭头以显示用户菜单，如图 4-1 所示；然后选择“个人资料”选项。

![](img/536134_1_En_4_Fig1_HTML.jpg)

一个标题为“first user”的上下文菜单截图。它展示了一系列选项，包括切换角色、个人资料、合作伙伴联系、文档、支持以及注销。
图 4-1 Snowsight 中的用户菜单

在出现的窗口中，点击窗口底部附近“多因素认证”部分旁边的“注册”按钮，如图 4-2 所示。

![](img/536134_1_En_4_Fig2_HTML.png)

一个文本框描述了多因素认证。右上角有一个用于注册的按钮。
图 4-2 个人资料窗口中的多因素认证部分

在下一个屏幕中，如图 4-3 所示，点击“开始设置”按钮以启动 Duo 设置过程。

![](img/536134_1_En_4_Fig3_HTML.png)

一个文本框显示标题：“保护您的 Snowflake 账户”。有一组文字描述了该过程。底部的按钮标有“开始设置”。
图 4-3 开始 Duo 设置

在接下来的屏幕中，如图 4-4 所示，选择您将用于多因素认证的设备类型。

![](img/536134_1_En_4_Fig4_HTML.jpg)

一个截图显示标题：“您要添加什么类型的设备？” 它列出了三个单选按钮，分别是手机、平板电脑和固定电话，其中手机已被选中。底部的按钮标有“继续”。
图 4-4 选择您将用于 MFA 的设备类型

根据您选择的设备类型，安装过程将引导您完成后续步骤。

如果您选择手机作为设备类型（这是推荐的类型），系统将要求您提供手机号码和手机的操作系统。然后，您将安装 Duo Mobile 应用程序。当您在手机上打开 Duo Mobile 应用程序时，您将通过扫描设置过程中提供的二维码来设置新账户。或者，您也可以在设置过程中让系统向您的电子邮件地址发送一个激活链接。

#### 登录流程

成功设置 MFA 后，下次登录 Snowflake 账户时，您将照常输入用户名和密码。然后，您将看到一个额外的窗口，如图 4-5 所示。此窗口将要求您提供由 Duo Mobile 应用程序生成的验证码，或向 Duo Mobile 应用程序发送推送请求，您可以在其中批准登录。

![](img/536134_1_En_4_Fig5_HTML.jpg)

一个截图显示右上角的“设置”按钮。底部的两个按钮写着：“发送推送给我”和“输入验证码”。
图 4-5 MFA 登录屏幕

#### 取消 MFA

注册 MFA 后，您将无法自行取消注册。要取消注册，您必须请求您的 Snowflake 管理员为您取消注册。如果您使用的是 Snowflake 30 天免费试用账户，您可以通过使用您的初始凭证（与创建 `FIRSTUSER` 时使用的凭证相同）登录您的 Snowflake 账户并执行以下语句来为 `FIRSTUSER` 取消注册 MFA：

```sql
alter user FirstUser set disable_mfa = true;
```

#### 绕过 MFA

或者，如果您在使用 MFA 时遇到任何技术问题，您可以请求您的 Snowflake 管理员允许您临时绕过 MFA，并在有限时间内直接登录。例如，要绕过 MFA 十分钟，您可以执行以下语句：

```sql
alter user FirstUser set mins_to_bypass_mfa = 10;
```

### 联邦认证

在联邦环境中，用户认证与用户访问分离，通过一个独立验证用户凭证的实体来实现。Snowflake 支持通过外部身份提供商进行身份验证。一旦用户通过身份提供商认证，他们就可以安全地发起 Snowflake 会话，而无需每次都登录 Snowflake。

Snowflake 支持大多数符合 SAML 2.0 标准的供应商作为身份提供商，包括：
* Google G Suite
* Microsoft AzureAD (Active Directory)
* OneLogin
* Ping Identity PingOne

以下供应商为联邦认证提供原生 Snowflake 支持：
* Okta
* Microsoft ADFS (Active Directory Federation Services)

例如，当在 Snowflake 账户中配置了联邦认证后，Snowflake Web 界面的登录屏幕会类似于图 4-6 所示。会有一个额外的选项，称为“使用 AzureAD 登录”，因为联邦认证是使用 Microsoft AzureAD 作为身份提供商设置的。

![](img/536134_1_En_4_Fig6_HTML.png)

一个标题为“登录 Snowflake”的表单屏幕截图。它包含用户名和密码的文本框以及一个登录按钮。顶部还有一个按钮，文字是“使用 Azure A D 登录”。
图 4-6 使用 AzureAD 进行联邦认证的 Snowflake 登录屏幕

用户不再需要输入 `Username` 和 `Password`，而是通过单击登录页面上的身份提供商选项来连接 Snowflake。之后，有两种连接到 Snowflake 的可能性：
* 如果用户已经通过身份提供商认证，他们将立即获得对 Snowflake 的访问权限。
* 如果用户尚未通过身份提供商认证，他们将被带到身份提供商的界面进行认证，之后才能获得对 Snowflake 的访问权限。

用户也可以选择不访问 Snowflake Web 界面，而是从身份提供商提供的界面发起其 Snowflake 会话。在身份提供商的用户界面中，用户单击 Snowflake 应用程序图标（当使用 Okta 或 Microsoft ADFS 时）或在身份提供商中定义的自定义 Snowflake 应用程序（当使用其他身份提供商时）。这将启动一个 Snowflake 会话并显示 Snowflake Web 界面。

根据身份提供商的不同，用户有两种方式退出 Snowflake：
* **标准退出。** 用户必须同时退出 Snowflake 和身份提供商。当用户仅退出一个 Snowflake 会话时，他们的其他 Snowflake 会话仍保持连接。如果他们仍然登录着身份提供商，他们仍然可以发起新的 Snowflake 会话。

*   **全局退出。** 当用户退出身份提供商时，他们所有的 Snowflake 会话也会随之退出。对于基于 Web 的身份提供商（如 Okta），关闭浏览器并不一定结束身份提供商的会话。只要身份提供商的会话处于活动状态，用户仍然可以访问 Snowflake。

关于会话超时，根据哪个会话超时，有两种情况：

*   **Snowflake 超时。** 当用户通过身份提供商登录到 Snowflake，并且他们的 Snowflake 会话因不活动而过期时，他们将被要求再次通过身份提供商认证，才能在已过期的会话中继续工作。
*   **身份提供商超时。** 当用户在身份提供商中的会话达到定义的超时时长时，他们当前的 Snowflake 会话不会受到影响。但是，如果用户想要发起额外的 Snowflake 会话，他们将必须重新登录身份提供商。

### 会话策略

Snowflake 会话的默认超时期限为四小时。可以通过创建会话策略来覆盖此超时期限，该策略以分钟为单位定义空闲会话的超时期限。同样，与网络策略类似，会话策略可以分配给账户或用户。分配给用户的会话策略优先于分配给账户的会话策略。

要创建会话策略，请使用 `CREATE SESSION POLICY` 命令。此命令接受两个可选参数，这些参数可以根据会话策略是否适用于 Web 用户界面或任何 Snowflake 客户端进行设置：

*   `SESSION_UI_IDLE_TIMEOUT_MINS`。适用于 Web 用户界面。
*   `SESSION_IDLE_TIMEOUT_MINS`。适用于 Snowflake 客户端。

两个参数都可以设置为 5 到 240 分钟之间的值。每当未设置会话策略时，Snowflake 将使用默认值 240 分钟（4 小时）。会话过期后，用户将必须重新进行身份验证。

## 访问控制

Snowflake 管理员可以实现详细的访问控制，允许或限制特定用户或角色对对象的访问。他们还可以定义对有权访问的对象可以执行哪些操作，并可以定义哪些用户被允许创建、修改和授予访问控制策略。

Snowflake 中的访问控制可以定义为自主访问控制或基于角色的访问控制：

*   **自主访问控制。** 在此模型中，每个对象都有一个所有者，该所有者可以授予或撤销其他用户或角色对该对象的访问权限。
*   **基于角色的访问控制。** 在此模型中，每个对象由一个角色拥有，访问权限通过分配相应的角色授予用户。

在更详细地探讨 Snowflake 访问控制之前，了解几个关键组成部分很重要：

*   **可保护对象。** 任何可以授予访问权限的 Snowflake 对象，例如数据库、模式、表、视图、存储过程等。
*   **用户。** 可以登录 Snowflake 的个人或客户端程序，可以授予其对可保护对象的访问权限。
*   **角色。** 可以将一组权限授予一个角色，然后可以将角色分配给用户或另一个角色。
*   **权限。** 对可保护对象的一种或多种允许的访问类型，例如读取权限或修改权限等。

### 安全对象

Snowflake 的安全对象以容器的层级结构进行组织。最顶层的容器是组织。其下一层的容器是组织内的一个或多个账户。每个账户包含诸如数据库、用户、角色、仓库等对象。数据库包含模式，而模式则包含诸如表、视图、暂存区、存储过程、用户定义函数和其他对象等安全对象。这个对象和容器的层级结构如图 4-7 所示。

![](img/536134_1_En_4_Fig7_HTML.png)

一个 Snowflake 对象和容器的层级图从组织开始，逐步细化到账户。该账户连接到用户、角色、数据库、仓库和其他账户对象。数据库进一步包含一个模式，该模式内含 6 个元素。

图 4-7：Snowflake 对象和容器的层级结构

安全对象由用于创建该对象的角色所拥有。该角色拥有该对象的 `OWNERSHIP` 权限。同一个角色可以被授予其他用户，从而使他们拥有与创建该对象时相同级别的控制权。

在 Snowflake 中，对象所有权可以通过两种方式实现，即使用不同类型的模式：

*   **常规模式**。拥有对象的角色具有与该对象相关的所有权限，包括向其他用户或角色授予或撤销该对象权限以及转移所有权的能力。
*   **托管访问模式**。托管访问模式中的所有对象均由该模式本身拥有。没有单独的对象所有者。托管访问模式中对象的权限可以由模式所有者或拥有 `MANAGE GRANTS` 权限的角色授予。

#### 用户

用户管理员可以创建和管理 Snowflake 用户、授予和撤销权限、设置默认参数，并在需要时重置密码。

用户管理员是具有以下权限之一的用户：

*   `USERADMIN` 角色
*   高于 `USERADMIN` 的角色
*   拥有全局 `CREATE USER` 权限的角色

要创建新用户，用户管理员可以使用 Snowsight 中的 Web 用户界面或 SQL 中的 `CREATE USER` 命令。

在创建新用户时，Snowflake 管理员还必须考虑将分配给该用户的角色。角色可以在创建用户时分配，也可以在之后授予。如果为用户分配了默认角色，则当用户登录 Snowflake 并启动会话时，将使用此角色。

**注意**

当你为用户分配默认角色时，这不会立即授予他们该角色。你还必须显式地将该角色授予该用户。

由于你尚未创建任何角色（角色将在下一节中描述），你将创建一个新用户，此时不分配角色。要创建一个名为 `SECONDUSER` 的新用户，请执行以下 SQL 命令：

```sql
create user SecondUser
first_name = 'Second'
last_name = 'User'
display_name = 'Second User'
password = 'Password456!'
email = 'seconduser@email.com';
```

你可以使用 `ALTER USER` 命令修改用户属性。例如，要更改用户的电子邮件地址，请使用此命令：

```sql
alter user seconduser set email = 'user2@email.com';
```

你可以使用 `DESCRIBE USER` 命令查看用户信息。例如，要查看名为 `SECONDUSER` 的用户的信息，请使用此命令：

```sql
describe user seconduser;
```

`DESCRIBE USER` 命令的部分输出如表 4-3 所示。

表 4-3：`DESCRIBE USER` 命令的部分输出

| 属性 | 值 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `NAME` | `SECONDUSER` | `null` | 名称 |
| `DISPLAY_NAME` | `Second User` | `null` | 对象的显示名称 |
| `LOGIN_NAME` | `SECONDUSER` | `null` | 用户的登录名 |
| `FIRST_NAME` | `Second` | `null` | 用户的名字 |
| `LAST_NAME` | `User` | `null` | 用户的姓氏 |
| `EMAIL` | `user2@email.com` | `null` | 用户的电子邮件地址 |
| `PASSWORD` | `********` | `null` | 用户的密码 |
| `DISABLED` | `FALSE` | `FALSE` | 用户是否被禁用 |

用户管理员可以使用 `SHOW USERS` 命令查看账户中所有用户的列表。他们还可以通过执行 `DROP USER` 命令来删除用户。例如，要删除你之前为测试 MFA 而创建的名为 `FIRSTUSER` 的用户，管理员将执行以下语句：

```sql
drop user firstuser;
```

#### 角色

安全对象上的权限可以授予角色或从角色撤销。然后，角色被分配给用户，以控制他们可以对安全对象执行哪些操作。

一个用户可以被授予多个角色。在这种情况下，用户将能够根据执行操作所需的一组权限来切换角色。

通过将角色授予其他角色，可以创建角色的层次结构。处于层次结构较高级别的角色会继承授予给层次结构中较低级别角色的所有权限。

Snowflake 提供了一组系统定义的角色以及定义自定义角色层次结构的功能。

##### 系统定义的角色

每个 Snowflake 账户都包含具有账户管理所需权限的系统定义角色。这些内置角色无法删除，并且 Snowflake 授予这些角色的权限无法撤销。

除了 `ORGADMIN` 外，系统定义的角色都是按照层次结构构建的，其中每个角色继承其下所有角色的权限。`ORGADMIN` 是一个独立的系统角色，用于执行组织级别的任务。

系统定义的角色及其层次结构如图 4-8 所示，并在以下段落中更详细地描述。

![](img/536134_1_En_4_Fig8_HTML.png)

一张示意图展示了 `ORG` admin 的层级结构。它从 `PUBLIC` 开始，逐步发展到 `USERADMIN` 和 `SYSADMIN`。`USERADMIN` 通过 `SECURITYADMIN` 连接到 `ACCOUNTADMIN`，而 `SYSADMIN` 则直接连接到 `ACCOUNTADMIN`。

图 4-8：系统定义的角色及其层次结构

`ORGADMIN` 或组织管理员角色用于执行组织级别的任务。此角色可以在组织内创建和管理账户、查看整个组织的使用信息以及其他相关任务。

`ACCOUNTADMIN` 或账户管理员角色是 Snowflake 账户中功能最强大的角色。它用于执行账户管理任务、设置账户参数、查看账户使用信息以及其他相关任务。

`SECURITYADMIN` 或安全管理员角色用于创建、监控和管理用户及角色。此角色拥有 `MANAGE GRANTS` 权限，使其能够授予或撤销任何权限。

`USERADMIN` 或用户与角色管理员角色用于管理用户和角色。此角色拥有 `CREATE USER` 和 `CREATE ROLE` 权限，使其能够在账户中创建用户和角色。

`SYSADMIN` 或系统管理员角色用于在账户中创建虚拟仓库、数据库、模式、表和其他对象。

`PUBLIC` 角色授予账户中的每个用户和每个角色。由 `PUBLIC` 角色拥有的任何安全对象都可以被账户中的所有其他用户和角色访问。

## Snowflake 中的角色与权限管理

### 自定义角色

拥有 `CREATE ROLE` 权限的 `USERADMIN` 角色或任何其他角色均可创建自定义角色。角色定义后，必须授予用户或其他角色才能生效。

Snowflake 建议创建一个自定义角色层级结构，并将最顶层的自定义角色授予系统定义的 `SYSADMIN` 角色。这将使系统管理员能够访问和管理账户中的所有对象。

### 授予与撤销权限

除了对模式中现有对象授予和撤销权限外，Snowflake 还支持定义将在模式中创建的未来对象的权限。

权限使用 `GRANT` 和 `REVOKE` 命令进行管理。让我们来看一个例子。你必须以拥有足够权限（包括创建用户和角色以及授予权限）的用户身份登录 Snowflake。如果你使用的是 30 天免费的 Snowflake 试用账户，你应该拥有这些权限。

首先，使用 `USERADMIN` 角色创建一个名为 `ANALYST` 的自定义角色：

```
use role USERADMIN;
create role ANALYST;
```

然后切换到 `SYSADMIN` 角色，你将用它来创建一个名为 `REPORTING` 的数据库、一个名为 `MARKETDATA` 的模式以及一个名为 `CUSTOMER` 的表：

```
use role SYSADMIN;
create database REPORTING;
create schema MARKETDATA;
create table CUSTOMER (
c_custkey NUMBER(38,0) NOT NULL,
c_name VARCHAR(40),
c_address VARCHAR(255),
c_country VARCHAR(3),
c_mktsegment VARCHAR(255)
);
```

现在，你将授予 `ANALYST` 角色对 `CUSTOMER` 表的只读访问权限。除了授予对表本身的访问权限外，还必须授予该角色使用表所属模式和数据库的权限。

你仍然在使用 `SYSADMIN` 角色，因为这个角色拥有安全对象并被允许授予权限：

```
grant select on table CUSTOMER to role ANALYST;
grant usage on schema MARKETDATA to role ANALYST;
grant usage on database REPORTING to role ANALYST;
```

最后，切换回 `USERADMIN` 角色，你可以将新创建的自定义角色 `ANALYST` 授予你之前创建的用户 `SECONDUSER`：

```
use role USERADMIN;
grant role ANALYST to user SECONDUSER;
```

为了验证场景是否按预期工作，请注销 Snowflake，然后使用 `SECONDUSER` 凭据重新登录。你必须检查在用户会话中 `ANALYST` 角色是否被选为当前角色；如果不是，你需要在 Snowsight 用户界面右上角的“角色和仓库”下拉列表中选择它。然后，你可以展开左侧窗格中的“数据库”选项卡，验证是否能看到 `REPORTING` 数据库、`MARKETDATA` 模式和 `CUSTOMER` 表，如图 4-9 所示。你还可以执行查询从 `CUSTOMER` 表中选择数据，用户对此应只有只读访问权限。

![image](img/536134_1_En_4_Fig9_HTML.png)

图 4-9 使用 `ANALYST` 角色展开数据库选项卡

现在，让我们创建第二个名为 `DATAENGINEER` 的角色，该角色将拥有对 `CUSTOMER` 表的完全访问权限，并同样将此角色授予 `SECONDUSER`。使用你的初始凭据登录 Snowflake 账户并执行以下命令：

```
use role USERADMIN;
create role DATAENGINEER;
use role SYSADMIN;
grant all on table CUSTOMER to role DATAENGINEER;
grant usage on schema MARKETDATA to role DATAENGINEER;
grant usage on database REPORTING to role DATAENGINEER;
use role USERADMIN;
grant role DATAENGINEER to user SECONDUSER;
```

### 角色层级与权限继承

当用户登录 Snowflake Web 界面或程序通过连接器连接到 Snowflake 时，会启动一个会话。会话中的当前角色由 Snowflake 根据以下优先级顺序确定：

- 如果连接信息中包含了角色名称，并且该角色已授予用户，则该角色在会话中用作当前角色。

- 如果连接信息中未包含角色名称，并且用户分配了默认角色，则使用默认角色。

- 如果连接信息中未包含角色名称，并且用户没有分配默认角色，则使用 `PUBLIC` 角色。

会话中的当前角色也称为*主角色*。除了主角色外，用户还可以通过执行 `USE SECONDARY ROLES` 命令在会话中激活一个或多个辅助角色。也可以使用 `CREATE USER` 或 `ALTER USER` 命令中的 `DEFAULT_SECONDARY_ROLES` 关键字为用户定义一组默认的辅助角色，类似于其默认主角色。

当用户在会话中激活了多个角色时，他们可以使用主角色和所有辅助角色的组合权限来执行 SQL 语句。这些权限在用户创建对象或对对象执行其他操作时应用方式不同：

- 主角色用于确定用户是否有权限执行 Snowflake 对象的 `CREATE` 语句。该角色也将被设置为用户创建的任何对象的所有者。

- 要执行 `CREATE` 以外的 SQL 语句，如果用户在主角色或其任何辅助角色中被授予了足够的权限，Snowflake 将允许执行。

辅助角色在拥有大量自定义角色（例如每个数据库有独立角色集）的大型组织中非常有用。当开发者需要执行访问同一查询中多个数据库的 SQL 语句的权限时（例如，将数据从一个数据库复制到另一个数据库），他们可以在当前会话中激活一个主角色和一个辅助角色，分别授予他们访问每个数据库的权限。

### 设置主角色与辅助角色

用户可以使用 Snowsight 右上角的“角色和仓库”下拉列表（如图 4-10 所示）来设置会话中的主角色。

![image](img/536134_1_En_4_Fig10_HTML.png)

图 4-10 Snowsight 中的角色和仓库下拉列表

或者，用户可以通过执行 `USE ROLE` 命令来设置其主角色。例如，以 `SECONDUSER` 身份登录 Snowflake 后，你可以使用以下命令将主角色设置为 `ANALYST`：

```
use role ANALYST;
```

要设置一个或多个辅助角色，可以执行 `USE SECONDARY ROLES` 命令。例如，要将辅助角色设置为 `DATAENGINEER`，请使用以下命令：

```
use secondary roles DATAENGINEER;
```

用户可以使用 `CURRENT_SECONDARY_ROLES` 函数查看当前的辅助角色：

```
select current_secondary_roles();
```

此语句的结果如图 4-11 所示。

![image](img/536134_1_En_4_Fig11_HTML.png)

图 4-11 用户会话中的当前辅助角色

## 本章小结

本章探讨了多种 Snowflake 安全主题。它描述了账户标识符和账户参数。它介绍了网络策略，这些策略允许或拒绝来自特定 IP 地址对 Snowflake 的访问。它还概述了用户认证方法。最后，它讨论了通过角色向用户授予权限。

下一章将讨论 Snowflake 存储和性能概念。