# 修改后的文档

`Button`类相较于前一章所用版本的修改是添加了`removed`变量。该变量仅在`isOver()`方法中使用。按钮会被立即擦除（覆盖）。`display()`方法仅在一轮开始时被调用。

请注意键盘程序和按钮程序之间的相似性。

**表 9-4.** 带按钮的单词游戏程序

```java
String[] wordlist;
```
将保存所有单词

```java
Table words;
```
用于加载单词的表

```java
int numWords;
```
将设置为单词数量

```java
Boolean chosen = false;
```
当选中秘密单词时改变

```java
String secret;
```
当前秘密单词

```java
String blanks = "";
```
将保存空格和已猜中的字母

```java
int wlen;
```
秘密单词的长度

```java
int wrongs;
```
错误猜测次数

```java
int nGuessed;
```
猜测次数

```java
String msg = "Press any key to start";
```
起始消息

```java
color bgcolor = 200;
```
背景颜色

```java
int msgstart = 50;
```
消息的水平起始位置

```java
int maxTries = 7; //number of wrong
```
允许的错误答案数量。仍可在第 8 次尝试时获胜

```java
color greenC = color(0,255,0);
```
绿色

```java
color redC = color(255,0,0);
```
红色

```java
Button[] buttons = {};
```
设置按钮数组

```java
float padding = 8;
```
按钮内边距

```java
void setup() {
```
`setup()`函数的头部

```java
size(1050,800);
```
设置窗口尺寸

（*续*）

**第 9 章 单词猜谜游戏**

**表 9-4.**（*续*）

```java
textSize(30);
```
设置文字大小

```java
words = loadTable("words.csv");
```
引入单词文件

```java
numWords = words.getRowCount();
```
设置单词数量

```java
wordlist = new String[numWords];
```
创建适当大小的数组

```java
for (int i = 0;i<numWords;i++) {
```
用于填充数组的`for`循环

```java
wordlist[i] = words.getString(i,0);
```
从表中提取单词

```java
}
```
关闭`for`循环

```java
background(bgcolor);
```
设置窗口颜色

```java
setupAlphabetButtons();
```
设置字母按钮

```java
}
```
关闭`setup()`

```java
void setupAlphabetButtons() {
```
`setupAlphabetButtons()`函数的头部

```java
String alphabet = "abcdefghijklmno
```
保存字母表

```
pqrstuvwxyz";
```
```java
int startx = 20;
```
水平起始位置

```java
int starty = 680;
```
垂直位置

```java
int buttonwidth = 30;
```
按钮宽度

```java
int buttonheight = 40;
```
按钮高度

```java
int margin = 10;
```
按钮间距

```java
int spacing = margin + buttonwidth;
```
总间距

```java
for (int i=0;i<alphabet.length();i++) {
```
用于按钮的`for`循环

```java
Button b = new Button(startx+i*spacing,
```
调用`Button`构造函数

```
starty, buttonwidth, buttonheight,
color(200,0,0), str(alphabet.
charAt(i)));
buttons = (Button[]) append
```
将新按钮添加到`buttons`

```
(buttons,b);
```
```java
}
```
关闭`for`循环

```java
}
```
关闭`setupAlphabetButtons()`

（*续*）

**第 9 章 单词猜谜游戏**

**表 9-4.**（*续*）

```java
void resetAlphabetButtons() {
```
`resetAlphabetButtons()`函数的头部

```java
for (int i=0;i<buttons.length;i++) {
```
`for`循环

```java
buttons[i].removed = false;
```
将`removed`对象变量重置为`false`

```java
}
```
关闭`for`循环

```java
}
```
关闭函数

```java
void showButtons() {
```
`showButtons()`函数的头部

```java
for (int i=0;i<buttons.length;i++) {
```
`for`循环

```java
buttons[i].display();
```
调用`display()`方法

```java
}
```
关闭`for`循环

```java
}
```
关闭函数

```java
char whichLetter (int x, int y) {
```
`whichLetter()`函数的头部

```java
for (int i=0;i<buttons.length;i++) {
```
检查按钮的`for`循环

