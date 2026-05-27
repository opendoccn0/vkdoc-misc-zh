# password.pl

`use strict;`

`my $password = "foxtrot";`

`print "Enter the password: ";`

`my $guess = <STDIN>;`

`chomp $guess;`

`if ($password eq $guess) {`

`    print "Pass, friend.\n";`

`}`

`if ($password ne $guess) {`

`    die "Go away, imposter!\n";`

`}`

下面是我们安全系统的实际运行情况：

```
$ perl password.pl
Enter the password: abracadabra
Go away, imposter!

$ perl password.pl
Enter the password: foxtrot
Pass, friend.
```

这个程序首先要求用户输入：

```
my $guess = <STDIN>;
```

警告：这是一种极其糟糕的获取密码的方式，因为它会回显到屏幕上，任何看着用户电脑屏幕的人都能读到它。即使你不会使用这样的程序，但如果你确实需要从用户那里获取密码，Perl FAQ 中的 `perlfaq8` 提供了一个更好的方法。输入 `perldoc -q password` 可以找到它。

```
chomp $guess;
```

这条语句从 `$guess` 中移除换行符。我们绝不能忘记从用户数据的末尾删除换行符。在数值比较中我们不需要这样做，因为在转换为数字时，Perl 已经为我们移除了。否则，即使输入了正确的密码，Perl 也会尝试比较 `"foxtrot"` 和 `"foxtrot\n"`，它们永远不会相等。

```
if ($password ne $guess) {
    die "Go away, imposter!\n";
}
```

然后，如果我们拥有的密码与用户的输入不同，就会发送一条粗鲁的消息。

## 其他测试

我们还能执行哪些其他测试？我们可以使用 `defined()` 来测试一个变量是否已定义（即其内容必须是除未定义值以外的其他值）。

```
#!/usr/bin/perl -w
```