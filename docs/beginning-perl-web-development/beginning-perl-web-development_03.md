# Net:: 工具

程序员用 Perl 能做的事情总是让我惊叹不已。网络编程领域也不例外。当然，完全可以用 Perl 深入底层，编写自己的网络服务器和客户端。我觉得这相当有趣，这大概也能说明我的性格。然而，有时我更看重的是完成工作本身，而不是编写底层客户端/服务器代码的过程。说实话，大部分时候都是如此。

在处理简单邮件传输协议（SMTP）、域名系统（DNS）、邮局协议版本 3（POP3）、Internet 控制消息协议（ICMP）、轻型目录访问协议（LDAP）以及其他网络协议时，没有必要重新发明轮子。本章将介绍 Perl 程序员可以用来处理各种 Internet 协议（HTTP 除外）的一些工具：用于处理电子邮件的 POP3 和 SMTP、DNS 以及用于 ping 的 ICMP。这些只是众多可用的 `Net::` 模块中的一小部分。

例如，其他 `Net::` 模块允许你查询 LDAP 目录（并与微软的 Active Directory 互操作）、查询域名的 whois 数据库、处理 FTP 等等。CPAN 上的 `libnet` 工具（`http://search.cpan.org/~/libnet-1.19/`）提供了其中一些工具的列表。

#### 使用 Net::POP3 检查电子邮件

POP3（由 RFC 1939 定义）是一种用于检查电子邮件的流行协议。它用于从服务器检索电子邮件，通常是在 Internet 服务提供商处，电子邮件在那里被存储或排队等候。当你检查电子邮件时，用户名和密码被发送到服务器，服务器会发回一份邮件列表，以及可选的邮件内容本身。POP3 不是发送电子邮件的协议，那是 SMTP 的职责。POP3 仅用于检索存储在 POP3 服务器上的电子邮件。

`Net::POP3` 模块是使用 POP3 协议检查电子邮件的主要模块。然而，秉承 Perl 的传统，有多个可用的包可以处理电子邮件。其中一个包是 `Mail::Box`，我将在讨论完 `Net::POP3` 之后介绍它。

`Net::POP3` 模块在许多 Linux 发行版中可用，也可以从你喜欢的 CPAN 镜像获得。与其他模块一样，`use` 语句是将 `Net::POP3` 命名空间导入 Perl 程序的最佳方式：

```
use Net::POP3;
```

##### 创建 POP3 对象

类似于处理 LWP 模块（如上一章所述）时遇到的浏览器对象，`Net::POP3` 模块通过创建 POP3 对象来工作。你通过调用 `new()` 方法来创建此对象。`new()` 方法返回一个指向新创建对象的引用，你很可能将其存储在一个标量变量中。示例如下：

```
use Net::POP3;
$pop3conn = Net::POP3->new('mail.example.com');
```

在调用 `new()` 方法时，示例中提供的主机（`mail.example.com`）并非必需。如果在调用 `new()` 方法时没有设置主机，则必须在 `Net::Config` 的 `POP3_Hosts` 参数中配置。但是，如示例所示，你几乎总是在程序中定义它。

自然，你可以将主机存储在自己的变量中。通常的做法是在程序开始时存储主机变量，或者从外部源获取它。例如，你可能将主机存储在一个名为 `$pophost` 的标量变量中。然后像这样调用 `new()`：

```
$pop3conn = Net::POP3->new($pophost);
```

有时，邮件服务器存储在一个环境变量中。它可能被命名为 `MAIL_SERVER` 或 `POP3_SERVER`。环境变量的名称取决于你的系统，没有固定的标准。使用 Shell 命令 `printenv` 或 `export` 来查看你的环境变量。或者，你可以通过以下代码（在第 4 章中介绍）在 Perl 程序中遍历环境变量：

```
foreach $key (keys %ENV) {
    print "Environment key $key is $ENV{$key}\n";
}
```

以下是一个示例，假设环境变量为 `POP3_SERVER`，它基于环境变量为调用 `new()` 方法设置 POP3 主机：

```
$pop3conn = Net::POP3->new($ENV{POP3_SERVER});
```

主机也可以是 POP3 主机数组。如果提供了一个数组或主机列表，程序将依次尝试每个主机。这种情况并不常见。通常，邮件假脱机存储在一台服务器上，如果有多个服务器，会自动选择正确的那个。

在接下来的讨论中，我将使用变量 `$pop3conn` 来指代此处创建的 `Net::POP3` 连接对象。

##### 设置和获取其他 POP3 连接参数

在设置 `Net::POP3` 连接时，还有四个其他参数可用。你可以在创建连接对象时设置其中任何一个参数，也可以稍后进行设置。

在创建连接对象时设置选项，它们以 `name => value` 对的形式设置。例如，要在创建连接对象时将 `timeout` 参数设置为 30 秒，可以这样做：

```
$pop3conn = Net::POP3->new("mail.example.com", timeout => 30);
```

要设置多个参数，用逗号分隔：

```
$pop3conn = Net::POP3->new("mail.example.com", timeout => 30, debug => 1);
```

让我们来看看 `Net::POP3` 的连接参数 `host`、`timeout`、`ResvPort` 和 `debug`。以下示例展示了在连接对象创建后设置选项的方法。

**Host**

主机必须在创建 POP3 对象时设置。你可以通过调用不带参数的 `host()` 方法来查找给定 POP3 连接对象的当前主机名称：

```
$pop3conn->host();
```

回想一下本节前面的示例，它创建了一个到 `mail.example.com` 的 POP3 连接。现在考虑以下打印当前主机名称的示例：

```
use Net::POP3;
$pop3conn = Net::POP3->new('mail.example.com');
print "The POP3 Server is" . $pop3conn->host() . "\n";
```

**Timeout**

超时值是指等待 POP3 服务器响应的时间量。默认值为 120 秒。与其他参数一样，可以在创建时设置，也可以稍后通过直接调用该选项来设置。此示例将值设置为 30 秒：

