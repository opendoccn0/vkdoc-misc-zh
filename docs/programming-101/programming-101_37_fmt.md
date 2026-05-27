# 第 4 章 类

## 表 4-6. （*续*）

```java
void setup() {
```

`setup`的函数头

```java
frameRate(30);
```

设置帧率

```java
travelBackFrames = 30 * 2;
```

恢复动画的帧数

```java
original = loadImage("cubaOldCarR.jpg");
```

加载原始图像

```java
size(displayWidth, displayHeight);
```

将窗口设置为全屏

```java
oriWidth = original.width;
```

存储图像的宽度

```java
oriHeight = original.height;
```

存储图像的高度

```java
oriRatio = oriHeight / oriWidth;
```

计算宽高比

```java
adjustedWidth = round(min(0.75 * displayWidth, oriWidth));
```

初步计算目标宽度

```java
adjustedHeight = round(min(oriRatio * adjustedWidth, 0.75 * displayHeight));
```

（利用宽高比）计算目标高度

```java
adjustedWidth = round(adjustedHeight / oriRatio);
```

重新计算目标宽度

```java
wedgeH = round(adjustedHeight / NVer);
```

计算拼图块的宽度

```java
wedgeW = round(adjustedWidth / NHor);
```

计算拼图块的高度

```java
originalA = createImage(adjustedWidth, adjustedHeight);
```

创建一个新的`PImage`对象来保存调整后的图像

现在使用计算出的值将数据放入`originalA`中：

```java
originalA.copy(original, 0, 0, round(oriWidth), round(oriHeight), 0, 0, adjustedWidth, adjustedHeight);
```

计算出的值

```java
makeButtons();
```

调用`makeButtons`

```java
makePieces();
```

调用`makePieces`

}
```java
void makeButtons() {
```

`makeButtons`的函数头

```java
buttons = new Button[2];
```

为两个`Button`对象创建数组

```java
buttons[0] = new Button(50, 30, 80, 40, color(200, 0, 0), "Mix up");
```

创建“Mix up”按钮

```java
buttons[1] = new Button(200, 30, 80, 40, color(0, 100, 0), "Restore");
```

创建“Restore”按钮

}

结束`makeButtons`

```java
void drawButtons() {
```

`drawButtons`的函数头

```java
for (int i = 0; i < buttons.length; i++)
```

遍历按钮数组

{

循环体

```java
buttons[i].display();
```

调用`display`方法

}

结束循环体

}

结束`drawButtons`

```java
void mouseClicked() {
```

`mouseClicked`的函数头

```java
int mx, my;
```

声明变量以保存鼠标位置

```java
mx = mouseX;
```

保存`mouseX`

```java
my = mouseY;
```

保存`mouseY`

```java
if (buttons[0].isOver(mx, my))
```

检查鼠标是否在“Mix up”按钮上

{

条件为真时的代码块

```java
mixUpPieces();
```

调用`mixUpPieces`

```java
phase = 0;
```

设置`phase`为 0 以进入拼图工作阶段

}

结束条件为真时的代码块

```java
if (buttons[1].isOver(mx, my))
```

检查鼠标是否在“Restore”按钮上；注意两个条件不会同时为真

{

条件为真时的代码块

```java
phase = 2;
```

设置`phase`用于还原动画

```java
for (int i = 0; i < NoP; i++)
```

遍历所有拼图块

{

循环体

```java
deltaxs[i] = floor(((100.0 + pieces[i].locx) - pieces[i].px) / travelBackFrames);
```

计算此块每帧水平移动多少

```java
deltays[i] = floor(((100.0 + pieces[i].locy) - pieces[i].py) / travelBackFrames);
```

计算此块每帧垂直移动多少

}

结束`for`循环体

}

结束“Restore”按钮条件判断

}

结束`mouseClicked`

```java
void mousePressed() {
```

`mousePressed`的函数头

```java
int mx = mouseX;
```

存储`mouseX`

```java
int my = mouseY;
```

存储`mouseY`

```java
for (int i = 0; i < NoP; i++)
```

遍历所有拼图块

{

循环体

```java
if (pieces[i].isOver(mx, my))
```

检查鼠标是否在此块上

{

条件为真时的代码块

```java
pieceMoving = i;
```

存储正在被移动的拼图块索引

```java
break;
```

跳出`for`循环

}

结束条件为真时的代码块

}

结束`for`循环体；如果鼠标不在任何块上则无操作

}

结束`mousePressed`

```java
void mouseDragged() {
```

`mouseDragged`的函数头