```java
if (buttons[i].isOver(x,y)) {
```
调用`isOver()`方法

```java
return (buttons[i].label.
```
命中时返回字母

```
charAt(0));
```
```java
}
```
关闭`if`

```java
}
```
关闭`for`循环

```java
return ('?');
```
返回未在任何按钮上方的指示

```java
}
```
关闭函数

```java
void draw() {
```
`draw()`函数的头部

```java
if (!chosen) {
```
如果秘密单词未被选中

```java
displayTextwBackground();
```
显示消息

```java
}
```
关闭`if`

```java
}
```
关闭`draw()`

（*续*）

**第 9 章 单词猜谜游戏**

**表 9-4.**（*续*）

```java
void displayTextwBackground() {
```
`displayTextwBackground()`函数的头部

```java
fill(200);
```
准备绘制不可见矩形

```java
noStroke();
```
无描边

```java
rect(0,0,width, 60);
```
绘制消息下方的矩形

```java
fill(0);
```
设置文字颜色为黑色

```java
text(msg,msgstart,30);
```
显示文本

```java
}
```
关闭`displayTextwBackground()`

```java
void keyPressed() {
```
`keyPressed()`函数的头部

```java
if (!chosen) {
```
未选择单词

```java
msg = "Press a letter button to try that
```
设置消息

```
letter";
```
```java
displayTextwBackground();
```
在不可见矩形上方显示文本

```java
secret = wordlist[int(random(numWords))];
```
从单词列表中随机选择单词