```
$pop3conn->timeout(30);
```

**ResvPort**

不要被 `ResvPort` 选项搞混了。此选项用于设置连接将发起的本地端口。它不用于设置服务器的端口。`ResvPort` 在某些情况下很有用，例如，如果你的防火墙只允许某些端口作为源端口（尽管这是一种非常不常见的配置）。

**Debug**

当你在使 POP3 连接工作时遇到困难时，`debug` 选项可以成为救星。当你将 `debug` 设置为 1 时，额外的输出会打印到 STDOUT，包括程序和服务器之间的实际 POP3 对话。与其他选项一样，`debug` 可以在对象创建时或稍后在程序中设置。该选项要么被禁用（默认为 0），要么通过将值设置为 1 来启用：

```
$pop3conn->debug(1);
```

`debug` 的输出看起来像下面这样（你的输出可能会有所不同）。在此示例中，你可以看到对其他各种 Perl 模块的调用，包括 `Net::Cmd` 和 `IO::Socket`。实际 POP3 对话如下，它显示我没有等待中的邮件。

```
Net::POP3>>> Net::POP3(2.28)
Net::POP3>>> Net::Cmd(2.26)
Net::POP3>>> Exporter(5.58)
Net::POP3>>> IO::Socket::INET(1.27)
Net::POP3>>> IO::Socket(1.28)
Net::POP3>>> IO::Handle(1.24)
Net::POP3=GLOB(0x81659cc)>>> USER suehring@braingia.net
Net::POP3=GLOB(0x81659cc)<<< +OK
Net::POP3=GLOB(0x81659cc)>>> PASS ....
Net::POP3=GLOB(0x81659cc)<<< +OK
Net::POP3=GLOB(0x81659cc)>>> STAT
Net::POP3=GLOB(0x81659cc)<<< +OK 0 0
```

**Banner**

`banner()` 方法返回服务器的连接横幅。调用 `banner()` 如下所示：

```
$pop3conn->banner();
```

请注意，并非所有 POP3 服务器都会在此处返回值。因此，虽然调用不会失败，但你也不会看到任何输出！

##### 检查电子邮件

到目前为止，你只看到了与连接对象本身相关的方法和选项。这意味着电子邮件仍然停留在服务器上，等待被取走。你使用 `login()` 方法来检查是否有电子邮件到达。当你收到邮件时（`login()` 方法返回大于 0 的值），你可以选择如何处理这些邮件。你可以使用 `list()` 方法获取消息列表及其大小，使用 `get()` 方法检索消息，或者两者都做。我将向你展示如何两者都做。请注意，你不必在检索消息之前获取消息列表。

**Login**

一旦创建了连接对象，就可以使用 `login()` 方法登录到服务器。根据协议规范，`login()` 方法会向 POP3 服务器发送 USER 和 PASS 命令。用户名和密码都不是必需的。如果你不提供密码，将使用 `Net::Netrc` 读取。如果你不提供用户名，则当前登录的用户名将被发送作为用户名。实际上，在程序中指定两者同样简单，通常也更清晰。这样做可以避免以后当你需要将代码迁移到不同的机器或用户，或者三年后需要查看代码进行调试时产生混淆。

`login()` 方法的基本语法如下：

```
$pop3conn->login(username ,password );
```

当在数字上下文中调用 `login()` 时，结果是服务器上为该用户等待的消息数量。如果身份验证出错，`login()` 方法将返回 `undef`。因此，你可以使用 `if/then` 控制语句来确定是否有消息在等待：

```
if ($pop3conn->login($username,$password) > 0) {
    print "You've Got Mail!\n";
}
```

**注意：** 其他身份验证方法包括 `apop()` 和 `auth()`，它们提供了额外的安全性，但也有额外的要求。有关这些方法的更多信息，请参阅位于 `http://search.cpan.org/~gbarr/libnet-1.19/Net/POP3.pm` 的 `Net::POP3` 文档。

`user()` 和 `pass()` 方法通过发送 POP3 USER 和 PASS 命令来发送连接的用户名和密码。不出所料，它们的参数分别是用户名和密码。这两个方法执行的功能与 `login()` 方法基本相同，后者也会向 POP3 服务器发送 USER 和 PASS 命令。`login()` 方法返回消息数量，而这两个方法则不返回。

**List**

命名恰当的 `list()` 方法返回一个消息列表及其相应的大小。实际上，如果 `list()` 带参数调用，它也可以返回单个消息的大小。对于第一种情况，`list()` 返回一个哈希引用。该哈希以消息编号为键，以它们的大小为值。基于上一节展示的示例，以下代码获取消息列表并打印它们的消息编号和大小：

```
$msgs = $pop3conn->list();
foreach $msg (keys %$msgs) {
    print "Message $msg is $$msgs{$msg} bytes\n";
}
```

清单 6-1（`Pop3complete.pl`）展示了一个更完整的示例。

**清单 6-1.** 列出 POP3 消息

```
#!/usr/bin/perl -w
use strict;
use Net::POP3;

my $username = "user\@example.com";
my $password = "password";
my $pop3conn = Net::POP3->new("mail.example.com", timeout => 30);

if ($pop3conn->login($username,$password) > 0) {
    print "You've Got Mail!\n";
    my $messages = $pop3conn->list();
    foreach my $msg (keys %{$messages}) {
        print "Message $msg is $messages->{$msg} bytes\n";
    }
}
$pop3conn->quit
```

`quit()` 方法关闭连接。我将在"删除邮件并退出"部分进一步解释它。

程序的输出类似于以下内容，这表明该邮箱中恰好有 12 条消息：

```
You've Got Mail!
Message 6 is 3353 bytes
Message 11 is 4234 bytes
Message 3 is 7721 bytes
Message 7 is 2385 bytes
Message 9 is 1578 bytes
Message 12 is 257788 bytes
Message 2 is 4700 bytes
Message 8 is 1659 bytes
Message 1 is 3723 bytes
Message 4 is 1312 bytes
Message 10 is 1832 bytes
Message 5 is 2145 bytes
```

