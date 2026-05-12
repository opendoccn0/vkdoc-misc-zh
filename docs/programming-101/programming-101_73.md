# 从单词列表中随机选取单词

`random(numWords)]`;

`wlen = secret.length();`

用长度设置 `wlen`

`chosen = true;`

设置 `chosen` 布尔值

`blanks = "";`

开始准备空白

`wrongs = 0;`

初始化 `wrongs`

`nGuessed = 0;`

初始化 `nGuessed`

```
for (int i=0;i<wlen;i++) {
    // 循环设置空白
    blanks = blanks + "_ ";
    // 每个字母对应两个字符
}
```

关闭 `for` 循环

`fill(0);`

将填充设为黑色

`textAlign(LEFT);`

设置对齐方式

`text(blanks,msgstart,100);`

显示空白

关闭“未选中”条件

（*续*）

## 第 9 章 单词猜谜游戏

**表 9-3.** （*续*）

```
else {
    // else 子句——秘密单词已设置
    char letterpicked = key;
    // 设置选取的字母。注意：数据类型为 char
    Boolean found = false;
    // found 变量初始化为 false
    for (int i=0;i<wlen;i++){
        // 遍历秘密单词的循环
        if (secret.charAt(i)==letterpicked) {
            // 如果第 i 个字符等于选取的字母
            found = true;
            // 将 found 设为 true
            blanks = replace(blanks, letterpicked+" ",i*2,2);
            // 修改 blanks
            nGuessed++;
            // 递增 nGuessed
        }
        // 关闭 if 子句
    }
    // 关闭遍历秘密单词中所有字母的循环
    if (found) {
        // 如果字母被找到（可能多次设置）
        fill(bgcolor);
        // 将填充设为背景色
        noStroke();
        // 无描边
        rect(0,60,width,80);
        // 绘制矩形以擦除窗口的该部分
        fill(0);
        // 现在将填充设为黑色
        textAlign(LEFT);
        // 设置对齐方式
        text(blanks,msgstart,100);
        // 显示修改后的 blanks
    }
    // 关闭“if found”条件
    else {
        // 否则，错误猜测
        wrongs++;
        // 未找到则递增 wrongs
        advance();
        // 显示进阶颜色和计数
    }
    // 关闭 else 条件
    if ( (nGuessed>=wlen)&&(checkIfDone()) {
        // 检查是否所有字母都已猜出
        background(bgcolor);
        // 设置背景色
        textAlign(LEFT);
        // 设置对齐方式
        msg = "你赢了！按任意键开始新游戏";
        // 新消息
        chosen = false;
        // 将 chosen 重置为 false
        displayTextwBackground();
        // 显示消息
        nGuessed = 0;
        // 将 nGuessed 重置为 0
        wrongs = 0;
        // 将 wrongs 重置为 0
    }
    // 关闭所有字母均已猜出的条件
}
// 关闭“未选中”条件的 else 块
```

关闭 `keypressed`

```
String replace (String base, String sub, int place, int remove) {
    String prior = base.substring(0,place);
    // 提取插入位置之前的子字符串
    String after = base.substring(place+remove);
    // 提取插入位置之后的子字符串
    return prior+sub+after;
    // 返回新字符串
}
```

关闭 `replace`

```
boolean checkIfDone() {
    // checkifdone 函数头部
    for (int i=0;i<blanks.length();i++) {
        // 遍历 blanks 字符串
        if (blanks.charAt(i)== '_') {
            // 检查是否存在下划线
            return false;
            // 如果找到下划线，返回 false：尚有未完成工作
        }
        // 关闭 if 条件语句
    }
    // 关闭 for 循环
    return true;
    // 返回 true：blanks 字符串中没有下划线
}
```

关闭 `checkifdone`

```
void advance() {
    // advance 函数头部
    if (wrongs>maxTries) {
        // 检查错误猜测是否过多
        background(bgcolor);
        // 设置背景
        textAlign(LEFT);
        // 设置对齐方式
        msg = "你输了！按任意键开始新游戏";
        // 设置消息以表示失败
        chosen = false;
        // 将 chosen 重置为 false
        displayTextwBackground();
        // 显示消息
        nGuessed = 0;
        // 将 nGuessed 重置为 0
        wrongs = 0;
        // 将 wrongs 重置为 0
    }
    // 关闭游戏结束的条件语句
    else {
        // 否则游戏继续
        // 更新显示
        // 创建用于显示错误猜测次数的矩形
        // 颜色在从绿色到红色的范围内
        float inter = map(wrongs,0,maxTries,0,1);
        // inter 将是 0 到 1 之间的比例
        color c = lerpColor(greenC, redC, inter);
        // 使用 inter 获取中间颜色
        fill(c);
        // 用该颜色设置填充
        rect(msgstart,200,100, 100, 20);
        // 绘制矩形
        fill(0); // 设置文本颜色
        // 将填充设为黑色，使数字显示为黑色
        textAlign(LEFT,CENTER);
        // 设置对齐方式
        text(str(maxTries-wrongs), msgstart+40,200+40);
        // 显示允许的错误猜测次数
    }
    // 关闭条件语句
} // 结束 advance
```

关闭 `advance`

## 第 9 章 单词猜谜游戏

表 9-4 展示了带有字母按钮的单词游戏主要代码的程序和描述。我在此处包含了之前展示的 `Button` 类的一个修改版本。