```java
if (pieceMoving >= 0)
```

检查是否确实有拼图块正在被移动

{

条件为真时的代码块

```java
pieces[pieceMoving].px = mouseX - offsetx;
```

调整此块的 x 坐标

```java
pieces[pieceMoving].py = mouseY - offsety;
```

调整此块的 y 坐标

}

结束条件判断

}

结束`mouseDragged`

```java
void mouseReleased() {
```

`mouseReleased`的函数头

```java
pieceMoving = -1;
```

设置为没有拼图块被移动

```java
int firstx = pieces[0].px;
```

计算基于块 0，因此存储其 x 位置

```java
int firsty = pieces[0].py;
```

存储 y 位置

```java
boolean oksofar = true;
```

初始化`oksofar`为`true`

```java
for (int i = 1; i < NoP; i++)
```

遍历剩余的拼图块

{

`for`循环体

```java
int pxi = pieces[i].px;
```

存储 x 值

```java
int pyi = pieces[i].py;
```

存储 y 值

```java
int perfectpx = firstx + pieces[i].locx;
```

这是 x 应有的值

```java
int perfectpy = firsty + pieces[i].locy;
```

这是 y 应有的值

```java
int errorx = abs(perfectpx - pxi);
```

这是 x 的偏差

```java
int errory = abs(perfectpy - pyi);
```

这是 y 的偏差

```java
if ((errorx > tolerance) || (errory > tolerance))
```

检查两者中任何一个是否大于容差

{

```java
oksofar = false;
```

不再正确

```java
break;
```

跳出`for`循环

}

结束条件为真时的代码块

}

结束`for`循环

```java
if (oksofar) {
```

所有拼图块是否足够接近？

```java
text("Close enough. You can click Restore or Mix up to try again.", 500, 20);
```

显示消息

```java
phase = 1;
```

设置`phase`为 1

}

结束`oksofar`为真时的代码块

}

结束`mouseReleased`

```java
void makePieces() {
```

`makePieces`的函数头

```java
pieces = new Piece[NoP];
```

创建`pieces`数组以容纳拼图块；值将在稍后设置。

`int alli = 0;` 是`pieces`数组的索引变量。

`for (int i=0; i<NHor; i++)` 是列循环。

`for (int j=0; j<NVer; j++)` 是行循环。

循环体：

`int rx =` 生成本块定位的随机 x 值。

`round(random(.75 * displayWidth));`

`round(random(.75*displayHeight));` 生成用于定位的随机 y 值。

`pieces[alli] = new Piece(wedgeW*i,wedgeH*j,rx,ry,wedgeW,wedgeH);` 创建`Piece`对象；前两个参数表示与第 0 个`piece`的距离，接下来两个参数表示当前放置`piece`的位置（通过随机计算得出），最后两个参数是宽度和高度。

`pieces[alli].display();` 显示刚刚创建的`Piece`。

`alli++;` 递增`alli`。

} 关闭 for 循环。

} 关闭`makePieces`。

`void mixUpPieces() {` 是`mixUpPieces`的函数头。

（*续*）

**第 4 章 类**

**表 4-6.**（*续*）

```
for (int i=0;i<NoP;i++)
```

遍历`pieces`的 for 循环。

```
{
```

打开循环体。

```
int rx =
round(random(.75*displayWidth));
```

生成最大为显示宽度 0.75 的随机水平位置。

```
int ry =
round(random(.75*displayHeight));
```

生成最大为显示高度 0.75 的随机垂直位置。

```
pieces[i].px=rx;
```

设置`Piece`对象的`px`变量。

```
pieces[i].py=ry;
```

设置`Piece`对象的`py`变量。

```
}
```

关闭 for 循环。

```
}
```

关闭`mixUpPieces`。

```
void draw() {
```

`draw`的函数头。

```
if (phase == 0)
```

当`phase == 0`时。

```
{
```

打开 if 条件为真的语句块。

```
background(255);
```

清空窗口。

```
drawPieces();
```

绘制所有`piece`。

```
drawButtons();
```

绘制所有按钮。

```
}
```

关闭`if (phase==0)`语句块。

```
if (phase == 2)
```

当`phase == 2`（舞动阶段）时。

```
{
```

打开 if 条件为真的语句块。

```
for (int i=0;i<NoP;i++) {
```

遍历所有`piece`。

```
pieces[i].px=pieces[i].px+deltaxs[i];
```

按计算出的偏移量设置 x 值。

```
pieces[i].py=pieces[i].py+deltays[i];
```

按计算出的偏移量设置 y 值。

