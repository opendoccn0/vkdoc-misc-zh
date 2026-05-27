# Perl 循环结构详解

## `while2.pl`

```perl
use strict;
while (<STDIN>) {
    print "You entered: ";
    print;
}
```

以下是在 Unix 中运行此程序的示例：

```
$ perl while2.pl hello
You entered: hello world
You entered: world good
You entered: good bye
You entered: bye ^D
$
```

`$_` 变量是一个非常有用的变量——它是许多不同函数的默认参数。一个例子是 `chomp()` 函数。语句 `chomp $_;` 可以写成 `chomp;`。许多 Perl 程序员发现像这样编写循环既方便又易读：

```perl
while ($line = <STDIN>) {
    chomp $line;
    ...
}
```

利用 `$_` 的默认特性：

```perl
while (<STDIN>) {
    chomp;
    ...
}
```

是否编写代码来利用 `$_` 的神奇特性由您自己决定，但我们建议您多加练习，以便能够阅读其他人编写的使用了 `$_` 的代码。

### 无限循环

重要但显而易见的一点是，我们在循环内部改变了测试条件。如果我们的条件始终为真，那我们就得到了一个无限循环。让我们删除这两个语句中的第二个：

```perl
#!/usr/bin/perl -w

# while3.pl
use strict;
my $countdown = 5;
while ($countdown > 0) {
    print "Counting down: $countdown\n";
}
```

`$countdown` 从未改变。它将一直是 5，而我们希望 5 始终大于 0。因此，这个程序会一直打印其信息，直到您按住 `Ctrl+C` 中断它。希望您能理解为什么需要确保在循环中所做的操作会影响您的条件。

如果我们确实需要无限循环，有一个相当标准的做法。只需将一个真值（通常是 1）作为条件：

```perl
while (1) {
    print "Bored yet?\n";
}
```

当然，反过来就是在循环声明中使用 `while (0)`，但什么都不会发生，因为该条件在循环中的任何命令执行之前就被测试了。说实话，这有点傻。

### `until` 循环

`if` 的反义词是 `unless`，而 `while` 的反义词是 `until`。它完全等同于 `while (not condition) { ... }`。使用前面 `while1.pl` 程序中的条件：

```perl
while ($countdown > 0) {
```

它的逻辑否定形式是：

```perl
until ($countdown <= 0) {
```

因此，我们可以将 `while1.pl` 写成：

```perl
#!/usr/bin/perl -w

# until.pl
use strict;
my $countdown = 5;
until ($countdown <= 0) {
    print "Counting down: $countdown\n";
    $countdown--;
}
```

以下是它的输出：

```
$ perl until.pl
Counting down: 5
Counting down: 4
Counting down: 3
Counting down: 2
Counting down: 1
$
```

### `for` 循环

Perl 有一个 `for` 循环，类似于 C/C++/Java 中的循环。其语法是：

```perl
for (init_expr; test_expr; step_expr) {
    action
}
```

`init_expr` 首先执行，且只执行一次。然后测试 `test_expr` 的真假。如果为真，则执行动作，然后执行 `step_expr`。接着再次测试 `test_expr` 的真假，依此类推。

`for` 循环最常见的用途是作为编写可能类似以下 `while` 循环的替代方式：

```perl
$i = 1;
while ($i <= 5) {
    # 做一些重要的事情
    $i++;
}
```

这可以用 `for` 循环写成如下形式：

```perl
for ($i = 1; $i <= 5; $i++) {
    # 做一些重要的事情
}
```

### `foreach` 循环

Perl 还有另一个名为 `foreach` 的循环。它用于遍历列表和数组。数组在《Perl 入门》中有详细讨论，但由于我们已经见过列表的示例，我们可以看看 `foreach` 循环处理数字列表的情况：

```perl
#!/usr/bin/perl -w

# foreach.pl
use strict;
my $number;
foreach $number (1 .. 10) {
    print "the number is: $number\n";
}
```

`foreach` 循环为列表中的每个数字执行循环体（本例中是 `print()` 函数）。`$number` 被称为循环控制变量，它依次取列表中的值。回想一下，`(1 .. 10)` 是 `(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)` 的简写。这段代码产生如下结果：

