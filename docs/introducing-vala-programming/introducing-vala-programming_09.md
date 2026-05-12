# 8. Linux

> *那个时代，精神勇敢，赌注高昂，男人是真正的男人，女人是真正的女人，来自半人马座 α 的小毛茸茸生物也是真正来自半人马座 α 的小毛茸茸生物。*
> 
> ——道格拉斯·亚当斯，《银河系漫游指南》

本章介绍如何使用 Vala 编写访问特定于 Linux 平台底层特性的代码。



## 简介

Linux 是一个操作系统内核。最初的实现由林纳斯·托瓦兹于 1991 年编写。自那时起,它不仅成为了有史以来最成功的开源社区项目之一,也成为应用最广泛的操作系统内核。这主要归功于谷歌的 Android 智能手机操作系统使用了衍生自 Linux 的内核。Linux 驱动着数十亿(> 1,000,000,000)台设备,因此,它很可能也是你的设备之一。

Vala 的许多特性独立于实际平台,因为它可以在任何拥有 `glib` 的平台上运行。凭借对 GTK+ 等 UI 工具包的完全支持,Vala 是编写图形桌面应用程序的不错选择。然而,它也非常适合底层编程。我们在第 5 章中已经对此有所了解。

## linux.vapi

`linux.vapi` 文件包含了大量封装了 Linux 操作系统特定功能的常量和函数,例如：

*   原始控制台编程 (`linux/kd.h`)
*   EventFd (`linux/eventfd.h`)
*   Epoll (`sys/epoll.h`)
*   帧缓冲 (`linux/fb.h`)
*   GSM 多路复用 (`linux/gsmmux.h`)
*   I2C 和 SPI
*   INotify (`sys/inotify.h`)
*   RFKill (`linux/rfkill.h`)
*   SignalFd (`linux/signalfd.h`)
*   网络和 NetLink
*   输入子系统 (`linux/input.h`)
*   RTC (`linux/rtc.h`)
*   终端 I/O 和虚拟终端 (`linux/vt.h`)
*   无线扩展 (WEXT)
*   以及更多

它还包含许多对 POSIX 所定义功能的非 POSIX 扩展。这些扩展主要是在标准 C 库 `glibc` 中实现的。人们可能会认为它们位于相应的名为 `glibc.vapi` 的文件中——但由于历史原因,它们实际上被定义在 `linux.vapi` 中。

有很多内核特性值得讨论。我选择作为示例的一个特性是文件通知。

## 文件通知

许多处理文档的应用程序,例如文本编辑器,都有一种方法,可以在文档内容在应用程序“背后”发生变化时自动重新加载该文档。

在各种操作系统上,没有通用的或标准化的方法来监视文件；因此,这个特性必须以特定于平台的方式实现。作为示例,我们将为 Linux 编写一个命令行应用程序,该程序一旦执行,就会等待文件发生变化。

这背后的机制是一个内核提供的接口,称为 *inotify*：

*   `inotify_init()` 初始化 inotify 子系统并返回一个用于读取的文件描述符。
*   `inotify_add_watch()` 调度一个文件系统路径以观察事件。您可以定义要监视哪些类型的文件事件,例如,仅访问文件、修改、删除等。
*   `inotify_rm_watch()` 从要观察的路径列表中移除一个文件系统路径。

每当 inotify 子系统被触发(由于有人对被监视的路径执行了操作)时,内核会将一个包含访问详细信息的数据结构写入文件描述符。在 `linux.vapi` 文件中,有用于此 API 的绑定。

## 示例：inotifyWatcher

我们创建一个封装了必要操作的类 `Watcher`：

```
1   public class Watcher : Object
2   {
3       private int _fd;
4       private uint _watch;
5       private IOChannel _channel;
6       private uint8[] _buffer;
8       const uint BUFFER_LENGTH = 4096;
9   }
```

该类包含几个用于保存状态的成员变量,特别是用于 inotify 子系统文件描述符 (`_fd`) 和用于保存内核通知数据结构的 `_buffer`,以及一个 `GLib.IOChannel`：这是主循环事件源的抽象。