```
}
```

关闭 for 循环。

```
background(255);
```

清空窗口。

```
drawPieces();
```

绘制所有`piece`。

（*续*）

**第 4 章 类**

**表 4-6.**（*续*）

```
drawButtons();
```

绘制所有按钮。

```
if (abs(pieces[0].px-100)
<5*tolerance)
```

检查第一个（索引为 0）`piece`是否接近指定的 x 位置，如果是，则将碎片对齐到原位。

```
{
```

打开条件为真的语句块。

```
for (int i=0;i<NoP;i++) {
```

遍历所有`piece`。

```
pieces[i].px=100+pieces[i].locx;
```

设置 x 值。

```
pieces[i].py=100+pieces[i].locy;
```

设置 y 值。

```
}
```

关闭 for 循环。

```
phase = 0;
```

将`phase`设置为 0。

```
}
```

关闭第 0 个`piece`足够接近时的条件语句块。

```
}
```

关闭`phase == 2`的语句块。

```
}
```

关闭`draw`。

```
void drawPieces() {
```

`drawPieces`的函数头。

```
for(int i=0;i<NoP;i++)
```

遍历所有`piece`的 for 循环。

```
{
```

打开循环体。

```
pieces[i].display();
```

显示第 i 个`piece`。

```
}
```

关闭 for 循环。

```
}
```

关闭`drawPieces`。

```
class Button {
```

类`Button`的声明头。

```
int cx,cy;
```

按钮的中心坐标。

```
int bw, bh, bwsq, bhsq;
```

尺寸以及用于判断`isOver`的预计算值。

```
color col;
```

颜色。

```
String label;
```

标签。

```
Button (int x,int y,int bwid,
int bht,color c, String lab) {
```

`Button`构造函数的函数头。

（*续*）

**第 4 章 类**

**表 4-6.**（*续*）

```
cx = x;
```

设置变量。

```
cy = y;
```

设置变量。

```
bw = bwid;
```

设置变量。

```
bh = bht;
```

设置变量。

```
bwsq = bw*bw;
```

计算并设置。

```
bhsq = bh*bh;
```

计算并设置。

```
col = c;
```

设置变量。

```
label = lab;
```

设置变量。

```
}
```

关闭`Button`构造函数。

```
boolean isOver(int x,int y) {
```

`isOver`方法的函数头。

```
float disX = cx- x;
```

计算并设置。

```
float disXsq = disX * disX;
```

计算并设置。

```
float disY = cy - y;
```

计算并设置。

```
float disYsq = disY * disY;
```

计算并设置。

```
float v = (disXsq / bwsq)
+ (disYsq/bhsq);
```

判断是否位于椭圆内的计算。

```
return (v<1);
```

返回`true`或`false`。

```
}
```

关闭`isOver`。

```
void display() {
```

`display`方法的函数头。

```
fill(col);
```

使用颜色设置填充。

```
ellipse(cx,cy,bw,bh);
```

绘制一个椭圆。

```
fill(0);
```

将填充色设置为黑色。

```
textAlign(CENTER,CENTER);
```

设置文本对齐方式。

```
text (label,cx,cy);
```

显示标签。

```
}
```

关闭`display`。

（*续*）

**第 4 章 类**

**表 4-6.**（*续*）

```
}
```

关闭`Button`类。

```
class Piece {
```

`Piece`类的声明头。

```
int locx;
```

存储相对于第 0 个`piece`的 x 方向距离。

```
int locy;
```

存储相对于第 0 个`piece`的 y 方向距离。

```
int px;
```

x 坐标。

```
int py;
```

y 坐标。

```
int pw;
```

宽度。

```
int ph;
```

高度。

```
PImage content;
```

图像。

```
Piece (int locxC, int locyC,
int x, int y, int w, int h)
```

构造函数的函数头。

```
{
```

打开方法体。

```
locx = locxC;
```

存储变量。

```
locy = locyC;
```

存储变量。

存储变量。

```
px = x;
```

存储变量。

```
py = y;
```

存储变量。

```
pw = w;
```

存储变量。

```
ph = h;
```

存储变量。

```
content = createImage(pw,ph,RGB);
```

创建一个新的 `PImage` 对象。

```
content.copy(originalA,locxC,
locyC,pw,ph,0,0,pw,ph);
```

为当前 `piece` 复制图像的一部分。

```
}
```

关闭构造函数。

```
boolean isOver(int mx,int my) {
```

`Piece` 对象的 `isOver` 方法的函数头。

```
if ((mx>=px) && (mx<=(px+pw))
```