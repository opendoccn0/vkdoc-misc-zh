# 开始编程

到目前为止，我们已经执行了以下步骤来为使用 Leap Motion 编写 Python 应用做好准备：

1. 创建了一个用于存储程序的文件夹。
2. 复制了使用 Leap Motion SDK 运行 Python 程序所需的 DLL 文件。
3. 将 Python 路径添加到了环境变量中。

现在，我们还需要完成三个步骤：

1. 使用 Sublime Text 等文本编辑器编写程序。
2. 使用命令提示符运行程序。
3. 检查输出结果。

## 编写一个基本的 Leap Motion 程序

我们的第一个程序只是检查 Leap Motion 传感器是否连接或断开。如果用户按下回车键，程序退出。该程序通过命令提示符执行。

在 Sublime Text 编辑器中运行的代码如图 3-18 所示，你可以看到代码格式化增强了可读性。

![A434794_1_En_3_Fig18_HTML.jpg](img/A434794_1_En_3_Fig18_HTML.jpg)
图 3-18. Sublime Text 中的程序

让我们尝试运行它。请确保你已经复制了所有必要的 DLL 文件（图 3-19）。

![A434794_1_En_3_Fig19_HTML.jpg](img/A434794_1_En_3_Fig19_HTML.jpg)
图 3-19. 必要的 DLL 和重要文件

现在，你可以创建文件 `Sample1.py`，并打开命令提示符来运行该程序。

应用的代码如清单 3-1 所示。

```
import Leap, sys, thread, time
from Leap import CircleGesture, KeyTapGesture, ScreenTapGesture, SwipeGesture
class SampleListener(Leap.Listener):
    finger_names = ['Thumb', 'Index', 'Middle', 'Ring', 'Pinky']
    bone_names = ['Metacarpal', 'Proximal', 'Intermediate', 'Distal']
    state_names = ['STATE_INVALID', 'STATE_START', 'STATE_UPDATE', 'STATE_END']

    def on_init(self, controller):
        print "Initialized"

    def on_connect(self, controller):
        print "Connected"
        # Enable gestures
        controller.enable_gesture(Leap.Gesture.TYPE_CIRCLE);
        controller.enable_gesture(Leap.Gesture.TYPE_KEY_TAP);
        controller.enable_gesture(Leap.Gesture.TYPE_SCREEN_TAP);
        controller.enable_gesture(Leap.Gesture.TYPE_SWIPE);

    def on_disconnect (self, controller):
        # Note: not dispatched when running in a debugger.
        print "Disconnected"

    def on_exit(self, controller):
        print "Exited"

    def on_frame(self, controller):
        pass

    def state_string(self, state):
        if state == Leap.Gesture.STATE_START:
            return "STATE_START"
        if state == Leap.Gesture.STATE_UPDATE:
            return "STATE_UPDATE"
        if state == Leap.Gesture.STATE_STOP:
            return "STATE_STOP"
        if state == Leap.Gesture.STATE_INVALID:
            return "STATE_INVALID"

def main():
    # Create a sample listener and controller
    listener = SampleListener()
    controller = Leap.Controller()

    # Have the sample listener receive events from the controller
    controller.add_listener(listener)

    # Keep this process running until Enter is pressed
    print "Press Enter to quit..."
    try:
        sys.stdin.readline()
    except KeyboardInterrupt:
        pass
    finally:
        # Remove the sample listener when done
        controller.remove_listener(listener)

if __name__ == "__main__":
    main()
```

清单 3-1. 使用 Python 测试 Leap Motion 控制器的代码

首先，进入你创建的文件夹并复制必要的文件。

```
Microsoft Windows [Version 10.0.10586]
(c) 2015 Microsoft Corporation . All rights reserved.

C:\Users\abhis>cd\
C:\>f:
F:\>cd F:\LeapPython
F:\LeapPython>
```

接下来，我们使用 `dir` 命令检查目录结构（图 3-20）。这里，我们使用 `Python` 命令与 `Sample1.py` 文件一起运行程序。

![A434794_1_En_3_Fig20_HTML.jpg](img/A434794_1_En_3_Fig20_HTML.jpg)
图 3-20. 检查文件

当程序运行时，检查 PC 上的连接和断开状态以验证应用的功能（图 3-21）。

![A434794_1_En_3_Fig21_HTML.jpg](img/A434794_1_En_3_Fig21_HTML.jpg)
图 3-21. 检查功能

### 从 Leap Motion 设备获取数据

在接下来的程序中，所有操作都发生在 `onFrame` 函数内。该函数会提供 Leap Motion 传感器的具体数值。程序如代码清单 3-2 所示。

# 3.5 从 Leap Motion 访问不同参数值的程序

代码清单 3-2 展示了从 Leap Motion 访问不同参数值的程序。

```python
import Leap, sys, thread, time
from Leap import CircleGesture, KeyTapGesture, ScreenTapGesture, SwipeGesture

class SampleListener(Leap.Listener):
    finger_names = ['Thumb', 'Index', 'Middle', 'Ring', 'Pinky']
    bone_names = ['Metacarpal', 'Proximal', 'Intermediate', 'Distal']
    state_names = ['STATE_INVALID', 'STATE_START', 'STATE_UPDATE', 'STATE_END']

    def on_init(self, controller):
        print("Initialized")

    def on_connect(self, controller):
        print("Connected")
        # Enable gestures
        controller.enable_gesture(Leap.Gesture.TYPE_CIRCLE);
        controller.enable_gesture(Leap.Gesture.TYPE_KEY_TAP);
        controller.enable_gesture(Leap.Gesture.TYPE_SCREEN_TAP);
        controller.enable_gesture(Leap.Gesture.TYPE_SWIPE);

    def on_disconnect(self, controller):
        # Note: not dispatched when running in a debugger.
        print("Disconnected")

    def on_exit(self, controller):
        print("Exited")

    def on_frame(self, controller):
        frame = controller.frame()
        print("Frame ID: " + str(frame.id) \
              + "Timestamp: " + str(frame.timestamp) \
              + "# of Hands: " + str(len(frame.hands)) \
              + "# of Fingers: " + str(len(frame.fingers)) \
              + "# no of Tools: " + str(len(frame.tools)) \
              + "# of Gestures: " + str(len(frame.gestures())))

    def state_string(self, state):
        if state == Leap.Gesture.STATE_START:
            return "STATE_START"
        if state == Leap.Gesture.STATE_UPDATE:
            return "STATE_UPDATE"
        if state == Leap.Gesture.STATE_STOP:
            return "STATE_STOP"
        if state == Leap.Gesture.STATE_INVALID:
            return "STATE_INVALID"

def main():
    # Create a sample listener and controller
    listener = SampleListener()
    controller = Leap.Controller()
    # Have the sample listener receive events from the controller
    controller.add_listener(listener)
    # Keep this process running until Enter is pressed
    print("Press Enter to quit...")
    try:
        sys.stdin.readline()
    except KeyboardInterrupt:
        pass
    finally:
        # Remove the sample listener when done
        controller.remove_listener(listener)

if __name__ == "__main__":
    main()
```

输出结果如图 3-22 所示。

![A434794_1_En_3_Fig22_HTML.jpg](img/A434794_1_En_3_Fig22_HTML.jpg)

**图 3-22. 不同传感器活动的数值**

## 本章小结

在本章中，我们为 Python 语言配置了 Leap Motion。我们使用 Python 2.7 进行开发。此外，我们还安装了一个文本编辑器（此处为 Sublime Text），以便于开展工作，并提高通过命令提示符运行的代码的可读性。