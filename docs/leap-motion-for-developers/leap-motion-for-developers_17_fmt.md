# 6. 结合 Processing 使用 Leap Motion

上一章我们讨论了 Unity 游戏平台与`Leap Motion`的集成。本章将简要介绍 Processing 语言，然后集成`Leap Motion`的 Processing 库，创建一个示例应用。

## Processing 简介

Processing 是一种专为创意编程设计的编程语言。作为一门语言，Processing 最重要的特点是它能借助代码让视觉艺术生动起来。它通过让我们直观地看到结果，帮助我们学习计算机编程的基础知识。

Processing 是一门开源语言，可在多个平台上运行。你可以在 Windows、Linux 或 MAC 平台上轻松上手使用 Processing 环境。Processing 是一个集成开发环境（IDE），我们在此编程，输出结果是我们所写代码的视觉呈现。我们在 Processing 中编程的基本单元被称为一个草图（sketch）。Processing 中保存的文件扩展名为`.pde`。

开发 Processing 语言的灵感最初来源于`OpenGL`。它迅速发展出了一个活跃的社区，并且 Processing 已被扩展以支持多种编程语言（图 6-1）。

![A434794_1_En_6_Fig1_HTML.jpg](img/A434794_1_En_6_Fig1_HTML.jpg)

图 6-1. Processing 支持的扩展

### 环境搭建

在本节中，我将展示如何为使用 Processing 做好准备。

#### 在 Windows 中设置环境

Processing 完全免费且开源，你可以从以下链接下载：

`https://processing.org/download/?processing`

本书下载的是 Windows 版本；Processing 同时也支持 Mac 和 Linux 系统。

#### 配置

下载的文件是 Zip 压缩包，你需要将其解压。我使用 Winrar 进行解压。

解压 zip 文件后，会创建一个文件夹，如图 6-2 所示。

![A434794_1_En_6_Fig2_HTML.jpg](img/A434794_1_En_6_Fig2_HTML.jpg)

图 6-2. Processing 文件夹

打开文件夹，你会看到一个用于运行 Processing 的可执行文件链接（图 6-3）。

![A434794_1_En_6_Fig3_HTML.jpg](img/A434794_1_En_6_Fig3_HTML.jpg)

图 6-3. Processing 的可执行文件

### 第一个 Processing 应用

一个 Processing 应用的结构如图 6-4 所示。

![A434794_1_En_6_Fig4_HTML.jpg](img/A434794_1_En_6_Fig4_HTML.jpg)

图 6-4. Processing 应用的结构

当你开始处理一个 Processing 项目时，有两个函数很重要：`setup()`，用于声明屏幕窗口的大小；以及`draw()`，用于渲染输出。

让我们来看一个简单的示例（代码清单 6-1）。我们将绘制一个椭圆，当按下鼠标时，它会移动。

```
void setup() {
size(1024, 768);
noSmooth();
fill(126);
background(102);
}
void draw() {
if (mousePressed) {
stroke(255);
} else {
stroke(0);
}
ellipse(mouseX-30, mouseY, mouseX+30, mouseY);
ellipse(mouseX, mouseY-30, mouseX, mouseY+30);
}
```

代码清单 6-1. 第一个 Processing 示例的简单代码

单击 IDE 中的“运行”按钮查看输出（图 6-5）。

![A434794_1_En_6_Fig5_HTML.jpg](img/A434794_1_En_6_Fig5_HTML.jpg)

图 6-5. 在 IDE 中运行程序

输出结果如图 6-6 所示。

![A434794_1_En_6_Fig6_HTML.jpg](img/A434794_1_En_6_Fig6_HTML.jpg)

图 6-6. 输出结果

### 库

Processing 的另一个重要方面是其可用的支持功能。这里有超过 100 个额外的库供我们在 Processing 中使用。让我们快速浏览一下 Processing 中一些重要的库选项。

从 IDE 中依次选择“草图” ➤ “导入库” ➤ “添加库”，如图 6-7 所示。

![A434794_1_En_6_Fig7_HTML.jpg](img/A434794_1_En_6_Fig7_HTML.jpg)