**Get**

你实际上是通过调用带有消息编号作为参数的 `get()` 方法来检索消息的。`get()` 方法返回一个指向消息本身数组的引用。你可以对这个数组引用做任何你想做的事情，包括简单地打印消息。

清单 6-2（`Pop3example2.pl`）展示了一个检索消息并将其打印到 STDOUT 的示例。

**清单 6-2.** 获取并打印 POP3 消息

```
#!/usr/bin/perl -w
use strict;
use Net::POP3;

my $username = "user\@example.com";
my $password = "password";
my $pop3conn = Net::POP3->new("mail.example.com", timeout => 30);
my $nummsgs = $pop3conn->login($username,$password);

if ($nummsgs > 0) {
    print "There are $nummsgs messages waiting\n";
    my $message = $pop3conn->get(12);
    print "@{$message}";
}
$pop3conn->quit;
```

在此示例中，可用消息的数量存储在一个名为 `$nummsgs` 的变量中。然后检查 `$nummsgs` 变量是否大于零。如果是，则打印等待的消息数量，然后是编号为 12 的消息。请注意，我已经知道有多少消息在等待，并在此示例中硬编码了消息编号 12。更可能的是，你会想要使用 `for` 循环遍历每条消息，如清单 6-3（`Pop3example3.pl`）所示。

**清单 6-3.** 使用 `Net::POP3` 检索消息

```
#!/usr/bin/perl -w
use Net::POP3;
use strict;

my $username = "user\@example.com";
my $password = "password";
my $pop3conn = Net::POP3->new("mail.example.com", timeout => 30);
my $nummsgs = $pop3conn->login($username,$password);

for (my $i=1;$i<=$nummsgs;$i++) {
    my $message = $pop3conn->get($i);
    print "@{$message}";
    print "retrieved message $i\n\n\n";
}
$pop3conn->quit;
```

在此示例中，依次检索每条消息并打印到 STDOUT。

**注意：** `getfh()` 方法执行与 `get()` 相同的功能，但返回一个文件句柄，然后可以读取该句柄以检索给定的消息。

除了 `get()` 和 `list()` 之外，还有其他一些方法对于处理 POP3 电子邮件非常有用：`uidl()` 和 `top()`，它们分别用于获取消息 ID 和头部信息。如果你想知道邮箱的大小，`popstat()` 也可能会派上用场。

**Uidl**

许多 POP3 邮件客户端使用 `uidl()` 方法为给定的消息获取唯一标识符。通过这种方式，程序可以跟踪哪些消息已被下载，这样它们就不会被同一个程序多次下载。这只适用于 POP3 客户端配置为不自动删除服务器上消息的情况。



`SOAP`正文实际上是可选的，尽管它几乎总是被包含在内。`SOAP`正文包含了`SOAP`消息的核心内容。以下是一个`SOAP`请求的示例：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<SOAP-ENV:Envelope xmlns:SOAP-ENC="http://schemas.xmlsoap.org/soap/encoding/"
xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"
```



```xml
SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"> <SOAP-ENV:Body>
<namesp1:NDFDgenByDay
> <latitude xsi:type="xsd:float">44.52</latitude>
<longitude xsi:type="xsd:float">-89.58</longitude>
<startDate xsi:type="xsd:string">2005-04-23</startDate>
<numDays xsi:type="xsd:int">5</numDays>
<format xsi:type="xsd:string">12 hourly</format>
</namesp1:NDFDgenByDay>
</SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

此示例向美国国家气象局发送请求，获取该站点通过 SOAP 提供的预报数据。整个消息被封装在 `<SOAP-ENV:Envelope>` 部分中，该部分在 `<SOAP-ENV:Body>` 部分内包含 SOAP 主体。自然，由于我之前提到 SOAP 头部几乎总是包含在内，所以我找到了一个不包含 SOAP 头部的示例。

当连接到 Web 服务时，您需要知道服务的地址，包括传输信息。由于 SOAP 可以通过多种不同类型的协议（HTTP、电子邮件或其他协议）进行传输，地址信息不仅指明 Web 服务所在的位置，还指明了如何与之通信。除了地址信息，还必须包含 Web 服务的命名空间。命名空间用于在服务器本身上进一步定位 Web 服务。最后，要在远程服务器上调用的方法或函数，以及所有参数，都包含在 SOAP 调用中。在此示例 SOAP 请求中，我按照接收应用程序的要求提供了参数。给定 SOAP 服务所需的参数通常定义在称为 Web 服务定义语言（WSDL）的服务定义文档中。WSDL 描述了给定 Web 服务的接口。利用 WSDL，程序员可以确定所提供服务的名称，以及所需的参数及其数据类型。正如您将在下一节中看到的，Perl 的 `SOAP::Lite` 模块也可以利用 WSDL 来为程序员处理一些繁重的工作。

SOAP 之所以流行，是因为它被设计为能够使用众所周知的协议，例如 HTTP 和 XML。一些流行的网站提供了 SOAP 接口。表 7-1 列出了其中一些精选服务，以及每个服务的简要描述。

**表 7-1.** 提供 SOAP 接口的部分网站

| 站点/服务 | 描述 | 信息 URL |
| :--- | :--- | :--- |
| Amazon.com | 提供大量 Web 服务，用于公开 Amazon.com 上的产品数据 | `http://www.amazon.com/gp/aws/ landing.html` |
| 国家气象局 | 提供 Web 服务，用于基于经纬度公开预报和天气状况；仅适用于美国地区 | `http://weather.gov/xml/` |
| Google | 提供查询 Google 目录等的接口 | `http://www.google.com/apis/` |

#### SOAP 遇到 Perl：`SOAP::Lite`

