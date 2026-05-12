# 虚幻引擎 4 中的 Leap Motion

在上一章中，您学习了如何将 Leap Motion 与 Processing 语言 IDE 集成；本章我们将从游戏开发平台虚幻引擎 4.13 开始讲解。首先介绍如何下载最新版虚幻引擎 4 并快速上手，接着探索如何集成 Leap Motion 控制器，最后通过一些项目示例来实践 Leap Motion 与虚幻引擎 4 的集成。

## 虚幻引擎 4.13

本节我们先获取虚幻引擎 4，并展示安装步骤。要下载虚幻引擎 4，请访问 [`https://www.unrealengine.com/what-is-unreal-engine-4`](https://www.unrealengine.com/what-is-unreal-engine-4) 并点击“获取 Unreal”（图 7-1）。

![A434794_1_En_7_Fig1_HTML.jpg](img/A434794_1_En_7_Fig1_HTML.jpg)

图 7-1. 虚幻引擎 4 的下载链接

我们将使用最新版的虚幻引擎 4（目前为 v.4.13）来开始使用 Leap Motion 和虚幻引擎 4。

您需要提供凭据才能下载虚幻引擎 4。如果您没有 Epic Games 帐户，则需要创建一个。输入凭据后，点击“登录”（图 7-2）。

![A434794_1_En_7_Fig2_HTML.jpg](img/A434794_1_En_7_Fig2_HTML.jpg)

图 7-2. 登录以开始下载

接受协议以继续（图 7-3）。

![A434794_1_En_7_Fig3_HTML.jpg](img/A434794_1_En_7_Fig3_HTML.jpg)

图 7-3. 接受最终用户许可协议

下一步，接受最终用户许可协议后，系统会提示您继续进行安装。点击“下载”（图 7-4）。

![A434794_1_En_7_Fig4_HTML.jpg](img/A434794_1_En_7_Fig4_HTML.jpg)

图 7-4. 下载开始

在下一步中，您将看到启动器已开始安装，并会要求指定安装位置。点击“确定”继续（图 7-5）。

![A434794_1_En_7_Fig5_HTML.jpg](img/A434794_1_En_7_Fig5_HTML.jpg)

图 7-5. 下载开始

在下一个屏幕上，确认目标位置，然后点击“安装”按钮（图 7-6）。

![A434794_1_En_7_Fig6_HTML.jpg](img/A434794_1_En_7_Fig6_HTML.jpg)

图 7-6. 确认目标位置正确后，点击“安装”

安装程序会显示其进度（图 7-7）。

![A434794_1_En_7_Fig7_HTML.jpg](img/A434794_1_En_7_Fig7_HTML.jpg)

图 7-7. Epic Games 启动器正在安装

下一步，安装必备组件（图 7-8）。

![A434794_1_En_7_Fig8_HTML.jpg](img/A434794_1_En_7_Fig8_HTML.jpg)

图 7-8. 正在安装必备组件

Epic Games 启动器将打开（图 7-9）。

![A434794_1_En_7_Fig9_HTML.jpg](img/A434794_1_En_7_Fig9_HTML.jpg)

图 7-9. Epic Games 启动器

下一步，您可以选择安装虚幻引擎 4 游戏引擎的版本（图 7-10）。我安装了当前最新发布的版本 4.13。

![A434794_1_En_7_Fig10_HTML.jpg](img/A434794_1_En_7_Fig10_HTML.jpg)

图 7-10. 虚幻引擎 4 的安装选项

最后一步，我们可以根据需要进行安装配置（图 7-11）。

![A434794_1_En_7_Fig11_HTML.jpg](img/A434794_1_En_7_Fig11_HTML.jpg)

图 7-11. 虚幻引擎 4.13 正在初始化

## 创建项目

初始化完成后，您就可以开始创建新项目了。按照以下步骤将 Leap Motion 与虚幻引擎 4 集成：

1. 创建一个新项目。
2. 打开该项目。
3. 启用 Leap Motion 插件。
4. 添加蓝图类。
5. 然后添加游戏模式。
6. 最后，添加 Leap Motion 选项。

以一个示例为例，步骤工作流程如图 7-12 所示。

![A434794_1_En_7_Fig12_HTML.jpg](img/A434794_1_En_7_Fig12_HTML.jpg)

图 7-12. 虚幻引擎项目工作流程

让我们来看一个示例。

首先，创建一个包含空白内容和蓝图选项的新项目（图 7-13）。

![A434794_1_En_7_Fig13_HTML.jpg](img/A434794_1_En_7_Fig13_HTML.jpg)

图 7-13. 创建一个新项目

您将看到项目按指定方式启动（图 7-14）。

![A434794_1_En_7_Fig14_HTML.jpg](img/A434794_1_En_7_Fig14_HTML.jpg)

图 7-14. 新项目启动

现在我们来实践一些示例。



