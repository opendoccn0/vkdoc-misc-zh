# 第 5 章 更多交互

```
boolean first = true;
int point;

void setup() {
  size (600,500);
  textSize(20);
}

void draw() {
}

void mouseClicked() {
  background(100);
  int choice = 1+ int(random(12));
  text("you threw "+str(choice),100,60);
  if (first) {
    switch(choice) {
      case 7: case 11:
        text("you win",100,100);
        break;
      case 2: case 3: case 12:
        text("you lose",100,100);
        break;
      default:
        text("follow up throw. Your point is "+str(choice),
          100,100);
        first = false;
        point = choice;
    }
  }
  else {
    switch(choice) {
      case 7:
        text("you lose",100,400);
        first = true;
        break;
      default:
        if (choice==point) {
          # 第 5 章 更多交互
          text("you win", 100, 400);
          first = true;
        }
    }
  }
}
```



### `break` 语句与 `switch` 语句

`break` 语句意味着控制跳出 `switch` 语句。`break;` 语句的要求使得可以合并 `case` 分支，正如我为 `7` 和 `11` 以及 `2`、`3` 和 `12` 所做的那样。所有其他情况的说明使用标签 `default` 完成。人们很容易想到写 `else`，但在 Processing 中这并不起作用。

正如我之前暗示的，其他一些语言（例如 JavaScript）有不同类型的 `case` 语句。例如，JavaScript 确实允许字符串和变量作为 `case` 的指定值。Visual Basic 和 VB.net 语言允许使用表达式和列表来指定 `case`，因此不需要像 `break;` 这样的语句。

在某些情况下（例如检测箭头键），`switch` 语句比 `if` 语句更适合，所以我鼓励你将 `switch` 语句添加到你所掌握的功能中。

### `millis` 和其他时间函数

用于指示经过时间的函数是 `millis` 函数，它返回自程序启动以来的毫秒数（千分之一秒）。使用此函数，我们可以编写代码来确定程序运行中两个时间点之间的差值。如果要将毫秒转换为秒，只需除以 1,000。

Processing 通过其他函数提供了对内部时钟的访问，包括 `second`、`minute`、`hour`、`day`、`month` 和 `year`。你需要检查返回值的范围。`month` 函数返回 1 到 12 之间的数字；`hour` 函数返回 0 到 23 之间的整数。