Perl 中有一个包 `SOAP::Lite`，它从其他能够进行 SOAP 通信的模块中脱颖而出。`SOAP::Lite` 使开发人员能够创建用于发送 SOAP 请求的 SOAP 客户端和用于接收 SOAP 请求的 SOAP 监听器。`SOAP::Lite` 是 Perl 中许多其他与 SOAP 和 XML 相关包的集合，因此将 `SOAP::Lite` 导入到程序的命名空间可以有效地使您的程序拥有许多可用函数。`SOAP::Lite` 包在许多 Linux 发行版中可用，也可以在您偏好的 CPAN 镜像中找到。`SOAP::Lite` 提供的一些类包括以下内容：

- `SOAP::Data`
- `SOAP::Deserializer`
- `SOAP::Header`
- `SOAP::Lite`
- `SOAP::Parser`
- `SOAP::Serializer`
- `SOAP::Server`
- `SOAP::Transport`

##### 导入和调试 `SOAP::Lite`

首先要做的是——您需要知道如何导入，更重要的是，如何调试这个包。与其他包一样，您首先使用 `use` 编译指示将 `SOAP::Lite` 导入到程序的命名空间中：

```
use SOAP::Lite;
```

当导入到命名空间时，您可以指定一些调试功能，或者像 `SOAP::Lite` 中所说的那样，进行跟踪。在处理 Web 服务时，这种跟踪可能非常有用——更恰当地说，这种跟踪可以节省大量时间和避免很多头痛的问题。与其他调试（例如 `Net::SMTP` 的调试）一样，`SOAP::Lite` 跟踪可以显示方法调用和其他有用的信息，这些信息可以帮助排查对 Web 服务的调用问题。`SOAP::Lite` 提供了多个跟踪级别。某些级别仅适用于客户端、仅适用于服务器端，或两者都适用。表 7-2 列出了一些可使用 `SOAP::Lite` 进行跟踪的事件。

**表 7-2.** `SOAP::Lite` 可跟踪的事件

| 事件 | 应用于 | 描述 |
| :--- | :--- | :--- |
| transport | 客户端 | 提供请求和响应的详细信息 |
| result | 服务器端 | 显示方法调用的结果 |
| parameters | 服务器端 | 显示方法调用收到的参数 |
| headers | 服务器端 | 显示接收到的消息的头部 |
| debug | 两者 | 显示关于传输的详细信息 |
| objects | 两者 | 显示对 `new()` 和 `destroy()` 的调用 |
| trace | 两者 | 显示进入各种函数的信息 |

在实践中，您会发现启用所有调试是最有帮助的。要为所有类型的事件启用跟踪调试，请使用以下代码：

```
use SOAP::Lite +trace;
```

`SOAP::Lite` 还允许开发人员启用所有调试，但有选择地禁用某些类型的事件。例如，以下代码启用了所有调试，但随后关闭了对对象的跟踪：

```
use SOAP::Lite +trace => [ all -objects ];
```

`SOAP::Lite` 还有一个 `on_debug()` 方法，它接受一个子例程引用作为参数。这意味着您可以通过定义自己的调试子例程来执行更复杂的调试，例如，将输出发送到日志文件或其他地方。示例如下：

```
on_debug(sub {print STDOUT @_})
```

##### 设置 SOAP 对象

`SOAP::Lite` 包包含许多作为客户端处理 SOAP 的重要方法。其中一些方法在处理 SOAP 时经常使用。当然，由于它是 Perl，即使在同一包内，也有多种方法可以完成相同的任务！在进入一些示例之前，我将在此处重点介绍几个方法。

- `new()`: 与许多其他包不同，`SOAP::Lite` 并不需要 `new()` 方法。我在此强调它仅仅是因为这个事实。
- `proxy()` : `proxy()` 方法用于设置要调用的 Web 服务的位置。这包括传输信息，例如 `http:`。回想一下，`SOAP::Lite` 是许多其他模块的集合。在幕后，`proxy()` 方法会调用 `SOAP::Transport`，并且也会包含相应的传输信息。换句话说，当您使用 `http:` 传输调用 `proxy()` 方法时，实际上会为您调用 `SOAP::Transport::HTTP::Client` 模块。`proxy()` 方法还可以根据给定的传输接受参数。例如，`http:` 方法可能包含一个 `timeout` 参数，您可以像这样调用它：

    ```
    proxy("http://www.example.com", timeout => 30);
    ```

    > **注意** 有关给定传输可用参数的更多信息，请使用该传输的 `perldoc`。例如，要检查 `SOAP::Transport::HTTP` 的参数，您可以运行 `perldoc SOAP::Transport::HTTP`。

- `uri()` : `uri()` 方法设置 Web 服务的命名空间。在 `SOAP::Lite` 的未来版本中，`uri()` 方法将逐步被称为 `ns()` 的方法取代。目前，`uri()` 方法仍然有效，但请注意新版本的 `SOAP::Lite` 可能会弃用此方法。`uri()`（未来版本中的 `ns()`）和 `proxy()` 之间的区别在于，`proxy()` 定义了服务器的地址或此 Web 服务的全局位置，而 `uri()` 定义了该方法在服务器本地的位置。代理告诉您的程序在哪里可以找到 SOAP 服务器，而 URI 告诉 SOAP 服务器在哪里可以找到您想要调用的方法。

- `service()` : `service()` 方法用于指定 WSDL 文档的位置。您可以通过结合使用 `proxy()` 和 `uri()`（或新的 `ns()`）方法来调用 `SOAP::Lite` 中的 Web 服务，或者您可以通过 `service()` 方法调用 WSDL 来调用 Web 服务。无论哪种方式，您还需要在 Perl 代码中调用 Web 服务方法，并向方法调用提供任何参数。

清单 7-1 (Example1.pl) 展示了一个使用 `proxy()` 和 `uri()` 方法设置 SOAP 对象的示例。

**清单 7-1.** 设置 SOAP 对象

