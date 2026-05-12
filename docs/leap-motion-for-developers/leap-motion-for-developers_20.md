# 开始新项目

首先创建一个新项目（图 7-15）。

![A434794_1_En_7_Fig15_HTML.jpg](img/A434794_1_En_7_Fig15_HTML.jpg)

图 7-15. 创建新项目

选择一个空白项目，将其命名为 `LeapVariationHand`，然后点击 `Create Project`（图 7-16）。

![A434794_1_En_7_Fig16_HTML.jpg](img/A434794_1_En_7_Fig16_HTML.jpg)

图 7-16. 为项目命名

项目打开后，界面如图 7-17 所示。

![A434794_1_En_7_Fig17_HTML.jpg](img/A434794_1_En_7_Fig17_HTML.jpg)

图 7-17. 项目打开界面

下一步是搜索 Leap Motion 插件，该插件位于 `Edit ➤ Plugins` 中（图 7-18）。

![A434794_1_En_7_Fig18_HTML.jpg](img/A434794_1_En_7_Fig18_HTML.jpg)

图 7-18. 初始状态的项目

你还需要在 `Plugins` 选项卡的 `Input Devices` 选项中启用 Leap Motion 插件（图 7-19）。

![A434794_1_En_7_Fig19_HTML.jpg](img/A434794_1_En_7_Fig19_HTML.jpg)

图 7-19. 启用插件

启用插件后，虚幻引擎 4 需要重启。点击 `Restart Now`（图 7-20）。

![A434794_1_En_7_Fig20_HTML.jpg](img/A434794_1_En_7_Fig20_HTML.jpg)

图 7-20. 重启虚幻引擎 4

为了保持场景为空，你需要删除椅子对象和桌子（图 7-21），以便看到用于识别的 Leap Motion 手的清晰视图。

![A434794_1_En_7_Fig21_HTML.jpg](img/A434794_1_En_7_Fig21_HTML.jpg)

图 7-21. 移除物体以保持场景为空

下一步，你将看到场景已清空，此时可以创建一个蓝图类（图 7-22）。

![A434794_1_En_7_Fig22_HTML.jpg](img/A434794_1_En_7_Fig22_HTML.jpg)

图 7-22. 添加蓝图类

添加蓝图类后，你可以选择添加一个父类；选择 `Game Mode` 并相应命名（图 7-23）。

![A434794_1_En_7_Fig23_HTML.jpg](img/A434794_1_En_7_Fig23_HTML.jpg)

图 7-23. 选择 Game Mode 作为父类

将游戏模式命名为 `LeapEx`。创建完成后，你会看到一个游戏控制器图标，如图 7-24 所示。`Game Mode` 选项定义了游戏运行的方式，因此我们需要在此处实现 Leap Motion 逻辑。

![A434794_1_En_7_Fig24_HTML.jpg](img/A434794_1_En_7_Fig24_HTML.jpg)

图 7-24. 游戏模式名称

现在进行项目设置，选择 `Maps & Modes ➤ Default Modes`，并将默认游戏模式更改为我们选择的游戏模式名称（图 7-25）。该名称是 `LeapEx`。

![A434794_1_En_7_Fig25_HTML.jpg](img/A434794_1_En_7_Fig25_HTML.jpg)

图 7-25. 选择游戏模式选项

现在在 `Selected Game Mode` 选项中，你会找到许多可用于与 Leap Motion 传感器交互的已装配手的化身。作为示例，我们将介绍 Leap Motion 传感器的 `Default Pawn Class` 选项。

## 默认 Pawn 类

Pawn 类是虚幻引擎 4 中所有可由 AI 实现控制的 Actor 的基类，如同游戏场景中的角色一样。可以将 Pawn 组件添加到不同的移动绑定中。如图 7-26 所示，选择 Leap 绑定。

![A434794_1_En_7_Fig26_HTML.jpg](img/A434794_1_En_7_Fig26_HTML.jpg)

图 7-26. 默认 Pawn 类选项

现在你可以从 `Play` 选项以独立模式运行修改后的游戏。游戏启动后如图 7-27 所示。

![A434794_1_En_7_Fig27_HTML.jpg](img/A434794_1_En_7_Fig27_HTML.jpg)

图 7-27. 游戏开始运行

游戏与 Leap Motion 传感器交互的运行状态如图 7-28 所示。

![A434794_1_En_7_Fig28_HTML.jpg](img/A434794_1_En_7_Fig28_HTML.jpg)

图 7-28. 游戏以游戏模式运行，并显示已装配的 Leap Motion 手

另一个我们可以尝试的具有不同设置的 Pawn 类变体是“已装配映射”。该选项允许 Leap Motion 传感器获得摄像头视角，因此当我们启用它时，我们将看到如图 7-29 所示的功能。它捕获了 Leap Motion 控制器可以覆盖的区域。

![A434794_1_En_7_Fig29_HTML.jpg](img/A434794_1_En_7_Fig29_HTML.jpg)

图 7-29. Pawn 类的另一个变体

## 小结

在本章中，我们首先下载并介绍了虚幻引擎 4。然后我们尝试了一个项目，并继续将 Leap Motion 传感器集成到其中。我们还使用了不同的示例来演示如何将 Leap Motion 控制器与虚幻引擎 4 一起使用。

