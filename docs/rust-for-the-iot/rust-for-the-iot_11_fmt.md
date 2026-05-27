# 9. Sense HAT

在上一章中，我们开始让树莓派与我们的后端服务器通信，并运行了一个更高级版本的“Hello World”。在本章中，我们将通过添加和使用一组硬件组件来扩展这个现有应用程序。毕竟，让树莓派如此出色的原因之一就是它的硬件可扩展性。这是树莓派最大的卖点之一，能够添加传感器、摄像头，甚至是与板子和`GPIO`（特别是）通信的定制组件。我们将使用其中一些组件，但首先，我希望我们使用一个提供一体式板子的组件，即`Sense HAT`。我们将在整个章节中与这个板子交互，收集板子的温度数据，并将其作为我们未来与板子进行命令交互的基础。此外，我们还将把它集成到我们的登录授权流程中。

## 目标

在本章中，我们不会涵盖所有功能；我们只会使用其中三个特性来与我们的应用程序进行交互。我们将使用 LED 显示屏来显示文本和警告信息。文本显示将用于温度、登录状态以及任何连接性或其他问题的警告灯。

我们完成后的目标是：让搭载`Sense HAT`的功能板具备以下能力：
* 能够计算温度。
* 当用户点击操纵杆中心时，显示温度。
* 使用显示屏显示用于登录的设备代码。
* 当遇到 MQTT 连接问题时，显示一个问号。
* 为圣诞节和万圣节显示节日图片。

## 硬件

在上一章中，我们为应用程序添加了一个基础的“心跳”运行指示。这相当简单，我们大部分时间都花在确保它能编译并部署到树莓派上。我们这个高级版“Hello World”的功能是：树莓派应用启动后，会定期发送一个心跳信号。在本章中，我们计划将事情复杂化不少，这将需要我们使用新的外设——`Sense HAT`，并添加一些更复杂的代码。本章将为树莓派创建一个全新的应用程序。我们会将心跳指示功能保留在它自己的进程中，而本章的应用将是一个完全独立的新程序。不过，两者都运行在树莓派上。在第 11 章，我们将讨论如何让心跳程序和这个应用程序相互通信。

`Sense HAT`是一个一体化的扩展板，可以固定在你的树莓派顶部，占用全部 40 个`GPIO`引脚，为扩展板提供完整的接口和电源。这块板子的独特之处在于，上面集成了相当多的芯片，让我们能够使用多种不同的特性来感知周围的世界。这些芯片组可以测定：
* 气压
* 湿度
* 温度（与气压和湿度传感器共置）
* 陀螺仪——树莓派的方向及其是否在变化
* 磁力计——用于测量磁力
* 加速度计——用于测量树莓派的移动和速度

所有这些结合起来，可以提供丰富的交互性来测量你的外部世界。事实上，搭载`Sense HAT`的树莓派曾被用于国际空间站进行实验。此外，这块板子还为我们提供了一些与用户交互和通信的功能；为此，我们拥有一个：
* 8x8 LED 矩阵显示屏
* 五键操纵杆

该设备易于安装，单独使用也相对简单；然而，我们希望将其作为一个系统来使用，这需要组件的同时使用和多重交互。本节的目标是连接`Sense HAT`，并使用几个“crate”（Rust 包）来控制温度、LED 和操纵杆。在后续章节中，我们将更多地使用操纵杆，但现在，我们保持其基础功能。本章的一大挑战是：在运行多个后台进程的同时，仍然允许来自操纵杆的输入：
* 每日显示温度
* 显示节日灯光效果

在本章中，我对许多 crate 的功能进行了调整。其中不少已经多年未更新，但这主要是因为与传感器交互的底层代码也没有改变。我确实希望将我的一些改动合并回它们的上游项目，并在完成后在线更新代码。

所有这些都需要在允许操纵杆控制的同时进行。请记住，Rust 是一门内存安全性非常高的语言，因此我们不会简单地将 LED 和大气传感器`结构体`（structs）传递给由不同模块运行的多个线程——那样根本行不通。我们将改用多生产者、单消费者通道来运行我们所有的逻辑。这将赋予我们多线程的能力，而无需担心多个线程试图拥有同一块内存。不过，那部分内容稍后才会涉及；现在，让我们从安装`Sense HAT`开始。

## 安装

`Sense HAT`可以说是一个设计精妙的一体化扩展板，专为树莓派设计。它在一块紧凑、廉价的板子上为我们提供了许多功能。在深入探讨板载功能之前，让我们先从开箱和安装开始。在第 1 章，我给你提供了一个可以在亚马逊上购买的`Sense HAT`链接；如果你忘记了，购买该板的网址是`http://amzn.com/B014HDG74S`（这也是我在本章使用的板子）。

拿到它后，我们打开包装；在图 9-1 中，我们有开箱和所有部件的照片。
![../images/481443_1_En_9_Chapter/481443_1_En_9_Fig1_HTML.jpg](img/481443_1_En_9_Fig1_HTML.jpg)
*图 9-1. 显示我们的 Sense HAT 开箱过程*

里面包含一本手册、板子本身以及用于将其连接到主板的间隔柱。`Sense HAT`将连接到你的`GPIO`板；然而，由于板上已有芯片和传感器的空间限制，它无法直接连接上去。这就是为什么套件中同时包含了用于`GPIO`和扩展板的间隔柱。首先，像图 9-2 那样，将`GPIO`延长板连接到你的主板上。
![../images/481443_1_En_9_Chapter/481443_1_En_9_Fig2_HTML.jpg](img/481443_1_En_9_Fig2_HTML.jpg)
*图 9-2. 带有 GPIO 延长板的主板*

现在，我们将在主板上方安装`Sense HAT`，但首先让我们将间隔柱连接到板上；如果不这样做，板子将不稳定，你可能会弄弯引脚甚至更糟。将间隔柱拧入`Sense HAT`，然后将间隔柱连接到四个角落，最后将`Sense HAT`板安装到顶部。在图 9-3 中，我们看到了组装完毕并已通电的完整板子。
![../images/481443_1_En_9_Chapter/481443_1_En_9_Fig3_HTML.jpg](img/481443_1_En_9_Fig3_HTML.jpg)
*图 9-3. 已连接并启动的板子*

通电前还有最后一件事：取出你之前使用的`SD 卡`，回到`config.txt`文件。你需要取消注释这一行
```bash
# uncomment if hdmi display is not detected and composite is being output
hdmi_force_hotplug=1
```
取消注释该行后，将允许你在没有连接显示器的情况下启动树莓派。现在你可以连接板子并开机了；每次启动时所有 LED 灯都会亮起，然后熄灭。如果你没有修改前面的配置，你将需要连接一个`HDMI`显示器，否则灯光会一直亮着而无法完成启动过程。一旦 LED 熄灭，就可以登录到板子了。

### 传感器

板载传感器由一颗 `Atmel` 芯片驱动，该芯片基于 `i2c`（读作 eye-squared-cee）协议工作，这要求我们基于该协议编写代码才能正确运行。因此，我们所有的传感器都将通过相同的协议进行通信。这有助于我们进行调试，因为它允许我们直接从 `shell` 向板子发送命令以检查其状态。这是树莓派用于与其他嵌入式设备通信的总线上的标准协议，同样的逻辑也适用于其他连接的传感器。`i2c` 是一个双线总线，包含串行数据线（`SDA`）和串行时钟线（`SCL`）。你的 `Pi` 可以包含多个 `i2c` 总线，并且将包含一个或多个主设备和从设备。由于线路在多个从设备之间共享，连接到它的每个设备都将有一个特定的通信地址。[¹] 这些地址会因我们连接的设备类型而异；在表 9-1 中，我列出了 Sense HAT 上所有传感器的地址。

#### 表 9-1：板上传感器和芯片组

| **名称** | **传感器** | **地址** |
| --- | --- | --- |
| 加速度计 | `LSM9DS1` | `0x1c(0x1e)` |
| 磁力计 | `LSM9DS1` | `0x6a(0x6b)` |
| 压力 | `LPS25H` | `0x5c` |
| 湿度 | `HTS221` | `0x5f` |
| LED 矩阵 | `LED2472G` | `0x46` |

