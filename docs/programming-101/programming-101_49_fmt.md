# 第 5 章 更多交互

**表 5-1.** （续）

| **函数名称** | **被调用方** | **调用方** |
|---|---|---|
| `show` | `methods`, `chickenPicture` | |
| `hits` | `simulateRockInAir` | |
| `myRock.getTx`, `myRock.getTy` | （两处） | |
| `Thing` | | 由`super`调用 |
| `SlingShot.setup` | | 通过调用`super`来调用`Thing` |
| `Rock.setup` | | 通过调用`super`来调用`Thing` |
| `Picture.setup` | | 通过调用`super`来调用`Thing` |
| `Thing` 方法 `move` | | |
| `draw` | 作为`myRock.move`、`simulateRockInAir`的继承方法被调用 | |
| `Slingshot` 方法 `show` | | |
| `draw` | 作为场景数组中的项被调用 | |
| `Slingshot` 方法 `draw` | | |
| `movePocket` | | |
| `Slingshot` 方法：`initspeeds`、`getActualF1x`、`getActualF1y`、`getActualHx`、`getActualHy` | | |
| `Slingshot` 方法 `calculateSpeeds` | | |
| `Slingshot` 方法：`initspeeds`、`getActualF1x`、`getActualF1y`、`getActualHx`、`getActualHy` | | |
| `Rock` 方法 `show` | | |
| `draw` | 作为场景数组中的项被调用 | |
| `Picture` 方法 `show` | | |
| `draw` | 作为场景数组中的项被调用 | |
| `simulateRockInAir` | `draw` | `myRock.move` |
| `calculateSpeeds` | `mouseReleased` | |
| `Rock` 方法 `getTy` | `draw`（两处，用于检测是否击中鸡和地面） | |
| `Rock` 方法 `getTx` | `draw`（仅用于检测是否击中鸡） | |
| `Rock` 方法 `isOver` | `mousePressed` | |
| `Picture` 方法 `hits` | `Draw`、`mousePressed` | |
| 底层 Java 程序 | `myRock.isOver` | |
| `mouseReleased` | 底层 Java 程序 | `calculateSpeeds` |

---

## 弹弓草图的编程

弹弓程序在表 5-2 中附有注释展示。首先定义全局变量和类。尽管在先前的示例中我也可能说过，但我觉得在此刻有必要重申：这是我个人对弹弓的实现方式。其他人可能会采用不同的方法。您可能会注意到某些方面并有所顾虑：`move`方法并未用于`mySlingshot`、`chickenPicture`或`feathersPicture`，而仅用于`myRock`。这不会带来额外开销，并且将这些不同的项定义为`Thing`类的子类对我来说是合理的，且运行良好。`calculateSpeeds`、`initSpeeds`以及`getActual`方法之间的任务划分也可以有所不同。我定义“getter”方法是为了演示其用法。`getTx`和`getTy`并非必需，因为我没有将对象变量设为*私有*。然而，我想以此对比那些通过计算返回某些`mySlingshot`变量实际值的方法。

---

### 表 5-2. 弹弓草图

```java
Slingshot mySlingshot;
```
单个弹弓对象

```java
Rock myRock;
```
单个石头对象

```java
float rockD = 15;
```
用于`myRock`的直径

```java
float horSpeed, verSpeed1, verSpeed2;
```
用于模拟弹道运动

```java
float gravity = .05;
```
为产生优美弧线而设计的任意值

```java
float adjust = 20;
```
初始速度的任意比例因子

```java
PImage chicken;
```
用于存储鸡图片文件的变量

```java
Picture chickenPicture;
```
用于存储鸡的`Picture`对象的变量

```java
PImage feathers;
```
用于存储羽毛图片文件的变量

```java
Picture feathersPicture;
```
用于存储羽毛的`Picture`对象的变量

```java
int targetIndex;
```
保存场景数组中的索引，指示`chickenPicture`最初占据的位置；当鸡被击中时，`feathersPicture`也将占据该位置

```java
Boolean rockInMotion = false;
```
石头在弹弓中以及释放后处于运动状态

```java
Boolean slingInMotion = false;
```
鼠标按下石头后至鼠标释放前

```java
Thing[] scene = {};
```
将包含所有要显示的`Thing`对象

