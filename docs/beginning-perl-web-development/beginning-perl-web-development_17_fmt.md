# Perl中的布尔运算符与字符串运算符

## 布尔运算符

### 数值比较

```perl
print "Is two equal to four? ", 2 == 4, "\n";
print "OK, then, is six equal to six? ", 6 == 6, "\n";
```

运行结果：
```
$ perl bool1.pl
Is two equal to four?

OK, then, is six equal to six? 1
```

此输出表明，在 Perl 中，计算结果为假（false）的运算符会求值为空字符串（`""`），而计算结果为真（true）时则求值为`1`。

与判断是否相等相对的操作是判断是否不相等，我们使用`!=`运算符来实现。注意这次只有一个`=`；我们稍后会解释为什么之前需要两个`=`。

```perl
#!/usr/bin/perl -w

# bool2.pl
print "So, two isn't equal to four? ", 2 != 4, "\n";
```

运行结果：
```
$ perl bool2.pl
So, two isn't equal to four? 1
```

以上是 2 不等于 4 的无可辩驳的证据。

讲完相等，接下来检查一个数是否大于另一个数。就像在数学中一样，我们使用大于号和小于号：`<`和`>`。

```perl
#!/usr/bin/perl -w

# bool3.pl
print "Five is more than six? ", 5 > 6, "\n";
print "Seven is less than sixteen? ", 7 < 16, "\n";
print "Two is equal to two? ", 2 == 2, "\n";
print "One is more than one? ", 1 > 1, "\n";
print "Six is not equal to seven? ", 6 != 7, "\n";
```

运行结果应该对你来说并不陌生：
```
$ perl bool3.pl
Five is more than six?

Seven is less than sixteen? 1
Two is equal to two? 1
One is more than one?

Six is not equal to seven? 1
```

最后再看一对比较运算符。我们可以使用`>=`和`<=`运算符分别检查大于等于和小于等于。

```perl
#!/usr/bin/perl -w

# bool4.pl
print "Seven is less than or equal to sixteen? ", 7 <= 16, "\n";
print "Two is more than or equal to two? ", 2 >= 2, "\n";
```

如预期，Perl 忠实地输出：
```
$ perl bool4.pl
Seven is less than or equal to sixteen? 1
Two is more than or equal to two? 1
```

还有一个特殊的运算符，它实际上并不是布尔比较，因为它不返回真或假值；而是当两者相等时返回`0`，当右侧更大时返回`-1`，当左侧更大时返回`1`。这个运算符写作`<=>`。

```perl
#!/usr/bin/perl -w

# bool5.pl
print "Compare six and nine? ", 6 <=> 9, "\n";
print "Compare seven and seven? ", 7 <=> 7, "\n";
print "Compare eight and four? ", 8 <=> 4, "\n";
```

运行结果：
```
$ perl bool5.pl
Compare six and nine? -1
Compare seven and seven? 0
Compare eight and four? 1
```

`<=>`运算符因其形状也被称为太空船运算符或穿梭运算符。我们将在学习排序时用到这个运算符，因为那时我们需要知道某个元素是排在其他元素之前、之后还是相同位置。

### 逻辑组合

除了能判断某些语句的真假，我们还可以组合这些语句。例如，我们可能想在一个数大于另一个数并且另外两个数相等时执行某个操作。这种组合的方式与我们之前看到的位运算符非常相似。我们可以询问一个值和另一个值是否都为真，或者一个值或另一个值是否为真，等等。这些运算符甚至与位运算符在外观上也很相似。要询问两个真值是否都为真，我们使用`&&`代替`&`。

因此，要测试`6 > 3`并且`12 > 4`，可以写成：
```perl
6 > 3 && 12 > 4
```

要测试`9 > 7`或者`8 < 6`，我们使用`|`运算符的双写形式`||`：
```perl
9 > 7 || 6 > 8
```

要否定一个测试的含义，需要使用略有不同的运算符`!`。它的优先级高于比较运算符，因此要使用括号。例如，下面测试 2 是否不大于 3：
```perl
!(2 > 3)
```