```
#!/usr/bin/perl -w
use SOAP::Lite;
use strict;

my $soap = SOAP::Lite
  -> proxy('http://weather.gov/forecasts/xml/SOAP_server/ndfdXMLserver.php')
  -> uri('http://weather.gov/forecasts/xml/DWMLgen/wsdl/ndfdXML.wsdl#NDFDgenByDay');
```

下一个示例设置了相同的对象，但是通过 WSDL 来完成的：

```
$soap = SOAP::Lite
  -> service('http://weather.gov/forecasts/xml/DWMLgen/wsdl/ndfdXML.wsdl');
```

请注意，这两个代码片段都不会产生任何输出。

> **注意** 我常用的方法其他开发人员可能很少使用。我建议您阅读关于 `SOAP::Lite` 的文档。安装 `SOAP::Lite` 后，使用 `perldoc SOAP::Lite` 或查阅 `http://www.soaplite.com` 上的文档。

如何设置 SOAP 对象取决于您自己的偏好。我见过程序完全使用 `service()` 方法结合 WSDL，也见过程序使用 `proxy()` 和 `uri()` 方法来设置 SOAP 对象。我猜测 `proxy()` 和 `uri()` 方法更常见。此外，`service()` 方法更慢，因为程序必须首先使用 HTTP GET 检索 WSDL，解析 WSDL，然后使用 HTTP POST 向适当的命名空间创建 SOAP 请求。我更喜欢 `proxy()` 和 `uri()` 方法。

##### 调用 SOAP 方法

回想一下，SOAP 是一种在程序中包含在远程机器上执行的函数的方法，就好像它们是本地的一样。当您调用一个 SOAP 方法时，您是在请求一个远程应用程序使用其同名方法并将某些内容返回给您。在上一节中，您看到了如何通过配置服务的位置以及服务的命名空间来设置 SOAP 对象。在本节中，您将看到如何调用 SOAP 方法。

在本章中，您会看到一个对名为 `BookInfo.cgi` 的虚构 SOAP 实现的调用。我创建了一个示例应用程序来为此应用程序提供后端。如果您想测试任何示例，可以实现此代码 (`BookInfo.cgi`)，如清单 7-2 所示。

**清单 7-2.** 图书信息 SOAP 实现

```
#!/usr/bin/perl -w
use strict;
use SOAP::Transport::HTTP;

SOAP::Transport::HTTP::CGI
  -> dispatch_to('isbnsearch')
  -> handle;

package isbnsearch;

sub isbnsearch {
  my $class = shift;
  my $isbn = shift;
  if ($isbn eq "1590595319") {
      return "Beginning Perl Web Development\n";
  } elsif ($isbn eq "0672327716") {
      return "Linux Firewalls - Third Edition\n";
  } elsif ($isbn eq "0764549324") {
      return "MySQL Bible\n";
  } else {
      return "Steve hasn't worked on that book yet\n";
  }
}
```

调用 SOAP 方法实际上相当容易。一旦您熟悉了 `SOAP::Lite` 的术语（例如 proxy、URI 等），方法调用本质上与您在 Perl 中看到的任何函数或方法调用相同。您调用 SOAP 方法并包含该方法所需的任何参数。考虑以下示例：

```
$soap = SOAP::Lite
  -> proxy('http://www.example.com/BookInfo.cgi')
  -> uri('http://www.example.com/isbnsearch')
  -> isbnsearch("1590595319");
```

在这个示例中，调用了 `proxy()` 和 `uri()` 方法，并创建了 `SOAP::Lite` 对象，正如您之前所见。此示例中添加了对远程侧函数或方法 `isbnsearch()` 的调用。此方法调用发送了一个参数：一个 ISBN。程序不产生输出。

###### 结果

调用 SOAP Web 服务很好，但如果能实际看到响应就更好了。`result()` 方法用于查看响应。将其与 `print` 语句一起添加到代码示例中，得到如下结果：

```
$soap = SOAP::Lite
  -> proxy('http://www.example.com/BookInfo.cgi')
  -> uri('http://www.example.com/isbnsearch')
  -> isbnsearch("1590595319");
print $soap-> result;
```

根据示例的 `BookInfo.cgi` 程序，简单的输出如下所示：

```
Beginning Perl Web Development
```

当然，您完全可以使用一个命令或一行代码来编写。清单 7-3 (Printbookinfo.pl) 展示了一个更完整的示例。

**清单 7-3.** 打印 ISBN 搜索的结果

```
#!/usr/bin/perl -w
use strict;
use SOAP::Lite;

my $soap;
print $soap = SOAP::Lite
  -> proxy('http://www.braingia.org/cgi-bin/BookInfo.cgi')
  -> uri('http://www.braingia.org/isbnsearch')
  -> isbnsearch("1590595319")
  -> result;
```

注意清单 7-3 中缺少单独的 `print` 调用。此示例是将结果打印到 STDOUT 的快速方法，但它不允许进行简单（且可读）的错误处理。我将在下一节介绍 SOAP 错误处理。

显然，您可能希望对那些结果做更多的事情，而不仅仅是将其打印到 STDOUT。结果以 XML 形式到达，因此可以使用 Perl 丰富的 XML 解析器包进行解析，仅举几例，包括 `XML::Simple` 和 `XML::Parser`。

##### 自动分发

自动分发指的是一种机制，通过该机制，任何在当前命名空间中未找到的方法调用都会自动通过 SOAP 调用发送。这意味着您可以像在 Perl 程序中调用任何其他函数一样调用该方法。考虑刚才展示的代码示例。使用自动分发，相同的代码将如下所示：

```
use SOAP::Lite +autodispatch =>
    proxy => 'http://www.example.com/BookInfo.cgi',
    uri => 'http://www.example.com/isbnsearch';

isbnsearch("1590595319");
print SOAP::Lite->self->call->result;
```

由于没有创建 `$soap` SOAP 对象，您必须调用 `SOAP::Lite` 的 self 对象才能查看结果。self 对象的 `call()` 方法包含 SOAP 信封；因此，在 SOAP 信封对象上调用 `result()` 将打印结果。

