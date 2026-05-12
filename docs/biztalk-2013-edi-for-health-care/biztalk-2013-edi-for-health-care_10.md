# 适配器、AS2 与确认

## 第 5 章

文件的实际接收和发送是任何解决方案的核心。在 EDI 领域，接收和发送数据的常见方法包括 SFTP、通过标准 FTP 传输加密数据，以及通过 AS2 进行安全通信。BizTalk 2013 最终引入了原生 SFTP 支持。在过去，SFTP 是通过第三方适配器处理的。在标准端口上处理数据加密和解密需要自定义管道组件代码。配置 AS2 以实现直接的方到方通信，需要在 BizTalk 中配置证书和复杂的设置。本章将详细介绍每种方法的设置与配置，以及如何成功交付各种形式的 EDI 确认。

## SFTP

SFTP 是数据交换中常用的选项，因为它确保了数据在整个发布、存储和检索阶段的安全性。SFTP 允许以纯文本形式发送和接收文档，因为协议本身会对信息进行加密（而使用标准 FTP 时，必须通过自定义管道组件对文件进行加密）。



### 在 BizTalk Server 中，通过 SFTP 发送和接收数据有几种选择。第一种是随 BizTalk 2013 提供的新 SFTP 本机适配器。第二种是 CodePlex 上提供的第三方 bLogical BizTalk SFTP 适配器（`Blogical.Shared.Adapters.SFTP`）。这里将对这两个适配器进行介绍，因为你可能会发现，在某些情况下，与特定 SFTP 服务器建立连接时会遇到挑战。你还将发现 Blogical SFTP 适配器提供了更强大的调度选项。

### 配置本机 SFTP 适配器

使用 BizTalk 2013，终于可以原生支持 SFTP 了。在此版本之前，只能使用第三方（或自定义）适配器，但现在你可以像设置标准 FTP（自 BizTalk 诞生以来就原生可用）一样轻松地设置 SFTP 通信。

适配器上可配置的属性对于入站（接收）和出站（发送）是不同的。下面列出的属性来自两者，旨在突出最重要的部分。图 5-1 显示了接收适配器属性。

![image](img/sq.jpg) **注意** 在配置 SFTP 适配器之前，请确保通过标准的兼容 SFTP 的 FTP 实用工具（一个优秀的选择是 FileZilla，它支持多种 FTP 和 SFTP 连接类型）测试与目标 SFTP 站点的连接。在成功连接之前，可能需要注意许多事项，使用客户端实用工具进行故障排除比通过适配器要容易得多。

![9781430266073_Fig05-01.jpg](img/9781430266073_Fig05-01.jpg)

图 5-1. 接收适配器属性

#### `ConnectionLimit`

此字段设置与目标服务器的并发连接数。默认情况下，这是 5。如果你知道可能存在大量并发连接到单个 SFTP 服务器的情况，则需要通过负载测试进行实验，并确定如何配置此字段。最好将其设置为 0（无限制），并让 SFTP 服务器管理其允许的连接数（如果连接数过多，它会向 BizTalk 返回错误，而 BizTalk 可以稍后处理数据的重试）。

#### `PollingInterval` 和 `Unit`

这些字段可用于设置轮询计划。你可以指定轮询间隔。例如，如果你希望每五分钟检查一次服务器上的文件，则应设置 `PollingInterval` 为 5，并将 `Unit` 设置为 `Minutes`。此功能非常有限，如果你需要更强大的功能，你将需要使用本章后面介绍的 Blogical CodePlex 适配器。

#### `AcceptAnySSHServerHostKey`

这确保了无论服务器上的密钥如何，你都能建立连接。由于 SFTP 使用 SSH，所有通信都需要密钥。

#### `Password`

将其设置为用于连接 SFTP 服务器的密码。

#### `FolderPath`

如果你要从 SFTP 站点的子目录接收数据，则需要在此目录中设置完整路径。确保在你输入到此属性的任何路径前添加一个正斜杠（`/`）。该路径基于根服务器 - 因此，如果你的完整路径是 `192.168.0.1/ChildOne/ChildTwo`，则应在 `FolderPath` 属性中输入 `/ChildOne/ChildTwo`，并在 `FolderPath` 属性中输入 `182.168.0.1`。**（译注：原文此处“enter `182.168.0.1` in the `FolderPath` property”有歧义，应为在服务器地址字段录入，但按原文直译。）**

#### `TargetFileName` 属性

文件名可以使用你需要的任何纯文本和 BizTalk 宏的组合来设置。表 5-1 中显示了一些最常见的宏。宏可以组合使用。例如，如果你想显示源文件名并将其与当前日期时间结合，你可以在 SSH 远程文件名属性中输入 `%SourceFileName%_%datetime%` 的值。

表 5-1. 常见的 BizTalk 宏

| 宏 | 描述 |
| --- | --- |
| `%datetime%` | 这将根据服务器的当前 UTC 时间创建格式为 `YYYY-MM-DDThhmmss` 的字符串。如果你要考虑本地时区，可以使用 `%datetime.tz%` |
| `%Message_ID%` | 在目标文件名中包含此宏，可确保你始终拥有唯一命名的文件。`Message_ID` 是 BizTalk 消息框中消息的 GUID（全局唯一标识符）。 |
| `%SourceFileName%` | 这将被设置为拾取原始文件的适配器中 `FILE.ReceivedFileName` 的可用值。在某些情况下，你将无法在发送适配器中访问源文件名，例如当数据源自业务流程时。此宏会保留可能存在的任何文件扩展名（例如 `.pgp` 或 `.txt`） |

此表中显示的宏不止于此，但在文件命名方面存在一些相当严格的限制。如果你发现可用的 BizTalk 宏不够灵活，无法满足你的需求，你将不得不开发一个自定义管道和管道组件来创建文件名。此管道可以直接添加到 SFTP 发送端口上的发送管道中。

#### `UserName`

将其设置为用于连接 SFTP 服务器的用户名。

### 配置 Blogical CodePlex SFTP 适配器

此适配器可免费获得且非常可靠。它可以在几分钟内下载、编译并在 BizTalk Server 中使用。它已经可用多年，并且具有一些功能（如扩展调度），使其比新的本机 SFTP 适配器更通用。

![image](img/sq.jpg) **注意** SFTP 适配器会自动从与你交互的对方下载原始主机证书。但是，如果此证书过期（这很常见），SFTP 适配器将无法自动下载新证书。如果你在 Windows 事件日志中收到异常，提示“主机密钥与之前检索的主机密钥不匹配”，你将需要浏览到 `sftphostfiles.config` 文件并删除 `HostKey` 设置。此文件所在的目录位于 SFTP 适配器运行所在的宿主用户的本地设置中。例如，如果你的 BizTalk 主机实例在 `DOMAIN\Host_User_Account` 下运行，那么你将浏览到 `Host_User_Account\Local` 设置。配置文件将埋在下方几层的一个唯一目录下，因此一旦找到此目录，你可能需要运行搜索来找到它。

安装适配器后，可以通过创建新的接收位置或发送端口，并将 `Type` 属性设置为 `SFTP`（或你在安装过程中为其命名的任何名称）来设置其接收和发送数据。然后你可以单击“配置”。你将需要使用本节中所示的关键字段来配置 SFTP 适配器。在某些情况下，你需要配置除此处所示之外的额外字段，但在大多数情况下，这些字段就足够了。

列出的一些属性（如 `Schedule`）对于接收数据是唯一的。当您配置 SFTP 发送端口或接收位置时，您将能够轻松识别哪些属性适用。

#### `Schedule` 属性

此设置具有一些强大的功能，用于确定查询源 SFTP 站点的计划。单击此属性上的省略号会弹出一个界面，允许按每日、每周、每月或“定时”间隔进行计划。你很可能使用定时间隔 - 例如，每 `x` 分钟一次。在图 5-2 中，你将看到属性设置为每五分钟轮询一次源 SFTP 站点。在大多数情况下，你将在一天中按固定时间间隔提取 EDI 数据，但你需要与贸易伙伴协调，以确定是否有任何应避免的调度窗口。



### SFTP 适配器属性

#### 获取后属性

![9781430266075_Fig05-02.jpg](img/9781430266075_Fig05-02.jpg)

图 5-2. 为“定时”轮询间隔设置计划属性

此属性的默认值为 `Delete`，这可确保正在检索的文件在由 BizTalk 成功接收后立即从源 SFTP 站点移除。如果传输过程中出现错误，该文件将保留在服务器上。大多数情况下，你希望将此设置保留为 `Delete`，但某些贸易伙伴会在一定时间后提供数据归档，因此你可能希望将文件保留在服务器上以利用此功能。如果未将其设置为 `Delete`，则需要确保在 `Schedule` 属性中设置的轮询间隔不会导致同一文件在被贸易伙伴自动归档之前被多次检索。

#### SSH 错误阈值属性

`SSH Error Threshold` 属性可用于控制在适配器关闭之前可以遇到的错误数量。SFTP 站点出现连接问题相当常见，因此将该错误阈值增加到一个较大的数值以应对这种情况是合理的。如果将其保留为较小的数字，则在特定时间段内无法访问源站点时，适配器可能会关闭。

![image](img/sq.jpg) **注意** 如果 SFTP 适配器遇到错误，异常将记录到 Windows 事件查看器中。请确保监控你的 SFTP 端口状态，因为如果超过错误阈值，它们将自动关闭。

#### SSH 主机属性

此属性应设置为实际的 SFTP 服务器主机地址。可以是 IP 地址或命名服务器。它应仅包含根服务器名称，而不包含任何子文件夹。它也不应包含 `sftp://`。将此属性设置为 IP 地址的示例如下：`192.168.0.1`。

#### SSH 端口属性

SFTP 服务器的默认端口是 22。如果你与具有不同端口值的 SFTP 服务器交互，则需要在此处设置相应的端口值。

#### SSH 密码属性

将其设置为用于连接 SFTP 服务器的密码。

#### SSH 远程路径属性

请参阅本章前面关于原生 SFTP 适配器部分中对 `FolderPath` 属性的讨论。

#### SSH 远程文件名属性

请参阅本章前面关于原生 SFTP 适配器部分中对 `TargetFileName` 属性的讨论。

#### SSH 用户属性

将其设置为用于连接 SFTP 服务器的用户名。

#### 跟踪属性

如果在运行 SFTP 适配器时遇到异常，你可能希望将此属性设置为 `True`，以便记录有关所发生情况的详细信息。

## 使用标准 FTP 的加密数据

使用标准 FTP 适配器通过 BizTalk 发送和接收数据非常简单——但处理数据加密和解密则不然。本节将概述用于配置 FTP 适配器以发送或接收数据的标准属性。此外，还将讨论自定义管道和管道组件开发方面的一些挑战，并演示如何在发送端口和接收位置上设置自定义管道。

![image](img/sq.jpg) **注意** 使用任一 SFTP 适配器发送/接收的所有数据都会自动加密。

### FTP 适配器设置

如果你要通过 FTP 发送数据，可以在 BizTalk 中创建一个发送端口，并将类型设置为 `FTP`。如果你要通过 FTP 接收数据，可以创建一个 BizTalk 接收位置，并将类型设置为 `FTP`。无论哪种情况，你都需要设置以下关键属性：

*   **用户名** - 用于连接 FTP 站点的用户
*   **密码** - 用于连接的密码。
*   **服务器** - FTP 服务器。应包含所连接服务器的 IP 地址或命名服务器，并且不应带有 `ftp://` 前缀。
*   **端口** - FTP 连接所需的特定端口
*   **文件夹** - 你向其发布数据的远程文件夹。它不应以正斜杠 (`/`) 开头。
*   **表示形式** - 二进制或 ASCII。通常，应将其设置为二进制，但某些 FTP 服务器无法处理二进制数据，因此你可能需要在此处试验设置。

正确配置 FTP 适配器设置后，你只需关注发送管道的要求即可。

## 管道和管道组件

BizTalk 中最复杂的任务之一就是创建自定义管道，因为它纯粹是 C# 开发。如果你使用 PGP 进行加密和解密，本节将概述如何开发此自定义管道组件的一些指导。如果你需要使用其他加密格式，则需要针对该格式使用的工具编写特定的代码。无论哪种情况，你都需要熟悉 C# 开发的人员来处理此项工作。

对于将要加密数据的发送管道和解密数据的接收管道，都需要设置两个项目。这两个项目是自定义管道和自定义管道组件。应首先开发自定义管道组件。假设你将处理 PGP 加密数据。有几种工具可供使用——其中最易于交互的工具之一是 GNU Privacy Guard (`www.gnupg.org`)。此实用程序允许生成和管理 PGP 密钥，并提供可通过 C# .NET 代码进行通信的命令行界面。

调用命令行工具需要构建一个 .NET 类来封装该调用，以便管道可以将参数传递给命令行并执行它（使用 `System.Diagnostics.ProcessStartInfo` 是一种可选方法）。假设你已为 GNU Privacy Guard 命令行工具（通常位于 `GNU/GnuPG/pub` 目录中）构建了一个包装器类，则清单 5-1 显示了如何从自定义管道组件中调用此命令行工具来编码数据的示例，而清单 5-2 显示了如何解码数据的示例。

***清单 5-1*.** 调用带参数的类来编码数据

```
GnuPGWrapper GPG = new GnuPGWrapper(_gnupgbindir);
GnuPGCommand GPGCommand = GPG.Command;
GPGCommand.Command = Commands.Encrypt;
GPGCommand.Recipient = _recipient; 
// 这是 PGP 密钥上的接收者
GPGCommand.Passphrase = _passphrase ; 
// 这是 PGP 密钥上的密码短语
GPGCommand.Armor = true;
GPGCommand.InputFile = inFile;
GPGCommand.OutputFile = outFile;
```

***清单 5-2*.** 调用带参数的类来解码数据

```
GnuPGWrapper GPG = new GnuPGWrapper(_gnupgbindir);
GnuPGCommand GPGCommand = GPG.Command;
GPGCommand.Command = Commands.Decrypt;
GPGCommand.InputFile = inFile;
GPGCommand.OutputFile = outFile;
GPGCommand.Passphrase = _passphrase; 
// 这是 PGP 密钥的密码短语
```

创建自定义管道组件需要付出一些努力，并且将取决于你解决方案的加密和解密需求。你希望使许多字段可配置，以便可以在多个贸易伙伴上使用发送和接收管道。图 5-3 显示了在 Visual Studio 中于自定义管道内设置时这些可配置属性可能的样子。

![9781430266075_Fig05-03.jpg](img/9781430266075_Fig05-03.jpg)

图 5-3. 发送管道组件上的可配置参数



您将添加自定义管道组件的实际管道本身也需要创建。这可以在 Visual Studio 中作为一个新的 BizTalk 管道项目来完成。图 5-4 展示了一个发送管道的示例，以及应在其哪个阶段添加加密的自定义管道组件。图 5-5 展示了一个接收管道和解密自定义管道的示例。

![9781430266075_Fig05-04.jpg](img/9781430266075_Fig05-04.jpg)

图 5-4。带有加密组件的发送管道

![9781430266075_Fig05-05.jpg](img/9781430266075_Fig05-05.jpg)

