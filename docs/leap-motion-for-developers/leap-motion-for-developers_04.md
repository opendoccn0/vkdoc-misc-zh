# Leap Motion 的动作追踪能力

在 Leap Motion 的上下文中，动作追踪是一个非常重要的术语。图 1-6 展示了根据 Leap Motion 传感器范围定义的 3D 和 2D 空间能力。

![A434794_1_En_1_Fig6_HTML.jpg](img/A434794_1_En_1_Fig6_HTML.jpg)

图 1-6. Leap Motion 控制器的动作追踪能力

## 帧

`Frame` 对象描述了由 Leap Motion 传感器范围描绘的整体运动。它为 Leap Motion 的工作原理增添了逻辑。

## 手部模型

手部模型提供了关于检测到的手部的位置、特征和运动的信息，包括与该手部关联的手指和工具列表。

## 手指与工具模型

Leap Motion 控制器的活动通过手指和工具使用三个列表之一来捕获：`Pointables`、`Fingers` 和 `Tools`。

## 手势

Leap Motion 传感器旨在识别一些预定义的手势，并相应地捕获数据帧（见图 1-7）。

![A434794_1_En_1_Fig7_HTML.jpg](img/A434794_1_En_1_Fig7_HTML.jpg)

图 1-7. Leap Motion 手势

### 圆形手势

图 1-8 展示了一根手指正在做出圆形手势。Leap Motion 的圆形手势可以由左手和右手的手指执行。

![A434794_1_En_1_Fig8_HTML.jpg](img/A434794_1_En_1_Fig8_HTML.jpg)

图 1-8. 圆形手势

### 滑动手势

手或手指的线性运动称为滑动手势（图 1-9）。滑动有四种类型：上、下、左、右。

![A434794_1_En_1_Fig9_HTML.jpg](img/A434794_1_En_1_Fig9_HTML.jpg)

图 1-9. 滑动手势

### 按键手势

Leap 传感器可以识别手指在按键上的敲击手势，它逻辑上称之为按键手势（图 1-10）。

![A434794_1_En_1_Fig10_HTML.jpg](img/A434794_1_En_1_Fig10_HTML.jpg)

图 1-10. 按键手势

### 屏幕点按手势

Leap Motion 传感器也能识别快速点按其屏幕作为一个移动手势（图 1-11）。

![A434794_1_En_1_Fig11_HTML.jpg](img/A434794_1_En_1_Fig11_HTML.jpg)

图 1-11. 屏幕点按手势

