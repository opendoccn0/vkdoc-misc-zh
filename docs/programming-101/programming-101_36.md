# 第 4 章 类

***表 4-6.** 拼图代码*

```
Piece[] pieces;
```
保存对拼图块的引用

```
PImage original;
```
原始图像

```
PImage originalA;
```
修改为适合窗口的图像

```
int phase = 0;
```
跟踪阶段

```
Button[] buttons;
```
保存对两个按钮的引用

```
int NHor = 4;
```
每行的拼图块数量

```
int NVer = 3;
```
每列的拼图块数量

```
int NoP = NHor * NVer;
```
拼图块总数

```
float oriWidth;
```
原始图像的宽度

```
float oriHeight;
```
原始图像的高度

```
float oriRatio;
```
宽高比

```
int adjustedWidth;
```
目标宽度

```
int adjustedHeight;
```
目标高度

```
int wedgeW;
```
拼图块的宽度

```
int wedgeH;
```
拼图块的高度

```
int pieceMoving = -1;
```
跟踪正在被拖动的拼图块。`-1` 用作空值

```
int offsetx;
```
鼠标相对于图像左上角的水平偏移量

```
int offsety;
```
鼠标相对于图像左上角的垂直偏移量

```
int tolerance = 20;
```
拼图块相对于第一块的正确位置的允许误差范围

```
int travelBackFrames;
```
返回正确位置的动画帧数

```
int[] deltaxs = new int[NoP];
```
保存返回动画的水平增量

```
int[] deltays = new int[NoP];
```
保存返回动画的垂直增量

（*续*）