```
$ perl foreach.pl
the number is: 1
the number is: 2
the number is: 3
the number is: 4
the number is: 5
the number is: 6
the number is: 7
the number is: 8
the number is: 9
the number is: 10
$
```

关于关键字 `for` 和 `foreach` 的说明：它们是同义词。换句话说，我们可以写 `foreach ($i = 1; $i <= 10; $i++) { .. }` 和 `for $number (1..10) { .. }`。`foreach` 很少用来替代 `for`，但 `for` 经常用来替代 `foreach`。为了尽量减少混淆，当我们使用 `foreach` 循环时，我们会明确拼写出 `foreach`。

### `do .. while` 和 `do .. until`

当我们对循环进行分类时，我们将不定循环分为至少执行一次的和可能执行零次的。到目前为止我们看到的 `while` 循环首先测试条件，因此如果第一次条件不成立，循环的“主体”就永远不会被执行。

还有其他两种编写循环的方法可以确保主体至少执行一次：

```perl
do { action } while ( condition );
do { action } until ( condition );
```

现在我们在块之后进行测试。这相当于将我们流程图中的菱形从顶部移到底部。这是一个示例：

```perl
#!/usr/bin/perl -w

# dowhiledountil.pl
use strict;
my $i = 1;
print "starting do...while:\n";
do {
    print " the value of \$i: $i\n";
    $i++;
} while ($i < 6);
$i = 1;
print "starting do...until\n";
do {
    print " the value of \$i: $i\n";
    $i++;
} until ($i >= 6);
```

执行此程序会产生以下输出：

```
$ perl dowhiledountil.pl
starting do...while:
the value of $i: 1
the value of $i: 2
the value of $i: 3
the value of $i: 4
the value of $i: 5
starting do...until
the value of $i: 1
the value of $i: 2
the value of $i: 3
the value of $i: 4
the value of $i: 5
$
```

`do..while` 和 `do..until` 循环的重要性在于循环体始终至少执行一次。

### 表达式修饰符

和之前一样，您可以将 `while` 用作语句修饰符。遵循 `if` 的模式，以下是 `while` 的用法：

```perl
while ( condition ) { statement }
```

变成：

```perl
statement while condition;
```

类似地，`statement until condition;` 变成：

```perl
statement until condition;
```

因此，这个循环：

```perl
while (<STDIN>) {
    print "You entered: $_";
}
```

可以写成：

```perl
print "You entered: $_" while <STDIN>;
```

### 循环控制结构

Perl 提供了控制循环流程的结构。它们允许我们跳出循环、进入循环的下一次迭代或重新执行循环。我们从跳出循环开始。

#### 跳出循环

在循环体中使用 `last` 会使 Perl 立即退出，或者说“跳出”该循环。循环中剩余的语句不会被执行，并且程序会直接到达循环结束处。以下是一个示例程序，当用户输入文本 `done` 时跳出循环：

```perl
#!/usr/bin/perl -w

# last1.pl
use strict;
while (<STDIN>) {
    if ($_ eq "done\n") {
        last;
    }
    print "You entered: $_";
}
print "All done!\n";
```

```
$ perl last1.pl
Songs
You entered: Songs
from
You entered: from
the
You entered: the
Wood
You entered: Wood
done
All done!
$
```

您可以在任何循环结构（`while`、`until`、`for` 和 `foreach`）中使用 `last`。但是，`last` 不能用于 `do { } while` 或 `do { } until` 循环。

请注意，`last1.pl` 本可以使用表达式修饰符来编写。可以说，这种代码可读性稍好一些：

```perl
#!/usr/bin/perl -w

# last2.pl
use strict;
while (<STDIN>) {
    last if $_ eq "done\n";
    print "You entered: $_";
}
print "All done!\n";
```

#### 继续下一次

如果您想跳过主体中剩余的处理，但又不想退出循环，可以使用 `next` 来通过测试表达式立即执行循环的下一次迭代。以下是一个程序示例，它读取用户输入，如果输入行不为空，则打印该行。如果行为空，则立即返回读取下一行：

```perl
#!/usr/bin/perl -w
```