图 6-7. 添加库

Processing IDE 中可用的库选项会列出，如图 6-8 所示。

![A434794_1_En_6_Fig8_HTML.jpg](img/A434794_1_En_6_Fig8_HTML.jpg)

图 6-8. Processing 中的库选项

我们需要搜索的库应包含“Leap”关键字。这将验证 Leap Motion 库是否已安装。如果“状态”列显示绿色对勾，表示已安装（图 6-9）。

![A434794_1_En_6_Fig9_HTML.jpg](img/A434794_1_En_6_Fig9_HTML.jpg)

图 6-9. 库选项

可以看到 Processing 中有两个库（图 6-10）。

![A434794_1_En_6_Fig10_HTML.jpg](img/A434794_1_En_6_Fig10_HTML.jpg)

图 6-10. 两个 Leap Motion 库

添加库之后，下一步是添加对它们的引用。我们将为这两个库都提供示例。

## Leap Motion 与 Processing 集成

图 6-11 展示了 Processing 与`Leap Motion`集成的过程。

![A434794_1_En_6_Fig11_HTML.jpg](img/A434794_1_En_6_Fig11_HTML.jpg)

图 6-11. Processing Leap 应用流程

要尝试这个流程，让我们检查一个示例。确保 Leap Motion 控制器已连接。

程序代码如代码清单 6-2 所示。

# LeapMotion 库示例

## 目录

- 1. 回调函数
- 2. 手部
- 3. 手臂
- 4. 手指
- 5. 骨骼
- 6. 工具
- 7. 设备

## 基本设置

```java
import de.voidplus.leapmotion.*;

LeapMotion leap;

void setup() {
  size(800, 500);
  background(255);
  // ...
  leap = new LeapMotion(this);
}
```

## 1. 回调函数

```java
void leapOnInit() {
  // println("Leap Motion Init");
}

void leapOnConnect() {
  // println("Leap Motion Connect");
}

void leapOnFrame() {
  // println("Leap Motion Frame");
}

void leapOnDisconnect() {
  // println("Leap Motion Disconnect");
}

void leapOnExit() {
  // println("Leap Motion Exit");
}
```

## 主循环与手部处理

```java
void draw() {
  background(255);
  // ...
  int fps = leap.getFrameRate();
  for (Hand hand : leap.getHands()) {
```

## 2. 手部

```java
    int     handId             = hand.getId();
    PVector handPosition       = hand.getPosition();
    PVector handStabilized     = hand.getStabilizedPosition();
    PVector handDirection      = hand.getDirection();
    PVector handDynamics       = hand.getDynamics();
    float   handRoll           = hand.getRoll();
    float   handPitch          = hand.getPitch();
    float   handYaw            = hand.getYaw();
    boolean handIsLeft         = hand.isLeft();
    boolean handIsRight        = hand.isRight();
    float   handGrab           = hand.getGrabStrength();
    float   handPinch          = hand.getPinchStrength();
    float   handTime           = hand.getTimeVisible();
    PVector spherePosition     = hand.getSpherePosition();
    float   sphereRadius       = hand.getSphereRadius();
    // --------------------------------------------------
    // 绘制
    hand.draw();
```

## 3. 手臂

```java
    if (hand.hasArm()) {
      Arm     arm              = hand.getArm();
      float   armWidth         = arm.getWidth();
      PVector armWristPos      = arm.getWristPosition();
      PVector armElbowPos      = arm.getElbowPosition();
    }
```

## 4. 手指

