# 当程序员需要引用任何 Processing 内置函数或变量时，必须准确使用名称，包括大小写。然而，在创建自己的名称时，只要保持一致性，完全由我们自己决定。我本可以决定用变量 `skinniW` 来存储瘦脸的宽度，但如果之后我将其引用为 `skinnyW`，Processing 就会报错。因此，只要你能保持一致性，名称拼写错误也没关系。同时，要愿意使用更长的名称，或许可以采用驼峰命名法，因为这有助于你理解程序并保持一致性。

表 1-2 按照承诺，使用两栏表格解释了代码。

**表 1-2.** 老爹头像草图代码

```
int ctrx = 100;
```

第一个脸的水平位置

```
int ctry = 160;
```

垂直位置

```
int faceWidth = 80;
```

第一个脸下半部分的宽度

```
int faceHeight = 100;
```

第一个脸两部分的高度

```
int skinnyFaceWidth = 60;
```

第二个脸的宽度

```
int skinnyFaceHeight = 130;
```

第二个脸的高度

```
int eyeSize = 10;
```

两个脸的眼睛大小

```
color skinTone =
```

脸的颜色

```
color(255,224,189);
```

```
void setup()
```

必需的 setup 函数头部

```
{
```

打开 setup 函数

```
size(800,600);
```

指定窗口大小

```
}
```

关闭 setup 函数

```
void draw()
```

draw 函数头部

```
{
```

打开 draw 函数体

```
daddy(ctrx,ctry,faceWidth,
```

调用 `daddy` 函数绘制第一个脸

```
faceHeight);
```

( *续*)

第 1 章 基础

**表 1-2.** ( *续*)

```
daddy(3*ctrx,
```

调用 `daddy` 函数绘制第二个脸

```
2*ctry,skinnyFaceWidth,
skinnyFaceHeight );
```

```
noLoop();
```

关闭循环：不再执行 draw

```
}
```

关闭 draw 函数

```
void daddy(int x,int y,
```

`daddy` 函数的头部

```
int w, int h)
```

```
{
```

```
noStroke();
```

关闭轮廓线，通过绘制两个椭圆生成花生形状

```
fill(skinTone);
```

```
int eyeXoffset =
```

计算眼睛的 x 偏移量

```
int((15.0/80.0)*w);
```

```
int eyeYoffset = int(.35*h);
```

计算眼睛的 y 偏移量

```
int mouthYoffset =
```

计算嘴巴的 y 偏移量（注意没有 x 偏移量，因为微笑在正中间）

```
int(.10*h);
```

```
int mouthWidth = int(.5*w);
```

计算用于嘴巴的椭圆宽度

```
int mouthHeight = int(.3*h);
```

计算用于嘴巴的椭圆高度

```
int hairOffsetY =
```

计算头发的 y 偏移量

```
eyeYoffset*3;
```

```
int hairRadius = 3*eyeSize;
```

计算头发的半径

```
ellipse(x,y,1.2*w,h);
```

绘制下半部分椭圆

```
ellipse(x,y-h/2,w,h);
```

绘制上半部分椭圆

```
stroke(0);
```

重新打开轮廓线

( *续*)

第 1 章 基础

**表 1-2.** ( *续*)

```
fill(0);
```

将填充色设为黑色，用于眼睛

```
ellipse(x-eyeXoffset,
```

绘制左眼（从观看者的左侧看）

```
y-eyeYoffset,
eyeSize,eyeSize);
```

```
ellipse(x+eyeXoffset,
```

绘制右眼

```
y-eyeYoffset,
eyeSize,eyeSize);
```

```
noFill();
```

关闭填充，为绘制头发和嘴巴做准备

```
arc(x,y-
```

绘制头发第一部分

```
hairOffsetY,hairRadius,
hairRadius,-PI/2,PI/2);
```

```
arc(x,y-hairOffsetY-
```

绘制头发第二部分

```
hairRadius,
hairRadius,hairRadius,PI/2,
PI*3/2);
```

```
stroke(240,0,0);
```

将线条颜色设为红色，用于嘴巴

```
arc(x,y+mouthYoffset,mouthWid
```

绘制嘴巴

```
th,mouthHeight,
QUARTER_PI,3*QUARTER_PI);
```

```
}
```

关闭 `daddy` 函数

第 1 章 基础

### 查阅内容

本章示例使用了椭圆和弧线（椭圆的局部）。

Processing 还支持绘制矩形、三角形和线条，你可以自行查阅这些内容。相关函数为 `rect`、`triangle` 和 `line`。Processing 文档提供了说明和简短示例，你可以尝试运行并进行修改。此外，还有一种使用 `beginShape`、`vertex` 和 `endShape` 定义自定义形状的方法。形状会响应当前的填充和线条设置。后续章节会给出这些内容的示例，但你现在就可以开始探索。

Processing 提供了指定椭圆或矩形的其他方式。请查阅 `ellipseMode` 和 `rectMode`。`ellipse` 和 `rectangle` 的默认模式不同。

Hello, world 示例演示了修改文本显示方式的几种方法。