图 5-5。带有解密组件的接收管道

创建管道并部署后，这些管道将在您配置了 FTP 适配器的发送端口和接收位置中可用。图 5-6 展示了一个配置了解密管道的接收位置示例。

![9781430266075_Fig05-06.jpg](img/9781430266075_Fig05-06.jpg)

图 5-6。在 FTP 发送端口上配置管道

## AS2 通信

为 AS2 通信配置 BizTalk 可能是一项耗时且困难的任务。其中最复杂的方面是处理证书。您和您的贸易伙伴都需要交换证书，并使用相同的设置相互配置通信。您的数据是否应该加密？您的 MDN 是否应该签名？您为开发环境与生产环境准备的证书是否正确？您的贸易伙伴是否以预期的格式发送数据？本节的目的是为您提供足够的细节，以便配置和测试 AS2，从而帮助您避免与此设置相关的大部分陷阱。

### 证书

您需要做的第一件事是设置证书。首先，您需要与您的贸易伙伴交换公钥。您的组织应拥有一个公钥和一个私钥，并且您还应拥有贸易伙伴的公钥。获得这些后，您可以按照以下步骤在 BizTalk 服务器上设置证书。

#### AS2 的证书配置

本练习将演示在何处放置以及如何引用 BizTalk 在 AS2 通信中所需的证书。

1.  使用 BizTalk 服务帐户登录 BizTalk 服务器。
2.  打开证书管理器。从“开始”菜单中，单击“运行”并输入 `mmc`。打开后，单击“文件”，然后选择“添加/删除管理单元”。选择“证书”，然后单击“添加”。选择“我的用户帐户”选项，然后单击“完成”。再次选择“证书”并单击“添加”——这次选择“计算机帐户”选项，然后单击“下一步”。选择“本地计算机”选项，然后单击“完成”。您现在应该有两个证书类型，如图 5-7 所示。完成后，单击“确定”。

![9781430266075_Fig05-07.jpg](img/9781430266075_Fig05-07.jpg)

图 5-7。配置证书管理单元

3.  在证书控制台打开的情况下，展开 `Certificates - Current User`，右键单击“个人”，选择“导入”，然后导入您本组织的私钥 (`.pfx`)。
4.  接着，展开 `Certificates - Local Computer`，右键单击“其他人”，选择“导入”，然后导入您贸易伙伴组织的公钥 (`.cer`)。

您现在应该在多个位置看到您的证书——本地计算机和当前用户的“个人”和“其他人”文件夹。安装这些证书后，您将能够从 BizTalk 中的相应位置引用它们。

5.  在 BizTalk 管理控制台中，右键单击 BizTalk 组并选择“属性”。单击“证书”选项，然后选择“浏览”。应显示您本组织的证书——选择它并单击“确定”。图 5-8 显示了在此级别设置的证书。这将是您用于对出站数据进行签名的主要证书。

![9781430266075_Fig05-08.jpg](img/9781430266075_Fig05-08.jpg)

图 5-8。在组级别配置证书

![image](img/sq.jpg) **注意** 如果需要，您可以在贸易伙伴 AS2 属性的“证书”页面中覆盖此特定参与方的默认证书。在大多数情况下，您会对所有参与方使用单个证书，但有时可能需要使用唯一的证书进行签名。

6.  在 BizTalk 管理控制台的 `Parties` 文件夹中，右键单击您的贸易伙伴 BizTalk 参与方，然后选择“属性”。单击“证书”选项，然后单击“浏览”。选择贸易伙伴的证书。

对于与单个贸易伙伴的 AS2 通信，您可能只需要在两个其他位置配置证书：即 AS2 协议中的“签名证书”页面（允许覆盖默认的本组织证书以用于出站文档和 MDN），以及您可能使用的任何发送端口。但是，如果您在进行标准 AS2 通信，则很可能不需要对这两者中的任何一个进行操作。

### IIS 和 BizTalk HTTP 接收位置

AS2 通过 HTTP 进行通信——因此，需要在 BizTalk 服务器上的 IIS 中设置一个站点。设置方式有多种，但最常见的是为特定贸易伙伴创建一个虚拟目录，将入站请求映射到 `BTSHTTPReceive.dll`（然后该 DLL 将入站数据推送到 BizTalk 进行处理）。这是一个相当复杂但易于配置的过程，以下练习概述了如何设置各个组件。

![image](img/sq.jpg) **注意** 在某些情况下，您的组织可能不允许网络外部的公司通过 HTTP 将数据直接发布到 BizTalk。在这种情况下，您必须设置一个代理服务器，以允许流量通过您的 DMZ 并访问 BizTalk 中的 HTTP 位置。这是独立于 BizTalk 的专业领域，应由网络管理员处理。

#### 配置 IIS 和 HTTP 接收位置

本练习将演示如何创建和配置适当的 IIS 组件以处理入站 AS2 帖子。它还将展示如何设置接收这些帖子的 BizTalk 接收位置。

1.  使用 BizTalk 服务帐户登录 BizTalk 服务器。
2.  打开 IIS 7 管理器，单击根服务器，然后选择“处理程序映射”选项。在屏幕右侧的“操作”区域中，单击“添加脚本映射”。将“请求路径”属性设置为 `BtsHttpReceive.dll`，并将“可执行文件”设置为 `BtsHttpReceive.dll` 的位置（该文件位于 BizTalk 服务器根目录下的 `HttpReceive` 文件夹中）。将“名称”字段设置为 BizTalk HTTP Receive，然后单击“请求限制”按钮。在“请求限制”框中，在“访问”选项卡上，选择“脚本”，然后单击“确定”。

完成所有操作后，在“添加脚本映射”窗口中单击“确定”。右键单击刚刚创建的 BizTalk HTTP Receive 项，然后选择“编辑功能权限”。在打开的窗口中，选中“读取”、“脚本”和“执行”复选框，然后单击“确定”。

最终的配置视图请参见 图 5-9。

![9781430266075_Fig05-09.jpg](img/9781430266075_Fig05-09.jpg)

图 5-9。在 IIS 中配置 HTTP 接收处理程序映射



### 3. 在 IIS 中返回根服务器

返回 IIS 中的根服务器，点击 `ISAPI 和 CGI 限制` 图标。在打开的窗口中，将 `BTSHTTPReceive` 限制设置设为 `允许`，如图 5-10 所示。

![9781430266075_Fig05-10.jpg](img/9781430266075_Fig05-10.jpg)

图 5-10. 在 IIS 中配置 HTTP 接收处理程序映射

### 4. 创建新的应用程序池

在 IIS 中创建一个新的应用程序池，并将名称设置为 `BizTalkAppPool`（或类似名称）。将 `.NET Framework` 版本属性设置为 `4.0`（选择你可用的具体版本），并将 `托管管道` 模式设置为 `集成`。

### 5. 创建新的虚拟目录

在 `默认网站` 下创建一个新的虚拟目录（作为应用程序）。此站点的名称应特定于你将通过 HTTP 接收数据的交易伙伴——因此在本例中，将其命名为 `TradingPartner`。将应用程序池设置为你在上一步创建的应用程序池，然后选择 `测试连接` 以确保能够连接。

![image](img/sq.jpg) **说明** 根据你的安全设置，你可能还需要将 `物理路径凭据` 设置为有权访问该目录的特定账户。访问此设置的最快捷方式是右键单击你创建的 Web 应用程序，然后依次选择 `管理应用程序` 和 `高级设置`。

### 6. 设置身份验证

点击你刚刚创建的虚拟目录，然后选择 `身份验证` 图标。在打开的“身份验证”窗口中，将 `匿名身份验证` 设置为 `已启用`。

至此，AS2 的所有 IIS 相关组件设置完成。如果需要设置其他交易伙伴，请为每个交易伙伴额外创建一个虚拟目录。

## 协议与参与方设置

为了指定如何处理 AS2 数据以及如何处理通过 AS2 发送的基础 EDI 文档，你需要设置一个 BizTalk 参与方和两个协议。一个协议用于 AS2 消息传递，另一个协议用于处理实际的 EDI 数据。从交易伙伴处接收 AS2 数据的基本设置步骤如下（向交易伙伴发送数据也非常类似）：

-   创建一个新的 BizTalk 参与方，名称设为将要接收数据的交易伙伴的名称。
-   如果你将向交易伙伴发送 997/999，请指定发送 997/999 的发送端口。
-   在此参与方上创建一个用于处理 AS2 消息传递的新协议（可以将其命名为类似 `Agreement_AS2` 的名称）。
    -   在 `常规` 选项卡上，将 `协议` 属性设置为 `AS2`，将 `第一参与方` 设置为交易伙伴，将 `第二参与方` 设置为你的本地组织。按此方式设置完 `常规` 选项卡后，将出现两个附加选项卡，一个用于来自交易伙伴的入站数据，另一个用于发往交易伙伴的出站数据。如果你仅接收交易伙伴的数据并返回 MDN，则只需配置入站交易伙伴选项卡。
    -   在入站交易伙伴选项卡的 `标识符` 选项卡上，将 `AS2-From` 和 `AS2-To` 属性设置为交易伙伴协议中定义的相应值。这些值必须与发送给你的 AS2 信封上的值匹配。图 5-11 显示了这些设置的示例。
-   在 AS2 协议的 `验证` 选项卡上，你可以设置用于验证数据的相应值。例如，如果你从交易伙伴处接收经过签名和加密的入站帖子，则可以设置如图 5-12 所示的属性。
-   在 AS2 协议的 `确认` 选项卡上，你可以设置与返回给交易伙伴的 MDN 响应相关的属性。如果需要发送未签名的 MDN，可以使用如图 5-13 所示的属性。如果你要发送签名 MDN，则将使用在 `签名证书` 设置中指定的证书（如果未指定，则将使用与 BizTalk 组关联的默认证书）。
-   可能还需要在其他选项卡上设置或调整一些附加属性。这里列举几个最常见的属性。
    -   在 `接收 MDN 设置` 选项卡上，如果你希望始终发送 MDN，无论来自交易伙伴的入站 AS2 请求中备注如何，请启用 `对请求的 MDN 签名` 设置。
    -   在 `消息的 HTTP 设置` 中，启用除 `忽略 SSL 证书名称不匹配` 属性之外的所有选项。
    -   在 `MDN 的 HTTP 设置` 中，启用除 `展开 HTTP 标头` 属性之外的所有选项。
    -   在 `签名证书` 选项卡上，设置你希望用于对出站 MDN 进行签名的证书。如果此处未选择任何内容，则将使用 BizTalk 组的默认证书。
-   为将要使用的 EDI 数据创建一个新协议。此设置将取决于通过 AS2 接收的 EDI 文档类型的详细信息（你可以参阅第 2 和 3 章了解配置协议设置的详细信息）。这里需要知道的重要一点是，你必须设置这个额外的协议，以便 BizTalk 在 AS2 协议成功完成数据传输后，知道如何处理 EDI 数据。

## 用于异步消息的通用 MDN 发送端口

MDN 是 AS2 帖子的确认信息。回发 MDN 有两种可能的方法——同步和异步。同步响应通过接收原始文档的同一开放 HTTP 连接进行回发，并且不需要任何额外的 BizTalk 组件（只需在 BizTalk 协议中选中 `请求 MDN` 复选框，它就会自动回发）。对于异步 MDN，必须创建一个发送端口。你可以按照以下步骤创建一个对所有参与方都有效的通用发送端口：

-   创建一个新的动态单向发送端口，并将其命名为类似 `SendAsyncronousMDNs` 的名称。
-   将发送端口上的筛选器设置为 `EdiIntAS.IsAS2AsynchronousMdn == True`。
-   将发送管道设置为 `AS2Send`。
-   在 AS2 的 BizTalk 协议中，选择 `请求异步 MDN` 属性，并将 `回执-投递-选项 (URL)` 属性设置为交易伙伴期望接收数据的 URL。

按此方式配置后，一旦从交易伙伴处接收到文档，BizTalk 将自动创建一个 MDN 并将其放入 BizTalk 消息盒。`SendAsynchronousMDNs` 发送端口将订阅此文档，并将其发送到刚刚用于接收数据的交易伙伴协议中 `回执-投递-选项 (URL)` 属性指定的 URL。

## 测试你的 AS2 配置

AS2 配置中最具挑战性（也最令人沮丧）的方面之一是与实际交易伙伴的测试。最好的建议是计划分阶段设置你的 AS2 配置。在涉及需要证书的各种设置之前，先尝试交换纯文本数据（未加密且未签名）。如果你能成功传输纯文本的未编码数据（并成功返回 MDN），那么就可以进入加密和签名的测试阶段。



## EDI 测试与实施指南

在测试过程中可能会出现许多问题，而错误消息通常非常笼统且难以理解。错误可能出现在己方，也可能出现在交易伙伴方。在任一阶段，你能尽可能多地缩小测试范围，就能越快地解决问题并完成测试。

### 发送 997/999 确认

针对 EDI 通信，可以发送多种类型的确认报文——功能确认（997/999）、技术确认（TA）以及 MDN（用于 AS2）。配置和发送 MDN 确认的内容已在本章前面的 AS2 部分介绍过。技术确认通常很少需要，其设置方式与功能确认完全相同。现在，我们将重点介绍如何为 EDI 数据本身发送功能确认。具体步骤如下：

*   打开与需要设置功能确认的文档和交易伙伴相对应的 BizTalk 参与方协议，点击“确认”选项卡。你可以在“期望 997”旁边勾选一个复选框，如图 5-14 所示。

![9781430266075_Fig05-14.jpg](img/9781430266075_Fig05-14.jpg)

图 5-14. EDI 协议中的“确认”选项卡

*   为每个交易伙伴设置一个发送端口。这些发送端口将直接订阅 BizTalk 消息框，并筛选出所需的特定交易伙伴。发送端口应具有以下设置：
    *   传输类型 - FTP、SFTP 或其他。为实际用于连接交易伙伴的适配器设置适当的连接信息。
    *   发送管道应设置为 `EdiSend`——或者，如果需要加密 997 数据（这种情况不常见），则需要添加自定义发送管道来执行加密。
    *   三个筛选器，如下所示：
        *   `EDI.IsSystemGeneratedAck == true`
        *   `EDI.ST01 == 997`（如果是版本 5010，则为 999）
        *   `EDI.ISA06 == [这应该是您为此特定发送端口配置的特定交易伙伴的 ID - 该 ID 可以从已配置发送 997 的 BizTalk 协议的参与方设置中获取]`
*   根据你的配置，可能需要在“发送端口”选项卡上将 997/999 发送端口与你所配置的协议关联起来。

一旦配置好这些设置，当接收到入站 EDI 文档时，BizTalk 将自动生成 997/999 确认报文，并将其放入 BizTalk 消息框中。接着，发送端口会拾取该报文并将其传送到指定的目标位置。

## 结论

本章深入介绍了任何可能需要的 BizTalk EDI 医疗实施中最常见的传输机制。同时还展示了如何处理确认报文——997/999 和 MDN。借助已涵盖的关于 AS2、SFTP 以及通过 FTP 传输加密数据的相关信息，你将能够成功地与交易伙伴进行开发与交互。

## 解决方案：接收 834 数据

