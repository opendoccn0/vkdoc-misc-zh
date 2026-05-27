# Java 程序

`advance`, `replace`, `displayTextwBackground`, `replace`, `keyPressed`, `advance`, `keyPressed`, `displayTextwBackground`, `displayTextwBackground`, `draw`, `keyPressed`, `advance`

使用字母按钮的单词游戏函数表如表 9-2 所示。你会发现几个函数只在一个地方被调用。此处，`keyPressed` 用于启动应用程序。`mousePressed` 函数在游戏进行期间完成主要工作。

**表 9-2.** 带按钮的单词游戏函数表

| **函数** | **被调用者** | **调用者** |
| :--- | :--- | :--- |
| `setup` | Java 程序 | `draw` |
| `draw` | Java 程序 | `displayTextwBackground`, `keyPressed` |
| `keyPressed` | Java 程序 | `advance`, `showButtons`, `keyPressed` |
| `mousePressed` | Java 程序 | `whichLetter`, `replace`, `advance`, `resetAlphabetButtons`, `showButtons`, `drawTextwBackground` |
| `replace` | `mousePressed` | |
| `advance` | `mousePressed` | `resetAlphabetButtons`, `displayTextwBackground` |
| `setupAlphabetButtons` | `setup` | `Button` |
| `resetAlphabetButtons` | `mousePressed`, `advance` | 直接修改 `removed` |

*(续)*

## 第 9 章 单词猜谜游戏

**表 9-2.** (续)

| **函数** | **被调用者** | **调用者** |
| :--- | :--- | :--- |
| `showButtons` | `keyPressed`, `mousePressed` | `Button.display` |
| `whichLetter` | `mousePressed` | `Button.isOver` |
| `Button` | `setupAlphabetButtons` | |
| `isOver` | `whichLetter` | |
| `display` | `showButtons` | |
| `displayTextwBackground` | `draw`, `mousePressed`, `advance`, `keyPressed` | |

## 编写单词游戏草图

这两个草图本质上是相同的，主要区别在于字母按钮的处理方式。然而，技术审阅人员向我指出了一个问题。按钮版游戏不允许玩家对同一个字母猜测多次，而键盘版则允许。我最初的实现可能会被狡猾的玩家欺骗，他们会反复选择同一个正确的字母。键盘版需要额外的检查来确定玩家是否真的猜出了所有字母。

使用键盘的单词游戏代码如表 9-3 所示。代码很长，但正如我之前所写的，不要从头读到尾。请使用函数表并检查单独的代码行。

**表 9-3.** 使用键盘的单词游戏程序

```java
String[] wordlist;           // 将存放所有单词
Table words;                 // 用于加载单词的表
int numWords;                // 设置为单词数量
Boolean chosen = false;      // 当选出秘密单词时改变
String secret;               // 当前秘密单词
String blanks = "";          // 将存放空白和已猜中的字母
int wlen;                    // 秘密单词的长度
int wrongs;                  // 错误猜测次数
int nGuessed;                // 猜测次数
String msg = "Press any key to start";  // 起始消息
color bgcolor = 200;         // 背景颜色
int msgstart = 50;           // 消息的水平起始位置
int maxTries = 7;            // 允许的错误次数。在第 8 次尝试时仍可能获胜
color greenC = color(0,255,0);  // 绿色
color redC = color(255,0,0);    // 红色

void setup() {               // setup 函数头部
  size(1050,800);            // 设置窗口尺寸
  textSize(30);              // 设置文本大小
  words = loadTable("words.csv");  // 导入单词文件
  numWords = words.getRowCount();  // 设置单词数量
  wordlist = new String[numWords]; // 创建合适大小的数组
  for (int i = 0; i < numWords; i++) {  // For 循环填充数组
    wordlist[i] = words.getString(i,0); // 从表中提取单词
  }                          // 关闭 for 循环
  background(bgcolor);       // 设置窗口颜色
}                            // 关闭 setup

void draw() {                // draw 函数头部
  if (!chosen) {             // 如果未选择秘密单词
    displayTextwBackground(); // 显示消息
  }                          // 关闭 if
}                            // 关闭 draw

void displayTextwBackground() {  // displayTextwBackground 函数头部
  fill(bgcolor);                 // 准备绘制不可见矩形
  noStroke();                    // 无描边
  rect(0,0,width,60);           // 绘制矩形以置于消息下方
  fill(0);                       // 设置文本颜色为黑色
  text(msg,msgstart,30);         // 显示文本
}                                // 关闭 displayTextwBackground

void keyPressed() {               // keyPressed 函数头部
  if (!chosen) {                  // 没有选中的单词
    msg = "Press a letter key to try that letter";  // 设置消息
    displayTextwBackground();     // 在不可见矩形上方显示文本
    secret = wordlist[int
```