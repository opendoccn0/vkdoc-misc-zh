# 5. 开始使用 Unity 与 Leap Motion

前一章介绍了 Java 对 Leap Motion 的支持。本章我们将展示如何将 Leap Motion 与 Unity 游戏引擎集成。我们将首先了解 Unity 的基本功能，然后开始使用 Leap Motion 和 Google Cardboard。

## Unity 游戏引擎

Unity 是当今业界用途最广泛的游戏引擎之一。它支持 21 个平台（`https://unity3d.com/`）。

Unity 与一些常见平台的控制流程如图 5-1 所示。

![A434794_1_En_5_Fig1_HTML.jpg](img/A434794_1_En_5_Fig1_HTML.jpg)
*图 5-1. Unity 的控制流程*

如您所见，Unity 对基于 Windows 的应用程序使用 `Direct3D`，对 Linux 使用 `OpenGL`，对 Android 使用 `OpenGL ES`。

Unity 功能丰富；其中一些最重要的功能如下：

- 逼真的动画
- 使用 `C#`、`JavaScript` 或 `Boo` 编写脚本
- 无与伦比的导入管线
- 完全可扩展的编辑器
- 状态机
- 混合树
- 反向运动学
- 基于物理的着色
- 基于 `Shuriken` 的粒子系统
- 2D 物理
- 精灵打包器
- 自动精灵动画
- 多线程模拟
- 高级车辆物理

## 下载 Unity

你可以从其官网下载 Unity。下载页面如图 5-2 所示。

![A434794_1_En_5_Fig2_HTML.jpg](img/A434794_1_En_5_Fig2_HTML.jpg)
*图 5-2. 下载 Unity*

确保 Unity 已安装并设置完毕。下一步，你需要下载 Leap Motion Orion 的核心 Unity 资源（`https://developer.leapmotion.com/unity`），如图 5-3 所示。

![A434794_1_En_5_Fig3_HTML.jpg](img/A434794_1_En_5_Fig3_HTML.jpg)
*图 5-3. 下载 Unity Leap Motion 核心资源*

## 开始使用 Unity

让我们从创建一个 Unity 项目开始。首先打开 Unity，为新项目命名，并保持开启 `3D` 切换选项。将项目命名为 `LeapProject4`（图 5-4）。

![A434794_1_En_5_Fig4_HTML.jpg](img/A434794_1_En_5_Fig4_HTML.jpg)
*图 5-4. 创建新项目*

下一步，你会看到项目窗口打开；此时窗口内容为空白（图 5-5）。

![A434794_1_En_5_Fig5_HTML.jpg](img/A434794_1_En_5_Fig5_HTML.jpg)
*图 5-5. 项目窗口已打开*

首先，你需要将下载的 Orion Unity 包作为自定义包导入（图 5-6）。

![A434794_1_En_5_Fig6_HTML.jpg](img/A434794_1_En_5_Fig6_HTML.jpg)
*图 5-6. 选择导入包选项*

确保你复制了用于安装的正确包（图 5-7）。

![A434794_1_En_5_Fig7_HTML.jpg](img/A434794_1_En_5_Fig7_HTML.jpg)
*图 5-7. Leap Motion Orion 包*

现在，将包中的所有文件导入到项目中，并仔细检查所有内容都已复制（图 5-8）。

![A434794_1_En_5_Fig8_HTML.jpg](img/A434794_1_En_5_Fig8_HTML.jpg)
*图 5-8. 导入整个包*

复制文件后，你会看到已创建了一个完整的文件结构（图 5-9）。这些文件将用于我们的项目。`Scenes` 文件夹是最重要的一个。

![A434794_1_En_5_Fig9_HTML.jpg](img/A434794_1_En_5_Fig9_HTML.jpg)
*图 5-9. 文件结构*

现在，你可以探索可用于 Leap Motion Unity 集成的不同场景（图 5-10）。首先确保 Leap Motion 控制器已连接。在最后一节演示 Google VR 平台之前，我们将先完成 Leap Motion Orion Unity 包的集成。

![A434794_1_En_5_Fig10_HTML.jpg](img/A434794_1_En_5_Fig10_HTML.jpg)
*图 5-10. Leap Motion 项目场景*

现在你可以运行项目。运行此场景时，你将通过 Leap Motion 看到如图 5-11 所示的输出。

![A434794_1_En_5_Fig11_HTML.jpg](img/A434794_1_En_5_Fig11_HTML.jpg)
*图 5-11. 项目运行中*

现在，你可以通过下载一个包来扩展项目。进入 Unity 的资源商店，搜索“Spiders”。下载免费的“Fantasy Spider”包，如图 5-12 所示。

![A434794_1_En_5_Fig12_HTML.jpg](img/A434794_1_En_5_Fig12_HTML.jpg)
*图 5-12. 下载蜘蛛资源*

导入包后，从我们正在处理项目的同一位置的 `Assets` 文件夹中打开 `Fantasy Spider` 资源（图 5-13）。

![A434794_1_En_5_Fig13_HTML.jpg](img/A434794_1_En_5_Fig13_HTML.jpg)
*图 5-13. 打开 `fantasySpider` 资源文件夹*

从 Leap Motion 的 `scenes` 文件夹中打开 `Leap_Hands_Demo_AR` 场景，并将 `LMheadmountedRig_AR` 对象复制到 `FantasySpider` 场景中（图 5-14）。

![A434794_1_En_5_Fig14_HTML.jpg](img/A434794_1_En_5_Fig14_HTML.jpg)
*图 5-14. 复制文件*

将其粘贴到 `Fantasy Spider` 场景中，并相应调整 `LMHeadmountedRig_AR` 视图，如图 5-15 所示。

![A434794_1_En_5_Fig15_HTML.jpg](img/A434794_1_En_5_Fig15_HTML.jpg)
*图 5-15. 调整视图*

现在运行应用程序，即可看到由 Leap Motion 控制的手出现在蜘蛛群中（图 5-16）。

![A434794_1_En_5_Fig16_HTML.jpg](img/A434794_1_En_5_Fig16_HTML.jpg)
*图 5-16. 运行应用程序*