对于 834 数据，存在两种高级的入站架构。第一种是简单模型：834 EDI 数据到达后，由 BizTalk 拾取，并映射到内部数据结构。这种简单模型可以包含各种组件和附加步骤（业务规则、业务流程等），但其基本流程很简单——尤其是与常见的备选方案相比时。第二种备选方案更为复杂：接收 834 数据后，将其存档并按各部分（通常基于订阅者和从属信息）拆分。所有拆分后的数据并行处理，每个数据片段都会实例化其自己的映射、业务流程和其他处理过程。此外，还需要记录所有数据的基本指标，以便进行报告。本章将详细介绍这种更复杂的 834 数据高级处理的具体内容。

所描述的解决方案仅使用单个架构（834 XSD），并高度依赖管道组件来完成大部分处理。本书的其他章节概述了如何使用多个架构和映射来实现所需结果。本章的目的是概述一种更侧重于代码、不依赖传统 BizTalk 开发方面的方法（同时也符合入站 834 数据处理中一些非常常见的要求）。

图 6-1 展示了本章将要介绍的解决方案的概览。该解决方案的部分内容将在其他章节中进一步说明，如文中各处所述。

![9781430266075_Fig06-01.jpg](img/9781430266075_Fig06-01.jpg)

图 6-1. 入站 834 解决方案概览

![image](img/sq.jpg) **注意**   本章剩余部分的讨论假设你已经阅读了第 2 章、第 3 章和第 5 章，这些章节提供了最佳实践建议以及关于这些主题中的大部分内容的更多详细信息。第 7 章和第 8 章将进一步构建本章中介绍的某些方面的组件。

## Visual Studio 解决方案

对于此解决方案，将使用以下 Visual Studio 项目和命名空间：

*   解决方案名称：`Company.BizTalk`。你可以将本章中的项目添加到前面章节创建的解决方案中。在某些情况下，你可能希望将代码拆分为单独的解决方案，但很可能你会希望将其限制为一个用于入站 EDI 项目的解决方案和一个用于出站 EDI 项目的解决方案。跨项目重用组件（如辅助库和架构）的潜力很大，并且将所有相关内容放在单个解决方案中以供参考通常非常有用。
*   架构。此解决方案中将使用一个架构——BizTalk 自带的 834 5010 架构。所提出的解决方案不会使用 BizTalk 将数据映射为任何其他格式。该架构将包含在其自己的项目 `Company.BizTalk.Schemas.EDI` 中。
*   辅助库。将有一个外部 .NET 程序集项目，其命名空间为 `Company.BizTalk.Utility`。
*   业务流程。将使用一个业务流程，它位于其自己的项目 `Company.BizTalk.Process.InboundX834` 中。
*   管道。有一个管道项目，其中包含两个管道。项目名称为 `Company.BizTalk.Pipelines.Split834`。
*   管道组件。将创建几个管道组件，一个用于从第一个接收位置进行存档，一个用于处理指标。这些项目分别称为 `Company.BizTalk.PipelineComponents.Split834` 和 `Company.BizTalk.PipelineComponents.EDI.Archival`。

### 架构项目

此项目需要一个架构——BizTalk 自带的 834 5010 架构。你应该能够对所有交易伙伴使用单个 834 架构，即使其中一些交易伙伴有不同验证要求。看待你的架构的方式是，它是你对 834 数据的内部表示——就像你有一个用于存储信息的通用 SQL 数据库结构一样。你不应该尝试为每个交易伙伴创建一个架构；每个交易伙伴一个映射是必不可少的，但所有交易伙伴使用一个单一的 834 架构同样至关重要（尽管在极少数情况下，你可能会发现需要一个单独的 834 架构来处理那些未正确使用 834 的异常交易伙伴）。

在此解决方案中，834 架构将用于初始接收端口/位置。在此初始架构验证之后，数据将在后续过程中（尤其是在业务流程中）被视为通用 XML 进行处理。



#### 按照以下步骤创建包含正确 834 BizTalk 架构的项目，以用于您的实施：

- 在 Visual Studio 中创建一个名为 `Company.BizTalk.Schemas.EDI` 的新项目。
- 在 BizTalk EDI 架构集合中找到 HIPPA 文件夹（包含所有架构的 zip 文件是 `MicrosoftEdiXSDTemplates.exe`，位于 BizTalk 安装根目录下的 `XSD_Schema` 文件夹中）。有多个可用版本 - 4010 和 5010（以及一个用于解决部分架构不一致问题的 Errata 文件夹）。本章将使用 5010 版本。点击 834 文件夹，注意有“single”（单一）和“multiple”（多重）两个选项可供选择。您需要使用的架构将取决于您的批处理要求（如果有的话）。
- 有关批处理的详细讨论，请参见第 3 章“解决方案：发送 837P 数据”。

![image](img/sq.jpg) **注意**  入站的 834 数据可以在多个层级使用 XSD 进行拆分，无需其他代码。本章中的解决方案展示了如何针对某些非常具体的处理需求，使用管道组件拆分文档，但数据也可以按照 `http://msdn.microsoft.com/en-us/library/bb226327.aspx` 中讨论的方法，使用架构进行拆分。

### .NET 帮助库项目

与本书中的其他解决方案一样，当前的入站 834 解决方案将利用一个 .NET 帮助库来完成部分工作。该库中的许多代码本可以直接包含在您稍后将看到的管道组件代码中，但由于业务流程需要与数据库进行交互（因此使用了 .NET 帮助库），将部分任务集中在一个工具类库中在组织上更有意义。您可以按照自己的喜好自由构建结构，但养成使用包含帮助/工具程序集的标准模式是一个好习惯。

![image](img/sq.jpg) **注意**  请记得将您的 .NET 类标记为 `Serializable`（通过在类声明正上方键入 `[Serializable]`），如第 2 章“解决方案：接收 837P 数据”中所述。

帮助库中的一个方法是用于建立到 Oracle 的连接并执行返回历史 XML 的过程的代码。该代码如清单 6-1 所示。另一个将包含在此库中的方法是用于执行业务规则的 SQL Server 存储过程的方法——该代码在第 8 章“自定义业务规则”中详细展示。

***清单 6-1*.**  从 Oracle 检索历史 XML 数据

```
public void RetrieveHistoricalXML(string connectionString,string subscriber,
 out string historicXML, out string errorDesc)
{
 OracleConnection oConnection = new OracleConnection(connectionString);
 oConnection.Open();

string sproc = "TARGET.PKG_XMLRESULTSETS.RetrieveHistoric";
 OracleCommand oCmd = new OracleCommand(sproc, oConnection);

oCmd.CommandText = sproc;
 oCmd.CommandType = System.Data.CommandType.StoredProcedure;

OracleParameter paramSubscriberNum = new OracleParameter("in_Subscriber",
  OracleDbType.Varchar2, 200);
 paramSubscriberNum.Direction = System.Data.ParameterDirection.Input;
 paramSubscriberNum.Value = subscriber;
 oCmd.Parameters.Add(paramSubscriberNum);

OracleParameter paramXMLarameterName = new OracleParameter("out_XML",
 OracleDbType.XmlType);
 paramXMLarameterName.Direction = System.Data.ParameterDirection.Output;
 oCmd.Parameters.Add(paramXMLarameterName);

OracleParameter paramErrorMessage = new OracleParameter("out_errorMessage",
  OracleDbType.Varchar2, 200);
 paramErrorMessage.Direction = System.Data.ParameterDirection.Output;
 oCmd.Parameters.Add(paramErrorMessage);

oCmd.ExecuteNonQuery();

historicXML = ((Oracle.DataAccess.Types.OracleXmlType)
 (paramXMLarameterName.Value)).Value.ToString();

errorDesc = paramErrorMessage.Value.ToString();

oConnection.Close();
 oConnection.Dispose();
}
```

![image](img/sq.jpg) **注意**  为了调用 Oracle，您需要在开发机器以及 BizTalk 实例上安装 Oracle 客户端工具。您还需要在 Visual Studio 项目中引用 `Oracle.DataAccess.dll`。

### 业务流程项目

入站 834 EDI 实例会根据订阅者的数量被拆分为单独的实例。如果有 100 个订阅者，那么就会实例化 100 个独立的业务流程实例。这样可以高效利用 BizTalk 和 SQL 核心资源（CPU、内存、线程等），并确保能够处理大批量的入站数据。同时，它还确保了在处理某个订阅者的数据时如果发生错误，不会延迟其余入站数据的处理（如果只有一条记录有数据问题，为什么要停止处理其他 99 条正确的记录呢？）。在 834 文件（尤其是月末对账文件）中，单个文件中包含数万（甚至数十万）条记录是常见的情况——因此数据拆分对于性能至关重要。它还消除了业务流程中的所有循环和其他类似结构，使事情保持简单且易于维护。

此解决方案的业务流程会接收拆分后的 834，然后执行两个步骤：第一步是在内部数据库（本例中为 Oracle）中查找历史信息，第二步是调用自定义业务规则存储过程。从 Oracle 调用返回的数据是 XML 格式，传递到业务规则存储过程的两个参数也是 XML 格式。

![image](img/sq.jpg) **注意**  有关图 6-2 中业务流程所示调用的实现细节，请参考第 8 章。

![9781430266075_Fig06-02.jpg](img/9781430266075_Fig06-02.jpg)

图 6-2. 业务流程

下面给出了此业务流程中每个形状的详细说明，以展示如何引用代码以及如何调用各种数据库过程。请注意，与数据库交互时没有使用适配器。您越是能够避免使用适配器（尤其是对于数据库交互），您的解决方案就会变得越易于开发、维护、测试、故障排除和部署。就如何最好地利用可用技术做出明智的决策，对于成为 BizTalk 专家级开发者至关重要，您应该会发现放弃使用大多数适配器（WCF、SQL 等）将带来更好的解决方案。

#### Receive_834 形状

将此形状的 `Activate` 属性设置为 `True`。这是单个 834 到达业务流程的位置。此消息被命名为 `msg834`。消息类型为 `System.Xml.XmlDocument`（未强类型化为 834 XSD）。这样，无论结构如何，数据都可以流入——本质上是允许数据直接传递给数据库调用。

![image](img/sq.jpg) **注意**  业务流程通过使用 `System.Xml.XmlDocument` 类型来泛型地订阅文档。它不直接引用 834 XSD。

#### Init_Vars 形状

此业务流程中使用了多个变量，它们的值在此形状中进行初始化。这些变量包括 Oracle 和 SQL Server 数据库的连接字符串，以及订阅者编号（`REF02_SubscriberIdentifier`），该编号用作 Oracle 存储过程的参数，以检索历史 XML。代码如清单 6-2 所示。

***清单 6-2*.**  Init_Vars 表达式形状代码

```
fileName = msg834(FILE.ReceivedFileName);
System.Diagnostics.EventLog.WriteEntry("Message ID: ",strFileName);
```


```csharp
subscriber = xpath(msg834,"string(//*[local-name()=
'REF02_SubscriberIdentifier']/text())");
System.Diagnostics.EventLog.WriteEntry("Subscriber: ",strSubscriberNumber);

oracleConnectionString = System.Configuration.ConfigurationSettings.AppSettings["Company.
BizTalk.X834.ConnectionString.Oracle"];
```

![image](img/sq.jpg) **注意**   在业务流程的表达式形状中添加简单的日志记录语句有助于调试，并且易于添加。清单 6-2 展示了这种简单方法的几个示例。该方法应仅用于开发，在部署到生产环境之前应移除相关代码。

![image](img/sq.jpg) **注意**   有关如何从 BizTalk 配置文件读取的详细信息，请参见第 2 章“解决方案：接收 837P 数据”。

#### `Call_Oracle` 形状

此形状使用本章前面展示的 .NET 辅助程序集中的代码调用 Oracle。表达式形状的代码仅将参数传递给此方法，如清单 6-3 所示，并获取一个包含从存储过程直接返回的 XML 的字符串。

***清单 6-3*.**  调用 .NET 程序集方法从 Oracle 读取数据

```
//从 Oracle 获取历史 XML 结果集
objDataAccess.RetrieveHistoricalXML(sqlConnectionString, subscriber
,out historical, out errorDesc);
```

#### `Call_Biz_Rule` 形状

此形状调用一个 SQL Server 存储过程，该过程以及所有其他相关组件的详细信息将在第 8 章中展示。此表达式形状的代码（如清单 6-4 所示）构造两个 XML 文档——从 Oracle 数据库调用获得的历史 XML 和实例化该业务流程的当前 834 XML——并通过 C# 方法（同样在第 8 章中展示）将它们传递到存储过程中。

***清单 6-4*.**  调用 .NET 程序集方法调用 SQL 存储过程

```
// 将入站 834 消息加载到 XML 类型的变量中
xml834 = new System.Xml.XmlDocument();
xml834 = msg834;

// 连接字符串在调用的 C# 代码中设置，因此无需
// 像处理 Oracle 流程那样传递连接字符串
// "historical" 参数在调用 Oracle 时设置，包含
// XML 字符串
objDataAccess.callBusinessRules(historical, xml834.InnerXML, out errorDesc);
```

### 管道和管道组件项目

该解决方案大量使用了自定义管道和管道组件，并且用一整章（第 7 章“用于 834 处理的管道”）来概述如何构建这些 BizTalk 项目并将其集成到解决方案中。这里需要指出的关键点是，由于管道处理数据流的方式以及现有 `EDIReceive` 管道处理数据的方式，您可能会发现必须将工作拆分为多个管道，并将这些管道添加到不同的接收位置。本章描述的解决方案会执行以下操作：

*   使用两个接收端口和两个接收位置。
*   在第一个端口/位置上，使用标准的 `EDIReceive` 管道（这可以与自定义管道中的数据存档相结合）。

![image](img/sq.jpg) **注意**   `EDIReceive` 管道将处理参与方解析、EDI 架构验证以及确认消息（997/999）的生成。如果生成了确认消息，则需要使用发送端口（如果需要进行高级处理，也可使用业务流程）将其从 MessageBox 路由回贸易合作伙伴。有关处理确认消息的详细信息，请参见第 5 章“适配器、AS2 和确认”。

*   在第二个管道上，对入站的 EDI 834 进行拆分。这也是可以应用度量的地方。需要两个管道的原因是，此管道中的数据需要是 XML 格式，而只有在第一个管道中标准的 `EDIReceive` 管道触发后，才能获得 XML 格式的数据。

有关创建此解决方案中使用的自定义管道和管道组件的所有细节，请参阅第 7 章。

### 设置 BizTalk 组件

第 2 章 详细说明了部署解决方案、配置各种 BizTalk 项目（如接收端口和位置）以及在参与方设置和协议中设置适当值所需完成的所有剩余步骤。如果您已经配置了 837 解决方案，您应该能够利用已有的配置来使当前的 834 解决方案运行起来。从高层来看，需要执行以下步骤：

