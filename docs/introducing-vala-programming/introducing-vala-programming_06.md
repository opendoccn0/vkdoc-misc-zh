# 5. 网络编程

> “但那些计划是展示出来的……”
> 
> *“展示出来的？我最后不得不去地下室找它们。”*
> 
> “那是展示部。”
> 
> *“拿着手电筒。”*
> 
> “啊，好吧，灯可能已经灭了。”
> 
> *“楼梯也没了。”*
> 
> “但是你看，你找到了通知，不是吗？”
> 
> *“是的，”阿瑟说，“是的，我找到了。它被展示在一个锁着的文件柜底部，这个文件柜被塞在一个废弃的厕所里，门上还有个牌子写着‘小心豹子’。”*
> 
> ——道格拉斯·亚当斯，《银河系漫游指南》

本章介绍使用 Vala 进行网络编程。我们首先介绍使用 POSIX 套接字的底层方法，然后进阶到使用 `GIO`。由于当前大多数网络服务都使用 `JSON`，我们也将介绍它。最后但同样重要的是，我们将介绍 GNOME HTTP 网络库 `libsoup`。

## 套接字

套接字抽象了通过局域网和/或互联网相互连接的主机之间的通信。套接字支持*面向数据报*（UDP）和*面向流*（TCP）协议。^(²⁴)

套接字 API 最初是作为伯克利 Unix 发行版（4.2BSD）的一部分引入的，随后被标准化为 POSIX 的一部分。

### posix.vapi 中的套接字

Vala 支持以下套接字 API 部分：

- `socket()` 创建一个指定套接字类型的新套接字（由一个整数标识），并为其分配系统资源。
- `bind()` 通常用于服务器端，将一个套接字与一个套接字地址结构（即指定的本地端口号和 IP 地址）关联起来。
- `listen()` 用于服务器端，使一个已绑定的 TCP 套接字进入监听状态。
- `connect()` 用于客户端，为一个套接字分配一个空闲的本地端口号。对于 TCP 套接字，它会尝试建立一个新的 TCP 连接。
- `accept()` 用于服务器端。它接受客户端建立新 TCP 连接的尝试，并创建一个与该连接的套接字地址对相关联的新套接字。
- `send()` 或 `write()` 以及 `recv()`/`read()` 用于向远程套接字发送数据或从中接收数据。
- `close()` 使系统释放分配给套接字的资源。对于 TCP 连接，会导致连接终止。
- `gethostbyname()` 和 `gethostbyaddr()` 用于解析主机名和地址（仅限 IPv4）。
- `select()` 用于等待多个套接字，直到其中一个（或多个）改变其状态（可读、可写、错误）。
- `poll()` 用于检查一组套接字的状态（可读、可写、错误）。
- `getsockopt()` 用于检索指定套接字的特定选项的当前值。
- `setsockopt()` 用于设置指定套接字的特定选项。

作为示例，我们将学习如何使用*网络时间协议（NTP）*从时间服务器获取当前日期和时间。我们将编写代码，向服务器发送一个格式良好的 NTP 数据包，接收应答，并解析它以在控制台上显示服务器的时间。^(²⁵)



## 示例：NTP 客户端

