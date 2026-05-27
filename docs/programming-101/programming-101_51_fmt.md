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

# 程序

图像测试草图包含几个全局变量，如表 5-7 中代码所示。这些变量对于函数之间的通信至关重要。

## 第 5 章 更多交互

**表 5-7.** 图像测试草图的代码

```java
Table results;
```
将保存表格

```java
PImage picture;
```
将保存图像

```java
int startTime;
```
在`setup()`或`mouseClicked()`中设置

```java
int duration = 4*1000;
```
图像显示时间

```java
float pictureWidth;
```
用于计算宽高比

```java
float pictureHeight;
```
用于计算宽高比

```java
float setHeight = 900;
```
设置图像高度

```java
float computedWidth;
```
根据`setHeight`和宽高比计算得出

```java
float aspectWoverH;
```
计算得出

```java
String prompt="What did you see? ";
```
给玩家的提示

```java
String myText = "";
```
在`keyPressed()`中追加内容

```java
String answer = "";
```
在按下回车键时设置

```java
String correctanswers = "(10)|(ten)|(Ten)";
```
正则表达式

### `void setup()` {
`setup()`函数的头部

```java
  picture = loadImage("AnnikasInTree.jpg");
```
载入图像

```java
  pictureWidth = picture.width;
```
设置`pictureWidth`

```java
  pictureHeight = picture.height;
```
设置`pictureHeight`

```java
  aspectWoverH = pictureWidth/pictureHeight;
```
计算宽高比

```java
  computedWidth = setHeight * aspectWoverH;
```
计算`computedWidth`

```java
  results = loadTable("results.csv","header");
```
从数据文件夹中的 CSV 文件读取表格；`"header"`表示存在标题行

```java
  size(1000,1000);
```
设置窗口尺寸

```java
  startTime = millis();
```
配合当前时间和`duration`使用

```java
  textSize(20);
```
设置`textSize()`
```

### `void draw()` {
`draw()`函数的头部

```java
  background(0);
```
清除屏幕

```java
  if ((millis()-startTime) < duration) {
```
如果仍在持续时间之内

```java
    image(picture,10,10,computedWidth,setHeight);
```
以计算出的尺寸显示图像

```java
  }
```
结束`if`

```java
  else {
```
否则

```java
    text(prompt + myText,100,100);
```
提示输入回应

```java
    if (answer.length()>0) {
```
`keyPressed()`在`myText`中构建输入，在按下回车键后存入`answer`，因此如果答案不为空

```java
      storeAnswer();
```
将答案作为新行存入`results`表格

```java
      noLoop();
```
停止循环，直到`mouseClicked()`重启流程

```java
    }
```
结束 if 答案不为空的判断

```java
  }
```
结束 else

```java
}
```
结束`draw()`

### `void keyPressed()` {
接收键盘输入

```java
  if (keyCode == BACKSPACE) {
```
如果按下退格键

```java
    if (myText.length() > 0 ) {
```
如果已有输入内容

```java
      myText = myText.substring(0, myText.length()-1);
```
移除最后一个字符

```java
    }
  } else if (keyCode == DELETE) {
```
如果按下删除键

```java
    myText = "";
```
将`myText`重置为空

```java
  } else if (keyCode == ENTER) {
```
如果按下回车键

```java
    answer = myText;
```
将`answer`设置为`myText`

```java
  } else if (keyCode != SHIFT && keyCode != CONTROL && keyCode != ALT) {
```
检查这三个特殊键

```java
    myText = myText + str(key);
```
将键值追加到`myText`

```java
  }
```
结束对除特殊键之外按键的判断

```java
}
```
结束`keyPressed()`

### `void storeAnswer()` {
将答案连同时间戳作为新行存入表格

```java
  String check = "";
```
将`check`设置为空字符串

```java
  String ts = month()+"/"+day()+"/"+year()+" "+hour()+":"+minute()+":"+second();
```
创建我称之为时间戳的内容

```java
  TableRow newRow = results.addRow();
```
添加新行，设置两个或三个值

```java
  newRow.setString("Time Stamp",ts);
```
在时间戳列写入条目

```java
  newRow.setString("Answer",answer);
```
在答案列写入条目

```java
  if (match(answer,correctanswers) !=null) {
```
如果匹配成功

```java
    newRow.setString("Correct","Yes");
```
在正确列写入条目

```java
    check = " Correct! ";
```
准备提示消息

```java
  }
```
结束 if 匹配的判断

```java
  saveTable(results,"data/results.csv");
```
保存表格

```java
  background(0);
```
清除屏幕

```java
  text(check+"Click on screen to play again",200,200);
```
输出消息

```java
}
```
结束`storeAnswer()`

### `void mouseClicked()` {
`mouseClicked()`函数的头部，通过将`startTime`设置为当前时间并重启循环来重新开始游戏

```java
  myText="";
```
重置`myText`

```java
  answer="";
```
重置`answer`

```java
  startTime = millis();
```
将`startTime`设置为当前时间

```java
  loop();
```
重启循环；`draw()`将被调用

```java
}
```