*   将各种程序集部署到 BizTalk 和 GAC。
*   根据图 6-1 中的图示，创建适当的端口和接收位置。
    *   第一个接收端口/位置组合接收 EDI 文档。您可以在接收位置使用默认的 `EDIReceive` 管道。如果希望包含原始数据的存档，则需要将自定义管道/管道组件添加到此位置。
    *   发送端口直接订阅您在上一步中创建的接收端口，并简单地将 XML 输出到一个临时的“暂存”文件目录。
    *   第二个接收端口/位置拾取由发送端口生成的 EDI 834 XML。它使用您为此项目创建的自定义管道和管道组件（在第 7 章中完整概述）。
*   修改您为 837 设置的现有参与方协议（再次参见第 2 章），以允许接收 834 数据。为此，您只需在协议设置的“验证”和“信封”选项卡中添加相应的 834 详细信息即可。
*   启动接收位置，并绑定和启用业务流程。
*   将管道组件程序集复制到 BizTalk 根安装文件夹中的 `Pipeline Components` 目录。
*   将所有适当的可配置值添加到 BizTalk 配置文件中。
*   重新启动 BizTalk 主机实例以确保所有这些更改生效。

## 结论

处理入站 834 EDI 数据通常需要比其他文档类型更复杂的编码和架构。虽然每个解决方案各不相同，但本章讨论的目的是拓宽您对处理入站数据可用选项的理解，并详细说明处理 834 信息本身的细节。第 7 章 和第 8 章 基于本章概述的概念，并提供了关于如何构建高级 834 解决方案的深入信息。对于那些对 834 有简单需求的人，请不要让本章的讨论影响您——尽可能保持简单，只有在绝对需要时才引入这些额外的架构组件。如果您可以避免编写自定义管道组件，那么请务必这样做！

## 用于 834 处理的管道        第 7 章
```


## 上一章回顾

在上一章中，你了解了如何接收一个入站的`834`文档。在所描述的处理流程中，有两个关键功能区域是在自定义管道/管道组件中处理的。这些组件的功能和开发将在本章中介绍。首先将介绍数据存档，以及 EDI 验证和拆装（因为这些对应于第 6 章“解决方案：接收 834 数据”中概述的第一阶段工作）。其次，本次讨论将处理拆分和构建指标。

![image](img/sq.jpg) **注意** 有多种方法可以处理本章中介绍的内容。此处介绍的组件可以在生产环境中运行，并且在架构上是稳固的。

## 管道

管道项目的命名和结构已在第 6 章中概述。单个项目中存储了两个管道。此解决方案的项目名称为`Company.BizTalk.Pipelines.Split834`。管道组件被拆分为两个项目：`Company.BizTalk.PipelineComponents.Split834`和`Company.BizTalk.PipelineComponents.EDI.Archive`。

## 存档与 EDI 验证/拆装

第一个管道——负责处理流程中与存档和 EDI 相关的部分——名为`EDIArchive.btp`，如图 7-1 所示。在此第一个管道的`Decode`阶段，已添加了一个自定义管道组件（有关此组件代码的详细信息，请参见代码清单 7-1）。在`Disassemble`阶段，已添加了标准 EDI 拆装器管道组件（该组件可在工具箱中找到，如图 7-2 所示）。

![9781430266075_Fig07-01.jpg](img/9781430266075_Fig07-01.jpg)

图 7-1. `EDIArchive`管道

***代码清单 7-1*.** 在`StreamOnReadEvent`方法中写入存档数据

```
// 贸易伙伴 ID，用于在配置文件中进行动态查找，
// 通过简单的子字符串查找从原始流式消息中提取。
// 这是实际 EDI 834 文本字符串中的位置
string ID = original834String.Substring(35, 15).Trim();
string dir = System.Configuration.ConfigurationManager.AppSettings[ID];

// 目录路径需要使用您想要的存档数据文件命名模式进行扩展。
// 可以简单如 [ID]_[GUID].txt。

using (
 FileStream FAS = new FileStream(dir, FileMode.Append,
  FileAccess.Write))
 {
  using (BinaryWriter FBWriter = new BinaryWriter(FAS)
  {
   FBW.Write(rargs.buffer, 0, rargs.bytesRead);
   FBW.Flush();
   FBW.Close();
  }
 }
```

![9781430266075_Fig07-02.jpg](img/9781430266075_Fig07-02.jpg)

图 7-2. EDI 拆装器可在管道组件工具箱中找到

数据存档会获取到达的确切`EDI` 834 消息，并在`EDI`拆装器组件中进行验证和拆装之前，以其原生`EDI`格式将其写入指定的文件目录。第 2 章展示了如何通过辅助库中的`C#`方法，从业务流程`Expression`形状中完成此操作。管道组件中的方法类似——获取数据流，确定目标存档目录和文件名（可根据贸易伙伴进行配置），然后将其写入。

![image](img/sq.jpg) **注意** 从头开始构建管道组件可能是一项艰巨的任务。幸运的是，有几种第三方工具可以帮助进行此开发。其中最有价值的是 CodePlex 上的一个项目，它可以为您生成大部分核心管道组件代码（可从`http://btsplcw.codeplex.com`下载）。

存档过程中自定义功能的核心部分是在不影响`EDI`拆装和验证之前的消息流的情况下，将数据写入目标目录。代码清单 7-1 显示了可用于在管道组件的`StreamOnReadEvent`方法中写入数据的代码。这是一种在管道组件中存档数据的相当常见的方法，并且存在一些限制。如果数据读取在过程中终止（例如在服务器重启场景中），则可能只会存档消息的一部分。您需要广泛测试您的解决方案，并注意您环境的需求。这种存档方法有几种替代方案，包括更健壮、不易出错的管道组件，以及简单的流程，例如多跳接收/发送端口解决方案。

## 拆分与执行指标

第二个管道在处理完所有 EDI 特定任务（验证/参与方解析/确认生成等）后的数据上工作。此时，数据是纯`XML`，并且没有任何架构执行进一步操作。管道接收数据，并在完整的`EDI` 834 XML 上执行指标计数。一旦这些指标完成（并且所需信息已写入数据库或通过其他方式持久化），`834` XML 将根据订阅者及其家属拆分为单独的`834` XML 文档。该管道（名为`Split834.btp`）如图 7-3 所示。

![9781430266075_Fig07-03.jpg](img/9781430266075_Fig07-03.jpg)

图 7-3. `Split834`管道

`834` XML 通过`Disassemble`阶段传递，在该阶段可以对数据进行解析和拆分。处理此数据有两个关键方法。第一个是`Disassemble`方法，它是核心管道组件框架的一部分，如代码清单 7-2 所示。第二个是`Create834`，即解析完整`834`并进行剖析、将其拆分为单个`834`消息并发送到`MessageBox`的方法，如代码清单 7-3 所示。此方法还将原始`834` XML 传递给数据库，在数据库中执行指标计数（并将数据写入表，以便`SSRS`或其他类似进程可以报告信息）。

***代码清单 7-2*.** 自定义的`Disassemble`方法

```
public void Disassemble(IPipelineContext context, IBaseMessage inMsg)
{
 Stream originalDataStream = inMsg.BodyPart.GetOriginalDataStream();

Create834(context, inMsg.Context, originalDataStream,inMsg);
}
```

***代码清单 7-3*.** `834`拆分器

```
// 声明一个 Queue 类型的对象
private Queue<IBaseMessage> _MessageQueue = new Queue<IBaseMessage>();

private void Create834(IPipelineContext context, IBaseMessageContext
 sourceContext, Stream enrollmentStream, IBaseMessage inMsg)
{
 IBaseMessage msg = null;

XmlDocument xmlDoc = new XmlDocument();
 xmlDoc.Load(enrollmentStream);

// 获取完整的 834 XML 文档并将其发送给存储过程
 // 用于处理指标。请参阅代码清单 7-4 获取这些指标的示例 SQL。
 // 本书中有多个关于用于调用存储过程的 C#代码的示例。
 [... 调用指标 SQL ...]

string XML = xmlDoc.InnerXml;
 string path = null;

XPathNavigator navigator = xmlDoc.CreateNavigator();

XPathNodeIterator xi = navigator.Select(@"/*[local-
  name()='X12_00501_834']/*[local-name()='TS834_2000_Loop']/*[local-
  name()='INS_MemberLevelDetail'][INS01_MemberIndicator[.='Y']]");
 XPathNavigator top, toptMiddle, endMiddle, end;
 string messageType =
  "http://schemas.microsoft.com/BizTalk/EDI/X12/2006/X12_00501_834";
 string systemNamespace = "http://schemas.microsoft.com/BizTalk/2003/system-properties";
```



`while (xi.MoveNext())`
{
  `var xmlDocSplit = new XmlDocument();`
  `enrollmentStream.Position = 0;`
  `xmlDocSplit.Load(enrollmentStream);`
  `XPathNavigator navSplit = xmlDocSplit.CreateNavigator();`

  `top = toptMiddle = endMiddle = end = null;`

  //转到前一个
  if (`xi.CurrentPosition` > 1)
  {
   // 2000 循环
   `path` = @"`/*[local-name()='X12_00501_834']/*[local-name()='TS834_2000_Loop'][1]`";
   `top` = `navSplit.SelectSingleNode(path)`;
   //最后一个 2000
   `path` = `String.Format`(@"`(/*[local-name()='X12_00501_834']/*[local-name()='TS834_2000_Loop']/*[local-name()='INS_MemberLevelDetail'][INS01_MemberIndicator[.='Y']]/parent::node())[{0}]/preceding-sibling::*[1]`", `xi.CurrentPosition.ToString()`);
   `toptMiddle` = `navSplit.SelectSingleNode(path)`;
  }

  //转到下一个
  if (`xi.CurrentPosition` < `xi.Count`)
  {
   //第一个 2000
   `path` = `String.Format`(@"`(/*[local-name()='X12_00501_834']/*[local-name()='TS834_2000_Loop']/*[local-name()='INS_MemberLevelDetail'][INS01_MemberIndicator[.='Y']]/parent::node())[{0}]`", (`xi.CurrentPosition` + 1).`ToString()`);
   `endMiddle` = `navSplit.SelectSingleNode(path)`;
   //最后一个 2000
   `path` = "`/*[local-name()='X12_00501_834']/*[local-name()='TS834_2000_Loop'][position()=last()]`";
   `end` = `navSplit.SelectSingleNode(path)`;
  }

  if (`top` != null)
  {
   `navSplit.MoveTo(top)`;
   `navSplit.DeleteRange(toptMiddle)`;
  }
  if (`endMiddle` != null)
  {
   `navSplit.MoveTo(endMiddle)`;
   `navSplit.DeleteRange(end)`;
  }

  `msg` = `context.GetMessageFactory().CreateMessage()`;
  `msg.AddPart("Body", context.GetMessageFactory().CreateMessagePart(), true)`;
  `msg.BodyPart.Data` = new `MemoryStream(UTF8Encoding.UTF8.GetBytes(xmlDocSplit.OuterXml))`;

  //复制原始属性
  `msg.Context` = `sourceContext`;
  `msg.Context.Promote("MessageType", systemNamespace, messageType)`;

  //将拆分后的消息放入队列进行处理
  `_MessageQueue.Enqueue(msg)`;
 }
}

![image](img/sq.jpg) **注意**   如第 6 章所述，使用 XSD 可在无需其他代码的情况下，在多个层级拆分入站 834 数据。本章的解决方案展示了如何使用管道组件，基于某些非常具体的处理需求来拆分文档；但正如 `http://msdn.microsoft.com/en-us/library/bb226327.aspx` 所述，也可以通过架构来拆分数据。

### 用于统计指标的 SQL 代码

本案例中涉及的统计指标包括对完整 834 XML 文件计算多个计数。这些计数包括成员记录总数、组总数以及订户总数。将完整的 XML 传递给存储过程，可以结合简单 XQuery 语句使用临时表，将数据直接插入目标表。另外，如果您无需将数据写入 SQL 表进行报告，也可以使用 C# 进行指标计算。清单 7-4 给出了一个从 834 XML 文件中获取上述指标的代码示例。

***清单 7-4*.**  834 拆分器

```
CREATE PROCEDURE [dbo].[GetMetrics]
 @XML as nvarchar(max)
AS
BEGIN
SET NOCOUNT ON;

--为简化 XQuery 查询，替换所有 ns0: 声明
SELECT CAST(REPLACE(@XML,'ns0:','')as XML)as sourceXML
INTO #TempXML
DECLARE @totalMemberRecords as int
        ,@totalSubscriberRecords as int
        ,@totalGroups as int

-- 获取 834 中不同组的计数
SET @totalGroups =
(
 SELECT
 COUNT(distinct substring(h.value('REF_SubLoop[1]/REF_MemberPolicyNumber[1]
  /REF02_MemberGrouporPolicyNumber[1]','varchar(max)'),3,4)) as [Group]
 FROM #TempXML
 CROSS APPLY sourceXML.nodes('//X12_00501_834/TS834_2000_Loop')as header(h)
)

SET @totalMemberRecords =
(
 SELECT COUNT(h.value('INS_MemberLevelDetail[1]/INS01_MemberIndicator[1]'
  ,'varchar(max)'))
 FROM #TempXML
 CROSS APPLY sourceXML.nodes('//X12_00501_834/TS834_2000_Loop')as header(h)
)

SET @totalSubscribers =
(
 SELECT COUNT(h.value('INS_MemberLevelDetail[1]/INS01_MemberIndicator[1]'
 ,'varchar(max)'))
 FROM #TempXML
 CROSS APPLY sourceXML.nodes('//X12_00501_834/TS834_2000_Loop')as header(h)
 WHERE h.value('INS_MemberLevelDetail[1]/INS01_MemberIndicator[1]'
 ,'varchar(max)') = 'Y'
)
```

## 结论

本章详细介绍了多个管道及管道组件的开发步骤，这些组件可能对入站 834 解决方案的开发非常有用。存档原始 834 原生 EDI 数据至关重要——时常需要引用和验证原始数据，确保数据以交易伙伴最初提供的精确格式保存是至关重要的。在许多场景下，拆分数据也非常有价值，尤其是在需要编排步骤在订户层级执行时。通过在管道层级拆分数据，并在所有编排之前执行所有指标计算，可以从编排开发中消除所有循环和复杂的数据处理（反过来，这简化了整个流程，并简化了故障排除和测试）。

## 自定义业务规则        第 8 章

BizTalk 规则引擎 (BRE) 通常被视为在 BizTalk Server 中构建业务规则的理想选择。然而，BRE 的实际使用、维护和部署在多个方面存在不足——当您真正希望完全控制业务规则，并具备轻松修改、维护和测试这些规则的额外能力时，最佳方法是采用自定义规则引擎解决方案，最好将其基于 SQL Server。第 6 章“解决方案：接收 834 数据”中概述的方案展示了入站 834 数据被发送到一个业务规则存储过程。本章将概述此类实现背后的细节，并展示如何直接使用 834 XML 数据来应用业务规则检查。本章所述方法的最终成果是一个极其易于测试（您可以在 SQL 查询窗口中完成所有工作）和维护（尤其是在生产环境之后，只需修改存储过程——无需更新 DLL、BizTalk 组件、架构等）的解决方案。

图 8-1 展示了自定义业务规则解决方案的概览，以及它如何与入站 834 数据集成（如有需要，此方案也可应用于其他文档类型，如 837）。

