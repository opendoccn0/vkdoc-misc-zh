# 排版后的内容

图 7-10 是 Processing 显示 `FontButton` 类定义的截图。

### 编写“制作贺卡”草图程序

“制作贺卡”草图程序如 `表 7-3` 所示。请记住，你必须包含图 7-10 中展示的 `Button` 和 `FontButton` 代码。你可以回到第 4 章查看 `Button` 类每一行代码的注释。我给出惯常的建议：不要从头读到尾。请使用表 7-2 中展示的函数关系来指导你。

## 第 7 章 使用文件制作节日贺卡

`表 7-3`.“制作贺卡”草图程序

```
import java.io.File;
```

从 `java.io` 库中引入一个类 `File`

```
import processing.sound.*;
```

引入 `processing.sound` 库中的所有类

```
SoundFile shutter;
```

将用于存放声音剪辑

```
PImage original;
```

用于存放图像

```
float imgw;
```

图像的宽度

```
float imgh;
```

图像的高度

```
float aspect;
```

计算宽高比

```
String[] fontList;
```

字体列表

```
String[] myListOfFontNames = new String[3];
```

随机选取的三个字体的名称列表

```
PFont chosenFont;
```

用于当前字体

```
FontButton[] fontButtons = new FontButton[3];
```

用于三个按钮

```
Boolean fontButtonsBuilt = false;
```

将指示操作阶段

```
String prompt = "Your message: ";
```

用于输入消息文本

```
String myText = "";
```

用于输入文本

```
String answer = "";
```

用于输入文本

```
String message = "";
```

保存完整的、已输入的文本

```
PFont firstFont;
```

设置为 Arial 字体，用于初始指令

```
Boolean okay = false;
```

当选择了图像文件且图像加载完毕后，将被设为 true

```
void setup() {
```

`setup()` 函数的头部

```
size(900,800);
```

设置窗口尺寸

```
shutter = new SoundFile(this, "camera-shutter-click-01.wav");
```

加载声音

```
firstFont = createFont("Arial-Black", 30);
```

创建字体

```
textFont(firstFont);
```

为指令设置字体

```
fill(0);
```

将文本颜色设置为黑色

```
text("Make a card by choosing a picture, then a font, then a message.\n Click down arrow to take a snap. Reload to try again.", 10, 50);
```

显示指令；`\n` 用于强制换行

```
fontList = PFont.list();
```

读取本地计算机上所有字体的名称

```
selectInput("Select an image", "imageChosen");
```

调用线程让用户查找文件；将 `imageChosen` 设置为回调函数

```
}
```

关闭 `setup()`

```
void buildFontButtons() {
```

`buildFontButtons()` 函数的头部

```
for (int i = 0; i < 3; i++) {
```

循环以设置三个按钮

```
int ch = int(random(0, fontList.length));
```

进行随机选择

```
PFont ft = createFont(fontList[ch], 25);
```

创建字体

```
myListOfFontNames[i] = fontList[ch];
```

存储字体名称

```
fontButtons[i] = new FontButton(260, 500 + i * 60, 400, 50, color(200, 0, 100), fontList[ch], ft);
```

通过调用构造函数创建按钮并存储到数组中

```
fontButtons[i].display();
```

显示刚刚创建的按钮

```
}
```

关闭 for 循环

```
}
```

关闭 `buildFontButtons()`

```
void draw() {
```

`draw()` 函数的头部

```
if (okay) {
```

初始为 false，在 `imageChosen` 中被设为 true

```
if (original != null) {
```

额外检查以确认文件确实存在

```
background(200);
```

清除窗口

```
image(original, 10, 10, imgw, imgh);
```

显示图像

```
if (!fontButtonsBuilt) {
```

现在检查字体按钮是否已构建

```
buildFontButtons();
```

构建字体按钮

```
fontButtonsBuilt = true;
```

将布尔值设为 true

```
noLoop();
```

停止循环

```
}
```

关闭字体按钮是否需要构建的 if 块

```
else {
```

否则（字体按钮已构建，继续进行以获取消息文本）

```
text(prompt + myText, 100, imgh + 100);
```

显示提示信息以及已输入的内容

```
if (answer.length() > 0) {
```

如果设置了 answer（在 `getTextInput` 中完成）

```
message = answer;
```

设置消息

```
displayAll();
```

显示图像和消息

```
}
```

关闭 if 块

```
}
```

关闭 else 块

```
}
```

关闭 `original != null` 的 if 块

```
}
```

关闭 `okay` 的 if 块

```
}
```

关闭 `draw()`

```
void displayAll() {
```

`displayAll()` 函数的头部

```
background(200);
```

清除窗口

```
image(original, 10, 10, imgw, imgh);
```

绘制图像

```
text(message, 30, imgh + 50);
```

显示消息

```
noLoop();
```

停止循环

```
}
```

关闭 `displayAll()`