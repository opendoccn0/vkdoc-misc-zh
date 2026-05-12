# `badnums.pl`
print `255`, `"\ n"`;
print `0378`, `"\ n"`;
print `0b11111112`, `"\ n"`;
print `0xFG`, `"\ n"`;

由于八进制数字只包含`0`到`7`，二进制数字只包含`0`到`1`，十六进制数字只包含`0`到`F`，最后三行都毫无意义。让我们看看 Perl 如何处理它：

`$ perl badnums.pl`
```
Bareword found where operator expected at badnums.pl line 7, near "0xFG" (Missing operator before G?)
Illegal octal digit '8' at badnums.pl line 5, at end of line
Illegal binary digit '2' at badnums.pl line 6, at end of line
syntax error at badnums.pl line 7, near "0xFG"
Execution of badnums.pl aborted due to compilation errors.
```

现在，将这些错误与对应的行匹配起来：`Illegal octal digit '8' at badnums.pl line 5, at end of line` 第 5 行是 `print 0378, "\ n"`；如你所见，Perl 认为它正在处理一个八进制数字，但随后出现了一个`8`，这不再合理，因此 Perl 理所当然地发出了抱怨。下一行发生了同样的情况：`Illegal binary digit '2' at badnums.pl line 6, at end of line` 第 4 行是 `print 0b11111112, "\ n"`；再下一行的问题更严重：`Bareword found where operator expected at badnums.pl line 7, near "0xFG" (Missing operator before G?)` `syntax error at badnums.pl line 7, near "0xFG"` 以“Bareword”开头的一行是一个警告（因为我们使用了`-w`选项），随后跟着一个语法错误。裸字（bareword）是指不在字符串内的、Perl 无法识别的一系列字符。这个词可能意味着多种情况，而 Perl 通常很擅长理解你的意图。在这种情况下，裸字是`G`：Perl 已经理解了`0xF`，但无法理解`G`如何融入其中。我们可能希望有一个运算符来处理它，但那里并没有运算符。最终，Perl 给出了一个语法错误，这相当于它放弃并说：“你指望我怎么理解这个？”

#### 字符串

另一种可用的标量类型是字符串，你已经见过一些例子了。在本附录前面部分，你遇到了字符串`"Hello, world!\ n"`。字符串是由某种引号包围的一系列字符。字符串可以包含 ASCII（或 Unicode）数据以及转义序列，例如示例中的`\ n`，而且 Perl 对字符串没有最大长度限制。实际上，存在计算机内存容量的限制，但很难触及这个上限。

##### 单引号字符串与双引号字符串

你为字符串选择的引号类型至关重要。到目前为止，你只见过双引号字符串，例如：`"Hello, world!\ n"`。还有另一种类型的字符串——单引号字符串。顾名思义，它们由单引号包围：`''`。重要的区别在于，单引号字符串内部不做任何处理，除了`\ \`和`\ '`。稍后你还会看到，双引号字符串中的变量名会被其内容替换，而单引号字符串则将其视为普通文本。我们将这两种处理方式称为**插值**，并说单引号字符串不会被插值。

考虑以下程序，请记住`\ t`是表示制表符的转义序列。

```perl
#!/usr/bin/perl -w

# quotes.pl
print '\ tThis is a single-quoted string.\ n';
print "\ tThis is a double-quoted string.\ n";
```

双引号字符串会处理其中的转义序列，而单引号字符串则不会。输出结果是：

`$ perl quotes.pl`
```
\ tThis is a single quoted string.\ n
	This is a double-quoted string.
```

如果我想在字符串中包含一个反斜杠该怎么办？这是 Windows 用户经常遇到的问题，因为 Windows 路径看起来像这样：`C:\ WINNT\ Profiles\. . ..` 在双引号字符串中，反斜杠会开始一个转义序列，这不是我们想要的。当然，实现方式不止一种。我们可以像前面展示的那样使用单引号字符串，或者转义反斜杠本身。在 Perl 中，尤其是在遇到正则表达式时，你会经常看到一个原则：你可以使用反斜杠来关闭字符可能具有的任何特殊效果。这个操作被称为**转义（escaping）**，或者更通俗地称为**反斜杠转义（backwhacking）**。在这种情况下，我们想要关闭反斜杠的特殊效果，因此我们对它进行转义：

```perl
#!/usr/bin/perl -w

# quotes2.pl
print "C:\ \ WINNT\ \ Profiles\ \ \ n";
print 'C:\ WINNT\ Profiles\ ', "\ n";
```

这会输出以下内容：

`$ perl quotes2.pl`
```
C:\ WINNT\ Profiles\
C:\ WINNT\ Profiles\
```

啊哈！你们中的某些人可能看到了这条消息：`Can't find string terminator " ' " anywhere before EOF at quotes2.pl line 5.` 原因很可能是你漏掉了第 5 行中第二个单引号前的空格。记住`\ '`告诉 Perl 转义这个单引号，于是它愉快地继续寻找下一个引号，而那个引号当然不存在。