##### 处理 SOAP 错误

我本来在这一节的开头段落写到 SOAP 错误难以捉摸，但后来觉得不妥。正如您所料，SOAP 方法调用确实会发生错误。错误可能发生在任何级别，并且与 SOAP 完全无关，例如服务器宕机或我的有线互联网服务再次暂时不可用。当错误发生在 SOAP 级别时（例如，在方法调用中），您可以通过 `fault()` 方法在 SOAP 对象本身内部访问该错误。通过检查 `fault()` 方法（除非有问题，否则它将返回 undef），您可以判断 SOAP 方法调用是否成功。考虑以下代码：

```
$soap = SOAP::Lite
  -> proxy('http://www.example.com/BookInfo.cgi')
  -> uri('http://www.example.com/isbnsearch')
  -> isbnsearch("1590595319");

if ($soap->fault) {
   print "发现错误：", $soap->faultcode, ": ", $soap->faultstring, " 详细信息：", $soap->faultdetail;
} else {
   print $soap->result;
}
```

此示例的输出将取决于您是否遇到错误，如果遇到，错误是什么。以下是输出示例：

```
发现错误：SOAP-ENV:Client: 在 /usr/share/perl5/SOAP/Lite.pm 第 2100 行无法访问类 (BookInfo.cgi)。
```

##### 设置类型和名称

作为一种语言，Perl 并不真正关心您在变量中存储的值的类型，字符串 `"5150"` 和整数 `5150` 在功能上对 Perl 来说没有区别（尽管在后台是有区别的）。但对于大多数 SOAP 调用来说，情况并非如此。幸运的是，`SOAP::Lite` 尝试根据数据值自动设置类型，并且做得相当不错。`SOAP::Lite` 可以猜测值 `5150` 是整数，值 `"Distance"` 是字符串类型。但是，有时 `SOAP::Lite` 猜测不正确。在这种情况下，您可以通过使用 `SOAP::Data` 类来指定数据类型。

例如，要显式地将元素的数据类型设置为字符串，然后将值设置为 `5150`，代码如下所示：

```
SOAP::Data->type( string => 5150 );
```

使用 `BookInfo.cgi` 示例，假设 `isbnsearch()` 方法需要字符串数据类型。但是，由于 ISBN 全是数字，`SOAP::Lite` 自然会猜测数据类型是整数。要纠正这一点，您需要在调用时设置类型，如下所示：

```
$soap = SOAP::Lite
  -> proxy('http://www.example.com/BookInfo.cgi')
  -> uri('http://www.example.com/isbnsearch')
  -> isbnsearch(SOAP::Data->type( string => "1590595319"));
```

与其他方法和函数调用不同，某些 SOAP 方法不关心参数的顺序，而更关心这些参数的名称。这意味着确保参数的名称按照 SOAP 方法期望的名称来设置非常重要。并非所有 SOAP 方法都是如此，我通常建议在设置名称之前先确保顺序正确。您设置参数名称的方式与设置参数类型的方式非常相似：

```
$soap = SOAP::Lite
  -> proxy('http://www.example.com/BookInfo.cgi')
  -> uri('http://www.example.com/isbnsearch')
  -> isbnsearch(SOAP::Data->name("isbn" => "1590595319"));
```

同时设置类型和名称的操作如下：

```
$soap = SOAP::Lite
  -> proxy('http://www.example.com/BookInfo.cgi')
  -> uri('http://www.example.com/BookInfo.cgi#isbnsearch')
  -> isbnsearch(SOAP::Data->name("isbn" => "1590595319")->type(string));
```

或者，您可以颠倒顺序，先设置类型：

```
$soap = SOAP::Lite
  -> proxy('http://www.example.com/BookInfo.cgi')
  -> uri('http://www.example.com/BookInfo.cgi#isbnsearch')
  -> isbnsearch(SOAP::Data->type( string => "1590595319")- >name("isbn"));
```

##### 创建 SOAP 监听器

到目前为止，在本章中，您几乎只阅读了关于 SOAP 客户端的部分，这仅仅是等式的一半。`SOAP::Lite` 也有用于运行其自身的 SOAP 服务器来响应请求的方法。这些方法通过 `SOAP::Transport::HTTP` 类来访问，尽管也可以使用其他传输方式。本节将探讨如何创建 SOAP 监听器。

在创建监听器时，有三个方法需要重点关注：`new()`、`dispatch_to()` 和 `handle()`。`new()` 方法设置服务器的地址和端口。这些是服务器将监听的本地地址和端口。如果您选择的端口低于 1024，则需要具有 root 特权才能运行该程序。我强烈不建议这样做，因为没有理由以 root 身份运行此类服务，从而冒安全风险，导致攻击者获得 root 特权。无论哪种情况，您都需要确保服务器没有在相关端口上监听。您可以使用 `netstat` shell 命令进行检查。例如，假设您希望 SOAP 监听器使用端口 18001。以下命令检查服务器是否已经在监听端口 18001：

```
netstat -an | grep 18001
```

如果该命令没有返回任何输出，则表示该端口可用。另一方面，如果该命令返回类似以下的输出，则说明服务器正在监听：

```
tcp        0      0 0.0.0.0:18001           0.0.0.0:*               LISTEN
```

为了在本章中进行测试，我将设置监听器仅使用 localhost，这样程序实际上不会在网络中可用。以下代码将服务器设置为在 localhost 和端口 18001 上监听：

```
$server = SOAP::Transport::HTTP::Daemon
  ->new(LocalAddr => 'localhost', LocalPort => '18001');
```

`dispatch_to()` 方法指定将在服务器端实际执行处理的方法名称。可以是一个路径、一个模块、一个模块::方法组合，或者只是一个方法。设置方法（在此示例中称为 `doubleit`）的代码，与调用 `new()` 方法结合，如下所示：

```
$server = SOAP::Transport::HTTP::Daemon
  ->new(LocalAddr => 'localhost', LocalPort => '18001')
  ->dispatch_to('doubleit');
```

