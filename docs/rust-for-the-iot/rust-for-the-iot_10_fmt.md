# 8. `Raspberry Pi`

既然我们已经完成了后端云服务的所有代码部署，现在是时候深入了解 `Raspberry Pi`（Pi）设备本身了。本书的下一部分将围绕为 `Raspberry Pi` 设备编程展开。我们将在 `Raspberry Pi` 上执行各种编码任务，主要使用一些库，有些则直接进行底层开发。这主要是为了让我们一窥如何在设备、云和用户之间创建一个互联的环境。

对于这第一章，我们的主要目标就是让你的 Pi 准备就绪并运行起来。大部分代码将复用前面章节的示例。但我们会进行足够的讲解，让你感觉心中有数，能够在 Pi 上运行一个基本的应用程序。在这第一章中，我们将以尽可能快的方式之一来设置 `Raspberry Pi`，使其启动运行，然后开始在上面进行编码。在最后一章，我们将使用 `buildroot` 来实际优化这个过程。

## 目标

完成本章后，我们将准备好并可用以下内容：

1.  在我们的 `Raspberry Pi` 上安装 `Ubuntu Server`，并使其能与本地的 `Wi-Fi` 正常工作。
2.  一个针对 `Raspberry Pi` 构建并能在上面运行的 `Hello World` 应用程序。
3.  开始创建在 Pi 上运行的客户端应用程序，我们将在本书的后续章节中逐步完善它。

## 树莓派

让我们从讨论 `Raspberry Pi` 本身及其定义开始。`Raspberry Pi` 是小型单板计算机设备，最初由英国的 `Raspberry Pi` 基金会开发。它们于 2012 年首次亮相，并几乎立刻大受欢迎。

`Raspberry Pi` 填补了许多不同群体的需求空白。对于爱好者来说，它是完美的设备，因为它成本低廉但功能足够强大，你仍然可以轻松地将其用作小型服务器，提供微服务或其他独立的小型应用程序。事实上，当我们最初开始撰写本书时，曾考虑将 `Raspberry Pi` 设备作为部署服务器的目标，而不是云。这样做有一些安全优势，因为它位于我们自己的网络内部，使得被黑客攻击的难度更大。你可以更多地创建自己的证书。当然，还有成本因素——你只需一次性支付 Pi 的费用，而非每月支付。除了 Pi 的低成本外，它们还可以轻松地放置在房子周围执行各种功能，通常与监控或语音交互相关，顺便说一句，这也是我们也将使用它的两个用途。

此外，它们通常可以作为最终更大、更复杂项目的原型设计平台。在我工作过的一家汽车初创公司，他们就是这么做的。仔细想想，这不仅从成本角度，而且从时间角度来看也是合理的。如果你需要制作原型，你肯定希望尽快得到结果。另外，当你的硬件团队正在设计和创建硬件迭代版本时，你会希望尽快开始编写一些高级功能。根据你正在做的事情和你针对的设备，低级功能可能无法兼容。但这能给你提供相当大的帮助，而且在一个以创业思维为导向的开发环境中，在你获得投资之前最小化成本总是一件好事。

让我们开始创建我们的 `Raspberry Pi` 应用程序吧。

## 创建 `Raspberry Pi` 镜像

在第一章中，我们列出了跟随本书学习所需购买的所有物品，直到现在我们还没有使用其中任何部件。现在情况改变了，所以请拿出你的 `Raspberry Pi` 套件。在本节中，我们将开箱、通电，并在它上面安装一个能连接到互联网的基础软件镜像。这将为我们实现在 Pi 上运行应用程序迈出第一步。

### `Raspberry Pi` 开箱

假设你购买了我们在第一章中链接的 `Raspberry Pi` 及其配件，或同等产品，我们现在将开始开箱并使用它。让我们首先回顾一下我们将在本章中需要使用的所有物品。

**`Raspberry Pi` 套件**

首先是 `Raspberry Pi` 套件本身；本书我们针对的是内置 `Wi-Fi` 的 `Raspberry Pi 4`。处理器应为 `64 位架构`，其速度和内存会因购买时间而异。但对于书中的示例，我使用的是 2018 年购买的 `1.4 GHz 处理器`。任何该系列的变体对你来说应该都没问题。该套件很可能包含以下物品：

*   `Raspberry Pi` 主板
*   散热片 + 胶（或散热片上的粘性胶带）
*   电源适配器
*   外壳

具体细节可能因你实际购买的亚马逊套件而异，即使我提供了网址，制造商也可能更改具体规格。但前面列出的基本物品在所有套件中都会包含。

