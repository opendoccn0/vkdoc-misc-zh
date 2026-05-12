# 8. 关于虚幻引擎 4 和 Leap Motion 的更多内容

在上一章中，我们展示了如何将 Leap Motion 与虚幻引擎 4 集成。本章我们将进一步拓展。

## 扩展项目

将插件内容复制到我们正在处理的主项目中（图 8-1）。

![A434794_1_En_8_Fig1_HTML.jpg](img/A434794_1_En_8_Fig1_HTML.jpg)

图 8-1. 为内容命名

现在打开插件内容，你会看到已经有一个预定义的蓝图（图 8-2）。

![A434794_1_En_8_Fig2_HTML.jpg](img/A434794_1_En_8_Fig2_HTML.jpg)

图 8-2. 默认蓝图

在项目设置中，转到 `Engine ➤ Input ➤ Action Mappings`，并将蓝图命名为 `Change_hands`（图 8-3）。

![A434794_1_En_8_Fig3_HTML.jpg](img/A434794_1_En_8_Fig3_HTML.jpg)

图 8-3. 更改手部绑定

该蓝图的逻辑原理是，每当我们按下键盘上的 `H` 键时，就会看到不同的手（图 8-4）。

![A434794_1_En_8_Fig4_HTML.jpg](img/A434794_1_En_8_Fig4_HTML.jpg)

图 8-4. 更改引擎输入

现在你需要保存项目（图 8-5）。

![A434794_1_En_8_Fig5_HTML.jpg](img/A434794_1_En_8_Fig5_HTML.jpg)

图 8-5. 保存项目

用于通过 `h` 键切换手的蓝图如图 8-6 所示。

![A434794_1_En_8_Fig6_HTML.jpg](img/A434794_1_En_8_Fig6_HTML.jpg)

图 8-6. H 切换事件图

输出结果如图 8-7 所示。当通过 `H` 键切换时，手的外观会发生变化，以便进行 Leap Motion 交互。

![A434794_1_En_8_Fig7_HTML.jpg](img/A434794_1_En_8_Fig7_HTML.jpg)

图 8-7. 按下 H 键切换手部

再次按下 `H` 键切换结果如图 8-8 所示。

![A434794_1_En_8_Fig8_HTML.jpg](img/A434794_1_En_8_Fig8_HTML.jpg)

图 8-8. 手部映射的变体

## 小结

我们在此处通过一个示例进一步扩展了虚幻引擎 4，为将游戏引擎与 Leap Motion 集成提供了更多选项。