最后，`handle()` 方法设置服务器继续监听。将此与先前的方法调用结合，几乎完成了服务器的设置：

```
$server = SOAP::Transport::HTTP::Daemon
  ->new(LocalAddr => 'localhost', LocalPort => '18001')
  ->dispatch_to('doubleit');
  ->handle();
```

最后，您需要设置方法 `doubleit`。这里，我通过一个独立的模块实现了 `doubleit` 方法。这比替代方案（将该方法包含在服务器代码本身中）要常见得多。实现该方法的代码如清单 7-4 (Doubleit.pm) 所示。这是一个简单的代码，它接受一个数字作为输入并将其加倍。

**清单 7-4.** 实现 SOAP 调用的服务器包的代码

```
package doubleit;

sub doubler {
  my $class = shift;
  my $num = shift;
  return ($num*2);
}

return 1;
```

这个文件（我将其保存为 home 目录下的 `Doubleit.pm`）需要包含在服务器代码中，以便程序能够在其命名空间内包含 `doubleit` 中可用的方法。客户端将调用实际的方法（称为 `doubler()`）。清单 7-5 显示了完整的服务器代码 (Doublerserver.pl)。

**清单 7-5.** 实现 SOAP 调用的服务器（监听器）的代码

```
#!/usr/bin/perl -w
use strict;
use SOAP::Transport::HTTP;

require ("doubleit.pm");

my $daemon = SOAP::Transport::HTTP::Daemon
  ->new(LocalPort => 18001)
  ->dispatch_to('doubleit')
  ->handle( );
```

**一个更强大的服务器**

`SOAP::Lite` 模块为实现 SOAP 服务器提供了一个绝佳的选择。然而，对于高流量网站，更强大的解决方案是更可取的。使用诸如 Apache 等久经考验的 Web 服务器，并构建基于 CGI 的 SOAP 处理程序，是一个很好的解决方案，它利用了 Apache 久经考验的良好记录。还有一个用于在 `mod_perl` 环境中实现 SOAP 的包。该包称为 `Apache::SOAP`。

来自 CPAN 的 `SOAP::Transport::HTTP` 模块包含一个类，该类允许运行 `mod_cgi` 的标准 Apache 服务器处理 SOAP 请求。本章中的许多示例都展示了如何在运行在 Apache 上的基于 CGI 的 SOAP 服务器上运行。示例程序 `BookInfo.cgi` 是编写（并正在运行）在 `mod_cgi` Apache 服务器上的。Apache 服务器端不需要特殊配置（除了运行 CGI 程序所需的配置之外）。

有关更多信息，请参阅 Perl 文档中关于 `SOAP::Transport::HTTP` 和 `SOAP::Transport::HTTP::CGI` 的部分。请参阅本章前面的 `BookInfo.cgi` 示例，了解使用 Apache `mod_cgi` 的 SOAP 服务器的工作实现。

在下一节中，我将向您展示如何调用您刚刚创建的 Web 服务服务器。现在，您可以通过在命令行中简单地执行它来运行服务器：

```
./doublerserver.pl
```

一旦运行，服务器将不会进入后台，因此它将保持运行，直到您按 Ctrl+C。您可以使用本节前面显示的 `netstat` 命令来验证服务器正在运行。现在，您应该确实看到服务器正在监听。

##### 消费 SOAP Web 服务

在上一节中，您看到了如何创建一个 SOAP 服务器，该服务器监听您选择的端口，并实现一个简单的方法调用来将其接收到的数字加倍。您已经了解了如何作为协议客户端来实现 SOAP 调用。本节将通过展示如何调用您在上一节中创建的 SOAP 服务，将所有内容整合到一个包中。此外，我还将向您展示一个更复杂的示例，该示例调用国家气象局 SOAP 服务。

###### 调用您的 SOAP 服务器

您在上一节中创建的 SOAP 服务器有一个方法 `doubler()`，它接受一个数字作为参数并返回该数字的两倍。回想一下，您通过使用 `proxy()` 和 `uri()` 方法创建一个 SOAP 对象，然后调用包含任何参数的 SOAP 服务，最后对结果进行处理来调用 SOAP 方法。清单 7-6 (Calldouble.pl) 显示了一个调用上一节中创建的 SOAP 服务的客户端实现。

**清单 7-6.** 调用本地 SOAP 服务的程序

```
#!/usr/bin/perl -w
use SOAP::Lite;
use strict;

my $soap = SOAP::Lite
  -> uri("http://localhost/doubleit")
  -> proxy("http://127.0.0.1:18001/");

my $originalnum = 2;
my $result = $soap->call('doubler', $originalnum);
die $result->faultstring if $result->fault;
print "结果是：" . $result->result . "\n";
```

该示例首先将 `SOAP::Lite` 包导入到命名空间中，然后创建一个名为 `$soap` 的 SOAP 对象。此对象使用 `http:` 传输发送到代理 `127.0.0.1:18001`。URI 或命名空间设置为 `http://localhost/doubleit`。原始数字设置为 `2`，并调用 `doubler()` 方法，将 `$originalnum` 作为参数传递。接下来，评估 SOAP fault 以查看是否存在问题，如果没有，则打印结果。以下是输出：

```
结果是：4
```

如果您在尝试运行此代码时收到类似以下的错误，很可能意味着服务器没有运行：

```
500 Can't connect to 127.0.0.1:18001 (connect: Connection refused)
at ./caller.pl line 9
```

###### 调用国家气象局 SOAP 服务

在本章前面，我展示了一个来自国家气象局的 SOAP 响应，以及此服务的 `proxy()` 和 `uri()` 方法。这里再次列出它们：

```
use SOAP::Lite;
use strict;

my $soap = SOAP::Lite
  -> proxy('http://weather.gov/forecasts/xml/SOAP_server/ndfdXMLserver.php')
  -> uri('http://weather.gov/forecasts/xml/DWMLgen/wsdl/ndfdXML.wsdl#NDFDgenByDay');
```

