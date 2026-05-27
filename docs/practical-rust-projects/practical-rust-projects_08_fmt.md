# 8. Rust 中的物理计算

到目前为止，你所编写的所有程序都只存在于虚拟世界中。然而，我们生活的物理世界有很大一部分是由软件控制的。交通灯、自动驾驶汽车、飞机，甚至火箭和卫星都只是其中的几个例子。这类软件中的大部分必须在与通常桌面环境截然不同的环境中构建和执行。它通常必须在相对较弱、可用内存较少的 CPU 上运行。有时甚至需要在没有操作系统或运行于专用嵌入式操作系统的情况下运行。

传统上，为了获得最佳性能和对内存的底层控制，这些应用程序都是用 C 或 C++ 编写的。许多嵌入式平台的资源限制使得垃圾回收变得不可行。而这正是 Rust 的用武之地。Rust 能够像 C 或 C++ 一样提供高性能和底层控制，同时还能保证更高的安全性。Rust 程序可以编译运行于多种不同的中央处理器（CPU）架构上，例如 Intel、ARM、RISC-V 和 MIPS。它同样支持各种主流操作系统，甚至可以在没有操作系统的情况下运行。

## 8.1 你将构建什么？

在本章中，你将专注于在树莓派上使用 Rust。树莓派是一款体积只有信用卡大小、价格低廉的计算机，其目的是为了让计算机教育更易于普及。它具有一些关键特性，有助于我们演示本章的要点：

-   它拥有通用输入/输出（GPIO）引脚。你可以使用它来与 LED 灯和按钮等物理电路进行交互。

-   它的性能足以运行完整的基于 Debian 的操作系统（树莓派操作系统），因此你可以学习物理计算和交叉编译，而无需深入接触裸机编程。不过，如果你喜欢冒险，也可以尝试为其编写自己的微型 Rust 操作系统。

-   它配备了一个 ARM CPU。你可以演示如何为 ARM 平台编译和交叉编译代码。

首先，你将在树莓派上安装一个完整的操作系统。然后，在其上安装完整的 Rust 工具链。你将在面包板上搭建两个电路，一个用于输出，一个用于输入，并使用 Rust 按如下方式与它们交互：

-   **输出**：第一个电路将允许我们通过光向物理世界产生输出。你将创建一个连接到 GPIO 输出引脚的简单 LED 电路。你可以编写一个 Rust 程序来控制 LED 的开关，并以固定间隔闪烁。

-   **输入**：你也可以从物理世界接收输入。你将在电路中添加一个按钮。Rust 程序可以检测按钮点击，然后切换 LED 的开关状态。

这两个示例将帮助我们理解 Rust 代码如何与物理世界交互。然而，你是在树莓派本身上编译它们。在许多嵌入式应用中，目标平台（即树莓派或类似板卡）性能不够强大，无法编译代码。此时，你可以在另一台性能更强的计算机上进行编译，但该计算机的 CPU 架构和操作系统可能与目标平台不同。这种编译方法称为交叉编译。你将搭建一个交叉编译工具链，并使用它来交叉编译之前的示例。最后，为了让你初步了解 GPIO 引脚是如何工作的，你将使用更底层的 API 来控制它们。你将能够了解高级 GPIO 库的工作原理。

## 8.2 树莓派上的物理计算

对于习惯 Web 或桌面项目的人来说，物理计算可能是一个巨大的转变。需要投入更多精力来搭建测试环境和工具链，并确保之后不会因为不确定是代码还是硬件出了问题而把自己逼疯。在开始为树莓派编写代码之前，我们将花一些时间先设置好树莓派 4 的硬件和操作系统。现在多花一点功夫，日后就能避免很多麻烦。

### 认识你的树莓派

本章将使用树莓派 4 Model B 开发板。但树莓派 3 也同样适用。

树莓派板卡是一台微型计算机。它拥有任何其他计算机的所有必要组件：CPU、内存、Wi-Fi、蓝牙、HDMI 输出、USB 等。

树莓派 4 采用 ARM CPU，而大多数主流个人电脑（PC）则采用 Intel 或 AMD 的 x86 架构。¹⁶⁰ ARM CPU 因其功耗较低，在移动、嵌入式以及物联网（IoT）设备中更为常见。由于 Rust 是一种编译成机器码的语言，因此针对正确的 CPU 架构进行编译至关重要；否则，生成的二进制文件将无法运行。

树莓派拥有众多外围接口。它有一个 SD 卡读卡器，因此你可以将程序和操作系统加载到 SD 卡上。它有一个 USB-C 电源输入接口，可以通过手机充电器甚至便携式移动电源供电。对于视频输出，你可以使用其微型 HDMI 接口连接到 HDMI 显示器。要控制设备，可以使用 USB 鼠标和键盘。最后，你可以看到两排金属引脚（如图 8-1 左上边缘所示）。这些是 GPIO（通用输入/输出）引脚，你将使用它们与 LED 灯和按钮等外部电子元件进行交互。