```java
wlen = secret.length();
```
用长度设置`wlen`
```



```java
chosen = true;  
```
设置布尔变量 `chosen` 为真

```java
blanks = "";
```
开始准备 `blanks` 字符串

```java
wrongs = 0;
```
初始化 `wrongs` 变量

```java
nGuessed = 0;
```
初始化 `nGuessed` 变量

```java
for (int i=0;i<wlen;i++) {
```
使用 for 循环来设置 `blanks`

```java
blanks = blanks + "_ ";
```
每个字母对应两个字符

```java
}
```
关闭 for 循环

```java
fill(0);
```
将填充颜色设为黑色

```java
textAlign(LEFT);
```
设置对齐方式

```java
text(blanks,msgstart,100);
```
显示 `blanks` 内容

```java
advance();
```
显示状态

```java
showButtons();
```
显示字母按钮

（*续*）

## 第 9 章 猜词游戏

***表 9-4.***（*续*）

```java
}
```
关闭“若未选中”条件块

```java
}
```
关闭 `keypressed` 函数

```java
void mousePressed() {
```
`mousePressed` 函数头

```java
char letterpicked = whichLetter
```
调用 `whichLetter` 函数

```java
(mouseX,mouseY);
```

```java
if (letterpicked=='?') { return;}
```
如果没有按下字母按钮，则不执行任何操作

```java
Boolean found = false;
```
将 `found` 初始化为 `false`

```java
for (int i=0;i<wlen;i++){
```
for 循环，遍历秘密单词

```java
if (secret.charAt(i)==letterpicked) {
```
检查第 i 个字母

```java
found = true;
```
将 `found` 设置为 `true`

```java
blanks = replace(blanks,
```
修改 `blanks`

```java
letterpicked+" ",i*2,2);
```

```java
nGuessed++;
```
`nGuessed` 自增

```java
}
```
关闭 `if` 条件块

```java
}
```
关闭 for 循环

```java
if (found) {
```
如果该字母在单词中至少出现一次

```java
fill(bgcolor);
```
清除旧的空白占位符，先设置填充颜色

```java
noStroke();
```
无描边

```java
rect(0,60,width,80);
```
在空白区域绘制矩形

```java
fill(0);
```
现在将填充颜色设为黑色

```java
textAlign(LEFT);
```
设置对齐

```java
text(blanks,msgstart,100);
```
显示 `blanks`

```java
}
```
关闭 `if` 条件块

```java
else {
```
否则，猜测错误

```java
wrongs++;
```
`wrongs` 自增

```java
advance();
```
更改显示

```java
}
```
关闭 else 分支

（*续*）

## 第 9 章 猜词游戏

***表 9-4.***（*续*）

```java
if (nGuessed>=wlen) {
```
检查是否所有字母都已被猜出

```java
background(bgcolor);
```
清除整个窗口

```java
textAlign(LEFT);
```
设置对齐

```java
msg = "You won! Press any key
```
设置 `msg` 消息

```java
for new game";
```

```java
resetAlphabetButtons();
```
重置按钮（重置已移除的变量）

```java
showButtons();
```
显示字母按钮

```java
chosen = false;
```
重置 `chosen`

```java
displayTextwBackground();
```
显示 `msg` 消息

```java
nGuessed = 0;
```
重置 `nGuessed`

```java
wrongs = 0;
```
重置 `wrongs`

```java
}
```
关闭检查游戏胜利的条件块

```java
}
```
关闭 `mousePressed` 函数

```java
String replace(String base, String
```
用于更新 `blanks` 的 `replace` 函数头

```java
sub,int place,int remove){
```
`blanks`

```java
String prior = base.substring(0,place);
```
提取字符串中更改前的前半部分

```java
String after = base.substring(place+remove);
```
提取字符串中更改后的后半部分

```java
return prior+sub+after;
```
构造新字符串

```java
}
```
关闭 `replace` 函数

```java
void advance() {
```
`advance` 函数头

```java
if(wrongs>maxTries) {
```
检查是否失败

```java
background(bgcolor);
```
清除整个窗口

```java
textAlign(LEFT);
```
设置对齐

```java
msg = "You lost! Press any
```
设置 `msg` 消息

```java
key for new game";
```

（*续*）

## 第 9 章 猜词游戏

***表 9-4.***（*续*）

```java
resetAlphabetButtons();
```
重置按钮（重置已移除的变量）

```java
chosen = false;
```
重置 `chosen`

```java
displayTextwBackground();
```
显示 `msg` 消息

```java
nGuessed = 0;
```
重置 `nGuessed`

```java
wrongs = 0;
```
重置 `wrongs`

```java
}
```
关闭判定失败的条件块

```java
else {
```
开始 else 分支

```java
float inter = map(wrongs,0,
```
`inter` 将代表从 0 到 1 的比例

```java
maxTries,0,1);
```

```java
color c = lerpColor(greenC, redC,
```
使用 `inter` 获取中间颜色

```java
inter);
```

```java
fill(c);
```
使用该颜色设置填充

```java
rect(msgstart,200,100, 100, 20);
```
绘制矩形

```java
fill(0);
```
将填充颜色设为黑色

```java
textAlign(LEFT,CENTER);
```
设置对齐

```java
text(str(maxTries-wrongs),
```
显示允许的错误次数

```java
msgstart+40,200+40);
```

```java
}
```
关闭 else 分支

```java
}
```
关闭 `advance` 函数

---

## Button 类

```java
class Button {
```
`Button` 类的头

```java
int cx,cy;
```
水平和垂直位置

```java
int bw, bh, bwsq, bhsq;
```
宽度、高度以及用于 `isOver` 方法的计算值

```java
color col;
```
颜色

```java
String label;
```
存储字母表中的字母

```java
boolean removed;
```
在字母被尝试过后设置为 `true`

（*续*）

## 第 9 章 猜词游戏

***表 9-4.***（*续*）

```java
Button (int x,int y,int bwid, int bht,
```
`Button` 构造函数

```java
color c, String lab) {
```

```java
cx = x;
```
设置对象的 x 位置变量

```java
cy = y;
```
y 位置

```java
bw = bwid;
```
宽度

```java
bh = bht;
```
高度

```java
bwsq = bw*bw;
```
为 `isOver` 方法计算

```java
bhsq = bh*bh;
```
为 `isOver` 方法计算

```java
col = c;
```
设置颜色

```java
label = lab;
```
设置标签

```java
removed = false;
```
`removed` 的初始值

```java
}
```
关闭 `Button` 构造函数

```java
boolean isOver(int x,int y) {
```
`isOver` 方法头

```java
if (removed) return (false);
```
返回 `false`——无法悬停在已移除的按钮上

```java
float disX = cx - x;
```
开始计算
```



