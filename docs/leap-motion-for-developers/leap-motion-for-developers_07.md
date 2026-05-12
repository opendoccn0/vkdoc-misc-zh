# 2. 设置 Leap Motion

在上一章中，我们向您介绍了 Leap Motion 传感器的一些基础知识及其不同的硬件更新。在本章中，我们将详细介绍如何为 Windows SDK 设置 Leap Motion，首先从获取 SDK 的位置开始。

本章将从 Leap Motion 网站（`https://www.leapmotion.com/`）开始，您可以在该网站找到开始使用的所有详细信息。通过该链接，我们将安装 Leap Motion 和 Orion SDK。安装完成后，我们将检查 Leap Motion SDK 控制面板上的工具。然后，我们将简要了解在哪里可以找到适用于 SDK 的其他软件，以扩展 Leap Motion 的功能。

## 下载 Leap Motion SDK

我们将首先了解 Leap Motion 网站的外观，然后探讨网站中的重要信息。让我们看一下着陆页（图 2-1）。

![A434794_1_En_2_Fig1_HTML.jpg](img/A434794_1_En_2_Fig1_HTML.jpg)

图 2-1. Leap Motion 网站

在 Leap Motion 的主页上，您可以看到两个开始的链接：一个是“观看视频”，另一个是“立即购买”（图 2-2）。“观看视频”链接将演示 Leap Motion Orion 的工作原理；“立即购买”链接将带我们进入一个页面，我们可以在该页面购买 Leap Motion 传感器。

![A434794_1_En_2_Fig2_HTML.jpg](img/A434794_1_En_2_Fig2_HTML.jpg)

图 2-2. 网站中引入 Orion 选项

网站的下一部分提供了有关 Leap Motion Orion 的详细信息。

单击“Introducing Orion-The Future Of VR”将带您进入一个包含 Orion 信息的页面（`https://developer.leapmotion.com/orion`）。在此处，您可以单击“下载 Beta 版”（图 2-3）。

![A434794_1_En_2_Fig3_HTML.jpg](img/A434794_1_En_2_Fig3_HTML.jpg)

图 2-3. 关于 Orion Beta 版的信息

Orion Beta 页面提供了大量关于使用 Beta SDK 的信息。当您选择“下载 Beta 版”时，它将带您进入可以下载 Orion Beta SDK 的页面（图 2-4）。

![A434794_1_En_2_Fig4_HTML.jpg](img/A434794_1_En_2_Fig4_HTML.jpg)

图 2-4. Orion Beta 下载链接

正如您在网站上所见，Leap Motion 传感器的重点正通过其最新发布的 Orion SDK 更多地转向 VR。在下一节中，您将看到如何为 Leap Motion 安装 SDK。

## 安装 Leap Motion SDK

打开 Leap Motion 传感器包装，并通过 USB 线将其连接到您的 PC 或笔记本电脑，如图 2-5 所示。

![A434794_1_En_2_Fig5_HTML.jpg](img/A434794_1_En_2_Fig5_HTML.jpg)

图 2-5. 已连接的 Leap Motion 控制器

您将看到一个信息屏幕，其中会引导您到一个链接（`https://www.leapmotion.com/setup`，如图 2-6 所示）。

![A434794_1_En_2_Fig6_HTML.jpg](img/A434794_1_En_2_Fig6_HTML.jpg)

图 2-6. 下载 SDK 的链接

在此处，下载安装程序，然后运行 exe 文件（图 2-7）。

![A434794_1_En_2_Fig7_HTML.jpg](img/A434794_1_En_2_Fig7_HTML.jpg)

图 2-7. 运行安装文件

安装将启动。您需要单击“下一步”，如图 2-8 所示。

![A434794_1_En_2_Fig8_HTML.jpg](img/A434794_1_En_2_Fig8_HTML.jpg)

图 2-8. Leap Motion 控制器安装程序启动画面

接受许可协议，然后单击“我同意”（图 2-9）。

![A434794_1_En_2_Fig9_HTML.jpg](img/A434794_1_En_2_Fig9_HTML.jpg)

图 2-9. 接受许可协议

