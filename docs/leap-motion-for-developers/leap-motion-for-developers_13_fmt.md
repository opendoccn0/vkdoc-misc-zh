# 结合 Java 使用 Leap Motion

在上一章中，您了解了如何开始使用 Leap Motion 为 Python 开发应用程序；现在，我们的重点将转向使用 Java 语言。本章将先简要介绍 Java，然后引入我们将用于编写 Java 应用程序的 IDE——Eclipse。您将看到如何从链接下载 Eclipse，并开始使用开发环境。

## Java 简介

我们首先简要概述一下 Java 这门语言。Java 是一种跨平台的计算语言，可以扩展到任何操作系统。Java 用途广泛，既可用于嵌入式设备和手机，也可用于企业级服务乃至超级计算机。

Java 可以扩展到许多应用程序、小程序和沙盒环境中，并且可以集成到 HTML 页面中。Java 最重要的部分是 Java 虚拟机（`JVM`）规范；借助 `JVM`，Java 可以在许多操作系统上运行（见图 4-1）。

![A434794_1_En_4_Fig1_HTML.jpg](img/A434794_1_En_4_Fig1_HTML.jpg)
图 4-1. JVM 如何帮助解析 Java 程序

Java 的核心理念是“一次编写，到处运行”。Java 是面向对象的、平台无关的、与架构无关的，并且具有很强的可移植性。

在 Java 中，程序不会被编译成可执行文件，而是编译成字节码并以这种形式执行。在文本编辑器或 Eclipse 中，您可以编写扩展名为 `*.java` 的 Java 程序；然后 Java 编译器会创建一个 `*.class` 文件，类加载器将 Java 类文件动态加载到 `JVM`。字节码验证器会在多个不同级别检查字节码。完成整个过程后，字节码就可以被任何原生操作系统使用。图 4-2 展示了 Java 程序编译的完整过程。

![A434794_1_En_4_Fig2_HTML.jpg](img/A434794_1_En_4_Fig2_HTML.jpg)
图 4-2. Java 程序的编译过程

## 开始使用 Eclipse IDE 和 Leap Motion

本节将介绍如何使用最新的 Eclipse 环境将 Leap Motion 与 Java 集成。我们将介绍 `Eclipse Neon` 版本，并演示如何从 Eclipse 网站下载并配置它。

### 安装 Eclipse

前往下载 `Eclipse Neon` IDE 的链接（`https://eclipse.org/`）。点击“下载”按钮安装 IDE（图 4-3）。

![A434794_1_En_4_Fig3_HTML.jpg](img/A434794_1_En_4_Fig3_HTML.jpg)
图 4-3. 下载 Eclipse Neon

现在以管理员身份运行 `Eclipse Neon` IDE 的安装程序（图 4-4）。

![A434794_1_En_4_Fig4_HTML.jpg](img/A434794_1_En_4_Fig4_HTML.jpg)
图 4-4. Eclipse 安装程序

`Eclipse Neon` IDE 安装程序将开始安装（图 4-5）。

![A434794_1_En_4_Fig5_HTML.jpg](img/A434794_1_En_4_Fig5_HTML.jpg)
图 4-5. 安装 Eclipse Neon IDE

由于我们将进行 Java 开发，请在下一个屏幕中选择“`Eclipse IDE for Java Developers`”（图 4-6）。选择此 Java 选项后，它将开始安装并配置 `Eclipse Neon` IDE。

![A434794_1_En_4_Fig6_HTML.jpg](img/A434794_1_En_4_Fig6_HTML.jpg)
图 4-6. 选择 Java 安装包

现在，选择一个文件夹来存放 `Eclipse Neon` IDE 的安装文件。您可以选择现有文件夹，也可以创建一个新文件夹（图 4-7）。

![A434794_1_En_4_Fig7_HTML.jpg](img/A434794_1_En_4_Fig7_HTML.jpg)
图 4-7. Eclipse Neon IDE 安装

现在您已准备好安装 `Eclipse Neon` IDE；点击“`Install`”开始安装（图 4-8）。

![A434794_1_En_4_Fig8_HTML.jpg](img/A434794_1_En_4_Fig8_HTML.jpg)
图 4-8. 点击“Install”