![9781430266075_Fig08-01.jpg](img/9781430266075_Fig08-01.jpg)

图 8-1. 自定义业务规则流程

图 8-1 展示了此解决方案的基本流程。入站 834 在（原始 834 拆分后——详见第 7 章“用于 834 处理的管道”）到达编排，然后执行几个步骤。第一步是与该 834 相关的历史数据进行查找。本演示中的查找将基于订户的社会安全号码 (SSN)。下一步是将历史 XML 和当前 834 XML 都推送到业务规则存储过程进行处理。



## 业务规则

除其他事项外，业务规则用于判断入站数据是否存在于当前内部数据库系统中（这意味着这将是数据的更新）或不存在（这意味着这是对现有数据的添加）。删除、恢复、添加、变更、终止——无论`834`在说什么，都可以根据内部历史数据进行验证。业务规则确保数据被正确处理——因此，即使入站`834`声明记录是对现有数据的“更新”，但业务规则发现该个体以前从未在系统中存在过，因此它实际上是“添加”。除了确定数据发生了什么之外，业务规则还会检查（在变更的情况下）当前`834`中的数据与系统中的历史数据相比发生了哪些变化。

![image](img/sq.jpg) **注意** 本章建立在第 6 章和第 7 章中概述的关于入站`834`的概念基础之上。

## 业务规则

对于此解决方案，将检查以下业务规则：

- 对于入站记录（订阅者或受抚养人），以下哪些是准确的？它是：
    - 添加
    - 变更
    - 删除
    - 终止
    - 恢复
    - 数据是否没有发生任何变更？
- 如果是变更、终止或恢复，以下任何字段是否发生了变化？
    - 名字
    - 姓氏
    - 出生日期
    - 死亡日期
    - 种族

## 存储过程

此解决方案的存储过程结构如下：

- 它有两个输入参数和一个输出参数
    - `@historicalData` – 这是第一个输入参数，类型为`XML`，表示 XML 格式的历史数据。
    - `@current834` – 这是第二个输入参数，类型为`XML`，包含从编排传入的`834` XML。
    - `@error` – 这是一个输出参数，类型为`nvarchar(max)`，将包含数据处理过程中发生的任何错误的文本。
- 对入站 XML 文档进行查询（使用`XQuery`）以获取其数据，并将数据插入到传统 SQL 表（此处为临时表）中，以便于查询和排序。
- 数据的插入和更新（例如，在表中设置标志以显示各种业务规则检查的结果）都包含在单个事务中。这确保了数据要么被完全检查，要么所有操作都被回滚，以便在解决错误后可以重新提交。如果事务失败并发生错误，该错误将通过`@error`输出参数返回。

Listing 8-1 展示了存储过程的框架。本章的讨论将展示添加到该过程中以使其成为功能完善的业务规则处理器的代码。在描述代码时，本章的文本将说明需要将其添加到以下存储过程中的哪个位置。例如，关于将历史数据从 XML 插入临时表的部分将会说明它应该被插入到`[INSERT HISTORICAL HERE]`块中，您可以在 Listing 8-1 中看到它是四个注释部分之一。

**Listing 8-1.** 存储过程框架

```
CREATE PROCEDURE [dbo].[Custom_834_Business_Rules]
(
 @historical xml
 ,@current xml
 ,@errorDescription nvarchar(max) output
)
AS
BEGIN

SET NOCOUNT ON;
 DECLARE @docHandle int
       ,@currentDate datetime

SELECT @currentDate = GETDATE()

BEGIN TRAN
 BEGIN TRY

-- [INSERT HISTORICAL HERE]
 -- [INSERT CURRENT 834 HERE]
 -- [CHECK TYPE OF RECORD]
 -- [CHECK IF FIELDS HAVE CHANGED]

END TRY
 BEGIN CATCH
  IF @@TRANCOUNT > 0
   ROLLBACK TRAN

SELECT @errorNumber = ERROR_NUMBER()
         ,@errorDescription = ERROR_MESSAGE()

END CATCH
 IF @@TRANCOUNT > 0
  COMMIT TRAN
```

## 处理历史数据

为了便于讨论，历史数据是从 Oracle 查询的，转换为 XML（在本例中直接来自查询数据的 Oracle 过程中的过程），并作为第一个参数传递给存储过程。如果您环境中的历史数据 resides 在 SQL Server 中，则无需将其作为单独的输入参数传递——您可以直接针对数据库进行查找。如果数据（如此处所示） resides 在 Oracle 或其他数据模型（平面文件、XML、Web 服务等）中，那么您需要将其作为参数传递，以便您可以在业务规则存储过程中进行并排比较。

为了便于说明，Listing 8-2 中显示的文档是历史数据存储库中 XML 可能长什么样的示例。与`834` XML 不同，此 XML 可以根据您选择的任何模式进行定制，因为您控制其结构。目标是使此结构尽可能简单，匹配您在业务规则比较中希望使用的操作方式。Listing 8-3 显示了如何将此信息提取到临时 SQL 表中进行处理。

Listings 8-2 和 8-3 仅显示了一些节点，因为您应该能够看到如何构建和查询数据的模式。实际填充历史临时表（`#historical`）的字段应与从`834`中提取的字段列表（如 Listing 8-4 所示）中填充的字段完全匹配，以便您可以针对两个结构相同的表进行比较（这不是强制要求，但肯定会简化您的业务规则逻辑）。

**Listing 8-2.** 示例历史 XML 结构

```
<ResultSet>
 <MemberInfo>
  <SSN>771223333</SSN>
  <FIRSTNAME>JOHN</FIRSTNAME>
  <LASTNAME>DOE</LASTNAME>
  ...
 </MemberInfo>
 <MemberInfo>
  <SSN>001223333</SSN>
  <FIRSTNAME>JANE</FIRSTNAME>
  <LASTNAME>DOE</LASTNAME>
  ...
 </MemberInfo>
</ResultSet>
```

**Listing 8-3.** 从历史 XML 中提取数据

```
-- insert this in the [INSERT HISTORICAL HERE] block of the procedure
-- in Listing 8-1

SELECT NEWID() As ID –- give each record a temp unique ID
,T.c.query('SSN').value('.','varchar(100)') As SSN
,T.c.query('FIRSTNAME').value('.','varchar(100)') As FIRSTNAME
,T.c.query('LASTNAME').value('.','varchar(100)') As LASTNAME
INTO #Historical
FROM @historical.nodes('/ResultSet/MemberInfo') T(c)
```

## 处理当前 834 数据

作为第二个参数传递给存储过程的`834` XML 数据是直接来自编排的`834`，基于`834` XSD。Listing 8-4 中的代码展示了如何从`834` XML 中提取许多关键字段，并提供了每个字段的节点路径（这里列出了各种字段以显示数据在`834` XML 中的来源）。该查询从入站`834`中提取每组唯一数据，并将它们插入到名为`#current`的临时表中。例如，如果有一个订阅者和四个受抚养人，那么临时表中将总共插入五条记录。

**Listing 8-4.** 从 834 XML 中提取数据

```
-- insert this in the [INSERT CURRENT 834 HERE] block of the procedure
-- in Listing 8-1
 SELECT NEWID() As ID –- give each record a temp unique ID

,T.c.query('*[local-name()=''NM1_SubLoop'']/*[local-name()
   =''TS834_2100A_Loop'']/*[local-name()=''NM1_MemberName'']/
   NM109_MemberIdentifier').value('.','varchar(100)') As SSN
```



`T.c.query('*[local-name()=''NM1_SubLoop'']/*[local-name()=''TS834_2100A_Loop'']/*[local-name()=''NM1_MemberName'']/NM104_MemberFirstName').value('.','varchar(100)') As FIRSTNAME`

`T.c.query('*[local-name()=''NM1_SubLoop'']/*[local-name()=''TS834_2100A_Loop'']/*[local-name()=''NM1_MemberName'']/NM103_MemberLastName').value('.','varchar(100)') As LASTNAME`

`T.c.query('*[local-name()=''NM1_SubLoop'']/*[local-name()=''TS834_2100A_Loop'']/*[local-name()=''DMG_MemberDemographics'']/DMG02_MemberBirthDate').value('.','varchar(100)') As DATEOFBIRTH`

`T.c.query('*[local-name()=''INS_MemberLevelDetail'']/*[local-name()=''INS12_MemberIndividualDeathDate'']').value('.','varchar(100)') As DATEOFDEATH`

`T.c.query('*[local-name()=''NM1_SubLoop'']/*[local-name()=''TS834_2100A_Loop'']/*[local-name()=''DMG_MemberDemographics'']/*[local-name()=''C056_CompositeRaceorEthnicityInformation'']/C05601_RaceorEthnicityCode').value('.','varchar(100)') As ETHNICITY`

`T.c.query('*[local-name()=''TS834_2300_Loop'']/*[local-name()=''DTP_HealthCoverageDates'']/*[local-name()=''DTP03_CoveragePeriod'' and ../*[local-name()=''DTP01_DateTimeQualifier''] = ''348'']').value('.','varchar(100)') As EFFECTIVEDATE`

`T.c.query('*[local-name()=''TS834_2300_Loop'']/*[local-name()=''DTP_HealthCoverageDates'']/*[local-name()=''DTP03_CoveragePeriod'' and ../*[local-name()=''DTP01_DateTimeQualifier''] = ''349'']').value('.','varchar(100)') As LIMITDATE`

```
INTO #current
 FROM @current.nodes('//*[local-name()=''TS834_2000_Loop'']') T(c)
```

正如你从清单 8-4 的代码中所见，数据来自 834 XML 中的多个不同位置。其中一些节点是显而易见的，而另一些则只能通过参考与你合作交易伙伴相关的 834 实施指南来识别。清单 8-5 展示了 834 XML 中包含成员名字的片段，这是前面代码中提取的字段之一。

**清单 8-5.** 显示成员名字位置的 834 XML 片段

```
<TS834_2000_Loop>
...
 <NM1_SubLoop>
  <TS834_2100A_Loop>
   <NM1_MemberName>
    <NM101_EntityIdentifierCode>IL</NM101_EntityIdentifierCode>
    <NM102_EntityTypeQualifier>1</NM102_EntityTypeQualifier>
    <NM103_MemberLastName>BOB</NM103_MemberLastName>
    <NM104_MemberFirstName>JONES</NM104_MemberFirstName>
...
```

## 判断新增、变更、删除、终止等

现在数据已插入两个临时表中，进行各种业务规则的比较和检查就相当容易了。清单 8-6 至清单 8-10 展示了这些规则的一些示例实现。如你所见，尽管数据的原始结构位于分层入站 834 数据的不同位置，且来自两个不同的数据源（历史数据和当前数据），但这些查询极其简单。通过将这些信息迁移到 SQL 层面，基本的数据比较相比任何其他方法（包括 BRE！）都大大简化了。

![image](img/sq.jpg) **注意** 此处的比较均基于 SSN 的匹配，但任何能使记录在 834 XML 和历史数据中保持唯一的字段或字段组合都可以使用。在大多数处理 834 数据的情况下，你需要组合多个字段进行匹配，包括名字、姓氏、出生日期等，因为并非所有记录都包含 SSN 信息。

**清单 8-6.** 判断新增记录

```
-- 将此代码插入到清单 8-1 中存储过程的[检查记录类型]代码块中
-- 显示所有存在于当前数据但不在历史数据中的记录

SELECT A.ID As Person_ID
       ,'Add' As Type
FROM #historical A
WHERE A.SSN NOT IN (SELECT B.SSN FROM #current B)
```



### **清单 8-7.** 确定离校人员

```
-- 将此代码插入过程（清单 8-1）的 [CHECK TYPE OF RECORD] 块中

-- 显示所有存在于历史数据但不存在于当前数据中的记录

SELECT A.ID AS Person_ID
       ,'Drop' AS Type
FROM #historical A
WHERE A.SSN NOT IN (SELECT B.SSN FROM #current B)
AND DATEDIFF(DAY, @currentDate, A.LIMITDATE) >= 0
-- 仅需那些限制日期在未来的记录
```

### **清单 8-8.** 确定终止人员

```
-- 将此代码插入过程（清单 8-1）的 [CHECK TYPE OF RECORD] 块中

SELECT A.ID AS Person_ID
       ,'Termination' AS Type
FROM #current A
LEFT JOIN #historical B ON A.SSN = B.SSN
WHERE DATEDIFF(DAY, @currentDate, B.LIMITDATE) >= 0
-- 仅需那些限制日期在未来的记录
AND DATEDIFF(DAY, A.LIMITDATE, B.LIMITDATE) != 0
-- 限制日期必须不同
```

### **清单 8-9.** 检查名是否已变更

```
-- 将此代码插入过程（清单 8-1）的 [CHECK IF FIELDS HAVE CHANGED] 块中

SELECT A.ID AS Person_ID
       ,'First Name Changed' AS Flag
FROM #current A
LEFT JOIN #historical B ON A.SSN = B.SSN
WHERE CASE WHEN A.FIRSTNAME = B.FIRSTNAME THEN 0 ELSE 1 END = 1
```

### **清单 8-10.** 检查种族是否已变更

```
-- 将此代码插入过程（清单 8-1）的 [CHECK IF FIELDS HAVE CHANGED] 块中

SELECT A.ID AS Person_ID
       ,'Ethnicity Changed' AS Flag
FROM #current A
LEFT JOIN #historical B ON A.SSN = B.SSN
WHERE CASE WHEN A.ETHNICITY = B.ETHNICITY THEN 0 ELSE 1 END = 1
```

## 测试存储过程

由于存储过程的两个输入参数是 XML 格式，因此测试存储过程可能有些棘手。`清单 8-11` 展示了一种方法，可以直接从 SQL 查询窗口执行。这是一种很好的测试方式，因为你可以轻松修改 XML 并测试存储过程的结果，而无需编写任何外部代码。但是，你可能会决定需要一个更强大的测试工具——在这种情况下，编写一个简单的 C# 窗体应用程序将是次优选择。在测试这部分代码时，尽量远离 BizTalk，因为它只会增加处理和验证活动的开销。

### **清单 8-11.** 测试存储过程

```
DECLARE @historical xml
        ,@current xml
        ,@errorDescription varchar(max)
SELECT @historical = '<pasteHistoricalXMLHere/>'

SELECT @current = '<pasteCurrentXMLHere/>'

EXEC Custom_834_Business_Rules @historical, @current, @errorDescription out

SELECT @errorDescription
```

## 处理业务规则执行结果

业务规则执行起来很简单——但你必须确定要如何处理结果。例如，如果有一个入站 834 文件，其中包含一个数据无变更的订阅者，以及三个受抚养人（一个新增、一个变更、一个恢复），你将如何处理这些记录？

一种方法是在存储过程结束时写入 SQL 中的一系列表，然后让后续处理将这些数据移入目标环境。另一种方法是向原始调用编排返回一个 XML 文档，以便它可以按需继续处理事务。`图 8-2` 说明了围绕这些数据继续处理的几种潜在选项的流程。

![9781430266075_Fig08-02.jpg](img/9781430266075_Fig08-02.jpg)

**图 8-2.** 业务规则验证后处理的潜在选项