上一步之后，安装开始；它将自动继续安装重要文件（图 2-10）。

![A434794_1_En_2_Fig10_HTML.jpg](img/A434794_1_En_2_Fig10_HTML.jpg)

图 2-10. 安装开始

安装程序会告知您在安装过程中需要遵循的更多步骤（图 2-11）。

![A434794_1_En_2_Fig11_HTML.jpg](img/A434794_1_En_2_Fig11_HTML.jpg)

图 2-11. 重要安装继续

在下一步中，您可以看到安装即将完成，接下来它将尝试安装 Leap Motion SDK 的硬件驱动程序（图 2-12）。您需要单击“安装”，以便 Leap Motion SDK 和传感器同步并准备好使用。

![A434794_1_En_2_Fig12_HTML.jpg](img/A434794_1_En_2_Fig12_HTML.jpg)

图 2-12. 使 Leap Motion 设备被识别

在最后一步中，您可以看到 Leap Motion SDK 已安装，您已准备好与 Leap Motion 传感器和编程接口一起工作（图 2-13）。

![A434794_1_En_2_Fig13_HTML.jpg](img/A434794_1_En_2_Fig13_HTML.jpg)

图 2-13. SDK 安装完成

## Leap Motion 控制面板

我们现在将查看 Leap Motion 控制面板。在您为 Orion 安装 SDK 后，更新后的 Leap Motion 控制面板即可使用。在系统托盘中，右键单击 Leap Motion 图标，然后选择“设置”，如图 2-14 所示。

![A434794_1_En_2_Fig14_HTML.jpg](img/A434794_1_En_2_Fig14_HTML.jpg)

图 2-14. 右键单击 Leap Motion 图标以访问 Leap Motion 的设置

在控制面板中，您可以看到对校准和 Leap Motion 其他重要功能以及验证 Leap Motion 设备是否正常工作有用的选项卡。

“常规”选项卡提供了有关使用 Leap Motion 传感器 SDK 的重要介绍性信息。在设置 Leap Motion SDK 和 Leap Motion 时，您可以在“故障排除”选项卡上重新校准设备来检查进度详细信息，如图 2-15 所示。要重复该过程，请再次单击“重新校准设备”。

![A434794_1_En_2_Fig15_HTML.jpg](img/A434794_1_En_2_Fig15_HTML.jpg)

图 2-15. 我们可以重新校准设备

当您首次设置 Leap Motion 设备时，校准状态即告完成（图 2-16）。

![A434794_1_En_2_Fig16_HTML.jpg](img/A434794_1_En_2_Fig16_HTML.jpg)

图 2-16. 设备状态完美

### 软件日志

在这里，您可以找到有关 Leap Motion 设备在您计算机上工作方式的所有信息。软件日志显示所有跟踪、软件更新、固件更新（根据需要）以及设备诊断信息。

要显示软件日志，请单击“显示软件日志”按钮，如图 2-17 所示。然后您将看到有关设备的有价值信息。

![A434794_1_En_2_Fig17_HTML.jpg](img/A434794_1_En_2_Fig17_HTML.jpg)

图 2-17. Leap Motion 软件日志

### 诊断可视化工具

诊断可视化工具显示 Leap Motion 的状态及其跟踪能力。要使用它，请在 Leap Motion 传感器前挥动您的手，以检查传感器是否工作（图 2-18）。

![A434794_1_En_2_Fig18_HTML.jpg](img/A434794_1_En_2_Fig18_HTML.jpg)

图 2-18. 诊断可视化工具

### 校准工具

我们要检查的下一个工具是 Leap Motion 校准工具（图 2-19）。在此工具中，您将被指示将 Leap Motion 对准一个平坦的反射面，以便您可以使用校准工具查看 Leap Motion 传感器的工作情况。如果通过分数为 80，则表明 Leap Motion 工作正常。要从 Leap 控制面板访问该工具，请单击“故障排除”，然后单击“重新校准设备”以启动校准工具。

![A434794_1_En_2_Fig19_HTML.jpg](img/A434794_1_En_2_Fig19_HTML.jpg)

图 2-19. Leap Motion 校准工具