```java
    Finger  fingerThumb        = hand.getThumb();
    // 或                        hand.getFinger("thumb");
    // 或                        hand.getFinger(0);
    Finger  fingerIndex        = hand.getIndexFinger();
    // 或                        hand.getFinger("index");
    // 或                        hand.getFinger(1);
    Finger  fingerMiddle       = hand.getMiddleFinger();
    // 或                        hand.getFinger("middle");
    // 或                        hand.getFinger(2);
    Finger  fingerRing         = hand.getRingFinger();
    // 或                        hand.getFinger("ring");
    // 或                        hand.getFinger(3);
    Finger  fingerPink         = hand.getPinkyFinger();
    // 或                        hand.getFinger("pinky");
    // 或                        hand.getFinger(4);

    for (Finger finger : hand.getFingers()) {
      // 或              hand.getOutstretchedFingers();
      // 或              hand.getOutstretchedFingersByAngle();
      int     fingerId         = finger.getId();
      PVector fingerPosition   = finger.getPosition();
      PVector fingerStabilized = finger.getStabilizedPosition();
      PVector fingerVelocity   = finger.getVelocity();
      PVector fingerDirection  = finger.getDirection();
      float   fingerTime       = finger.getTimeVisible();
      // ------------------------------------------------
      // 绘制:
      // finger.draw();  // 执行 drawBones() 和 drawJoints()
      // finger.drawBones();
      // finger.drawJoints();
      // ------------------------------------------------
      // 选择
      switch(finger.getType()) {
        case 0:
          // System.out.println("thumb");
          break;
        case 1:
          // System.out.println("index");
          break;
        case 2:
          // System.out.println("middle");
          break;
        case 3:
          // System.out.println("ring");
          break;
        case 4:
          // System.out.println("pinky");
          break;
      }
```

## 5. 骨骼

```java
      // --------
      // https://developer.leapmotion.com/documentation/java/devguide/Leap_Overview.html#Layer_1
      Bone    boneDistal       = finger.getDistalBone();
      // 或                      finger.get("distal");
      // 或                      finger.getBone(0);
      Bone    boneIntermediate = finger.getIntermediateBone();
      // 或                      finger.get("intermediate");
      // 或                      finger.getBone(1);
      Bone    boneProximal     = finger.getProximalBone();
      // 或                      finger.get("proximal");
      // 或                      finger.getBone(2);
      Bone    boneMetacarpal   = finger.getMetacarpalBone();
      // 或                      finger.get("metacarpal");
      // 或                      finger.getBone(3);
      // ------------------------------------------------
      // 触摸模拟
      int     touchZone        = finger.getTouchZone();
      float   touchDistance    = finger.getTouchDistance();
      switch(touchZone) {
        case -1: // 无
          break;
        case 0: // 悬停
          // println("Hovering (#" + fingerId + "): " + touchDistance);
          break;
        case 1: // 触摸
          // println("Touching (#" + fingerId + ")");
          break;
      }
    }
```

## 6. 工具

```java
    for (Tool tool : hand.getTools()) {
      int     toolId           = tool.getId();
      PVector toolPosition     = tool.getPosition();
      PVector toolStabilized   = tool.getStabilizedPosition();
      PVector toolVelocity     = tool.getVelocity();
      PVector toolDirection    = tool.getDirection();
      float   toolTime         = tool.getTimeVisible();
      // ------------------------------------------------
      // 绘制:
      // tool.draw();
      // ------------------------------------------------
      // 触摸模拟
      int     touchZone        = tool.getTouchZone();
      float   touchDistance    = tool.getTouchDistance();
      switch(touchZone) {
        case -1: // 无
          break;
        case 0: // 悬停
          // println("Hovering (#" + toolId + "): " + touchDistance);
          break;
        case 1: // 触摸
          // println("Touching (#" + toolId + ")");
          break;
      }
    }
  }
}
```

## 7. 设备

```java
for (Device device : leap.getDevices()) {
  float deviceHorizontalViewAngle = device.getHorizontalViewAngle();
  float deviceVericalViewAngle = device.getVerticalViewAngle();
  float deviceRange = device.getRange();
}
}
```

## 清单 6-2. 初始化 `Processing` 演示程序的代码

运行程序时，它首先显示交互运行所需的骨骼、手臂点等内容（图 6-12）。

![A434794_1_En_6_Fig12_HTML.jpg](img/A434794_1_En_6_Fig12_HTML.jpg)

### 图 6-12. 运行程序

运行程序时，其输出将如图 6-13 所示渲染。

![A434794_1_En_6_Fig13_HTML.jpg](img/A434794_1_En_6_Fig13_HTML.jpg)

### 图 6-13. 应用程序的输出