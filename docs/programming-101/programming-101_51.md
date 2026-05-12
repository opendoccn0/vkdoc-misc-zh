# 底层 Java 程序

## `draw`

底层 Java 程序

## `storeAnswer`

## `keyPressed`

底层 Java 程序

## `storeAnswer`

## `draw`

## `mouseClicked`

底层 Java 程序

## 程序

图像测试草图包含几个全局变量，如表 5-7 中代码所示。这些变量对于函数之间的通信至关重要。

### 第 5 章 更多交互

**表 5-7.** 图像测试草图的代码

```
Table results;
```
将保存表格

```
PImage picture;
```
将保存图像

```
int startTime;
```
在 `setup()` 或 `mouseClicked()` 中设置

```
int duration = 4*1000;
```
图像显示时间

```
float pictureWidth;
```
用于计算宽高比

```
float pictureHeight;
```
用于计算宽高比

```
float setHeight = 900;
```
设置图像高度

```
float computedWidth;
```
根据 `setHeight` 和宽高比计算得出

```
float aspectWoverH;
```
计算得出

```
String prompt="What did you see? ";
```
给玩家的提示

```
String myText = "";
```
在 `keyPressed()` 中追加内容

```
String answer = "";
```
在按下回车键时设置

```
String correctanswers = "(10)|(ten)|(Ten)";
```
正则表达式

```
void setup() {
```
`setup()` 函数的头部

```
  picture = loadImage("AnnikasInTree.jpg");
```
载入图像

```
  pictureWidth = picture.width;
```
设置 `pictureWidth`

```
  pictureHeight = picture.height;
```
设置 `pictureHeight`

```
  aspectWoverH = pictureWidth/pictureHeight;
```
计算宽高比

```
  computedWidth = setHeight * aspectWoverH;
```
计算 `computedWidth`

```
  results = loadTable("results.csv","header");
```
从数据文件夹中的 CSV 文件读取表格；`"header"` 表示存在标题行

```
  size(1000,1000);
```
设置窗口尺寸

```
  startTime = millis();
```
配合当前时间和 `duration` 使用

```
  textSize(20);
```
设置 `textSize()`

```
}
```

### `void draw()` {

`draw()` 函数的头部

```
  background(0);
```
清除屏幕

```
  if ((millis()-startTime) < duration) {
```
如果仍在持续时间之内

```
    image(picture,10,10,computedWidth,setHeight);
```
以计算出的尺寸显示图像

```
  }
```
结束 `if`

```
  else {
```
否则

```
    text(prompt + myText,100,100);
```
提示输入回应

```
    if (answer.length()>0) {
```
`keyPressed()` 在 `myText` 中构建输入，在按下回车键后存入 `answer`，因此如果答案不为空

```
      storeAnswer();
```
将答案作为新行存入 `results` 表格

```
      noLoop();
```
停止循环，直到 `mouseClicked()` 重启流程

```
    }
```
结束 if 答案不为空的判断

```
  }
```
结束 else

```
}
```
结束 `draw()`

### `void keyPressed()` {

接收键盘输入

```
  if (keyCode == BACKSPACE) {
```
如果按下退格键

```
    if (myText.length() > 0 ) {
```
如果已有输入内容

```
      myText = myText.substring(0, myText.length()-1);
```
移除最后一个字符

```
    }
  } else if (keyCode == DELETE) {
```
如果按下删除键

```
    myText = "";
```
将 `myText` 重置为空

```
  } else if (keyCode == ENTER) {
```
如果按下回车键

```
    answer = myText;
```
将 `answer` 设置为 `myText`

```
  } else if (keyCode != SHIFT && keyCode != CONTROL && keyCode != ALT) {
```
检查这三个特殊键

```
    myText = myText + str(key);
```
将键值追加到 `myText`

```
  }
```
结束对除特殊键之外按键的判断

```
}
```
结束 `keyPressed()`

### `void storeAnswer()` {

将答案连同时间戳作为新行存入表格

```
  String check = "";
```
将 `check` 设置为空字符串

```
  String ts = month()+"/"+day()+"/"+year()+" "+hour()+":"+minute()+":"+second();
```
创建我称之为时间戳的内容

```
  TableRow newRow = results.addRow();
```
添加新行，设置两个或三个值

```
  newRow.setString("Time Stamp",ts);
```
在时间戳列写入条目

```
  newRow.setString("Answer",answer);
```
在答案列写入条目

```
  if (match(answer,correctanswers) !=null) {
```
如果匹配成功

```
    newRow.setString("Correct","Yes");
```
在正确列写入条目

```
    check = " Correct! ";
```
准备提示消息

```
  }
```
结束 if 匹配的判断

```
  saveTable(results,"data/results.csv");
```
保存表格

```
  background(0);
```
清除屏幕

```
  text(check+"Click on screen to play again",200,200);
```
输出消息

```
}
```
结束 `storeAnswer()`

### `void mouseClicked()` {

`mouseClicked()` 函数的头部，通过将 `startTime` 设置为当前时间并重启循环来重新开始游戏

```
  myText="";
```
重置 `myText`

```
  answer="";
```
重置 `answer`

```
  startTime = millis();
```
将 `startTime` 设置为当前时间

```
  loop();
```
重启循环；`draw()` 将被调用

```
}
```