试试这个程序，看看 Perl 如何处理这些特殊情况：

```perl
#!/usr/bin/perl -w

# aside1.pl
print 'ex\ \ er\ \ ' , ' ci\ ' se\ '' , "\ n";
```

这次你得到的输出是：

`$ perl aside1.pl`
```
ex\ er\ ci' se'
```

你能看出 Perl 是如何做到的吗？很简单，我们只是转义了反斜杠和单引号。如果你单独查看每个元素，会有助于理清这里发生了什么。请记住，这个示例中有三个参数。不要被所有这些引号搞糊涂了。

实际上，还有一种更巧妙的方法。在内部，Windows 允许你使用 Unix 风格的正斜杠而不是反斜杠来分隔路径。如果你在 Windows 上的 Perl 中引用目录，你可能会发现使用 `C:/WINNT/Profiles/` 更简单。这让你既能利用双引号字符串的变量插值功能，又能避免多个反斜杠带来的“倾斜牙签综合征”。

关于反斜杠就说到这里——那么引号呢？关键在于确保 Perl 知道字符串的结束位置。自然，在双引号字符串中放置单引号，或者反过来，都没有问题：

```perl
#!/usr/bin/perl -w

# quotes3.pl
print "It's as easy as that.\ n";
print '"Stop," he cried.', "\ n";
```

这会将引号放在正确的位置：

`$ perl quotes3.pl`
```
It's as easy as that.
"Stop," he cried.
```

当我们在双引号字符串中需要包含双引号，或者在单引号字符串中需要包含单引号时，技巧就来了。不过，你可能已经猜到了，解决方案是对内部的引号进行转义。假设我们要打印出下面这句引文，包括两套引号：`'"Hi," said Jack. "Have you read Slashdot today?"'` 以下是一种使用双引号字符串的方法：

```perl
#!/usr/bin/perl -w

# quotes4.pl
print "'\ "Hi,\ " said Jack. \ "Have you read Slashdot today?\ "'\ n";
```

现在，看看你是否能修改它以使其成为单引号字符串——别忘了`\ n`需要放在单独的双引号中才能被插值。

##### `q//` 和 `qq//`

如果你能选择一套完全不同的引号，这样就不会产生歧义，也无需对文本内部的引号进行转义，那就太好了。我们将要遇到的第一个运算符就是为我们做这件事的类引号运算符。它们写作 `q//` 和 `qq//`，前者类似于单引号字符串，后者类似于双引号字符串。现在，我们可以将前面的代码改写为：

```perl
#!/usr/bin/perl -w
```


```perl
# quotes5.pl
print qq/'"Hi," said Jack. "Have you read Slashdot today?"'\ n/;
```

**可选分隔符**

当然，这一切都很好，直到我们想要在字符串中包含一个 `/`。假设我们想把 `Slashdot` 替换成 `/.`——这时我们又回到了起点，不得不再次转义。幸运的是，Perl 允许我们选择自己的分隔符，这样就不必局限于 `//`。任何非字母数字（即非字母且非数字）字符都可以用作分隔符，只要它在文本两侧保持一致即可。此外，你还可以使用 `{ }`、`[ ]`、`( )` 和 `< >` 作为左右分隔符。以下是几种实现 `print qq/.../;` 的方式，它们的效果相同：

```perl
#!/usr/bin/perl -w

# quotes6.pl
print qq|'"Hi," said Jack. "Have you read /. today?"'\ n|;
print qq#'"Hi," said Jack. "Have you read /. today?"'\ n#;
print qq('"Hi," said Jack. "Have you read /. today?"'\ n);
print qq<'"Hi," said Jack. "Have you read /. today?"'\ n>;
```

在你开始使用正则表达式时，会看到更多这类可选分隔符的应用。

#### 此处文档

指定字符串的最后一种方法是：通过一个"此处文档"（here-document）。这个想法源自 Unix shell，并且适用于任何平台。实际上，这意味着你可以在程序中编写大量文本，只要正确标识，它就会被当作字符串处理。以下是一个示例：

```perl
#!/usr/bin/perl -w

# heredoc.pl
print <<EOF;
这是一个此处文档。它从双箭头后面的那一行开始，当箭头后的文本出现在行首时结束，就像这样：
EOF
```

此处文档必须以 `<<` 开头，后面跟一个标签。标签可以是任何内容，但传统上使用 `EOF`（文件结束符）或 `EOT`（文本结束符）。标签必须紧跟在箭头后面，中间不能有空格，除非在结束标记前使用了相同数量的空格。当标签出现在行首时，此处文档结束。在我们的例子中，分号不属于标签的一部分，因为它标记了 `print()` 函数调用的结束。默认情况下，此处文档的行为类似于双引号字符串。如果要让它像单引号字符串一样工作，请将标签用单引号括起来。当变量插值起作用时，这一点将变得很重要，你稍后会看到。

#### 数字与字符串之间的转换

