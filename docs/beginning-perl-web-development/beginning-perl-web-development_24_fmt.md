# `defined.pl`

```perl
use strict;
my ($a, $b); $b = 10; if (defined $a) {
print "\$a 有值。\n";
}
if (defined $b) {
print "\$b 有值。\n";
}
```

毫不意外，我们得到的结果是这样的：

```
$ perl defined.pl
$b 有值。
$
```

你可以利用这个特性来避免在尝试使用没有值的变量时出现的警告。如果我们试图写`if ($a == $b)`，Perl 会报`Use of uninitialized value in numeric eq (==)`。

这样我们就掌握了基本的比较。别忘了，有些函数在成功时会返回**真值**，失败时返回**假值**。你经常需要检查某个操作（尤其是与操作系统相关的操作）的返回值是真还是假。

## 逻辑运算符

前面我们还看到，可以通过使用逻辑运算符将多个测试条件合并为一个。表 A-4 对此进行了总结。

### 表 A-4. 逻辑运算符

| 运算符 | 说明 |
|----------|-------------|
| `$x and $y` | 如果 `$x` 和 `$y` 都为真，则结果为真 |
| `$x && $y` | |
| `$x or $y` | 如果 `$x` 或 `$y` 中任意一个为真，或两者都为真，则结果为真 |
| `$x \|\| $y` | |
| `not $x` | 如果 `$x` 不为真，则结果为真 |
| `! $x` | |

运算符`AND`、`OR`和`NOT`通常替代`&&`、`||`和`!`使用，主要是因为它们更具可读性。毕竟，`NOT`运算符就是“不”的意思。别忘了两者在优先级上存在差异——`AND`、`OR`和`NOT`的优先级都低于它们的符号表示。

## 多重选择：`if`…`else`

试想以下两个`if`语句：

```perl
if ($password eq $guess) {
print "通过，朋友。\n";
}
if ($password ne $guess) {
die "走开，冒牌货！\n";
}
```

我们知道，如果第一个测试条件为真，那么第二个测试条件就不会为真——我们问的是完全相反的问题：它们相同吗？它们不相同吗？在这种情况下，进行两次测试似乎有些浪费。如果能这样说就好了：“如果字符串相同，则执行这个操作。否则，执行那个操作。”事实上我们完全可以做到这一点，尽管关键字不是“otherwise”而是`else`：

```perl
if ($password eq $guess) {
print "通过，朋友。\n";
} else {
die "走开，冒牌货！\n";
}
```

这就是`if ( 条件 ) { 动作 } else { 替代动作 }`。与`if`语句一样，`else`部分也必须使用大括号。

## 更多选择：`if`…`elsif`…`else`

生活中的有些事情并非非黑即白。在某些情况下，我们需要测试多个条件。当面对几个相关的可能性时，我们想问诸如这样的问题：“这是真的吗？如果不是，那么那个是真的吗？如果那个也不对，另一个呢？”请注意，这与提出三个独立的问题截然不同；是否提出第二个问题取决于第一个问题是否为真。

在 Perl 中，我们可以很轻松地写出类似这样的代码：

```perl
if ( condition1 ) {
action1
} else {
if ( condition2 ) {
action2
} else {
if ( condition3 ) {
action3
} else {
action4
}
}
}
```

你可能同意，这看起来相当凌乱。为了让代码更美观，我们可以将`else`和下一个`if`合并成一个单词`elsif`。下面就是上述代码用这种方式改写后的样子：

```perl
if ( condition1) {
action1
} elsif ( condition2 ) {
action2
} elsif ( condition3 ) {
action3
} else {
action4
}
```

整洁多了！末尾没有一堆乱七八糟的关闭大括号，而且我们测试的内容以及测试时机也一目了然。

让我们看一个例子。我们大多数人如果下雨就不会出门，但下雪时我们总会出去散步。如果温度低于 18 摄氏度，我们也不会出门。否则，除非工作太多，我们很可能会出去。我们想不想去散步呢？

```perl
#!/usr/bin/perl -w

# walking.pl
use strict;

print "外面的天气怎么样？ ";
chomp(my $weather = <STDIN>);
print "温度是多少度？ ";
chomp(my $temperature = <STDIN>);
print "还剩多少封邮件要回复？ ";
chomp(my $work = <STDIN>);

if ($weather eq "snowing") {
print "下雪了，我们出去吧！\n";
} elsif ($weather eq "raining") {
print "不行，抱歉，下雨了所以我要待在家里。\n";
} elsif ($temperature < 18) {
print "对我来说太冷了！\n";
} elsif ($work > 30) {
print "抱歉——实在太忙了。\n";
} else {
print "嗯，为什么不呢？\n";
}
```

假设外面温度是 20 度，我们有 27 封邮件要回复，而且外面是阴天：

```
$ perl walking.pl
外面的天气怎么样？ cloudy
温度是多少度？ 20
还剩多少封邮件要回复？ 27
嗯，为什么不呢？$
```

看起来我们最终还是可以去散个步。

这个有点傻气的小程序的关键在于，一旦它收集了所需的信息，它就会运行一系列测试，每个测试都可能使其结束。首先，我们检查是否下雪：

```perl
if ($weather eq "snowing") {
print "下雪了，我们出去吧！\n";
```

如果是，那么我们就打印消息并——这是重要部分——不再进行后续测试。如果不是，则我们继续下一个测试：

```perl
} elsif ($weather eq "raining") {
print "不行，抱歉，下雨了所以我要待在家里。\n";
```

同样，如果这个测试为真，我们就停止测试；否则，继续。最后，如果所有测试都不为真，我们就执行`else`部分：

```perl
} else {
print "嗯，为什么不呢？\n";
}
```

请记住，这与使用四个独立的`if`语句截然不同。这些测试条件有重叠，因此多个条件有可能同时为真。例如，如果下雪并且我们有超过 30 封邮件要回复，我们会得到两个相互矛盾的回答。`elsif`测试应该理解为“那么，如果……呢？”

另一个使用`if`/`elsif`/`else`的例子是我们之前看到的程序`guessnum1.pl`。那个程序中的判断是通过三个`if`语句实现的：

```perl
if ($target == $guess) {
print "猜对了！你猜对了！\n";
exit;
}
if ($guess > $target) {
print "你的数字比我的大\n";
exit;
}
if ($guess < $target){
print "你的数字比我的小\n";
exit;
}
```

注意，在每个`if`语句中我们都执行了`exit()`函数，因为如果条件为真，就没有必要检查后续的任何条件。与其在每个`if`块中使用`exit()`函数，不如像`guessnum2.pl`所示那样，用`if`/`elsif`/`else`来编写会更好：

```perl
#!/usr/bin/perl -w
```