```java
class Thing {
```
`Thing`父类的头部
```java
  float tx;
```
水平位置
```java
  float ty;
```
垂直位置
```java
  Thing (float x, float y) {
```
构造函数
```java
    tx = x;
```
设置变量
```java
    ty = y;
```
设置变量
```java
  }
```
关闭构造函数方法
```java
  void show() {
```
待重写
```java
  }
```
关闭`show`方法
```java
  void move(float dx, float dy) {
```
移动是增量进行的；即参数指示变化量
```java
    tx = tx + dx;
```
进行水平调整
```java
    ty = ty + dy;
```
进行垂直调整
```java
  }
```
关闭`move`方法
```java
}
```
关闭`Thing`类

```java
class Rock extends Thing {
```
`Rock`子类的头部
```java
  float rDiam;
```
用于石头大小的变量
```java
  Rock (float x, float y, float diam)
```
`Rock`构造函数的头部
```java
  {
    super(x,y);
```
调用父类构造函数
```java
    rDiam = diam;
```
设置大小
```java
  }
```
关闭构造函数
```java
  void show() {
```
show 方法的头部
```java
    fill(200,0,200);
```
设置颜色（始终相同）
```java
    ellipse(tx,ty,rDiam, rDiam);
```
显示圆形
```java
  }
```
关闭 show 方法
```java
  Boolean isOver(float mx, float my) {
```
isOver 方法的头部
```java
    return (dist(mx,my,tx,ty)<rDiam/2);
```
根据鼠标是否在岩石上返回 `true` 或 `false`
```java
  }
```
关闭 isOver 方法
```java
  float getTx() {
```
getTx 方法的头部
```java
    return tx;
```
返回变量的值
```java
  }
```
关闭 getTx 方法
```java
  float getTy() {
```
getTy 方法的头部
```java
    return ty;
```
返回变量的值
```java
  }
```
关闭 getTy 方法
```java
}
```
关闭 `Rock` 类

```java
class Slingshot extends Thing {
  float hx,hy;
```
弹弓的可移动部分；注意所有变量都是相对于 `tx` 和 `ty`（在 `Thing` 中定义）的偏移量
```java
  float f1x,f1y,f2x,f2y,bx,by;
```
弹弓的固定部分，连同 `tx` 和 `ty`