在下一步中，接受协议以继续。准备就绪后，点击“`Accept Now`”（图 4-9）。

![A434794_1_En_4_Fig9_HTML.jpg](img/A434794_1_En_4_Fig9_HTML.jpg)
图 4-9. 接受用户协议

安装完成后，您就可以启动 IDE 了（图 4-10）。

![A434794_1_En_4_Fig10_HTML.jpg](img/A434794_1_En_4_Fig10_HTML.jpg)
图 4-10. 启动 IDE

### 设置 Eclipse

点击“启动”后，您将在下一步看到 IDE 首次启动（图 4-11）。

![A434794_1_En_4_Fig11_HTML.jpg](img/A434794_1_En_4_Fig11_HTML.jpg)
图 4-11. Eclipse Neon 启动

首次启动时，程序会要求选择一个工作区，您将在此保存项目（图 4-12）。

![A434794_1_En_4_Fig12_HTML.jpg](img/A434794_1_En_4_Fig12_HTML.jpg)
图 4-12. 选择工作区

IDE 已打开，您可以开始使用它了（图 4-13）。

![A434794_1_En_4_Fig13_HTML.jpg](img/A434794_1_En_4_Fig13_HTML.jpg)
图 4-13. 您已启动 IDE

要开始一个新项目，请点击**文件** → **新建** → **Java 项目**（图 4-14）。

![A434794_1_En_4_Fig14_HTML.jpg](img/A434794_1_En_4_Fig14_HTML.jpg)
图 4-14. 启动新项目

为项目命名，例如“`Example`”，然后选择 `JRE` 版本并点击**下一步**（图 4-15）。

![A434794_1_En_4_Fig15_HTML.jpg](img/A434794_1_En_4_Fig15_HTML.jpg)
图 4-15. 为项目命名，然后点击下一步

现在您需要进入**库**选项卡，在此处可以添加外部 `JAR` 文件（图 4-16）。

![A434794_1_En_4_Fig16_HTML.jpg](img/A434794_1_En_4_Fig16_HTML.jpg)
图 4-16. 选择库选项

您现在可以从此选项卡添加外部 `JAR` 文件。从 `Leap SDK` 中选择 `LeapJava.jar` 文件（图 4-17）。

![A434794_1_En_4_Fig17_HTML.jpg](img/A434794_1_En_4_Fig17_HTML.jpg)
图 4-17. 选择 `LeapJava.jar` 文件

查看 `LeapJava.jar` 文件的内容，最重要的部分是本地库位置（图 4-18）。在下一个界面中，您将看到为什么本地库位置很重要。

![A434794_1_En_4_Fig18_HTML.jpg](img/A434794_1_En_4_Fig18_HTML.jpg)
图 4-18. 检查 jar 文件的内容

现在选择**本地库位置**选项并点击**编辑**（图 4-19）。我们选择此选项是因为我们需要确定目标构建平台，选项为 `x86` 或 `x64`。本书将使用 `x64` 作为目标平台，因为与我使用的机器一样，大多数现代计算机都是 64 位的。

![A434794_1_En_4_Fig19_HTML.jpg](img/A434794_1_En_4_Fig19_HTML.jpg)
图 4-19. 编辑目标构建平台

选择编辑后，您可以为目标构建平台选择外部文件夹（图 4-20）。

![A434794_1_En_4_Fig20_HTML.jpg](img/A434794_1_En_4_Fig20_HTML.jpg)
图 4-20. 选择外部文件夹

转到库文件夹，选择目标构建平台为 `x86` 或 `x64`（图 4-21）。这是一个重要步骤，因为它允许程序在编译后运行。

![A434794_1_En_4_Fig21_HTML.jpg](img/A434794_1_En_4_Fig21_HTML.jpg)
图 4-21. 选择目标构建平台

选择构建平台后，点击**确定**（图 4-22）。您现在可以开始编写逻辑代码了。

![A434794_1_En_4_Fig22_HTML.jpg](img/A434794_1_En_4_Fig22_HTML.jpg)
图 4-22. 点击确定继续

现在检查添加了 `LeapMotion.jar` 文件后创建的项目结构（图 4-23）。现在您可以轻松地为 Leap Motion 编写代码。集成已完成；现在是编码的时候了。