目标是确保以最少的代码量、最高效的方式完成任务。显然，在开始构建业务规则架构之前，你需要有一个策略。这在很大程度上取决于你内部数据的结构方式，以及业务需要如何处理各种实体。

### 从编排调用存储过程




调用存储过程是通过.NET 辅助类中的 C#方法完成的，并由业务流程引用。无需使用任何类型的适配器，因为适配器只会增加大多数解决方案的复杂性和开销。Listing 8-12 展示了调用存储过程、传入两个`XML`类型参数并返回错误消息的基本代码。

**Listing 8-12** — 从业务流程调用的 C#方法以执行存储过程

```
public void callBusinessRules(string historicalXML, string currentXML, out
 string strErrorDescription)
{
 currentXML = currentXML.Replace("encoding=\"utf-8\"", "");
 string connection =
  System.Configuration.ConfigurationManager.AppSettings["ConnectionStringKey"];
 string sproc = "Custom_834_Business_Rules";

SqlConnection sqlConnection = new SqlConnection(connection);
 sqlConnection.Open();
 SqlCommand sqlCommand = new SqlCommand(sproc, sqlConnection);
 sqlCommand.CommandType = CommandType.StoredProcedure;

SqlParameter parameterHistXML = new SqlParameter();
 parameterHistXML.Direction = ParameterDirection.Input;
 parameterHistXML.ParameterName = "@historical";
 parameterHistXML.SqlDbType = SqlDbType.Xml;
 parameterHistXML.Value = historicalXML;
 sqlCommand.Parameters.Add(parameterHistXML);

SqlParameter parameterCurrXML = new SqlParameter();
 parameterCurrXML.Direction = ParameterDirection.Input;
 parameterCurrXML.ParameterName = "@current";
 parameterCurrXML.SqlDbType = SqlDbType.Xml;
 parameterCurrXML.Value = currentXML;
 sqlCommand.Parameters.Add(parameterCurrXML);

SqlParameter parameterErrorDesc = new SqlParameter();
 parameterErrorDesc.Direction = ParameterDirection.Output;
 parameterErrorDesc.DbType = DbType.String;
 parameterErrorDesc.Size = -1;
 parameterErrorDesc.ParameterName = "@errorDescription";
 sqlCommand.Parameters.Add(parameterErrorDesc);

SqlDataReader reader = sqlCommand.ExecuteReader();

strErrorDescription =
  sqlCommand.Parameters["@errorDescription"].Value.ToString();

sqlConnection.Close();
}
```

## 结论

本章旨在通过一个示例，展示如何为常见的入站 834 实现，部署一个易于维护且高度可定制的业务规则管理方法。通过使用 SQL Server 存储过程并将所有规则存放在 SQL 中，这个规则引擎就变成了一个几乎任何开发人员（大多数开发人员都熟悉 T-SQL）都能开发和修改的工具。它还可以在不依赖编译或部署代码的情况下实时进行测试和更改。如果解决方案已部署到生产环境后需要更改规则，只需修改一个存储过程即可。与下一章将要介绍的、许多贸易伙伴通信所必需的高级出站 834 映射相比，一个高度可维护且易于使用的业务规则引擎将是一种解脱。

## 高级 834 映射——第 9 章

根据您集成的贸易伙伴以及集成的具体要求，您可能会发现交付一个完整功能的解决方案所需架构存在一些复杂性。其中一种非常常见但又难以构建的模式与出站 834 维护（或生效/对账）有关。这种模式要求出站 834 数据必须包含与特定订阅者/被抚养人相关的所有原始入站 834 信息，以及来自内部系统的所有更新信息。其复杂性在于，入站 834 数据通常不会完整地映射到组织内的后端系统。数据的某些方面与内部流程无关，并且通常没有地方可以存储。在这种情况下，必须存储原始的 834 数据，以便在后续出站数据发送时可以引用它。

Figure 9-1 给出了此架构的高层概览，本章将描述所使用的组件，其中最关键的组件是出站 834 映射。这个映射可能不同于您过去完成的任何映射。它支持多次查找并处理循环——这些功能传统上归属于业务流程或其他组件。通过在映射中处理这些功能，出站数据流可以依赖于一个简单的组件基础，并允许根据贸易伙伴的要求对数据进行分组和批处理。

![9781430266075_Fig09-01.jpg](img/9781430266075_Fig09-01.jpg)

Figure 9-1 — 数据流高层概览

## 入站组件

第 6 章、第 7 章和第 8 章已经详细介绍了入站处理的各种组件。这里关于架构唯一值得一提的是将`837 XML`写入数据库表。将单独拆分的 XML 文档写入表的目的是确保这些原始数据可以在出站映射中被引用和提取。在这种情况下，您需要为写入 XML 的行添加一个唯一标识符，以便可以轻松地从出站数据中进行交叉引用。例如，如果 SSN 是一个在所有记录中都可用的唯一标识符，您可以使用它。但更可能需要的是组策略号和成员号的组合，您需要从 XML 数据本身提取这些信息，以便将它们捕获到表中的单独字段中。在某些情况下，数据中可能没有任何唯一字段，您必须创建一个唯一标识符（GUID），并将其不仅存储在此查找/归档表中，还要存储在目标数据存储库中，以便在流程的出站部分发送并用于重新填充数据。

用于存放`834 XML`的入站数据表应类似于 Figure 9-2 所示。使用 C#和存储过程将此数据写入表的示例见 Listings 9-1 和 9-2。

![9781430266075_Fig09-02.jpg](img/9781430266075_Fig09-02.jpg)

Figure 9-2 — 入站 834 XML 查找表结构

**Listing 9-1** — 用于归档 834 XML 以便查找的存储过程

```
CREATE PROCEDURE ArchiveEDI
-- 你可以将 XML 作为 varchar 或 xml 类型传入。
-- 如果希望对字符串进行预处理，
-- 例如去除字符或执行字符串替换，
-- 则可能需要以字符串形式传入
@UniqueLookupId as uniqueidentifier,
@FileName as nvarchar(max),
@XML as nvarchar(max),

AS
BEGIN
 SET NOCOUNT ON;

-- 在此处执行 REPLACE 操作，可能针对命名空间、ns0:等。
 INSERT INTO [X834_Archived]
 (ID
 ,UniqueLookupID
 ,834_XML
 ,OriginalFileName
 ,CreateDate
 )
 VALUES
 (NEWID()
 ,@UniqueLookupID
 ,CAST(@XML as xml)
 ,@FileName
 ,GETDATE()
 )
END
```

**Listing 9-2** — 从业务流程/管道调用的 C#代码以调用存储过程

```
public void ArchiveEdi(string fileName, string xml, string uniqueLookupID)
{
 string strConnection =
  System.Configuration.ConfigurationManager.AppSettings["EDI.Database"];
 string sproc = "ArchiveEDI";

SqlConnection sqlConnection = new SqlConnection(strConnection);
 sqlConnection.Open();
 SqlCommand sqlCommand = new SqlCommand(sproc, sqlConnection);
 sqlCommand.CommandType = CommandType.StoredProcedure;

SqlParameter parameterID = new SqlParameter();
 parameterID.Direction = ParameterDirection.Input;
 parameterID.ParameterName = "@UniqueLookupId";
 parameterID.Value = new Guid(uniqueLookupID);
 sqlCommand.Parameters.Add(parameterUniqueLookupID);
```



### 代码示例与系统组件说明

`SqlParameter parameterFileName = new SqlParameter();`
`parameterFileName.Direction = ParameterDirection.Input;`
`parameterFileName.ParameterName = "@FileName";`
`parameterFileName.Value = fileName;`
`sqlCommand.Parameters.Add(parameterFileName);`

`SqlParameter parameterXML = new SqlParameter();`
`parameterXML.Direction = ParameterDirection.Input;`
`parameterXML.ParameterName = "@XML";`
`parameterXML.Value = xml;`
`sqlCommand.Parameters.Add(parameterXML);`

`sqlCommand.ExecuteNonQuery();`
`sqlConnection.Close();`

## 出站组件

此解决方案的出站组件包括：包含源注册信息数据（代表贵公司系统内存储的内部数据）的存储过程或文本文件；用于将内部数据映射到目标 834 架构并查询原始 834 入站存档数据的映射；以及标准的 BizTalk 项目（参与方配置、接收端口和发送端口等）。

## 源数据

源数据可以有多种形式，包括数据库结果集、平面文件和 XML 文件。理想情况是在将数据交付给 BizTalk 之前将其转换为 XML 格式。从数据库中提取 XML 格式的结果集已在第 3 章“解决方案：发送 837P 数据”中讨论过，并且是简单架构的关键组件。例如，如果您能以 XML 格式检索数据，通常可以在整个解决方案中省去业务流程。对于当前解决方案，我们从两个来源提取数据：一是表示出站注册数据的传入数据，二是包含其余必要 834 信息的原始入站 834 数据。虽然涉及两份文档和多次数据库调用，但无需业务流程。考虑到映射的复杂性，省去其他组件可以让您（开发者）将全部精力集中在映射上，而不是构建不必要的组件。

![image](img/sq.jpg) **注意** 一种从数据库提取 XML 数据并将其呈现为文件格式以便 BizTalk 拾取的常见方法是创建 SSIS 流程。该流程格式化数据，并将其写入 BizTalk 使用标准文件接收位置监听的目录下的文件中。

清单 9-3 展示了一个出站注册数据的示例，该数据代表源数据，可以来自文件投放或数据库的 XML 查询。此数据包含内部系统存储的与注册信息相关的所有信息，但并不包含出站 834 数据映射所需的全部信息。其余数据将来自原始存档的 834 数据（如上图 9-1 所示），并将通过 XML 中的`UniqueLookupID`（也可以是标准字段的组合，如 SSN、成员 ID、姓名等）进行查询。

**清单 9-3.** 出站注册数据示例

```
<Enrollments>
 <Enrollment>
  <TargetTradingPartnerID>{BizTalk 参与方中的目标方名称}
  </TargetTradingPartnerID>
  <Subscriber>
   <UniqueLookupID>{此处与图 9-1 中的内容匹配}</UniqueLookupID>
   <MemberID>1112223333</MemberID>
   <FirstName>张三</FirstName>
   <LastName>李四</LastName>
   <Dependents>
    <Dependent>
     <FirstName>小芳</FirstName>
     <LastName>王五</LastName>
  ...
```

## 映射

该映射由源数据架构和目标 834 XSD 组成，将包含两个 functoid。第一个是全局 C#内联脚本 functoid，第二个是 XSLT 内联脚本 functoid（有关这两个概念的详细信息，请参见第 4 章“映射数据”）。XSLT 逐行创建目标架构，并使用 C#检索数据、格式化数据，并确定目标数据值是来自源数据还是原始 834 查询数据。图 9-3 展示了该映射。

![9781430266075_Fig09-03.jpg](img/9781430266075_Fig09-03.jpg)

**图 9-3.** 包含所有 Functoid 的映射

XSLT 脚本 functoid 包含了此映射解决方案的大部分代码。对于需要映射到目标 834 中的节点，且数据存在于源数据架构（图 9-3 左侧的 Enrollments）中的节点，可以使用标准 XSLT 进行映射。对于源数据中不存在但必须在原始 834 存档 XML 中查询的节点，可以使用`$original834Enrollment`参数和内联 C#方法`GetNode`进行映射。清单 9-4 展示了使用源架构和原始 834 查询数据的示例 XSLT，用于映射 834 中的部分成员信息。清单 9-5 展示了`GetNode`方法，该方法允许传入源文档以及指向节点的特定 XPath，并返回字符串值（如果找到该节点）。

**清单 9-4.** 填充 834 中的成员信息

```
<xsl:element name ="TS834_2100A_Loop">
 <xsl:element name ="NM1_MemberName">
  <NM101_EntityIdentifierCode>
   <xsl:value-of select="userCSharp:GetNode(
    $original834Enrollment,'//*/*/*/*[local-
    name()=&quot;NM101_EntityIdentifierCode&quot;]')"/>
  </NM101_EntityIdentifierCode>
  <NM102_EntityTypeQualifier>
   <xsl:value-of select="userCSharp:GetNode(
    $original834Enrollment,'//*/*/*/*[local-
    name()=&quot;NM102_EntityTypeQualifier&quot;]')"/>
  </NM102_EntityTypeQualifier>
  <NM103_MemberLastName>
   <xsl:value-of select ="./*/*[local-name()='LastName']"/>
  </NM103_MemberLastName>
  <xsl:if test ="./*/*[local-name()='FirstName']">
   <NM104_MemberFirstName>
    <xsl:value-of select ="./*/*[local-name()='FirstName']"/>
   </NM104_MemberFirstName>
  </xsl:if>
```

**清单 9-5.** `GetNode`内联 C#函数

```
public string GetNode(string xml ,string xpath)
{
 string result ="";
 System.Xml.XmlDocument xmlDoc = new System.Xml.XmlDocument();
 xmlDoc.LoadXml(xml.Replace("ns0:", ""));
 System.Xml.XmlNode node;
 System.Xml.XmlElement root = xmlDoc.DocumentElement;
 node = root.SelectSingleNode(path);

if (node!=null)
 {
  result = node.InnerXml;
 }

return result;
}
```

清单 9-4 使用了`$original834Enrollment`参数，该参数通过清单 9-6 所示的代码在内联 XSLT 中填充。它使用 BizTalk 辅助程序集中的 C#方法（而非内联 C#）来执行此操作，因为这是一个数据库查询操作。从内联 XSLT 引用.NET 程序集方法需要两个额外步骤：首先，创建一个 XML 文档（在 Visual Studio 文件中引用），该文档是一个扩展对象，用于告知 XSLT 程序集的位置（清单 9-7 展示了示例）。然后，必须在映射属性的“自定义扩展 XML”属性中引用此 XML 文件，如图 9-4 所示。

**清单 9-6.** 在 XSLT 中检索原始 834 XML



```xml
<xsl:variable name="original834Enrollment"
xmlns:CompanyNS="http://companyname.com/xslt/extensions"
select="CompanyNS:getEdiMessage($lookup,'Data Source=MDB;Initial Catalog=CompanyLookup;User Id=BTService;
Password=123pass')" />
```

![image](img/sq.jpg) **注意**   `代码清单 9-7`中的`PublicKeyToken`应与程序集上的密钥一致。你可以从全局程序集缓存（GAC）的属性中获取此值。

***代码清单 9-7*.**  自定义扩展 XML

```
（用于引用外部程序集）
<ExtensionObjects>
 <ExtensionObject Namespace="http://companyname.com/xslt/extensions"
  AssemblyName="Company.BizTalk.Utilities, Version=1.0.0.0, Culture=neutral,
  PublicKeyToken=eeee12345678b123" ClassName="Company.BizTalk.Utilities.Helper"
 />
</ExtensionObjects>
```

![9781430266075_Fig09-04.jpg](img/9781430266075_Fig09-04.jpg)

图 9-4. 引用自定义扩展 XML

![image](img/sq.jpg) **注意**   点击映射图面上的任意空白区域，即可访问可设置`Customer Extension XML`属性的属性面板。

外部程序集中用于对 834 XML 进行原始查找的 C# 代码如代码清单 9-8 所示。