```markdown
## 第 5 章 更多交互

**表 5-2.** （续）

```java
  Slingshot (float f1xa, float f1ya,
      float f2xa, float f2ya, float x,
      float y, float bxa, float bya, float
      hxa, float hya) {
    super(x,y);
```

调用父类构造函数

```java
    f1x = f1xa;
```

设置变量

```java
    f1y = f1ya;
```

设置变量

```java
    f2x = f2xa;
```

设置变量

```java
    f2y = f2ya;
```

设置变量

```java
    bx = bxa;
```

设置变量

```java
    by = bya;
```

设置变量

```java
    hx = hxa;
```

设置变量

```java
    hy = hya;
```

设置变量

}

关闭构造函数方法

```java
  void show() {
```

`show` 方法的头部

```java
    strokeWeight(4);
```

设置线条粗细

```java
    line (tx, ty, tx+bx, ty+by);
```

从中心到基部画线

```java
    line (tx, ty, tx+f1x, ty+f1y);
```

从中心到第一个叉枝画线

```java
    line (tx, ty, tx+f2x, ty+f2y);
```

从中心到第二个叉枝画线

```java
    line (tx+f1x, ty+f1y, tx + hx,
        ty+hy);
```

从第一个叉枝到皮兜画线

**表 5-2.** （续）

```java
    line (tx+f2x, ty+f2y, tx +hx,
        ty+hy);
```

从第二个叉枝到皮兜画线

}

关闭 `show` 方法

```java
  float getActualHx() {
```

方法的头部

```java
    return (tx+hx);
```

返回实际的 x 坐标，通过加上基坐标 `tx` 计算得出

}

关闭方法

```java
  float getActualHy() {
```

方法的头部

```java
    return (ty+hy);
```

返回实际的 y 坐标，通过加上基坐标 `ty` 计算得出

}

关闭方法

```java
  void movePocket(float dx, float dy) {
```

方法的头部

```java
    hx += dx;
```

对 x 进行增量调整

```java
    hy += dy;
```

对 y 进行增量调整

}

关闭方法

```java
  float getActualF1x() {
```

方法的头部

```java
    return (tx+f1x);
```

返回实际的 x 坐标，通过加上基坐标 `tx` 计算得出

}

关闭方法

```java
  float getActualF1y() {
```

方法的头部

```java
    return (ty+f1y);
```

返回实际的 y 坐标，通过加上基坐标 `ty` 计算得出

}

关闭方法

```java
  float[] initSpeeds() {
```

头部，返回一个包含两个值的数组

```java
    float actF1x, actF1y, actHx, actHy;
```

计算中使用的变量

```java
    float angle;
```

角度变量

**表 5-2.** （续）

```java
    float[] answer = {0,0};
```

声明并初始化变量为一个数组

```java
    float lenOfSling;
```

计算中使用的变量

```java
    actF1x = getActualF1x();
```

提取值

```java
    actF1y = getActualF1y();
```

提取值

```java
    actHx = getActualHx();
```

提取值

```java
    actHy = getActualHy();
```

提取值

```java
    lenOfSling =
        dist(actF1x, actF1y, actHx, actHy) / adjust;
```

计算弹弓的拉伸长度（已调整）

```java
    angle = -atan2(actF1y - actHy, actF1x - actHx);
```

使用垂直和水平差值计算角度

```java
    answer[0] = lenOfSling * cos(angle);
```

设置将要返回的 x 值

```java
    answer[1] = -lenOfSling * sin(angle);
```

设置将要返回的 y 值；需要针对颠倒的坐标进行调整

```java
    return answer;
```

返回答案

}

关闭方法

}

关闭类

```java
class Picture extends Thing {
```

`Picture` 类的头部

```java
  PImage pic;
```

将存放图片

```java
  float picW;
```

将存放图片的宽度

```java
  float picH;
```

将存放图片的高度

```java
  float padLeft;
```

用于碰撞检测的计算值

```java
  float padRight;
```

用于碰撞检测的计算值

```java
  float padTop;
```

用于碰撞检测的计算值

```java
  float padBot;
```

用于碰撞检测的计算值

```java
  Picture (float x, float y, PImage pica) {
```

`Picture` 构造函数的头部

**表 5-2.** （续）

```java
    super(x,y);
```

调用父类构造函数

```java
    pic = pica;
```

设置 `pic`

```java
    picW = pic.width;
```

提取图片宽度

```java
    picH = pic.height;
```

提取图片高度

```java
    padLeft = x + picW / 4;
```

为碰撞检测进行计算

```java
    padRight = x + picW * .75;
```

为碰撞检测进行计算

```java
    padTop = y + picH / 4;
```

为命中检测进行计算

```java
    padBot = y + picH * .75;
```

为命中检测进行计算

```java
}
```

关闭构造函数

```java
void show() {
```

`show` 方法头

```java
  image(pic, tx, ty);
```

在指定位置绘制图片

```java
}
```

关闭 `show` 方法

```java
Boolean hits(float x, float y) {
```

`hits` 方法头

```java
  return ((x > padLeft) && (x < padRight) && (y > padTop) && (y < padBot));
```

若 `x, y` 在图片中心附近则返回 `true`

```java
}
```

关闭 `hits` 方法

```java
}
```

关闭 `Picture` 类

```java
void setup() {
```

`setup` 函数头

```java
  size(1300, 600);
```

指定窗口尺寸

```java
  frameRate(25);
```

降低帧率

```java
  mySlingshot = new Slingshot(-10, -20, 10, -40, 170, 400, 0, 100, -90, -20);
```

创建 `mySlingshot` 对象

```java
  scene = (Thing[]) append(scene, mySlingshot);
```

开始定义场景：一个 `Thing` 对象数组

```java
  targetIndex = scene.length;
```

用于将鸡替换为羽毛

```java
  chicken = loadImage("chicken.gif");
```

加载鸡的图像

```markdown
feathers = loadImage("feathers.gif");

加载羽毛图像

```java
feathersPicture = new Picture(600,400,feathers);
```

创建`feathersPicture`对象

```java
chickenPicture = new Picture(600,400,chicken);
```

创建`chickenPicture`对象

```java
scene = (Thing[])append(scene,chickenPicture);
```

追加到场景中；它将在`targetIndex`位置

```java
myRock = new Rock(mySlingshot.getActualHx(),mySlingshot.getActualHy(),rockD);
```

创建`myRock`对象

```java
scene = (Thing[])append(scene,myRock);
```

追加到场景中

```java
background(255);
```

将背景设为白色

```java
}
```

关闭`setup`函数

```java
void draw () {
```

`draw`函数头

```java
background(255);
```

清除窗口

```java
for (int i=0;i<scene.length;i++){
```

遍历场景中所有元素

```java
scene[i].show();
```

并显示每个元素

```java
}
```

关闭`for`循环

```java
if (rockInMotion) {
```

如果石头正在运动

```java
if (chickenPicture.hits(myRock.getTx(),myRock.getTy()))
```

检查石头是否击中鸡

```java
{
```

如果是

```java
rockInMotion = false;
```

重置布尔值

```java
scene[targetIndex] = feathersPicture;
```

切换为羽毛图像

```java
}
```

关闭命中检查条件

```java
simulateRockInAir();
```

继续模拟石头在空中运动（若击中鸡，石头将再多移动一帧）

```java
if (myRock.getTy()> height) {
```

检查`myRock`是否到达窗口底部

```java
rockInMotion = false;
```

设置布尔值以停止`myRock`的运动

```java
noLoop();
```

冻结显示并停止所有鼠标交互

```java
}
```

关闭石头到达底部的检查条件

```java
}
```

关闭石头运动状态的初始检查

```java
if (slingInMotion) {
```

检查弹弓是否正在运动

```java
float dx = mouseX - pmouseX;
```

计算 x 方向变化量

```java
float dy = mouseY - pmouseY;
```

计算 y 方向变化量

```java
mySlingshot.movePocket(dx,dy);
```

调整弹弓变量

```java
myRock.move(dx,dy);
```

移动石头

```java
}
```

关闭弹弓运动条件

```java
}
```

关闭`draw`方法

```java
void mousePressed() {
```

`mousePressed`函数头

```java
if (!rockInMotion) {
```

如果不处于石头运动阶段

```java
if (!slingInMotion) {
```

也不处于弹弓运动阶段

```java
if (myRock.isOver(mouseX,mouseY)) {
```

如果鼠标悬停在石头上方

```java
slingInMotion = true;
```

则启动弹弓运动阶段

```java
}
```

关闭`isOver`检查

```java
}
```

关闭非`slingInMotion`条件

```java
}
```

关闭非`rockInMotion`条件

```java
}
```

关闭`mousePressed`函数

```java
void mouseReleased() {
```

`mouseReleased`函数头

```java
if (slingInMotion) {
```

仅在弹弓处于运动阶段时执行

```java
slingInMotion = false;
```

停止该阶段

```java
calculateSpeeds();
```

设置水平和垂直增量值

```java
rockInMotion = true;
```

设置布尔值以指定下一阶段

```java
}
```

关闭条件语句

```java
}
```

关闭`mouseReleased`函数

```java
void calculateSpeeds() {
```

`calculateSpeeds`函数头

```java
float[] speeds = mySlingshot.initSpeeds();
```

根据弹弓位置获取计算得到的值

```java
horSpeed = speeds[0];
```

此为水平增量；保持不变

```java
verSpeed1 = speeds[1];
```

此为初始垂直增量

```java
}
```

关闭`calculateSpeeds`函数

```java
void simulateRockInAir() {
```

`simulateRockInAir`函数头

```java
float dy;
```

用于垂直变化的计算值

```java
verSpeed2 = verSpeed1 + gravity;
```

通过计算下一个垂直增量（变化量）来模拟重力效果

```java
dy = (verSpeed1 + verSpeed2)/2;
```

计算平均值

```java
myRock.move(horSpeed,dy);
```

移动石头

```java
verSpeed1 = verSpeed2;
```

为下一帧的计算做准备

```java
}
```

关闭`simulateRockInAir`函数

### 贪吃蛇操作概述

在本项目中，一条蛇由一个头部段和四个其他段组成。代表食物的圆形随机分布在窗口中的位置。初始界面如图 5-4 所示。

![](img/index-169_1.png)

第 5 章 更多交互

***图 5-4.** 贪吃蛇的初始界面*

当你按下方向键时，蛇会移动。当蛇经过食物时，它会变长。如果蛇离开窗口、碰到自身或达到设定的时间限制，游戏结束。图 5-5 显示了时间结束时的截图。此时蛇已经长到 15 段长。

![](img/index-170_1.png)

第 5 章 更多交互

***图 5-5.** 贪吃蛇游戏结束窗口示例*

### 实现贪吃蛇草图

贪吃蛇游戏是最早广泛传播的电脑游戏之一，我凭记忆设计了它。当然，我的目的是演示编程技巧和 Processing 的特性，而贪吃蛇游戏为这两方面都提供了充足的机会。

第 5 章 更多交互

#### 规划

首要任务是决定如何表示蛇以及如何表示食物。

蛇由若干段组成，并且可以在末尾添加一个段。蛇的段可以存储在一个数组中。第一个段带有额外的圆。

食物随机分布在窗口中，并且必须能够移除一个食物项。虽然可以从数组中间移除元素，但这有些复杂。相比之下，`ArrayList`类有一个`remove`方法。我决定为蛇的头部段和其他段分别定义类，并使用一个普通数组来存储所有段。我决定为食物项定义一个类，并使用一个`ArrayList`来存储所有食物项。

玩家通过方向键控制蛇的移动。这是`keyPressed`方法和`switch`结构的标准应用。更棘手的部分是通过重新定位每个段来移动蛇。你可以通过检查代码看到我是如何做到的：头部段移动到一个新位置，然后其余所有段都移动到前一段原来的位置。在蛇每次移动时，我的代码会检查蛇是否越界或碰到另一个段。我还在代码中检查了经过的时间是否超过时间限制。经过的时间通过调用`millis`来计算。

我对贪吃蛇游戏的实现使用了一个隐形的网格；也就是说，食物项和蛇的段只位于由变量`unit`定义的特定位置。
```

# 第5章 更多交互

我编写了一个名为`closeEnough`的函数，用于检查位置是否在允许的范围内。另请注意，我将绘制椭圆所用的参数定义从中心改为了左上角`CORNER`，因为矩形就是这样处理的。这些函数、方法及其关系如表5-3所示。

## 贪吃蛇函数表

| **函数名称** | **调用者** | **调用的函数** |
| :--- | :--- | :--- |
| `setup` | 底层 Java 程序 | `placefood`, `buildfirstsegments` |
| `draw` | 底层 Java 程序 | `foods.get`, `Food.display`, `seg.display`, `endgame` |
| `endgame` | `placefood` | `setup` |
| `placefood` | `setup` | `foods.add`, `Food` |
| `buildfirstsegments` | `setup` | `HeadSeg`, `Seg` |
| `keyPressed` | 底层 Java 程序 | `movesnake` |
| `movesnake` | `keyPressed` | `closeEnough`, `growSnake`, `endgame` |
| `growsnake` | `movesnake` | `Seg` |
| `closeEnough` | `movesnake` | `Seg` |
| `buildfirstsegments`, `growsnake` | | `Seg.display` |
| `draw` | `Seg.moveTo` | `movesnake` |
| `HeadSeg` | `buildfirstsegments` | `HeadSeg.display` |
| `draw` | `Food` | `placefood` |
| `Food.display` | `draw` | |

## 编写贪吃蛇草图代码

贪吃蛇草图的代码如表5-4所示。代码很长，但其中大部分是我所说的包含类的程序的标准模板代码。

## 贪吃蛇草图

```c
float margin = 10; // 用于检测蛇头是否越过的值

float cw; // 窗口的指定宽度
float ch; // 窗口的指定高度
int unit; // 定义隐式网格的单元大小
int timeLimit = 30*1000; // 游戏时限为 30 秒
int timeStart; // 在 setup 中设置
ArrayList<Food> foods = new ArrayList<Food>(); // 将储存随机放置的食物对象
int amountOfFood = 30; // 食物的数量
Seg[] segs; // 将储存蛇的身体段
HeadSeg hseg; // 蛇的头部
```

```c
void setup() {
  // setup 函数头
  size(800,600); // 设置窗口尺寸
  cw = width; // 存储用于后续计算（是的，我知道这是 800）
  ch = height; // 存储用于后续计算
  unit = int(min(cw,ch)/30); // 这将定义隐式网格
  ellipseMode(CORNER); // 便于检测蛇是否与代表食物的圆形重叠
  placefood(); // 调用函数分布食物
  buildfirstsegments(5); // 调用函数构建初始蛇身
  timeStart = millis(); // 存储起始时间
} // 关闭 setup 函数
```

```c
void endgame(String m) {
  // endgame 函数头
  fill(0); // 设置最终消息文本颜色
  textSize(30); // 设置最终消息文本大小
  int snakeL = segs.length; // 提取蛇身长度
  text("游戏结束："+m+" 蛇身长度为 "+str(snakeL),100,100); // 显示最终消息
  noLoop(); // 停止动画循环；按键不再生效
} // 关闭 endgame 函数
```

```c
void draw() {
  // draw 函数头
  background(200); // 清除屏幕
  for (int i=0;i<foods.size();i++) { // 通过循环显示食物
    foods.get(i).display(); // 显示 foods 中的食物对象
  } // 关闭 for 循环
  for (int i=0; i<segs.length;i++) { // 显示蛇的身体段
    segs[i].display(); // 显示身体段
  } // 关闭 for 循环
  if (timeLimit<(millis()-timeStart)) { // 确定自草图开始以来的运行时间，并检查是否超过时间限制
    endgame("时间到。"); // 如果超时，则调用 endgame
  } // 关闭 if 语句
} // 关闭 draw 函数
```

```c
void placefood() {
  // placefood 函数头
  for (int i=0;i<amountOfFood;i++) { // for 循环用于构建 foods 的 ArrayList
    foods.add(new Food(unit*int(random(width)/unit),unit*int(random(height)/unit))); // 添加食物对象
  } // 关闭 for 循环
} // 关闭 placefood 函数
```

```c
void buildfirstsegments(int n) {
  // buildfirstsegments 函数头；初始蛇身为水平方向，头部朝右，且不靠近边界
  int leftbd = unit*10; // 确定左边界
  int rightbd = width-leftbd; // 确定右边界
  int headx = unit*int(random(leftbd,rightbd)/unit); // 在此水平边界之间定位蛇头
  int heady = unit*int(random(leftbd,rightbd)/unit); // 使用相同边界，垂直定位蛇头
  Seg aseg; // 用于暂存每个普通身体段
  hseg = new HeadSeg(headx,heady); // 创建新的头部段
  segs = new Seg[n]; // 创建指定大小的数组，然后分配各个元素
  segs[0] = hseg; // 第一个元素是头部段
  for (int i=1;i<n;i++) { // 循环创建后续的身体段；注意循环从 i 等于 1 开始
    int nsegx = headx+(i*unit); // 蛇身初始水平放置，头部段在最左侧
    int nsegy = heady; // 所有身体段处于同一垂直位置
    aseg= new Seg(nsegx,nsegy); // 创建 Seg 元素
    segs[i] = aseg; // 将 segs 数组中的元素设置为指向新创建的 Seg 元素
  } // 关闭 for 循环
} // 关闭 buildfirstsegments 函数
```

```c
void keyPressed() {
  // keyPressed 函数头
  switch(keyCode) { // 根据 keyCode 进行选择；注意如果按键不是方向键则无操作
    case UP:
      movesnake(0,-unit); // 将蛇向上移动
      break; // 退出 switch
    case DOWN:
      movesnake(0,unit); // 将蛇向下移动
      break; // 退出 switch
    case RIGHT:
      movesnake(unit,0); // 将蛇向右移动
      break; // 退出 switch
    case LEFT:
      movesnake(-unit,0); // 将蛇向左移动
      break; // 退出 switch
  } // 关闭 switch 语句
} // 关闭 keyPressed 函数
```

```c
void movesnake(int dx, int dy) {
  // movesnake 函数头；使蛇身滑动
  int numOfSegs = segs.length; // 当前长度
  int[] xpositions = new int[numOfSegs]; // 将当前 x 坐标存储在数组中；不会使用最后一个值
  int[] ypositions = new int[numOfSegs]; // 将当前 y 坐标存储在数组中；不会使用最后一个值
}
```