NTP 起源于 1985 年，是最古老的互联网协议之一。它是一种用于同步时钟的无连接协议。在撰写本文时，最新发布的版本是 [NTP v3](https://tools.ietf.org/html/rfc1305)。

与常见的网络协议一样，其规范的主要内容是数据包格式的描述。对于 NTP 而言，其有效载荷为 48 字节，我们可以通过以下 `struct` 在 Vala 中定义它：
```
1   struct NtpPacket
2   {
3       uint8 li_vn_mode;
4       uint8 stratum;
5       uint8 poll;
6       uint8 precision;
7       uint32 rootDelay;
8       uint32 rootDispersion;
9       uint32 refId;
10       uint32 refTm_s;
11       uint32 refTm_f;
12       uint32 origTm_s;
13       uint32 origTm_f;
14       uint32 rxTm_s;
15       uint32 rxTm_f;
16       uint32 txTm_s;
17       uint32 txTm_f;
18   }
```
在实现网络协议时，依赖固定宽度的整数类型至关重要；因此我们在此处使用了 `uint8` 和 `uint32`。幸运的是，我们只需要处理少数几个字段，特别是 `li_vn_mode`，我们需要将其设置为 `0x1b`，以便获得格式正确的 NTPv3 请求数据包：
```
1   var packet = NtpPacket();
2   assert( sizeof( NtpPacket ) == 48 );
3   packet.li_vn_mode = 0x1b;
```
首先，我们实例化该结构，确保其大小符合预期，并设置必要的字段，使其成为一个格式正确的 NTPv3 请求数据包。

现在我们已经构建了 NTP 数据包结构，接下来需要定义接收方。对于地址，我们可以使用任何公开可用的 NTP 服务器的主机名和端口号：
```
1   const string hostname = "pool.ntp.org";
2   const uint16 portno = 123; // NTP
```
我们使用的主机名是 `pool.ntp.org`，它是互联网上时间服务器的动态集合。NTP 服务器将监听端口 `123`，这是 NTP 的*知名端口号*：
```
1   unowned Posix.HostEnt server = Posix.gethostbyname( hostname );
2   if ( server == null )
3   {
4   error( @"Can't resolve host $hostname: $(Posix.errno)" );
5   }
6   print( @"Found $(server.h_addr_list.length) IP address(es) for $hostname\n" );
```
由于底层网络协议处理的是 IP 地址而非字母数字的主机名，我们要做的第一件事就是将服务器名称*解析*为 IP 地址。POSIX 定义了 `gethostbyname()`，这是一个同步方法，返回一个 `unowned`^((26)) `HostEnt` 结构：
```
1   var address = Posix.SockAddrIn();
2   address.sin_family = Posix.AF_INET;
3   address.sin_port = Posix.htons( portno );
4   Posix.memcpy( &address.sin_addr, server.h_addr_list[0], server.h_length );
5   var stringAddress = Posix.inet_ntoa( address.sin_addr );
6   print( @"Using $hostname IP address $stringAddress\n" );
```
为了准备数据包，我们需要构建套接字地址，该地址由 `posix.vapi` 映射为 `SockAddrIn` 结构。我们将协议族设置为 `AF_INET`（代表 TCP/IP 和 UDP/IP），端口设置为前面提到的 NTP 端口号。IP 地址从 `gethostbyname()` 返回的 `HostEnt` 结构中复制。由于这是一个嵌套结构，简单的赋值是不够的——我们必须通过 POSIX 的 `memcpy()` 来复制字节。为了打印实际的 IP 地址，我们调用 POSIX 函数 `inet_ntoa()`，该函数返回一个可打印的字符串。

#### 注意

在表示值时，不同的 CPU 架构可能使用不同的内部字节序，最常见的是*小端序*（最低有效字节在前）和*大端序*（最高有效字节在前）。只要你的程序仅在本地运行并且不与其它计算机通信，就可以安全地忽略这一点。为了支持由可能未知的计算机（因此使用不同的 CPU 架构）组成的异构通信网络，定义了一种标准化的*网络字节序*。

为了确保我们使用正确的表示形式，POSIX 定义了实用函数，例如 `htons`、`htonl`、`ntohl` 和 `ntohs`，用于在架构特定的*主机字节序*和通用的*网络字节序*之间进行转换：
```
1   var sockfd = Posix.socket( Posix.AF_INET, Posix.SOCK_DGRAM, Posix.IPProto.UDP );
2   if ( sockfd < 0 )
3   {
4       error( @"Can't create socket: $(Posix.errno)" );
5   }
```
在 UNIX 中，套接字被表示为*文件描述符*。给定地址族和协议类型，POSIX 的 `socket()` 函数会返回这样一个文件描述符。许多 POSIX 函数会返回状态码（如果一切正常则返回 `0`，如果发生错误则返回负值），并在必要时设置全局错误号变量 `errno`：
```
1   var ok = Posix.connect( sockfd, address, sizeof( Posix.SockAddrIn ) );
2   if ( ok < 0 )
3   {
4       error( @"Can't connect: $(Posix.errno)" );
5   }
```
在创建了 `socket` 之后，我们需要 `connect()` 到它，然后才能发送或接收数据。POSIX 的 `connect()` 接受一个套接字的文件描述符、`address`（我们之前已将其构建为一个结构）以及此地址结构的长度（不同类型的地址族可能具有不同的结构和大小）：
```
1   var written = Posix.write( sockfd, &packet, sizeof( NtpPacket ) );
2   if ( written < 0 )
3   {
4       error( "Can't send UDP packet: $(Posix.errno)" );
5   }
```
现在，我们终于可以使用 POSIX 的 `write()` 发送 NTP 数据包了，它接受三个参数：一个文件描述符、一个包含要发送字节的缓冲区的地址，以及要发送的字节数。`write()` 返回实际写入的字节数（部分写入是可能的，在这个简单示例中我们忽略了这个事实）。负的返回值表示发生了错误——在这种情况下，我们会在控制台上打印 `errno` 的值：
```
1   var received = Posix.read( sockfd, &packet, sizeof( NtpPacket ) );
2   if ( received < 0 )
3   {
4       error( "Can't read from socket: $(Posix.errno)" );
5   }
```
当缓冲区成功发送后，我们使用 POSIX 的 `read()` 来等待应答。`read()` 需要一个文件描述符、一个用于写入接收字节的缓冲区，以及该缓冲区的最大大小。

在 `write()` 返回非负值后，请求已成功发送，我们不再需要 `NtpPacket` 结构中包含的数据。因此，我们可以将其重新用作应答数据包的缓冲区。这是有效的，因为根据协议，NTP 请求和应答数据包具有相同的格式和大小。

`read()` 返回接收到的字节数，如果发生错误则返回负值。一个正确的程序应检查我们是否确实收到了构成 NTP 数据包有效载荷的全部 48 个字节（请记住，分片始终是可能的）：
```
1   packet.txTm_s = Posix.ntohl( packet.txTm_s );
2   packet.txTm_f = Posix.ntohl( packet.txTm_f );
3   const uint64 NTP_TIMESTAMP_DELTA = 2208988800ull;
4   time_t txTm = ( time_t ) ( packet.txTm_s - NTP_TIMESTAMP_DELTA );
```
为了从数据包中获取时间信息，我们使用 NTP 数据包字段 `txTm_s` 和 `txTm_f`（我们需要将它们转换为主机字节序）。所有这些操作的结果是当前 UTC 时间，以 POSIX 的 `time_t` 形式表示：
```
1   var str = Posix.ctime( ref txTm );
2   print( @"Current UTC time is $str" );
```
最后，我们使用 POSIX 的 `ctime()`，它将 `time_t` 转换为可读的字符串表示形式。运行此代码会产生以下输出：
```
1   $ ./ntpClient-example
2   Found 4 IP address(es) for pool.ntp.org
3   Using pool.ntp.org IP address 185.210.224.85
4   Current UTC time is Tue Jan 16 17:10:22 2018
```

#### 注意

由于我们使用了 `posix.vapi` 中的实体，编译示例时不要忘记包含 `--pkg=posix`。



## JSON

在前面的章节中你已经看到，二进制协议处理起来有些繁琐，因为你必须在字节（甚至比特）级别定义结构，并且要格外小心地确保字段长度与规范匹配。对于像 NTP 这样简单的协议，这看起来还算容易；但如果你考虑动态字段长度和/或嵌套字段，使用更高级别的协议和/或数据交换格式的优势就变得显而易见了。

JavaScript 对象表示法（`JSON`）就是这样一种交换格式。如今，它已在很大程度上取代了 XML（和 SOAP），成为 Web 服务中最流行的数据交换格式。

`JSON` 语法定义包含*基本类型*和*复合类型*。`JSON` 有以下基本类型：

* `STRING`：字符串，用双引号格式化：`"这是一个字符串"`
* `NUMBER`：数字：`123` 或 `0.123`
* `BOOLEAN`：`true` 或 `false`
* `NULL`：`null`

除此之外，还定义了两种复合类型：

* `ARRAY`：有序的值序列：`[ 1, 2, 3 ]`
* `OBJECT`：键/值对的集合：`{ "id": 1234, "name": "Harry"}`

对于 `ARRAY` 和 `OBJECT` 的内容，有效值可以是基本类型，也可以是另一个复合类型（你可以根据需要嵌套结构）。对于 `OBJECT`，有效的键必须是 `STRING`。请注意，`JSON` `ARRAY` 的元素不必是同质的，也就是说，同一个 `ARRAY` 可以同时包含数字和字符串。

一个有效的 `JSON` 文档需要以复合结构作为顶层值，即要么是 `ARRAY`，要么是 `OBJECT`。

以下是一个从天气 Web 服务获取的、提供指定位置天气状况的有效 `JSON` 文档示例：

```
1   {
2      "current": {
3          "cloud": 75,
4          "condition": {
5              "code": 1183,
6              "icon": "//cdn.apixu.com/weather/64x64/day/296.png",
7              "text": "小阵雨"
8          },
9          "feelslike_c": 8.6,
10          "feelslike_f": 47.5,
11          "humidity": 94,
12          "is_day": 1,
13          "last_updated": "2018-01-18 12:00",
14          "last_updated_epoch": 1516273229,
15          "precip_in": 0.03,
16          "precip_mm": 0.8,
17          "pressure_in": 30.2,
18          "pressure_mb": 1006.0,
19          "temp_c": 11.0,
20          "temp_f": 51.8,
21          "vis_km": 1.5,
22          "vis_miles": 0.0,
23          "wind_degree": 290,
24          "wind_dir": "西北偏西",
25          "wind_kph": 20.2,
26          "wind_mph": 12.5
27      },
28      "location": {
29          "country": "法国",
30          "lat": 48.87,
31          "localtime": "2018-01-18 12:19",
32          "localtime_epoch": 1516274374,
33          "lon": 2.33,
34          "name": "巴黎",
35          "region": "法兰西岛大区",
36          "tz_id": "欧洲/巴黎"
37      }
38   }
```

Vala 包含了针对 `json-glib` 库的绑定，该库可用于编码或解码 `JSON` 文档。我们来看一个示例，该示例从 `stdin` 读取这份天气报告并打印出可读的摘要。

### 示例：JSON 解析器

```
1   var buffer = new uint8[5000];
2   var numRead = stdin.read( buffer, 5000 );
3   var jsonString = (string)buffer;
```

从 `stdin` 获取 `string` 的一种简单方法是使用 `read()` 将其读入字符缓冲区，然后将其视为 `string`。当 `read()` 遇到 EOF 时将终止：

```
1   var root = Json.from_string( jsonString );
```

我们使用静态方便函数 `from_string` 来解析 `jsonString`。在后台，此方法会创建一个 `Json.Parser` 并调用 `load_from_data()`。如果数据是格式良好的 `JSON` 文档，则返回一个表示其根节点的 `Json.Node`（可以是数组或对象）。如果不是，则会引发 `Error`。对于生产就绪的代码，你应该将其包装在 `try`/`catch` 块中。

`json-glib` 将 `JSON` 文档视为包含各个节点的树形数据结构。我们现在将遍历这棵树以提取我们需要的信息。对于输出，我们希望收集以下值：

* `current/condition/text` 包含一个 `STRING`，表示天气状况的人类可读摘要。
* `current/temp_c` 包含一个 `NUMBER`，表示以摄氏度为单位的测量温度。
* `current/feelslike_c` 包含一个 `NUMBER`，表示考虑到其他环境条件后，测量温度的实际体感温度：

```
1  var rootObject = root.get_object();
```

`Json.Node` 包装了 `JSON` 文档树中的一个通用节点，它可以包含任何基本类型或复合类型的值。在我们的例子中，我们知道实际类型（`OBJECT`）；因此我们可以直接从根节点获取 `Json.Object`。如果我们必须处理未知的文档结构，我们可以使用 `type_name()` 来查看 `Json.Node` 包含的值类型：

```
1   var currentObject = rootObject.get_object_member( "current" );
```

方法 `JsonObject.get_object_member(string name)` 读取键 `name` 的值，并返回一个 `Json.Object`（如果该成员确实是 `OBJECT`）。在这里，我们获取包含 `current` 天气数据的 `OBJECT`：

```
1   var conditionObject = currentObject.get_object_member( "condition" );
```

与前面的代码类似，`conditionObject` 现在包含 `condition` `OBJECT`，其中包含当前天气状况的摘要信息：

```
1   var conditionText = conditionObject.get_string_member( "text" );
```

同样，`conditionText` 现在包含一个 `STRING`，表示天气状况的人类可读文本描述：

```
1   var tempC = currentObject.get_double_member( "temp_c" );
2   var feelsLikeC = currentObject.get_double_member( "feelslike_c" );
```

除了 `condition`，`currentObject` 还包含当前天气数据的详细信息，特别是测量温度和体感温度，两者都是 `NUMBER` 成员，在 Vala 中表示为双精度浮点数：

```
1   print( "当前天气状况为'%s'，温度 %.1f°C，体感 %.1f°C\n", conditionText, tempC, feelsLikeC );
```

这里我们组装了最终的字符串。在我的机器上运行此代码会产生以下输出：

```
1   $ cat report.json | vala --pkg=json-glib-1.0 jsonParser.vala
2   当前天气状况为'Partly cloudy'，温度 11.0°C，体感 6.6°C
```

#### 注意

不要忘记提供命令行参数 `--pkg=json-glib-1.0`，因为我们使用了 `json-glib-1.0.vapi` 中定义的实体。如果你遇到如下编译错误：

```
1   jsonParser.vala.BIZ3CZ.c:10:10: 致命错误: 找不到文件 'json-glib/json-glib.h'
2   #include <json-glib/json-glib.h>
3            ^~~~~~~~~~~~~~~~~~~~~~~
4   生成 1 个错误。
5   错误: cc 退出状态码 256
```

说明你的机器上尚未安装 `json-glib` 库。

## GIO

对于更高级别的网络编程，Vala 附带了针对 `gio` 的绑定，这是一个基于 `glib` 的通用输入/输出库。`gio` 包含用于同步和异步（网络）传输的 API，后者对于开发图形用户界面尤其重要。由于这些通常基于事件循环，因此需要非阻塞 API。

作为示例，我们现在将学习如何查询 Web 服务器，具体来说，是一个提供 `JSON` 格式天气报告的 Web 服务，类似于前一部分中介绍的那个。

#### 注意

要在你自己的机器上运行此示例，你需要在 `www.apixu.com` 申请一个 API 密钥——不幸的是，没有不需要帐户就能使用的公共天气预报服务。



### 示例：使用 GIO 的 HTTP 客户端

```
1   var host = "api.apixu.com";
2   var port = 80;
3   var key = "";
4   var city = "Paris";
5   var query = @"/v1/current.json?key=$key&q=$city";
6   var message = @"GET $query HTTP/1.1\r\nHost: $host\r\n\r\n";
```

此处我们指定了要连接的主机和端口，并构建了 HTTP 1.1 的 `GET` 请求：

```
1   GET /v1/current.json?key=&q=Paris
2   Host: api.apixu.com
```

现在我们需要连接到服务器，发送请求，接收并解析响应：

```
1   var resolver = Resolver.get_default();
2   var addresses = resolver.lookup_by_name( host, null );
3   var address = addresses.nth_data( 0 );
4   stderr.printf( @"Resolved $host to $address\n" );
```

如前所述，网络 API 处理的是 IP 地址，而非对人类友好的主机名，因此我们首先要将主机名解析为 IP 地址。`gio` 提供了一个 `Resolver` 类，可用于执行查找。由于每台服务器可能分配有多个 IP 地址，我们取第一个 IP 地址。

#### 注意

您可能会疑惑为什么我们不需要声明 `using Gio` 或添加 `Gio` 前缀：尽管 `gio` 在技术上是一个独立于 `glib` 的库，但它们同属于一个更大的项目，因此在一定程度上是耦合的。这就是 `gio-2.0.vapi` 中的实体被定义在 `GLib` 命名空间下的原因。

```
1   var client = new SocketClient();
2   var addr = new InetSocketAddress( address, port );
3   var conn = client.connect( addr );
4   stderr.printf( @"Connected to $host\n" );
```

HTTP 是一种基于 TCP 的面向连接的协议。`gio` 为这些协议提供了 `SocketClient` 类。`InetSocketAddress` 使用之前解析得到的 `address` 和指定的 `port` 创建。通过 `connect()` 调用，会打开一个 TCP 连接，并将其封装在 `SocketConnection` 类型的返回对象中：

```
1   conn.output_stream.write( message.data );
2   stderr.printf( @"Wrote request $message\n" );
```

`SocketConnection` 派生自 `IOStream`，它封装了一个可供读写传输的流。这里我们使用其 `output_stream` 来发送组装好的 `GET` 请求。由于 `write()` 被设计为同时适用于文本和二进制协议，它接受一个 `uint8[]` 参数——因此我们必须使用 `data` 属性，该属性返回我们 `string` 的实际字节缓冲区：

```
1   var response = new DataInputStream( conn.input_stream );
2   var status_line = response.read_line( null ).strip();
3   stderr.printf( @"Received status line: '$status_line'\n" );
```

为了从响应中读取字节，我们创建了一个 `DataInputStream`，它从连接输入流中读取数据。HTTP 响应的标准格式包含三部分：首先是一个状态行，然后是一些标头行，最后（但不代表不重要）在一个空行之后是响应体：

```
1   HTTP/1.1  
2   : 
3   ... (更多标头)

```

我们使用 `read_line()` 读取第一行，`strip()` 去除所有空白，并将其赋值给变量 `status_line`：

```
1   if ( ! ( "200" in status_line ) )
2   {
3   error( "Service did not answer with 200 OK" );
4   }
```

我们刚刚读取的 HTTP `status_line` 指示了实际的 HTTP 请求是否已正确处理。状态码 `200` 表示成功结果。

随后，我们读取并解析标头行，以获取 HTTP 体的实际内容长度：

```
1   var headers = new HashTable( str_hash, str_equal );
2   var line = "";
3   while ( line != "\r" )
4   {
5       line = response.read_line( null );
6       var headerComponents = line.strip().split( ":", 2 );
7       if ( headerComponents.length == 2 )
8       {
9           var header = headerComponents[0].strip();
10           var value = headerComponents[1].strip();
11           headers[ header ] = value;
12           stderr.printf( @"Got Header: $header = $value\n" );
13       }
14   }
15   var contentLength = headers[ "Content-Length" ].to_int();
```

尽管这个简单的示例没有使用超过一行的标头，但我们还是讨论一下如何将所有标头存储在一个数据结构中：

```
1   var headers = new HashTable( str_hash, str_equal );
```

由于 HTTP 标头行本质上是没有固定顺序的键/值对，因此 `HashTable` 似乎是合适的。`HashTable` 是一个泛型数据类型；因此我们必须提供键的类型（`string`）、值的类型（也是 `string`）以及用于哈希和比较值的匹配函数。

对于最基本的类型，`glib` 已经提供了足够的辅助函数来进行哈希和比较操作，例如对于字符串有 `str_hash` 和 `str_equal`。对于自定义数据类型，您需要提供自己的函数：

```
1   while ( line != "\r" )
2   {
3       line = response.read_line( null );
```

我们循环遍历所有行，直到遇到空行，这标志着 HTTP 响应中标头部分的结束。请注意，尽管 HTTP 行终止符是 `\r\n`，但我们在这里只将行与 `\r` 进行比较，因为 `read_line()` 已经吞掉了 `\n`：

```
1   var headerComponents = line.strip().split( ":", 2 );
2   if ( headerComponents.length == 2 )
3   {
4       var header = headerComponents[0].strip();
5       var value = headerComponents[1].strip();
```

根据 HTTP 定义，标头行使用冒号（`:`）分隔键和值部分；因此我们 `split()` 每个字符串，最多得到两个部分。如果得到了格式正确的标头行，我们就从组件数组中获取标头名称和标头值。我们不在意前导或尾随的空白，因此对这两个值都调用了 `strip()`：

```
1           headers[ header ] = value;
2           stderr.printf( @"Got Header: $header = $value\n" );
3       }
4   }
5   var contentLength = headers[ "Content-Length" ].to_int();
```

Vala 支持对 `HashTable` 对象使用下标运算符。我们用此来查找 HTTP 体的内容长度——根据定义，该长度包含在 `Content-Length` 标头中。我们也可以仅通过键来探查任何其他标头：

```
1   var jsonResponse = new uint8[ contentLength ];
2   size_t actualLength = 0;
3   response.read_all( jsonResponse, out actualLength );
```

在 HTTP 标头部分之后，HTTP 响应的主体部分开始。由于我们已经知道（通过查看 `Content-Length` 标头）期望接收多少字节，我们分配一个足够长度的缓冲区，并使用 `read_all()` 读取期望的最大字节数：

```
1   stderr.printf( @"Got $contentLength bytes of JSON response: %s\n", jsonResponse );
2   stdout.printf( @"%s", jsonResponse );
```

为了允许进一步处理 `jsonResponse`，我们将其打印到标准输出。在我的机器上运行此代码会产生以下结果（是的，又一个德国寒冷多风的普通日子）：

```
1   $ ./weatherClient | ./jsonParser
2   Current condition is 'Partly cloudy' with 11.0°C, feeling like 6.6°C
```

## libsoup

在上一节中，我们手动构建了 HTTP 请求负载。使用 [`libsoup`](https://wiki.gnome.org/action/show/Projects/libsoup) 可以实现更高层次的抽象，它是 GNOME 的一个 HTTP 库。

作为使用 `libsoup` 的一个例子，现在我们将编写一个 HTTP 客户端，它使用 [`api.ipify.org`](https://www.ipify.org) 的 Web 服务来收集我们公网可见的 IP 地址。



### 示例：使用 libsoup 的 HTTP 客户端

```
1   var url = "https://api.ipify.org?format=text";
```

ipify 的 API 允许指定输出格式。除其他格式外，它们还支持纯文本和 JSON。由于我们已经演示了如何与 JSON Web 服务通信，因此不必再次展示，而是直接请求一个纯文本结果：

```
1   var session = new Soup.Session();
```

在使用 `libsoup` 时，首先需要创建的是一个 `Soup.Session` 对象：

```
1   var message = new Soup.Message( "GET", url );
```

`Soup.Message` 是对 HTTP 请求的抽象。这里我们使用指定的 `url` 创建一个 GET 请求：

```
1   session.send_message( message );
```

一个 `session` 对象允许我们向单个或多个主机发送任意数量的消息。`send_message` 发送消息并阻塞后续处理，直到收到应答：

```
1   var body = (string) message.response_body.data;
2   print( @"我的公网 IP 地址是 '$body'\n" );
```

响应数据包含在 `response_body` 中，它是一个 `Soup.MessageBody` 类型的对象。它在 `data` 中提供响应字节，并在 `length` 中提供相应的长度。

在我的机器上运行这个程序（别忘了添加必要的 `--pkg` 命令行参数）会得到以下输出：

```
1   $ vala --pkg=libsoup-2.4 ipifyClient.vala
2   我的公网 IP 地址是 '130.180.126.235'
```

请注意，使用 `libsoup` 为我们节省了多少代码行，省去了我们解析 IP 地址和手动构建 HTTP 请求的麻烦。

## 总结

在本章中，我们介绍了使用 Vala 进行网络编程。我们从使用 POSIX API 与 NTP 服务器通信开始，接着使用 `gio` 通过 HTTP 下载 JSON 天气报告，最后以使用高级库 `libsoup` 结束。