一张树莓派电路板的照片，突出显示了 SD 卡插槽、电源输入接口、微型 HDMI 端口、输入/输出引脚等不同组件。

**图 8-1** 树莓派 4 Model B

### 使用树莓派镜像烧录器安装树莓派操作系统

在第一个示例中，你将学习如何通过操作系统直接在树莓派上编译和运行 Rust 程序。树莓派有许多可用的操作系统。你需要将操作系统镜像烧录到 SD 卡中，并让树莓派从该镜像启动。官方树莓派操作系统称为 **Raspberry Pi OS**。Raspberry Pi OS 是一个基于 Debian 的操作系统，拥有友好的桌面环境，并预装了许多有用的软件包，例如 Firefox 浏览器、文本编辑器、计算器以及编程环境。

安装 Raspberry Pi OS 最简单的方法是使用名为 **Raspberry Pi Imager** 的安装程序。它提供了一个分步向导来指导你完成安装过程。步骤如下：

![](img/484794_2_En_8_Fig3_HTML.jpg)

一张树莓派设置页面的截图，包含操作系统和存储字段的条目，以及一个带有文本“写入”的字段。设置图标位于右下角。

**图 8-3** 树莓派镜像烧录器安装过程

![](img/484794_2_En_8_Fig2_HTML.png)

一张树莓派操作系统首页的截图。

**图 8-2** 树莓派操作系统和树莓派镜像烧录器下载页面