![A434794_1_En_4_Fig23_HTML.jpg](img/A434794_1_En_4_Fig23_HTML.jpg)

图 4-23. 我们项目的文件结构

## 开始在 Eclipse 中编码

在上一节中，您为 Leap Motion 传感器设置了 IDE。在本节中，我们将开始 Java 编码。我将向您展示让代码运行起来的基本步骤。最终代码将在本节稍后的代码清单 4-1 中展示。

第一步是创建一个类文件，您将在其中编写编码逻辑。这里重要的是添加 Leap Motion 库，以访问 Leap Motion 控制器的重要对象。

打开您的项目，右键点击`src`文件夹，然后创建一个新类（图 4-24）。

![A434794_1_En_4_Fig24_HTML.jpg](img/A434794_1_En_4_Fig24_HTML.jpg)

图 4-24. 为项目创建一个新的类文件

下一步，将类文件命名为`LeapC`并为其添加`main`方法（图 4-25）。

![A434794_1_En_4_Fig25_HTML.jpg](img/A434794_1_En_4_Fig25_HTML.jpg)

图 4-25. 为类文件命名

下一步是开始导入将在项目中用到的重要库。要启动导入选项，请输入以下内容：

```java
import com.leapmotion.leap.*;
```

这将添加大多数与 Leap Motion 相关的库。

要捕获手势值，您需要通过该库添加手势功能：

```java
import java.io.IOException;
import com.leapmotion.leap.*;
import com.leapmotion.leap.Gesture.State;
```

下一步，您需要扩展`Listener`类（图 4-26）。关键字`extends`在 Java 中用于实现继承（将父类的属性应用于子类）。一般来说，通过使用`extends`，您可以向现有类添加功能。

![A434794_1_En_4_Fig26_HTML.jpg](img/A434794_1_En_4_Fig26_HTML.jpg)

图 4-26. 扩展`Listener`类

现在您可以添加手势逻辑了（图 4-27）。

![A434794_1_En_4_Fig27_HTML.jpg](img/A434794_1_En_4_Fig27_HTML.jpg)

图 4-27. 添加手势逻辑

使用 Leap Motion 控制器读取手势的完整代码如代码清单 4-1 所示。

```java
import java.io.IOException;
import com.leapmotion.leap.*;
import com.leapmotion.leap.Gesture.State;
class LListener extends Listener {
public void onInit(Controller controller){
System.out.println("Initialized");
}
public void onConnect(Controller controller){
System.out.println("Connected to Leap Motion");
controller.enableGesture(Gesture.Type.TYPE_CIRCLE);
controller.enableGesture(Gesture.Type.TYPE_SWIPE);
controller.enableGesture(Gesture.Type.TYPE_SCREEN_TAP);
controller.enableGesture(Gesture.Type.TYPE_INVALID);
controller.enableGesture(Gesture.Type.TYPE_KEY_TAP);
}
public void onDisconnect(Controller controller){
System.out.println("Leap Motion is disconnected");
}
public void onExit(Controller controller){
System.out.println("Exiting The app");
}
}
public class LeapC {
public static void main (String[] args) {
// TODO Auto-generated method stub
LListener listener =new LListener();
Controller controller = new Controller();
controller.addListener(listener);
System.out.println("Press enter to quit");
try {
System.in.read();
}catch(IOException e){
e.printStackTrace();
}
controller.removeListener(listener);
}
}
```

`代码清单 4-1.` 通过 Leap Motion 访问手势的代码

程序从扩展`Listener`类开始。然后`onConnect`方法检查 Leap Motion 可用的所有手势。

如果 Leap Motion 传感器断开连接，我们使用`onDisconnect`方法显示一条相关消息。

当应用退出或关闭时，将调用`onExit`方法。

确保 Leap Motion 控制器已连接，然后通过 Eclipse 运行程序。输出如下：

```
Initialized
Press enter to quit
Connected to Leap Motion
Leap Motion is disconnected
Connected to Leap Motion
```

应用的完整生命周期至此结束。完整生命周期可见图 4-28。

![A434794_1_En_4_Fig28_HTML.jpg](img/A434794_1_En_4_Fig28_HTML.jpg)

图 4-28. Leap Motion 应用生命周期