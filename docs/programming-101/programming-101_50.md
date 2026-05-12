# `use last value`

```java
for (int i=0; i<numOfSegs; i++) {
    // 遍历各段
    xpositions[i] = segs[i].sx;  // 存储 x 坐标
    ypositions[i] = segs[i].sy;  // 存储 y 坐标
}
// 关闭 for 循环
```
（*续*）

## 第 5 章 更多交互

***表 5-4.*** （*续*）

```java
int newHeadx = xpositions[0] + dx;   // 确定头部段的新 x 坐标
int newHeady = ypositions[0] + dy;   // 确定头部段的新 y 坐标
segs[0].moveTo(newHeadx, newHeady);  // 将第一段移动到计算出的位置

for (int i=1; i<numOfSegs; i++) {
    // 遍历头部之后的各段
    segs[i].moveTo(xpositions[i-1], ypositions[i-1]);  // 移动到前一位置所占的位置
}
// 关闭循环

for (int i=1; i<(numOfSegs-1); i++) {
    // 遍历各段（最后一段除外），检查头部段是否与任何其他段碰撞
    if (closeEnough(newHeadx, newHeady, xpositions[i], ypositions[i])) {
        endgame("Collision with self.");  // 若碰撞，则调用 endgame，附带相应信息
    }
    // 关闭 if 真分支
}
// 关闭循环

if ((newHeadx < 0) || (newHeadx > (width - unit)) || (newHeady < 0) || (newHeady > (height - unit))) {
    // 检查头部是否越界
    endgame("Out of bounds.");  // 若越界，则调用 endgame，附带相应信息
}

for (int i = foods.size() - 1; i >= 0; i--) {
    // 逆向遍历 foods ArrayList；这一点很重要，因为需要移除元素
    if (closeEnough(newHeadx, newHeady, foods.get(i).fx, foods.get(i).fy)) {
        // 检查是否足够接近
        foods.remove(i);  // 若满足条件，ArrayList 支持移除操作
```
（*续*）

## 第 5 章 更多交互

***表 5-4.*** （*续*）

```java
        growSnake();  // 并让蛇变长
    }
    // 关闭 if 真分支
}
// 关闭循环
}
// 关闭 moveSnake 方法

void growSnake() {
    // growSnake 的函数签名
    int numOfSegs = segs.length;  // 将检查最后两段；需要以此确定蛇的伸长方向
    int lastx = segs[numOfSegs-1].sx;  // 下一元素在 x 或 y 方向上与最后一个元素相同，但这些表达式始终有效；计算最后一段的 x 坐标
    int lasty = segs[numOfSegs-1].sy;  // 计算最后一段的 y 坐标
    int overx = segs[numOfSegs-2].sx;  // 计算倒数第二段的 x 坐标
    int overy = segs[numOfSegs-2].sy;  // 计算倒数第二段的 y 坐标
    int difx = lastx - overx;  // 计算差值
    int dify = lasty - overy;  // 计算差值
    int newx = lastx + difx;   // 利用这些值计算新的 x
    int newy = lasty + dify;   // 利用这些值计算新的 y
    Seg newseg = new Seg(newx, newy);  // 创建新的 Seg 对象
    segs = (Seg[]) append(segs, newseg);  // 追加到 segs（即蛇身）
}
// 关闭 growSnake

boolean closeEnough(int x1, int y1, int x2, int y2) {
    // closeEnough 的函数签名
    return (dist(x1, y1, x2, y2) < margin);  // 返回计算结果
}
// 关闭 closeEnough

class Seg {
    // Seg 类定义的头部
    int sx;  // 水平位置
    int sy;  // 垂直位置
```
（*续*）

## 第 5 章 更多交互

***表 5-4.*** （*续*）

```java
    Seg(int x, int y) {
        // Seg 的构造函数
        sx = x;  // 设置变量
        sy = y;  // 设置变量
    }
    // 关闭构造函数

    void display() {
        // display 的函数签名
        fill(0, 250, 0);  // 设置填充颜色
        rect(sx, sy, unit, unit);  // 绘制矩形
    }
    // 关闭 display 方法

    void moveTo(int nx, int ny) {
        // moveTo 的函数签名；移动到该位置
        sx = nx;  // 设置新的 x 坐标
        sy = ny;  // 设置新的 y 坐标
    }
    // 关闭 moveTo 方法
}
// 关闭 Seg 类

class HeadSeg extends Seg {
    // HeadSeg 的头部，Seg 的子类
    HeadSeg(int x, int y) {
        // HeadSeg 的构造函数
        super(x, y);  // 调用父类构造函数
    }
    // 关闭构造函数

    void display() {
        // HeadSeg 的 display 函数签名；头部段在矩形上方以圆形显示
        fill(0, 250, 0);  // 设置颜色
        rect(sx, sy, unit, unit);  // 绘制矩形
        fill(0, 0, 200);  // 设为蓝色
        ellipse(sx + 0.2*unit, sy + 0.2*unit, 0.60*unit, 0.60*unit);  // 绘制圆形
    }
    // 关闭 display 方法
}
// 关闭 HeadSeg 类定义
```
（*续*）

