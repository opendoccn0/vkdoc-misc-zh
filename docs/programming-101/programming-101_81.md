# 第 10 章 3D

我意识到这条路径由六个分段组成，而非三个：沿左侧向下，从后部从左到右横穿，沿右侧向上，再沿右侧向下，从后部从右到左横穿，以及沿左侧向上。

我在一个名为 `rotateAndDraw` 的函数中使用了 `switch` 语句来处理与这些分段对应的情况。

我添加了暂停/启动功能，以便让用户有所操作，但随后我成了这个功能的快乐用户，因为正如我所说，它让我更容易获得想要的屏幕截图。我最初的想法是使用 `noLoop` 来停止动作，但我认为使用 `Boolean`（布尔值）会更好。这些函数之间的关系如表 10-1 所示。

***表 10-1.** 滚动球的函数表*

| **函数** | **被调用者** | **调用者** |
|---|---|---|
| `setup` | 底层 Java 程序 | |
| `draw` | 底层 Java 程序 | |
| `forwardtravel` | `draw` | `rotateAndDraw` |
| `backwardtravel` | `draw` | `rotateAndDraw` |
| `keyPressed` | 底层 Java 程序 | |

## 在阿尔罕布拉宫编程滚动球

全局变量包括定义转折点的值、`Boolean`（真-假）值（通常称为*标志*）、用于背景的 `PImage` 和用于球的 `PShape`，以及提供指导信息的消息。我注意到 `forwardtravel` 和 `backwardtravel` 本来可以作为 `draw` 的一部分，但对我来说这样组织更有意义。表 10-2 展示了代码。

***表 10-2.** 滚动球程序*

```
PImage bg;                              // 这是来自明信片的阿尔罕布拉宫图像
float x,y,z;                            // 用于指定平移参数，以定位原点来绘制球
float xstart = 150;                     // 最左侧的 x 位置
float xend = 330;                       // 最右侧的 x 位置
float ylevel = 400;                     // 恒定的 y 级别；即高度
float zstart = -50;                     // 最远的 z 位置
float zend = 450;                       // 最近的 z 位置
(续)

第 10 章 3D

***表 10-2.*** (续)

boolean forward = true;                 // 指示是否为向前运动
float a=0;                              // a 代表角度；用于旋转球，初始化为 0
PShape ball;                            // 将保存球及其纹理
boolean moving = true;                  // 用于指示是否在运动
String msg = "按任意键停止或重新开始操作。";

void setup() {                          // setup 的函数头
  size(500,740,P3D);                    // 设置窗口尺寸及 3D
  noStroke();                           // 关闭描边
  sphereDetail(15);                     // 设置细节（面数）数量
  bg = loadImage("alhambra.jpg");      // 加载明信片图像
  PImage design = loadImage             // 加载西班牙国旗图像
                  ("flag.png");
  ball = createShape(SPHERE,10);        // 创建一个形状
  ball.setTexture(design);              // 赋予纹理；即将国旗包裹在球体上
  background(bg);                       // 设置初始背景
  x = xstart;                           // 初始化 x
  y = ylevel;                           // 初始化 y
  z = zend;                             // 初始化 z
  textSize(20);                         // 设置指导文本的尺寸
}                                       // 关闭 setup

void draw() {                           // draw 的函数头
  if (moving) {                         // 仅当 moving 为真时才执行操作
    background(bg);                     // 清除窗口并重绘背景
    fill(0);                            // 设置颜色以清除图像底部
    (续)

第 10 章 3D

***表 10-2.*** (续)

    rect(0,700,500,40);                 // 绘制黑色矩形
    fill(250,0,0);                      // 设置指导信息的颜色
    text(msg,100,720);                  // 输出指导信息
    lights();                           // 设置光照
    if (forward) {                      // 如果是向前
      forwardtravel();                  // 调用 forwardtravel
    }                                   // 关闭子句
    else {                              // 否则
      backwardtravel();                 // 调用 backwardtravel
    }                                   // 关闭子句
  }                                     // 关闭 if (moving) 子句
}                                       // 关闭 draw

void forwardtravel() {                  // forwardtravel 的函数头
  if ((z>zstart)&&(x==xstart)) {        // 检查是否处于第一个分段
    z--;                                // z 递减（远离）
    rotateAndDraw(1);                   // 调用 rotateAndDraw，参数为 1
  }                                     // 关闭子句
  else { if (x<xend) {                  // 检查是否处于后部线段
        x++;                            // x 递增
        rotateAndDraw(2);               // 调用 rotateAndDraw，参数为 2
      }                                 // 关闭子句
      else { z++;                       // z 递增（向观众方向移动）
           rotateAndDraw(3);            // 调用 rotateAndDraw，参数为 3
           if (z>zend) {forward = false;}; // 如果到达终点，将 forward 设为假
           }                            // 关闭子句
  }                                     // 关闭子句
}                                       // 关闭 forwardtravel
(续)

第 10 章 3D

***表 10-2.*** (续)

void backwardtravel() {                 // backwardtravel 的函数头
```