Perl 平等对待数字和字符串，并在必要时在幕后自动进行字符串、整数和浮点数之间的转换。有一个专门的术语来描述这一特点：标量的自动转换。这意味着你不必像在其他语言中那样担心自己进行转换。如果你有一个字符串字面量 `"0.25"`，并将其乘以 4，Perl 会将其视为数字，并给出预期的答案 `1`。例如：

```perl
#!/usr/bin/perl -w

# autoconvert.pl
print "0.25" * 4, "\ n";
```

星号（`*`）是乘法运算符。下一节将讨论 Perl 的所有运算符，包括这个。

然而，有一个场景下这种自动转换不会发生。字符串字面量或存储在变量中的字符串里的八进制、十六进制和二进制数字不会自动转换。

```perl
#!/usr/bin/perl -w

# octhex1.pl
print "0x30\ n";
print "030\ n";
```

会输出：

```
$ perl octhex1.pl
0x30
```

如果你遇到一个包含十六进制或八进制值、并需要将其转换为数字的字符串，你可以使用 `hex()` 或 `oct()` 函数：

```perl
#!/usr/bin/perl -w

# octhex2.pl
print hex("0x30"), "\ n";
print oct("030"), "\ n";
```

现在会输出预期的答案 `48` 和 `24`。请注意，对于 `hex()` 或 `oct()` 来说，前缀 `0x` 或 `0` 分别不是必需的。如果你确定要处理的内容一定是十六进制或八进制数字，那么 `hex(30)` 和 `oct(30)` 会产生上述结果。从中可以看出，字符串 `"30"` 和数字 `30` 被视为相同。此外，当遇到不符合该数制规则的数字时，这些函数会停止读取：

```perl
#!/usr/bin/perl -w

# octhex3.pl
print hex("FFG"), "\ n";
print oct("178"), "\ n";
```

这两行将分别在 `FF` 和 `17` 处停止，并将其转换为 `255` 和 `15`。不过，Perl 会发出警告，因为这在十六进制和八进制数字中是非法字符。

那二进制数字呢？嗯，没有对应的 `bin()` 函数，但这里实际上有一个小技巧。如果你为任何一种数制添加了正确的前缀（`0`、`0b` 或 `0x`），你可以使用 `oct()` 将其转换为十进制。例如，`print oct("0b11010")` 会输出 `26`。

### 运算符

现在你已经知道如何指定字符串和数字，接下来看看能用它们做什么。这里我们将讨论的大部分内容都是数字运算符（作用于数字并生成数字的运算符），例如加法和减法，它们接受两个数字作为参数（称为操作数），并进行相加或相减。字符串运算符没有那么多，但有很多字符串函数。Perl 对函数和运算符的区分并不非常严格，两者主要区别在于运算符通常位于参数中间——例如 `2 + 2`。函数放在参数前面，并用逗号分隔。它们都接受参数，对参数进行处理，并产生一个新值；我们通常说它们返回一个值，或求值为一个值。让我们来看一下。

#### 数字运算符

数字运算符至少接受一个数字作为参数，并求值为另一个数字。当然，由于 Perl 会在字符串和数字之间自动转换，参数可能以字符串字面量的形式出现，或者来自变量中的字符串。我们将这些运算符分为三类：算术运算符、位运算符和逻辑运算符。

##### 算术运算符

算术运算符涉及基本的数学运算，例如加法、减法、乘法、除法等。要将两个数字相加，我们可以这样写：

```perl
#!/usr/bin/perl -w

# arithop1.pl
print 69 + 118, "\ n";
```

当然，我们会看到答案 `187`。减法也很容易，我们可以同时进行减法运算：

```perl
#!/usr/bin/perl -w

# arithop2.pl
print "21 from 25 is: ", 25 - 21, "\ n";
print "4 + 13 - 7 is: ", 4 + 13 - 7, "\ n";
```

```
$ perl arithop2.pl
21 from 25 is: 4
4 + 13 - 7 is: 10
```

下一组运算符（乘法和除法）就变得更有趣了。我们使用 `*` 和 `/` 运算符分别进行乘法和除法。

```perl
#!/usr/bin/perl -w

# arithop3.pl
print "7 times 15 is ", 7 * 15, "\ n";
print "249 divided by 3 is ", 249 / 3, "\ n";
```

有趣之处在于，当你想要先乘法后加法，或者先加法后除法时。以下是问题的一个示例：

```perl
#!/usr/bin/perl -w

# arithop4.pl
print 3 + 7 * 15, "\ n";
```

这有两种可能的含义：要么 Perl 先加 `3` 和 `7`，然后乘以 `15`；要么先乘 `7` 和 `15`，然后再相加。Perl 会执行哪一种？试试看就知道……

Perl 应该输出 `108`，这意味着它先执行了乘法。Perl 执行运算的顺序称为运算符优先级。乘法和除法的优先级高于加法和减法，因此它们会先被执行。我们可以开始按如下方式列出优先级顺序：

```
* /
+
```

要强制 Perl 先执行优先级较低的运算，我们需要使用括号，如下所示：

```perl
#!/usr/bin/perl -w
```


