# 3. 为 `Python` 设置 Leap Motion

在上一章中，你了解了如何在 Windows 计算机上安装 Leap Motion SDK；现在，我们将着手为 `Python` 设置 Leap Motion SDK。首先，我们需要安装一些重要的 `Python` 更新，这些更新是让你的 Leap Motion 被识别并与之交互所必需的。需要注意的是，与 Leap Motion v1 版本兼容的 `Python` 安装版本是 `Python 2.7`。在本章中，我们将首先向你展示如何为 `Python` 设置 Leap Motion，然后介绍一些简单的程序，用以演示 `Python` 语言如何与 Leap Motion 传感器协同工作。

## Leap Motion 与 `Python`

本书的 Leap Motion 开发之旅从 `Python` 语言开始。我们想展示 Leap Motion 如何与不同的编程语言协同工作，以及将 Leap Motion 与不同语言集成是多么容易。因此，我们选择从 `Python` 开始，因为它既简单，当然也非常强大。

`Python` 是一种强大的动态编程语言，在构建应用程序逻辑时，能够将面向对象的流程融入编程结构中。`Python` 最重要的是，我们可以用很少的代码行，非常简单地编写和表达我们的编码逻辑。`Python` 在不同操作系统中使用起来非常方便。`Python` 的另一个重要特点是它是一种开源语言。图 3-1 展示了我们如何将 Leap Motion SDK 与 `Python` 集成。

![A434794_1_En_3_Fig1_HTML.jpg](img/A434794_1_En_3_Fig1_HTML.jpg)

图 3-1. Leap Motion `Python` 应用程序

要开始学习，我们先来看看 Leap Motion `Python` 应用程序的工作流程。

1.  首先，我们需要确保 Leap Motion 传感器已连接到计算机，并且已安装 Leap Motion SDK。
2.  由于我们使用的是早期版本的 Leap Motion，因此需要指定 `Python` 的安装版本。这个早期 Leap Motion 所需的 `Python` 版本是 `Python 2.7`。你需要确保计算机中已安装 `Python 2.7` 版本。
3.  下一步是创建一个文件夹，用于存放使用 `Python` 编写的 Leap Motion SDK 程序。
4.  接着，你必须将 `Python` 添加到计算机的环境变量路径中。完成后，将必要的 DLL 文件复制到你创建的文件夹中。
5.  使用文本编辑器，你可以开始用 `Python` 编写程序。由于 Leap Motion SDK 已将所有 DLL 文件就位，你可以使用命令提示符运行该程序并查看其输出。

这就是使用 Leap Motion SDK 的 `Python` 应用程序的完整流程。在接下来的几节中，我们将更详细地介绍每一步。

## 安装 `Python 2.7`

在本节中，我们将安装并配置 `Python 2.7`，以便它可以用于 Leap Motion SDK。我们首先访问网页链接下载 `Python 2.7`（[https://www.Python.org/downloads/release/Python-2710/](https://www.python.org/downloads/release/python%2D2710/)）。

**注意**：你也可以在谷歌上搜索 `Python 2.7`。

现在，我们下载 `Python 2.7` 的安装程序（见图 3-2）。

![A434794_1_En_3_Fig2_HTML.jpg](img/A434794_1_En_3_Fig2_HTML.jpg)

图 3-2. 下载 `Python 2.7` 安装程序

接下来，点击“Install”开始安装 `Python` MSI 包（图 3-3）。

![A434794_1_En_3_Fig3_HTML.jpg](img/A434794_1_En_3_Fig3_HTML.jpg)

图 3-3. 安装 `Python 2.7` 的 MSI

在下一步中，安装开始，你可以选择“Install for All Users”（为所有用户安装）或“Install Just for Me”（仅为当前用户安装），然后点击“Next”（图 3-4）。

![A434794_1_En_3_Fig4_HTML.jpg](img/A434794_1_En_3_Fig4_HTML.jpg)

图 3-4. 安装 `Python 2.7`

在接下来的步骤中，选择安装的目标目录，然后点击“Next”（图 3-5）。

![A434794_1_En_3_Fig5_HTML.jpg](img/A434794_1_En_3_Fig5_HTML.jpg)

图 3-5. 选择目标目录

在下一步中，你可以自定义安装。自定义完成后，点击“Next”继续（图 3-6）。

![A434794_1_En_3_Fig6_HTML.jpg](img/A434794_1_En_3_Fig6_HTML.jpg)

图 3-6. 自定义 `Python` 安装

在下一步中，`Python 2.7` 会配置必要的工具（图 3-7）。

![A434794_1_En_3_Fig7_HTML.jpg](img/A434794_1_En_3_Fig7_HTML.jpg)

图 3-7. 配置 `Python` 工具

在最后一步，你将看到安装完成；点击“Finish”（图 3-8）。

![A434794_1_En_3_Fig8_HTML.jpg](img/A434794_1_En_3_Fig8_HTML.jpg)

图 3-8. 安装完成

### `Python` 未找到的问题

安装完 `Python 2.7` 后，第一步是检查安装和版本是否正常工作。因此，打开命令提示符并输入：

```
Python --version
```

如果你收到如下错误信息：

```
'Python' is not recognized as an internal or external command, operable program or batch file.
```

问题在于需要添加操作系统的 `Python` 环境变量。

你需要复制计算机上 `Python` 的安装位置，并将其添加到 `path` 变量中。路径的复制方法如图 3-9 所示。

![A434794_1_En_3_Fig9_HTML.jpg](img/A434794_1_En_3_Fig9_HTML.jpg)

图 3-9. 复制 `Python` 的位置

现在，进入计算机的环境变量选项添加路径。右键点击“此电脑”，然后依次进入“属性” → “高级系统设置” → “环境变量”（见图 3-10）。

![A434794_1_En_3_Fig10_HTML.jpg](img/A434794_1_En_3_Fig10_HTML.jpg)

图 3-10. 进入环境变量选项

现在，将复制的 `Python` 位置添加到 `PATH` 变量中，然后点击“确定”，如图 3-11 所示。

![A434794_1_En_3_Fig11_HTML.jpg](img/A434794_1_En_3_Fig11_HTML.jpg)

图 3-11. 编辑路径变量

重新启动命令提示符，你就可以开始使用 `Python 2.7` 了。