这些地址在 `Sense HAT` 的文档 [`https://pinout.xyz/pinout/sense_hat`](https://pinout.xyz/pinout/sense_hat) 中都有记录。如果你想了解电路的工作原理以及我的部分信息来源，这是一个很好的概述。

由于我们使用的是 `Raspbian Buster Lite` 操作系统，我们需要为 `Sense HAT` 安装驱动程序；如果你使用的是完整的 `Buster` 操作系统，这些驱动通常已预装在镜像中。我们还需要安装一些工具，以确保 `Pi` 和 `HAT` 之间的通信正常。这对于调试也很有用。执行调试最简单的方法之一是检查 `i2c` 总线。在代码清单 9-1 中，登录到板子后，我们将安装所需的 `Sense HAT` 库以及一个帮助我们通过 `i2c` 协议进行通信的工具。（注意：安装过程输出非常详细，为简洁起见，我已将其缩短。）
- ➀ 下载所有已配置源所需的包信息，否则接下来的两个步骤可能会失败。
- ➁ 安装与 `Pi` 通信所必需的库。

# 安装与调试

## 安装用于调试 `Pi` 和 `HAT` 之间通信的工具

```
pi@raspberrypi:~ $ sudo apt-get update ①
Get:1 http://archive.raspberrypi.org/debian buster InRelease [25.1 kB]
Get:2 http://raspbian.raspberrypi.org/raspbian buster InRelease [15.0 kB]
...
pi@raspberrypi:~ $  sudo apt-get install -y sense-hat ②
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following additional packages will be installed:
...
pi@raspberrypi:~ $ sudo apt install -y i2c-tools ③
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following additional packages will be installed:
libi2c0 read-edid
...
Processing triggers for man-db (2.8.5-2) ...
Processing triggers for libc-bin (2.28-10+rpi1) ...
```

**代码清单 9-1：在板子上安装 i2c 工具**

现在我们已经安装好了，可以运行命令 `i2cdetect -y 1`。`-y` 表示我们希望使用非交互模式，`1` 告诉它使用哪个 `i2c` 总线。树莓派板只有两条 `i2c` 总线：一条是 `GPIO`，另一条在 `P5` 接头上，你需要焊接该接头才能使用。由于我们将 `Sense HAT` 连接到 `GPIO`，所以我们使用的是 `i2c-1`。在代码清单 9-2 中，我们在树莓派上运行该命令。

```
ubuntu@ubuntu:~$ sudo i2cdetect -y 1
0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- 1c -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- UU -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- 5c -- -- 5f
60: -- -- -- -- -- -- -- -- -- -- 6a -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

**代码清单 9-2：在板子上运行 i2cdetect**

你可能会注意到一些突出显示的地方，如果你还记得我们刚刚讲过的地址。注意 `6a` 和 `5f`；它们分别是我们的磁力计和湿度传感器。我们还应该有一个 `5c`，但在 `50` 和 `c` 相遇的地方，你可能会看到 `UU`（我试了三个板子，我的 `Pi 3` 显示不一致）。`UU` 表示设备处于忙/使用状态。请注意，如果你确实看到了 `UU`，那么你将无法使用该传感器进行温度读数；这在我们进行温度计算以了解我们拥有哪些可用传感器时会变得很重要。

> **注意**
>
> 还有其他调试工具可以帮助可视化你的总线。`lsmod | grep i2c` 会给出如下输出：
>
> ```
> st_pressure_i2c        16384  0
> st_magn_i2c            16384  0
> st_magn                20480  2 st_magn_i2c,st_magn_spi
> st_pressure            20480  2 st_pressure_i2c,st_pressure_spi
> st_sensors_i2c         16384  2 st_pressure_i2c,st_magn_i2c
> st_sensors             28672  6 st_pressure,st_pressure_i2c,st_magn_i2c,st_pressure_spi,st_magn,st_magn_spi
> industrialio           90112  9 st_pressure,industrialio_triggered_buffer,st_sensors,st_pressure_i2c,kfifo_buf,st_magn_i2c,st_pressure_spi,st_magn,st_magn_spi
> ```
>
> 这告诉你所有可用的传感器；此外，你可以运行 `sudo i2cdump 1 [address]` 来查询设备上各个设置的状态。

如果你想知道更多关于 `Sense HAT` 和 `Pi` 系统如何工作的细节，网上有相当多的文档；我只是想让你获得足够的概述，以便在后续编码中你知道某些功能从何而来。不过现在，我们将继续设置与 `LED` 和温度传感器的交互。我们将通过使用各种 `crate` 来控制传感器和显示器，然后为它们编写小型封装以满足我们需要的特定功能。

[¹]: 这些地址可能会因设备类型而异。

# LED 显示屏

我们列表上的第一个项目是 LED 屏幕。LED 屏幕就是我们启动树莓派时看到的、会亮起的那个大型 8x8 多色 LED 矩阵。由于我们的应用程序不使用标准屏幕，这个 LED 显示屏对于显示我们与用户的交互就变得至关重要，因为对于这个特定的设备来说，这就是我们正在使用的显示媒介。此外，我还想用它来展示圣诞节和万圣节的不同徽章，增加一点乐趣。

让我们先来梳理一下我希望显示屏展示的所有内容，然后我们再讨论如何实现。在表 9-2 中，我列出了我们将要编码的不同类型显示内容以及封装其逻辑的相应函数。

表 9-2 我们将在 Sense HAT 上创建的显示内容

| **名称** | **函数** | **描述** |
| --- | --- | --- |
| 空白 | `blank` | 在显示任何符号或序列后，清空屏幕。 |
| 问号 | `question` | 发生错误时显示一个问号。 |
| 处理中 | `processing` | 运行一个显示顺序方块的进度屏幕，用于等待其他系统响应时。 |
| 符号 | `display_symbol` | 用于在屏幕上显示一个 8x8 LED “图像”；这将是一个预定义的多色输出。 |
| 文本显示 | `display` | 将输出一组不同的文本，一次显示一个字母，预定义的等待时间为 800 毫秒。 |
| 文本滚动 | `scroll_text` | 同样显示一组文本，但不是一次移动整个字母，而是让文本滚动显示。 |

这些都是我们想要实现的相当多的函数，但每一个都将为我们解决所有的用例；我们需要向屏幕显示各种文本和其他任何内容。

首先，我们将利用 `sensehat-screen` crate ([`https://github.com/saibatizoku/sensehat-screen-rs`](https://github.com/saibatizoku/sensehat-screen-rs))。我们还将合并必要的功能，以允许我们执行各种文本显示。在代码清单 9-3 中，我添加了该 crate，并应用了用于显示和滚动文本的功能。

```
[dependencies]
sensehat-screen = { version = "0.2", default-features = false, features = ["fonts", "linux-framebuffer", "scroll"] }
```

代码清单 9-3 将 `sensehat-screen` 添加到我们的 Pi 应用程序中

我们还添加了用于控制字体和滚动的功能；为了在我们的应用程序中显示静态和滚动文本，这两者都是必需的；此外，`linux-framebuffer` 是我们写入 LED 的方式。还有其他功能，如 `rotate` 和 `clip`，我们没有使用，因此我没有包含它们，但您可以访问该网站并将额外的功能添加到您的个人应用程序中。

屏幕 crate 是一个自定义的模块，它通过 `sensehat_screen::Screen` 结构体来实现。我们将封装这个结构体，并实现前面提到的方法来与屏幕进行交互。`Screen` 本身是一个与 `linux-framebuffer` 交互的高级 API。`Screen` 将打开帧缓冲区的文件描述符，以便连接并写入 LED 矩阵。从那里，它只是写入我们的输入。输入以 `FrameLine` 结构体的形式出现，该结构体包含缓冲区所需的原始字节。然后，`Screen` 将获取 `FrameLine` 信息并将其写入 LED 矩阵。在创建我们的节日图片时，我们将直接把 Unicode 转换为字节；在其他情况下，我们将使用 crate 提供的包装器，允许我们将文本转换为原始字节，而无需我们自己创建字体目录。

## 帧

8x8 LED 显示屏将以 16 位 RGB565 颜色表示法在每个矩阵上显示颜色；这基本上为您提供了一种类似于您旧的 Atari Lynx（是的，非常老派的参考）的颜色调色板，但显然没有那么紧凑的模式。我们将向帧缓冲区发送一组 8x8 的 RGB 颜色。然而，这并不是一个真正的二维数组，而是一个 `u8` 一维数组，它将每个 LED 的 RGB 颜色分成两半。因此，您将得到一个大小为 128 的 `u8` 类型数组（`[u8; 128]`），即 8 x 8 x 2。这为每种颜色提供了两个字节，然后定义了每个 LED 矩阵的可能颜色。对于我们的“图像”，如南瓜、圣诞树以及任何其他静态显示，我们将在多行格式中设置常量，以便更容易可视化。

我们将向帧缓冲区提供一个 8x8 的颜色数组，该数组将颜色的十六进制表示转换为字节。单个像素是 16 位 RGB 颜色表示。一个挑战是确定要使用的颜色；大多数带有颜色选择器的在线网站使用 RGB888，这是网站 CSS 的标准。然而，LED 矩阵使用的是 RGB565；有一些网站可以轻松地获得颜色；以下两个 URL 是我用来选择颜色的：

*   [`https://chrishewett.com/blog/true-rgb565-colour-picker/`](https://chrishewett.com/blog/true-rgb565-colour-picker/) – 允许您调整红、绿、蓝以获取颜色和 RGB565 代码
*   [`https://trolsoft.ru/en/articles/rgb565-color-picker`](https://trolsoft.ru/en/articles/rgb565-color-picker) – 反向操作，允许您输入 RGB565 代码并查看其颜色

在代码清单 9-4 中，我有一个 128 `u8` 的圣诞树表示，我们将在 12 月份节礼日之前的一个月内使用它进行显示。

```rust
// Christmas Tree
pub const CHRISTMAS_TREE: [u8; 128] = [
0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xE0, 0x07, 0xE0, 0x07, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x00, 0x00, 0x00, 0x00, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0x00, 0x00, 0x00, 0x00,
0x00, 0x00, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0x00, 0x00,
0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07,
0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07, 0xE0, 0x07,
0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x61, 0x80, 0x61, 0x80, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x61, 0x80, 0x61, 0x80, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
];
```

代码清单 9-4 一个圣诞树的常量，文件位于 `led/mod.rs`

这将产生一棵顶部有灯，通体绿色的树。你会注意到在第二行我们有 `0xE0, 0x07, 0xE0, 0x07`；这代表两个 RGB565 颜色为 `07E0` 和 `07E0`（一种绿色）的 LED 灯。你可能会对输入和颜色感到疑惑，并注意到配对顺序与输入相反。这不是笔误；这就是你必须输入集合的方式。所以在添加颜色时请记住这一点。在图 9-4 中，您可以看到这将创建的输出。

![../images/481443_1_En_9_Chapter/481443_1_En_9_Fig4_HTML.jpg](img/481443_1_En_9_Fig4_HTML.jpg)

图 9-4 在 Sense HAT 上显示的圣诞树

这是一本黑白书籍，因此这里的颜色变化可能无法显示，但一旦您在开发板上运行代码，就会看到颜色。此外，我还添加了一些我们将用于同心方块显示（用于处理图像）的黄色方块，以及一个可用于十月份的南瓜。代码在存储库中；我没有把它包含在这里，因为我怀疑你们中没有人会逐行复制它。

## FrameProcessor 结构体

但现在我们对它有了理解，让我们回到为其添加代码。正如我所说，文本处理很简单，而图像处理则不然。我们将添加一个 `struct FrameProcessor`，它将作为一个简单的技巧来显示几个项目：

*   我们的一组黄色同心方块
*   一个问号
*   一个关闭帧，将被转换为 `[0x00; 128]` 的缓冲区，用于我们的空白显示

从一组 RGB 颜色创建 `FrameLine` 最简单的方法是创建 128 切片。然后，我们可以通过调用 `FrameLine::from_slice` 并传入该切片来创建 `FrameLine` 结构体。让我们看看清单 9-5 中的这段代码。

*   ➀ 创建一个包含所有单独黄色方块的数组。
*   ➁ 对于问号，我们希望其显示亮度仅为 50%。
*   ➂ 使用我们在 `led/mod.rs` 中定义的 OFF 帧切片初始化我们的新帧。
*   ➃ 问号使用来自 `sensehat_screen` 的 `font_to_frame` 将字体转换为 `FrameLine`。

```rust
struct FrameProcessor {
    off_frame: FrameLine,
    yellow_squares: [FrameLine; 4],
    question_mark: FrameLine,
}

impl FrameProcessor {
    fn new() -> FrameProcessor {
        let ys = [ ①
            FrameLine::from_slice(&super::YELLOW_SMALL),
            FrameLine::from_slice(&super::YELLOW_MED),
            FrameLine::from_slice(&super::YELLOW_LARGE),
            FrameLine::from_slice(&super::YELLOW_XL),
        ];

        // Question Mark
        let white_50_pct = PixelColor::WHITE.dim(0.5); ②
        let q_mark = FONT_COLLECTION.get('?').unwrap();

        FrameProcessor {
            off_frame: FrameLine::from_slice(&super::OFF), ③
            yellow_squares: ys,
            question_mark: font_to_frame(&q_mark.byte_array(), white_50_pct), ④
        }
    }
}
```

Listing 9-5 The code from the `FrameProcessor` ; file is in `led/screen.rs`

您会注意到这个 `struct` 不是公开的，它旨在仅供我们接下来创建的 `LedControls` 结构体使用，该结构体会将这些内容发送到 LED 矩阵。

## LED Controls

现在我们已经处理了一些图像用例，并了解了如何使用帧缓冲区进行显示，让我们将注意力转向实现显示到 LED 的代码。我们将创建一个 `LedControls` 结构体，它将封装所有对 `Screen` 和 `FrameProcessor` 的调用。这将驱动所有外部模块与 LED 显示的交互。在清单 9-6 中，我们正在创建该 `struct`。

*   ➀ 使用应用程序所需的所有来自 crate 的 `structs`。

*   ➁ LED 路径；这是与文件描述符通信的默认路径；在您的板子上应该也是相同的。

*   ➂ 我们的 `struct` 有两个需要在使用前实例化的属性。

*   ➃ Clone 将在需要传递给我们的身份验证模块时使用。

*   ➄ `LedControls` 的实现和创建。

```rust
use sensehat_screen::{font_to_frame, PixelColor, Screen, FrameLine, FONT_COLLECTION, Scroll}; ①
use std::thread;
use std::time::Duration;
const LED_DEV_PATH: &str = "/dev/fb1"; ②
pub struct LedControls {
    screen: Screen, ③
    frame: FrameProcessor
}
// Clone is needed because ::  pub trait FlowDelegate: Clone {
// so its constituent parts have to be Clone
// This is needed for our Authenticator
impl Clone for LedControls { ④
    fn clone(&self) -> Self {
        LedControls {
            screen: Screen::open(LED_DEV_PATH).unwrap(),
            frame: FrameProcessor::new()
        }
    }
}
impl LedControls {
    pub fn new() -> LedControls { ⑤
        LedControls {
            screen: Screen::open(LED_DEV_PATH).unwrap(),
            frame: FrameProcessor::new()
        }
    }
}
Listing 9-6
Creating the struct for LedControls; file is in led/screen.rs
```

注意，在克隆时创建新的 `FrameProcessor::new()` 可能不是一个好主意，因为您可能会让应用程序的两个不同部分同时写入屏幕，从而导致屏幕显示混乱。然而，在启动时，身份验证是一个阻塞过程，在您登录之前不会允许任何进一步的功能，所以这不应该发生。

这里特别需要注意两点：关于第 5 点，如果访问文件描述符时出错，这将导致 panic。我没有对其进行包装，因为如果发生这种情况，我们应用程序的其余部分将难以工作，因为我们永远无法将身份验证或其他任何内容显示到屏幕上。此外，您会注意到我们在这里是手动实现 `Clone`（第 4 点）而不是派生它。原因是 `Screen` 没有派生 `Clone`，因此我们无法使用自派生宏。对于我们的代码，我们只是打开到文件描述符的另一个连接。

接下来，我们将添加将输出到屏幕的各个函数。我不会在这里添加测试这些功能的代码，因为我们要等到将其与系统其余部分集成后再进行，但欢迎您在自己的 Pi 上跟随我们逐一进行测试。我们将能够使用之前创建的 `FrameLine` 实例传递给屏幕以将其写出。我们使用调用 `screen.write_frame` 并向其传递 `FrameLine`，这会将这些帧写入 LED。让我们看看我们实现的每个方法；您会注意到它们都遵循相同的一般模式。

### Blank Screen

清单 9-7 中首先是清空屏幕。这将使用我们刚刚创建的 `FrameProcessor` 中的 `off_frame`。

```rust
pub fn blank(&mut self) {
    self.screen.write_frame(&self.frame.off_frame);
}
}
Listing 9-7
Blanks the screen; file is in led/screen.rs
```

### Question Mark

此外，我们可以将多个 `write_frame` 调用与延迟结合起来，以改变显示的内容。在清单 9-8 中，我们首先显示一个问号，等待 3 秒，然后清空屏幕，因为此时我们不再需要问号了。

## 显示图像

在这里，我们利用之前创建的圣诞树和南瓜图像，将它们显示在屏幕上一段时间，然后关闭。现在，在清单 9-9 中，由于我们之前使用的图像格式是 `[u8: 128]`，我们必须先将其转换为 `FrameLine` 再进行处理。我们本可以将这两种显示逻辑都放入 `FrameProcessor` 中，但我不希望这个方法仅能显示那两种特定的图像。

```rust
pub fn display_symbol(&mut self, frame: &[u8; 128], length: u64) {
    let frame_line = FrameLine::from_slice(frame);
    self.screen.write_frame(&frame_line);
    thread::sleep(Duration::from_secs(length));
    self.screen.write_frame(&self.frame.off_frame);
}
```

**清单 9-9**

显示数组图像一段设定的时间，然后关闭屏幕；文件位于 `led/screen.rs`

## 处理屏幕

清单 9-10 中的处理屏幕函数将使用我们之前创建的黄色同心数组，并使其运行三次，使板子上看起来像是“忙碌”状态。理想情况下，你可以用中断或检查是否需要继续运行来使它更花哨，但这是一种可以在此基础上后续构建的简单实现。

```rust
pub fn processing(&mut self) {
    let sleep_time = 500;
    let yellow_squares = self.frame.yellow_squares;
    for x in 0..2 {
        for ys in &yellow_squares {
            self.screen.write_frame(ys);
            thread::sleep(Duration::from_millis(sleep_time));
        }
    }
}
```

**清单 9-10**

处理显示；文件位于 `led/screen.rs`

## 显示文本

最后，我们开始实际显示传入的文本。这里我们需要选择颜色，选择字体，然后将该文本转换为一个 `FrameLine`。在清单 9-11 中，我们在 800 毫秒后关闭屏幕之前显示文本。

* ➀ 接收传入的文本并将其转换为 `FontUnicode` 的向量。

* ➁ 现在将 Unicode 转换为字节数组表示。

* ➂ 将该字节数组转换为可用于写入 LED 的 `FrameLine`。

```rust
pub fn display(&mut self, word: &str) {
    // 获取屏幕文本
    // 使用宏来获取字体字符串
    let screen_text = FONT_COLLECTION.sanitize_str(word).unwrap(); ①
    let white_50_pct = PixelColor::WHITE.dim(0.5);
    // 显示各项
    for unicode in screen_text.chars() {
        if let Some(symbol) = FONT_COLLECTION.get(unicode) { ②
            let frame = font_to_frame(&symbol.byte_array(), white_50_pct); ③
            self.screen.write_frame(&frame); ④
        }
        thread::sleep(Duration::from_millis(800));
    }
    // 现在将显示屏重新关闭
    self.screen.write_frame(&self.frame.off_frame);
}
```

**清单 9-11**

显示文本字符串；文件位于 `led/screen.rs`

## 滚动文本

前面的清单只是逐个显示文本，每个字母之间有延迟，但一个更花哨的方法是让文本在 LED 显示屏上滚动。清单 9-12 中的代码将在屏幕上滚动文本。

* ➀ 为传入文本的每个内部字体创建一个 `PixelFrame` 向量，包含字体颜色和背景图像（黑色表示空白）。

* ➁ 创建将存储用于显示的像素帧的`Scroll`结构。

* ➂ 最后显示文本，从左到右滚动，每帧之间有 250 毫秒的延迟。

```rust
pub fn scroll_text(&mut self, word: &str) {
    let sanitized = FONT_COLLECTION.sanitize_str(word).unwrap();
    // 将 `FontString` 渲染为像素帧向量，
    // 描边颜色为蓝色，背景为黑色。
    let pixel_frames = sanitized.pixel_frames(PixelColor::BLUE, PixelColor::BLACK); ①
    // 从像素帧向量创建一个 `Scroll`。
    // 这将创建一些箭头用于滚动显示
    let scroll = Scroll::new(&pixel_frames); ②
    // 消耗由 `left_to_right` 方法返回的 `FrameSequence`。
    scroll.left_to_right().for_each(|frame| { ③
        self.screen.write_frame(&frame.frame_line());
        thread::sleep(::std::time::Duration::from_millis(250));
    });
}
```

`清单 9-12`

滚动文本跨屏显示的函数；文件位于`led/screen.rs`

你可以从左到右、从右到左、从上到下或从下到上任何方向滚动。每个方向都有一个适当命名的方法。

所有这些函数将为我们提供在应用程序其余部分与屏幕交互所需的所有工具。我建议尝试其中几个，以便掌握其用法。

## 温度显示

现在，让我们继续了解传感器输入。实际上，这块板子上有不少传感器，本节我们使用的`crate`能访问所有传感器。不过，陀螺仪和加速度计在本书的用例中并不太适用，但你可以稍后研究这个`crate`，学习如何访问和使用它们。在本书中，我们将专注于获取温度读数。板子上有两个温度传感器：一个与压力传感器集成在一起，另一个与湿度传感器集成。你可以使用任一传感器，或者同时使用两者并取其平均值。我们将只使用湿度传感器（实际上，我的一块`SenseHat`的压力传感器出了问题）。

在展示完整代码之前，我们先来逐步构建获取温度的功能。首先，我们需要导入所需的`crate`，这又需要一些微小的修改。我创建的分支添加了更多的特性标志，以便在不使用某些传感器时关闭它们，同时避免代码在访问传感器出现问题时发生 panic。如果你还记得之前访问压力传感器时的问题：如果它处于`UU`状态，代码就会 panic；我决定，既然你不打算使用那个传感器，这样做并不好。而特性标志似乎是改动最小的解决方式。因此，在清单 9-13 中导入`crate`时，将不会尝试使用或初始化压力传感器。

```
[dependencies]
sensehat = { version = "1.1.1", default-features = false, features = ["humidity"], git = "https://github.com/nusairat/sensehat-rs.git", branch = "chore/fix-retrieve-error"}
```

`清单 9-13`

在`Cargo.toml`中为我们的 Pi 应用添加`sensehat-screen`

你会注意到其中一个特性标志是`humidity`；我还添加了一个可用的`pressure`特性标志，但并未使用。之前我们讨论过如何在特定地址的`i2c`总线上与传感器通信。这个`crate`使用`i2cdev``crate`来为我们完成所有通信，从传感器获取所需的所有信息，并将其封装在一个易于使用的`struct`中。如果你好奇，`crate`中有一个`htss221.rs`模块，包含了所有如何与`i2cdev``crate`通信以及如何读取设备传输字节的代码和信息。`i2cdev``crate`是一个易于使用的`crate`，只要你知道要如何通信。例如，如果你想与湿度芯片交互，我们知道之前是通过`/dev/i2c-1`进行通信的；由于它连接到 GPIO 板上，从文档中我们也知道它的地址是`0x5f`；为了实例化`LinuxI2CDevice`来专门与该芯片通信，你只需要这样做：

`i2cdev::linux::LinuxI2CDevice::new('/dev/i2c-1', 0x5f)`

如果你搜索我们正在使用的`sensehat-rs``crate`，你会发现一条类似的用于初始化对板子访问的代码行。如果你遇到一个新的`i2c`总线设备，并且目前没有现成的支持，一个诀窍是找到一个对应的 Python 库。Python 有一个非常丰富的社区在创建 Pi 应用程序。你可以将其作为基础，了解需要向`i2c`读写何种数据。但让我们看看我们想要什么；我们想要访问温度读数；这很简单；在清单 9-14 中，我们初始化`SenseHat`并以摄氏度为单位检索温度读数。

```
let hat = SenseHat::new().unwrap()
let temp = hat.get_temperature_from_humidity().unwrap().as_celsius();
println!("Temp : {:?} C", temp);
```

`清单 9-14`

从湿度传感器确定温度

这将打印出当前的温度。你可以立即在本地尝试一下。

如果你真的试了，你会注意到温度似乎比你预期的要高一些。原因是这些传感器紧挨着板子和其他芯片，它们加热了`HAT`传感器周围的空气。它捕捉到了我们的 Pi 散发出的热量，从而给出了一个不准确的读数。现在，如果你只关心记录温度的剧烈变化，那么这可能没问题，你可以继续。然而，如果你想尝试获得更准确的温度，我们可以做几件事。

### 校准温度读数

我们能做的第一件事是弄一条带状电缆，将`SenseHat`移到远离板子的地方；这将有助于产生更准确的读数，因为它不会拾取 Pi CPU 的热量。不过，这样看起来不好，我并不是特别喜欢这个解决方案。

另一个解决方案需要我们做两件事：

1.  获取 CPU 的温度，我们可以用它来知道传感器的温度被偏移了多少。

2.  应用一个系数来尝试确定校准后的差值。

本质上，我们将使用以下等式来确定真实温度：

`temp_calibrated = temp - ((cpu_temp - temp)/FACTOR)`

这将取 CPU 温度减去传感器温度的差值，然后除以一个系数，得出我们要减去的量。这个系数是棘手的部分；这是一个基于 Pi 的读数和实际温度计读数计算出的值。如果你有时间和家里有真正的温度计，我建议在一天中读取六次左右的数据，代入该等式并取平均值，以获得适用于你所在区域的最准确的系数。或者，如果你想要一个更平均的系数，Weather Underground Pi 项目已经做过了。我们可以使用他们确定的系数并将其推广到所有人。它不会那么精确，因为涉及到地点和其他因素，但他们得出的系数是`5.466`。这个系数对我来说提高了准确性，但仍未达到 100% 准确。但你至少了解了我们试图实现的目标。如果你愿意，运行这个程序并创建你自己的系数来使用。^(¹³)

### 读取 CPU 温度

读完上面内容后，你可能问自己的一个问题是，我如何获取 CPU 温度？实际上比你想象的要容易；温度以摄氏度为单位设置在文件`/sys/class/thermal/thermal_zone0/temp`中。现在我们掌握了所有需要的细节。让我们开始写代码；我们将做类似于处理 LED 的事情，创建一个`Atmospheric`包装`struct`来返回格式化的温度版本。这个结构将封装与`SenseHat`的连接。在清单 9-15 中，我们创建`Atmospheric struct`，它有一个公共方法`get_temperature()`，将以华氏度返回温度。

*   ➀ 将包含 CPU 温度的文件位置设为常量。

*   ➁ 我们唯一的属性是来自`crate`的`SenseHat struct`。

*   ➂ 实例化`struct`；请注意，如果你添加了任何在我们的`i2cdetect`中被标记为`UU`的特性（即传感器），这将失败。

*   ➃ 从湿度传感器以摄氏度为单位检索温度。

*   ➄ 从文件中检索热区温度。

*   ➅ 将字符串温度转换为浮点数。

*   ➆ 应用我们之前讨论过的等式，使用刚刚检索到的温度。

*   ➇ 将温度转换为华氏度，因为尽管我有两个科学学位，但我住在使用华氏度的美国。

*   ➈ 将值格式化回仅保留一位小数，因为计算出的值有很多小数位。

## 操纵杆控制

你可能没有注意到，但 Sense HAT 顶部靠近以太网口的位置有一个小按钮，这就是我们的操纵杆。操纵杆可以向左、右、上、下移动，甚至还有一个中心开关。使用 `sensehat-stick` crate（[`https://github.com/saibatizoku/sensehat-stick-rs`](https://github.com/saibatizoku/sensehat-stick-rs)）可以让我们轻松地与操纵杆进行交互。这个 crate 允许我们检测操纵杆的方向和执行的动作。本章我们将只使用这个 crate 做一些基本的操作，但在后面的章节中，我们将扩展这个模块。

现在，让我们先将这个 crate 添加到依赖项中。在清单 9-16 中，我们添加了 `stick`。

```toml
[dependencies]
sensehat-stick = { version = "0.1", default-features = false, features = ["linux-evdev"], git = "https://github.com/nusairat/sensehat-stick-rs.git" }
```

*清单 9-16：在我们的 `Cargo.toml` 中为 Pi 应用添加 `sensehat-stick-rs`*

我不得不再次为此更新这些 crate；之前有一个问题，虽然这个 crate 允许你查看所有动作，但它不允许你对任何动作进行比较或相等比较。与操纵杆交互需要执行一个无限循环，处理传入的事件。在清单 9-17 中，我们有一个简单的示例，获取事件并打印结果。

```rust
use sensehat_stick::{JoyStick, JoyStickEvent, Action, Direction};

let stick = JoyStick::open().unwrap();

loop {
    for ev in &stick.events().unwrap() {
        info!("Stick -- {:?}", ev);
    }
}
```

*清单 9-17：与操纵杆交互的简单示例*

每个事件都有一个 `action` 和一个 `direction`；各种方向是 `Enter`-`Up`-`Down`-`Left`-`Right`。

各种动作是 `Release`-`Press`-`Hold`。

我认为这些含义是相当不言自明的。继续在你的应用程序中运行代码，将其放在 `main` 函数的最后，当你移动操纵杆时，你可以看到它产生的一些输出。我们稍后将创建一个 `joystick` 模块来帮助我们的交互。

## 创建交互

至此，你应该能够与树莓派上的各种传感器进行交互了，希望你已经运行了一些快速测试。这是简单的部分，因为在 Rust 中一次性作为单个调用运行所有东西是直接的。但现在，我们希望将我们所做的一切结合成几个交互。

正如我在本节开始时提到的，我们将通过 `tokio` crate 使用通道。这些通道将允许多个生产者和一个消费者。当然，问题随之而来，我们生产什么，消费什么。对于我们的应用程序，生产者将一次产生一个命令。命令将是枚举类型，我们将来可以轻松扩展。目前，我们的命令枚举如清单 9-18 所示。

```rust
#[cfg(feature = "ch09")]
#[derive(Debug)]
pub enum Action {
    ShowTemperature,
    Print(Display)
}

#[derive(Debug)]
pub enum Display {
    Halloween,
    Christmas,
    QuestionMark,
    Text(String)
}
```

*清单 9-18：我们将用于模式第一次迭代的命令；文件在 `manager.rs` 中*

这些命令将处理显示温度和将文本或图像打印到屏幕上的两个主要用例。最终，我们的消费者将从通道接收命令，并对我们之前创建的 `LedControls` 和 `Atmospheric` structs 执行操作。

首先，我们将创建两个主要的模块集合来产生以下命令：`daily` 模块和 `joystick` 模块。

*   **每日** – 一个按时间间隔运行的模块，用于在上午 8 点显示温度，并在中午显示圣诞树或南瓜（如果正值圣诞节或万圣节季节）。

*   **操纵杆** – 一个在我们点击不同方向时执行动作的模块。本章中，当你按下中心键时，它会显示温度。

当所有这些组合在一起时，我们将拥有一个 Pi 开发板，它可以响应用户实时发生的命令，同时也可以针对相同的模块执行后台例行操作。这本质上为我们提供了对单一组件的多线程、多模块访问，而不会违反任何借用检查，也不会不断创建新的传感器输入从而可能导致死锁。

### Tokio 异步运行

在之前的章节中，我们主要在使用 `Rumqtt` crate 时用到了 `tokio`，但现在让我们深入一点细节。Rust 在 2019 年的异步处理发生了相当大的变化，`tokio` 包也随之更新。如果你使用过 0.1 版本的 `tokio`，你不得不直接实例化相当多的运行器，并且必须通过 Promise 和 Future 来处理你的流程。现在，借助 Rust 1.39 版本的 `async` 特性，我们将使用**轮询**而不是 Promise/Future 的方式。Tokio 0.2 充分利用了新的 `async`/`await` 方法。

`async`/`await` 允许开发者异步创建一个函数，然后 `await` 数据返回和处理完成。我们将使用它来运行我们的调度器。

首先，让我们在清单 9-19 中设置我们的依赖项，以包含最新的 `tokio` 和 `futures` crate。这个 crate 贡献者众多，更新频繁，所以不要因为 0.3 版本号而却步，他们有着通往 1.0 的坚实路线图，并且在 Discord 上非常积极地回应问题。

```
[dependencies]
tokio = { version = "0.2.4", features =["full"] }
tokio-timer = "0.2.12"
futures = "0.3"
```

*清单 9-19: `tokio` 和 `futures` crate 依赖项，代码在文件 `Cargo.toml` 中*

现在，在 `main` 方法的末尾，我们将调用一个异步方法，该方法将启动所有后台线程。在这里，我们创建一个通道，用于在它们之间传递值。这个通道的操作类似于你在 Go 等语言中可能用过的通道。通道本身用一个缓冲区初始化，我们保持其较小，因为大部分通信将由与树莓派交互的用户执行，因此缓冲区大小永远不应该变得太高。通道返回两个对象：一个发送器和一个接收器。发送器用于向通道传输数据，接收器接收数据。在清单 9-20 中，我们创建将在 `main` 中运行的函数；之后，我们将实现它调用的每个函数。

*   ➀ 使用宏定义快捷方式，创建一个带有默认 `threaded_scheduler` 的 `Builder::new` 来启动我们的异步处理。

*   ➁ 创建缓冲区初始化为 100 的通道。

*   ➂ 因为我们不能将发送器传递给多个模块，所以我们需要为要传递给它的每个模块克隆它。

*   ➃ 运行我们的日常后台脚本，在达到每日输入时间时发送命令。

*   ➄ 等待我们的摇杆输入，根据输入发送命令回来。

*   ➅ 我们包装 `LedControls` 和 `Atmospheric`，因为它们将被异步运行在管理器中。

*   ➆ 调用我们的管理器，它将永远等待传输。

```rust
#[tokio::main] ①
async fn run(matches: &ArgMatches, uuid: &Uuid) -> Result<(), Box<dyn std::error::Error>> {
    use tokio::sync::mpsc;
    info!("Setup and start our channel runners ...");
    // 定义发送用的缓冲区
    let (tx, rx) = mpsc::channel(100); ②
    let joy_tx: Tx = tx.clone(); ③
    let daily_tx: Tx = tx.clone();
    // 启动我们的定时器匹配器
    // 我们希望在认证之后执行此操作，以免被登录过程打断；这也将异步运行
    daily::run(daily_tx); ④
    // 现在设置并运行摇杆；⑤
    joystick::run(joy_tx);
    // 准备好我们的接收器
    let led_controls = Arc::new(Mutex::new(LedControls::new())); ⑥
    let atmospheric = Arc::new(Mutex::new(Atmospheric::new()));
    manager::run(rx, &led_controls, &atmospheric).await; ⑦
    debug!("Complete");
    Ok(())
}
```

# 清单 9-20：tokio 异步代码的实现

代码在文件 `main.rs` 中

在这个函数中，你有三个我们尚未定义的调用；让我们来定义它们。

## 日常运行

我们的第一站是设置 `daily` 模块。`daily` 模块是一个每小时整点触发事件检查器的模块，也会在我们首次启动应用程序时触发。在这个模块中，我们将生成一个无限循环的线程。然后我们将在循环内部触发事件。现在，我们不希望有一个不断检查的无限循环，因为那会浪费资源。相反，我们将利用 `tokio::time` 模块来控制触发的时间间隔和持续时间。拥有这个持续时间将使我们能够只在整点时触发事件检查器。我们将把循环与间隔检查结合使用。我们首先创建间隔，给定我们希望它开始的时间和持续时间；从那里，我们可以让间隔 `tick`，暂停直到时间过去。这使我们在清单 9-21 中有能力每小时运行一次代码。

*   ➀ 获取本地时间；这将用作计算距离整点还有多久的基础。
*   ➁ 确定距离整点还有多少分钟，因为我们希望在整点触发此操作。
*   ➂ 加上这个差值，现在 `time_at_hour` 将是下一个小时的时间（即，如果是 3:37，现在这个变量将是 4:00）。
*   ➃ 创建我们的间隔；第一个参数是开始时间，第二个是间隔；在这种情况下，我们每 60 分钟检查一次。
*   ➄ 为我们的异步调用生成一个新线程。
*   ➅ 运行初始调用，打印圣诞树或南瓜。
*   ➆ 这是无限循环的开始；这将等待在整点发生的第一个 `tick`。
*   ➇ 在整点，现在运行 `display`。
*   ➈ 其他调用函数使用的 `send` 方法将我们的 `Action` 发送到接收器。

```rust
const INTERVAL_IN_SECONDS: u64 = 60 * 60;
pub fn run(mut tx: Tx) {
    use std::ops::Add;
    let local: DateTime<Local> = Local::now(); ①
    let min = local.minute();
    // 确定距离整点还有多少时间
    let time_from_hour = 60 - min; ②
    debug!("Min from hour : {:?}", time_from_hour);
    let time_at_hour = Instant::now();
    time_at_hour.add(Duration::from_secs((60 * time_from_hour).into())); ③
    // 计算间隔
    let mut interval = interval_at(time_at_hour, Duration::from_secs(INTERVAL_IN_SECONDS)); ④
    tokio::spawn(async move { ⑤
        // 启动时运行初始调用，之后运行定时器
        run_initial(&mut tx).await; ⑥
        loop {
            interval.tick().await; ⑦
            info!("Fire the Timer Checker; ");
            display_special(&mut tx); ⑧
        }
    });
}
async fn send(tx: &mut Tx, action: Action) { ⑨
    if let Err(_) = tx.send(action).await {
        info!("receiver dropped");
        return;
    }
}
```

*清单 9-21：主日常运行器，它将循环运行我们的特殊打印，代码在文件 `daily.rs` 中*

这里需要注意几点，`tx.send` 只能在 `async` 函数中调用，这也意味着它的父函数也必须是一个 `async` 函数，依此类推。这就是为什么你会看到一层又一层的 `async`，直到你到达 `tokio::spawn`；从那时起，函数上的 `async` 修饰就不再是必需的了。同样，这个 `send` 方法也会出现在其他模块中，但我们不会在书中每次都打印出来。

我们也应该更好地处理来自接收器的错误，但这段代码本身已经足够复杂了，这是读者在实际应用中需要考虑的事情。

接下来，让我们看看那个在 Pi 应用首次启动时运行的 `run_initial` 函数；在清单 9-22 中，我们有了这个函数，它将检查是否是圣诞节或万圣节。

```rust
async fn run_initial(tx: &mut Tx) {
    let local: DateTime<Local> = Local::now();
    if is_christmas(&local) {
        send(tx, Action::Print(Display::Christmas)).await;
    }
    else if is_halloween(&local) {
        send(tx, Action::Print(Display::Halloween)).await;
    }
}
```

*清单 9-22：检查是否是圣诞节或万圣节，代码在文件 `daily.rs` 中*

接着，在清单 9-23 中，我们运行每小时执行一次的 `daily_special`，它会发送一个动作，在上午 8 点或中午显示温度；如果是圣诞节或万圣节，则分别显示圣诞树和南瓜图案。

```rust
async fn display_special(tx: &mut Tx) {
    let local: DateTime = Local::now();
    // 现在根据变量切换显示内容
    // 我们只在整点调用此函数，因此无需检查分钟
    // 也可能是延迟触发，因此最好不要太精确
    if local.hour() == 8 {
        //display_weather(tx);
        send(tx, Action::ShowTemperature).await;
    }
    else if local.hour() == 12 {
        if is_christmas(&local) {
            send(tx, Action::Print(Display::Christmas)).await;
        }
        else if is_halloween(&local) {
            send(tx, Action::Print(Display::Halloween)).await;
        }
    }
}
```

*清单 9-23：我们的每日检查器，每小时运行一次，代码文件为 `daily.rs`*

最后，我们应该看一下清单 9-24 中用于检查当前是否为十月（万圣节）或十二月（圣诞节）的函数。

```rust
fn is_halloween(local: &DateTime) -> bool {
    local.month() == 10 && local.day() == 31
}
fn is_christmas(local: &DateTime) -> bool {
    // 圣诞节前（25 日及之前）的任何一天
    local.month() == 12 && local.day() <= 25
}
```

*清单 9-24：检查是否为十月，或是否为十二月 26 日之前，代码文件为 `daily.rs`*

本节向我们展示了如何循环运行一个已生成的函数，以及如何创建一个时间间隔和持续时间。

## 操纵杆

我们之前讨论过操纵杆代码，但没有为应用程序专门编写任何代码；现在让我们回过头来编写一些代码。这段代码将结合你之前看到的 `tokio` 异步处理和我们之前完成的操纵杆代码。我们将创建一个新模块 `joystick`，其入口点为模块的 `run(__)`。同样，我们需要创建一个生成的线程并在其中循环，只是这一次在清单 9-25 中，我们检查事件输入并相应地响应事件。

*   ➀ 遍历接收到的任何事件。
*   ➁ 检查温度事件；我们将在后续章节中进一步扩展此功能。

## 接收器

正如你在所有这些代码中清楚看到的，每次我们都在发送回我们之前定义的枚举。在某些情况下，我们传入动态值，如文本；在其他情况下，它们是单一的命令，如`ShowTemperature`，但每一个都通过发送器发送。现在我们将为这些命令创建接收器。在清单 9-27 中，我们有一个接收器，它等待一个事件，即`rx.recv().await`；这将等待事件并持续运行，等待下一个事件。顺便说一句，这种永久等待也是为什么我们不必在`main.rs`中添加`loop{}`的原因，因为这个`await`将无限期地等待下一个命令出现。

*   ➀ 定义`Action`类型的发送器和接收器；这在其他模块中用作类型快捷方式，以了解正在发送的发送器的类型；它可以是任何结构体或枚举，但每个通道的结构体/枚举必须相同。
*   ➁ 等待接收器接收传输的数据。
*   ➂ 匹配我们的动作（Actions）。
*   ➃ 匹配我们的显示（Displays）。

```rust
pub type Tx = mpsc::Sender; ①
pub type Rx = mpsc::Receiver;

#[cfg(feature = "ch09")]
pub async fn run(   mut rx: Rx,
                    led_controls: &Arc<Mutex<LedController>>,
                    atmospheric: &Arc<Mutex<Atmospheric>>) {
    // 接收信息
    while let Some(action) = rx.recv().await { ②
        info!("接收到 :: {:?}", action);
        // 现在让我们解析应该发生什么动作。
        match action { ③
            Action::ShowTemperature => {
                display_weather(&atmospheric, &led_controls);
            },
            Action::Print(display) => { ④
                match display {
                    Display::Halloween => {
                        display_halloween(&led_controls);
                    },
                    Display::Christmas => {
                        display_christmas(&led_controls);
                    },
                    Display::Text(text) => {
                        display_text(text, &led_controls);
                    },
                    Display::QuestionMark => {
                        question_mark(&led_controls);
                    }
                }
            },
        }
    }
}
```
清单 9-27：我们的接收器等待处理，代码文件为 `manager.rs`

最后，在清单 9-28 中，我们在本节中一直致力于的所有内容汇集在一起。你创建的传感器结构体现在被我们传递的各种命令调用。对于我们要添加的每个命令，我们都必须创建一个相应的函数来处理。你的逻辑主要应该仍然发生在生产者中；这只是为了处理开发板提供的交互。

```rust
pub fn run(mut tx: Tx) {
    let stick = JoyStick::open().unwrap();
    run_on_loop(stick, tx);
}
fn run_on_loop( mut stick: JoyStick,
                mut tx: Tx) {
    use tokio::task;
    info!("在操纵杆上运行异步调用");
    // 使用 Spawn Blocking，因为操纵杆事件是阻塞调用，否则我们可能会阻塞当前线程
    task::spawn_blocking(move || { ①
        loop {
            // TODO : 添加一些逻辑来分隔时间，否则如果你按住按钮
            // 可能会导致它显示 5 次
            for ev in &stick.events().unwrap() {
                info!("操纵杆 -- {:?}", ev);
                // 根据事件创建响应
                // 可以为空，因为处理逻辑在内部
                if check_temp_event(&ev) { ②
                    info!("检查温度事件");
                    send(&mut tx, DisplayAction::ShowTemperature)
                }
                // TODO 我们稍后会为此添加更多复杂性
                else {
                    // 让我们只显示一个问号
                    warn!("不支持的事件");
                }
            }
        }
    });
}
```
清单 9-25：操纵杆响应，代码文件为 `joystick.rs`

最后，在清单 9-26 中，我们将实现`check_temp_event`函数，该函数将检查用户是否按下并按住了按钮，这是在屏幕上显示温度的触发条件。

```rust
fn check_temp_event(ev: &JoyStickEvent) -> bool {
    // 当按钮被按住时。
    if ev.action == Action::Hold
        && ev.direction == Direction::Enter {
        return true;
    }
    return false;
}
```
清单 9-26：检查用户是否希望查看温度，代码文件为 `joystick.rs`

我们现在拥有了本章创建的所有生产者；你可能有三组生产者向接收器发送数据以供使用。

```markdown
### `question_mark` 和 `display_*` 函数

```rust
fn question_mark(led_controls: &Arc<Mutex<LedController>>) {
    //let mut led = Arc::get_mut(&mut led_controls).unwrap();
    let mut led = led_controls.lock().unwrap();
    led.question();
}

// 显示圣诞树 30 秒
fn display_christmas(led_controls: &Arc<Mutex<LedController>>) {
    let mut led = led_controls.lock().unwrap();
    led.display_symbol(&CHRISTMAS_TREE, 30);
}

// 显示南瓜树 30 秒
fn display_halloween(led_controls: &Arc<Mutex<LedController>>) {
    let mut led = led_controls.lock().unwrap();
    led.display_symbol(&HALLOWEEN, 30);
}

fn display_weather(atmospheric: &Arc<Mutex<Atmospheric>>, led_controls: &Arc<Mutex<LedController>>) {
    let mut atmo = atmospheric.lock().unwrap();
    let temp: String = atmo.get_temperature();
    let mut led = led_controls.lock().unwrap();
    led.display(&temp);
}

// 显示任何文本
fn display_text(text: String, led_controls: &Arc<Mutex<LedController>>) {
    let mut led = led_controls.lock().unwrap();
    led.scroll_text(&text);
}
清单 9-28
处理每条消息，代码文件为 `manager.rs`
```

本节为我们开始能够扩展开发板的功能以及扩展后台处理提供了基础，这些后台处理在我们向树莓派添加其他模块时将是必要的。树莓派是功能强大的计算机，因此只要保持所有的内存和借用安全措施到位，不要害怕创建一个多线程设备。

## 登录

现在我们可以与开发板设备进行交互，但仍需要与之前创建的那些需要用户身份的端点进行更多交互。为了与这些服务交互，我们需要一个经过身份验证的用户。这个经过身份验证的用户将允许我们向服务器发送请求令牌，以验证我们的用户并确认他们有权限访问设备。

在第 6 章，我们介绍了设备认证流程。在那一章中，我们通过 `curl` 命令和 Web UI 交互展示了如何使用 `Auth0` 执行设备流程认证。在本章中，我们将把这些交互集成到我们的代码中，并整合到我们的树莓派应用程序中。

### Yup OAuth 2

`Rust` 有相当多不同的身份验证库，我查看了其中几个。`yup-oauth2` 是其中比较流行的一个，拥有扎实且多样化的功能集。我选择它的主要原因在于，其他库都没有像 `yup-oauth2` 那样为设备流程提供必要级别的交互。记住，设备认证流程会调用服务器获取一个代码，将其返回给用户，然后不断检查服务器以确保用户已通过身份验证。这不是我想要自己定制的代码。

`yup-oauth2` 唯一的缺点是它似乎非常偏向于 `Google OAuth 2` 设备流程，这在使用百分比方面可能说得通；然而，这意味着开箱即用的情况下，它并不满足我们的需求。主要有一个关键点需要定制，即发送的 `device_code` 的名称；这个字段是不可配置的，而我们需要配置它，因为 `Auth0` 期望它是 `device_code`，而 `Google` 只期望它是 `code`，这对于 `Auth0` 是不同的。`code` 在 `yup-oauth2` 中是硬编码的，因此让这个库工作的唯一方法就是将其分叉。我们不得不再次使用一个修改版本；你可以在 [`https://github.com/nusairat/yup-oauth2/`](https://github.com/nusairat/yup-oauth2/) 找到该版本。他们做了相当多的更改；事实上，从我开始撰写本章到完成这本书，代码发生了巨大变化，他们正在不断地改进这个库。

让我们来谈谈我们将要编码到我们设备上的流程：

*   在应用程序启动时，应用程序将检查文件系统中存储的有效 JSON Web Token；如果它存在且有效，你将正常继续并被视为已登录。

*   如果令牌不存在，则调用 `Auth0` 获取一个用于认证的设备代码。

*   将设备代码显示在 `LCD` 上，以便最终用户知道他们需要使用的设备代码是什么。

*   在后台，定期检查用户是否已通过身份验证。

*   一旦通过身份验证，继续执行后续步骤。

幸运的是，其中大部分功能开箱即用，只需要我们配置应用程序即可。对于认证功能，我们将创建自己的库。这将使我们在编写其他需要认证的应用程序时获得更大的重用性。

由于认证必须直接与 `LedControls` 通信，而它现在位于自己的库中，这带来了另一个问题，但也给了我们一个新的学习体验；如何让我们在上一节创建的 `LedControls` 与这个库交互？解决方案是我们将使用 trait 来配置如何显示逻辑，这实际上是一个更好的方式，因为应用程序可能希望以不同的方式写出输出。

不过，让我们开始这个应用程序吧。由于这个应用程序将不是主 `Pi` 应用程序的一部分，而是作为它引用的库，让我们从创建一个库开始。我们仍然像往常一样使用 `cargo new`，但现在我们传入一个 `--lib` 标志，它会生成一个 `lib.rs` 而不是 `main.rs`。在列表 9-29 中，我们生成了这个应用程序。

我建议将其放在你的其他应用程序所在的同一级别；当我们需要引用它时，这将很有用。

```
➜ cargo new rasp-auth --lib
Created library `rasp-auth` package
➜ ls -al rasp-auth/src
total 8
drwxr-xr-x  1 joseph  staff   96 Dec 15 16:28 .
drwxr-xr-x  1 joseph  staff  192 Dec 15 16:28 ..
-rw-r--r--  1 joseph  staff   95 Dec 15 16:28 lib.rs
清单 9-29
创建 `rasp-auth` 库包
```

我们已经创建了库；现在让我们将 `Cargo.toml` 文件更新为清单 9-30 中的内容。

```
[package]
name = "authentication"
version = "0.1.0"
authors = ["Joseph Nusairat "]
edition = "2018"
[dependencies]
yup-oauth2 = {git = "https://github.com/nusairat/yup-oauth2.git", branch = "chore/fix-merge-errors"}
tokio = { version = "0.2", features = ["fs", "macros", "io-std", "time"] }
chrono = "0.4"
log = "0.4"
清单 9-30
更新 `rasp-auth` 库的 `Cargo.toml` 文件
```

这将包含本节所需的所有依赖项；你会注意到对于 `yup-auth2`，我引用了我 fork 的 `git` 目录，该版本包含支持 `Auth0` 的必要更改。

对于我们的库，接下来我们要编写的所有代码都将包含在 `lib.rs` 文件中。代码并不长，而且都在执行单一操作，因此添加多个模块没有意义。

### 认证库

这个库本质上需要做三件事：

1.  作为运行认证系统的封装器，以便我们在树莓派应用中尽量减少代码量。

2.  专门为 `Auth0` 创建一个流程以及一个设备流程序。

3.  实现一个通用显示封装器的使用。

在开始编码之前，我们先简单讨论一下 `yup-auth0` 的工作原理。`yup-auth0` `crate` 要求你在运行授权之前填充几个结构体：

*   `ApplicationSecret` – 包含授权端点和授权 URI，以及任何 SSL 证书、客户端 ID 和密钥。

*   `FlowDelegate` – 我们将要自定义的特征之一。针对我们的用途，有一个更具体的特征 `DeviceFlowDelegate`。该委托用于帮助 `OAuth` 系统确定在认证流程的每个阶段该做什么。它控制以下事件的流程：

    *   当用户代码被呈现时

    *   请求代码过期时

    *   等待中时

    *   被拒绝时
```

# 实现设备流认证

这些组件层层构建，直到我们的授权准备就绪可执行。持久化的 JSON 令牌让我们能够轻松地在重启和软件故障后访问令牌，而无需强迫用户不断重新授权。这个 crate 的额外好处是它会检查现有令牌，如果有效，就不会要求用户再次走授权流程。一旦执行，我们将在 `tokio` 中执行这个 future，等待获取最终令牌。在代码清单 9-31 中，我们展示了实现此功能的认证方法。

*   ➀ 用于定义我们传入的 `VisualDisplay`（稍后会详细介绍）。
*   ➁ 定义 `ApplicationSecret` 并设置我们特定于 `Auth0` 的 URI。
*   ➂ `FlowDelegate`；这里我们使用一个自定义结构体，以便能在 Sense HAT 上显示 PIN 码。
*   ➃ 创建 `authenticator`，它接收流委托以及认证成功时持久化到磁盘并可在刷新时重用的 JSON 位置。这里还接收我们特定于 `Auth0` 的 `grant_type`。
*   ➄ 为了获取响应中我们需要的所有令牌而添加的范围；你可能还记得这些与我们在第 6 章使用的范围相同。
*   ➅ 为给定范围运行用户认证，并使用我们在步骤 4 中创建的配置。
*   ➆ 清除我们的 LCD 显示屏，该显示屏上可能曾显示过设备代码。

```rust
pub async fn authenticate(&self) -> bool
where VD: VisualDisplay + Send + Sync { ①
// futures 使用所需的特征
info!("Authenticate");
// 创建我们的应用密钥
let application_secret = ApplicationSecret { ②
client_id: self.client_id.clone(),
client_secret: self.client_secret.clone(),
token_uri: format!("https://{}/oauth/token", self.url),
auth_uri: format!("https://{}/authorize", self.url),
redirect_uris: vec![],
project_id: Some(PROJECT_ID.to_string()),   // projectId
client_email: None,   // clientEmail
auth_provider_x509_cert_url: None,   // X509 cert auth provider
client_x509_cert_url: None,   // X509 cert provider
};
// 创建流委托
let flow_delegate = Auth0FlowDelegate { ③
output: self.output.clone()
};
let auth = DeviceFlowAuthenticator::builder(application_secret) ④
.flow_delegate(Box::new(flow_delegate))
.device_code_url(format!("https://{}/oauth/device/code", self.url))
.persist_tokens_to_disk(JSON_SECRET_LOCATION)
.grant_type("urn:ietf:params:oauth:grant-type:device_code")
.build()
.await
.expect("authenticator");
// 设置我们想要获取的数据范围
let scopes = &["offline_access", "openid", "profile", "email"]; ⑤
match auth.token(scopes).await { ⑥
Err(e) => warn!("error: {:?}", e),
Ok(t) => info!("token: {:?}", t),
}
// 现在解除阻塞，我们在返回前清空屏幕
let mut output_ctrls = self.output.lock().unwrap(); ⑦
output_ctrls.clear();
true
}
```

这个方法将运行基本的认证；如你所见，其中有不少需要我们仔细检查的组成部分：

*   `VisualDisplay` – 将是我们定义 `输入` 的特征。
*   `Access` – 这个函数将实现于其上的结构体。

## VisualDisplay

如前所述，我们需要让显示变得通用，特别是因为我们的应用需要显示到 LED 输出设备，但这也使认证库对于想显示用户数据的不同前端设备更具可重用性。将来，你可以重用此模块，并从我们的 LED 显示切换到 LCD 显示或 Android 显示，而无需更改认证模块。在代码清单 9-32 中，我们为显示所需的特征定义了三个函数。

*   ➀ 此 crate 所需的导入。
*   ➁ JSON 密钥存储位置；你可以在运行的应用之间共享此位置以发送认证请求。
*   ➂ 我们在 `Auth0` 中定义的项目 ID 名称。
*   ➃ `VisualDisplay` 特征。

```rust
use yup_oauth2::{self, ApplicationSecret, DeviceFlowAuthenticator}; ①
use yup_oauth2::authenticator_delegate::{DeviceAuthResponse, DeviceFlowDelegate};
use log::{info, warn};
// 用于将数据固定在内存中的某个点，确保其是一个稳定的内存位置
use std::pin::Pin;
use std::future::Future;
// 始终存储到这个位置
const JSON_SECRET_LOCATION: &str = "tokenstorage.json"; ②
// 或许应该是一个命令行参数
const PROJECT_ID: &str = "rustfortheiot"; ③
pub trait VisualDisplay { ④
fn clear(&mut self);
fn display_text(&mut self, text: &str);
fn display_processing(&mut self);
}
```

我们在该特征上定义了三个方法：

*   `clear` – 清除显示，清空屏幕，以便任何输出不会残留。
*   `display_text` – 显示我们想要显示的任何输出文本。这可以是用户代码或错误响应。
*   `display_processing` – 用于显示一条输出，表明当前正在处理输入。

所有这些都涵盖了通过 LED 显示屏向用户显示状态的所有用例；这种使用特征的方法也允许我们根据需要添加新功能。

## 入口点结构体

接下来，我们将探讨一个将被创建的`结构体`，用以实例化我们对这个应用程序的访问。这将是一个`访问结构体`；它将包含特定于你个人认证应用程序的信息。在代码清单 9-33 中，我们定义了初始结构体。

```rust
pub struct Access {
    client_id: String,
    client_secret: String,
    url: String,
    output: Arc<Mutex<Box<dyn VisualDisplay>>>
}
```

*代码清单 9-33：作为我们应用程序公共输入的 Access 结构体*

前三个项目直接关系到你个人的`Auth0`账户，当我们在实例化`Access`时，你需要填入自己的值。第四个项目，即`output`，是驱动我们向显示设备输入的组件。由于我们正在执行多线程访问，我们也将其包装在一个`Arc<Mutex<T>>`调用中。

现在在代码清单 9-34 中，我们将为此定义实现。你实际上已经看到了我们将放入`impl`中的一个方法，它是我们之前定义的`authenticate`函数。但现在，让我们也为`impl`定义一个 where 子句以及一个用于实例化的方法。where 子句是必需的，这样编译器才能知道`VisualDisplay`上有哪些特定的特征，并且这些特征是后续这些函数调用所需要的（我通常倾向于在函数需要被其直接模块外部访问时使用`new`）。

*   ➀ 定义`VisualDisplay`要在我们应用程序中被使用所需实现的条件。
*   ➁ 创建`Access`结构体的`new`函数。

## impl Access

```rust
impl Access
where
    VD: VisualDisplay + Send + Clone + 'static ①
{
    pub fn new(client_id: String, client_secret: String, url: String, output: Arc<Mutex<Box<dyn VisualDisplay>>>) -> Access { ②
        // 如果存在，则获取访问令牌
        Access {
            client_id: client_id,
            client_secret: client_secret,
            url: url,
            output: output
        }
    }
}
```
**代码清单 9-34**
为 `Access` 结构体定义 impl

需要 `Send`、`Clone` 和 `'static`，因为 `VisualDisplay` 将在身份验证生命周期的各个阶段使用，并且未来的调用（利用 `Send` 特征）以及流程委托（需要 `Clone` 特征）要求它们必须存在。这是 Rust 中相当标准的程序，它允许我们强制要求传递的属性上必须具备某些特征。此外，我们在代码清单 9-31 中定义的方法将成为此实现的一部分。

至此，你几乎拥有了认证所需的一切，这里还需要实现最后一套代码，那就是创建我们自己的流程委托。

### Auth0 FlowDelegate

最后一套代码是我们对 `FlowDelegate` 的实现；我们确实需要创建自己的流程委托有两个原因：

1.  我们需要覆盖默认设置，以在 JSON 授权请求上使用特定于 `Auth0` 的属性，而不是特定于 Google 的属性。

2.  我们希望将设备代码的输出定制到 LED 显示屏，而不是仅仅输出到默认的控制台日志。

为了输出到 LED 显示屏，我们将必须传入我们的 `VisualDisplay`，以便代码能够访问它。在代码清单 9-35 中，我们设置了在 `authentication` 方法中实例化的 `struct`。

```rust
use std::sync::{Arc, Mutex};
// Flow Delegate 需要 Clone
#[derive(Clone)]
pub struct Auth0FlowDelegate {
    output: Arc<Mutex<Box<dyn VisualDisplay>>>
}
```
**代码清单 9-35**
定义 `Auth0FlowDelegate`

结构体现在已经设置好；我们现在需要实现 `FlowDelegate` 特征，这将使应用程序能够工作。在代码清单 9-36 中，我们开始 `FlowDelegate` 的实现。

*   ➀ 定义我们正在为 `FlowDelegate` 特征实现 `Auth0FlowDelegate`。
*   ➁ `clone` 是 `FlowDelegate` 中使用的任何属性所需要的，这就是我们需要将其添加到我们的 `VisualDisplay` 上的原因。
*   ➂ 发送调用，将我们的用户代码显示到 LED 显示屏上。

```rust
impl DeviceFlowDelegate for Auth0FlowDelegate ①
where
    VD: VisualDisplay + Send + Sync ②
{
    /// 向用户显示使用用户代码的指令
    fn present_user_code( ③
        &'a self,
        resp: &'a DeviceAuthResponse,
    ) -> Pin<Box<dyn Future<Output = ()> + Send + 'a>> {
        Box::pin(present_user_code(&self.output, resp))
    }
}
```
**代码清单 9-36**
`Auth0FlowDelegate` 的实现

我们需要做的最后一件事是输出设备代码。由于我们的树莓派只有一个 LED 显示屏，我们将需要向 LED 输出设备代码，以便最终用户知道该做什么。我们将以“ > [设备代码]”的格式输出；理想情况下，你会在用户手册中告诉用户，当他们看到屏幕上出现破折号时，需要进行身份验证。在代码清单 9-37 中，我们实现了 `present_user_code` 来执行该功能。

*   ➀ 将用户代码和验证 URL 打印到日志器中；这是为了便于我们的调试目的。
*   ➁ 获取我们传递给授权过程的 `VisualDisplay` 输出。这里我们进行解包和锁定，这是从 `Arc<Mutex<T>>` 获取对象所必需的。
*   ➂ 将设备代码输出到我们的 LED 显示屏。这将为用户提供一个可视化的设备代码表示，用于登录。
*   ➃ 更改 UI 以显示一个重复的“正在处理”图像。

```rust
async fn present_user_code(output: &Arc<Mutex<Box<dyn VisualDisplay>>>, resp: &DeviceAuthResponse)
where
    VD: VisualDisplay {
    use chrono::Local;
    info!("请在 {} 输入 {} 并授予此应用程序访问权限", resp.user_code, resp.verification_uri); ①
    info!("您的有效时间截止到 {}。", resp.expires_at.with_timezone(&Local));
    // 推送到 ED 显示屏
    let mut output_unwrap = output.lock().unwrap(); ②
    let text = format!("> {}  ", resp.user_code);
    // 有点假，因为在此函数之后它将停止处理
    output_unwrap.display_text(text.as_str()); ③
    output_unwrap.display_processing(); ④
}
```
**代码清单 9-37**
`Auth0FlowDelegate` 实现中的 `present_user_code` 函数

在理想情况下，你可能会重复代码或添加其他队列或必要的重复方式。我不想把代码弄得太复杂，所以这部分留给读者来完成。我们的库现在完成了；我们可以切换回将此代码集成到树莓派应用程序中了。

### 树莓派应用集成

最后一步是与树莓派应用程序本身进行集成。幸运的是，鉴于我们设计库文件的方式，这是一项相当容易的任务。首先，你需要再设置几个参数匹配器来存储我们的客户端 ID、密钥和认证 URI。我不会在这里实现它们（我们已经做过很多次了），但我们创建的这些参数的名称列在表 9-3 中。

**表 9-3: 用于认证的参数**

| 名称 | 缩写 | 描述 |
| :--- | :--- | :--- |
| `auth_client_id` | `-i` | 用于存储我们之前设置的 `Auth0` 设备流的客户端 ID。 |
| `auth_client_secret` | `-t` | 用于存储 `Auth0` 的客户端密钥。 |
| `auth` | `-a` | 我们的 `Auth0` 账户 URL；对于我的应用程序，我将默认值设置为 `rustfortheiot.auth0.com`。 |

理想情况下，你可以提交除 `client_secret` 外的所有属性值，这个你应该在启动时动态设置。更进一步，你可能希望将其存放在类似保险库（vault）的仓库中。接下来，我们需要实现一个 `结构体` 来实现 `可视化显示` 特质，因为库并不知道我们有一个 LED 矩阵可供显示。在代码清单 9-38 中，我们为 `LedVisualDisplay` 实现了该特质。

# 为 `LedControls` 实现 `VisualDisplay` 特性

```rust
impl authentication::VisualDisplay for LedControls {
    fn clear(&mut self) {
        // let mut led_control_unwrap = self.led.lock().unwrap();
        // led_control_unwrap.blank();
        self.blank();
    }
    fn display_text(&mut self, text: &str) {
        // let mut led_control_unwrap = self.led.lock().unwrap();
        // led_control_unwrap.scroll_text(text);
        self.scroll_text(text);
    }
    fn display_processing(&mut self) {
        // let mut led_control_unwrap = self.led.lock().unwrap();
        // led_control_unwrap.processing();
        self.processing();
    }
}
```

代码清单 9-38: 为我们的认证实现 `LedVisualDisplay`；代码位于 `main.rs`。

你会注意到，我们能够直接将 `可视化显示` 应用到 `LedControls` 上；这增加了额外的功能，并允许我们将 `LedControls` 简单地传递给认证模块。在代码清单 9-39 中，我提供了最后一段代码，它将使用那些传入 `LedControls` 的参数来调用认证库。

```rust
#[tokio::main]
async fn run_authentication(matches: &ArgMatches) {
    use authentication::Access;
    info!("Run Authentication ...");
    // Initialize the LED controls
    let led_controls = Arc::new(Mutex::new(LedControls::new()));
    let client_id = matches.value_of(args::auth_client_id::NAME).unwrap().to_string();
    let client_secret = matches.value_of(args::auth_client_secret::NAME).unwrap().to_string();
    let url = matches.value_of(args::auth0::NAME).unwrap().to_string();
    let access = Access::new(client_id, client_secret, url, led_controls);
    // Authenticate
    if access.authenticate().await == false {
        error!("Not Logged In:");
    }
}
```

代码清单 9-39: 我们树莓派应用程序 `main.rs` 中的 `run_authentication` 函数。

## 总结

在本章中，我们通过添加 Sense HAT 硬件极大地扩展了树莓派设备的能力。我们现在拥有一个能够与后端安全通信以及执行各种本地交互的设备。随着继续深入，我们将利用认证模块来传输和接收数据。