#### 注意

当然,我们可以在这里使用底层函数 `select(2)` 或 `poll(2)`；然而,这些都是阻塞调用,不能在运行着 `GLib.MainLoop` 的场景中使用(考虑前面提到的允许编辑文档的 UI 应用程序)。因此,我们更倾向于将一个任意的文件描述符作为额外的事件源添加到 `glib` 主循环中。

```
1   public Watcher( string path, Linux.InotifyMaskFlags mask )
2   {
3       _buffer = new uint8[BUFFER_LENGTH];
```

构造函数接受一个 `string` 类型的待监视文件路径和一个 `Linux.InotifyMaskFlags` 参数,该参数指定要响应哪些类型的操作。

首先,我们分配 `_buffer`,它稍后用于接收内核通知数据结构：

```
1       _fd = Linux.inotify_init();
2       if ( _fd < 0 )
3       {
4           error( @"Can't initialize the inotify subsystem: $(strerror(errno))" );
5       }
```

我们初始化 inotify 子系统并存储结果文件描述符。类似于许多 POSIX 函数,如果出现问题,`inotify_init()` 会返回一个负值：

```
1       _channel = new IOChannel.unix_new( _fd );
2       _watch = _channel.add_watch( IOCondition.IN | IOCondition.HUP, onActionFromInotify );
```

我们将文件描述符包装在 `GLib.IOChannel` 中,并通过调用 `add_watch()` 将其添加到主循环。此调用接受一个 `GLib.IOCondition` 掩码和一个回调函数。在我们的例子中,我们对两种条件感兴趣：

1.  `IOCondition.IN` 表示当给定的 `IOChannel`(因此也是我们的文件描述符)准备好进行读取时,将调用我们的回调函数。
2.  `IOCondition.HUP` 导致当给定的 `IOChannel` 遇到挂起(错误)情况时,我们的回调函数被调用。

如果这些条件中至少有一个为真,`glib` 主循环将调度调用 `onActionFromInotify()`：

```
1       var ok = Linux.inotify_add_watch( _fd, path, mask );
2       if ( ok == -1 )
3       {
4           error( @"Can't watch $path: $(strerror(errno))" );
5       }
6       print( @"Watching $path...\n" );
7   }
```

现在,我们向 inotify 子系统注册要监视的文件系统路径。`inotify_add_watch()` 接受存储的文件描述符、要监视的路径以及一个指定内核应监视哪些操作的掩码。

现在让我们仔细看看前面提到的回调函数。该函数接收源和发生的条件作为参数：

```
1   protected bool onActionFromInotify( IOChannel source, IOCondition condition )
2   {
3       if ( ( condition & IOCondition.HUP ) == IOCondition.HUP )
4       {
5           error( @"Received HUP from inotify, can't get any more updates" );
6           Posix.exit( -1 );
7       }
```

由于 `GLib.IOCondition` 是一个掩码,多个 `IOCondition` 标志可能通过按位或组合在一起。如果 `IOCondition.HUP` 是掩码的一部分,我们打印一个错误并使用负返回码 `exit()` 退出程序：

```
1       if ( ( condition & IOCondition.IN ) == IOCondition.IN )
2       {
3           var bytesRead = Posix.read( _fd, _buffer, BUFFER_LENGTH );
4           Linux.InotifyEvent* pevent = (Linux.InotifyEvent*) _buffer;
5           handleEvent( *pevent );
6       }
```

如果 `IOCondition.IN` 是掩码的一部分,我们使用 `read()` 从文件描述符 `_fd` 中读取内核数据结构,并将原始字节转换为 `Linux.InotifyEvent` 结构体。然后我们调用辅助方法 `handleEvent()` 来处理事件的细节。

```
1       return true;
2   }
```

按照惯例,`Glib.IOChannel` 期望回调函数返回一个布尔值,该值通知主循环是否继续(**true**)为此类操作调用它,还是将事件源从主循环中移除(**false**)：

```
1   protected void handleEvent( Linux.InotifyEvent event )
2   {
3       print( "BOOM!\n" );
4       Posix.exit( 0 );
5   }
```