## 第 5 章 更多交互

***表 5-4.*** （*续*）

```java
class Food {
    // Food 类的头部
    int fx;  // x 坐标
    int fy;  // y 坐标

    Food(int x, int y) {
        // Food 构造函数的头部
        fx = x;  // 设置变量
        fy = y;  // 设置变量
    }
    // 关闭构造函数方法

    void display() {
        // display 方法的头部
```



```java
fill(250,250,0);
```

设置食物颜色

```java
ellipse(fx+.1*unit, fy+.1*unit, .8*unit);
```

绘制圆形

```java
}
```

结束`display`方法

```java
}
```

结束`Food`类

### 图像测试操作概述

在此草图程序中，会呈现一张图片以引发玩家的回应。图 5-6 展示了这张图片，它由我儿子为我生日准备，似乎适合用于图像测试。该图片包含我孙女的多个实例。此示例提供了一种方式，用于介绍访问和修改外部文件的概念，以及正则表达式的简单使用。

![](img/index-181_1.png)

第五章 更多交互

***图 5-6.** 图像测试的开启屏幕*

在指定的时间后，玩家有机会输入回应，如图 5-7 所示。

![](img/index-182_1.png)

第五章 更多交互

***图 5-7.** 图像测试的输入请求*

与贪吃蛇草图中使用方向键按键不同，玩家期望输入文本，逐字看到所输入的内容，然后按回车键提交完整回应。

第五章 更多交互

我的草图程序执行这些任务，然后检查回应中是否包含字符串`10`、`ten`或`Ten`。如果找到其中任何一个，该回应即被标记为正确。已加载一个 CSV 文件，并为该回应添加一个新行。表 5-5 展示了我在工作中某个时间点的表格。注意，有些行在`Correct`列中有`Yes`条目，有些则没有。更新后的 CSV 文件可在`data`子文件夹中使用。

***表 5-5.** 在 Excel 中打开的示例 CSV 文件*

| **Answer** | **Time stamp** | **Correct** |
| :--- | :--- | :--- |
| I see a lot of annikas | 10/8/17 11:42 | |
| 10 annikas in a tree | 10/8/17 11:42 | Yes |
| ten | 10/8/17 11:43 | Yes |
| how did you do this? | 10/8/17 11:43 | |
| a lot of girls | 10/12/17 14:48 | |
| ten girls | 10/12/17 14:48 | Yes |
| girls around a tree | 10/12/17 14:51 | |
| a lot of girls | 10/12/17 14:51 | |
| 10 girls | 10/12/17 14:51 | Yes |
| annika in a tree | 12/3/17 9:15 | |
| there are 10 annikas | 12/13/17 13:25 | Yes |
| a lot of girls | 12/13/17 13:25 | |
| a lot of girls in a tree | 12/13/17 13:26 | |

### 实现图像测试

此草图程序的新特性是处理文本输入以及使用带有 CSV 文件的`Table`数据类型。该草图程序还使用了正则表达式。我不会详细讲解正则表达式，只需说明它们正是检查文本时所需要的工具。

第五章 更多交互

#### 规划

处理文本输入的方法可在 Processing 文档或其他在线资源中找到。我所采用的方法使用了两个字符串：`myText`和`answer`。`myText`变量在每次按键时都会改变。当按下回车键时，`myText`的值会被赋给`answer`。`draw`函数会检查`answer`是否为空。

Processing 提供了`Table`数据类型。可以在 Processing 内部创建`Table`，但我决定使用 Excel 创建一个文件，将其保存为 CSV 文件，并放在`data`文件夹中。草图程序会向该文件添加一行或多行。程序在每次回应后保存文件。

我使用的正则表达式函数是`match`。第一个参数是要检查的字符串，第二个参数保存模式。对于此草图，我设置了一个变量`String correctanswers = "(10)|(ten)|(Ten)";`

当我的代码在`match`中使用此变量时，字符串将被检查是否包含子串`10`、`ten`或`Ten`。

我通常懒得包含重启草图的功能，但这次我决定这么做。用户、测试对象或玩家的操作是点击鼠标。我在`mouseClicked`中编写的回应是让`answer`和`myText`都成为空字符串，并使用`millis`重置`startTime`。请注意，重启的编码可能比这更困难。函数关系如表 5-6 所示。

***表 5-6.** `imageText`的函数表*

| **函数名** | **调用者** | **调用** |
| :--- | :--- | :--- |
| `setup` | | |



