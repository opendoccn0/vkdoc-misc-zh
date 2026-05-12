# `str2num.pl`

```
print "12 monkeys" + 0, "\n";
print "Eleven to fly" + 0, "\n";
print "UB40" + 0, "\n";
print "-20 10" + 0, "\n";
print "0x30" + 0, "\n";
```

每一行都会收到一条警告，提示这些字符串并非“可进行加法（+）运算的数字”，但可转换的内容如下：

```
$ perl str2num.pl
Argument "12 monkeys" isn't numeric in addition (+) at str2num.pl line 4.
Argument "Eleven to fly" isn't numeric in addition (+) at str2num.pl line 5.
Argument "UB40" isn't numeric in addition (+) at str2num.pl line 6.
Argument "-20 10" isn't numeric in addition (+) at str2num.pl line 7.
Argument "0x30" isn't numeric in addition (+) at str2num.pl line 8.
12
```

请注意，对于这些字符串中的每一个，当转换为数值时，Perl 都会报错，提示该字符串不是数值。这是因为该字符串并非一个简单的数值。但也要注意，Perl 确实将这些字符串转换为了数字（对于其中三个字符串，其值为 0）。我们的第一个字符串 `"12 monkeys"` 表现不错。Perl 识别出了 `12`，并在其后停止。第二个字符串就没那么聪明了——英文单词无法转换为数字。第三个字符串同样无法转换，因为 Perl 只会在字符串开头寻找数字。如果开头有非数字内容，则会被评估为 `0`。类似地，Perl 也只查找字符串中的第一个数字，之后的任何数字都会被丢弃。最后，Perl 在将数字字符串化时，不会将二进制、十六进制或八进制转换为十进制，因此你必须使用 `hex()` 或 `oct()` 函数来完成转换。在我们最后一个尝试中，Perl 在 `x` 处停止，返回了 `0`。如果我们有一个八进制数，比如 `030`，它会被视为十进制数 `30`。因此，从字符串到数字的转换可以总结为以下规则：

-   完全由数字组成的字符串会自动转换为数字（`"21.42"` 转换为 `21.42`）。
-   开头的空白字符会被忽略（`" 12"` 转换为 `12`）。
-   结尾的非数字部分会被丢弃（`"12perl"` 转换为 `12`）。
-   不以数字开头的字符串会被视为 `0`（`"perl12"` 转换为 `0`）。

如果使用了 `-w` 选项，最后三种转换会生成警告消息。

### 字符串比较

除了比较数值，我们还可以比较字符串的值。这并不意味着我们将字符串转换为数字，尽管如果你写出类似 `"12" > "30"` 的语句，Perl 会为你进行转换。这意味着我们可以按字母顺序比较字符串：例如，`"Bravo"` 在 `"Alpha"` 之后，但在 `"Charlie"` 之前。事实上，这不仅仅是字母顺序；计算机内部使用 ASCII 或 Unicode 来表示字符串，因此已将其转换为相应序列中的一系列数字。这意味着，例如，`"Fowl"` 排在 `"fish"` 之前，因为大写字母 `"F"` 的 ASCII 值（`70`）小于小写字母 `"f"` 的值（`102`）。我们可以使用 `ord()` 函数来查找字符的值，该函数告诉我们它在（ASCII）顺序中的位置。让我们看看 `#` 和 `*` 哪个先出现？

#### `ascii.pl`

```
print "A # has ASCII value ", ord("#"), "\n";
print "A * has ASCII value ", ord("*"), "\n";
```

这将输出：

```
$ perl ascii.pl
A # has ASCII value 35
A * has ASCII value 42
```

如果我们只关心单个字符，可以使用 `<` 和 `>` 运算符比较 `ord()` 的返回值。然而，在比较整个字符串时，这会变得有些繁琐。如果每个字符串的第一个字符相同，我们就需要比较每个字符串的下一个字符，然后是下下一个，依此类推。相反，有一些字符串比较运算符可以为我们完成这项工作。数值比较运算符是数学符号，而字符串比较运算符则是缩写形式。要测试一个字符串是否小于另一个字符串，请使用 `lt`。“大于”变为 `gt`，“等于”变为 `eq`，“不等于”变为 `ne`。还有 `ge` 和 `le` 分别表示“大于或等于”和“小于或等于”。三路比较运算符变为 `cmp`。以下是一些示例：

```
#!/usr/bin/perl -w

# strcomp1.pl
print "Which came first, the chicken or the egg? ";
print "chicken" cmp "egg", "\n";
print "Are dogs greater than cats? ";
print "dog" gt "cat", "\n";
print "Is ^ less than + ? ";
print "^" lt "+", "\n";
```

以下是结果：

```
$ perl strcomp1.pl
Which came first, the chicken or the egg? -1
Are dogs greater than cats? 1
Is ^ less than + ?
```

最后一行没有输出任何内容，因为 `"^" lt "+"` 的结果是空字符串，表示假。

当使用数值比较运算符比较字符串（或使用字符串比较运算符比较数值）时，请务必小心：

```
#!/usr/bin/perl -w

# strcomp2.pl
print "Test one: ", "four" eq "six", "\n";
```

这段代码会产生：

```
$ perl strcomp2.pl
Argument "six" isn't numeric in numeric eq (==) at strcmp2.pl line 5.
Argument "four" isn't numeric in numeric eq (==) at strcmp2.pl line 5.
Test one:
Test two: 1
```

第二行真的声称 `"four"` 等于 `"six"` 吗？是的，当它们被视为数字时。如果你将它们作为数字比较，它们会被转换为数字。`"four"` 转换为 `0`，`"six"` 转换为 `0`，并且这两个 `0` 相等，所以我们的测试返回真，并且我们收到两条警告，告知我们从一开始它们就不是数字。这个故事给我们的教训是：用字符串比较运算符比较字符串，用数值比较运算符比较数字。否则，你的结果可能并非你所预期。

### 变量

现在是时候讨论变量了。如前所述，变量是你的标量值的存储空间。一旦你计算了 `42 * 7`，结果就消失了。如果你想知道结果是什么，你必须重新计算。你无法将结果用作更复杂计算的中间值，而必须完整地写出所有计算。这毫无乐趣可言。我们需要能够做的，也是变量允许我们做的，是存储一个标量值，并在以后再次引用它。标量变量名以美元符号开头——例如 `$name`。标量变量可以保存数字或字符串，仅受限于计算机的内存大小。要将数据放入标量变量，我们使用赋值运算符 `=` 将数据赋值给它。（顺便提一下，这就是数值比较使用 `==` 的原因，因为 `=` 被用来表示赋值运算符。）我们在这里要做的是告诉 Perl，我们的标量包含字符串 `"fred"`。现在，我们可以通过简单地使用变量名来获取这些数据：

```
#!/usr/bin/perl -w

# vars1.pl
$name = "fred";
print "My name is ", $name, "\n";
```

果然，我们的计算机告诉我们：

```
$ perl vars1.pl
My name is fred
```

现在我们有了存储数据的地方，以及取回数据的方法。下一个合乎逻辑的步骤是能够更改它。

#### 修改变量

修改变量的内容很容易；只需给它赋一个不同的值即可。我们可以使用以下代码：



