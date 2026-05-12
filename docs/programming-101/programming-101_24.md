# Bouncing Things 示例

对于 Bouncing Things 示例，`Thing` 类将拥有一个 `move()` 方法，三个子类继承该方法。`Thing` 类中有一个空的 `show()` 方法，该方法将在三个子类中被各自的方法覆盖（可以在超类中定义一个方法，该方法被某些子类覆盖而其他子类不覆盖，尽管本示例并非如此）。

继承与子类–超类结构使我能够在 `draw()` 函数中编写一个 `for` 循环，其中包含如下语句：

`things[i].show();`

`things[i].move();`

请注意用于调用对象方法的点（`.`）符号。Processing 将自动调用对应的 `show()` 和 `move()`，无需我额外操作。如果某个 `Thing` 对象在子类中定义了自身的 `show()` 函数，那么将调用该子类中的方法。

## 第 4 章 类

顺便提一下，虽然有些多余，但我的一个学生确实要求为图片在撞墙时反向添加额外功能，由于 `Picture` 的 `show()` 编码是隔离的，这个功能实现起来相对容易。另外，我决定保留图片消失在墙后的效果，这是因为我在默认的 `CORNER` 模式下操作。

**注意**

有一种替代方法可以使用缩放变换（`scale`）生成反向图像。

我决定在 Processing 外部创建反向图像，这提供了使用完全不同的图像的机会。

Bouncing Things 的函数表如表 4-1 所示。

***表 4-1.** Bouncing Things 函数*

| **函数名** | **调用者** | **调用的函数** |
|---|---|---|
| `setup()` | 底层 Java 程序 | |
| `draw()` | 底层 Java 程序 | `show()` 和 `move()` 方法 |
| `Thing` | 超类（`super`） | |
| `Ball` | `setup()` | 通过调用 `super` 调用 `Thing` |
| `Box` | `setup()` | 通过调用 `super` 调用 `Thing` |
| `Picture` | `setup()` | 通过调用 `super` 调用 `Thing` |
| `Thing` 方法 `move()` | `draw()` | |
| `Ball` 方法 `show()` | `draw()` | |
| `Box` 方法 `show()` | `draw()` | |
| `Picture` 方法 `show()` | `draw()` | |

**程序**

现在你可以查看完整的草图，如表 4-2 所示。代码比重复编写不同类型事物中相同部分要短。这也意味着代码只需调试一次，而不是多次，并且可以在一个地方进行修改。另一个好处是，我不需要编写这样的代码：*如果这个东西是盒子，就对其执行此操作*。底层 Processing 实现处理了所有这些逻辑。

## 第 4 章 类

***表 4-2.** Bouncing Things 代码*

```java
Thing[] things = {};                         // 声明并初始化；将容纳所有 Thing 对象

void setup() {                               // setup 的头部
  things = (Thing[]) append(things, new Ball(width/2, width/2, 3, 3, 20));           // 创建新的 Thing 并追加到 things；这是一个 Ball
  things = (Thing[]) append(things, new Box(width/4, width/3, 2, 1, 40, 57));        // 创建新的 Thing 并追加到 things；这是一个 Box
  things = (Thing[]) append(things, new Picture(width/5, width*.6, 2, 3, 120, 100, "annikalookright.jpg", "annikalook.jpg")); // 创建新的 Thing 并追加到 things；这是一个 Picture
  things = (Thing[]) append(things, new Ball(width*.75, width/6, 1, 2, 60));         // 创建新的 Thing 并追加到 things；这是一个 Ball
  size(900, 600);                           // 设置窗口大小
}                                            // 关闭 setup

void draw() {                                // draw 的头部
  background(0);                             // 设置黑色背景
  for (int i = 0; i < things.length; i++) {  // for 循环，遍历 things
    things[i].show();                        // 显示第 i 个 thing
    things[i].move();                        // 移动第 i 个 thing
  }                                          // 关闭 for 循环
}                                            // 关闭 draw

class Thing {                                // Thing 类的定义
  float bx;                                  // 当前的 x 坐标
  float by;                                  // 当前的 y 坐标
  float dx;                                  // bx 的增量
  float dy;                                  // by 的增量
  int wdiam;                                 // 宽度
  int hdiam;                                 // 高度

  Thing (float x, float y, float vx, float vy, int w, int h) {  // Thing 的构造函数；将使用 super 函数调用
    bx = x;                                  // 从参数设置对象变量
    by = y;                                  // 从参数设置对象变量
    dx = vx;                                 // 从参数设置对象变量
    dy = vy;                                 // 从参数设置对象变量
    wdiam = w;                               // 从参数设置对象变量
    hdiam = h;                               // 从参数设置对象变量
  }
}
```

*(续)*

*表 4-2（续）*