国家气象局的 SOAP 服务有两种方法：`NDFDgen()` 和 `NDFDgenByDay()`。它们位于 `http://weather.gov/forecasts/xml/SOAP_server/ ndfdXMLserver.php` 以及 WSDL 内部。显然，您需要调用这两个方法之一。对这些方法的调用比本章中显示的其他调用更复杂，因为有许多必须发送且必须正确格式化的参数。幸运的是，SOAP 服务文档齐全，这使得发送正确的格式变得容易。我在此示例中使用的方法是 `NDFDgenByDay()`，它接受五个参数：纬度、经度、开始日期、天数和格式。当然，此代码假定所有值都已设置在变量中（如 latitude、longitude 等）。因此，以下是它们（使用威斯康星州史蒂文斯角的经纬度）：

```
my $latitude = "44.52";
my $longitude = "-89.58";
my $startdate = "2005-04-28";
my $numdays = "5";
my $format = "12 hourly";
```

该服务不要求参数以特定类型发送。换句话说，`SOAP::Lite` 的猜测（虽然在这种情况下不正确）对此 SOAP 服务有效。要为此服务设置方法调用，请使用 `SOAP::Data->name()` 方法设置每个参数的名称及其对应的值：

```
->NDFDgenByDay(SOAP::Data->name("latitude" => $latitude),
               SOAP::Data->name("longitude" => $longitude),
               SOAP::Data->name("startDate" => $startdate),
               SOAP::Data->name("numDays" => $numdays),
               SOAP::Data->name("format" => $format));
```

正确设置方法调用后，您只需打印结果：

```
print $soap->result;
```

> **提示** 您可以使用国家气象局的网站查找您所在位置的经纬度。此服务仅适用于美国。另请注意，此服务在您阅读本文时可能已更改。请访问 `http://weather.gov/xml/` 获取最新信息。在那里，您将找到有关国家气象局 XML 计划的更多信息，包括 SOAP 信息。

清单 7-7 (Callnws.pl) 显示了调用国家气象局 SOAP 服务的完整代码。

**清单 7-7.** 调用国家气象局 SOAP 服务

```
#!/usr/bin/perl -w
use SOAP::Lite;
use strict;

# 如果您不住在史蒂文斯角，请务必更改这些值
# 并且想要一个旧的预报（因为它不适用于过去的日期）
my $latitude = "44.52";
my $longitude = "-89.58";
my $startdate = "2005-04-28";
my $numdays = "5";
my $format = "12 hourly";

my $soap = SOAP::Lite
  -> proxy('http://weather.gov/forecasts/xml/SOAP_server/ndfdXMLserver.php')
  -> uri('http://weather.gov/forecasts/xml/DWMLgen/wsdl/ndfdXML.wsdl#NDFDgenByDay')
  ->NDFDgenByDay(SOAP::Data->name("latitude" => $latitude),
                 SOAP::Data->name("longitude" => $longitude),
                 SOAP::Data->name("startDate" => $startdate),
                 SOAP::Data->name("numDays" => $numdays),
                 SOAP::Data->name("format" => $format));

print $soap->result;
```

您需要将日期更改为接近您阅读本文时的日期。SOAP 调用不适用于过去的日期！

程序打印的结果部分如下所示。（请注意，为了在书中打印，我打断了一些长行。）

```
<?xml version='1.0' ?>
<dwml version='1.0'
xsi:noNamespaceSchemaLocation=
"http://www.nws.noaa.gov/forecasts/xml/DWMLgen/schema/DWML.xsd">
<head>
<product concise-name="dwmlByDay" operational-mode="developmental">
<title>NOAAs 国家气象服务每 12 小时时段预报</title>
<field>气象的</field>
<category>预报</category>
<creation-date refresh-frequency='PT1H'>2005-04-30T05:46:16Z
</creation-date>
</product>
<source>
<more-information>http://www.nws.noaa.gov/forecasts/xml/</more-information>
<production-center>气象发展实验室
<sub-center> 产品生成分部</sub-center>
</production-center>
<disclaimer>http://www.nws.noaa.gov/disclaimer.html</disclaimer>
<credit>http://weather.gov/</credit>
<credit-logo>http://weather.gov/images/xml_logo.gif</credit-logo>
<feedback>http://weather.gov/survey/nws-survey.php? code=xmlsoap</feedback>
</source>
</head>
<data>
<location>
<location-key>点 1</location-key>
<point latitude="44.52" longitude="-89.58" />
</location>
<time-layout time-coordinate="本地" summarization="每 12 小时">
<layout-key>k-p24h-n5-1</layout-key>
<start-valid-time period-name="今日稍后">2005-04-30T06:00:00-05:00
</start-valid-time>
<end-valid-time>2005-04-30T18:00:00-05:00</end-valid-time>
```

调用 SOAP Web 服务就是这样：找到位置，将其设置为代理，使用 `uri()` 方法设置命名空间，根据其所需参数调用方法，并对结果进行处理。

#### SOAP Web 服务的安全考虑

调用 SOAP Web 服务通常意味着调用一个远程方法，该方法可能位于远程计算机上，甚至可能位于不同的网络上。此外，此方法调用可能会穿越不受信任的网络，例如互联网。基于所有这些原因，您必须谨慎处理从 SOAP 调用接收到的数据。如果远程服务器被攻破或有人能够伪造远程服务器，SOAP 方法调用的返回可能包含恶意数据。此外，如果传输的数据本质上是敏感的，您应该考虑使用 SSL 作为传输层。从您的程序来看，这实际上仅仅意味着将传输从 `http:` 更改为 `https:`。

在操作 SOAP 服务器时，您必须小心，确保服务器本身不被攻破。这意味着以非特权用户身份运行服务器，并使用防火墙来限制对 SOAP 服务器所提供的方法的远程调用。如果服务器确实通过



