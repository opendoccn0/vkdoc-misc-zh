# 7. DBus

> *我曾经当过几周的柠檬。在那段时间里，我通过跳进跳出金汤力来让自己保持愉悦。*
> 
> —道格拉斯·亚当斯，《银河系漫游指南》

本章讲述使用 Vala 进行 DBus 编程。在简要概述 DBus 核心概念之后，我们将展示如何开发 DBus 客户端和 DBus 服务器。

## 引言

一个典型的（UNIX）桌面环境，例如 GNOME 或 KDE，由许多相互协作的应用程序和服务组成，允许用户完成他们的任务。

即使是单个应用程序，有时也会分布在多个进程中，例如，后端（守护进程）和前端（UI）进程。这些组件通常必须使用共享协议相互通信。很长一段时间里，开发者使用平台内置机制（如共享内存、消息队列、管道或 Unix 域套接字）来实现这一点。

随着越来越多的应用程序专门为某个桌面环境编写，用户一直渴望能找到一种方法，可以混合搭配来自不同环境的应用程序。为了实现这一点，[freedesktop.org](http://www.freedesktop.org/) 项目实现了 DBus，一个开放的*进程间通信协议（IPC）*，随后被许多项目采纳为明确的通信标准——其中 GNOME 和 KDE 扮演了领导角色。

如今，DBus 已成为许多类似 UNIX 平台上的标准 IPC。许多应用程序都提供 DBus 接口来控制或编写其行为脚本。相应的绑定可用于许多语言和环境，包括 `glib`——因此也包括 Vala。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


## 概念

DBus 基于客户端/服务器范式——服务器提供服务，客户端可以消费这些服务。有两种通信方案：一种是*双向*方案，用于请求/响应模式的交互；另一种是*单向*方案，提供订阅服务，参与者可以向“感兴趣的”客户端广播信息。

DBus 实现了一个数据总线系统，参与者数量不限。在能够发送和/或接收消息之前，进程需要先向总线注册。有一个中心进程（称为 `dbus` 守护进程）负责提供总线以及消息分发。

虽然不是强制性的，但大多数类 Unix 多用户平台都区分 DBus *系统总线* 和 DBus *会话总线*：

-   **系统总线**：每台机器只运行一个系统总线。访问系统总线提供的服务需要通过匹配的授权凭证。
-   **会话总线**：每个用户会话（由登录进程启动）都会获得一个专用的会话总线。

在讨论核心概念之前，让我介绍一下一个用于与 DBus 通信的有用命令行工具：[`mdbus2`](https://github.com/freesmartphone/mdbus)。请花点时间在你的机器上安装它。

### 总线名称

*总线名称* 是任何通过 DBus 通信的进程在总线范围内的唯一标识。有*匿名*和*知名*两种总线名称：

-   **匿名**总线名称由一个冒号（`:`）字符后跟一系列数字和点组成，例如 `:12.123`。
-   **知名**总线名称可以包含字母数字字符和点。默认情况下，使用反向域名表示法，例如 `org.freesmartphone.ogsmd`。

当一个进程连接到总线时，它会被分配一个匿名的总线名称，称为*唯一连接名称*。这些名称在总线守护进程的生命周期内永远不会被重用——也就是说，你可以确信给定的名称始终指向同一个应用程序。

为了提供服务，一个进程可以请求拥有额外的、知名的总线名称。其他应用程序可以通过向此总线名称发送消息来使用这些服务，而无需知道是哪个进程实际拥有该名称。

你可以调用 `mdbus2` 来列出当前在 DBus 上注册的所有总线名称。请注意，当不带 `-s` 参数运行时，它会查询会话总线。

在我的机器（运行 [Linux Mint](https://linuxmint.com/) 发行版）上，`mdbus2` 产生以下输出：

```
1   $ mdbus2
2   com.canonical.indicator.application
3   com.canonical.indicator.sound
4   com.ubuntu.Upstart
5   org.PulseAudio1
6   org.a11y.Bus
7   org.freedesktop.DBus
8   org.freedesktop.Notifications
9   org.freedesktop.PowerManagement
10  org.freedesktop.network-manager-applet
11  org.freedesktop.secrets
12  org.freedesktop.thumbnails.Cache1
13  org.freedesktop.thumbnails.Manager1
14  org.freedesktop.thumbnails.Thumbnailer1
15  org.gnome.keyring
16  org.gtk.vfs.AfcVolumeMonitor
17  org.gtk.vfs.Daemon
18  org.gtk.vfs.GPhoto2VolumeMonitor
19  org.gtk.vfs.GoaVolumeMonitor
20  org.gtk.vfs.MTPVolumeMonitor
21  org.gtk.vfs.UDisks2VolumeMonitor
22  org.gtk.vfs.UDisks2VolumeMonitor
23  org.kde.StatusNotifierWatcher
24  org.pulseaudio.Server
25  org.xfce.FileManager
26  org.xfce.Panel
27  org.xfce.PowerManager
28  org.xfce.SessionManager
29  org.xfce.SettingsDaemon
30  org.xfce.Terminal5
31  org.xfce.Thunar
32  org.xfce.Xfconf
33  org.xfce.xfdesktop
```

### 对象路径

对象路径是 DBus 对象（实现服务）的通信地址。对象路径以斜杠（`/`）开头，后跟一系列由斜杠分隔的、包含字母数字字符的路径组件，例如 `/org/freesmartphone/phone/0`。对象路径看起来像文件系统路径名，并且用途类似，即组织命名空间。对于任何总线名称，都可以注册无限数量的对象（由其各自的对象路径标识）。

你可以使用 `mdbus2` 列出从给定总线名称注册的所有对象路径：

```
1   $ mdbus2 org.xfce.Terminal5
2   /
3   /org
4   /org/xfce
5   /org/xfce/Terminal
```

### 接口

接口描述了服务的通信语法。通信通过*方法调用*、*属性*和*信号*进行：

-   **方法调用** 是两个（不一定不同）进程之间的点对点通信。
-   **属性** 是由服务暴露的变量。它们的值可以通过 getter 和 setter 方法调用来访问。
-   **信号** 是点对多点通信，由一个进程发起并广播给多个其他进程。

方法调用可以具有多个参数，其方向为 `in`、`out` 和 `inout`。对属性的访问可以通过限定符 `read`、`write` 或 `readwrite` 进行限制。信号只能有`in`参数，因为没有“返回值”。

你可以使用 `mdbus2` 来显示对象提供的接口：

```
1   $ mdbus2 org.xfce.Terminal5 /org/xfce/Terminal
2   [METHOD]   org.freedesktop.DBus.Properties.Get(s:interface_name, s: property_name) -> (v:value)
3   [METHOD]   org.freedesktop.DBus.Properties.GetAll(s:interface_name) -> (a{sv}:properties)
4   [METHOD]   org.freedesktop.DBus.Properties.Set(s:interface_name, s: property_name, v:value) -> ()
5   [SIGNAL]   org.freedesktop.DBus.Properties.PropertiesChanged(s: interface_name, a{sv}:changed_properties, as:invalidated_properties)
6   [METHOD]   org.freedesktop.DBus.Introspectable.Introspect() -> (s: xml_data)
7   [METHOD]   org.freedesktop.DBus.Peer.Ping() -> ()
8   [METHOD]   org.freedesktop.DBus.Peer.GetMachineId() -> (s:machine_uuid)
9   [METHOD]   org.xfce.Terminal5.Launch(u:uid, ay:display-name, aay:argv) -> ()
```

### 类型系统

消息和信号参数遵循一个类型系统，在该系统中，各种类型的值被序列化为称为标准*线格式*的字节序列。将值从某种其他表示形式转换为线格式称为*编组*，而将其从线格式转换回来称为*解组*。

DBus 知道多种类型，这些类型被映射到相应编程语言的基本类型和复合类型。

### 错误处理

DBus 有一种简单的错误处理方式。DBus 方法调用不是成功返回，而是可以返回一条错误消息。这样的错误消息是文本形式的，并应指示发生了什么情况。错误消息可以包含字母数字字符、点和下划线——按照惯例，它们使用反向域名地址风格。DBus 本身定义了许多预定义的系统错误，例如 `org.freedesktop.DBus.Error.ServiceUnknown`。

## Vala 中的 DBus

对 DBus 的支持是通过 `gio` 库实现的。`gio` 中处理 DBus 的部分有时也称为 `gdbus`。Vala 包含对编写 DBus 客户端和 DBus 服务器的支持。我们将展示如何做到这两点。

作为一个实际示例，我们将扩展 NetRadio，这是我们在第 6 章中实现的互联网流媒体广播应用程序：如果我们能够从另一个进程（例如命令行程序）远程控制这个应用程序，那会不会很有帮助？为了实现这一点，我们需要遵循三个步骤：

1.  设计一个小型接口，其中包含用于浏览流派和电台以及切换播放/暂停的 API。
2.  编写实现此接口的方法，并用一个监听调用的 DBus 服务器扩展 NetRadio。
3.  编写一个使用 DBus 客户端 API 与 NetRadio 通信的命令行程序。让我们从设计 DBus 接口开始。



### DBus 接口

我们需要指定总线名称、服务对象的挂载点以及方法签名。对于总线名称和接口前缀，我们使用 `de.vanille.NetRadio`（遵循 DBus 推荐的逆域名表示法）。对象路径将为 `/`。

为了实现 NetRadio 的远程控制，我们需要以下方法：

- `ListGenres` 应返回一个列表，列表中每项包含一个流派 ID 及其文字描述。
- `ListStations` 应接收一个流派 ID，并返回电台列表。当流派 ID 未知时，应抛出错误。
- `PlayStation` 应接收一个流派 ID 和一个电台 ID，并开始流式播放。当流派 ID 或电台 ID 未知，或者该电台 ID 对于给定流派 ID 无效时，应抛出错误。
- `Stop` 应停止流式播放。

在 DBus 表示法中，`a` 代表数组，`i` 代表整数，`s` 代表字符串。由此得到以下 API：

```
1   de.vanille.NetRadio.ListGenres() -> a(is)
2   de.vanille.NetRadio.ListStations(i) -> a(is)
3   de.vanille.NetRadio.PlayStation(ii) -> ()
4   de.vanille.NetRadio.Stop() -> ()
```

为了处理这样的接口，DBus 规定了一种专用文件格式，称为 *DBus 接口文件*。DBus 接口文件是一个 XML 文件，用于描述一个或多个 DBus 接口。该格式在 DBus 规范中被标准化，并得到 [gdbus-codegen](https://developer.gnome.org/gio/stable/gdbus-codegen.html) 等工具的支持，而与 Vala 更相关的是 [vala-dbus-binding-tool](https://github.com/freesmartphone/vala-dbus-binding-tool)。

以下是针对我们提议的 API 的 DBus 接口文件：

```

```

#### 注意

遗憾的是，官方 DBus 规范缺少在 XML 接口文件中提供错误信息的标准；因此，我们在这里使用了 [freesmartphone.​org](http://www.freesmartphone.org/) 项目提出的扩展。

### 示例：DBus 服务器

为了开发 DBus 服务器，我们需要一个与 DBus 接口相似的 Vala **接口**。`vala-dbus-binding-tool` 可以读取 DBus XML 接口文件并为我们构建必要的 `.vala` 文件；不过我们也可以手动完成，如下所示。

由于我们计划返回包含数字 ID 和字符串的流派列表和电台列表，让我们定义一个匹配的结构体：

```
1   public struct Item
2   {
3       public int id;
4       public string name;
5   }
```

当遇到无效的流派或电台 ID 时，我们希望抛出错误：

```
1   [DBus (name = "de.vanille.NetRadio")]
2   public errordomain NetRadioError
3   {
4       [DBus (name = "InvalidGenre")]
5       INVALID_GENRE,
6       [DBus (name = "InvalidStation")]
7       INVALID_STATION
8   }
```

这定义了一个包含两个错误的自定义错误域 `NetRadioError`，并通过代码属性提供了必要的 DBus 元数据（请参见后续讨论）。现在，考虑以下接口：

```
1   [DBus (name = "de.vanille.NetRadio")]
2   public interface NetRadioDBusInterface : Object
3   {
4       [DBus (name = "ListGenres")]
5       public abstract async Item[] listGenres() throws DBusError, IOError ;

7       [DBus (name = "ListStations")]
8       public abstract async Item[] listStations( int id ) throws NetRadioError, DBusError, IOError;

10       [DBus (name = "PlayStation")]
11       public abstract async void playStation( int genre, int station ) throws NetRadioError, DBusError, IOError;

13       [DBus (name = "Stop")]
14       public abstract async void stop() throws DBusError, IOError;
15   }
```

这看起来与“普通”的 Vala 接口非常相似——一个显著的区别是 `[DBus ( name=...)]` 代码属性，它用必要的 DBus 元数据扩充了接口声明：

```
1   [DBus (name = "de.vanille.NetRadio")]
2   public interface NetRadioDBusInterface : Object
```

这为 Vala 接口设置了一个 DBus 接口名称。请注意，Vala DBus 接口需要派生自 `GLib.Object`。虽然 DBus 名称和接口名称不必匹配，但保持它们相似是有意义的：

```
1   [DBus (name = "ListGenres")]
2   public abstract async Item[] listGenres() throws DBusError, IOError;
```

这为 Vala 方法声明了 DBus 方法名称。由于我们在此定义了一个**接口**，该方法被声明为**抽象**方法。它也是一个 `async` 异步方法。虽然你*可以*定义同步的 DBus 接口，但由于 DBus 的工作方式，DBus 消息处理本质上是异步的。异步 DBus 接口被映射到异步 Vala 接口。无论如何，它们更适合 UI 应用程序，因为它们不会阻塞主循环。

方法 `ListStations` 和 `PlayStation` 可能会因特定域的错误而失败。因此，我们必须指定我们的自定义错误域 `NetRadioError`，另外还需要指定 `glib` 定义的两个错误域。虽然 Vala 尚未强制要求，但不要忘记 `DBusError` 和 `IOError` 这两个错误域是很重要的：

1.  `DBusError` 可能由上层引发，例如当你在 DBus 对象上调用未注册的方法时，会引发 `DBusError.UNKNOWN_METHOD`。
2.  `IOError` 可能由下层引发，例如当找不到 DBus 消息总线守护进程本身时。

由于 DBus 是进程间通信，方法调用失败的方式有很多种。确保在你的 DBus 接口中设计特定于域的错误域，并在你的 DBus 客户端代码中处理所有错误。


```markdown

#### 注意

我们的 Vala **接口** `NetRadioDBusInterface` 不仅对 DBus 服务器代码有用，对用 Vala 编写 DBus 客户端也很有帮助。其他编程语言的客户端可以直接使用 DBus XML 内省文件，或使用自定义工具创建代码存根。

为了将 DBus 代码与应用程序的其他部分分离，我们决定在新的控制器类 `DBusServer` 中实现该接口：

```
1   const string NetRadioBusName = "de.vanille.NetRadio";
2   const string NetRadioPath = "/";

4   public class DBusServer : Object, NetRadioDBusInterface
5   {
6       private HashTable _knownStations;
7   }
```

在定义了总线名称和对象路径的字符串常量后，我们声明了 `DBusServer` 类，它继承自 `GLib.Object` 和 `NetRadioDbusInterface`（参见前文代码）。我们持有一个 `GLib.HashTable`，包含 `string` 类型的键和 `StationModel` 类型的值，这样可以通过指定流派 ID 和电台 ID 来播放电台：

```
1   public DBusServer()
2   {
3       _knownStations = new HashTable( str_hash, str_equal );
```

在构造函数中，我们创建了一个哈希表的实例。在进入实际的 DBus 接口之前，我们需要确保注册了一个众所周知的（well-known）总线名称：

```
1       Bus.own_name(
2         BusType.SESSION,
3         NetRadioBusName,
4         BusNameOwnerFlags.NONE,
5         onBusAcquired,
6         () => {},
7         () => warning( @"Could not acquire name $NetRadioBusName, the DBus interface will not be available!" )
8       );
9   }
```

在构造函数中，我们通过调用 `GLib.Bus.own_name()` 尝试注册总线名称。该方法接受以下六个参数：

1.  `GLib.BusType` 是我们连接的总线类型，`SESSION` 用于会话总线，`SYSTEM` 用于系统总线。
2.  `NetRadioBusName` 包含我们想要注册的众所周知的总线名称。
3.  `BusNameOwnerFlags` 允许调整在其他人已经拥有或尝试注册相同名称时的行为。
4.  `onBusAcquired` 是一个委托，当与总线的连接建立时被调用。
5.  可以指定另一个委托，当众所周知的总线名称成功注册时调用。我们在示例中未使用它，因此提供了一个空闭包。
6.  最后一个参数是一个委托，在无法注册众所周知的名称时被调用。

这里我们只显示一个警告：

```
1   void onBusAcquired( DBusConnection conn )
2   {
3       try
4       {
5         conn.register_object( NetRadioPath, this );
6       }
7       catch ( IOError e )
8       {
9           error( @"Could not acquire path $NetRadioPath: $(e.message)" );
10       }
11       print( @"DBus Server is now listening on $NetRadioBusName $NetRadioPath...\n" );
12   }
```

`conn`_ection_ 与总线建立连接后会调用此方法。我们尝试在 `NetRadioPath` 上注册我们的服务。除了期望的对象路径和实际的实例（即成为服务对象，处理方法调用）之外，方法 `register_object()` 还接受一个包含接口名称的泛型参数——在我们的例子中是 `NetRadioDBusInterface`。

与许多 DBus 操作一样，`register_object()` 可能会失败；因此处理像 `GLib.IOError` 这样的错误非常重要。

#### 注意

对象路径注册和注册众所周知的名称互不依赖。由于每个 DBus 参与者至少有一个名称，即使注册（额外的）众所周知的名称失败，注册对象路径也可能成功。

在实现 DBus 接口之前，让我们修改先前编写的控制器类 `DirectoryClient` 和 `PlayerController` 中的一处。DBus 接口实现对控制器类的方法进行调用。为此，它需要两者的引用。在上一章中，`MainWindow` 持有 `PlayerController` 的实例，而 `PlayerController` 自身持有 `DirectoryClient` 的实例。

由于我们的类 `DBusServer` 也需要这些引用，我们可以创建额外的实例，或者找到重用现有实例的方法。至少对于 `PlayerController`，创建多个实例没有意义，因为我们只有一个音频输出，并且不希望出现多个流同时播放的混乱情况。因此，将每个控制器类设计为 *单例（singleton）* 可能很有用。单例是一种面向对象架构模式，确保一个类只创建一个实例，并提供一种集中访问该实例的方式。在 Vala 中实现单例很简单：^(³³)

```
1   public class SomeClass : Object
2   {
3       private static SomeClass __instance;

5       private SomeClass() { ... };

7       public static sharedInstance()
8       {
9           if ( __instance == null )
10           {
11               __instance = new SomeClass();
12           }
13           return __instance;
14       }
15   }
```

为了确保只创建一个实例，我们将构造函数声明为 **私有**，并创建一个成员变量来保存我们的共享实例。静态方法 `sharedInstance()` 随后检查唯一的实例是否已经创建。这样，任何人都可以使用 `SomeClass.sharedInstance()` 获取单例的引用。注意，这对 `PlayerController` 和 `DirectoryClient` 都适用。

现在让我们实现实际的 DBus 接口——我们需要为方法 `listGenres()`、`listStations()`、`playStation()` 和 `stop()` 编写代码：

```
1   public async Item[] listGenres() throws DBusError, IOError
2   {
3       var genres = yield DirectoryClient.sharedInstance().loadGenres();
4       var items = new Item[genres.length] {};
5       for ( int i = 0; i < genres.length; ++i )
6       {
7           items[i] = Item() { id = i, name = genres[i].title };
8       }
9       return items;
10   }
```

这里，我们在 `DirectoryClient` 的共享实例上调用（异步）方法 `loadGenres()`，使用 `yield`，这会暂时挂起此方法的执行，直到结果可用。

与我们定义的接口一致，我们不希望通过 DBus 返回完整的 `GenreModel` 对象，而是创建一个 `Item` 结构数组来保存索引和相应的流派标题：

```
1   public async Item[] listStations( int id ) throws NetRadioError, DBusError, IOError
2   {
3       var genre = new GenreModel( id );
4       var stations = yield DirectoryClient.sharedInstance().loadStations( genre );
5       if ( stations == null )
6       {
7           throw new NetRadioError.INVALID_GENRE( @"Genre id $id is invalid" );
8       }
9       var items = new Item[stations.length] {};
10       for ( int i = 0; i < stations.length; ++i )
11       {
12           var station = stations[i];
13           var key = @"$id.$i";
14           _knownStations[key] = station;
15           items[i] = Item() { id = i, name = station.name };
16       }
17       return items;
18   }
```

```


`listStations()`方法与此非常相似；不过，当我们遍历从`DirectoryClient`接收到的`stations`时，我们会将已知的站点存入`_knownStations`哈希表。`DirectoryClient`的`loadStations()`方法不接收类型`id`参数，而是接收一个`GenreModel`实例，因此我们必须提前创建该实例。

如果我们没有从`DirectoryClient`获得有效的站点数组，那么提供的类型`id`必定^(³⁴)是无效的；因此我们在此处**抛出**错误`NetRadioError.INVALID_GENRE`：

```
1   public async void playStation( int genre, int station ) throws NetRadioError, DBusError, IOError
2   {
3       var key = @"$genre.$station";
4       var theStation = _knownStations[key];
5       if ( theStation != null )
6       {
7           PlayerController.sharedInstance().playStation( theStation );
8       }
9       else
10      {
11          throw new NetRadioError.INVALID_STATION( @"Can't find a station for genre id $genre and station id $station" );
12      }
13  }
```

我们尝试根据`genre`和`station` ID 在哈希表`_knownStations`中查找请求的`StationModel`对象。如果找到站点，就将其交给`DirectoryClient`。如果没有找到站点，则引发`NetRadioError`错误。

现在，既然`DBusServer`已经实现，我们需要实例化这个对象。一个合适的位置是在主程序`netRadio.vala`中——即在`activate()`方法中创建`MainWindow`类之后立即进行：

```
1   protected override void activate()
2   {
3       Gtk.ApplicationWindow window = new MainWindow( this, "NetRadio – Streaming Internet Radio!" );
4       window.set_border_width( 10 );
5       window.set_default_size( 500, 800 );
6       window.show_all();

8       new DBusServer();
9   }
```

至此，我们在 DBus 服务器上的工作就结束了。

在编写专用客户端与其通信之前，我们先测试一下这个服务器。同样，我们可以使用`mdbus2`来完成：

```
1   $ mdbus2 de.vanille.NetRadio
2   /
3   /de
4   /de/vanille
5   /de/vanille/valabook
6   /de/vanille/valabook/NetRadio
7   /de/vanille/valabook/NetRadio/window
8   /de/vanille/valabook/NetRadio/window/1
```

您可能没想到会看到这么多对象路径——这是因为 GTK+为每个实例化的`Gtk.ApplicationWindow`注册了一个对象路径，并提供基本的脚本编写功能。目前，我们只关心根节点“/”提供的所有内容，因为这是我们注册实现了`de.vanille.NetRadio`接口的对象的位置。列出根节点的可用对象路径：

```
1   $ mdbus2 org.vanille.NetRadio /
2   [METHOD]   org.freedesktop.DBus.Properties.Get(s:interface_name, s: property_name) -> (v:value)
3   [METHOD]   org.freedesktop.DBus.Properties.GetAll(s:interface_name) -> (a{sv}:properties)
4   [METHOD]   org.freedesktop.DBus.Properties.Set(s:interface_name, s: property_name, v:value) -> ()
5   [SIGNAL]   org.freedesktop.DBus.Properties.PropertiesChanged(s: interface_name, a{sv}:changed_properties, as:invalidated_properties)
6   [METHOD]   org.freedesktop.DBus.Introspectable.Introspect() -> (s: xml_data)
7   [METHOD]   org.freedesktop.DBus.Peer.Ping() -> ()
8   [METHOD]   org.freedesktop.DBus.Peer.GetMachineId() -> (s:machine_uuid)
9   [METHOD]   de.vanille.NetRadio.ListGenres() -> (a(is):result)
10  [METHOD]   de.vanille.NetRadio.ListStations(i:id) -> (a(is):result)
11  [METHOD]   de.vanille.NetRadio.PlayStation(i:genre, i:station) -> ()
12  [METHOD]   de.vanille.NetRadio.Stop() -> ()
```

同样，内容比预期的要多一点：任何带有`org.freedesktop.DBus`前缀的方法或信号都是标准（元）接口的一部分，由 DBus 为总线上的每个对象实现。幸运的是，我们的`de.vanille.NetRadio`接口也存在：

```
1   $ mdbus2 de.vanille.NetRadio / de.vanille.NetRadio.ListGenres
2   ([(0, 'Adult Contemporary'), (1, 'Classical'), (2, 'Country'), (3, 'Decades'), (4, 'Electronic'), (5, 'Folk'), (6, 'International'), (7, 'Jazz'), (8, 'Misc'), (9, 'Pop'), (10, 'R&B/Urban'), (11, 'Rap'), (12, 'Reggae'), (13, 'Rock'), (14, 'Talk & Speech')],)
```

列出类型可以正常工作。

```
1   $ mdbus2 de.vanille.NetRadio / de.vanille.NetRadio.ListStations 4
2   ([(0, 'Radio Kontho'), (1, 'Славянский Мир'), (2, 'Art Bell Classics'), (3, 'Buena Vibra Radio'), (4, 'Of Service To Others Network'), (5, 'Radio Brocken Kinderzeit'), (6, 'Dala FM Kano'), (7, 'Freedom Radio'), (8, 'Muallim Radio'), (9, 'Anika Radio'), (10, 'Path Radio'), (11, 'Red Rose Fm'), (12, 'Radio Biafra International'), (13, 'Sawt Al Mustaqbal'), (14, 'BBS Radio'), (15, 'Remix Radio'), (16, 'Garkuwa FM 95.5 Sokoto'), (17, 'Pulse Talk Radio'), (18, 'Route 66 Radio'), (19, 'Idiot Radio Network')],)
```

列出有效类型的站点同样可以正常工作。让我们通过提供一个无效的类型 ID 来触发一个错误：

```
1   $ mdbus2 de.vanille.NetRadio / de.vanille.NetRadio.PlayStation 99 3
2   [ERR]: GDBus.Error:de.vanille.NetRadio.InvalidStation: No station found with genre id 99 and station id 3
```

最后，让我们尝试播放一个站点：

```
1   $ mdbus2 de.vanille.NetRadio / de.vanille.NetRadio.PlayStation 4 0
2   ()
```

该调用返回了预期的（成功）空响应并启动了流媒体播放（我可以听到它在播放，请相信我）。



### 示例：DBus 客户端

为简化演示，我们将实现一个小型命令行应用程序，支持列出音乐流派、列出电台、播放和暂停操作。

在 Vala 中编写 DBus 客户端非常直接：首先，你需要从 DBus 守护进程获取一个实现了所需接口的代理对象。之后，对该接口的每个方法调用都会被转换为实际的 DBus 消息。这包括错误处理、信号发射和属性查询：

```
1   MainLoop loop;

3   public class NetRadioClient : Object
4   {
5       NetRadioDBusInterface netRadioServerProxy;
6   }
```

尽管此应用程序并非 UI 应用，但我们仍将使用异步方法——除非我们拥有一个主`循环`，否则这些方法将无法工作。

`NetRadioClient`类继承自`GLib.Object`，并将接口代理`NetRadioDBusInterface`作为私有成员变量。要填充此代理对象，我们需要与`dbus`守护进程通信。我们可以在构造函数中完成此操作；但更推荐为此编写一个专用方法，因为构造函数不应失败或抛出错误：

```
1   public bool init()
2   {
3       try
4       {
5           netRadioServerProxy = Bus.get_proxy_sync(
6             BusType.SESSION,
7             "org.vanille.NetRadio",
8             "/" );
9       }
10       catch ( IOError e )
11       {
12           print( @"无法创建代理: $(e.message)" );
13           return false;
14       }

16       return true;
17   }
```

在初始化过程中，我们尝试从`GLib.Bus`获取代理对象。这可以通过同步或异步方式实现。为简单起见，我们在此使用同步接口`get_proxy_sync()`。此方法需要指定代理的总线类型、总线名称和对象路径。请始终记住：每次 DBus 操作都可能失败，因此我们需要处理所有潜在错误。

该类的公共 API 将包含四个方法：

1.  `listGenres()`

2.  `listStations(int genre)`

3.  `playStation(int genre, int station)`

4.  `stop()`

我们倾向于编写异步方法，因为在接口`NetRadioDBusInterface`中也定义了异步 DBus 方法：

```
1   public async void listGenres()
2   {
3       try
4       {
5           var items = yield netRadioServerProxy.listGenres();
6           foreach ( var item in items )
7           {
8               print( "%03d: %s\n", item.id, item.name );
9           }
10       }
11       catch ( Error e )
12       {
13           print( @"无法列出流派: $(e.message)" );
14       }
15       loop.quit();
16   }
```

要获取流派列表，我们调用 DBus 方法`listGenres()`，然后逐行打印输出。方法执行完毕后，我们指示主`循环`执行`quit`。请注意错误处理：

```
1   public async void listStations( int genre )
2   {
3       try
4       {
5           var items = yield netRadioServerProxy.listStations( genre );
6           foreach ( var item in items )
7           {
8               print( "%03d: %s\n", item.id, item.name );
9           }
10       }
11       catch ( Error e )
12       {
13           print( @"无法列出电台: $(e.message)" );
14       }
15       loop.quit();
16   }
```

列出电台的工作方式类似，不过需要提供一个流派 ID：

```
1   public async void playStation( int genre, int station )
2   {
3       try
4       {
5           yield netRadioServerProxy.playStation( genre, station );
6       }
7       catch ( Error e )
8       {
9           print( @"无法播放电台: $(e.message)" );
10       }
11       loop.quit();
12   }
```

播放电台时同样如此。

```
1   public async void stop()
2   {
3       try
4       {
5           yield netRadioServerProxy.stop();
6       }
7       catch ( Error e )
8       {
9           print( @"无法停止: $(e.message)" );
10       }
11       loop.quit();
12   }
```

停止操作也是如此。

现在让我们进入`main()`函数：

```
1   int main( string[] args )
2   {
3       var client = new NetRadioClient();
4       if ( !client.init() )
5       {
6           return -1;
7       }

9       if ( args.length  [param] [param]\n", args[0] );
12           return -1;
13       }
```

实例化我们刚编写的类后，调用`init()`检查初始化是否成功。如果出现错误（例如，没有实现所需接口的 DBus 服务器，或 DBus 完全不可用），我们将返回 POSIX 错误代码`-1`：

```
1       switch ( args[1] )
2       {
3           case "lg":
4               client.listGenres();
5               break;

7           case "ls":
8               var genre = int.parse( args[2] );
9               client.listStations( genre );
10               break;

12           case "play":
13               var genre = int.parse( args[2] );
14               var station = int.parse( args[3] );
15               client.playStation( genre, station );
16               break;

18           case "stop":
19               client.stop();
20               break;

22           default:
23               print( "未知命令: %s\n", args[1] );
24               break;
25       }
```

我们检查命令行参数并决定调用哪个方法。请注意，此处我们从同步方法中调用了异步方法。此时主循环尚未运行，这意味着该次方法调用仅将方法安排为“稍后”执行（即，一旦主循环启动后）：

```
1       loop = new MainLoop();
2       loop.run();

4       return 0;
5   }
```

最后但同样重要的是，实例化`MainLoop`并运行。

在测试我们新的 DBus NetRadio 客户端之前，请记得先启动 UI 应用程序，因为后者同时也是我们的 DBus 服务器。否则，`get_proxy_sync()`将抛出错误：

```
1   $ ./netradio-client lg
2   000: 成人当代
3   001: 古典
4   002: 乡村
5   003: 年代
6   004: 电子
7   005: 民谣
8   006: 国际
9   007: 爵士
10   008: 杂项
11   009: 流行
12   010: R&B/都市
13   011: 说唱
14   012: 雷鬼
15   013: 摇滚
16   014: 谈话与演讲
```

列出主要流派工作正常。现在选择查看属于“电子”流派的所有电台，其流派 ID 为`4`：

```
1   $ ./netradio-client ls 4
2   000: Radio Kontho
3   001: SOMA.FM: Space Station Soma
4   002: Art Bell Classics
5   003: Buena Vibra Radio
6   004: Of Service To Others Network
7   005: Radio Brocken Kinderzeit
8   006: Dala FM Kano
9   007: Freedom Radio
10   008: Muallim Radio
11   009: Anika Radio
12   010: Path Radio
13   011: Red Rose Fm
14   012: Radio Biafra International
15   013: Sawt Al Mustaqbal
16   014: BBS Radio
17   015: Remix Radio
18   016: Garkuwa FM 95.5 Sokoto
19   017: Pulse Talk Radio
20   018: Route 66 Radio
21   019: Idiot Radio Network
```

运行结果符合预期。最后，让我们尝试播放和暂停：

```
1   $ ./netradio-client play 4 5        # 音乐正在播放
2   $ ./netradio-client stop            # 音乐将停止
```

## 总结

我们介绍了进程间通信标准 DBus，并学习了如何设计 DBus 接口。我们使用 Vala 编写了 DBus 服务器和 DBus 客户端。还学习了使用`mdbus2`——一个强大的工具，用于自省正在运行的 DBus 服务器进程并与它们通信。

脚注 1 2 3

