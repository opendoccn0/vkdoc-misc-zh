# 轴功能

让我们来看看 Leap 传感器的轴功能。

学习使用 Leap Motion 最重要的部分是掌握其坐标系统的工作原理。该设备完全支持三维坐标，即 `X`、`Y` 和 `Z` 轴。

坐标工作原理如图 1-3 所示。

![A434794_1_En_1_Fig3_HTML.jpg](img/A434794_1_En_1_Fig3_HTML.jpg)

图 1-3. Leap Motion 的坐标映射

Leap Motion 控制器是参照中心。Leap Motion 坐标的原点位于传感器的顶部中央（见图 1-4）。

![A434794_1_En_1_Fig4_HTML.jpg](img/A434794_1_En_1_Fig4_HTML.jpg)

图 1-4. Leap Motion 中心原点

对于您正在规划的任何应用程序，您都需要确定哪些坐标值效果最佳。Leap Motion 传感器的范围是一个倒金字塔形，其顶点始于 Leap Motion 传感器的中心。

交互框为 Leap Motion 的范围创建了一个矩形区域，可供您的应用程序使用，称为直线区域。

要映射 2D 和 3D 坐标，必须首先对需要映射的点进行归一化。我们获得的归一化值有助于确定范围。乘法在调整应用程序的可访问性方面起着至关重要的作用。以下代码展示了如何在 2D 中进行映射；这只是默认代码。

```
int appWidth = 800;
int appHeight = 600;
InteractionBox iBox = leap.Frame().InteractionBox;
if(leap.Frame().Hands.Count > 0){
    Hand hand = leap.Frame().Hands[0];
    Finger finger = hand.Fingers[1];
    Leap.Vector leapPoint = finger.StabilizedTipPosition;
    Leap.Vector normalizedPoint = iBox.NormalizePoint(leapPoint, false);
    float appX = normalizedPoint.x * appWidth;
    float appY = (1 - normalizedPoint.y) * appHeight;
    //z 坐标在此未使用
}
```

清单 1-1. 在 C# 中进行 2D 映射的默认代码

在示例代码中，您可以看到我们首先使用高度和宽度声明了范围。然后，我们像所示那样声明交互框，读取 `Hand` 和 `Finger` 值，最后归一化交互框点的范围。

下一个代码示例展示了我们如何进行三维映射。在第一个示例中，我们没有使用 `Z` 轴，因为我们在 2D 环境中工作。当使用 3D 映射时，我们需要更多信息，因为首先需要决定应用哪一条手部规则——左手规则还是右手规则——然后我们必须相应地缩放数值。让我们检查清单 1-2 中的默认代码。

```
Leap.Vector leapToWorld(Leap.Vector leapPoint, InteractionBox iBox)
{
    leapPoint.z *= -1.0f; //右手规则转换为左手规则
    Leap.Vector normalized = iBox.NormalizePoint(leapPoint, false);
    normalized += new Leap.Vector(0.5f, 0f, 0.5f); //重新定位原点
    return normalized * 100.0f; //缩放
}
```

上面的代码将交互框缩放到 200 个 3D 单位。

清单 1-2. 坐标的 3D 映射

如果我们想在自由空间中工作，3D 映射至关重要。如果我们想让应用程序更直观、更实用，就必须精确管理交互框及其坐标。当我们查看应用商店（Leap Motion App Home）中的示例应用程序时，我们发现这些应用程序在自由空间中管理得很好。手在自由空间中的可及性非常重要（见图 1-5）。

![A434794_1_En_1_Fig5_HTML.jpg](img/A434794_1_En_1_Fig5_HTML.jpg)

图 1-5. 在自由空间中管理手部