***代码清单 9-8*.**  外部程序集 XML 查找

```
public static string GetEDIMessage(string uniqueLookupID)
{
 string result = string.Empty;
 string sproc = "GetOriginal834";
 string connectionString = //从配置文件或其他位置获取

using (SqlConnection connection = new SqlConnection(connectionString))
 {
  using (SqlCommand cmd = connection.CreateCommand())
  {
   cmd.CommandText = sproc;
   cmd.CommandType = CommandType.StoredProcedure;
   connection.Open();

SqlParameter paramReferenceNumber = new SqlParameter();
   paramReferenceNumber.ParameterName = "@UniqueLookupID";
   paramReferenceNumber.Direction = ParameterDirection.Input;
   paramReferenceNumber.Value = uniqueLookupID;
   cmd.Parameters.Add(paramReferenceNumber);
   var scalar = cmd.ExecuteScalar();
   result = scalar as string;
  }
 }
 return result;
}
```

## 端口/参与方配置/其他

可以创建一个不使用业务流程的出站 834 解决方案，仅依赖端口、管道和映射。只要源数据以文件投放（或类似）格式作为 XML 提供，本章概述的解决方案即可采用此方法。在此情况下，由一个接收端口/位置来拾取 XML，并配合一个将源 XML 转换为 EDI 834 文档的映射。在 BizTalk 中配置贸易合作伙伴协议和参与方设置，以及发送端口和筛选器，将决定数据的路由和处理方式。第 10 章和第 11 章展示了多个路由出站数据的示例。

## 结论

本解决方案概述了一个复杂的架构需求：在不使用业务流程的情况下，利用已归档的历史数据和源数据创建目标 834 文档。处理此场景所需的高级映射需要提前规划，并严重依赖 XSLT，同时需要与 C# 内联脚本和外部 C# 程序集集成，但这为开发提供了极大的自由度。在处理 834 数据的接收和发送时，能够使用这些高级映射技术将会非常有用。接下来的两章将重点介绍发送此数据的模式，你可以确定如何最好地将映射集成到这些解决方案中。

## 解决方案：发送 834 数据

你已经了解了发送和接收 837 数据（第 2 章和第 3 章），以及接收 834 数据（第 6 章）。这里还需要介绍几个额外的概念，最值得注意的是角色链接的使用。本章的解决方案将演示如何在接收端口上接收平面文件数据，将该数据映射到出站 834 文档，并使用角色链接发送到特定贸易合作伙伴。你将探讨可用的选项：如何使用适配器从 SFTP 服务器提取数据，如何构建要映射的源数据结构，以及如何配置角色链接以允许从业务流程内动态发送到任意数量的贸易合作伙伴。本解决方案的架构概览如图 10-1 所示。

![9781430266075_Fig10-01.jpg](img/9781430266075_Fig10-01.jpg)

图 10-1. 出站 834 解决方案概览

## Visual Studio 解决方案

正如之前基于解决方案的章节所讨论的，命名空间和项目结构对于项目的成功至关重要，因此务必在开始时花时间思考所有必需的组件，以及如何最好地命名和组织它们。在开发周期后期尝试更改命名空间和项目组织，对于 BizTalk 来说尤其令人沮丧，因为组件众多且测试复杂。对于此解决方案，将使用以下 Visual Studio 项目和命名空间：

*   解决方案名称：`Company.BizTalk`。你可以使用与第 6 章“解决方案：接收 834 数据”中相同的解决方案。
*   架构。此解决方案中将使用两个架构，如下所示。此项目名称为`Company.BizTalk.Schemas.X834`。你可以在此处重用第 6 章中的项目，只需包含额外的架构即可。
    *   834 架构。这是将被映射并发送出去的目标架构。
    *   源架构。此架构表示注册数据的内部表示形式。
*   映射。映射项目将包含一个映射，其逻辑用于从源数据创建 834，命名空间为`Company.BizTalk.Maps.X834`。

### 架构项目

此项目需要两个架构。第一个是 BizTalk 自带的 834 架构，第二个是与表示数据内部格式的源数据相匹配的架构。

为了能够定义源数据的架构，你需要从头开始创建，或使用平面文件架构向导。平面文件架构向导是一个出色的工具，它允许你从源数据快速生成有效的架构（当然，这假设你有一个生成平面文件的源系统）。使用它有一些技巧，并且很可能需要多次尝试和一些手动清理，才能使其在项目中就绪，但对于复杂的平面文件类型，它必将在架构创建过程中为你节省时间。使用平面文件架构向导的一些关键提示包括：



#### 向导入门

-   若要打开向导，请在项目中添加一个新项。您会看到该向导被列为一个项选项。
-   您需要有一个有效的平面文件实例作为指向目标，以便向导生成实例。请确保选择一个包含足够数据的示例实例，以确保所有可能的格式组合都能得到体现（例如包含空值的列、存在父记录和子记录等）。
-   向导的最终输出通常是两个或更多的架构；其中一个会引用另一个。理想情况下，您会有一个代表源数据的单一架构，因此如果您有耐心手动将其转换为单一架构，您将在映射过程中省时省力。
-   如果您已有与新源数据格式相似的平面文件架构，那么您应该从复制并修改该架构开始，而不是使用向导。例如，如果您有一个以逗号分隔、每行记录用回车符分隔的平面文件数据架构，而您的新源架构使用竖线作为分隔符并增加了若干列，那么修改现有架构的副本将比使用向导从头操作更快捷。

### 映射项目

对于出站流程，您将拥有一个单独的映射，用于将源数据映射到目标 834 结构。映射的详细信息请参见第 4 章“数据映射”，而针对 834 映射的高级概念则在第 9 章“高级 834 映射”中说明。

映射项目的结构应如下所示：

-   在 Visual Studio 中创建/重用名为 `Company.BizTalk.Maps.X834` 的新项目。
-   添加对本章前面刚刚创建的架构项目的引用。

### .NET 帮助库项目

对于从映射或业务流程中执行的任何数据库交互，您都需要一个 C# 程序集。一般来说，除非有非常具体的要求（例如基于定时轮询），否则应避免使用 SQL 适配器与数据库通信。适配器会给解决方案增加很多不必要的负担，而通过使用 C# 和程序集进行通信则能保持简单、易于修改和维护。有关 .NET 库帮助类的详细讨论，请参见第 2 章“解决方案：接收 837P 数据”。在本演示中，该库用于在映射中进行查找以及将数据归档到数据库（具体步骤在第 2 章中有完整概述）。它还可用于确定当事方的名称，以便业务流程能够使用角色链接发送数据。

### 业务流程项目

业务流程中处理出站 834 的流程如下面的项目符号列表所示（图 10-2 展示了完整的业务流程）。本节还提供了每个形状背后的详细说明。

![9781430266075_Fig10-02.jpg](img/9781430266075_Fig10-02.jpg)

图 10-2. 业务流程

-   登记数据的内部表示通过文件投放发布，业务流程会将其拾起。该登记可能面向任何贸易合作伙伴，而接收文档的贸易合作伙伴的标识包含在数据本身中。在业务流程结束时，将使用这些数据将出站消息与特定的角色链接和当事方关联。
-   数据将被映射为 834 EDI 格式，进行归档，并通过角色链接发送到适当的目标。

#### `Receive_834` 形状

这是实例化业务流程的初始形状。当平面文件到达端口时，业务流程将被激活（将该形状的 `Activate` 属性设置为 `True`）。创建一个名为 `msgSource` 的消息，并将其类型设置为架构项目中定义的源平面文件架构。

#### `Init_Vars` 形状

此形状中的代码包含多个查找操作，并将多个变量设置为已提升以供使用的入站文件中的值。这些查找用于确定设置角色链接的相应出站当事方，以及在必要时覆盖 `GS02` 的字段。代码及注释如代码清单 10-1 所示。

***代码清单 10-1***. `Init_Vars` 表达式形状代码

```
// 这些字段在此处设置，以便可以轻松写入数据库
strType = "834 Outbound";
strTradingPartnerID = msgSource.RecordEnvelope.Line.CustomerID;
strReceivedFileName = msgSource(FILE.ReceivedFileName);
strLocationCode = msgSource.RecordEnvelope.Line.AddressCode;

// 现在获取公共位置代码 – 这是一个简单的数据库查找，
// 使用帮助库中的方法。
strLocationCode =
objHelper.LookupCustomerLocationCode(strTradingPartnerID,strLocationCode);

// 获取当事方名称，以便设置角色链接。这是另一个
// 使用帮助程序集中的方法进行的简单查找。
strPartyName =
objHelper.LookupCustomerInfo("vchPartyName","ST",strLocationCode);

// 获取 GS02，以备需要覆盖时使用。又是一个查找操作。
strGS02 =
objHelper.LookupCustomerInfo("vchGS02","ST",strLocationCode);
```

请务必查看有关如何使用 `Init_Vars` 形状从配置文件中读取数据的附加说明，如第 2 章所述。

#### `Map_Source_to_834` 形状

此形状引用了本章前面在映射项目中创建的映射。输入是 `msgSource`，输出可以放入名为 `msgEDI834` 的消息中（并且应为 834 架构类型）。

#### `Archive` 形状

这基本上与第 2 章中概述的归档流程相同。该形状内的代码仅获取一个 XML 文档和一些附加参数（如文档类型、当事方名称等），并将其传递给帮助程序集中的方法，该方法再将信息写入 SQL 表。

#### `Set_RoleLink` 形状

由于每个出站登记数据结构都被传递到此业务流程，因此业务流程必须确定接收方是谁。例如，假设有十个接收到登记数据的贸易合作伙伴，它们位于不同的 FTP 站点，拥有不同的信封信息。如果不使用角色链接，仅为了发送数据，业务流程逻辑就需要十个不同的端口，更不用说确定信封设置和关联的当事方了。使用角色链接可以让业务流程拥有一个出站端口，并利用已配置的角色链接和当事方设置中的设置，将数据分发到正确的目标当事方。

此形状的代码如下所示：

```
RoleLink_Send834(Microsoft.XLANGs.BaseTypes.DestinationParty) =
new Microsoft.XLANGs.BaseTypes.Party(strPartyName,"OrganizationName");
```

这将设置目标当事方的值（该值将与稍后在 BizTalk 管理控制台中配置的、要使用的角色链接名称匹配），用于发送数据。为了使其正常工作，您需要采取以下步骤配置角色链接。该角色链接的行为和外观将与发送端口非常相似。

1. 在业务流程的端口图面上，右键单击并选择“新建角色链接”。在弹出的向导中，执行以下操作：
    1. 设置名称 – 对于本演示，可以设置为 `RoleLink_Send834`。
    2. 创建新的角色链接类型。名称可以是 `PortType_Send_EDI834`。
    3. 将角色链接设置为“提供方”。
    4. 在提供方角色链接中创建一个端口类型，该端口类型设置为 `Send_EDI834` 端口类型，具有单向通信和公共访问权限。
2. 在业务流程的业务流程视图中创建一个新的角色链接类型，并将其链接到上一步中创建的角色链接“端口”。

#### `Send_EDI` 形状



该形状需要被设置为由映射创建的出站消息（834 EDI），并连接到角色链接上的提供者类型。消息类型应与提供者角色链接中的出站端口类型匹配。

### 管道项目

最终需要的项目是使用 BizTalk 自带的平面文件拆解器组件的简单自定义平面文件管道。在接收端口上使用此管道将允许入站源文档从平面文件格式转换为 XML。图 10-3 展示了此管道。创建该管道的步骤如下：

- 新建一个名为`Company.BizTalk.Outbound.Pipelines.X834`的项目。
- 向此项目添加一个新的接收管道。
- 在管道 GUI 界面中，将一个`Flat File Disassembler`组件拖放到拆解阶段。
- 在拆解器组件的属性中，将“文档架构”属性设置为之前在本项目中创建的`Company.BizTalk.Schemas.X834`架构（你可能需要部署架构 DLL 才能访问该架构）。

![9781430266075_Fig10-03.jpg](img/9781430266075_Fig10-03.jpg)

图 10-3. 平面文件管道与拆解器组件

### 设置 BizTalk 组件

对于此解决方案，您需要设置接收端口和接收位置、绑定业务流程，并配置角色链接设置。

在配置这些组件之前，您需要将 Visual Studio 程序集部署到 BizTalk 应用程序。第 2 章中概述了相关步骤。

#### 文件接收端口

此解决方案的输入是一个简单的文件接收端口。一个平面文件将通过文件投放到达，并被业务流程拾取。与此端口关联的接收位置需要关联本章前面创建的管道，以便能够处理该平面文件。

- 新建一个接收端口和接收位置组合，两者都命名为`Company.BizTalk.Receive.Enrollment.FlatFile`。
- 将类型设置为`File`，并将其指向将存放平面文件的目录。
- 将接收管道设置为`Company.BizTalk.Outbound.Pipelines.X834`。

#### SFTP 发送端口

每个贸易合作伙伴可以通过其要求的任何协议接收数据。在此例中，您将配置一个 SFTP 发送端口。此端口将与 BizTalk 参与方关联，并通过您即将配置的角色链接从业务流程触发。每个贸易合作伙伴将创建一个发送端口。为了演示角色链接，将设置两个贸易合作伙伴，因此需要为此演示配置两个发送端口。

- 创建两个新的发送端口，命名为`Company.BizTalk.Send.TradingPartner_A`和`Company.BizTalk.Send.TradingPartner_B`。
- 将类型设置为`SFTP`。配置 SFTP 适配器的详细信息请参见第 5 章。
- 将发送管道设置为`EdiSend`。

![image](img/sq.jpg) **注意** 单个发送端口可用于发送多种 EDI 交易类型。您正在为 834 配置这些端口，但如果您需要传送更多交易类型（例如，837），您无需配置新的端口——除非实际交付给不同文档类型的物理位置不同。

#### 参与方设置

在上一章中，您查看了配置 BizTalk 参与方和入站数据协议的基本设置。您可以重用这些设置，也可以配置全新的贸易合作伙伴。主组织可以保持不变。您需要的基本配置如下（图 10-4 展示了参与方和协议的高级摘要）：

- 三个贸易合作伙伴：一个代表主组织（您的公司），另外两个分别代表接收 834 EDI 文档的目标组织。
- 两个协议，每个目标组织一个。
- 在协议中，需要配置的关键信息如下：
    - 必须在入站和出站设置的“标识符”选项卡上进行配置。
    - 出站设置（主公司 ![image](img/arrow.jpg) 贸易合作伙伴）中的“发送端口”选项卡必须引用本章前面配置的 SFTP 发送端口。请确保您设置的发送端口与您正在为其配置协议的参与方相对应。
    - “信封”选项卡必须包含为 834 交易类型配置的信息。
        - 交易类型应为`834-Benefit Enrollment and Maintenance`。
        - 版本设置为`00401`（与您的正确版本匹配）。
        - 目标命名空间应为`http://schemas.microsoft.com/BizTalk/EDI/X12/2006`。
        - `GS1`应为`BE-Benefit Enrollment and Maintenance (834)`。
        - `GS2`到`GS7`应根据您的贸易合作伙伴的要求设置（请参考贸易合作伙伴实施指南或他们的示例 834 实例）。
        - `GS8`应为`004010`（对于 5010 版本则为`005010`，您需要匹配正确的版本）。

