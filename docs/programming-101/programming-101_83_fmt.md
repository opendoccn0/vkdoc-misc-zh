# 旋转立方体

水平（`x`）移动将触发围绕`y`轴旋转，垂直（`y`）移动将触发围绕`x`轴旋转。由于坐标系是上下颠倒的，涉及先前鼠标位置的表达式有所不同。

不要仅凭我的一面之词，修改`mouseDragged`并移动鼠标，看看对你来说哪种做法是正确的。

`rate`变量决定了鼠标移动对旋转的影响程度。你可以试验这个值。请记住，`mouseDragged`函数在每一帧都会被调用，因此你不希望微小的移动导致大幅度的旋转。

包含`millis`的那一行代码与设置旋转变量的第二种方式有关。你可以回顾第[5](https://doi.org/10.1007/978-1-4842-8194-9_5)章，复习一下在图像测试草图中如何实现暂停。在本章的旋转立方体示例中，如果用户在指定的时间内没有任何操作，旋转变量就会被设置。指定的时间长度保存在变量`interval`中。`millis`函数返回自草图启动以来的毫秒数。全局变量`last`在`setup`函数和`mouseDragged`函数中被设置为`millis()`的返回值。在`draw`函数中，以下`if`语句判断自用户操作以来是否已经过去了足够的时间。

```java
if ((millis()-last) > interval) {

  setRotation();

}
```

用通俗的语言来说，`if`语句中的条件是在询问当前时间与上次发生操作的时间之间的差值是否大于`interval`。`setRotation`函数如下：

```java
void setRotation() {

  rotx += PI/400;

  roty += PI/400;

}
```

我本可以将这两个语句放在`if`子句中，但我通常倾向于为不同的任务定义函数。

## 第 10 章 3D

为了生成立方体，我以两种方式修改了 Processing 文档中的函数。我为立方体的三组对面提供了三个参数。然后，我三次使用`beginShape(QUADS)`和`endShape()`，每次引用不同的参数。我采用的方法是将立方体定义为占据`x`轴上-1 到 1、`y`轴上-1 到 1、`z`轴上-1 到 1 的空间。图像的顶点由`(0,0)`、`(1,0)`、`(1,1)`和`(0,1)`表示。

有两点需要注意。第一，这是一个非常小的立方体。我们能看见它的原因是在调用`TextureCube`函数之前调用了`scale(200)`。第二，我为此使用的图像有些失真，因为它们不是正方形。

旋转立方体的函数表如表 10-3 所示。

**表 10-3.** 旋转立方体的函数表

| **函数**        | **由谁调用** | **调用谁**               |
| --------------- | ------------ | ------------------------ |
| `setup`         | 底层 Java 程序 | `draw`                   |
| `draw`          | 底层 Java 程序 | `setRotation`, `TexturedCube` |
| `mouseDragged`  | 底层 Java 程序 | `setRotation`            |
| `draw`          | `TexturedCube` |                          |

### 编程实现旋转立方体

在表 10-4 中，你将找到这个草图的代码。我确实从 Processing 文档中复制了`TexturedCube`函数中的顶点调用，但我自己进行了反复调试以确认它们是正确的。我建议你自己进行实验。你最终可能会发现某些时候作为纹理应用的图像是镜像。

## 第 10 章 3D

**表 10-4.** 旋转立方体的程序

```java
PImage frog, flowers, makeup;  // 用于三张图像

float rotx = PI/4;  // 初始绕 x 轴的旋转

float roty = PI/4;  // 初始绕 y 轴的旋转

int last;  // 保存上次操作的时间

int interval = 6000;  // “自动”旋转前的等待时间

void setup() {  // setup的头部

  size(1000, 1000, P3D);  // 设置窗口尺寸并启用 3D 模式

  frog = loadImage("AnnikaFrog.JPG");  // 加载青蛙图像

  flowers = loadImage("AnnikaFlowers.JPG");  // 加载花朵图像

  makeup = loadImage("AnnikaMakeup.jpg");  // 加载化妆图像

  textureMode(NORMAL);  // 设置普通纹理模式

  last = millis();  // last的初始设置

}  // 关闭setup

void draw() {  // draw的头部

  background(0);  // 清除窗口

  textSize(20);  //
```