提醒一下，该套件可以在 [`https://amzn.com/B07V5JTMV9`](https://amzn.com/B07V5JTMV9) 购买，或通过搜索 “`Raspberry Pi 4 kit`” 找到任何等效产品。这将是我们运行大量 `IoT` 软件的主板。

**`SD 卡`**

上述套件附带一张 `32 GB SD 卡`。这将是我们存储操作系统、运行 `IoT` 设备的软件以及在数据上传到云端之前存储任何数据的地方。`Raspberry Pi` 使用的是 `microSD 卡`，这意味着即使你的电脑有 `SD 卡` 插槽，它也无法直接插入。但套件包含一个 `USB 读卡器` 来读取该卡。如果你的电脑上有 `SD 卡` 插槽读卡器，使用一个 `microSD 转 SD 适配器` 可能会更方便，你可以在这里以相当便宜的价格购买： [`https://amzn.com/B0047WZOOO`](https://amzn.com/B0047WZOOO)。

**调试线**

最后是调试线；在开始设置服务器时这将是必需的，而且对于以后任何需要的调试来说，它也是一个有用的工具。提醒一下，你可以在 [`https://amzn.com/B00QT7LQ88`](https://amzn.com/B00QT7LQ88) 购买这根线。

### 组装树莓派

树莓派本身组装起来相当简单；取出两个散热片，它们背面要么有需要撕掉的粘胶背胶，要么是套件中提供的胶水。如果是粘胶背胶，撕掉它并将散热片贴到两个银色芯片上。如果是胶水，则先将胶水涂在散热片上，然后直接将散热片贴到芯片上。

散热片安装好后，我们就可以把电路板放入外壳并扣上顶盖。这样就得到了一个漂亮的小外壳，没有任何部件外露，同时也最大程度降低了我们直接触摸电路板并发生静电放电的风险。

在图 8-1 中，展示了已安装好散热片的 `Pi 4` 板成品。

![../images/481443_1_En_8_Chapter/481443_1_En_8_Fig1_HTML.jpg](img/481443_1_En_8_Fig1_HTML.jpg)

*图 8-1：显示已安装散热片的电路板*

让我们再看一遍电路板；在图 8-2 中，我展示了一张带有板上各部件标注的电路板概览图。我们来了解一下其中一些部件是什么。

![../images/481443_1_En_8_Chapter/481443_1_En_8_Fig2_HTML.jpg](img/481443_1_En_8_Fig2_HTML.jpg)

*图 8-2：显示标注了各项物品的电路板（这是一块 `Pi 3` 板，但与 4 相近）*

让我们从顶部开始，顺时针绕电路板一圈：

*   `GPIO` – 是一组 85 mm 的通用输入/输出集成电路，我们将用它与电路板进行集成。默认情况下它们未被使用，但我们可以利用它们与电路板进行交互。
*   控制器 – `USB` 和以太网 `LAN` 端口的控制器。
*   `USB` – 在侧面，我们有两组，每组两个 `USB` 端口。
*   `Ethernet` – 底部是我们的 10/100 以太网 `LAN` 端口。
*   `Audio` – 是一个 3.5 毫米四极视频和音频插座。
*   `CSI camera port` – 一个我们可以连接摄像头的端口。
*   `HDMI` – 一个 `HDMI` 端口，允许我们将电路板连接到显示器或电视。
*   `Micro USB power` – 一个 5V 微型 `USB` 口，可用于为电路板供电。
*   `MicroSD card` – 在电路板背面，是我们稍后将放置存储卡的位置。
*   `Wireless` – 电路板的无线控制器。它运行 2.4 GHz 和 5 GHz 802.11 无线局域网并支持蓝牙控制器。
*   `Processor` – `Broadcom BCM283780 Cortex-A57` 64 位 `SoC` 1.4 GHz 1 GB 内存芯片。

#### `GPIO`

在电路板顶部是 `GPIO` 引脚，我们将在本章及后续章节中使用它们与电路板进行接口连接。每个引脚代表不同的功能，用于与电路板通信、为电路板供电或接地。在图 8-3 中，我们有一张 `GPIO` 引脚图及其功能说明。

![../images/481443_1_En_8_Chapter/481443_1_En_8_Fig3_HTML.jpg](img/481443_1_En_8_Fig3_HTML.jpg)

*图 8-3：显示电路板的 `GPIO` 布局*

你会注意到编号 `2` 和 `4` 的插槽是 5V 引线。这些可以用来为外设供电，或者实际上可以通过 USB 等外部电源为电路板供电。另外两个有趣的插槽是 `8` 和 `10`。这些是 `UART` 插槽。`UART` 代表通用异步收发传输器，用于在设备之间传输数据。一根引线发送，另一根接收串行数据。数据是异步传输的，这意味着没有时钟信号进行同步。在现代计算机中我们已不常使用它们，但在 USB 出现之前，它们曾用于鼠标、打印机和调制解调器。

然而，在我们准备好 shell 之前，我们将使用这些引脚进行与电路板的初始通信。此时，你可以将 USB 调试线连接到电路板上。将线缆连接到以下部分：

*   黑色线缆 – 是我们的地线，应插入 `6` 号引脚

*   白色线缆 – 是我们的发送线缆，应插入 `8` 号引脚

*   绿色线缆 – 是我们的接收线缆，应插入 `10` 号引脚

最终结果是你的线缆应该看起来像图 8-4。

![../images/481443_1_En_8_Chapter/481443_1_En_8_Fig4_HTML.jpg](img/481443_1_En_8_Fig4_HTML.jpg)

*图 8-4：我们的调试线缆已连接*

你还可以将红色线缆连接到 `2` 号引脚，但我们打算直接插入电路板供电，因为一旦配置完成，我们就不需要再次直接连接了，不过理论上我们可以从计算机为电路板供电。

现在，我们的电路板已全部设置好，准备使用；当然，上面目前还没有任何系统，所以让我们来格式化 `microSD` 卡，并在上面安装一个操作系统。

## 操作系统软件

现在让我们深入了解设置树莓派、安装操作系统软件的具体步骤。就像购买标准的台式电脑一样，有多种操作系统变体可以安装。有标准的 `Raspbian`，它是所有树莓派的官方操作系统。还有 `Mozilla OS`，甚至 `Windows` 也有专门的 `Windows 10 IoT Core Dashboard`；正如你在阅读本书时可以想象的，树莓派非常适合用作物联网设备。对于这个应用，我们将坚持使用开箱即用的标准 `Raspbian`。在后续章节中进行构建时，使用 `Raspbian` 也会更容易一些。

你可以在 [`www.raspberrypi.org/downloads/`](http://www.raspberrypi.org/downloads/) 查看所有可以安装的操作系统。页面顶部有我们要选择的 `Raspbian` 链接；该页面的输出如图 8-5 所示。

![../images/481443_1_En_8_Chapter/481443_1_En_8_Fig5_HTML.jpg](img/481443_1_En_8_Fig5_HTML.jpg)

*图 8-5：树莓派操作系统列表页面*

继续并点击 “`Raspbian`” 链接，向下滚动一点；你会看到一个类似图 8-6 的屏幕，显示三个不同的 `Raspbian` 版本可供选择。

![../images/481443_1_En_8_Chapter/481443_1_En_8_Fig6_HTML.jpg](img/481443_1_En_8_Fig6_HTML.jpg)

*图 8-6：各种 Raspbian 安装版本*

我们的 Pi 并非设计用来连接显示器；它将运行我们为其定制的代码。为此，我们只需要 “`Raspbian Buster Lite`” 版本。点击 `ZIP` 版本的下载链接，你应该会下载到一个名为 `2020-02-13-raspbian-buster-lite.zip` 的文件；确切的版本可能会根据你访问该页面的时间而有所不同。`Raspbian` 是基于 32 位 `Debian` 操作系统的衍生版本，因此我们在 `Debian` 上使用的许多工具，也将在 `Raspbian` 上使用。

### 安装软件

文件下载后，我们将通过几个步骤来处理它：

1.  解压缩镜像文件。

2.  清除我们的 `microSD` 卡。

3.  将镜像安装到我们的 `microSD` 卡上。

#### 解压文件

文件下载后，你可以检查 `sha256sum` 以确保下载的完整性。你可以在我们下载的同一链接处找到 shasum，然后对文件运行 `sha256sum` 进行验证。但假设文件没问题，让我们像在清单 8-1 中那样解压它。

你可以选择 `18.04` 或 `19.10` 版本；我推荐 `18.04`，因为它能确保你写入的软件获得最长的支持周期。

```shell
➜ unzip 2020-02-13-raspbian-buster-lite.zip
Archive:  2020-02-13-raspbian-buster-lite.zip
inflating: 2020-02-13-raspbian-buster-lite.img
```

*清单 8-1：解压 Raspbian 服务器镜像*

这将解压缩文件，你会得到一个镜像文件 `2020-02-13-raspbian-buster-lite.img`。

## 擦除并初始化 SD 卡

现在让我们准备 SD 卡，以便在树莓派上运行操作系统。你购买的 SD 卡通常应该是空白的，但很多时候它们预装了驱动或其他软件（通常用于 Windows 系统）。我们希望将其清空并重新开始。以下代码将初始化磁盘，但这是针对 macOS 使用 `diskutil` 的操作；在 Linux 中等效的工具是 `fdisk`（选项略有不同）。

插入你的读卡器和 SD 卡。在清单 8-2 中，我们将查找设备挂载的位置。你的具体结构可能与我的不同，所以我们会尝试找出共同点。

*   ➀ 我们的主内置磁盘。

*   ➁ 包含你硬盘操作系统等内容的磁盘。

*   ➂ 如果你连接了 Time Machine 备份盘。

*   ➃ 连接的 SD 卡。

```
➜ diskutil list
/dev/disk0 (internal, physical):
#:      TYPE NAME                           SIZE         IDENTIFIER
0:      GUID_partition_scheme               *500.3 GB         disk0 ①
1:      EFI EFI                             314.6 MB        disk0s1
2:     Apple_APFS Container disk1           500.0 GB        disk0s2
/dev/disk1 (synthesized):
#:      TYPE NAME                           SIZE          IDENTIFIER
0:      APFS Container Scheme -             +500.0 GB          disk1
Physical Store disk0s2
1:      APFS Volume Macintosh HD - Data     465.2 GB         disk1s1 ②
2:      APFS Volume Preboot                 104.2 MB         disk1s2
3:      APFS Volume Recovery                1.0 GB           disk1s3
4:      APFS Volume VM                      8.6 GB           disk1s4
5:      APFS Volume Macintosh HD            109.1 GB          disk1s5
/dev/disk2 (disk image):
#:      TYPE NAME                           SIZE         IDENTIFIER
0:      GUID_partition_scheme               +2.8 TB           disk2 ③
1:      EFI EFI                             209.7 MB        disk2s1
2:      Apple_HFS Time Machine Backups      2.8 TB          disk2s2
/dev/disk4 (external, physical):
#:      TYPE NAME                           SIZE         IDENTIFIER
0:      FDisk_partition_scheme              *32.0 GB          disk4 ④
1:      Windows_FAT_32 system-boot          268.4 MB        disk4s1
2:      Linux                               31.8 GB         disk4s2
清单 8-2 获取连接到计算机的磁盘列表
```

你的 SD 卡上的内容将取决于你磁盘的确切布局以及上面预装的默认软件。有些卡是完全空白的，有些则带有初始化软件。最重要的是要识别出哪个磁盘是你的；你最不想做的就是误删其他磁盘。在此过程中，我建议也断开所有其他外部驱动器的连接，以免混淆自己，因为接下来的几个步骤是具有破坏性的。

根据容量大小很容易在这里找到 SD 卡；你会注意到 `128.0 GB`，这是我为此购买的 SD 卡大小。SD 卡位于 `/dev/disk4`；接下来的命令调用中你都需要用到这个路径。

接下来，让我们擦除 SD 卡，并在上面创建一个 FAT32 文件系统。在清单 8-3 中，我们针对 `/dev/disk4` 擦除磁盘，并安装 FAT32 作为文件系统。请记住，此阶段会永久删除数据，请谨慎操作，并确保你选择了正确的磁盘。

```
➜ diskutil eraseDisk FAT32 EMPTY /dev/disk4
Started erase on disk4
Unmounting disk
Creating the partition map
Waiting for partitions to activate
Formatting disk4s2 as MS-DOS (FAT32) with name EMPTY
512 bytes per physical sector
/dev/rdisk4s2: 249610688 sectors in 3900167 FAT32 clusters (32768 bytes/cluster)
bps=512 spc=64 res=32 nft=2 mid=0xf8 spt=32 hds=255 hid=411648 drv=0x80 bsec=249671680 bspf=30471 rdcl=2 infs=1 bkbs=6
Mounting disk
Finished erase on disk4
```

清单 8-3 擦除 SD 卡并格式化为 FAT32

此时，磁盘已被擦除并格式化为 FAT32 文件系统，但磁盘仍挂载在我们的目录结构中。在安装镜像之前，我们需要先卸载它。在清单 8-4 中，我们卸载磁盘。

```
diskutil unmountDisk /dev/disk4
Unmount of all volumes on disk4 was successful
```

清单 8-4 卸载磁盘

`Linux 上的擦除说明`

```
前面的数据展示了如何在 Mac 上执行此操作，接下来将介绍如何在 Linux 系统上执行相同的操作序列：
- 要列出磁盘内容，你将使用`fdisk -l`，它会列出所有磁盘（我们假设`/dev/disk4`是其位置）。
- 输入`fdisk /dev/disk4`将控制台置于交互模式，选择`d`来选择分区。然后你会看到要删除的分区列表；如果只有一个，选择`1`。继续删除其余的所有分区。
- 现在我们要创建一个新分区，输入`n`表示新建，然后输入`p`创建主分区。你必须输入`1`将其设为第一个分区并按回车。之后，它会要求你设置起始和结束柱面；直接按回车选择默认值。最后完成时，输入`w`将新分区写入 SD 卡。此时，你的分区应该准备好了。
- 输入`unmount /dev/disk4`来卸载磁盘，为创建 FAT32 分区做准备。
- 我们将使用`mkfs.vfat`来创建 FAT32 分区。输入`mkfs.vfat -F 32 /dev/disk4`，这将会在你的 SD 卡上创建 FAT32 文件系统。
```

## 安装镜像

最后，让我们将镜像写入 SD 卡。在清单 8-5 中，我们将使用 `dd` 命令将镜像安装到 SD 卡上。

```
➜ sudo dd bs=4m if=./2020-02-13-raspbian-buster-lite.img of=/dev/disk4 conv=sync
739+1 records in
739+1 records out
3102821376 bytes transferred in 967.374066 secs (3207468 bytes/sec)
```

清单 8-5 将树莓派镜像安装到 SD 卡上

这会花费一点时间，所以一旦按下回车键，请耐心等待。另外，根据你使用的是 Linux 还是 OSX，你可能会遇到一些错误；这些说明是针对 OSX 的，但可能遇到的几个错误及其解决方法如下：

*   `dd: bs: illegal numeric value` – 将你的`4m`调整为一个更小的值；反之，如果没有错误，也可以尝试一个更大的值。但`4`对我的需求来说是可以的。
*   `dd: unknown operand status` – 在`4m`中，将小写`m`改为大写`M`；在 Linux 上通常需要大写`M`，而在 OSX 上需要小写`m`。

末尾的 `conv=sync` 是为了确保写入完全完成，并且所有缓冲区都已刷新。这样，我们就不会在写入仍在进行时就拔出 SD 卡。此时，我们的 SD 卡上应该已经树莓派的基础镜像。

如果你查看卷列表，现在应该有一个名为 `boot` 的卷。这是树莓派启动时读取文件的地方。其中有一个对我们以后很重要的文件是 `config.txt`。我们稍后将对其进行某些配置更改。现在，只需在 boot 卷的根目录创建一个名为 `ssh` 的空白文件（如果在 Mac 上，可以使用 `touch /Volumes/boot/ssh`）。这个文件的存在将允许我们稍后通过 SSH 连接到树莓派。

### 最终设置步骤

既然我们的 SD 卡已经准备就绪，现在就该将其取出并插入树莓派了。你电脑里的 SD 卡适配器可能不合适，但 MicroSD 卡本身可以直接插入。将 MicroSD 卡从 SD 卡适配器中取出，然后放入树莓派底部的卡槽中。插入后，将电源线插入 USB 电源接口，此时你也可以将电源线插头接入墙壁插座，这对应了图 8-7。

![../images/481443_1_En_8_Chapter/481443_1_En_8_Fig7_HTML.jpg](img/481443_1_En_8_Fig7_HTML.jpg)

图 8-7 安装到我们树莓派中的 MicroSD 卡

现在我们的树莓派已经启动并运行，如果你插入了以太网线，它就已经连接到互联网了。实际上，我们也可以通过这种方式登录进去。但是，我们希望它能在 Wi-Fi 下工作，以便在房子的任何地方使用。让我们拿起那根已经连接到树莓派的 USB 调试线，将它连接到你的电脑。这将允许我们通过串口访问板子。由于默认情况下大多数应用程序不再支持串口通信，我们需要做一些设置才能让这个串口连接器工作。我们需要一个串口终端应用程序。

1.  确定已插入 USB 的串口名称。
2.  安装一个能提供虚拟终端访问权限的应用程序。

将 USB 线插入你的电脑；此时树莓派可以处于开机或关机状态。你可以在`/dev`目录下找到所有虚拟和已连接的设备，但这个设备会被标记为`usbserial`。我们需要知道设备名称，以便告诉应用程序要连接哪个串口。在清单 8-6 中，我们列出目录内容以查找所有 usbserial 设备的名称。

```
➜ ls -al /dev | grep cu.usbserial
crw-rw-rw-   1 root    wheel       18,  13 Nov  2 18:46 cu.usbserial-14340
```

清单 8-6 查找 USB 串口连接器

假设你只连接了一个设备，那么你只需要处理一个条目。如果出现多个，请断开其他 USB 串口设备的连接。现在，让我们安装一个允许我们进行串口连接的应用程序。我们可以安装两个不同的应用程序，`screen`或`minicom`；就我们的目的而言，让我们安装`screen`；你可以通过以下命令安装：

*   在 OSX 上 – `brew install screen`
*   在 Linux 上 – `sudo apt-get install screen`

现在，我们将连接到端口（你可以在树莓派关机时执行此操作，只是不会显示任何内容）。`screen`命令接受两个参数：连接端口和波特率；我们树莓派的波特率是`115200`。从终端窗口调用命令`screen /dev/cu.usbserial-14340 115200`（此时，请确保你已连接；否则，你将只会看到一个空白屏幕）。现在，你将看到一个类似图 8-8 的终端屏幕。由于这是我们首次使用新操作系统，在进入提示符之前，你可能会看到相当多的冗长信息。

![../images/481443_1_En_8_Chapter/481443_1_En_8_Fig8_HTML.jpg](img/481443_1_En_8_Fig8_HTML.jpg)

图 8-8 通过 USB 调试线登录的屏幕截图

为了登录，你将使用默认用户名`pi`和密码`raspberry`；首次登录后，你应该更改你的密码。初始的登录屏幕应如清单 8-7 所示。

确保终端屏幕显示在你的主屏幕上；当不在主屏幕上时，我曾遇到密码无法接受的问题。

# 清单 8-7

首次登录树莓派时的登录屏幕

```
Raspbian GNU/Linux 10 raspberrypi tty1
raspberypi login: pi
Password:
Linux raspberry pi 4
pi@raspberrypi:~ $ passwd
Changing password for pi.
Current password:
New password:
Retype new password:
passwd: password updated successfully
pi@raspberrypi:~$
```

此时，我们可以使用`ip address`命令快速检查我们的互联网连接状态；在清单 8-8 中，我们运行该命令并得到以下输出。

# 清单 8-8

检查互联网连接设备的连接状态

```
pi@raspberrypi:~$ ip address
1: lo:  mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host
valid_lft forever preferred_lft forever
2: eth0:  mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
link/ether b8:27:eb:5b:1e:80 brd ff:ff:ff:ff:ff:ff
3: wlan0:  mtu 1500 qdisc noop state DOWN group default qlen 1000
link/ether b8:27:eb:0e:4b:d5 brd ff:ff:ff:ff:ff:ff
pi@raspberrypi:~$
Meta-Z for help | 115200 8N1 |
```

你会注意到，虽然我们有`wlan0`这个无线连接，但实际上没有 IP 地址；这是因为我们还没有配置它登录到你的 Wi-Fi 路由器。

### 设置 Wi-Fi

让我们设置无线路由器；这组说明将假定你的家庭路由器设有密码保护。这将是一个两步过程：第一步是添加一个包含我们无线网络 SSID 和密码的文件。第二步是重启树莓派以使所有设置生效。

首先，我们将更新云初始化文件`/etc/wpa_supplicant/wpa_supplicant.conf`来存储我们的无线连接信息。文件中可能已有几行详细信息；我们将为无线以太网设置添加网络配置；你需要以 sudo 身份登录（使用`sudo su -`是进入超级用户模式的好方法）并更新文件，使其看起来如清单 8-9 所示。

*   ➀ 是你的无线网络 SSID 名称吗？

*   ➁ 是你无线网络 SSID 的密码吗（我的密码其实不止是"password"，而是 1-2-3-4）？

# 清单 8-9

创建无线连接文件

```
pi@raspberrypi:~$ sudo su -
pi@raspberrypi:~$ vi /etc/wpa_supplicant/wpa_supplicant.conf
network={
ssid="Nusairat Wireless" ①
psk="testingPassword" ②
}
```

此时，你可以使用`reboot`命令重启树莓派，然后重新登录。现在当你执行`ip address`时，你应该能看到一个实际的 IP 地址；尝试执行`ping google.com`来验证你是否能连接到互联网。同时记下你的 IP 地址；我们稍后会用到。

如果这不起作用，可能是因为你的无线连接被阻止了。以 sudo 身份登录并运行`rfkill -list`；如果你在`Wireless LAN`下看到任何标记为“yes”的项目，我们需要解除阻止。在我使用的版本上，`Wireless LAN`有一个软阻止；因此，我们无法启动无线连接。要移除这个阻止，请运行`rfkill unblock 0`来解除阻止，现在让我们用`ifconfig wlan0 up`启动无线局域网。我将这些命令放入了清单 8-10，以便于你跟随和尝试。现在，如果你重启，你的无线连接应该就能启动并可以使用了。

# 清单 8-10

wpa-wlan0.conf 的内容

```
root@ubuntu:~# sudo su -
pi@raspberrypi:~ $ rfkill list
0: phy0: Wireless LAN
Soft blocked: yes
Hard blocked: no
1: hci0: Bluetooth
Soft blocked: no
Hard blocked: no
pi@raspberrypi:~ $ rfkill unblock 0
pi@raspberrypi:~ $ ifconfig wlan0 up
pi@raspberrypi:~ $ reboot
```

好的，现在我们有了一个可以访问互联网，更重要的是可以进行本地访问的树莓派。现在我们可以丢弃 USB 串口线，直接登录到板子上了。（注意：调试线仍然可能派上用场，而且你也不必担心 SSH 超时问题。）

### 设置 SSH 访问

你现在可以尝试自己通过 `ssh` 登录设备；只需输入 `ssh ubuntu@<你之前记下的 IP 地址>`。显然，我们每次都可以通过输入 IP 地址和密码来完成，但久而久之这会变得相当繁琐。

让我们做一些事情来让操作更轻松。首先，那个每次都要记的 IP 地址（我让你记住的那个）实在难以记忆，我们不妨给自己设置一个快捷方式。在你的 `/etc/hosts` 文件中，你可以添加主机名来映射到 IP 地址。在代码清单 8-11 中，我将 `pi` 映射到对应的 IP 地址，并将该条目添加到 `/etc/hosts` 文件中。（注意：你需要通过 `sudo vi /etc/hosts` 来编辑它。）

# 代码清单 8-11

将 pi 添加到你的 /etc/hosts 文件

```
pi 192.168.7.70
```

现在，为了通过 `ssh` 登录设备，我们要做的仅仅是 `ssh ubuntu@pi`；你可以接着尝试一下，但不幸的是，我们仍然需要输入密码，这本身也可能令人烦恼。随着我们不断构建并将文件发送到树莓派上进行测试，这种烦恼会变得更加明显。让我们来解决这个问题，方法是告诉我们的树莓派，我们计算机上的公钥始终有权访问树莓派上的 Ubuntu 账户。如果你使用 Gitlab 或任何 git 实例，你很可能已经创建了自己的公钥。如果你已有公钥，直接跳到 `"更新授权密钥"` 部分；如果没有，请继续阅读，我们将设置公钥。如果你不确定自己是否有公钥，可以执行 `ls ~/.ssh`，如果没有文件返回，那么你就没有公钥，我们需要进行设置。

在 Linux/OSX 上生成公钥相当简单且方法一致；幸运的是，系统有内置命令来创建密钥。你可以使用命令 `ssh-keygen` 来生成密钥；我建议将其保存在默认位置；否则，后续的说明将无法工作。但现在，你可以运行 `cat ~/.ssh/id_rsa.pub`，并且应该能看到已安装的密钥。

### 更新授权密钥

现在我们有了一个密钥，我们需要将它复制到树莓派上，并存储在 `~/.ssh/authorized_keys` 位置。这将告诉服务器，任何使用该密钥作为其 SSH 密钥的请求都将被授权，而无需登录。在代码清单 8-12 中，获取我们本地 `id_rsa.pub` 的内容并将其复制到树莓派上。

# 代码清单 8-12

从你的计算机向树莓派运行此命令

```
~ ➜ ssh-copy-id -i ~/.ssh/id_rsa.pub pi@pi
The authenticity of host 'pi (192.168.7.70)' can't be established.
ECDSA key fingerprint is SHA256:UnLvF5X/5yFzGgGFkM0i7DK4lOR3aU3SH+okDAySf4c.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'pi' (ECDSA) to the list of known hosts.
pi@pi's password:
Number of key(s) added:        1
Now try logging into the machine, with:   "ssh 'pi@pi'"
and check to make sure that only the key(s) you wanted were added.
```

在那里，你将需要最后一次输入密码。但在你的计算机上完成此操作后，运行 `ssh ubuntu@pi`，你就将能够无需任何密码或每次记忆 IP 地址地访问你的树莓派了。不过请记住，如果树莓派的 IP 地址发生变化，你将需要更新你的 `/etc/hosts` 文件。现在树莓派已经准备就绪，让我们开始安装软件吧。

## 客户端应用程序

既然我们已经完全设置好了树莓派并能够登录上去，让我们开始编写代码以在树莓派设备上运行。在本节中，我们将编写两个应用程序。第一个是一个简单的 hello world，只是为了了解一个简单的应用程序如何在树莓派上工作。第二个将是我们成熟应用程序的开始。

### Hello World 应用程序

让我们从简单的 hello world 应用程序开始。这是我们运行 `cargo new hello-world` 时创建的 basic hello world。现在就去创建一个吧；我们的问题将在于部署，而不是创建应用程序。在代码清单 8-13 中，我们将构建应用程序并将其复制到树莓派上。

*   构建我们的 hello world 应用程序。
*   将创建好的目标文件复制到树莓派 Ubuntu 用户的家目录。

```
➜ cargo build ①
Finished dev [unoptimized + debuginfo] target(s) in 0.06s
➜ scp target/debug/hello-world ubuntu@pi:/home/ubuntu/hello-world ②
代码清单 8-13
构建 Hello World 并将其复制到树莓派
```

文件现在已经在树莓派上了，打开另一个终端窗口，通过 `ssh` 登录设备，并运行该应用程序。在代码清单 8-14 中，你将看到该操作的结果。

```
➜ ssh ubuntu@pi
Welcome to Ubuntu 19.10 (GNU/Linux 5.3.0-1007-raspi2 aarch64)
ubuntu@ubuntu:~$ ./hello-world
-bash: ./hello-world: cannot execute binary file: Exec format error
代码清单 8-14
通过 SSH 在树莓派上运行 Hello World
```

嗯，这没成功，对吧？如果你了解 Rust，这应该不会太令人惊讶；像大多数编译型语言一样，它们都是针对特定平台编译的。我们需要为树莓派平台进行交叉编译。

### 交叉编译

使用 `rustup`，我们可以交叉编译应用程序，以便在其他系统上运行。在这个例子中，我们将目标平台定为树莓派 Ubuntu 系统。在列表 8-15 中，我们将添加并使用 `armv7-unknown-linux-musleabihf` 目标。

```
➜ rustup target add armv7-unknown-linux-musleabihf
info: downloading component 'rust-std' for 'armv7-unknown-linux-musleabihf'
12.6 MiB /  12.6 MiB (100 %)   6.7 MiB/s in  2s ETA:  0s
info: installing component 'rust-std' for 'armv7-unknown-linux-musleabihf'
```

列表 8-15：安装 `armv7-unknown-linux-musleabihf` 目标

如果你使用的是 Windows 电脑，请运行 `rustup target add armv7-unknown-linux-gnueabihf`。目标安装完成后，我们需要将其定义为应用程序的可能构建目标，同时需要定义要使用的链接器。你可以在 `~/.cargo/config` 文件中定义构建目标。在列表 8-16 中，我们定义了要使用的链接器。

```
[target.armv7-unknown-linux-musleabihf]
linker = "arm-linux-gnueabihf-ld"
```

列表 8-16：在 `.cargo/config` 中定义链接器

这一切意味着什么？名称？链接器？我们正在定义的是将要用于创建次要构建目标以编译应用程序的交叉编译器。让我们看看我们添加的链接器名称。这个名字并非随机；它实际上是一个由四个不同属性组成的特定名称，格式为 `{arch}-{vendor}-{sys}-{abi}`^(¹¹)：

*   `arm` — 我们目标平台的架构。树莓派使用的是 ARMv7 开发板。
*   `vendor` — 供应商，在许多情况下是可选的；在这些情况下，它被标记为 `unknown`。
*   `sys` — 我们编译到的系统，由于我们部署到 Ubuntu Linux 系统，所以是 `linux`。
*   `abi` — 表示交叉编译所用 C 库的系统。在我们的例子中，它是 Musl GCC 交叉编译器；如果你想了解更多关于这个库的信息，可以在这里阅读：[`https://wiki.musl-libc.org/getting-started.html`](https://wiki.musl-libc.org/getting-started.html)。

我们可以通过向 `cargo build` 命令添加 `--target armv7-unknown-linux-musleabihf` 标志来针对该目标进行构建。如果我们这样做，就会在列表 8-17 中看到错误。

```
cargo build --release --target armv7-unknown-linux-musleabihf
Compiling hello v0.1.0 (/Users/jnusairat/temp/hello)
error: linker `arm-linux-gnueabihf-ld` not found
|
= note: No such file or directory (os error 2)
error: aborting due to previous error
error: Could not compile `hello`.
To learn more, run the command again with --verbose.
```

列表 8-17：在 `.cargo/config` 中定义链接器

这个错误是因为我们间接使用了 `ring` crate；`ring` crate 用于加密操作，是用于任何类型证书使用或其他加密函数的常见库。该软件混合使用了 Rust 和 C 代码，这意味着为了编译，你将需要一个 C 交叉编译器。为此，我们必须添加 `musl-gcc`。让我们安装交叉编译器。在表 8-1 中，我们列出了在 Linux、OSX 和 Windows 上安装的命令（请注意我只有一台 Mac，所以我只在 Mac 上尝试过）。

表 8-1：用于 arm 的 GCC 交叉编译器

| 系统 | 命令 |
| --- | --- |
| OSX | `brew install arm-linux-gnueabihf-binutils` |
| Linux | `sudo apt-get install gcc-arm-linux-gnueabi` |
| Windows | 需要从 [`https://gnutoolchains.com/raspberry/`](https://gnutoolchains.com/raspberry/) 安装树莓派工具链。 |

根据你所在的计算机运行相应命令。工具安装完成后，让我们尝试重新构建应用程序。在列表 8-18 中，我们重新运行构建命令。

```
➜ cargo build --release --target armv7-unknown-linux-musleabihf
Compiling hello-world v0.1.0 (/Users/joseph/Library/Mobile Documents/com~apple~CloudDocs/work/rust-iot/code/ch08/hello-world)
Finished release [optimized] target(s) in 4.57s
➜ ls -al target/armv7-unknown-linux-musleabihf/release/hello-world
-rwxr-xr-x  2 joseph  staff  2774584 Nov  4 19:02 target/armv7-unknown-linux-musleabihf/release/hello-world
```

列表 8-18：在 `.cargo/config` 中定义链接器

成功！你还会注意到我编译了一个 release 配置文件；我这样做是因为我想要一个优化的构建，而且我们还没有为 dev 配置文件定义任何内容（但你也可以轻松地移除 `--release` 标签）。你会注意到这个文件位于 `target/armv7-unknown-linux-musleabihf/release/hello-world`，而不是我们通常的 `target/debug`；我们可以构建到多个目标，它们将各自驻留在相应的目录中。

现在，在列表 8-19 中，让我们将这个程序复制到我们的树莓派上并运行 hello world 程序，以确保我们正确地完成了所有步骤。

1. 将 release 版本复制到主目录。
2. SSH 到树莓派。
3. 成功运行 Hello World 应用程序。

```bash
➜ scp target/armv7-unknown-linux-musleabihf/release/hello-world ubuntu@pi:/home/ubuntu/hello-world ①
hello-world                100% 2710KB          4.0MB/s        00:00
➜ ssh ubuntu@pi ②
ubuntu@ubuntu:~$ ./hello-world ③
Hello, world!
```

列表 8-19：将我们的 Hello World 复制到树莓派

再次成功，我们在树莓派上成功运行了从我们的操作系统编译的 Hello World 应用程序。在继续之前，我们还需要完成最后一套安装，虽然这对 Hello World 应用程序不是必需的，但当我们编译更大的应用程序时将是必需的。这基本上是进一步用于交叉编译的 musl 文件（主要是由于我们的 MQTT crate）。在表 8-2 中，我提供了 OSX 和 Linux 的说明。

表 8-2：需要安装的更多 MUSL 库

| 系统 | 命令 |
| --- | --- |
| OSX | `brew install MarioSchwalbe/gcc-musl-cross/gcc-musl-cross` |
| Linux | `sudo apt install musl:i386=1.1.19-1` |

请注意，安装需要一些时间，因此在下载和安装过程中请耐心等待。对于 OSX，如果你想要确保安装程序正在工作，可以添加 `--verbose` 标志。

## 开发客户端应用程序

既然我们的 hello world 已经部署好了，让我们开始着手更复杂的部分——我们的 MQ 客户端应用程序的起始工作。我们将在树莓派上创建两个应用程序，它们将学习如何相互通信。第一个客户端应用程序将是 `rasp-pi-mq`，顾名思义，它将处理我们的 MQTT 服务器。我们将这两个应用程序分开有几个原因：一是我们希望 MQ 应用程序具有弹性，因为它需要处理与外界的大部分通信。另一个原因是为了实践让两个应用程序在同一设备上相互通信（这里的技术与让两个微服务相互通信不同）。本章将要使用的大部分代码之前已经创建过，因此我们只会重复必要的内容（但本书的所有源代码都可以在随书网站上找到）。对于我们的第一个应用程序，我们将创建一个持续运行的应用程序，并以预定义的间隔向服务器发送心跳信号。虽然这是一个简单的案例，但它将为我们提供未来章节所需的大部分内容。

为了更容易理解我们在做什么，让我们定义一下需求：

1. 让 Pi 查找设备的 UUID，该 UUID 我们将在稍后的配置时创建，但将使用它来确定设备的唯一性。
2. 上传我们与服务器通信所需的所有证书。
3. 创建一个按间隔运行的心跳信号。
4. 设置为从命令行运行。

其中大部分内容将来自我们之前使用过的代码；其他将是新代码；我将在必要时深入介绍相关细节。不过，明显的区别在于，之前我们编写的是接收数据的代码，而这里我们是为心跳信号发送数据。首先，使用我们之前使用的标准记录器设置你的基本应用程序。这将需要使用我们在其他页面中使用过的几个标准 crate；这些列在代码清单 8-20 中。

```toml
log = "0.4.5"
pretty_env_logger = "0.4.0"
error-chain = "0.12.2"
clap = "2.32.0"
# To find relative directory
shellexpand = "1.1.1"
```

代码清单 8-20：在 `/var/uuid` 中创建 UUID

此外，你可以像代码清单 8-21 那样，使用我们之前用过的记录器来设置你的 `main` 方法。其中大部分看起来很熟悉；我在这里重复一遍只是为了确保我们都理解一致。

```rust
fn main() {
    env::set_var("RUST_LOG", env::var_os("RUST_LOG").unwrap_or_else(|| "info".into()));
    pretty_env_logger::init();
    info!("Starting Up MQTT Manager on Pi ...");
}
```

代码清单 8-21：我们的 `main` 方法的开始部分

## 创建 UUID

初始应用程序已经设置好，但我们还需要在设备上存在几个文件。如果你还记得前面的内容，我们需要每个设备都有自己的唯一 UUID；理论上，即使软件发生变化，这些 UUID 也不会改变。目前，我们只需要将值硬编码到一个特定位置；对我们来说，这个位置是 `/var/uuid`。首先，我们来获取一个 UUID；最简单的方法是转到命令行并输入 `uuidgen`。这将为你创建一个新的 UUID；将其存储到你 Pi 上的 `/var/uuid` 文件中（如果你没有安装 `uuidgen`，也可以在 [www.uuidgenerator.net](http://www.uuidgenerator.net/) 上生成一个数字）。在代码清单 8-22 中，我已经将我的值复制到了 Pi 上的该文件中。

```bash
pi@raspberrypi:~ $ sudo apt-get update
pi@raspberrypi:~ $ sudo apt-get install uuid-runtime
Reading package lists... Done
Building dependency tree
...
pi@raspberrypi:~ $ sudo touch /var/uuid
pi@raspberrypi:~ $ sudo chmod 666 /var/uuid
pi@raspberrypi:~ $ uuidgen > /var/uuid
root@ubuntu:~# cat /var/uuid
93c1dfd9-cc07-4f14-aa3c-07f17b850039
```

代码清单 8-22：在 `/var/uuid` 中创建 UUID

现在设备上已经有了 UUID，让我们在启动时从设备中检索它，以便我们可以使用该 UUID 通过 MQ 发送。为此，我们将从 Pi 读取文件，然后将字符串解析为 `Uuid` 对象。在代码清单 8-23 中，我们将此对象包装在 `Result` 返回值中进行解析。

1. 将文件内容读入 `String`。
2. 将字符串解析为 `Uuid` 结构体。

```rust
const UUID_LOCATION: &str = "/var/uuid";
fn read_device_id() -> MyResult {
    use std::fs;
    let uuid_str = fs::read_to_string(UUID_LOCATION.to_string())?; ①
    let uuid = Uuid::parse_str(uuid_str.trim()).unwrap(); ②
    debug!("Device UUID :: {:?}", uuid);
    Ok(uuid)
}
```

代码清单 8-23：从设备中检索 UUID

在 `main.rs` 中有了这个方法后，我们可以将以下代码添加到我们的 `main()` 函数中以捕获 UUID：

`let uuid = read_device_id().chain_err(|| "No device id file found").unwrap();`

## 传输证书

接下来，我们需要获取我们在上一章创建的所有设备证书，并将它们存储到设备上。如果你还记得，MQ 要在 SSL 连接下工作，我们需要三个文件：

* 客户端证书
* 客户端密钥
* 根证书

在代码清单 8-24 中，我们将这些文件从 `~/book_certs` 复制到 `/home/pi` 目录，以供我们的应用程序使用。

```bash
➜ scp ~/book_certs/PiDevice.pem pi@pi:/home/pi/PiDevice.pem
PiDevice.pem                                 100% 1135    47.6KB/s   00:00
➜ scp ~/book_certs/PiDevice.key pi@pi:/home/pi/PiDevice.key
PiDevice.key                                 100% 1675   136.2KB/s   00:00
➜ scp ~/book_certs/RustIOTRootCA.pem pi@pi:/home/pi/RustIOTRootCA.pem
RustIOTRootCA.pem                            100% 1168    68.2KB/s   00:00
```

**代码清单 8-24：** 使用 `scp` 将证书文件传输到 Pi

## 设置参数

现在文件已经在设备上了，让我们思考一下这个应用程序需要哪些参数，以便现在和未来都能正常工作。我们将让服务器做两件事：一是通过 `MQTT` 联系我们的端点以发送和接收心跳信号和请求。此外，我们还需要 `HTTPS` 端点来执行直接查询以及上传和下载文件。

要记住，`MQ` 和 `HTTPS` 端点是协同工作的；`MQ` 为我们提供了一种从 Web 接收命令的方式，但也在需要时传输数据，而 `HTTPS` 则用于更即时的查询或数据推送。

为此，我们将需要向此应用程序传递七个参数：

1.  `MQ` 客户端证书
2.  `MQ` 客户端密钥
3.  根证书
4.  `MQ` 服务器地址
5.  `MQ` 服务器端口
6.  `HTTPS` 服务器
7.  `HTTPS` 端口

最后两个我们在本章中不会使用，但稍后会用到。我们已经多次讨论过如何创建参数，所以不需要再介绍每个参数如何创建；我想展示的两点是实际调用设置参数匹配器的方法以及短名称到变量的映射；这样，在本章后面的示例中引用它们时，你可以参考。在代码清单 8-25 中，我们有 `command_line_args` 方法来获取所有命令行参数。

```rust
fn command_line_args() -> ArgMatches {
    App::new(APP_TITLE)
        .version(env!("CARGO_PKG_VERSION"))
        .author(env!("CARGO_PKG_AUTHORS"))
        .about(APP_DESCRIPTION)
        .setting(AppSettings::ColoredHelp)
        .arg(args::client_crt::declare_arg())
        .arg(args::client_key::declare_arg())
        .arg(args::rootca::declare_arg())
        .arg(args::server::declare_arg())
        .arg(args::port::declare_arg())
        .get_matches()
}
```

**代码清单 8-25：** 在 `src/main.rs` 中解析所有命令行参数

在表 8-3 中，我们列出了命令行值及其对应的变量名。

**表 8-3：** Rasp Pi MQ 应用程序的命令行参数

| 名称 | 短值 |
|------|------|
| 客户端证书 | `-c` |
| 客户端密钥 | `-k` |
| 根 CA | `-r` |
| 服务器 | `-s` |
| 端口 | `-p` |
| Http 服务器 | `-e` |
| Http 端口 | `-h` |

### 创建心跳功能

好的，既然我们已经掌握了基础知识，接下来让我们进入有趣的部分——创建心跳功能。调用心跳功能并不太难，但需要我们记住 `Rust` 的借用模型。为此，让我们从 `main` 方法的调用开始，使用之前创建的参数。在 `main()` 方法中，我们将在清单 8-26 中进行调用。

```rust
start_hearbeat(&matches, &uuid);
```

**清单 8-26：** 在 `src/main.rs` 中调用 `start_heartbeat` 函数

这里我们传递了 `matches` 的引用，因为当我们暴露其他调用时将需要 `matches`。此外，我们克隆了 `Uuid`；我们需要多次克隆它以便在各处使用，但由于它很小，不会给栈增加太多负担。

现在让我们看一下清单 8-27 中的 `start_heartbeat`，它将从 `matches` 中获取我们需要的所有对象。

```rust
fn start_hearbeat(matches: &ArgMatches, uuid: &Uuid,) {
    let server = matches.value_of(args::server::NAME).unwrap().to_string();
    let port = matches.value_of(args::port::NAME).unwrap().parse::().unwrap();
    let client_crt = matches.value_of(args::client_crt::NAME).unwrap().to_string();
    let client_key = matches.value_of(args::client_key::NAME).unwrap().to_string();
    let rootca = matches.value_of(args::rootca::NAME).unwrap().to_string();
    heartbeat::start(uuid.clone(), server, port, client_crt, client_key, rootca);
}
```

**清单 8-27：** `src/main.rs` 中的 `start_heartbeat` 函数

这里我们将从 `matches` 中检索所有值，并将它们设置为局部变量，然后可以传递给 `heartbeat::run` 函数。到目前为止，这都很正常。我们将在 `heartbeat` 模块中创建一些方法。在深入太多之前，我们必须记住，由于我们将无限循环，所以将建立多个线程。我们需要将变量包装在 `std::sync::Arc` 中，以保持它们使用堆内存。此外，我们还将使用 `tokio` 定时器进行间隔循环，以设置应用程序每小时发送一次心跳。让我们看一下清单 8-28 中的这段代码，然后再详细分析它。

*   ➀ 使用 `tokio` 定时器。
*   ➁ 使用我们之前创建的 `MQTT` 应用程序和 `Config` 客户端。
*   ➂ 以秒为单位设置我们的间隔；这将设置间隔为一小时。
*   ➃ 通过 `tokio` 启动我们的 `Async`。
*   ➄ 为我们引用数据创建 `MqttClientConfig` 对象。
*   ➅ 创建一个将立即启动的间隔。
*   ➆ 并且每小时触发一次。
*   ➇ 每小时运行的任务是向心跳发送消息。
*   ➈ 将数据发送到 `MQ`。


```rust
use tokio::time::{interval_at, Duration, Instant}; ①
use uuid::Uuid;
use crate::mqtt::{App, MqttClientConfig};
use crate::mqtt::client::send as client_send; ②
use log::info;
use std::sync::Arc;
const INTERVAL_IN_SECONDS: u64 = 60 * 60; ③
#[tokio::main] ④
pub async fn start(uuid: Uuid, server: String, port: u16,
crt: String, key: String, ca: String) -> Result> {
info!("Setup and start our MQ ...");
run(uuid, server, port, crt, key, ca);
Ok(())
}
fn run( uuid: Uuid, server: String, port: u16,
crt: String, key: String, ca: String) {
let config = MqttClientConfig { ⑤
ca_crt:  ca,
server_crt: crt,
server_key: key,
mqtt_server: server,
mqtt_port: port,
uuid: uuid.to_string()
};
let record_config = config.clone();
let mut interval = interval_at(Instant::now(), ⑥
Duration::from_secs(INTERVAL_IN_SECONDS)); ⑦
tokio::spawn(async move {
loop {
interval.tick().await;
send(&config, &uuid); ⑧
}
});
crate::actions::recording::monitor(&record_config, &uuid);
}
fn send(config: &MqttClientConfig, uuid: &Uuid) { ⑨
info!("Send Heartbeat for {}", uuid);
let app = App { uuid: uuid,  status: 0, msg: "Everything is great ..", peripherals: vec!["Camera", "Sense HAT"]};
client_send(config, app);
}
```

清单 8-28

`src/heartbeat.rs` 中的 `heartbeat::run` 函数

这里有两部分很有趣；`tokio` 线程化允许创建线程的各种选项。在我们的例子中，我们使用 `tokio` 运行一个间隔线程，该线程将每 60 秒发送一次。请记住，`tokio::run` 是非阻塞的；它只是创建一个新线程，因此此方法将立即返回，这也是我们需要将配置数据放在堆上的主要原因，这样它就不会丢失或被后续调用代码重新借用。

另一件事是 `send` 方法本身。目前，它非常简单；它只发送一条“一切正常”的消息。而且一切正常；从服务器的角度来看，如果我们每小时没有收到它的回复，我们会认为一切并非那么顺利。随着我们在本书后面添加外围设备，这个方法将变得更有趣，但现在，我们差不多拥有运行此应用程序所需的一切。

#### 保持活动状态

最后一件事，正如我所说，定时器是非阻塞的。到目前为止，如果我们运行这个，它可能运行一次定时器，然后立即退出应用程序。为了解决这个问题，我们将在 `main()` 函数末尾添加一个无限循环；一个易于使用的无限循环在清单 8-29 中。

```rust
loop {
std::thread::sleep(std::time::Duration::new(10, 0));
}
```

清单 8-29

`src/main.rs` 中 main 函数末尾的无限循环

#### 从命令行运行

现在我们已经把所有部分组合在一起了，让我们构建并运行它。你将能够使用我们在 hello world 应用中使用的相同命令来构建；然后你可以传输它并运行它，传入我们之前使用的命令行参数。

```bash
./rasp-pi-mq -c /home/ubuntu/PiDevice.pem -k /home/ubuntu/PiDevice.key -r /home/ubuntu/RustIOTRootCA.pem -s 192.168.7.31
```

清单 8-30

指定我们生成的证书启动树莓派 MQ 应用程序

如果你看到连接服务器时出现任何错误，可能是因为你的桌面上没有运行应用程序，或者防火墙阻止了它。但假设一切正常，我们现在就完成了我们的第一个物联网用例。一个后端服务器正在运行，并与你的设备进行通信。

### 总结

本章是关于树莓派的第一章，希望你的树莓派现在正在运行并与后端服务器通信。通过本章，我希望让你熟悉树莓派、组件的安装、镜像的安装以及复制代码以执行。在下一章中，我们将在树莓派上创建另一个应用程序。我们将在树莓派上执行更多任务和安装；其中一些将包括取出 SD 卡并再次更新启动分区。

脚注 1
