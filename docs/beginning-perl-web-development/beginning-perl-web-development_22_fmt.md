# guessnum1.pl

```perl
use strict;
my $target = 12;
print "Guess my number!\n";
print "Enter your guess: ";
my $guess = <STDIN>;
if ($target == $guess) {
    print "That's it! You guessed correctly!\n";
    exit;
}
if ($guess > $target) {
    print "Your number is more than my number\n";
    exit;
}
if ($guess < $target) {
    print "Your number is less than my number\n";
    exit;
}
```

让我们来尝试几次：

```bash
$ perl guessnum1.pl
Guess my number!
Enter your guess: 3
Your number is less than my number

$ perl guessnum1.pl
Guess my number!
Enter your guess: 15
Your number is more than my number

$ perl guessnum1.pl
Guess my number!
Enter your guess: 12
That's it! You guessed correctly!
```

在这个程序中，我们首先设置了一个秘密数字。好吧，目前它并不怎么秘密，因为它就写在源代码里，但我们以后可以改进。之后，我们从用户那里获取一个数字：

```perl
my $guess = <STDIN>;
```

然后，我们使用刚才学到的数值运算符进行三种类型的比较。我们再次使用了 `if` 语句的基本模式：`if ( condition ) { action }`。

```perl
if ($target == $guess) {
    print "That's it! You guessed correctly!\n";
    exit;
}
```

由于三个测试中只有一个可能为真——用户猜的数字不可能既小于我们的数字又等于它——因此在一个测试成功后，我们不妨停止程序。`exit()` 函数告诉 Perl 完全停止运行程序。

### 比较字符串

当比较字符串时，我们使用一组不同的运算符，如表 A-3 所示。

`表 A-3. 字符串比较运算符`

| 运算符        | 描述                            |
| ------------- | ------------------------------- |
| `$x gt $y`    | `$x` 作为字符串大于 `$y`。       |
| `$x lt $y`    | `$x` 作为字符串小于 `$y`。       |
| `$x ge $y`    | `$x` 作为字符串大于等于 `$y`。    |
| `$x le $y`    | `$x` 作为字符串小于等于 `$y`。    |
| `$x eq $y`    | `$x` 与 `$y` 相同。             |
| `$x ne $y`    | `$x` 与 `$y` 不相同。           |

这是一个非常简单的测试用户是否知道密码的程序。（注意：不要在这个程序中使用真正的密码，因为用户可以直接阅读源代码找到它！）

```perl
#!/usr/bin/perl -w
```