而下面这个测试`!2`是否大于 3：
```perl
!2 > 3
```

`2`是真值，因此`!2`是假值，在进行数值比较时会被转换为`0`。实际上我们是在测试`0 > 3`，这与我们的初衷相反。

除了`&&`、`||`和`!`这些形式，我们还可以使用更易读的版本`AND`、`OR`和`NOT`。还有`XOR`（异或），表示一个为真或另一个为真但不可同时为真，它没有对应的符号形式。但同样需要留意优先级：

```perl
#!/usr/bin/perl -w

# bool6.pl
print "Test one: ", 6 > 3 && 3 > 4, "\n";
print "Test two: ", 6 > 3 and 3 > 4, "\n";
```

运行结果有些出乎意料：
```
$ perl bool6.pl
Useless use of a constant in void context at bool6.pl line 5.
Test one:
Test two: 1
```

从第 5 行的警告以及提示符的位置（至少 Unix 用户可以察觉——Windows 用户需要更警惕，因为 Windows 会在程序结尾自动添加换行符，使得系统提示符出现在下一行，但期望的空行不会出现），我们可以看出有些地方不对劲。注意第二个换行没有打印出来。问题在于，`and`的优先级低于`&&`。实际发生了什么：
```perl
print("Test two: ", 6 > 3) and (3 > 4, "\n");
```

现在，`6 > 3`为真，返回`1`；`print()`随后返回`1`，而其余部分被忽略。

## 字符串运算符

相比之下，字符串运算符少得惊人。实际上，现在我们只介绍两个。

### 连接运算符

第一个是连接运算符（`.`），它将两个字符串拼接成一个。与其这样写：
```perl
print "Print ", "several ", "strings ", "here", "\n";
```

不如这样写：
```perl
print "Print " . "one " . "string " . "here" . "\n";
```

实际上，一次性打印多个字符串的效率稍高，但有时确实需要将字符串拼接起来，尤其是当你要把它们存入变量时。

如果尝试将一个数字和字符串拼接会发生什么？数字会被求值，然后转换：

```perl
#!/usr/bin/perl -w

# string1.pl
print "Four sevens are " . 4*7 . "\n";
```

运行结果令人安心：
```
$ perl string1.pl
Four sevens are 28
```

### 重复运算符

另一个字符串运算符是重复运算符，用`x`表示。它将一个字符串重复指定的次数：

```perl
#!/usr/bin/perl -w

# string2.pl
print "GO! " x 3, "\n";
```

输出：
```
$ perl string2.pl
GO! GO! GO!
```

当然，我们可以将其与连接运算符一起使用。它的优先级高于连接运算符，我们很容易验证这一点：

```perl
# string3.pl
print "Ba" . "na" x 4, "\n";
```

运行后得到：
```
$ perl string3.pl
Banananana
```

在这个例子中，重复操作先执行（得到“nananana”），然后再与“Ba”拼接。重复运算符的优先级与算术运算符相同，因此如果需要计算重复次数，就要使用括号：

```perl
#!/usr/bin/perl -w

# string4.pl
print "Ba" . "na" x 4*3, "\n";
print "Ba" . "na" x (4*3), "\n";
```

对比上述代码与以下结果：
```
$ perl string4.pl
Argument "nananana" isn't numeric in multiplication (*) at string4.pl line 4.
Ba0
Banananananananananananana
```

为什么第一个结果是`Ba0`？首先执行重复操作，得到“nananana”。然后是乘法——“nananana”乘以 3？当 Perl 将字符串转换为数字时，它会从字符串开头提取任意空格、可选的减号以及尽可能多的数字，并忽略其余部分。由于这里没有数字，因此“nananana”的数值为`0`。另外请注意，如果转换为数字的字符串不包含任何数字字符，Perl 会像上面那样发出警告。这个`0`然后乘以 3，得到`0`。最后，`0`又被转换回字符串，与“Ba”拼接。

下面是一个例子，展示了如何通过给字符串加`0`来将其自动转换为数字：

```perl
#!/usr/bin/perl -w
```