![image](img/sq.jpg) **注意** 角色链接与参与方协同工作，并且与参与方在协议中关联的任何发送端口（并对应于正在发送的数据类型）将用于发送实际文件。

![9781430266075_Fig10-04.jpg](img/9781430266075_Fig10-04.jpg)

图 10-4. 参与方与协议

### 配置角色链接

此解决方案的最后一步是设置和配置角色链接。业务流程被设置为拾取可以以 834 格式交付给任何贸易合作伙伴的注册数据。出于演示目的，已配置了两个贸易合作伙伴，但在实际场景中，您可能需要设置数十个接收 834 交易类型的贸易合作伙伴。对于每个贸易合作伙伴，您需要：

- 配置一个 BizTalk 参与方并创建一个新协议（这是配置信封和其他特定于贸易合作伙伴信息的地方）。
- 设置一个发送端口。一个发送端口可用于发送多种 EDI 文档类型（834、837 等），但每个贸易合作伙伴需要有自己的专用发送端口。
- 设置一个角色链接。这使得业务流程能够动态发送到适当的目标参与方。

要设置角色链接，请执行以下步骤：

- 打开 BizTalk 管理控制台，单击`Company.BizTalk`应用程序中的“角色链接”。
- 在右侧窗格中，双击“提供者”选项（这代表将要接收数据的参与方）。
- 单击“登记”按钮。在打开的窗口中，选择您将为其配置角色链接的贸易合作伙伴。您将为每个接收 834 文档的贸易合作伙伴登记一个角色链接。单击“确定”保存设置。图 10-5 显示了此窗口中的设置。

![9781430266075_Fig10-05.jpg](img/9781430266075_Fig10-05.jpg)

图 10-5. 为角色链接配置登记参与方

- 返回主窗口，双击每个参与方以绑定它们。
- 在打开的绑定窗口中，选择要与业务流程端口操作关联的发送端口。此发送端口应对该贸易合作伙伴是唯一的（尽管它可用于多种文档类型）。图 10-6 显示了贸易合作伙伴的此绑定。

![9781430266075_Fig10-06.jpg](img/9781430266075_Fig10-06.jpg)

图 10-6. 将参与方绑定到角色



一旦角色链接完全配置完成，编排就能够利用它们。

编排使用参与方名称绑定到角色链接。例如，如果角色链接在绑定后显示“Trading Partner A”作为参与方名称，则编排必须使用此名称来引用它。因此，在您本章前面创建的编排的`Set_RoleLink`形状中，代码将为：

```
RoleLink_Send834(Microsoft.XLANGs.BaseTypes.DestinationParty) =
new Microsoft.XLANGs.BaseTypes.Party("Trading Partner A","OrganizationName");
```

### 启用并运行解决方案

为了使此解决方案能够工作，必须启用接收位置，启动发送端口，并且编排必须正在运行。您需要重启 BizTalk 主机实例，以确保所有最新的配置和组件都已加载到内存中。

### 总结

本章涵盖了使用一些高级 BizTalk 概念开发 BizTalk EDI 解决方案的关键方面。您可能会发现，您的特定实现的要求与本解决方案中概述的具体模式有所不同，但您现在应该有足够的信息来构建一个高效且高度可维护的出站解决方案。下一章将讨论相同的出站 834 流程，但会移除所有高级组件。这将使您能够比较各种开发风格以及不同架构所需的组件。

## 解决方案：简化版 834 发送 - 第 11 章

上一章概述了一个包含多个组件（编排、角色链接等）和步骤的出站 834 解决方案。现在您将看到一个仅使用架构、端口、映射和参与方配置的解决方案。此解决方案的架构概览如图[11-1]所示。

![9781430266075_Fig11-01.jpg](img/9781430266075_Fig11-01.jpg)

[图 11-1] 简化版出站 834 解决方案概览。

> **注意** 本章建立在前几章基于解决方案的概念之上，并假定您已掌握已概述的基础概念和最佳实践。

## Visual Studio 解决方案

对于此解决方案，将使用以下 Visual Studio 项目和命名空间：

- **解决方案名称**: `Company.BizTalk`。您可以使用之前章节中用于 834 项目的同一解决方案，也可以创建一个新的。
- **架构** (`Company.BizTalk.Schemas.X834`): 此解决方案将使用两个架构，具体如下。
    - **834 架构**: 这是要映射并发送出去的目标架构。
    - **源架构**: 此架构表示登记数据的内部表示。
- **映射** (`Company.BizTalk.Maps.X834`): 映射项目将包含一个单一的映射，其中包含从源数据创建 834 的逻辑。

### 架构项目

此项目需要两个架构。第一个是 BizTalk 附带的 834 架构，第二个是表示登记数据内部格式的架构。在此解决方案中，它将是一个放置在文件丢入位置的 XML 文档。在现实场景中，此 XML 可能由 SSIS 流程或其他类似流程生成。

### 映射项目

您将为出站流程设置一个单一的映射，该映射将源数据映射到目标 834 结构。映射的详细信息在[第 4 章]“数据映射”中给出，而 834 映射的高级概念在[第 9 章]“高级 834 映射”中概述。

映射项目结构应如下：

- 在 Visual Studio 中创建一个名为`Demo.BizTalk.Maps.X834`的新项目。
- 添加对您已创建的架构项目的引用。

### 设置 BizTalk 组件

对于此解决方案，您需要设置接收端口和接收位置，并配置一个发送端口来订阅此接收端口。

在配置这些组件之前，您需要将 Visual Studio 程序集部署到 BizTalk 应用程序。相关步骤在[第 2 章]“解决方案：接收 837P 数据”中概述。

#### 文件接收端口

此解决方案的输入是一个简单的文件接收端口。此端口将拾取一个 XML 文档。

- 创建一个新的接收端口和接收位置组合，两者均命名为`Company.BizTalk.Receive.Enrollment.XML`。
- 将类型设置为`File`，并将其指向 XML 将被放置的目录。
- 将接收管道设置为默认的`XMLReceive`。

#### 文件发送端口

此端口将很快与 BizTalk 参与方关联，它将订阅到达您刚配置的接收端口的所有数据，并映射和传递数据。请执行以下步骤：

- 创建一个名为`Company.BizTalk.Send.X834`的发送端口。
- 将类型设置为`File`。
- 将发送管道设置为`EdiSend`。
- 在“筛选器”选项卡上，将筛选条件设置为`BTS.ReceivePortName == [您刚配置的接收端口名称，即 Company.BizTalk.Receive.Enrollment.XML]`。
- 在“出站映射”选项卡上，选择您刚部署的映射（`Demo.BizTalk.Maps.X834`）。

> **注意** 您可以向一个发送端口添加多个映射，这将允许您重用它来发送各种出站文档类型。当您有多个映射时，BizTalk 将遍历每个映射，以查看发送端口刚接收到的文档是否与映射中的任何源文档架构匹配。它将使用它找到的第一个与此源架构匹配的映射。

#### 参与方设置

您可以重用在前几章中创建的大部分参与方设置。所需的组件如下：

- **两个贸易合作伙伴**: 一个代表本地组织（您的公司），另一个代表接收 834 EDI 文档的目标组织。
- **一个协议**: 同样，如果您已从本书早期的解决方案中配置了一个协议，您可以重用它——只需扩展它以处理 834 即可。
- 在协议中，需要配置的关键信息如下：
    - **标识符**选项卡: 必须在入站和出站设置上都进行设置。
    - **发送端口**选项卡 (出站设置, 公司 -> 贸易合作伙伴): 必须引用本章前面配置的发送端口。
    - **信封**选项卡: 必须配置 834 交易类型的信息。
        - **交易类型**应设置为`834-Benefit Enrollment and Maintenance`。
        - **版本**设置为`00401`或`00501`（匹配您的正确版本）。
        - **目标命名空间**应为`http://schemas.microsoft.com/BizTalk/EDI/X12/2006`
        - `GS1`应为`BE-Benefit Enrollment and Maintenance (834)`
        - `GS2`到`GS7`应根据您的贸易合作伙伴的要求进行设置（请参阅贸易合作伙伴实施指南或他们提供的示例 834 实例）
        - `GS8`应为`004010`（对于 5010 版则为`005010`，您需要匹配正确的版本）。

### 启用并运行解决方案

为了使此解决方案工作，必须启用接收位置和发送端口。您需要重启 BizTalk 主机实例，以确保所有最新的配置和组件都已加载到内存中。

### 总结



# 排版的 Markdown 文档

您刚刚配置并部署了最简单的出站 EDI 解决方案。理解实现过程中所需的核心组件至关重要。在构建解决方案时，始终要思考最简单的流程，然后根据您的具体实现需求，添加额外的架构组件。现在您已经看到了各种复杂（需要多个 BizTalk 组件）和简单的解决方案。您应该已经具备了开发可能遇到的任何医疗保健 EDI 解决方案所需的工具和技能。

# 索引

![图片](img/square1.jpg) A

- 接受任意 SSH 服务器主机密钥
- 确认回执

- 高级 834 映射
    - 数据流高级概览
    - 入站组件
        - 调用存储过程
        - 全局唯一标识符
        - 入站 834 XML 查找表结构
        - 无关数据
    - 出站 834 维护
    - 出站组件
        - 调用存储过程
        - 自定义扩展 XML
        - 外部程序集 XML 查找
        - 内联 C# 函数的 GetNode 函数
        - 全局 C# 内联脚本处理函数
        - 映射复杂度
        - 成员信息 834
        - XSLT 中的原始 834 XML
        - 端口/参与方配置
        - 示例出站注册数据
        - XSLT 内联脚本处理函数

- 架构模式
    - 837 格式
    - 福利注册与维护
    - 接收入站数据
        - 确认回执
        - 业务规则
        - 通过 AS2 传输的数据
        - 映射的其他格式
        - 编排
        - 通过 FTP 传输的 PGP 加密数据
        - 管道开发
        - 专有平面文件格式
        - SQL Server 数据库
        - 通过 SFTP 传输
    - 发送出站 837P 文件
        - 批处理数据
        - 通过 FTP 传输的加密数据
        - 入站数据
        - 内部平面文件格式
        - SQL Server
        - 通过 SFTP 传输的未加密数据

- AS2 通信
    - 协议与参与方设置
        - 确认回执选项卡
        - 其他属性
        - 标识符选项卡
        - 验证选项卡
    - 证书
    - 通用 MDN 发送端口（异步消息）
    - IIS 和 BizTalk HTTP 接收位置
    - 测试

![图片](img/square1.jpg) B, C, D

- BizTalk 组件
    - 部署程序集
    - 启用和运行
    - 文件接收端口




文件发送端口

业务流程绑定

参与方与协议

SFTP 发送端口

SQL 接收端口

BizTalk 规则引擎 (BRE)

执行结果

业务流程

概述

SQL 存储过程 (*参见* SQL 存储过程)

![image](img/square1.jpg)E

加密数据。*参见* 文件传输协议 (FTP)

![image](img/square1.jpg)F，G，H

文件传输协议 (FTP)

适配器设置

管道和管道组件

可配置参数

接收管道

发送管道

发送端口

功能确认

Functoid

![image](img/square1.jpg)I、J、K、L

入站 834 数据

模型

业务流程项目 (*参见* 业务流程)

单一架构

解决方案概述

Visual Studio 解决方案

BizTalk 组件

帮助程序库

业务流程

管道组件

架构项目

入站 837P 数据。*参见* 接收 837P 文档

![image](img/square1.jpg)M

映射数据

入站 837

外部 XSLT 文件

全局内联 C# 脚本 Functoid

内联 C# 方法

多个映射（单一映射情况）

SHOP 和单个 834 文件

步骤

不支持且不可接受的映射

出站 837

格式化日期

HI 记录（内联 XSLT）

HL 层次结构 (Functoid)

服务行（内联 XSLT 调用模板）

步骤

技术

![image](img/square1.jpg)N

.NET 代码和程序集

![image](img/square1.jpg)O

业务流程

Archive_Data 形状

BizTalk 开发人员

call_Biz_Rule 形状

call_oracle 形状

自定义业务

历史信息

Init_Vars 表达式形状代码

Receive_834 形状

Receive_837P 形状

形状设置变量

变体

发送 837 数据

归档形状

Init_Vars 形状

Map_Source_to_834 形状

业务流程



```markdown

Receive_834 形状

Send_EDI 形状

Set_RoleLink 形状

出站 834 解决方案。*另请参阅* 发送 837 数据

架构概述

BizTalk 组件

启用和运行

文件接收端口

文件发送端口

参与方设置

Visual Studio

映射项目

项目和命名空间

架构项目

出站 837P 数据

BizTalk 组件

启用和运行

文件接收端口

文件发送端口

参与方和协议

SFTP 发送端口

SQL 接收端口

概述

Visual Studio 解决方案

映射项目结构

项目和命名空间

架构项目

![image](img/square1.jpg)P, Q

管道组件

EDI.Archive

EDIArchive.btp

EDI.Archive 管道图

EDI.Disassembler

健壮的错误防护

StreamOnReadEvent 方法

项目

split834

create834 方法

自定义反汇编方法

数据，指标计数

反汇编方法

SQL 代码，指标

![image](img/square1.jpg)R

接收 837P 文档

BizTalk 组件

部署程序集

启用和运行

业务流程

参与方设置和协议

文件接收端口

文件发送端口

概述

Visual Studio 解决方案 (*另请参阅* 入站 837P 数据)

接收 834 数据。*请参阅* 入站 834 数据

![image](img/square1.jpg)S

安全文件传输协议 (SFTP)

Blogical CodePlex

获取后属性

错误阈值属性

主机属性

密码

端口

远程文件名属性

远程路径

调度属性

跟踪

用户名

文件传输协议 (*请参阅* 文件传输协议 (FTP))

原生适配器

AcceptAnySSHServerHostKey

ConnectionLimit

FolderPath

密码

PollingInterval 和单位

接收适配器属性

TargetFileName 属性

用户名

发送 837 数据。*另请参阅* 出站 837P 数据

架构概述

BizTalk 组件

启用和运行

文件接收端口

参与方和协议

角色链接配置

SFTP 发送端口

Visual Studio (*另请参阅* 业务流程，发送 837 数据)

映射项目

.NET 帮助库项目

管道项目

项目和命名空间

架构项目

SQL 存储过程

当前 834 数据

确定新增、变更、删除、终止等

框架

历史数据

业务流程

结构

测试

![image](img/square1.jpg)T

TargetFileName 属性

技术确认

![image](img/square1.jpg)U

唯一标识符 (GUID)

![image](img/square1.jpg)V, W

Visual Studio 解决方案

帮助库

映射项目结构

业务流程

管道组件

项目和命名空间

架构项目

入站 837P 数据

映射项目

.NET 帮助库

业务流程项目

Archive_Data 形状

Init_Vars 形状

receive_837P 形状

形状设置变量

变量

管道项目

项目和命名空间

架构项目

ECSIF 平面文件架构结构

实现

步骤

![image](img/square1.jpg)X, Y, Z

XSLT 内部和外部文件

```