*   访问树莓派镜像烧录器下载页面：[`https://www.raspberrypi.com/software/`](https://www.raspberrypi.com/software/)（图 8-2）并按照安装说明进行操作。例如，在 Ubuntu x86 PC 上，运行 `sudo apt install rpi-imager`。

*   将一张 SD 卡（至少 8 GB，格式化为 FAT 格式）插入你的 PC。

*   以 root 权限启动树莓派镜像烧录器，并按照屏幕上的说明将 Raspberry Pi OS 安装到 SD 卡上（图 8-3）。

*   将 SD 卡插入树莓派。

![](img/484794_2_En_8_Fig4_HTML.png)

一张树莓派桌面上显示海洋云朵照片的截图。

**图 8-4** 树莓派操作系统桌面环境

*   将键盘、鼠标和 HDMI 显示器连接到树莓派。

*   将树莓派连接到 5V/3A USB-C 电源（通常是手机充电器）。这将启动树莓派。

*   树莓派启动后，你应该会看到类似图 8-4 的桌面。

> **提示**

> 如果你不想自己安装操作系统，也可以从许多在线电子或教育商店购买预装了系统的 SD 卡。

### 安装 Rust 工具链

与在 Linux 桌面上操作一样，你可以使用 `rustup` 在 Raspberry Pi OS 上安装 Rust 编译器和 `cargo`。在树莓派操作系统中打开终端，并运行以下从 Rust 官方安装页面 [`https://www.rust-lang.org/tools/install`](https://www.rust-lang.org/tools/install) 复制的命令：

```
curl https://sh.rustup.rs -sSf | sh
```

这会将 Rust 工具链^(¹⁶¹)安装到树莓派上。你可能会注意到一个很大的不同点：`rustup` 会检测 ARM CPU 并建议一个不同的目标架构，`armv7-unknown-linux-gnueabihf`（图 8-5）。你需要 `rustc` 将 Rust 代码编译为 ARM 汇编，以便二进制文件能在树莓派上运行。因此，你应该接受 `rustup` 的建议，为 ARM 安装工具链。安装完成后，别忘了将 `cargo` 文件夹添加到 `PATH` 环境变量中，这样 `cargo` 命令才能正常工作。

![](img/484794_2_En_8_Fig5_HTML.jpg)

标题为“当前安装选项”的九行代码，用于在树莓派上安装 Rust 工具链。

**图 8-5** `rustup` 建议安装 ARM 目标

### 理解 GPIO 引脚

当你为树莓派做好准备工作后，将看到占据电路板一侧的两排金属引脚。这些引脚被称为 **GPIO**（通用输入/输出）引脚。这些 GPIO 引脚用于与外部世界通信。当一个引脚作为输出时，你可以通过软件控制它输出 3.3 伏（写作“3V3”）或 0 伏电压。当一个引脚作为输入时，它可以检测该引脚是处于高电压（3V3）还是低电压（0V）状态。

并非所有引脚都用作输入/输出引脚。有些引脚具有特殊用途，例如持续提供 5V 电源或用作接地（恒定 0V）。图 8-6 显示了引脚的布局。你还可以在 [`https://pinout.xyz/`](https://pinout.xyz/) 找到交互式引脚布局图。

![](img/484794_2_En_8_Fig6_HTML.jpg)

一张示意图展示了 GPIO 引脚的布局，这些引脚排列在树莓派板顶部的两排平行线上。

`图 8-6` 树莓派 3 B+ GPIO 布局（BCM 编号）

有几种不同类型的引脚：

*   **5V**：5V 电源

*   **3V3**：3.3V 电源

*   **GND**：接地

*   **数字**：对于 GPIO 引脚，数字是 Broadcom SOC 通道（BCM）编号。这是在示例代码中用于标识引脚的引脚编号。^(162)

某些引脚还可以配置为使用特定协议进行通信，例如脉冲宽度调制（PWM）、串行外设接口（SPI）、内部集成电路（I²C）或串行接口（UART），这些内容超出了本书的范围。

从非常高的层面来看，这些 GPIO 引脚由硬件寄存器控制。寄存器是芯片中类似于计算机内存的组件。你可以对它们进行位（bit）的读取或写入。要设置引脚的模式（输入、输出或特殊协议），你可以向某个寄存器写入特定的位模式。这些寄存器以内存地址（`/dev/gpiomem`）的形式暴露出来，因此你可以像写入特定内存位置一样更改它们的值。但在大多数使用场景中，直接操作内存过于底层，因此在其上存在一些抽象层。在 Raspberry Pi OS 中，这些寄存器以设备文件（`/sys/class/gpio/*`^(163)）的形式暴露出来。你可以读取这些虚拟文件来获取寄存器的值。如果你像操作普通文件一样写入这些文件，寄存器将相应地设置。

但是操作这些虚拟文件仍然非常繁琐。为了进一步隐藏复杂性，你可以使用 `rust_gpiozero` crate。这个 crate 的灵感来自 Python 的 `gpiozero` 库，后者公开了如 `LED` 或 `Button` 等易于使用的组件，让你能够轻松控制这些连接到 GPIO 的硬件组件。`rust_gpiozero` crate 构建在 `rppal`（树莓派外设访问库）crate 之上，后者允许对 GPIO 引脚等各种外设进行底层访问。

## 构建 LED 电路

首先，您将使用树莓派点亮一个发光二极管（LED）（图 8-7）。LED 是一种小型电子元件，当电流通过时会发出光。LED 中的“D”代表*二极管*，这意味着它只允许电流单向流动。LED 有两个金属引脚。正极引脚称为*阳极*，通常是两者中较长的一个。负极引脚称为*阴极*。您需要为阳极提供高电压，例如 3.3V，并将阴极接地。这会产生从阳极流向阴极的电流，从而使 LED 点亮。

尽管树莓派提供的电压或电流不高，但对于 LED 而言，电流可能仍然过高并导致其损坏。为了防止这种情况，您可以在电路中添加一个电阻（图 8-8）。电阻会对电流产生阻碍，从而有效限制通过 LED 的电流。

在不进行焊接的情况下，连接松散的 LED 和电阻相当困难。但焊接好的元件又难以拆解和重新排列。为了使电路实验更容易，您可以使用面包板（图 8-8）。面包板是一块带有微小孔洞的塑料板，LED、导线和其他电子部件可以插入其中。孔洞内部是一行行充当临时导线的金属片。面包板非常适合制作原型，因为您可以轻松插入电子部件并形成电路。如果出现错误，也可以轻松拔下它们。您使用杜邦线来连接电路。杜邦线是一种预先切割好的导线，两端带有坚硬的塑料和金属接头。这种接头使得导线易于插入面包板，并且比裸露的未保护导线更耐用。

![](img/484794_2_En_8_Fig7_HTML.png)

一张 LED 的照片，带有两个金属引脚，其中一个标为带负电荷的阴极，另一个标为带正电荷的阳极。

`图 8-7`

一个 LED

让我们按照图 8-9 来连接电路。该电路的照片如图 8-10 所示。在这个电路中，电流从 GPIO 引脚 2 到达 LED 的阳极引脚（通过面包板连接），然后从阴极引脚流出。接着，电流通过限流电阻流向地线排（面包板上标有蓝色“-”标志的那一列），最后到达接地 GPIO 引脚。您可以通过 Rust 将 GPIO 引脚 2 设置为高电平（3V3）或低电平（0V）来打开或关闭 LED。

![](img/484794_2_En_8_Fig8_HTML.png)

一张展示树莓派各种组件的照片，例如杜邦线、面包板、LED、电阻和按钮。

`图 8-8`

面包板和杜邦线

## 使用 Rust 控制 GPIO 输出

要开始使用`rust_gpiozero`，只需进入您的树莓派桌面，打开终端，并通过运行以下命令创建一个新项目：

```
$ cargo new physical-computing
```

然后通过输入`cd physical-computing`切换到项目目录，并添加`rust_gpiozero` crate：

```
$ cargo add rust_gpiozero
```

您的`Cargo.toml`文件应如下所示：

```
#### ...
[dependencies]
rust_gpiozero= "0.1"
```

现在您已经准备好了项目和依赖项，打开`src/main.rs`并编写以下代码：

```
// src/main.rs
use rust_gpiozero::*;
fn main() {
    let led = LED::new(2);
    led.on();
}
```

您可以在树莓派上通过运行`cargo run`来编译并运行这段代码。编译可能需要更长时间，因为树莓派的 ARM CPU 可能不如您 PC 的 CPU 强大。如果您的电路连接正确，您应该会看到 LED 亮起。

**提示**

如果您的 LED 没有亮起，请不要惊慌。尝试调换 LED 的方向，它很可能就会工作。

在上述代码示例中，您用引脚编号`2`初始化了一个`LED`结构体。该引脚编号指的是图 8-6 中的引脚 2，LED 电路即连接至此。在初始化期间，`rust_gpiozero`会自动将 GPIO 引脚设置为输出模式。然后，当您调用`led.on()`时，它会在寄存器中设置正确的位，使 GPIO 引脚变为高电平（3.3V），从而点亮 LED。您可能已经猜到，关闭这个 LED 的方法很简单，只需将代码改为`led.off()`并再次运行`cargo run`即可。

![](img/484794_2_En_8_Fig10_HTML.png)

一张树莓派电路板的照片，上面有 GPIO 引脚，杜邦线从这些引脚连接到面包板。一个 LED 安装在面包板上。

`图 8-10`

LED 电路

![](img/484794_2_En_8_Fig9_HTML.jpg)

一张树莓派电路板的示意图，上面有 GPIO 引脚，杜邦线从这些引脚连接到面包板。

`图 8-9`

LED 电路图（使用 Fritzing 创建）

如果您希望让 LED 闪烁，可以使用一个`loop`，并在`led.on()`和`led.off()`之间添加一秒钟的暂停。使用标准库提供的`sleep()`函数可以轻松实现暂停。

```
// src/main.rs
use rust_gpiozero::*;
use std::thread::sleep;
use std::time::Duration;

fn main() {
    let led = LED::new(2);
    loop {
        println!("on");
        led.on();
        sleep(Duration::from_secs(1));
        println!("off");
        led.off();
        sleep(Duration::from_secs(1));
    }
}
```

为了使事情更简单，`rust_gpiozero`已经实现了闪烁功能。您可以用`LED::blink()`函数替换循环：

```
// src/main.rs
use rust_gpiozero::*;

fn main() {
    let mut led = LED::new(2);
    led.blink(1.0, 1.0);
    led.wait(); // 防止程序退出
}
```

`LED::blink()`函数接受两个参数：`on_time`（亮灯时间）和`off_time`（灭灯时间）。`on_time`是 LED 应保持点亮状态的秒数；`off_time`是在 LED 再次亮起之前暂停的秒数。您还必须调用`LED::wait()`函数，以防止程序在`LED::blink()`调用后立即退出。

## 读取按钮点击

你已经学会了如何使用 Rust 控制光信号输出。现在，让我们看看如何接收物理输入。你可以将 `GPIO` 引脚配置为输入模式，以接收来自物理按钮的输入。

当 `GPIO` 输入引脚被配置为输入模式时，一旦电压达到预期电平，便会触发代码。然而，`GPIO` 输入引脚本身并不能确保电压稳定在 0V 或 3V3。它处于一种*浮动*状态，电压在 0V 和 3V3 之间波动，这容易导致误触发。为解决此问题，树莓派内置了可配置的内部电阻，用于将 `GPIO` 引脚保持在 0V 或 3V3。这些就是图 8-11 和图 8-12 中标有“下拉电阻”和“上拉电阻”的元件。请注意，`GPIO` 引脚电路的内部实际物理布局比这些图示更复杂。每个 `GPIO` 引脚实际上都同时存在这两种电阻，它们根据引脚在软件中的设置方式而被启用（连接）或禁用（断开）。提供的图示仅展示了启用其中一种电阻时 `GPIO` 引脚的设置。当你启用下拉电阻时，它会将引脚连接到地，从而将电压拉低至 0V。当你启用上拉电阻时，它会将引脚连接到内部 3V3 电压源，并将电压拉高至 3V3。

![带有内部上拉电阻的输入引脚](img/484794_2_En_8_Fig12_HTML.jpg)

两个电路图。3V3 电源线通过下拉电阻连接到 GPIO，分别对应 3V3 和 0 电压值，并分别连接到未按压按钮和已按压按钮位置，以及 GND。

图 8-12 带有内部上拉电阻的输入引脚

![带有内部下拉电阻的输入引脚](img/484794_2_En_8_Fig11_HTML.jpg)

两个电路图。3V3 电源线通过未按压按钮和已按压按钮位置连接到 GPIO，分别对应 0 和 3V3 电压值，并进一步连接到下拉电阻和 GND。

图 8-11 带有内部下拉电阻的输入引脚

你可以将按钮想象成两块在自然状态下分离的金属片，因此当按钮未被按下时没有电流流过。当你按下按钮时，两块金属片接触并形成短路，允许电流流过。由于 `GPIO` 输入引脚可以检测电压变化，你可以使用 `GPIO` 引脚通过以下两种不同的方式检测按钮按下：

1.  将 `GPIO` 引脚配置为使用内部下拉电阻，使其电压保持在 0V。将按钮的一端连接到 `GPIO` 输入引脚，另一端连接到 3V3 电压源。按下按钮时，`GPIO` 引脚与 3V3 电源短路，其电压被拉升至 3V3（图 8-11）。
2.  将 `GPIO` 引脚配置为使用内部上拉电阻，使其电压保持在 3V3。将按钮的一端连接到 `GPIO` 输入引脚，另一端连接到地。按下按钮时，`GPIO` 引脚与地短路，其电压被拉低至 0V（图 8-12）。

在这两种情况下，`GPIO` 引脚都会检测到电压变化并触发代码。在接下来的示例中，我们将使用上拉电阻配置（方案 2）。你可以在 LED 电路的基础上添加一些电路，如图 8-13 所示，实物照片如图 8-14 所示。将按钮的一端连接到 `GPIO` 引脚 4，该引脚配置了上拉电阻，使其保持 3V3。按钮的另一端通过一个限流电阻接地。当按钮被按下时，`GPIO` 引脚 4 与地短路，电压应降至 0V。

![按钮电路（实物照片）](img/484794_2_En_8_Fig14_HTML.png)

一张树莓派电路板的照片，带有 GPIO 引脚，跳线从这些引脚连接到面包板。面包板上连接了一个 LED 和一个按钮。

图 8-14 按钮电路

![按钮电路图（使用 Fritzing 创建）](img/484794_2_En_8_Fig13_HTML.jpg)

一张树莓派电路板的示意图，带有 GPIO 引脚，跳线从这些引脚连接到面包板。面包板上配备了一个 LED 和一个按钮。

图 8-13 按钮电路图（使用 Fritzing 创建）

然后，你可以重写 `src/main.rs` 来检测电压下降并切换 LED 状态，代码如下：

```
// src/main.rs
use rust_gpiozero::*;
fn main() {
let mut led = LED::new(2);
let mut button = Button::new(4);
loop{
println!("等待按钮");
button.wait_for_press(None);
// 让 LED 开启
println!("按钮已按下！");
led.toggle();
}
}
```

此代码初始化了一个 `LED` 结构体和一个 `Button` 结构体。`Button::new()` 函数将指定引脚配置为使用上拉电阻。如果你希望改为使用下拉电阻，请使用 `Button::new_with_pulldown()`。在循环中，`button.wait_for_press()` 会无限期地阻塞程序，直到按钮被按下。你可以通过将 `None` 参数替换为 `Some(f32)` 来设置超时时间，其中 `f32` 数值是以秒为单位的超时时间。当按钮被点击时，该函数将返回并继续执行下一行 `led.toggle()`，顾名思义，该行代码会切换 LED 的开关状态。

如前所述，按钮内部有两块金属片。理想情况下，当你按下按钮时，两块金属片会立即接触并保持接触状态，直到你松开。但现实中，金属片在接触后的瞬间可能会振动并相互弹开。因此，可能在极短的时间内，金属片会反复接触和弹开，直到最终稳定在接触位置。由于 `loop` 运行速度非常快，这种弹跳可能导致 `button.wait_for_press()` 函数被多次触发，从而使 LED 闪烁，可能无法达到你期望的最终状态。为了解决这个问题，你可以通过忽略第一次按下事件之后短时间内所有后续按钮按下事件来对电路进行*去抖*处理。实现方式如下：

```
// src/main.rs
use rust_gpiozero::*;
use std::time::{Duration, Instant};
fn main() {
let mut led = LED::new(2);
let mut button = Button::new(4);
let mut last_clicked = Instant::now();
loop{
button.wait_for_press(None);
if last_clicked.elapsed() < Duration::new(1, 0) {
continue
}
led.toggle();
last_clicked = Instant::now()
}
}
```

`last_clicked` 时间戳记录上次按钮被点击的时间。当 `button.wait_for_press()` 函数返回时，首先检查 `last_clicked.elapsed()`，即自上次按钮点击以来经过的时间。如果经过的时间小于一秒（`Duration::new(1, 0)`），则认为此次按下事件是弹跳并忽略它。如果已经过了一秒钟，则会切换 LED 状态并更新 `last_clicked` 时间戳。通过这种去抖设置，LED 不再闪烁。如果你觉得一秒太长，可以减少去抖时间，使按钮响应更灵敏。

## 8.3 交叉编译至树莓派

你可能已经注意到，Rust 程序在树莓派上编译相对较慢。这是因为树莓派的 CPU 性能不如大多数主流桌面 CPU。但在嵌入式领域，树莓派的 CPU 已经相当强大——许多常用芯片甚至无法运行完整的操作系统。对于某些应用，尤其是只需处理几个按钮、一个扬声器或简单显示屏上几个数字的大规模量产产品，你可能会使用性能更弱（但更节能）的 CPU 甚至微控制器。例如，咖啡机、闹钟，甚至能播放音乐的贺卡都不需要很强的计算能力，使用更弱的微芯片可以大幅降低成本。这些设备被设计为在非常有限的硬件资源上运行，并可能使用电池供电，因此不可能将所有源代码加载到设备上并在设备本身上进行编译。这时就需要使用**交叉编译**。交叉编译意味着你在运行应用程序的机器（目标机）之外的另一台机器（宿主机）上编译源代码。例如，你可以在基于 Intel x86 的 Linux 桌面机上编译代码，然后在配备 ARM CPU 的树莓派目标机上运行生成的可执行文件。在这种情况下，编译器本身运行在 x86 架构的 CPU 上，但生成的是供 ARM 架构 CPU 使用的机器码（二进制格式）。

要搭建交叉编译环境，你需要回到 Linux PC 上。你需要为树莓派 4B 型号（其本身运行在 ARM Cortex-A72 CPU 上）在 x86 Linux PC 上安装编译器工具链。你可以通过 `rustup` 添加一个编译目标：

```
rustup target add armv7-unknown-linux-gnueabihf
```

**注意**

你可能想知道，为什么 ARM Cortex-A72 CPU 号称是 ARMv8 架构，而我们却要安装 `armv7` 目标？这是因为 ARM Cortex-A72 CPU 同时支持 32 位模式和 64 位模式。默认情况下，树莓派操作系统是基于 32 位 Linux 构建的。因此，CPU 将运行在 32 位模式下，该模式仅支持 ARMv7 兼容的特性。如果你运行 `cat /proc/cpuinfo`，它也会报告自己是一颗 ARMv7 CPU。

树莓派操作系统也有 64 位版本，但为了向后兼容（因为你可能拥有更旧型号的树莓派），我们将继续使用 32 位版本。

你还需要一个链接器。如果你在 x86 的 Linux 系统上工作，你可能没有注意到链接器的存在。大多数情况下，当你安装其他程序时，链接器就已经随之安装了。通常，链接器会随 C 编译器一起打包，因此你可以轻松安装`gcc`（GNU 编译器套件）来获取 ARM 链接器，如下所示：

```
$ sudo apt-get install gcc-10-multilib-arm-linux-gnueabihf
```

在编译之前，你还需要让`cargo`知道在哪里寻找链接器。你可以打开配置文件`~/.cargo/config`（如果文件不存在则创建一个）并添加以下设置：

```
### ~/.cargo/config
[target.armv7-unknown-linux-gnueabihf]
linker = "arm-linux-gnueabihf-gcc-10"
```

这告诉编译器，在为`armv7-unknown-linux-gnueabihf`目标编译时，使用由`arm-linux-gnueabihf-gcc-10`提供的链接器。现在，让我们用`cargo new blink-cross-compile`创建一个新项目。你可以打开`src/main.rs`文件，并将控制 LED 闪烁的代码复制进去。另外，别忘了将`rust_gpiozero`依赖项添加到`Cargo.toml`文件中。

要将 Rust 项目编译到特定目标，请使用`--target`参数，如下所示：

```
cargo build --target=armv7-unknown-linux-gnueabihf
```

这将在`target/armv7-unknown-linux-gnueabihf/debug/`目录下生成一个名为`blink-cross-compile`的可执行文件。请注意，该可执行文件被放置在`target/armv7-unknown-linux-gnueabihf/debug/`文件夹中，而不是默认的`target/debug`文件夹。如果你尝试在 x86 Linux 系统上执行这个可执行文件，将会看到以下错误信息：

```
$ ./blink-cross-compile
bash: ./blink-cross-compile: cannot execute binary file: Exec format error
```

这是因为这个可执行文件是为 ARM CPU 交叉编译的。你可以通过 Unix 的`file`命令来验证：

```
$ file ./blink-cross-compile
./blink-cross-compile: ELF 32-bit LSB shared object, ARM, EABI5 version 1 (SYSV),
dynamically linked, interpreter /lib/ld-, for GNU/Linux 3.2.0,
BuildID[sha1]=43d4fc4e17539883185e15c3d442986f2fb2f03d, not stripped
```

将此可执行文件复制到树莓派的 SD 卡上（例如主目录下），然后启动树莓派操作系统。树莓派启动后，打开终端，`cd`到该可执行文件所在位置并执行它。你应该会看到 LED 像之前一样闪烁。

## 8.4 GPIO 代码是如何工作的？

`rust_gpiozero` crate 抽象了设置 GPIO 引脚的大部分复杂性。但你可能想知道它在更低层级上是如何工作的。

正如在第 8.2 节中提到的，GPIO 寄存器通过两个不同的接口暴露出来：`/dev/gpiomem`和`Sysfs`。让我们先看看 Sysfs 是如何工作的。

### Sysfs 接口

Sysfs 将 GPIO 寄存器暴露为虚拟文件。要打开 LED，你可以使用 Sysfs 虚拟文件编写一个简单的 shell 脚本：

```
### led-on.sh
echo "2" > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio2/direction
echo "1" > /sys/class/gpio/gpio2/value
```

首先，你需要将引脚编号写入`/sys/class/gpio/export`文件。这告诉 Sysfs 你想要操作指定的引脚：

```
echo "2" > /sys/class/gpio/export
```

一个新的文件`/sys/class/gpio/gpio2`将会出现。然后你可以通过向`/sys/class/gpio/gpio2/direction`文件写入`in`或`out`来将引脚的方向设置为输入或输出。在示例中，我们将其设置为输出模式：

```
echo "out" > /sys/class/gpio/gpio2/direction
```

这有效地设置了控制 GPIO 2 模式的寄存器。将引脚设置为高电平或低电平只需向`/sys/class/gpio/gpio2/value`文件写入`1`或`0`即可。

这些 Sysfs 文件是对控制 GPIO 引脚的寄存器的抽象。但`rust_gpiozero` crate 使用了一个更底层的 crate —— `rppal` —— 来与 GPIO 引脚交互。出于性能考虑，`rppal` crate 不使用 Sysfs 接口。相反，它直接与`/dev/gpiomem`交互。`/dev/gpiomem`是一个虚拟设备，代表了内存映射的 GPIO 寄存器。如果你在`/dev/gpiomem`上调用`mmap()`系统调用，GPIO 寄存器将被映射到指定的虚拟内存地址。然后，你可以通过读取或写入内存中的位来直接控制寄存器。

### `/dev/gpiomem` 设备

**提示**

创建`/dev/gpiomem`虚拟设备是为了解决权限问题。在`/dev/gpiomem`可用之前，你只能通过`/dev/mem`访问 GPIO 相关的内存地址。然而，`/dev/mem`暴露了整个系统内存，需要 root 权限才能访问。但由于在树莓派上 GPIO 访问非常普遍，每个与 GPIO 交互的程序都需要使用 root 权限，这造成了安全风险。因此，创建了`/dev/gpiomem`，它只暴露与 GPIO 相关的内存部分，并且无需特殊权限即可访问。在`rppal`的源代码中，你可以看到它会首先尝试`/dev/gpiomem`。如果发生任何错误，它会回退到`/dev/mem`，但此时需要 root 访问权限。

如果你查看`rppal`的源代码，你会发现它使用了一个`unsafe`代码块来对`/dev/gpiomem`设备执行`mmap()`操作。一旦它被映射到虚拟内存中，你就可以通过底层的内存操作来写入位，以设置引脚的方向和值。你可以在`rppal`的`src/gpio/mem.rs`文件中看到相关代码，如清单 8-1 所示。

```rust
const `PATH_DEV_GPIOMEM`: &str = "/dev/gpiomem";
const `GPFSEL0`: usize = 0x00;
const `GPSET0`: usize = 0x1c / `std::mem::size_of::<u32>()`;
const `GPCLR0`: usize = 0x28 / `std::mem::size_of::<u32>()`;
const `GPLEV0`: usize = 0x34 / `std::mem::size_of::<u32>()`;

pub struct `GpioMem` {}

impl `GpioMem` {
    // ...
    fn `map_devgpiomem`() -> Result<*mut u32, `std::io::Error`> {
        // ...
        // 内存映射 `/dev/gpiomem`，偏移量为 0
        let `gpiomem_ptr` = unsafe {
            `libc::mmap`(
                `ptr::null_mut`(),
                `GPIO_MEM_SIZE`,
                `PROT_READ` | `PROT_WRITE`,
                `MAP_SHARED`,
                `gpiomem_file.as_raw_fd`(),
                0,
            )
        };
        Ok(`gpiomem_ptr` as *mut u32)
    }

    #[inline(always)]
    fn `write`(&self, offset: usize, value: u32) {
        unsafe {
            `ptr::write_volatile`(
                self.`mem_ptr.add`(offset),
                value
            );
        }
    }

    #[inline(always)]
    pub(crate) fn `set_high`(&self, pin: u8) {
        let offset = `GPSET0` + pin as usize / 32;
        let shift = pin % 32;
        self.`write`(offset, 1 << shift);
    }

    #[inline(always)]
    pub(crate) fn `set_low`(&self, pin: u8) {
        let offset = `GPCLR0` + pin as usize / 32;
        let shift = pin % 32;
        self.`write`(offset, 1 << shift);
    }

    pub(crate) fn `set_mode`(&self, pin: u8, mode: `Mode`) {
        let offset = `GPFSEL0` + pin as usize / 10;
        let shift = (pin % 10) * 3;
        // ...
        let `reg_value` = self.`read`(offset);
        self.`write`(
            offset,
            (
                `reg_value` & !(0b111 << shift)
            ) |
            ((mode as u32) << shift),
        );
    }
}
```

清单 8-1：Rppal 的`src/gpio/mem.rs`

此处我们不做细节展开，但你可以看到`map_devgpiomem()`函数内部的`libc::mmap()`调用。还可以看到，你之前执行的所有操作都有对应的函数：

- 设置方向：`set_mode()`
- 设置引脚为高电平：`set_high()`
- 设置引脚为低电平：`set_low()`

这些函数通过`unsafe`块内的`std::mem::transmute()`直接写入内存。你可能会好奇，它们是如何知道哪个内存地址对应哪种功能的。这些都在 Broadcom BCM2711 芯片的手册中明确定义了。^((165))

## 8.5 接下来该往哪里走？

本章仅仅触及了 Rust 物理计算的皮毛。还有许多方向等待你进一步探索。

在 Rust 核心团队中，有一些特定领域的工作组。*嵌入式设备工作组*负责监督 Rust 嵌入式生态系统。他们还在 *Awesome Embedded Rust* 仓库^((166))中维护着一个精选的项目和资源列表。同时，他们也透明地公开了哪些功能尚不完善，这部分内容收录在 *Not Yet Awesome Embedded Rust* 仓库^((167))中。如果你想了解最新进展和工作组的未来方向，可以关注他们的协调仓库`rust-embedded/wg`^((168))中的议题。

你可以尝试的第一件事就是在树莓派的基础上进行构建。你已经学会了如何控制 LED 和按钮，但还有更多类型的硬件可以供你探索，例如：

- 蜂鸣器
- 光传感器
- 声音传感器
- 方向传感器
- 摄像头
- 温湿度传感器
- 红外传感器
- 超声波传感器
- 触摸屏
- 舵机

还有一些称为“HAT”（顶部附加硬件）的扩展板。这些板卡将大量硬件组件集成到一个小巧的外形中。它们的设计使其可以直接安装在树莓派板卡顶部，并通过其 GPIO 引脚连接。该板卡还会与树莓派板卡通信，并为你配置 GPIO 引脚。这为你提供了一种简便的方法来试用多种不同的硬件，而无需担心面包板上的接线问题。你可以找到像`sensehat`这样的 crate，它为名为 *Sense HAT* 的特定 HAT 提供了抽象层。该 crate 还附带了教程：[`https://github.com/thejpster/pi-workshop-rs/`](https://github.com/thejpster/pi-workshop-rs/)。

你也可以探索其他板卡和平台。Rust 支持许多不同的计算机架构，因此有很多板卡可供选择。例如，嵌入式工作组发布了 *The Embedded Rust Book*^((169))。在这本书中，他们教授如何为 STM32F3DISCOVERY 开发板（运行 STM32F303VCT6 微控制器）编写程序。许多教程都使用 QEMU 模拟器，因此你无需实际硬件即可入门。你可以编译代码并在硬件模拟器上运行。

你还可以进一步深入。有一件事我们尚未提及：如何在裸机平台上运行 Rust。“裸机”意味着 Rust 程序直接在硬件上运行，没有操作系统。在这种情况下，你无法使用标准库，因为许多标准库函数依赖于平台。相反，你需要在 crate 上设置`#![no_std]`属性，让 Rust 编译器知道你无法使用`libstd`。随后编译器将使用`libcore`，这是`libstd`的一个与平台无关的子集。这也会排除许多在嵌入式环境中你可能不需要的特性，例如动态内存分配和运行时。*The Embedded Rust Book* 将带你入门裸机编程。如果你想深入钻研，可以阅读进阶书籍 *The Embedonomicon*^((170))。你甚至可能想更进一步，构建自己的操作系统，不过你将在第 10 章触及这个主题。最后，WebAssembly（WASM）可以作为嵌入式设备的抽象层。你可以运行一个 WASM 运行时，并为嵌入式硬件开发 WASM 代码。例如，Wasmer^((171))是一个基于 Rust 的 WASM 运行时，它承诺让你“在任何客户端上运行任何代码”，包括嵌入式设备。

脚注：1 2 3 4 5 6 7 8 9 10 11 12