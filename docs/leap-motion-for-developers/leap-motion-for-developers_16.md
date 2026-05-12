# Google Cardboard 与 Leap Motion 集成

本节将简要演示如何将`Google Cardboard SDK` for Unity（`https://developers.google.com/vr/unity/download`）与`Leap Motion`集成。

**注意：** Google Cardboard 是一款简单且价格亲民的 VR 系统，设置简便且成本低廉。

首先，你需要下载`Google Cardboard Unity SDK`（图 5-17）。该 SDK 能助你在 Unity 中快速上手开发 VR 应用。

![A434794_1_En_5_Fig17_HTML.jpg](img/A434794_1_En_5_Fig17_HTML.jpg)

图 5-17. Google Cardboard VR

其项目结构或控制流程如图 5-18 所示。

![A434794_1_En_5_Fig18_HTML.jpg](img/A434794_1_En_5_Fig18_HTML.jpg)

图 5-18. Google Cardboard 完整项目结构

现在，可以开始将`Google VR`包导入 Unity（图 5-19）。

![A434794_1_En_5_Fig19_HTML.jpg](img/A434794_1_En_5_Fig19_HTML.jpg)

图 5-19. 导入 Google VR Unity 包

打开我们将与`Leap Motion`场景集成的默认头戴式显示器项目文件（图 5-20）。

![A434794_1_En_5_Fig20_HTML.jpg](img/A434794_1_En_5_Fig20_HTML.jpg)

图 5-20. 运行演示项目

要将`Leap Motion`与 Google Cardboard 集成，需要将演示场景中的某些对象复制到 Leap Motion 场景：`GVR View Main`、`Event System`和`Overlay Canvas`，如图 5-21 所示。

![A434794_1_En_5_Fig21_HTML.jpg](img/A434794_1_En_5_Fig21_HTML.jpg)

图 5-21. 从演示场景复制对象

粘贴对象后，Leap Motion 场景现在如图 5-22 所示。保存场景。

![A434794_1_En_5_Fig22_HTML.jpg](img/A434794_1_En_5_Fig22_HTML.jpg)

图 5-22. 复制所有对象后的场景

最后，运行保存的项目，查看其在头戴式显示器中的效果（图 5-23）。

![A434794_1_En_5_Fig23_HTML.jpg](img/A434794_1_En_5_Fig23_HTML.jpg)

图 5-23. 使用 Google Cardboard VR 包运行场景

## 本章小结

本章我们介绍了针对 Unity 游戏引擎的`Leap Motion`支持，使用了名为`Orion`的 Unity 包。我们演示了如何在 Unity 中使用该包的示例，并进一步通过`Google Cardboard`平台扩展了`Leap Motion`的 VR 支持功能。

